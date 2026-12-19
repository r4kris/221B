# 221B — Sherlock Holmes Agent Skill

This repository packages a custom AI agent skill for structured, evidence-based investigation.
The skill uses the voice and analytical habits associated with Sherlock Holmes, but it is
designed for both fictional cases and real technical investigations.

It is not a standalone application. The repository is primarily a collection of agent
instructions, metadata, reference material, and assets that can be used by an agent platform
that supports custom skills.

## What this skill does

The `sherlock-holmes` skill helps an agent:

- Define the incident, question, decision, and time period under investigation.
- Separate observations, reports, inferences, unknowns, and confirmed facts.
- Build a chronology from evidence and preserve uncertainty.
- Compare competing explanations instead of prematurely selecting one.
- Identify overlooked clues, missing traces, and strongest counter-evidence.
- Run low-risk checks that can distinguish plausible explanations.
- Produce a clear case report with confidence, limits, and prioritized next steps.

The default report follows a practical case format:

1. Case assessment
2. Evidence and chronology
3. Overlooked clues
4. Competing explanations
5. Best reconstruction and limits
6. Next steps

The skill also emphasizes preserving originals, respecting authorization and privacy, avoiding
unsafe live-system changes, and distinguishing a demonstrated cause from a plausible mechanism.

## Repository contents

| Path | Purpose |
| --- | --- |
| `SKILL.md` | Core instructions and behavior for the Sherlock Holmes investigation skill |
| `agents/openai.yaml` | Agent display metadata, icon paths, description, and default prompt |
| `assets/icon.svg` | Icon used for the custom agent |
| `references/casebook.md` | Analytical index across 60 Sherlock Holmes investigations |
| `references/novels.md` | Chapter-by-chapter notes for the four novels |
| `references/investigations.md` | Worked fictional examples showing how evidence should be evaluated |

The reference files are optional supporting material. The agent does not need to use every
reference for every case.

## How to use it

Invoke the skill by asking for a detective-style investigation, such as:

- “Investigate why the nightly deployment succeeds in one environment but fails intermittently in another.”
- “Examine these logs and screenshots, build a timeline, and rank competing explanations.”
- “Solve this fictional mystery using only the evidence provided.”
- “Write a concise incident case report and identify the next check.”

For the strongest result, provide:

- The original evidence rather than only a summary.
- Stable identifiers, timestamps, source names, or locations.
- The expected behavior and what was observed instead.
- The interval and scope of the incident.
- Any authority or privacy limits that apply.
- The decision the investigation needs to support.

The skill can work with logs, screenshots, transcripts, documents, incident records, source
snapshots, physical descriptions, or a combination of these sources.

## Potential future uses

This repository provides a foundation for several useful investigation workflows:

- **Technical incident analysis:** correlate deployment, application, infrastructure, and
  telemetry data without claiming certainty beyond the evidence.
- **Security investigations:** organize alerts and audit records, compare possible attack
  paths, and identify missing evidence.
- **Software debugging:** build a reproduction timeline, compare unaffected and affected
  cases, and propose tests that discriminate between hypotheses.
- **Operations and reliability reviews:** examine partial releases, cache behavior,
  configuration drift, and contradictory monitoring records.
- **Forensic document review:** compare source documents, copies, custody, wording,
  timestamps, and conflicting testimony.
- **Puzzle and mystery solving:** support spoiler-aware fictional investigations with
  auditable deductions and calibrated confidence.
- **Post-incident education:** turn an incident into a reusable evidence table and
  train others to distinguish observation, inference, and fact.

Future additions could include templates for evidence tables, incident timelines, confidence
calibration, and domain-specific checklists for logs, repositories, cloud systems, or security
events. Reusable examples could also be expanded from the supplied investigation and literary
case studies.