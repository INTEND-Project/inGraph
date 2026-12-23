# INTEND Ontology

The INTEND ontology describes intent-based data operations in the computing
continuum: who expresses an intent, what the intent asks for, and which
applications and resources fulfil it. It is written in OWL 2 (Turtle) and comes
with SHACL shapes, SHACL rules, SPARQL queries and example knowledge graphs from
three use cases: FILL, Telenor and GATE.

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
    tio-reference.ttl              local stub of the TM Forum TIO terms used here (see the note in the file)
extensions/
  intend-fill-extension.ttl        Machine, MachineType, Service, ProductComponent, Container (Figure 4)
  intend-telenor-extension.ttl     EdgeCluster, NetworkLink (Telenor Nordic edge network)
  intend-gate-extension.ttl        Microservice, KafkaTopic, Parameter (GATE Institute LiDAR/traffic pipeline)
shapes/                            SHACL shapes, one file per module and per extension
rules/
  intend-fill-rules.ttl            SHACL rules R1a, R1b, R2 and constraints C1-C4 on the FILL intents (Table 2)
examples/
  fill-catalog-data.ttl            real FILL catalogue: 5 machine types, 12 services, 13 product components, 42 containers
  fill-instance-data.ttl           users, the machines they own, the workflow and 10 example intents
  telenor-network-data.ttl         40 edge clusters (Denmark, Finland, Sweden, Norway) and 780 measured network links
  gate-microservices-data.ttl      16 Kubernetes/Helm microservices, 18 Kafka topics, 219 configuration parameters (Sofia)
queries/
  NN-*.rq                          18 SPARQL queries, one per file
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
   graph (about 11,500 triples) and validates it with `pyshacl` against the shapes in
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
- For each of the 24 files, the script parses the JSON-LD back and checks that the
  graph is isomorphic to the Turtle one.
- Running the SHACL validation on the JSON-LD files alone gives the same number of
  triples and the same result as on the Turtle files.

`jsonld/ontology/up/` and `jsonld/examples/fill-merged-data.jsonld` (FILL catalogue
and instance data in one file) are not written by the script: update them by hand
when their sources change.

## Querying the data (SPARQL)

Every file in `queries/` is a complete SPARQL 1.1 query, prefixes included. It runs
on any engine: `scripts/validate.py --queries`, `rdflib`, Apache Jena/Fuseki,
GraphDB and so on.

| Queries | Data | Topic |
|---|---|---|
| 01-09, 17, 18 | FILL | competency questions and intent lifecycle; 17 and 18 are Listing 1(b) and 1(c) |
| 10, 11, 15, 16 | Telenor | Resource competency questions, which FILL has no data for |
| 12 | Telenor | network links without a measured bandwidth or packet error rate |
| 13, 14 | GATE | Kafka topics without a producer or a consumer; explicit `intend:dependsOn` compared with the dependencies implied by the topics |

### Competency questions and where they are answered

The numbers are those of Section 3. The FILL rows correspond to Table 2; the Telenor
rows are additional.

| Group | Competency question | Answered by | Data |
|---|---|---|---|
| Intents and the cloud continuum | 1. Performance requirements with cost-constrained edge and cloud resources | not covered by the example data | |
| | 2. Adapting to changing network conditions | not covered by the example data | |
| | 3. Deploying AI inference under time and energy constraints | not covered by the example data | |
| Resource | Machines owned by a user and their type | query 05 | FILL |
| | 1. Clusters with the most GPUs and CPUs | query 10 | Telenor |
| | 2. Most energy-efficient cluster | not covered by the example data | |
| | 3. Latency between two clusters | query 15 | Telenor |
| | 4. Clusters with the required bandwidth (> 20 Tbit/s) | query 16 | Telenor |
| | 5. Resources that use renewable energy | query 11 | Telenor |
| Application | 1. Applications that can run on a resource | query 17 (Listing 1(b)), query 01 | FILL |
| | 2. Deployments that satisfy a latency constraint | not covered by the example data | |
| | 3. Dependencies between applications | queries 02 and 09 | FILL |
| | 4. Energy consumption of deployment strategies | not covered by the example data | |
| Intent translation | 1. From an intent to deployment decisions | query 18 (Listing 1(c)), query 03, rule R2 | FILL |
| | 2. Trade-offs between performance, cost and sustainability | not covered by the example data | |
| | 3. Feasibility of an intent | query 04, rules R1a and R1b | FILL |
| Intent lifecycle | Owner, handler and derivation of each intent; reports; components of the Workflow | queries 06, 07 and 08; `shapes/` | FILL |

