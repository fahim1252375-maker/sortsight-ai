# Arbiter Hacks V1 — Theme Track Submission Notes

## Recommended track fit

**Theme Track: Rethinking Waste** is the strongest fit for SortSight AI because waste sorting and material recovery are the product's central purpose, not an added feature. Confirm that this is the track selected on the participant registration before final submission; the event allows only one track per participant.

## The specific waste problem

Material Recovery Facilities (MRFs) must make fast decisions about incoming items, but a material label alone is not enough. An item may be made from a recyclable polymer and still be rejected by a facility because it is food-soiled, multi-layered, outside the facility's acceptance rules, or mixed with another material. Batteries, e-waste, sharps, and chemical containers also need careful escalation rather than being sent into an ordinary material stream.

When these decisions are inconsistent, usable material can be lost to residue, contaminated bales can be downgraded, and hazardous items can enter equipment or work areas that are not designed to handle them.

## How SortSight AI addresses it

SortSight AI connects visual material assessment to operational decisions:

1. **Identify and localize items.** The inspection flow returns material labels, confidence values, object regions, and explanatory cues. It can use the server-side Gemini vision provider when configured, or a clearly identified deterministic offline heuristic fallback.
2. **Separate identity from acceptance.** The policy resolver evaluates a detected material against facility and regional rules. Sample policies are labelled as samples and are not represented as verified legal requirements.
3. **Assess contamination and hazards.** The workflow records contamination indicators and raises review alerts for potentially hazardous categories. A visual prediction is not a chemical test or a guarantee that an item is safe.
4. **Route uncertain cases to people.** Low-confidence results and flagged cases can be inspected and corrected through the human review workflow. Corrections are audit-logged and gated before promotion to a versioned dataset.
5. **Explore operations transparently.** The eight-chute conveyor and seven-stage facility digital twin help users explore routing and bottleneck scenarios. They are software simulations, not live industrial control systems.

## How we would measure whether it works

A real facility pilot should compare SortSight AI with a human-reviewed baseline using the same representative, independently labelled material samples. The project does **not** claim a verified real-world reduction in landfill waste or an independently validated production accuracy rate today.

| Pilot measure | How to evaluate it | Why it matters |
|---|---|---|
| Per-material precision, recall, and F1 | Compare predictions with a held-out, human-labelled set, reporting each material class separately | Shows which material streams are identified reliably and where errors remain |
| Hazard identification recall | Measure detected battery, e-waste, sharp, and chemical-container examples against human-reviewed labels; report false negatives | A missed hazard can matter more than a routine classification error |
| Contamination assessment agreement | Compare contamination flags and severity with trained reviewer assessments | Tests whether the system provides useful quality-control signals |
| Policy-routing agreement | Compare recommended routes with the facility's documented acceptance rules and reviewer decisions | Verifies that material identity is not confused with local recyclability |
| Human-review rate | Track the share of cases escalated for manual review, segmented by material and confidence | Helps facilities understand workload and tune thresholds |
| Recovery and residue outcomes | During a controlled pilot, weigh recovered material and residue by stream before and after workflow changes | Tests whether better decisions translate into measurable material recovery |
| Latency and throughput | Record inference latency and items processed per hour under representative operating conditions | Tests operational feasibility without extrapolating simulator results |

Results should be reported with sample sizes, date range, facility context, and the distinction between observed measurements and simulated projections. Safety-critical use must retain human review and appropriate facility procedures.

## Two-to-three-minute demo plan

Keep the recording within the event's two-to-three-minute limit. Use a clean browser window and show real interactions rather than a slide-only presentation.

| Time | Demonstration |
|---|---|
| 0:00–0:20 | Introduce the MRF sorting problem: material identity, contamination, facility policy, and hazardous items are connected decisions |
| 0:20–0:55 | Launch the interactive sandbox and inspect the built-in lithium-hazard / e-waste sample in Smart Waste Scanner |
| 0:55–1:25 | Show the material result, confidence, policy-based acceptance decision, contamination indicators, and the explicit hazard escalation |
| 1:25–1:55 | Open Human Review Center, review or correct a flagged item, and show the audit trail / gated dataset workflow |
| 1:55–2:25 | Run one conveyor simulation tick and adjust one digital-twin scenario; explicitly call these simulations |
| 2:25–2:45 | Close with the pilot metrics above and the project's current limitation: real facility and hardware validation remain future work |

## Accuracy and disclosure notes for the presenter

- Say **Gemini vision** only when a valid server-side `GEMINI_API_KEY` is configured. Otherwise name the active mode as the **offline heuristic fallback**.
- Do not describe the offline fallback as a trained deep-learning model.
- Do not present synthetic benchmark or seeded demo data as real customer or facility measurements.
- Do not claim the conveyor, robotic arms, PLC bridge, cameras, or emergency actuators control physical equipment. They are simulator-only in the current application.
- Explain that sample policy records are not official legal guidance and require local verification.
- Do not claim that visual inspection can verify hidden chemical contents, internal battery damage, or complete product safety.

## Final pre-submission checklist

- [ ] Confirm the participant is entered in the **Theme Track**; do not submit to both tracks.
- [ ] Keep this repository public and include its URL in the Devpost project links.
- [ ] Record and upload a publicly playable **2–3 minute** YouTube or Vimeo demo.
- [ ] Make sure the demo shows the scanner, human-review path, and at least one clearly labelled simulation.
- [ ] Add the waste-problem and measurement paragraph to the Devpost write-up.
- [ ] Check that all statements distinguish implemented software, offline fallback, sample data, and simulation from real-world validation.
- [ ] Run `npm ci`, `npm run lint`, `npm test`, and `npm run build` on the final commit; retain the actual command output as evidence.
- [ ] Review the live Arbiter Hacks V1 submission page for any updated requirements before finalizing.
