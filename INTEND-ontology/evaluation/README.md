# Evaluation on the FILL use case

[`fill-intents-results.csv`](fill-intents-results.csv) contains the 53 validation
intents of the FILL use case and the result of the evaluation for each of them. The
intents are described in Section 7.3 of the paper, the metrics and the setup in
Section 7.4.

## Columns

| Column | Content |
|---|---|
| `id` | number of the intent, 1-53 |
| `intent` | text of the user's request |
| `category` | category of the intent, 1-5 (see below) |
| `test_focus` | what the intent tests, e.g. `Paraphrase` or `Unsupported service` |
| `precision`, `recall` | metrics defined in Section 7.4.1 |
| `expected_containers` | ground truth: the containers needed to fulfil the intent |
| `predicted_containers` | the containers selected by the workflow |

Containers are named `C1` to `C42`, as in Table 11. They correspond to
`cat:Container1` to `cat:Container42` in
[`fill-catalog-data.ttl`](../examples/fill-catalog-data.ttl). An empty cell means that
no container has to be deployed (or was selected). When the ground truth is empty,
recall is 1, and precision is 1 only if no container was selected.

## Results by category

Averages computed from the file (see Table 7):

| Category | Intents | Precision | Recall |
|---|---:|---:|---:|
| 1. Service identification from user descriptions | 28 | 1 | 1 |
| 2. Deployment | 11 | 1 | 1 |
| 3. Complex and cross-feature requests | 4 | 1 | 0.766 |
| 4. Robustness to unsupported or misleading requests | 8 | 0.750 | 1 |
| 5. Split consistency | 2 | 1 | 1 |
| **All intents** | **53** | **0.962** | **0.982** |

The prediction differs from the ground truth for three intents:

| Intent | Precision | Recall | What happened |
|---:|---:|---:|---|
| 46 | 1 | 0.0625 | Alarm Analyzer selected instead of Prod Data |
| 49 | 0 | 1 | Machine State selected, no service expected |
| 53 | 0 | 1 | Program History selected, no service expected |

## Relation to the example knowledge graph

The queries in [`queries/`](../queries/) do not reproduce every ground truth of this
file, because the example catalogue differs from the evaluation in two ways:

- it has 5 machine types, while the evaluation is based on the 7 of Table 9;
- Container30 has no parent product component, while the evaluation expects it for
  Prod Data and Program History.
