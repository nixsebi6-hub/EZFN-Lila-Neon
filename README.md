# EZFN – Lila Neon

Responsiver Fortnite-Begleiter für Windows, iPhone und Android.

## Funktionen
- Lila-Neon-Oberfläche für Desktop und Mobilgeräte
- Öffentlicher Fortnite-Kosmetik-Katalog mit Suche
- Favoriten werden lokal auf dem Gerät gespeichert
- Als PWA zum Startbildschirm hinzufügbar
- Windows-Startlink zum installierten Epic Games Launcher

## Veröffentlichung mit GitHub Pages
1. Repository öffnen: **Settings → Pages**.
2. Unter **Build and deployment** als Source **GitHub Actions** wählen.
3. Der Workflow veröffentlicht die Dateien aus dem Repository automatisch.

## Grenzen
EZFN ist ein unabhängiges Fan-Projekt und kein Epic-Games-Produkt. Es schaltet keine Skins frei, verändert keine Epic-Konten oder Spieldateien und umgeht keine Sperren. Fortnite muss offiziell installiert sein. Der öffentliche Kosmetik-Katalog benötigt Internet und einen Drittanbieter-API-Dienst.

## Epic Games Login (Cloudflare Worker erforderlich)

Die GitHub-Pages-Webseite kann keine Client-Secrets sicher speichern. Der Epic-OAuth-Austausch läuft deshalb im separaten Cloudflare Worker `worker.js`.

1. In Cloudflare **Workers & Pages → Create → Worker** öffnen und einen Worker namens `ezfn-auth` erstellen.
2. Den Inhalt von `worker.js` aus diesem Repository in den Worker kopieren und deployen.
3. Unter **Settings → Variables and Secrets** folgende Werte setzen:
   - `EPIC_CLIENT_ID` — deine Epic Client ID
   - `EPIC_CLIENT_SECRET` — das neu erzeugte Client Secret als **Secret**
   - `SESSION_SECRET` — ein zufälliger, langer Geheimwert (mindestens 32 Zeichen)
   - `APP_URL` — `https://nixsebi6-hub.github.io/EZFN-Lila-Neon/`
4. Die Worker-Adresse notieren, z. B. `https://ezfn-auth.DEIN-KONTO.workers.dev`.
5. Im Epic Developer Portal beim Client unter **Redirect URLs** exakt diese Adresse eintragen:
   `https://ezfn-auth.DEIN-KONTO.workers.dev/auth/callback`
6. In `index.html` die Zeile `AUTH_WORKER_URL` auf deine echte Worker-Adresse ändern und committen.

Danach GitHub Pages neu laden. Der Login leitet zu Epic weiter; EZFN erhält nur die grundlegenden Profilangaben (Anzeigename und Account-ID). Das Epic-Access-Token bleibt auf dem Worker und wird nicht im Browser gespeichert.

**Sicherheit:** Das zuvor im Chat geteilte Client Secret bitte widerrufen/erneuern und ausschließlich als Cloudflare Secret hinterlegen. Niemals in GitHub-Dateien oder Chatnachrichten eintragen.
