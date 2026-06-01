# Revelation Model Schema

The Revelation model schema is a flat JSON structure defined in [`revelation-model.schema.json`](revelation-model.schema.json) (JSON Schema Draft 7). Any LLM that has seen this schema can generate a valid model file without custom tooling.

## Files

- `revelation-model.schema.json` — Draft-07 schema for model JSON. Declares its semantic version in the top-level `version` field.
- `README.md` — versioning policy, version history, authoring workflow for agents, and AI prompt templates.

---

## Top-Level Structure

| Key | Type | Required | Purpose |
|-----|------|----------|---------|
| `model` | object | yes | Diagram metadata (title, author, type, layout) |
| `systems` | array | yes | Nodes in the diagram |
| `interactions` | array | yes | Edges between nodes |
| `layouts` | object | no | Optional saved layout position overrides |

---

## The `model` Object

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
| `AUTHOR` | no | Creator name |
| `DESCRIPTION` | no | Short description of the architecture |
| `LAYOUTOPTION` | no | Key of a `layouts` entry to auto-select on load |

Additional arbitrary metadata fields are allowed under the same `{ "value": "…" }` wrapper shape.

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

## The `systems` Array

Each entry is a node in the diagram. Required fields: `ID`, `TEXT`, `TYPE`.

- `ID` — unique identifier, uppercase alphanumeric (e.g. `SYS1`, `ACT2`)
- `TEXT` — display label shown on the diagram
- `TYPE` — controls the shape and icon; valid values depend on `MODELTYPE`

The generic `GROUP` type is available in every `MODELTYPE`.

### Node TYPE values by MODELTYPE

| MODELTYPE | Valid TYPE values |
|-----------|-----------------|
| `C4` | `SYSTEM`, `ACTOR`, `DATASTORE`, `GROUP` |
| `ERD` | `ENTITY`, `GROUP` |
| `FLOWCHART` | `START`, `END`, `DECISION`, `PROCESS`, `GROUP` |
| `BPMN_LITE` | `BPMN_START_EVENT`, `BPMN_TIMER_START_INTERRUPTING`, `BPMN_MESSAGE_START_INTERRUPTING`, `BPMN_INTERMEDIATE_EVENT`, `BPMN_END_EVENT`, `BPMN_TASK`, `BPMN_SUBPROCESS`, `BPMN_XOR_GATEWAY`, `BPMN_GATEWAY_EXCLUSIVE_PLAIN`, `BPMN_GATEWAY_INCLUSIVE`, `BPMN_AND_GATEWAY`, `BPMN_DATA_STORE`, `BPMN_DATA_OBJECT`, `GROUP`, `BPMN_SWIMLANE_HORIZONTAL`, `BPMN_SWIMLANE_VERTICAL` |
| `SEQUENCE_DIAGRAM` | `SEQ_ACTOR`, `SEQ_BOUNDARY`, `SEQ_CONTROL`, `SEQ_ENTITY`, `SEQ_DATABASE`, `SEQ_COMPONENT`, `SEQ_EXTERNAL`, `GROUP` |
| `ARCHIMATE` | `ARCHI_BUSINESS_ACTOR`, `ARCHI_BUSINESS_ROLE`, `ARCHI_BUSINESS_COLLABORATION`, `ARCHI_BUSINESS_INTERFACE`, `ARCHI_BUSINESS_PROCESS`, `ARCHI_BUSINESS_FUNCTION`, `ARCHI_BUSINESS_INTERACTION`, `ARCHI_BUSINESS_EVENT`, `ARCHI_BUSINESS_SERVICE`, `ARCHI_BUSINESS_OBJECT`, `ARCHI_APPLICATION_COMPONENT`, `ARCHI_APPLICATION_COLLABORATION`, `ARCHI_APPLICATION_INTERFACE`, `ARCHI_APPLICATION_PROCESS`, `ARCHI_APPLICATION_FUNCTION`, `ARCHI_APPLICATION_INTERACTION`, `ARCHI_APPLICATION_EVENT`, `ARCHI_APPLICATION_SERVICE`, `ARCHI_DATA_OBJECT`, `ARCHI_TECH_NODE`, `ARCHI_TECH_DEVICE`, `ARCHI_SYSTEM_SOFTWARE`, `ARCHI_TECH_COLLABORATION`, `ARCHI_TECH_INTERFACE`, `ARCHI_TECH_PROCESS`, `ARCHI_TECH_FUNCTION`, `ARCHI_TECH_INTERACTION`, `ARCHI_TECH_EVENT`, `ARCHI_TECH_SERVICE`, `ARCHI_COMMUNICATION_NETWORK`, `ARCHI_ARTIFACT`, `ARCHI_EQUIPMENT`, `ARCHI_FACILITY`, `ARCHI_MATERIAL`, `ARCHI_PATH`, `ARCHI_LOCATION`, `ARCHI_CAPABILITY`, `ARCHI_RESOURCE`, `ARCHI_VALUE_STREAM`, `ARCHI_COURSE_OF_ACTION`, `ARCHI_WORK_PACKAGE`, `ARCHI_IMPLEMENTATION_EVENT`, `ARCHI_DELIVERABLE`, `ARCHI_OUTCOME`, `ARCHI_GOAL`, `ARCHI_REQUIREMENT`, `ARCHI_CONSTRAINT`, `ARCHI_PRINCIPLE`, `ARCHI_DRIVER`, `ARCHI_ASSESSMENT`, `ARCHI_GAP`, `ARCHI_PLATEAU`, `ARCHI_VALUE`, `ARCHI_MEANING`, `ARCHI_REPRESENTATION`, `ARCHI_PRODUCT`, `ARCHI_CONTRACT`, `ARCHI_STAKEHOLDER`, `GROUP` |
| `OTHER` | All types from all model types combined |

