# inGraph (Web Interface edition)

## Overview

inGraph is a REST API (Flask) in front of a [GraphDB](https://www.ontotext.com/products/graphdb/) triplestore, plus — in this fork — a browser-based **Knowledge Graph Visualizer** served at `/`. It builds and maintains the Knowledge Graphs (KGs) for the INTEND use cases (FILL, Telenor, GATE), lets other tools (e.g. inChat) read/write that data over HTTP, lets you explore a repository visually (SPARQL editor + D3.js graph view) without leaving the browser, and — since this update — can **load the INTEND ontology once and check every KG you upload against it**, returning a structured SHACL violations report without ever blocking the upload.

## Features

- **Web interface**: browse repositories, write and run SPARQL queries with syntax highlighting, see the results as an interactive D3.js graph (force/circular/hierarchical layouts), inspect node/edge properties, export results to CSV.
- **Knowledge Graph Construction**: builds a structured KG per use case (FILL, Telenor, GATE).
- **REST API**: upload JSON-LD, run SPARQL queries/updates, manage GraphDB repositories, all over HTTP — the web interface is a client of this same API, so everything below also works from `curl`/scripts.
- **Ontology-conformance checking**: load the INTEND ontology (TBox + SHACL shapes) once, then every `/upload` (and any ad-hoc `/validate` call) is checked against it and returns a violations report — from the API directly, or from the **Ontology & Validation** panel in the web interface. See [Ontology conformance checking](#ontology-conformance-checking) below.
- **Docker-first**: `docker compose up` gets you GraphDB + the web app running with no local Python/pip install at all, in dev or production mode.

## Project structure

```
gui/inGraph/
├── inGraphApp.py                 Flask app — API + serves the web interface (see Endpoint reference below)
├── templates/index.html          web interface markup
├── static/css/style.css          web interface styling
├── static/js/app.js              web interface logic (repository browser, SPARQL editor, D3 graph, ontology panel)
├── inchat_sync.py                sends a KG to inChat's knowledge graph (Onlim), node by node —
│                                 used by the /inchat/* endpoints (see API.md, "inChat sync")
├── InGraphInChatComunication.py  the same inChat sync from the command line
├── config.example.py             template for config.py (inChat credentials, gitignored)
├── createRepoScript.py, createRepoAndUpload.py, uploadScript.py   example scripts using the API
├── test_api.py                   scripted smoke test against a running instance
├── KG/                           knowledge graphs built from the Telenor/FILL/GATE use cases
├── query_test/                   example SPARQL query/update files
├── requirements.txt
├── Dockerfile                    multi-stage: `development` and `production` targets
├── docker-compose.yml            dev stack (GraphDB + hot-reloading web app)
├── docker-compose.prod.yml       production stack (built `production` image, no bind mounts)
├── docker-dev.ps1                Windows PowerShell helper for the commands below
├── DOCKER_README.md, TUTORIAL.md more detail on Docker usage and on using the web interface (Italian)
└── ontology_store/               created at runtime by /ontology/load (gitignored, see below)
```

`ontology_store/` and `uploads/` are created automatically the first time you use the
API and are gitignored — they hold runtime state (whatever ontology you loaded, whatever
files you uploaded), not source.

## Quick start (Docker — recommended)

No local Python, pip, or GraphDB install needed. Everything runs in containers.

```bash
docker compose up
```

This starts two containers (see `docker-compose.yml`):
- **`graphdb`** — GraphDB 10.6.2, on `http://localhost:7200`
- **`kg-visualizer`** — this Flask app + web interface, with the whole project directory
  bind-mounted for hot reload (edit `inGraphApp.py`, the running server picks it up)

The web app listens on port 5000 *inside* the container, but the host-side mapping is
**5050**, not 5000: on macOS, port 5000 is taken by default by the system AirPlay Receiver
(ControlCenter), which makes "port 5000 already in use" the very first thing most Mac users
hit here. Override with `HOST_PORT=xxxx` in a `.env` file if 5050 is also taken for you.

Wait for both to report healthy, then either open **http://localhost:5050** in a browser,
or check from the command line:

```bash
curl http://localhost:5050/health
# {"status": "healthy", "graphdb": "connected"}
```

`ontology_store/` and `uploads/` live on your host filesystem (bind-mounted, not just
inside the container), so anything you load or upload survives `docker compose down` /
`docker compose up` again. Use `docker compose down -v` only if you also want to wipe
GraphDB's own data volumes.

For a production-like run (`docker-compose.prod.yml`: the Dockerfile's `production` target,
`FLASK_DEBUG=0`, a non-root container user, no source bind mount), see `DOCKER_README.md`;
that stack maps the web app to host port **80**, not 5050.

See `DOCKER_README.md` for more Docker-specific detail (Windows PowerShell helper script,
volume internals, troubleshooting container issues) and `TUTORIAL.md` for a walkthrough of
the web interface itself.

### Without Docker

```bash
pip install -r requirements.txt
# ... and have GraphDB running locally on http://localhost:7200
python inGraphApp.py
```

This runs Flask's own dev server directly on port 5000 (no Docker port remap involved) —
open `http://localhost:5000`.

## Web interface

Opening the app in a browser (`/`) gives you:

- **Repository Selection** — pick a GraphDB repository, see its triple count.
- **Ontology & Validation** — see whether an ontology is currently loaded (and its file/triple
  counts); load a new one by selecting ontology (TBox) and SHACL shapes JSON-LD files and
  clicking **Load Ontology** (this replaces any previously loaded ontology, same as the API);
  **Clear** the loaded ontology; **Validate** a KG file against it as a dry run; or
  **Upload to Repository** to send that same file to whichever repository is selected above
  in **Repository Selection** — either way the report (conforms/not, each violation's
  message/severity/focus node/path, and any nested `sh:detail` messages) renders directly
  under the panel, and a successful upload also shows the repository and its new triple
  count. This is a thin client over `/ontology/status`, `/ontology/load`, `DELETE /ontology`,
  `/validate` and `/upload` — see below.
- **SPARQL editor** — CodeMirror-based, with a one-click example query.
- **Graph visualization** — query results rendered as an interactive D3.js graph (drag nodes,
  zoom/pan, switch layouts, click a node/edge for its full properties in fullscreen mode).
- **Results table** — every binding as a row, with CSV export.

Creating a repository in the first place is still API/script-only in this fork
(`createRepoScript.py`, `createRepoAndUpload.py`, or `POST /repositories/create` directly) —
you need an existing repository selected in **Repository Selection** before **Upload to
Repository** has anywhere to send a file to.

## Endpoint reference

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Web interface |
| GET | `/health` | Check the service and GraphDB are up |
| GET | `/repositories` | List all GraphDB repositories |
| GET | `/repositories/active` | List only running repositories |
| POST | `/repositories/create` | Create a new repository |
| POST | `/upload` | Upload a JSON-LD/JSON file to a repository (+ SHACL report if an ontology is loaded) |
| POST | `/query` | Execute a SPARQL SELECT/ASK/CONSTRUCT/DESCRIBE query |
| POST | `/update` | Execute a SPARQL INSERT/DELETE/UPDATE |
| GET | `/repository/<name>/size` | Number of triples in a repository |
| GET | `/repository/<name>/info` | Repository details (size, named graphs) |
| DELETE | `/repository/<name>/clear` | Delete all triples in a repository |
| **POST** | **`/ontology/load`** | **Load the ontology TBox + SHACL shapes used for conformance checking** |
| **GET** | **`/ontology/status`** | **Check whether an ontology is currently loaded, and basic stats** |
| **DELETE** | **`/ontology`** | **Clear the loaded ontology** |
| **POST** | **`/validate`** | **Check a KG file against the loaded ontology without uploading it anywhere (dry run)** |
| GET | `/inchat/status` | Is the inChat sync configured (credentials set), recent sync jobs |
| POST | `/inchat/sync` | Send a KG file to inChat, node by node with a 10 s pause (background job; `dry_run=true` to preview) |
| GET | `/inchat/sync/<job_id>` | Progress of an inChat sync job |
| DELETE | `/inchat/sync/<job_id>` | Stop an inChat sync job |
| GET | `/examples` | This same set of examples, as JSON |

### Upload a KG

```bash
curl -X POST http://localhost:5050/upload \
  -F "repository=telenor" \
  -F "file=@KG/telenorKG.jsonld"
```

### Run a SPARQL query

```bash
curl -X POST http://localhost:5050/query \
  -F "repository=telenor" \
  -F "file=@query_test/machine5-query.sparql" \
  -F "format=json"
```

### SPARQL update/delete

```bash
curl -X POST http://localhost:5050/update \
  -F "repository=telenor" \
  -F "file=@query_test/query_delete.sparql"
```

## Ontology conformance checking


### Loading the ontology

`/ontology/load` takes any number of JSON-LD files under two form fields:
`ontology_files` (the TBox: core ontology + whichever domain extensions you want) and
`shapes_files` (the matching SHACL shapes). **It replaces the whole store on every call** —
it is not additive across calls, "load the ontology" is meant as one deliberate action, not
an accumulation of fragments. All files are parsed and checked *before* anything is written
to disk, so one malformed file in a call cannot corrupt a previously good, working ontology
— the call either fully replaces the store or fails with nothing changed.

From the web interface, this is the **Load Ontology** card in the **Ontology & Validation**
panel — pick the files with the two file inputs and click the button.

From the command line, using the INTEND ontology project's own generated JSON-LD clone
(`INTEND-ontology/jsonld/`, a sibling of `gui/`, hence the `../../` below — see that
project's README for how it's generated from the canonical Turtle):

```bash
curl -X POST http://localhost:5050/ontology/load \
  -F "ontology_files=@../../INTEND-ontology/jsonld/ontology/intend.jsonld" \
  -F "ontology_files=@../../INTEND-ontology/jsonld/ontology/modules/intend-intent.jsonld" \
  -F "ontology_files=@../../INTEND-ontology/jsonld/ontology/modules/intend-user.jsonld" \
  -F "ontology_files=@../../INTEND-ontology/jsonld/ontology/modules/intend-resource.jsonld" \
  -F "ontology_files=@../../INTEND-ontology/jsonld/ontology/modules/intend-application.jsonld" \
  -F "ontology_files=@../../INTEND-ontology/jsonld/ontology/modules/intend-workflow.jsonld" \
  -F "ontology_files=@../../INTEND-ontology/jsonld/ontology/external/tio-reference.jsonld" \
  -F "ontology_files=@../../INTEND-ontology/jsonld/extensions/intend-fill-extension.jsonld" \
  -F "ontology_files=@../../INTEND-ontology/jsonld/extensions/intend-telenor-extension.jsonld" \
  -F "ontology_files=@../../INTEND-ontology/jsonld/extensions/intend-gate-extension.jsonld" \
  -F "shapes_files=@../../INTEND-ontology/jsonld/shapes/intend-shapes-intent.jsonld" \
  -F "shapes_files=@../../INTEND-ontology/jsonld/shapes/intend-shapes-user.jsonld" \
  -F "shapes_files=@../../INTEND-ontology/jsonld/shapes/intend-shapes-resource.jsonld" \
  -F "shapes_files=@../../INTEND-ontology/jsonld/shapes/intend-shapes-application.jsonld" \
  -F "shapes_files=@../../INTEND-ontology/jsonld/shapes/intend-shapes-workflow.jsonld" \
  -F "shapes_files=@../../INTEND-ontology/jsonld/shapes/intend-shapes-fill-extension.jsonld" \
  -F "shapes_files=@../../INTEND-ontology/jsonld/shapes/intend-shapes-telenor-extension.jsonld" \
  -F "shapes_files=@../../INTEND-ontology/jsonld/shapes/intend-shapes-gate-extension.jsonld"
```

```json
{
  "message": "Ontology loaded successfully (replaced any previously loaded ontology)",
  "ontology_files": ["intend-application.jsonld", "...", "tio-reference.jsonld"],
  "shapes_files": ["intend-shapes-application.jsonld", "...", "intend-shapes-workflow.jsonld"],
  "ontology_triples": 863,
  "shapes_triples": 756,
  "status": "success"
}
```

`GET /ontology/status` reports the same information at any later time, and survives an app
restart (the store is re-read from disk at startup) — this is what the panel's status line
polls. `DELETE /ontology` clears it.

### Checking a KG

Either as a dry run, with no GraphDB interaction at all (the **Validate a KG** card in the
web interface, or directly):

```bash
curl -X POST http://localhost:5050/validate -F "file=@KG/telenorKG.jsonld"
```

or as a side effect of a real upload — `/upload`'s response gains a `"validation"` key
whenever an ontology is loaded:

```bash
curl -X POST http://localhost:5050/upload \
  -F "repository=telenor" -F "file=@KG/telenorKG.jsonld"
```

Both return the same report shape:

```json
{
  "validation": {
    "conforms": false,
    "violation_count": 2,
    "violations": [
      {
        "focusNode": "https://w3id.org/intend/examples/fill-data#FillContinuum",
        "resultPath": null,
        "value": "https://w3id.org/intend/examples/fill-data#FillContinuum",
        "resultMessage": "Value does not conform to Shape intend:ResourcePoolAggregateShape. See details for more information.",
        "resultSeverity": "http://www.w3.org/ns/shacl#Violation",
        "sourceConstraintComponent": "http://www.w3.org/ns/shacl#NodeConstraintComponent",
        "sourceShape": "n...",
        "details": ["The Resource-layer aggregate must consist of at least one BusinessResource (Figure 2: cardinality 1..*)."]
      }
    ],
    "report_text": "Validation Report\nConforms: False\n..."
  }
}
```

`violations` is `results_graph` parsed into plain JSON — only the SHACL report's top-level
results (matching pyshacl's own "Results (N)" count); each result's nested `sh:detail`
messages (used by qualified-cardinality constraints to explain *what* failed) are folded
into that result's own `"details"` list rather than counted as separate violations.
`report_text` is pyshacl's raw human-readable report, kept alongside for convenience. The
web interface panel renders `conforms`/`violation_count` as a badge and each violation as a
card with its message, severity, focus node, path and any details.

If no ontology is loaded: `/validate` returns `409` (the **Validate** button in the web
interface is disabled until `/ontology/status` reports `loaded: true`), `/upload` still
succeeds and its `"validation"` is `{"skipped": "No ontology loaded. ..."}`.


## Requirements

- Docker + Docker Compose (recommended), **or** Python 3.9+ and a local GraphDB instance
  (see `requirements.txt`: `flask`, `requests`, `werkzeug`, `rdflib`, `pyshacl`).


## License

MIT.