## SHACL rules and constraints (`rules/`)

`rules/intend-fill-rules.ttl` contains the rules and constraints listed in Table 2:

| Name | Type | What it does |
|---|---|---|
| R1a | rule | the intent is feasible: the service is offered for the type of the machine (`rule:feasibleOn`) |
| R1b | rule | the intent is not feasible: the service is not offered for that type (`rule:infeasibleOn`) |
| R2 | rule | the containers the intent needs on its machine (`rule:needsContainer`) |
| C1 | constraint | a system intent refers to a service and to a machine owned by the user it comes from |
| C2 | constraint | the service is offered for the type of the machine |
| C3 | constraint | no deployed container is superfluous or unavailable for the type of the machine |
| C4 | constraint | no needed container is missing |

A *system intent* is an intent that deploys (`intend:deploys`) at least one container.

The rules use SHACL Advanced Features (`pyshacl` with `advanced=True`). The
constraints are standard SHACL-SPARQL and do not depend on the rules, so they also
work when `jsonld/rules/intend-fill-rules.jsonld` is loaded into inGraph together with
the shapes.

## Evaluation results (`evaluation/`)

[`evaluation/fill-intents-results.csv`](evaluation/fill-intents-results.csv) lists the 53
validation intents of the FILL use case (Section 7.3). For each one it gives the
category, the expected and the predicted containers, and precision and recall
(Section 7.4). The [evaluation README](evaluation/README.md) describes the columns and
summarises the results by category.

## Modelling decisions

Every choice that is not obvious is explained **in the file itself**, in a comment
next to the axiom or in the header. The main ones are:

**Core ontology**

- **`ontology/external/tio-reference.ttl`**: why TIO is a local stub and not an
  `owl:imports` of the TM Forum files, which require a membership, and how to replace
  it if you have the official files.
- **`ontology/modules/intend-resource.ttl`** and **`intend-application.ttl`**: the
  relation between applications and resources is described from both sides in Sections
  5.1.3 and 5.1.4. It is encoded as a pair of inverse properties, `intend:executesOn`
  and `intend:hosts` (Section 6.2).
- **`ontology/modules/intend-intent.ttl`**: why `intend:hasTarget` and
  `intend:hasCondition` have no `rdfs:domain`. They can be attached to an intent or to
  one of its expectations (Figure 3). The cardinalities are in
  `shapes/intend-shapes-intent.ttl`.
- **`shapes/intend-shapes-resource.ttl`**: why the cardinality of `intend:consistsIn`
  in Figure 2 (one or more business resources, zero or more customer resources) is not
  checked on every `Resource`, but only on the top-level resource pool of a
  deployment. `data:FillContinuum` in `examples/fill-instance-data.ttl` is an example.

**FILL**

- **`extensions/intend-fill-extension.ttl`**: why `fill:MachineType` is distinct from
  `fill:Machine`. The first is a catalogue entry, with its own services and
  containers; the second is a unit owned by a customer, such as MA-01.
  `fill:hasAvailableContainer` is asserted and not derived from the other properties,
  because the source lists containers that the chain service, product component,
  container does not reach.
