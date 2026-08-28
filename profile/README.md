# Phronergon — Repository-Landkarte

| Repo | Sorte | Zweck |
|---|---|---|
| patent-workbench | Laufzeit | Docker-Image `patent-runtime`, Startskripte, Doctor-Suite, Skills |
| novelty-matrix | Anwendung | Deterministischer Neuheitsmatrix-Runner (siehe SPEC.md) |
| patent-sources | Modul | Beschaffung amtlicher Patentvolltexte (EPO OPS, später SerpApi) |
| vscode-tools | Modul | VS-Code-Erweiterungen (Eckermann-Diktat u.a.) |
| bizdev | Arbeitsbereich | Business Development; Teams-Anbindung, Vorlagen, Prompts |

Konventionen: ein Projekt = ein Repo = ein Container (`./bin/dev`).
Neue Repos müssen einer Sorte zuordenbar sein; Sorte steht in der Beschreibung.
Secrets: nie in Git, nie in Teams — Team-Tresor. Falldaten: nie in Repos.
