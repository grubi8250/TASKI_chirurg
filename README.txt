SPAREPARTS 2.0 — Offline-PWA (erste Testversion)

ENTHALTEN
- Eigene dunkle Oberfläche mit den sieben gewünschten Kategorien.
- Fiktive Testmaschine (keine Herstellerdaten).
- Lokaler Import von ZIP-Maschinenpaketen des SpareParts Chrome-Exporters 0.4.
- Interaktive SVG- und Raster-Hotspots, Zoom, Liste und Artikel-Auswahl.
- Eigenständige WebGL2-3D-Darstellung, Drehen, Zoomen, Auswahl, Ausblenden/Zurücksetzen.
- Merkliste, PDF-Datei, Kopieren und Sicherung für Merkliste/Artikelnummern.
- Lokaler Bearbeitungsmodus (Bestätigung mit ÄNDERN, 10 Minuten; kein Login/Passwort).
  Originalnummern und Originalverknüpfungen bleiben gespeichert.

INSTALLATION
1. ZIP entpacken; alle Dateien aus dem Ordner SpareParts_2.0 in ein neues GitHub-Repository
   auf die oberste Ebene hochladen. KEINE Original-Katalogdaten hochladen.
2. Settings > Pages > Deploy from a branch > main > / (root) > Save.
3. GitHub zeigt den Link nach dem Bereitstellen in Settings > Pages an.
4. iPhone: URL in Safari öffnen > Teilen > Zum Home-Bildschirm.
   Android: URL in Chrome öffnen > Menü > App installieren / Zum Startbildschirm hinzufügen.
5. App einmal vollständig online laden; auf „Offline bereit“ warten.
6. Verwaltung öffnen, Testmaschine ausprobieren oder nach vorliegender Freigabe ein
   Maschinen-ZIP lokal auswählen. Das ZIP wird NICHT auf GitHub oder andere Server geladen.
7. Flugmodus aktivieren und App erneut öffnen, um Offline-Funktion zu testen.

IMPORT
Die erlaubten Maschinenpakete werden vollständig lokal in IndexedDB gespeichert.
Zum erneuten Import derselben Maschine die Ersatzabfrage bestätigen. Neue Maschinen
können jederzeit hinzugefügt und in die gewählte Kategorie einsortiert werden.
Eine Sicherung enthält nur Änderungen und Merkliste, keine Modelle/Zeichnungen.
Original-ZIP-Dateien aufheben. Speicher kann je nach Browser/OS gelöscht werden.
Import funktioniert je Gerät getrennt; keine automatische Cloud-Synchronisierung.

STATUS / EINSCHRÄNKUNGEN
Erster eigenständiger PWA-Prototyp; die echte Quanos-Datei wird hier nicht gebündelt,
weil keine Firmenfreigabe vorliegt. Vor Verwendung der Originaldaten die erforderliche
Freigabe einholen. Die fiktive Testmaschine ist nur ein Funktionsbeispiel.
WebGL2 nötig; falls 3D nicht unterstützt wird, 2D verwenden. Mehrere Medien je Baugruppe:
aktuell wird jeweils die erste SVG/3D-Datei bevorzugt. Unklare Modellpuffer werden nicht geraten.
Bei komplexen Modellen können Mobilgeräte an Speicher-/Leistungsgrenzen stoßen.
Keine echte App-Store-App; keine Bestellung oder Live-Serververbindung. 
Die Bedienung muss noch auf iOS und Android mit realen Geräten geprüft werden.
