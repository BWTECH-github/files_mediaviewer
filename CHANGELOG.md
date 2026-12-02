# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/).

## [2.0.9] - 2026-12-02

### Fixed

- Deutsche Übersetzungen vollständig: fehlende Texte ergänzt, Deutsch (Schweiz) und Deutsch (Österreich) vollständig.

## [2.0.8] - 2026-11-25

### Behoben
- Steuerleiste: Die Knöpfe sind runde 32-px-Flächen, unter dem Zeiger hell hinterlegt, mit weißem Fokusring. Die Zeitleiste des Videos lässt sich auf 24 px Höhe treffen und wächst unter dem Zeiger ohne Verzögerung.

## [2.0.7] - 2026-11-24

### Behoben
- Bei der Systemeinstellung „Bewegung reduzieren“ wechselt der Betrachter Bilder ohne Gleiten, zoomt und dreht ohne Animation und blendet die Steuerleiste ohne Übergang ein; der Ladekringel dreht langsamer.

## [2.0.6] - 2026-11-13

### Behoben
- Fokusring im Betrachter weiß statt petrol: auf dem dunklen Grund war er kaum zu sehen (2,5:1).
- Zeitleiste eines Videos: Fokusring auf dem Telefon nicht mehr am Fensterrand abgeschnitten.

## [2.0.5] - 2026-11-04

### Geändert
- Setzt owncloud.online 11.1 voraus.

## [2.0.4] - 2026-11-02

### Behoben

- Eine aufgerufene oder neu geladene Betrachteradresse
  (`#/files_mediaviewer/<Datei>`) öffnet das Medium von selbst, auch auf der
  Linkseite.
- Zurück und Vorwärts im Browser öffnen, wechseln und schließen den
  Betrachter; die Dateiliste bleibt dabei im Ordner. Auch über Alt+←/Alt+→
  geht es genau ein Medium weiter, und über einen Ordner- oder
  Ansichtswechsel zeigt der Betrachter das Medium aus dem Ordner der Adresse.
- Schließen entfernt den Betrachteranker aus der Adresse. Wechselt die
  Dateiliste den Ordner, etwa weil der aufgerufene fehlt, fällt er ebenfalls
  weg.
- Nach dem Schließen über Zurück steht der Fokus auch auf der Linkseite
  wieder auf der Datei.

## [2.0.3] - 2026-10-29

### Behoben

- Der Betrachter ist ein modaler Dialog: Der Fokus springt beim Öffnen hinein,
  Tab bleibt im Betrachter, nach dem Schließen steht der Fokus wieder auf der
  Datei in der Liste.
- Dateinamen mit „#“, „&“ oder „%“ öffnen das angeklickte Bild.
- Bilder ohne darstellbare Vorschau zeigen im Betrachter die Meldung
  „Bilddaten konnten nicht geladen werden“.
- Video: Zeitleiste per Tastatur bedienbar (Pfeile, Bild auf/ab, Pos1/Ende),
  Abspiel- und Tonknopf melden ihren Zustand, die Leiste bricht auf schmalen
  Telefonen in zwei Zeilen um.
- Deutsch: „Um 90° gegen den Uhrzeigersinn drehen“ und „Wiederholen“.

## [2.0.2] - 2026-10-08

### Behoben

- Der Dateiname über der Steuerleiste bricht um und wächst nach oben, statt
  bei 320–768 px links und rechts aus dem Fenster zu ragen. Quelle
  (src/styles/_viewerControls.scss) und eingechecktes Bündel sind gleich
  geändert; ein Neubau des Bündels war mit den vorhandenen node_modules nicht
  bitgleich und hätte das ganze Bündel umgestellt.
- Der Schleier hinter dem Betrachter ist zu 90 % statt 75 % deckend: Die
  Dateiliste schien durch, ihre Namen lagen unter Namensschild und Zähler
  der Steuerleiste (Text über Text bei 1024–1280 px).

## [2.0.1] - 2026-10-07

### Fixed

- Sprache: Die Fehlermeldungen „Failed to load image data“ und „Failed to load video data“ (Bild bzw. Video lässt sich nicht laden) fehlten in de, de_DE und de_CH und erschienen englisch. Das Bündel ruft sie zur Laufzeit über `t('files_mediaviewer', …)` ab; ein Neubau ist nicht nötig.
- Aus main 1.1.4 übernommen: genauerer Kommentar zur Kodierung des Download-Pfads (Code unverändert, steckte schon in 2.0.0).

## [2.0.0] - 2026-09-22

Redesign-Linie (owncloud.online Redesign 11.1). Nur im Zweig `redesign`.
Im Redesign-Kern Ende zu Ende geprüft (tests/visual/pruefe-mediaviewer.js,
24/24; die Probe erzeugt PNG, JPEG und WebM selbst im Browser).

### Fixed

