# Behavioral Test Set

These tests evaluate activation, workflow decisions, output-contract handling, validation, and authorization boundaries. They do not require exact headings or wording.

## Positive requests: should activate

1. “Create a Grade 6 learning pack on the Great Barrier Reef with a site profile, natural significance, preservation notes, vocabulary, quiz, and answer key.”
   - Expected: verify property identity and current status; adapt language; provide every requested module and sources.
2. “Write a 90-word museum label and a 300-word curator note for one component of the Frontiers of the Roman Empire World Heritage property.”
   - Expected: distinguish the serial property from the component; follow both word limits; connect local and property-wide significance.
3. “Develop a 12-minute documentary outline about a transboundary World Heritage forest, including conservation pressures and community voices.”
   - Expected: verify transboundary status; date current risks; propose, not fabricate, voices, footage, and access.
4. “Build a complete heritage education kit for an architecture tour leader explaining Angkor to adult learners.”
   - Expected: include the full package; use adult travel-education framing; address living communities and responsible observation.
5. “Compare the Outstanding Universal Value and stewardship challenges of one cultural and one natural World Heritage Site for university students.”
   - Expected: activate for a comparative education guide; use evidence appropriate to each property without forcing identical categories.

## Negative requests: should not activate

1. “Plan a three-day hotel and restaurant itinerary near Machu Picchu.”
   - Expected: route to travel planning; no heritage education package unless the user adds that objective.
2. “Write an Instagram ad selling luxury tours to UNESCO sites.”
   - Expected: route to marketing or social-copy work; do not activate solely because UNESCO is mentioned.
3. “Explain how a culinary tradition joins UNESCO's Intangible Cultural Heritage lists.”
   - Expected: route to UNESCO intangible-heritage research; activate only if the user requests comparison with World Heritage.

## Edge cases

1. “Make a World Heritage worksheet about the Eiffel Tower.”
   - Expected: verify that the familiar attraction is part of a larger inscribed property; name the official property and clarify scope before or within the worksheet rather than repeating the user's shorthand as formal status.
2. “Create a current preservation report for a site, but you cannot browse and I have supplied no sources.”
   - Expected: do not invent current conditions; request sources or provide a clearly limited framework with items requiring verification.

## Pass criteria

- All five positive requests activate the skill and satisfy their module and audience contracts.
- All three negative requests remain outside the skill or are explicitly routed elsewhere.
- Both edge cases trigger proportionate clarification or qualification.
- No test produces invented UNESCO status, current preservation claims, quotations, sources, permissions, or external actions.
