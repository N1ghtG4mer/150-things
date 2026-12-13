# 150+ Things I wanna do in my life

Statische Webapp (kein Build nötig): `index.html` + `data.js`.

## Starten
- **VS Code:** Ordner öffnen, Erweiterung *Live Server* installieren, Rechtsklick auf `index.html` → *Open with Live Server*.
- **GitHub Pages:** Repo pushen → *Settings → Pages → Deploy from branch (main, /root)*.

## Passwort ändern
Standard-Passwort: `Sterne150`. Neues Passwort setzen:
1. Browser-Konsole öffnen und ausführen (`MEINPASSWORT` ersetzen):
   `crypto.subtle.digest('SHA-256',new TextEncoder().encode('b150:MEINPASSWORT')).then(b=>console.log([...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,'0')).join('')))`
2. Den Hash in `index.html` bei `const HASH='...'` eintragen.

## Wichtig zur Sicherheit
Auf GitHub Pages läuft alles im Browser. Die Sperre hält Besucher fern, ist aber **kein echter Schutz**: Code und `data.js` sind öffentlich einsehbar. Für echten Schutz: privates Repo plus Cloudflare Access oder Firebase Auth.

## Daten
Erledigt-Stand und eigene Ziele liegen im `localStorage` des Browsers. Über *Neues Ziel → Backup speichern/laden* kannst du sie sichern oder auf ein anderes Gerät übertragen.

## Kategorien ändern
In `data.js` bei jedem Ziel das Feld `"c"` anpassen (`reisen`, `sport`, `entertainment`, `lifestyle`).
Aktuelle Einteilung: Reisen #1–42, Sport #43–67, Entertainment #68–94, Lifestyle #95–150.

## Als App aufs Handy (PWA)
1. Repo auf GitHub Pages veröffentlichen (HTTPS ist Pflicht).
2. Seite auf dem Handy öffnen. **iPhone:** Safari → Teilen → *Zum Home-Bildschirm*. **Android:** Chrome → Menü → *App installieren*.
3. Hinweis: Die installierte App hat auf dem iPhone einen eigenen Speicher, getrennt von Safari. Trag deinen Fortschritt deshalb erst nach der Installation ein oder übertrage ihn per Backup.

## Details, Notizen und Fotos
Klick auf einen Stern oder auf *Details* in der Liste: Datum, Notiz und Fotos je Ziel. Fotos werden verkleinert und lokal im Browser (IndexedDB) gespeichert, nicht auf GitHub. Das Backup enthält sie mit.

## Echter Schutz (Empfehlung)
- **Nur Schutz:** Seite bei Cloudflare Pages hosten und mit Cloudflare Access (E-Mail-Einmalcode, im Free-Plan bis 50 Nutzer) auf deine Adresse beschränken.
- **Schutz + Sync zwischen Handy und PC + Foto-Ablage:** Backend wie Supabase oder Firebase mit Login und Zugriffsregeln.
