## Model submission checklist

<!-- Complete all items before requesting a review -->

- [ ] Model file placed in `models/<sector>/<name>.json`
- [ ] `model.TITLE.value` is descriptive
- [ ] `model.AUTHOR.value` contains contributor name
- [ ] `model.DESCRIPTION.value` explains the architecture in 1–2 sentences
- [ ] `model.MODELTYPE.value` is a valid type: `C4` | `ARCHIMATE` | `BPMN_LITE` | `SEQUENCE_DIAGRAM` | `ERD` | `FLOWCHART`
- [ ] All `systems` IDs are unique and uppercase (e.g. `SYS1`, `ACT1`)
- [ ] All `interactions` `FROMID`/`TOID` values reference IDs that exist in `systems`
- [ ] Validated against `schema/revelation-model.schema.json`

## About this model

**Sector / domain:** <!-- e.g. Healthcare, Retail, Technology -->
**Diagram type:** <!-- e.g. C4, ARCHIMATE -->
**Description:** <!-- What does this model show? One or two sentences. -->
**Tested in Revelation:** <!-- Yes / No — did you load this in the app and verify it renders? -->