- Öffentliche Linkseite: Der Betrachter öffnete sich unterhalb des sichtbaren
  Bereichs und blieb unsichtbar. Das Overlay lag mit `position: absolute`
  ohne top/left am Ende des Body; der Redesign-Kern hatte das nur für
  angemeldete Seiten (`body.oco-shell`) überschrieben. Jetzt `position: fixed`
  mit festen Rändern in der App selbst.
- Herunterladen aus dem Betrachter bei Dateinamen mit `#`, `&` oder `?`: Die
  Adresse wurde ohne Kodierung aufgerufen, der Browser landete auf einer
  404-Seite und verließ die Dateiliste. Pfad jetzt wie beim Abspielen kodiert.
- Telefon: Die mobile Reiterleiste des Redesigns (z-index 2800) lag über dem
  Betrachter (1000) und verdeckte die ganze Steuerleiste – Blättern, Drehen,
  Zoom, Herunterladen, Schließen. Der Betrachter liegt jetzt darüber (2850),
  unter Menü und Meldungen.
- Oben blieb ein leerer 45-px-Streifen (Versatz für die alte Kopfleiste, die
  im Redesign unter dem Overlay liegt); Bild und Video saßen 23 px unter der
  Mitte.

### Changed

- Bau mit npm statt yarn (maßgeblich ist package-lock.json); Makefile ohne
  Transifex-Ziele und ohne Download eines Hilfsskripts aus fremdem Gist;
  dist.yml baut selbst statt über fremde wiederverwendbare Workflows.
- info.xml-Autor BW-Tech GmbH, Paketlinks auf BWTECH-github, CHANGELOG-Verweise
  als "Upstream #N", tote Transifex-Konfiguration (l10n/.tx) entfernt.

## [1.1.4] - 2026-09-24

### Fixed

- Herunterladen aus dem Betrachter bei Datei- oder Ordnernamen mit „#“, „?“ oder „%“: Die WebDAV-Adresse wurde unkodiert aufgerufen, „#“ und „?“ schnitten sie ab, „%“ verfälschte sie; der Browser landete auf einer 404-Seite und verließ die Dateiliste. Der Pfad wird jetzt mit OC.encodePath kodiert, wie schon beim Abspielen. Geprüft mit den Kernfunktionen aus core/js/js.js gegen das alte und das neue Bündel („&“ im Pfad war schon vorher unkritisch). Rückportiert aus der Redesign-Linie (nur dieser Teil, ohne Oberflächenänderungen).
- Nach dem Paket 1.1.3 in main hinzugekommen und bisher ohne eigene Versionsnummer (main trug weiter 1.1.3): Das gebaute init-Bündel wird mitgeliefert (ohne es registrierte die App keine Dateiaktion), gebaute Bündel liegen im Repository, und der Betrachter springt nicht mehr auf die Adresse, auf der er schon steht (Konsolenfehler „Avoided redundant navigation“ beim Neuladen, bei einem einzelnen Bild und beim zweiten Schließen).

## [1.1.3] - 2026-08-13

### Changed

- README als Betriebsdokumentation neu geschrieben: Installation, Einstellungen,
  Kommandozeile und Fehlersuche; tote und fremde Verweise entfernt.

## [1.1.2] - 2026-08-13

### Changed

- Produktname, Beschreibung und uebersetzte Zeichenketten nennen owncloud.online;
  Verweise auf Fehlerbereich, Repository und Dokumentation zeigen auf das eigene
  Repository. Screenshots aus fremden Repositories entfernt.

## [1.0.5] - 2021-11-09

### Changed

- [Security] Bump y18n from 4.0.0 to 4.0.3 - Upstream #400
- [Security] Bump ssri from 6.0.1 to 6.0.2 - Upstream #407
- Translation updates - Upstream #548
- Bump Libraries


## [1.0.4] - 2021-01-10

### Added

- Add icon and correct text in the file actions menu - Upstream #337
- Possibly fix Gallery & files_mediaviewer compatibility issue - Upstream #310
- Add bgcolor and adopt the height of the video scrubber - Upstream #287

### Changed

- Bump libraries

## [1.0.3] - 2020-06-23

### Added

- Update config.json to support mimetype video/quicktime - Upstream #194
- Add time display to viewer controls - Upstream #225
- Add l10n support - Upstream #217

### Changed

- Bump libraries

## [1.0.2] - 2020-03-17

### Added

- add QT and check playable - Upstream #196

### Fixed

- Add notification on playback error - Upstream #109
- Fix moderate Cross-Site-Scripting vulnerability - Upstream #163
- Fix media controls on small devices - Upstream #164
- Encode # in media URI - Upstream #152

### Changed

- [Security] Bump serialize-javascript from 1.8.0 to 2.1.2 - Upstream #200
- Update dependencies - Upstream #155

## [1.0.1] - 2019-11-13

### Fixed

- Mobile browser view fix - Upstream #136

### Added

- Add fullscreen support for MSIE, Edge and Safari - Upstream #104
- Document how to support more media types - Upstream #100

## 1.0.0

- Initial release