---

## The `interactions` Array

Each entry is an edge between two nodes. Required fields: `ID`, `TYPE`. Most interactions also require `FROMID` and `TOID` (referencing `ID` values in `systems`). Sequence fragment interactions (`SEQ_FRG_*`) do not have endpoints.

- `FROMID` — ID of the source node
- `TOID` — ID of the target node
- `TEXT` — optional label shown on the edge

### Edge TYPE values by MODELTYPE

| MODELTYPE | Valid TYPE values |
|-----------|-----------------|
| `C4` | `->`, `->>`, `<->`, `<<->>`, `<<->` |
| `ERD` | `\|-\|<`, `>-<`, `\|-O\|`, `\|-O<`, `\|-\|`, `<\|--`, `<>-`, `<><-`, `-\|>` |
| `FLOWCHART` | `->` |
| `BPMN_LITE` | `->` |
| `ARCHIMATE` | `ASSOCIATION`, `FLOW`, `TRIGGERING`, `SERVING`, `REALIZATION`, `ASSIGNMENT`, `AGGREGATION`, `COMPOSITION`, `ACCESS` |
| `SEQUENCE_DIAGRAM` | `SEQ_SYNC_CALL`, `SEQ_ASYNC_CALL`, `SEQ_RETURN`, `SEQ_CREATE`, `SEQ_DESTROY`, `SEQ_FOUND`, `SEQ_LOST`, `SEQ_FRG_ALT`, `SEQ_FRG_OPT`, `SEQ_FRG_LOOP`, `SEQ_FRG_BREAK`, `SEQ_FRG_PAR`, `SEQ_FRG_REF`, `SEQ_FRG_END` |
| `OTHER` | All types from all model types combined |

---

## Versioning

