# INTEND Ontology

The INTEND ontology describes intent-based data operations in the computing
continuum: who expresses an intent, what the intent asks for, and which
applications and resources fulfil it. It is written in OWL 2 (Turtle) and comes
with SHACL shapes, SHACL rules, SPARQL queries, extensions for three use cases (FILL,
Telenor and GATE) and example knowledge graphs from FILL and Telenor.

It implements the paper *The INTEND Ontology: An Ontology for Intent-based Data
Operation in the Computing Continuum*. Section, figure and table numbers in this
README refer to that paper.

## Project structure

```
ontology/
  intend.ttl                       entry point: imports all the modules
  modules/
    intend-intent.ttl              Intent, IntentManager, IntentReport, Capability
    intend-user.ttl                User, Person, Organization, Role, Permission
    intend-resource.ttl            Resource, BusinessResource, CustomerResource, ...
    intend-application.ttl         Application, Latency, Bandwidth, PacketLossRate
    intend-workflow.ttl            Workflow, Chatbot, Adapter, Explainer, BusinessKnowledge
  external/
    tio-reference.ttl              local stub of the core element inspired by the TM Forum TIO terms used here (see the note in the file)
extensions/
  intend-fill-extension.ttl        Machine, MachineType, Service, ProductComponent, Container (Figure 4)
  intend-telenor-extension.ttl     EdgeCluster, NetworkLink (Telenor Nordic edge network)
  intend-gate-extension.ttl        Microservice, KafkaTopic, Parameter (GATE Institute LiDAR/traffic pipeline)
shapes/                            SHACL shapes, one file per module and per extension
rules/
  intend-fill-rules.ttl            SHACL rules R1a, R1b, R2 and constraints C1-C4 on the FILL intents (Table 2)
examples/
  fill-catalog-data.ttl            FILL catalogue: 5 machine types, 12 services, 13 product components, 42 containers
  fill-instance-data.ttl           users, the machines they own, the workflow
  telenor-network-data.ttl         40 edge clusters (Denmark, Finland, Sweden, Norway) and 780 network links (synthetic data)
queries/
  NN-*.rq                          18 SPARQL queries, one per file (13 and 14 need GATE data, which is not distributed here)
evaluation/
  fill-intents-results.csv         the 53 validation intents of the FILL use case, with the results of the evaluation
scripts/
  validate.py                      parses every file, runs SHACL validation, rules and queries
  generate_jsonld.py               regenerates jsonld/ from the .ttl files
  requirements.txt
catalog-v001.xml                   Protégé catalogue, resolves the imports offline
everything.ttl                     convenience bundle for Protégé: ontology, extensions and example data
jsonld/                            generated JSON-LD copy of all the .ttl files
```

The three use cases are independent and share no individuals.

The Telenor data is synthetic: it was generated for the INTEND 5G4DATA use case and is
published in [INTEND-Project/5G4Data-public](https://github.com/INTEND-Project/5G4Data-public/tree/main/Synthetic-Infrastructure-Data-Generation).
It contains no real data about Telenor's infrastructure.

The namespace of the ontology is `https://w3id.org/intend/ontology#`, with prefix
`intend:`. It is a w3id-style placeholder: to use another domain, find and replace
it in all the `.ttl` files.

## Opening the ontology in Protégé

1. Install [Protégé](https://protege.stanford.edu/) (desktop).
2. Choose `File > Open...` and select `ontology/intend.ttl`. Protégé finds
   `catalog-v001.xml` in the project folder and uses it to resolve the imports of
   the `intend:` modules and of `tio-reference.ttl` offline. FOAF, PROV-O, ORG and
   SOSA are downloaded from their official namespaces, so you need an Internet
   connection the first time.
3. To explore the ontology together with the three extensions and all the example
   data, open `everything.ttl` instead. It is only a convenience file and not part
   of the modular ontology.

## Validating

```bash
cd INTEND-ontology
python3 -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r scripts/requirements.txt

python scripts/validate.py           # parse all the .ttl files + SHACL validation and rules
python scripts/validate.py --queries # same, plus the 18 SPARQL queries
```

`scripts/validate.py` does three things, in this order:

1. It parses **every** `.ttl` file on its own, so that a syntax error points to the
   file that contains it.
2. It loads the ontology, the three extensions and all the example data into one
   graph (about 9,400 triples) and validates it with `pyshacl` against the shapes in
   `shapes/` and the constraints in `rules/`. It also runs the SHACL rules in
   `rules/` and prints the triples they derive.
3. With `--queries`, it runs every query in `queries/` and prints the results, up to
   100 rows per query.

## JSON-LD copy

```bash
python scripts/generate_jsonld.py    # regenerate jsonld/ from the .ttl files
```

`jsonld/` mirrors `ontology/`, `extensions/`, `shapes/`, `rules/`, `examples/` and
`everything.ttl`, with one `.jsonld` file per `.ttl` file. These are the files to
load into inGraph. Turtle is the source: do not edit `jsonld/` by hand, and run the
script again whenever a `.ttl` file changes.

- The `@context` of each file contains exactly the prefixes declared in its Turtle
  source, so the output stays compact (`fill:Machine` instead of the full IRI).
- For each of the 23 files, the script parses the JSON-LD back and checks that the
  graph is isomorphic to the Turtle one.
- Running the SHACL validation on the JSON-LD files alone gives the same number of
  triples and the same result as on the Turtle files.

`jsonld/ontology/up/` and `jsonld/examples/fill-merged-data.jsonld` (FILL catalogue
and instance data in one file) are not written by the script: update them by hand
when their sources change.



## Evaluation results (`evaluation/`)

[`evaluation/fill-intents-results.csv`](evaluation/fill-intents-results.csv) lists the 53
validation intents of the FILL use case (Section 7.3). For each one it gives the
category, the expected and the predicted containers, and precision and recall
(Section 7.4). The [evaluation README](evaluation/README.md) describes the columns and
summarises the results by category.


## Extending the ontology

The three extensions are complete examples, and each one solves a different modelling
problem:

- **FILL**: sub-properties with a narrower domain and range than the core ones;
- **Telenor**: new independent properties, where the domain of the core ones does not
  fit;
- **GATE**: direct reuse of a core property that already fits.

None of them changes the files in `ontology/modules/`. To add your own domain:

1. Create a new file in `extensions/` with
   `owl:imports <https://w3id.org/intend/ontology>`.
2. Declare your classes as `rdfs:subClassOf` the relevant INTEND class
   (`intend:Resource`, `intend:Application`, `intend:User`, ...).
3. Declare your properties as `rdfs:subPropertyOf` the relevant INTEND property when
   the meaning matches and the domain and range are narrower. `fill:runsOn`, a
   sub-property of `intend:executesOn`, is a model to follow.
4. Write the SHACL shapes in a new file in `shapes/`.
5. Add the new files to the lists at the top of `scripts/validate.py` and
   `scripts/generate_jsonld.py`. `validate.py` finds the files in `shapes/`, `rules/`
   and `queries/` by itself.
6. Run `python scripts/validate.py` to check that everything still parses and
   conforms.
