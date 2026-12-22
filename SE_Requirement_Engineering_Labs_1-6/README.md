# Software Requirement Engineering Labs 1–6
**Repository submission snapshot — Fall 2026**

This repository contains the available draft work for Labs 1–6, organised from the Week 2, Week 3 and Week 4 course lecture material. It is intentionally submitted as an **incomplete draft where real-world evidence or local export artifacts are still pending**.

## Submission and evidence status
- **Lab 1:** Python/StrictDoc/Git setup work and Hello World source files are included. Local installation and export were previously checked; final PlantUML SVG evidence still needs local verification/commit.
- **Lab 2:** UniRide problem statement, vision, measurable objectives and scope are included.
- **Lab 3:** UniRide stakeholder register and power-interest grid are included, plus a draft E-commerce stakeholder register. StrictDoc source for the UniRide register is included.
- **Lab 4:** UniRide and E-commerce context diagram source files and project scope/proposal draft are included. Rendered SVGs and real stakeholder agreement/approval evidence remain pending.
- **Lab 5:** 12-question interview guide, eight-item questionnaire and consent script are included. The pilot log is pending an actual pilot.
- **Lab 6:** 15 practice needs, conflict flags and StrictDoc practice-needs source are included. These are explicitly simulated practice examples, not real interview evidence.

## Important honesty note
The E-commerce Management System is the proposed own semester project. The project proposal still needs genuine confirmation that two reachable stakeholders (including one outside the class) agree to participate. No real interview, consent, pilot, survey, stakeholder approval or questionnaire responses are claimed here. Replace every `[TO COMPLETE]` field only with genuine evidence. Use roles or pseudonyms; do not commit names, phone numbers, recordings or raw personal data.

## Local checks
Run from the repository root, with the course virtual environment active and the instructor's required grammar/configuration available:
```bat
strictdoc export .
java -jar plantuml.jar -tsvg SE_Requirement_Engineering_Labs_1-6\Lab_04_Context_and_Project_Launch\uniride_context.puml
java -jar plantuml.jar -tsvg SE_Requirement_Engineering_Labs_1-6\Lab_04_Context_and_Project_Launch\ecommerce_context.puml
git status
git log --oneline
```
The course grammar may require exact field names for custom nodes such as `STAKEHOLDER`, `STATUS` and `SOURCE`. If StrictDoc reports a grammar error, align those fields with the instructor-provided grammar; do not remove the underlying evidence or relabel simulated content as real.
