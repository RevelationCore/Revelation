# Contributing to Revelation

There are two ways to contribute: (a) submit a reference model, or (b) report a bug or suggest a feature.

---

## How to submit a reference model

```
1. Fork this repository
2. Copy reference/Models/Getting Started/basic.json to models/<sector>/<your-model-name>.json
   Example: models/healthcare/patient-journey.json
3. Edit the JSON to represent your architecture
4. Validate your model against the schema: schema/revelation-model.schema.json
5. Open a Pull Request with the title: "Model: <Your Model Title>"
6. Fill in the PR template
```

---

## Model quality checklist

The PR template enforces these checks — complete all before requesting review:

- [ ] `model.TITLE.value` is descriptive and unique
- [ ] `model.AUTHOR.value` contains your name (you will be credited)
- [ ] `model.DESCRIPTION.value` explains the architecture in 1–2 sentences
- [ ] `model.MODELTYPE.value` is one of: `C4`, `ARCHIMATE`, `BPMN_LITE`, `SEQUENCE_DIAGRAM`, `ERD`, `FLOWCHART`
- [ ] All `systems` entries have a unique `ID`, a `TEXT` label, and a valid `TYPE`
- [ ] All `interactions` have `FROMID`/`TOID` values that reference IDs in `systems`
- [ ] The file validates against `schema/revelation-model.schema.json`

---

## Credit

Merged model contributors will be listed in [CONTRIBUTORS.md](CONTRIBUTORS.md). The `AUTHOR` field in your model JSON is displayed in the Revelation app gallery.

---

## Reporting bugs and feature requests

Use [GitHub Issues](../../issues). Bug reports should include steps to reproduce and the model JSON if relevant. Feature discussions belong in [GitHub Discussions](../../discussions).

---

## Code of conduct

This project follows the [Contributor Covenant](https://www.contributor-covenant.org/version/2/1/code_of_conduct/) code of conduct.
