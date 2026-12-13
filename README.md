# SpeakMe – Transparenz-Log

Öffentlicher Spiegel des Release-Logs von SpeakMe. Jedes Release, das Clients ab 0.4 installieren,
steht hier als Eintrag in `releases.log`; `checkpoint` ist der mit dem Release-Schlüssel signierte
Log-Stand.

- **Nur anhängbar:** Einträge werden nie geändert oder entfernt. Ein Client merkt sich den zuletzt
  gesehenen Log-Stand und lehnt Gabelungen und rückwärts laufende Stände ab.
- **Zwei Spiegel:** Clients vergleichen diesen Spiegel mit `https://speakme.chat/transparency/`.
  Ein Update gilt erst als öffentlich protokolliert, wenn beide denselben Stand zeigen – ein
  heimlicher Build nur für einzelne Nutzer fiele so auf.
- **Dateien:** `releases.log` (Hash-Kette der Releases), `checkpoint` (signierter Log-Stand),
  `latest.v2.json` (Manifest des aktuellen Releases), `<Setup>.sigs` (Signaturen der Setup-Datei).

Wer mitprüfen will: `checkpoint` regelmäßig abrufen und sicherstellen, dass das Log nur wächst.
