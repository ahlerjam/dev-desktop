# dev-desktop

Linux-Desktop als Container-Image: Debian 13 + XFCE, bedient im Browser
(Basis [linuxserver/webtop](https://docs.linuxserver.io/images/docker-webtop/) `debian-xfce`, Selkies).
Multi-Arch (amd64 + arm64).

- Image: `ghcr.io/ahlerjam/dev-desktop`
- Inhalt: Google Chrome, Chromium, Claude Desktop, Claude Code, Optik (Arc-Dark, Papirus, Inter), git/gh, Node.js, Python,
  Build-Werkzeuge, WireGuard (Tunnel aus `~/wireguard/*.conf`, braucht `NET_ADMIN`)

- Bau: GitHub Actions (`.github/workflows/build.yml`) bei jedem Push auf `main` oder von Hand; der Digest steht in der
  Zusammenfassung des Laufs.
- Neue Programme: ins `Dockerfile`, pushen, Digest dort eintragen, wo das Image läuft.
- Zur Laufzeit per `apt install` nachinstallierte Pakete merkt sich der Desktop im Home (`~/.config/dev-desktop/pakete.txt`)
  und installiert sie bei jedem Start im Hintergrund wieder (Protokoll `pakete.log` daneben). Eigene Paketquellen und
  sonstige Änderungen außerhalb des Homes bleiben nicht.
- Der Desktop hat keine eigene Anmeldung und passwortloses sudo: nur hinter einem Zugangsschutz betreiben.
- Die Browser nutzen ihre Sandbox nur, wenn der Container ohne seccomp-Filter läuft und der Host User-Namespaces erlaubt;
  sonst starten die Wrapper sie mit `--no-sandbox`.
