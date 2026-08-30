# Validation Report

## Skill contract

Given a named UNESCO World Heritage property, proposed property, or related comparison plus an audience and use brief, create a sourced, modular heritage education package; finish only when the subject's formal status is correct, every requested module is present, the language and learning design fit the audience, and material or time-sensitive claims are supported or transparently qualified.

## Structural validation

- Folder name and frontmatter name match: pass.
- YAML frontmatter contains exactly `name` and `description`: pass.
- Name uses valid lowercase hyphen-case: pass.
- No scaffold placeholders remain: pass.
- Every linked reference exists and has an explicit reading condition: pass.
- UI metadata is valid and the default prompt names the skill: pass.
- Bundled `quick_validate.py` result: `Skill is valid!`

## Behavioral validation

The five positive, three negative, and two edge-case requests in `BEHAVIORAL_TESTS.md` were reviewed against the description, workflow, reference routing, and completion checks.

| Test group | Result | Evidence |
| --- | --- | --- |
| Five positive requests | Pass | Description covers classroom, museum, travel-education, documentary, and comparative World Heritage education outputs. |
| Three nearby negative requests | Pass | Description excludes itineraries, bookings, destination promotion, and unrelated UNESCO programs. |
| Ambiguous landmark status | Pass | Workflow requires verification of the official property and component relationship. |
| No access to current sources | Pass | Workflow prohibits invented current claims and requires qualification, supplied sources, or a limited framework. |

No behavioral case authorizes publication, booking, contact, licensing, filming access, or another external action.

## Quality rubric

| Category | Score | Reason |
| --- | ---: | --- |
| Scope | 2/2 | One recognizable job: modular World Heritage education packages. |
| Triggering | 2/2 | Positive contexts and nearby exclusions are explicit in the description. |
| Workflow | 2/2 | Research, interpretation, audience adaptation, module selection, and verification use concrete decision rules. |
| Output | 2/2 | Requested modules are an output contract; complete-package contents and definition of done are explicit. |
| Resources | 2/2 | Three non-duplicative references support evidence, learning design, and module specifications. |
| Validation | 2/2 | Structural validation and a 10-case behavioral test set are included. |
| Generalization | 2/2 | The workflow is property-, audience-, language-, and format-independent. |
| **Total** | **14/14** | All must-pass checks satisfied. |

## Assumptions and limitations

- The skill defaults to normal automatic discovery and can also be invoked explicitly.
- It requires live or supplied sources for current preservation, access, committee, or management claims.
- It does not include a mapping engine, curriculum-standards database, licensing clearance, or a fixed citation style.
- No license was selected because that choice belongs to the repository owner.
