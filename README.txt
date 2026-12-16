SPAREPARTS 2.0 – Privater Prototyp
TASKI Ultimaxx 360 / Griff (Handle), Edition 2026

START
1. ZIP entpacken; alle Dateien im gleichen Ordner belassen.
2. Auf Windows im entpackten Ordner eine Eingabeaufforderung öffnen:
   py -m http.server 8000
   (Python muss installiert sein.) Dann im Browser öffnen:
   http://localhost:8000/index.html
3. Für Installation auf dem iPhone muss dieselbe PWA einmalig über einen
   privaten HTTPS-Webserver erreichbar sein. Keine öffentliche Veröffentlichung
   ohne entsprechende Rechte. In Safari öffnen, auf „Teilen“ und „Zum
   Home-Bildschirm“ tippen. Vor dem Offline-Test warten, bis oben „Offline
   bereit“ erscheint. Danach ist die bereits zwischengespeicherte Baugruppe
   ohne Netz verfügbar, solange iOS die Browserdaten nicht löscht.
4. Zum schnellen Desktop-Test kann die separat gelieferte HTML-Datei auch
   ohne Server geöffnet werden. iOS-Dateivorschau ist kein vollwertiger Browser;
   die Einzeldatei ersetzt keine iOS-PWA-Installation.

BEDIENUNG
- Zeichnung: Zweifingerzoom, Verschieben bei Zoom, + / − und Einpassen.
- Artikelnummer antippen oder in der Liste auswählen. Alle zugehörigen
  Markierungen werden orange hervorgehoben.
- Suche nach Artikelnummer oder Bezeichnung.
- Merkliste: hinzufügen, entfernen, Mengen einstellen und Liste kopieren.
  Die Merkliste wird lokal im Browser gespeichert, nicht synchronisiert.
- Keine Bestellungen, keine Preise, keine 3D-Modelle, kein Onlinezugriff.

QUELLEN UND ABGLEICH
Die Zeichnung ist die Original-SVG aus dem mitgelieferten Webarchiv.
23 Artikel aus XML wurden gegen die zweite PDF-Seite abgeglichen.
27 Beschriftungen in der SVG, davon 23 unterschiedliche Artikelnummern:
4122641 viermal, 4062760 zweimal, alle anderen einmal.
Alle Markierungen sind eindeutig auf vorhandene Artikelnummern abgebildet.
Die beiden weiteren Webarchive bestätigen Maschinen-/Baugruppenstruktur.
Nur geometrische SVG-Elemente und Artikelinformationen wurden übernommen.
Originalscripts, Links, Tokens, Archiv-HTML, Profil-/Sitzungsdaten und
Quanos-Ressourcen-URLs sind nicht Teil des Pakets. Die PWA lädt keine
externen Daten, Schriften oder Bibliotheken.

PRÜFUNG
- Statisch: XML/PDF/SVG-Abgleich vollständig; JS-Syntax und Manifest geprüft;
  keine enthaltenen ursprünglichen Server-URLs oder tokenhaltigen Links.
- Simulierte Tests: Initialisierung, Treffer, Mehrfachmarkierungen,
  Merkliste, Suchfilter, Zoomlogik und Service-Worker-Cache.
- Ein echter Browser- und iPhone-Test steht aus: Der lokale Chromium-
  Browser ließ sich in der Entwicklungsumgebung nicht starten.
  Insbesondere Pinch-Zoom, Safari-Installation und Offline-Start auf
  iOS müssen noch praktisch überprüft werden.

Keine Original-App. Nur für den privaten Test mit den bereitgestellten
Katalogdaten, ohne öffentliche Bereitstellung.
