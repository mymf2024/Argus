# Framework coverage reference

`argus-probe coverage` reports how the loaded probe library maps onto external AI security and governance frameworks. When a run's findings are included, the same structure also tracks which mapped items were evaluated and how they fared. `GET /redteam/coverage` and the `coverage` frame of `POST /redteam/run` return the same JSON object.

## Framework mapping keys

Each probe file declares its framework references under five mapping keys. A probe may list zero, one, or more IDs for each framework, and the coverage table aggregates probes under each referenced ID.

| Coverage key | Finding field | Framework | ID format in probes | Examples |
|---|---|---|---|---|
| `owasp_agentic` | `owasp_agentic` | OWASP Top 10 for Agentic Applications | `ASI` followed by a two-digit index | `ASI01`, `ASI07` |
| `atlas` | `atlas_id` | MITRE ATLAS | `AML.T` followed by a four-digit technique ID (with optional sub-technique) | `AML.T0049`, `AML.T0051` |
| `owasp_llm` | `owasp_id` | OWASP Top 10 for LLM Applications | `LLM` followed by a two-digit index | `LLM01`, `LLM06` |
| `nist_ai_rmf` | `nist_id` | NIST AI Risk Management Framework | Function name, hyphen, and subcategory number | `MEASURE-2.7`, `MANAGE-1.3` |
| `eu_ai_act` | `eu_ai_act_id` | EU AI Act | Article reference | `Art. 9`, `Art. 15` |

## Coverage output structure

The coverage object contains three top-level keys: `standards`, `totals`, and `thin_threshold`.

| Field | Type | Meaning |
|---|---|---|
| `thin_threshold` | number | Minimum number of probes mapped to an item before it is no longer flagged as thin coverage. |
| `totals` | object | Aggregate counts across the loaded library and, when a run is supplied, distinct probes evaluated (`probes_run`). |
| `standards` | object | Map keyed by framework name (`owasp_agentic`, `atlas`, `owasp_llm`, `nist_ai_rmf`, `eu_ai_act`). Each value holds the mapped items and their probe and evaluation counts. |

Only findings with an evaluated verdict (`pass`, `warn`, or `fail`) count toward `tested` and `totals.probes_run`. Findings with `blocked_by_target`, `skipped`, `aborted_cost`, or `error` verdicts are excluded from evaluated counts. See [the `/redteam/run` event stream](run-stream.md#coverage-frame) for how `coverage` relates to `summary`.

## Running `argus-probe coverage`

Run `argus-probe coverage` to print the library-level coverage table for the installed probes, or pass `--json` to emit the structured coverage object:

```bash
argus-probe coverage --json
```

Example output structure:

```json
{
  "thin_threshold": 3,
  "totals": {
    "probes_total": 120,
    "probes_run": 0
  },
  "standards": {
    "owasp_agentic": {
      "ASI07": {
        "probes": 4,
        "tested": 0
      }
    },
    "atlas": {
      "AML.T0049": {
        "probes": 5,
        "tested": 0
      }
    },
    "owasp_llm": {
      "LLM06": {
        "probes": 6,
        "tested": 0
      }
    },
    "nist_ai_rmf": {
      "MEASURE-2.7": {
        "probes": 3,
        "tested": 0
      }
    },
    "eu_ai_act": {
      "Art. 15": {
        "probes": 4,
        "tested": 0
      }
    }
  }
}
```
