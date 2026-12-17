# Rundenlauf Live-Tracker v3 (QR-Scanner am VP + Smartphone QR-Login)

Mehrplatzfähige Web-App für einen Rundenlauf auf **Render.com** mit **QR-Code-Scanner am Verpflegungspunkt (VP)**, **identischem QR-Code für den persönlichen Smartphone-Login**, **Echtzeit-Datenbank**, **öffentlicher Live-Rangliste** und **Excel-Export (`.xlsx`)**.

## Neu in Version 3: Ein QR-Code für VP-Scanner & Smartphone-Login
- **Kein manuelles Tastendruck-/Klick-Logging mehr am VP:** Die anklickbare Namensliste und manuelle Tastatureingaben am VP sind komplett entfernt. Runden werden am VP ausschließlich durch Scannen des persönlichen Läufer-QR-Codes gebucht.
- **Kompatibel mit jedem 2D-QR-Scanner & Kamera:**
  - **USB- / Funk- / Bluetooth-2D-Scanner (HID):** Sofort einsatzbereit ohne Textfeld. Erkennt High-Speed-Scans automatisch unabhängig vom Tastaturlayout (US-QWERTY oder DE-QWERTZ) und ignoriert langsames manuelles Tippen auf einer Tastatur. Ein Fokus-Wächter warnt sofort, falls das Browserfenster am VP-PC einmal inaktiv sein sollte.
  - **Optionaler Kamera-QR-Scanner:** Auf Wunsch lässt sich am VP auch eine Webcam oder Tablet-Kamera als optischer QR-Scanner zuschalten (in der Verwaltung ein-/ausblendbar).
- **Ein einziger QR-Code für beide Wege:**
  1. **Am VP vor den Scanner halten:** Loggt sofort eine neue Runde für diesen Läufer (mit großer Grün-Bestätigung, Signalton und Doppel-Scan-Schutz). Vor 08:01 Uhr bestätigt ein Scan die Gültigkeit der Karte („QR-Code Check erfolgreich“), ohne vorzeitig eine Runde zu zählen.
  2. **Auf dem eigenen Smartphone scannen (Login):** Scannt der Läufer **denselben QR-Code** mit seiner Handy-Kamera (oder über `/mobil`), loggt er sich direkt in seine persönliche Clientseite (`runner.html`) ein. Dort kann er alternativ seine eigene Runde per Touch-Button loggen (und ausschließlich seine eigene) oder seinen digitalen QR-Pass für den VP-Scanner einblenden.
- **Druckfertige QR-Startkarten:** In der PIN-geschützten Verwaltung (`Standard-PIN: 1234`) können über **„Alle QR-Startkarten drucken“** übersichtliche Startkarten für alle vor 08:00 Uhr angemeldeten Teilnehmer ausgedruckt werden.

---

## Enthaltene Dateien
- `package.json` – Node.js-Konfiguration (`express`, `pg`, `qrcode`)
- `server.js` – Backend mit PostgreSQL-Anbindung (plus lokalem JSON-Fallback), Echtzeit-Sync (SSE), `/api/vp/scan` und `/api/runner/qr-login`
- `index.html` – VP QR-Scanner-Terminal, öffentliche Live-Rangliste & PIN-geschützte Verwaltung
- `runner.html` – Persönliche Smartphone-Clientseite mit QR-Code-Login (`/mobil` & `/r/:token`)
- `render.yaml` – Render.com Blueprint (Web Service + PostgreSQL + Zeitzone `Europe/Berlin`)
- `.gitignore`

---

## Import / Update in GitHub & Render.com
1. Entpacke `rundenlauf-live-tracker-github-v3.zip` auf deinem Computer.
2. Lade alle entpackten Dateien (`package.json`, `server.js`, `index.html`, `runner.html`, `render.yaml`, `README.md`) über **`Add file` → `Upload files`** in dein GitHub-Repository hoch und bestätige mit **`Commit changes`**.
3. Render.com deployed das Update automatisch (bestehende Datenbanken und Läufer-QR-Codes aus v2 bleiben kompatibel).