- **`rules/intend-fill-rules.ttl`**: how the user, the machine and the service of an
  intent are found without adding anything to the extension or to the example data.
  The machine is recognised by its label (e.g. "MA-01") in the text of the Target,
  which is the only place where the data record it.
- **`examples/fill-catalog-data.ttl`**: the catalogue comes from a real FILL knowledge
  graph. The header lists the anomalies of the source and how they were handled,
  without inventing the missing data.
- **`examples/fill-instance-data.ttl`**: which data come from the paper (users and
  machines, Figure 5) and which are illustrative: the roles and permissions of Pablo,
  Mary and Amira, and the types of MA-02 and MA-04, because the catalogue has no
  Machine6 and Machine7. The containers of the example intents are computed from the
  real catalogue.

**Telenor**

- **`extensions/intend-telenor-extension.ttl`**, classes: `telenor:EdgeCluster` is a
  subclass of both `intend:EdgeDevice` (its position in the continuum) and
  `intend:BusinessResource` (who provides it). `telenor:NetworkLink` is not an
  `intend:Resource`: a link does not host other entities, as a `sosa:Platform` does,
  and `intend:consistsIn` expresses composition, not network adjacency.
- **`extensions/intend-telenor-extension.ttl`**, datatype properties:
  `telenor:latencyMs`, `telenor:bandwidthTbps` and the others are independent
  properties. `intend:hasLatency` and `intend:requiresBandwidth` have
  `intend:Application` as their domain, so reusing them would imply that every network
  link is an application.
- **`examples/telenor-network-data.ttl`**: in the source, 40 links have no measured
  bandwidth and 34 have no packet error rate. The missing values are left out, not
  replaced with zero. Query 12 lists these links.

**GATE**

- **`extensions/intend-gate-extension.ttl`**: `gate:Microservice` uses
  `intend:dependsOn` directly, because its domain and range already fit.
  `gate:KafkaTopic` is a class, while topics are plain strings in the source, so that
  producers and consumers can be queried (queries 13 and 14).
- **`examples/gate-microservices-data.ttl`**: some parameters have several
  descriptions (up to 6), because the source merges those of parameters with the same
  name; all of them are kept. Two pairs of topic names differ only slightly
  (`object_in_zone_detection` and `object_in_zone_detections`, `traffic_jam_detector`
  and `traffic_jam_detections`) and are kept as distinct topics. The second pair
  explains the only case in which the explicit dependencies and those implied by the
  topics disagree (query 14).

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

## Known limitations

- **TIO**: the `tio-ref:` namespace in `ontology/external/tio-reference.ttl` is a
  best-effort local reconstruction, not the official TM Forum TIO v3.6.0, which cannot
  be freely redistributed.
- **Performance values**: `intend:Throughput`, `intend:Latency`, `intend:Bandwidth`
  and the other performance classes are defined in the ontology but not used in the
  FILL example, because the validation in Section 7 is about selecting services and
  containers.
- **FILL catalogue**: as in the source, Container30 has no parent product component,
  and the services Data Xplorer and Thermo Stability require no component. The
  queries therefore never return Container30, while the evaluation expects it for Prod
  Data and Program History (see the [evaluation README](evaluation/README.md)).
- **FILL users**: the catalogue is real, but the knowledge graph provided by FILL does
  not include customers. Pablo, Mary, Amira and their machines are an illustrative
  example based on Figure 5.
- **Telenor**: the data describe the infrastructure only, without users, intents or
  deployed applications. The source gives no currency or unit for
  `telenor:costOfCompute`, so use it only to compare clusters with each other.
- **GATE**: the data describe the microservices only, without users or intents.
  `gate:chartRepository` is present for 8 of the 16 microservices, the same ones that
  another microservice depends on. The Kubernetes CPU and memory requests and limits
  are the same for all 16. `gate:dataType` contains the Python type annotation of the
  source (e.g. `"Union[int, NoneType]"`), not an XSD datatype.
