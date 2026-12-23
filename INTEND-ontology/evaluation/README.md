# Evaluation on the FILL use case

[`fill-intents-results.csv`](fill-intents-results.csv) contains the 53 validation
intents of the FILL use case and the result of the evaluation for each of them. The
intents are described in Section 7.3 of the paper, the metrics and the setup in
Section 7.4.

## Columns

| Column | Content |
|---|---|
| `#` | number of the intent, 1-53 |
| `intent` | text of the user's request |
| `Category` | category of the intent, 1-5 (see below) |
| `Test Focus` | what the intent tests, e.g. `Paraphrase` or `Unsupported service` |
| `validate_service` | 1.0 if the workflow identified the right service, 0.0 otherwise |
| `precision`, `recall` | metrics on the containers, defined in Section 7.4.1 |
| `expected` | ground truth: the containers needed to fulfil the intent |
| `predicted` | the containers selected by the workflow |

`expected` and `predicted` are strings of 42 digits, one for each container from C1 to
C42 of Table 11: 1 means that the container is deployed, 0 that it is not. They
correspond to `cat:Container1` to `cat:Container42` in
[`fill-catalog-data.ttl`](../examples/fill-catalog-data.ttl). When the ground truth is
empty, recall is 1, and precision is 1 only if no container was selected.

The file is a spreadsheet export, so:

- decimals use a comma, and `0,062` is 1/16 rounded;
- leading zeros are missing: pad the value with zeros on the left to 42 digits. For
  example, `10000000000000` is C29, and `0` means no container;
- some values are shortened to scientific notation. They stand for these containers:

| Intent | Value in the file | Containers |
|---|---|---|
| 5 | `1,10E+31` | C11, C12, C15, C16, C17, C18, C21, C22 |
| 6, 43 | `1,10E+31` | C11, C12, C17, C21 |
| 11, 23 | `1,10E+19` | C23, C24 |
| 12, 21, 22, 49 (predicted) | `1,00E+19` | C23 |

For intents 5, 6 and 43 the export lost some digits: their containers are derived from
the requested service and the machine type.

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

The predicted containers differ from the ground truth for three intents:

| Intent | Precision | Recall | What happened |
|---:|---:|---:|---|
| 46 | 1 | 0.0625 | Alarm Analyzer selected instead of Prod Data |
| 49 | 0 | 1 | Machine State selected, no service expected |
| 53 | 0 | 1 | Program History selected, no service expected |

`validate_service` is 0.0 for these three and for intents 14, 15, 51 and 52. In those four
no container is expected and none was selected, so precision and recall are 1.

## Relation to the example knowledge graph

The queries in [`queries/`](../queries/) do not reproduce every ground truth of this
file, because the example catalogue differs from the evaluation in two ways:

- it has 5 machine types, while the evaluation is based on the 7 of Table 9;
- Container30 has no parent product component, while the evaluation expects it for
  Prod Data and Program History.
