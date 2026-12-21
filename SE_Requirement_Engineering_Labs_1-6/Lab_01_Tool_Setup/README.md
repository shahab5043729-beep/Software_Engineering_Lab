# Lab 1 — Tool setup and verification
Readiness evidence:
- Python version: previously confirmed locally as 3.12.10.
- StrictDoc: previously installed; verify with `pip show strictdoc`.
- Export: `strictdoc export .` previously ran locally.
- Browser/server: previously confirmed working at localhost:5111.
- Git: previously installed; verify `git status` and `git log --oneline`.
- PlantUML SVG: [TO COMPLETE: render locally and add SVG evidence].

Windows checks:
```bat
python --version
.venv\Scripts\activate
pip show strictdoc
strictdoc export .
git status
git log --oneline
java -jar plantuml.jar -tsvg hello.puml
```
Do not commit the .venv folder or generated temporary files.
