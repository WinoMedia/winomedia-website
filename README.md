# winomedia V5 – Astro + Decap CMS

## Lokal testen
Node.js 22 installieren. Im Projektordner `npm install`, dann `npm run dev`. In einem zweiten Terminal `npm run cms` starten. CMS unter http://localhost:4321/admin/ öffnen. Lokale Änderungen betreffen die JSON-Dateien. `npm run build` prüft den Produktionsbuild.

## GitHub und Hosting
Nicht direkt main überschreiben. Neuen Branch erstellen und Dateien mit bestehendem Astro-Projekt abgleichen (insbesondere package.json, astro.config.mjs und Hosting-Konfiguration). Build-Befehl npm run build, Ausgabe dist. Für das CMS in public/admin/config.yml Repository, Branch und echte OAuth-Proxy-URL eintragen. Decap GitHub-Backend benötigt einen kompatiblen OAuth-Dienst mit GitHub OAuth App; Client Secret ausschliesslich serverseitig speichern. Erst nach erfolgreichem Login und Test-Commit produktiv verwenden. Siehe https://decapcms.org/docs/github-backend/ und https://decapcms.org/docs/local-backend/ .

## Vor Livegang
Kontakt-E-Mail im CMS eintragen, rechtliche Seite vervollständigen, Hosting/Datenschutz prüfen, Browser- und Mobiltests durchführen. Insights ist eine editierbare Textseite, kein Blogsystem. Upload-Ordner ist vorbereitet, aber keine Bildfelder sind angebunden. Schriften werden lokal über Fontsource eingebunden. Hero-Objekte sind die bestehenden animierten SVGs, keine neuen 3D-Renderings. Die Hero-Wörter kurz halten, damit das Layout passt. Keine Live-Änderungen vorgenommen.
