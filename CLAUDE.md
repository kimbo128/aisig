# AISIG

Offener Standard und Agent-Skill, der KI-Antworten mit einem selbstprüfbaren Beleg (Hash + Signatur, offline) versieht und Belege prüft.

## Stack
- Spezifikation: `SPEC.md` (Englisch, normativ)
- Werkzeuge ohne Abhängigkeiten: PowerShell 5.1+ (`skills/aisig/aisig.ps1`, Windows, TPM), Bash + OpenSSL (`skills/aisig/aisig.sh`)
- Prüf-Webseite: eine statische Datei `verify/index.html` (WebCrypto, keine externen Ressourcen)
- Tests: Bash, Node 24 (nur für den Test der Webseiten-Logik)

## Befehle
- Testen: `bash tests/run.sh` (alle Prüfer gegen `test-vectors/`, dazu Signieren/Prüfen über Kreuz; legt kurz einen TPM-Testschlüssel `AISIG-selftest` an und löscht ihn wieder)
- Nur Webseiten-Logik: `node tests/web-core.test.mjs`

## Konventionen
- Spezifikation, Skill, Code und README auf Englisch (globaler Standard). `reports/` und `research_notes/` sind deutsche Recherche, liegen nur lokal (gitignored) und gehören nicht ins öffentliche Repo.
- Öffentliches Repo (github.com/kimbo128/aisig). Lizenz: Spezifikation CC BY 4.0 (`LICENSE-SPEC`), Code Apache-2.0 (`LICENSE`).
- Jede Änderung an Normalisierung, Signatur-Input oder Feldern zuerst in `SPEC.md`, dann in allen drei Implementierungen, dann Testvektoren und `test-vectors/expected.txt` anpassen.
- Die drei Implementierungen müssen sich gegenseitig verifizieren (Cross-Checks in `tests/run.sh`).
- Keine Netzwerkzugriffe, keine Abhängigkeiten, nichts Verschleiertes in den Skill-Skripten (der Skill darf nicht als kritisch geflaggt werden).
- Testschlüssel liegen nur in `test-vectors/`. Echte Schlüssel nie ins Repo (`*.key`, `~/.aisig/`).
