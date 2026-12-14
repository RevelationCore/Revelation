# Revelation

**The architecture model format your AI can read, write, and reason about.**

![License](https://img.shields.io/badge/license-Apache%202.0-blue) ![Models](https://img.shields.io/badge/reference%20models-55%2B-brightgreen) ![Schema](https://img.shields.io/badge/schema-v2.0.0%20(Draft%207)-orange)

---

## What it is

Revelation converts a structured JSON model into architecture diagrams across multiple frameworks: C4, ArchiMate, BPMN-Lite, Sequence, ER, and Flowchart. The model lives in a flat JSON file in your repo — no proprietary format, no login, no data leaves your machine. Because it is plain JSON, any LLM can generate, analyse, or transform a Revelation model without custom tooling.

---

## The JSON model

```json
{
  "model": {
    "TITLE": { "value": "Basic Start Model" },
    "AUTHOR": { "value": "Steve White", "readOnly": "true" },
    "MODELTYPE": { "value": "C4", "inputType": "select", "refData": "MODELTYPE" },
    "DESCRIPTION": {
      "value": "Basic starter model demonstrating simple systems and interactions",
      "inputType": "textarea"
    },
    "LAYOUT": { "value": "Drag&Drop", "inputType": "select", "refData": "LAYOUTTYPE" }
  },
  "systems": [
    { "ID": "SYS1", "TEXT": "System 1", "TYPE": "SYSTEM" },
    { "ID": "SYS2", "TEXT": "System 2", "TYPE": "SYSTEM" },
    { "ID": "ACT1", "TEXT": "Actor 1",  "TYPE": "ACTOR" },
    { "ID": "DS1",  "TEXT": "Datastore 1", "TYPE": "DATASTORE" }
  ],
  "interactions": [
    { "ID": "INT1", "FROMID": "SYS1", "TOID": "SYS2", "TEXT": "Order",          "TYPE": "->" },
    { "ID": "INT2", "FROMID": "ACT1", "TOID": "SYS1", "TEXT": "Customer Order", "TYPE": "->" },
    { "ID": "INT3", "FROMID": "SYS1", "TOID": "DS1",  "TEXT": "Data",           "TYPE": "->" }
  ]
}
```

Drag this file into [Revelation](https://revelationcore.com/app/index.html) and it renders as a C4 diagram instantly.

<!-- screenshot: c4-basic-start-model.png -->

---

## Schema overview

| Key | Purpose |
|-----|---------|
| `model` | Diagram metadata: title, author, type, description, layout |
| `systems` | Nodes — actors, systems, datastores, processes, entities |
| `interactions` | Edges — directed or bidirectional relationships between nodes |
| `layouts` | Optional legacy saved-layout position overrides |
| `views` | Optional named views: each a scope over the model with its own layout, positions and presentation |
| `activeView` | Optional key of the view selected on load |

The schema is versioned (currently 2.0.0); see [`schema/README.md`](schema/README.md) for the full field reference and version history. The master copy of the schema lives with the Revelation Modeller app: change it there, then copy both files in `schema/` here unchanged.

---

## Supported diagram types

- **C4** — Context, Container, Component views
- **ARCHIMATE** — Enterprise architecture layers (Business, Application, Technology)
- **BPMN_LITE** — Business process flows with swimlanes, gateways, and events
- **SEQUENCE_DIAGRAM** — Message sequence and interaction diagrams
- **ERD** — Entity relationship diagrams
- **FLOWCHART** — General-purpose flow diagrams

---

## Quick start

```
1. Copy reference/models/getting-started/basic.json from this repo
2. Edit the JSON to describe your system
3. Open https://revelationcore.com/app/index.html and drag the file in
```

---

## AI integration

Because the model is flat JSON, any LLM can generate valid Revelation models. See the [`schema/`](schema/) folder for the formal JSON Schema and copy-paste AI prompts in [`schema/README.md`](schema/README.md).

---

## Reference models

This repository contains 55+ curated reference models in [`reference/models/`](reference/models/), covering sector models (Education, Retail, Manufacturing, Travel, Legal, Public Sector), diagram type examples (ArchiMate, BPMN-Lite, Sequence, ER, Flowchart), view demonstrations, a routing test suite, and tutorial models. Vendor and product names in the models are fictional. Community-contributed models live in [`models/`](models/).

---

## Contributing

To contribute a reference model or report an issue, see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

Apache 2.0 — see [LICENSE](LICENSE).
