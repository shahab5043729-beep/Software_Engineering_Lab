# Software Requirement Engineering Labs 1–6
**Prepared draft for review — Fall 2026**

This pack follows the uploaded Week 2, Week 3 and Week 4 lab lecture PDFs.

## Important evidence note
- UniRide work is the course case-study exercise.
- E-commerce Management System is used as the proposed semester project.
- Any interview/persona content labelled **SIMULATED PRACTICE** is an example for learning, not a real interview.
- Do not claim that a real interview, consent, questionnaire pilot, survey or stakeholder approval happened until it actually happens.
- Replace all [TO COMPLETE] fields with genuine evidence. Never commit names, phone numbers, recordings or raw personal data.

## Folder guide
- Lab_01_Tool_Setup: readiness checklist and Hello World files.
- Lab_02_UniRide_Vision: UniRide problem, vision, objectives and scope.
- Lab_03_Stakeholders: UniRide graded register/grid and E-commerce project register.
- Lab_04_Context_and_Project_Launch: UniRide context diagram/scope and E-commerce proposal/context.
- Lab_05_Interview_and_Questionnaire: 12-question guide, questionnaire, consent and pilot log.
- Lab_06_Mock_Interview_and_Needs: clearly simulated practice record, 15 draft practice needs, conflict register, and real-interview blank record.

## Local checks
Run commands from the repository root with the course virtual environment activated:
```bat
strictdoc export .
java -jar plantuml.jar -tsvg Lab_04_Context_and_Project_Launch\\uniride_context.puml
java -jar plantuml.jar -tsvg Lab_04_Context_and_Project_Launch\\ecommerce_context.puml
git status
git log --oneline
```
The course StrictDoc grammar may require the instructor's grammar/configuration files. If a tag is rejected, retain the content and align the tag name to the exact course grammar rather than silently dropping the information.
