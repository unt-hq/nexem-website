# nexem-website

Statische Website: die HTML-, CSS- und Bilddateien in diesem Repo sind die Seite. GitHub Pages baut sie aus `main` mit Jekyll ohne Theme, die Domain steht in `CNAME`. Die Seitendateien haben keine Front Matter und werden darum unverändert kopiert.

## Was unter der Domain abrufbar ist
- Alles im Repo außer Dateien und Ordnern mit Punkt oder Unterstrich am Anfang und außer der Liste `exclude` in `_config.yml` (diese Datei, `AGENTS.md`, `README.md`, `docs/`). Auf github.com bleibt alles lesbar, das Repo ist öffentlich.
- Eine neue Datei, die nur für Agenten oder Entwicklung da ist, kommt in dieselbe Liste. Eine Markdown-Datei außerhalb der Liste liefert Pages als HTML-Seite aus.
- Seitendateien bekommen keine Front Matter (`---` am Anfang): sonst verarbeitet Jekyll sie.

## Arbeitsweg (seit 30.11.2026)
- Jede Änderung auf einem eigenen Zweig `<agent>/<thema>` in einer eigenen Arbeitskopie, nie direkt auf `main`.
- Agenten arbeiten bei GitHub über die GitHub-App der Organisation; das Konto des Inhabers nur dort, wo die App kein Recht hat (Workflow-Dateien, Einstellungen am Repo).
- Push nur des Zweigs, dann PR, den PR mit dem Thread verknüpfen.
- Pflicht bei GitHub ist nur die Prüfung `pruefung` (Geheimnis-Scan, interne Links und Dateien vorhanden). Merge nur als Squash, der Zweig wird beim Merge gelöscht.
- Durchsicht: Codex sieht jeden PR beim Öffnen automatisch durch; nach einem Fix schreibt der Agent `@codex review` an den PR und mergt erst danach.
- Die ganze Seite ist kundensichtbar und steht in `.github/CODEOWNERS`, ebenso der Workflow. Ein PR, der sie berührt, wartet auf die Freigabe des Inhabers am PR (Approve); sie gilt für genau diesen Stand und deckt den Merge.
- Der Merge ist das Live-Schalten. Der Agent mergt selbst bei grüner Prüfung nur Fehlerbehebung ohne sichtbare Änderung und Internes (diese Datei, `AGENTS.md`, `docs/`); alles, was Besucher sehen (Texte, Design, Bilder, Inhalte), nur mit dem Wort des Inhabers zu genau diesem PR. Nach dem Merge: zurücklesen, dass die Seite läuft (Startseite und geänderte Seiten antworten mit 200 und zeigen den neuen Stand), und den Rückweg nennen (Revert-PR).
- Nie Force-Push, nie `--no-verify`, nie ein Merge an der Prüfung vorbei.
- Das Repo ist öffentlich: In Dateien, Commits und PR-Texten steht nichts Internes (keine Namen von Kunden oder Mitarbeitenden, keine Zahlen, keine lokalen Pfade, keine Verweise auf interne Systeme) und kein Geheimnis.

## Texte und Gestaltung
- Texte positiv formuliert, ohne Liefer- oder Tempo-Versprechen, ohne Gedankenstriche.
- Gestaltung nach `docs/design-spec.md`.
