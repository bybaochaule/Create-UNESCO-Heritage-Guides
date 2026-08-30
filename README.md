# Create UNESCO Heritage Guides

`create-unesco-heritage-guides` helps an AI agent produce evidence-based educational packages about UNESCO World Heritage properties for teachers, students, museums, travel educators, and documentary creators.

It turns a property name and audience brief into a modular guide that can include a verified site profile, historical and map context, cultural or natural significance, preservation notes, timeline, key facts, glossary, quiz and answer key, discussion prompts, learning activities, a documentary outline, a museum label, and source notes.

## Realistic example request

> Create a classroom-ready heritage education kit about the Historic Centre of Florence for Grade 8 social studies. Include a verified site profile, map context, a concise timeline, cultural significance, current preservation challenges, eight glossary terms, a 10-question quiz with answer key, three discussion prompts, one 45-minute source-based activity, a five-minute documentary outline, and a 120-word museum label. Use accessible English, distinguish official UNESCO facts from interpretation, include community perspectives where sources support them, and cite the official UNESCO record plus credible historical and conservation sources.

The skill interprets this request as an audience-specific package, verifies the property's formal status and current claims, selects the requested modules, adapts language and assessment difficulty, and validates factual consistency before delivery.

## Package contents

- `create-unesco-heritage-guides/SKILL.md` — the agent workflow and completion contract.
- `create-unesco-heritage-guides/agents/openai.yaml` — optional interface metadata.
- `create-unesco-heritage-guides/references/evidence-and-heritage-ethics.md` — source hierarchy, preservation currency, and cultural safeguards.
- `create-unesco-heritage-guides/references/audience-and-learning-design.md` — audience adaptation and assessment/activity design.
- `create-unesco-heritage-guides/references/deliverable-modules.md` — specifications for each guide module.
- `BEHAVIORAL_TESTS.md` — positive, negative, and edge-case regression tests.

## Use

Install the `create-unesco-heritage-guides` folder using the current skill-installation method supported by your agent environment. Invoke it explicitly as `$create-unesco-heritage-guides`, or let a compatible agent select it from the description when a request matches.

## Boundaries

This skill creates educational heritage content. It does not handle bookings, ordinary itineraries, destination marketing, or unsupported claims about UNESCO status. Current preservation and visitor-access information requires current source access. It does not grant image, map, footage, logo, or archival reuse rights.

## GitHub metadata

- Repository name: `create-unesco-heritage-guides`
- Description: `Create evidence-based UNESCO World Heritage education packages for classrooms, museums, travel educators, and documentary creators.`
- Topics: `agent-skills`, `skill-md`, `unesco`, `world-heritage`, `heritage-education`, `museum-education`, `classroom-resources`, `documentary-research`
- Suggested first release: `v1.0.0`
- Validated environment: Codex skill package validator and manual behavioral contract review

No license has been selected. Choose and add a license before public redistribution.
