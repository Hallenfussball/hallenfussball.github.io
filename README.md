# Hallenfussball Kasse

Teilt die Hallenmiete pro Termin durch die Anwesenden. Alle sehen die Übersicht ohne Login. Nur der Admin kann ändern.

- `index.html`: die Seite
- `data.json`: alle Daten (Spieler, Termine, Zahlungen). Jede Änderung in der Verwaltung wird als Commit in diese Datei gespeichert.

## Admin-Login einrichten (einmalig)

1. Auf GitHub: **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Name z. B. „Hallenfussball“, Ablaufdatum z. B. 1 Jahr.
3. **Repository access**: „Only select repositories“ und dieses Repository wählen.
4. **Permissions → Repository permissions → Contents: Read and write**.
5. Token erstellen und kopieren (beginnt mit `github_pat_`).
6. Auf der Webseite ganz unten **Admin-Login** öffnen, Token einfügen, **Anmelden**.

Der Token bleibt nur in diesem Browser gespeichert. Nicht weitergeben: Wer ihn hat, kann die Daten ändern.

Nach dem Speichern sehen Besucher ohne Login die Änderung nach 1–2 Minuten.
