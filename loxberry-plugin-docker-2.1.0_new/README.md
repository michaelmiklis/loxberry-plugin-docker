\# LoxBerry Plugin: Docker \& Portainer (Modernisierte Version)



Dieses Plugin basiert auf dem ursprünglichen \*LoxBerry Docker Plugin\* von  

\*\*Michael Miklis (michaelmiklis)\*\*  

und wurde vollständig modernisiert, aktualisiert und für \*\*LoxBerry 3.x\*\* kompatibel gemacht.



Das Plugin installiert die Docker‑Engine auf dem LoxBerry und richtet automatisch  

\*\*Portainer CE\*\* für die grafische Verwaltung von Containern ein.



Es integriert Docker sauber in die LoxBerry‑Weboberfläche und bietet ein modernes Dashboard mit:



\- Portainer‑Statusanzeige  

\- Docker‑Containerliste  

\- automatischer IP‑Erkennung  

\- modernem UI  

\- stabiler, templatefreier CGI‑Implementierung  



\---



\## 📸 Screenshot



\*(Optional – kann später ergänzt werden)\*  

`<img src="assets/plugin.png" height="600" alt="Docker Plugin"/>`



\---



\## ✨ Features



\### 🔥 Neu in dieser modernisierten Version

\- Vollständig kompatibel mit \*\*LoxBerry 3.x\*\*

\- Entfernung der Template‑Engine (keine HTML::Template‑Fehler mehr)

\- Entfernung der Wiki‑Hilfe (keine Hilfe‑Crashes mehr)

\- Automatische Erkennung der LoxBerry‑IP

\- Portainer‑Statusanzeige (läuft / läuft nicht)

\- Docker‑Containerliste (laufende Container)

\- Modernes UI (CSS‑basiert)

\- Stabilere Installation \& Startlogik

\- Bereinigte plugin.cfg \& release.cfg

\- ZIP‑Erstellungsskript für Entwickler



\### Standard‑Features (vom Original übernommen)

\- Automatische Installation der Docker‑Engine

\- Automatische Installation \& Start von Portainer CE

\- Integration in die LoxBerry‑Weboberfläche

\- Verwaltung von Containern über Portainer



\---



\## 📦 Installation



1\. ZIP herunterladen  

2\. LoxBerry Webinterface → \*\*System → Pluginverwaltung\*\*  

3\. Plugin installieren  

4\. Plugin öffnen → Portainer starten



Portainer ist danach erreichbar unter:

http://<loxberry-ip>:9000





\---



\## 🧩 Voraussetzungen



\- LoxBerry \*\*3.x\*\*

\- Internetzugang für Docker‑Installation

\- Raspberry Pi oder x86‑LoxBerry



\---



\## 🛠 Troubleshooting \& Hinweise



Dieses Plugin installiert Docker und Portainer, bietet aber \*\*keinen Support für Docker‑Container selbst\*\*.



Docker ist ein komplexes System — für Container‑Konfigurationen gibt es zahlreiche Tutorials, Videos und Dokumentationen.



Für Plugin‑Feedback oder Fehlerberichte kann weiterhin der ursprüngliche LoxForum‑Thread genutzt werden:



https://www.loxforum.com/forum/projektforen/loxberry/plugins/165754-plugin-docker-und-portainer-io



\---



\## 🆕 Change‑Log



\### \*\*2026‑05‑12 – Release 2.1.1 (Modernisierte Version)\*\*  

\- LB3‑kompatible Oberfläche  

\- Entfernung der Template‑Engine  

\- Entfernung der Wiki‑Hilfe (Crash‑Fix)  

\- Automatische IP‑Erkennung  

\- Modernes UI  

\- Portainer‑Statusanzeige  

\- Docker‑Containerliste  

\- Stabilere Installation  

\- Bereinigung der plugin.cfg \& release.cfg  

\- ZIP‑Erstellungsskript hinzugefügt  



\### \*\*2022‑12‑22 – Release 2.1.0\*\*  

\- Auto‑Update‑Support



\### \*\*2022‑12‑13 – Release 2.0.2\*\*  

\- Wechsel zu `portainer/portainer-ce:latest`



\### \*\*2019‑12‑31 – Release 2.0.1\*\*  

\- Support für LoxBerry 2.0.0.4  

\- Portainer 1.23.0



\### \*\*2018‑11‑16 – Release 1.1.0\*\*  

\- Größeres iFrame  

\- Portainer 1.19.1



\### \*\*2018‑08‑27 – Release 1.0.0\*\*  

\- Initial Release



\---



\## ⚠️ Known Issues



Aktuell keine bekannt.



\---



\## 📝 Lizenz



MIT License  

Basierend auf dem ursprünglichen Plugin von \*\*Michael Miklis\*\*.