The schema follows [semantic versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`):

| Bump | Meaning | Examples |
|------|---------|---------|
| MAJOR | Breaking change for existing models | Remove a `MODELTYPE`, rename a `SYSTEMTYPE` / `INTERACTIONTYPE`, rename or remove a required field, tighten validation, add a new required field |
| MINOR | Backwards-compatible addition | Add a new `MODELTYPE`, add a `SYSTEMTYPE` / `INTERACTIONTYPE`, add optional fields, loosen validation |
| PATCH | No semantic change | Documentation fixes, `$comment` text, formatting, reordering enums |

The current version is declared in the schema's top-level `version` field. When making a change, bump that field in the same commit as the schema edit and add a new entry to the Version History table below.

### Version History

| Version | Date | Type | Summary |
|---------|------|------|---------|
| 1.0.0 | 2026-05-20 | — | Initial versioned release. Defines `model`, `systems`, `interactions`, optional `layouts`. Per-`MODELTYPE` enum constraints for systems and interactions. Reserved `_src_*` property namespace for the Mermaid / PlantUML migration importer. |

---

## Authoring Workflow For Agents

1. Pick the model type first.
2. Build `model` metadata with at least:
   - `TITLE`
   - `MODELTYPE`
   - `LAYOUT`
3. Create `systems` entries with required fields:
   - `ID` (non-empty, unique in the file)
   - `TEXT`
   - `TYPE` (must match the selected model type)
4. Create `interactions` entries:
   - Always require `ID` and `TYPE`.
   - For non-sequence models, also require `FROMID` and `TOID`.
   - For sequence models:
     - Message types require `FROMID` and `TOID`.
     - Fragment types (`SEQ_FRG_*`) must omit `FROMID` and `TOID`.
5. Add optional metadata fields on systems/interactions as scalar values (`string`, `number`, `boolean`, or `null`).
6. If you include saved layouts, use the `layouts` object shape:
   - `layouts.<name>.systems.<systemId>.isSelected`
   - `layouts.<name>.systems.<systemId>.geometry` (`x`, `y`, `width`, `height`) or `null`
   - `layouts.<name>.edges.<interactionId>.isSelected`
   - Optional `layouts.<name>.isHydrated`
7. If you want a saved layout auto-selected on load, set `model.LAYOUTOPTION.value` to an existing `layouts` key.

---

## Notes On Validation Coverage

The schema enforces structure and enum correctness, but two checks must be run separately:

- **Uniqueness**: all `systems[*].ID` values must be unique; all `interactions[*].ID` values must be unique.
- **Referential integrity**: every `FROMID`/`TOID` (when present) must reference an existing `systems[*].ID`.

---

## Reserved Property Namespace

Property keys with the prefix `_src_` on `systems` and `interactions` extras are reserved for the Mermaid / PlantUML migration importer. They preserve the original source format, kind, and token so a round-trip recovers identifiers and types exactly. Do not author these by hand.

---

## Minimal Model Template

```json
{
  "model": {
    "TITLE": { "value": "Example Model" },
    "MODELTYPE": { "value": "C4", "inputType": "select", "refData": "MODELTYPE" },
    "LAYOUT": { "value": "HorizontalFlow", "inputType": "select", "refData": "LAYOUTTYPE" }
  },
  "systems": [
    { "ID": "SYS1", "TEXT": "System 1", "TYPE": "SYSTEM" },
    { "ID": "SYS2", "TEXT": "System 2", "TYPE": "SYSTEM" }
  ],
  "interactions": [
    { "ID": "INT1", "FROMID": "SYS1", "TOID": "SYS2", "TYPE": "->", "TEXT": "Calls" }
  ]
}
```

## Sequence Fragment Example

```json
{
  "ID": "FRG1",
  "TYPE": "SEQ_FRG_LOOP",
  "TEXT": "retry up to 3 times"
}
```

No `FROMID` or `TOID` is allowed on fragment interactions.

---

## Validation

Validate a model file locally:

```bash
npx ajv-cli validate -s schema/revelation-model.schema.json -d models/your-model.json
```

---

## AI Prompt Templates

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
