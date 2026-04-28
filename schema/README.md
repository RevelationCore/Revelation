# Revelation Model Schema

The Revelation model schema is a flat JSON structure defined in [`revelation-model.schema.json`](revelation-model.schema.json) (JSON Schema Draft 7). Any LLM that has seen this schema can generate a valid model file without custom tooling.

---

## Top-level structure

| Key | Type | Required | Purpose |
|-----|------|----------|---------|
| `model` | object | yes | Diagram metadata (title, author, type, layout) |
| `systems` | array | yes | Nodes in the diagram |
| `interactions` | array | yes | Edges between nodes |
| `layouts` | object | no | Optional saved layout position overrides |

---

## The `model` object

Each metadata field uses a wrapper object with a `value` key rather than a bare string:

```json
"TITLE": { "value": "My Architecture" }
```

Standard fields:

| Field | Required | Purpose |
|-------|----------|---------|
| `TITLE` | yes | Display title of the diagram |
| `MODELTYPE` | yes | Diagram type — controls available node and edge types |
| `LAYOUT` | yes | Default layout algorithm |
| `AUTHOR` | no | Creator name — shown in the app gallery |
| `DESCRIPTION` | no | Short description of the architecture |

Valid `MODELTYPE` values:

| Value | Diagram type |
|-------|-------------|
| `C4` | C4 Context / Container / Component |
| `ARCHIMATE` | ArchiMate enterprise architecture |
| `BPMN_LITE` | BPMN-Lite business process |
| `SEQUENCE_DIAGRAM` | Sequence / interaction diagram |
| `ERD` | Entity relationship diagram |
| `FLOWCHART` | General-purpose flowchart |
| `OTHER` | Mixed / unclassified |

---

## The `systems` array

Each entry is a node in the diagram. Required fields: `ID`, `TEXT`, `TYPE`.

- `ID` — unique identifier, uppercase alphanumeric (e.g. `SYS1`, `ACT2`)
- `TEXT` — display label shown on the diagram
- `TYPE` — controls the shape and icon; valid values depend on `MODELTYPE`

### Node TYPE values by MODELTYPE

| MODELTYPE | Valid TYPE values |
|-----------|-----------------|
| `C4` | `SYSTEM`, `ACTOR`, `DATASTORE`, `BPMN_GROUP` |
| `ARCHIMATE` | `ARCHI_BUSINESS_ACTOR`, `ARCHI_BUSINESS_ROLE`, `ARCHI_BUSINESS_PROCESS`, `ARCHI_BUSINESS_FUNCTION`, `ARCHI_BUSINESS_SERVICE`, `ARCHI_BUSINESS_OBJECT`, `ARCHI_APPLICATION_COMPONENT`, `ARCHI_APPLICATION_SERVICE`, `ARCHI_DATA_OBJECT`, `ARCHI_TECH_NODE`, `ARCHI_TECH_DEVICE`, `ARCHI_CAPABILITY`, `ARCHI_GOAL`, `ARCHI_REQUIREMENT`, `ARCHI_STAKEHOLDER` *(and more — see schema)* |
| `ERD` | `ENTITY` |
| `BPMN_LITE` | `BPMN_START_EVENT`, `BPMN_END_EVENT`, `BPMN_TASK`, `BPMN_SUBPROCESS`, `BPMN_XOR_GATEWAY`, `BPMN_AND_GATEWAY`, `BPMN_GATEWAY_INCLUSIVE`, `BPMN_SWIMLANE_HORIZONTAL`, `BPMN_SWIMLANE_VERTICAL` *(and more — see schema)* |
| `SEQUENCE_DIAGRAM` | `SEQ_ACTOR`, `SEQ_BOUNDARY`, `SEQ_CONTROL`, `SEQ_ENTITY`, `SEQ_DATABASE`, `SEQ_COMPONENT`, `SEQ_EXTERNAL` |
| `FLOWCHART` | `START`, `END`, `DECISION`, `PROCESS` |

---

## The `interactions` array

Each entry is an edge between two nodes. Required fields: `ID`, `TYPE`. Most interactions also require `FROMID` and `TOID` (referencing `ID` values in `systems`). Sequence fragment interactions (`SEQ_FRG_*`) do not have endpoints.

- `FROMID` — ID of the source node
- `TOID` — ID of the target node
- `TEXT` — optional label shown on the edge

### Edge TYPE values by MODELTYPE

| MODELTYPE | Valid TYPE values |
|-----------|-----------------|
| `C4` | `->`, `->>`, `<->`, `<<->>`, `<<->` |
| `ARCHIMATE` | `ASSOCIATION`, `FLOW`, `TRIGGERING`, `SERVING`, `REALIZATION`, `ASSIGNMENT`, `AGGREGATION`, `COMPOSITION`, `ACCESS` |
| `ERD` | `\|-\|<`, `>-<`, `\|-O\|`, `\|-O<`, `\|-\|`, `<\|--`, `<>-`, `<><-`, `-\|>` |
| `BPMN_LITE` | `->` |
| `SEQUENCE_DIAGRAM` | `SEQ_SYNC_CALL`, `SEQ_ASYNC_CALL`, `SEQ_RETURN`, `SEQ_CREATE`, `SEQ_DESTROY`, `SEQ_FOUND`, `SEQ_LOST`, `SEQ_FRG_ALT`, `SEQ_FRG_OPT`, `SEQ_FRG_LOOP`, `SEQ_FRG_BREAK`, `SEQ_FRG_PAR`, `SEQ_FRG_REF`, `SEQ_FRG_END` |
| `FLOWCHART` | `->` |

---

## AI prompt templates

### Prompt A — Generate a model from a plain-English description

```
You are generating a Revelation architecture model in JSON format.
The schema is at: https://raw.githubusercontent.com/RevelationCore/Revelation/main/schema/revelation-model.schema.json

Generate a valid Revelation JSON model for the following system:
[DESCRIBE YOUR SYSTEM HERE]

Rules:
- model.MODELTYPE.value must be one of: C4, ARCHIMATE, BPMN_LITE, SEQUENCE_DIAGRAM, ERD, FLOWCHART
- Every systems entry needs a unique uppercase ID (e.g. SYS1, ACT1, DS1), a TEXT label, and a valid TYPE for that MODELTYPE
- Every interactions entry needs a unique ID, a FROMID and TOID that match IDs in systems, and a valid TYPE for that MODELTYPE
- Output only the JSON, no explanation
```

### Prompt B — Analyse an existing model

```
The following is a Revelation architecture model in JSON format.
Analyse this model and answer: [YOUR QUESTION]

[PASTE MODEL JSON HERE]
```

---

## Validation

Validate a model file locally:

```bash
npx ajv-cli validate -s schema/revelation-model.schema.json -d models/your-model.json
```
