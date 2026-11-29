# GSAK-NG-Daten

Offline-Daten für die App [GSAK-NG](https://gsak-ng.com): **Routing-Pakete je Land** für «Route hierher» ohne Netz und
**Höhendaten je Land** (Höhenprofil offline, «Höhen aktualisieren») sowie die **Souvenir-Termine** von geocaching.com.
Die App lädt die Pakete direkt von hier, ohne Anmeldung. Der App-Code liegt nicht in diesem Repository.

*Offline data for the GSAK-NG app: routing packages per country, downloaded by the app without sign-in. App code is not part of this repository.*

## Inhalt

| Ort | Inhalt |
|---|---|
| [`katalog.json`](katalog.json) | Verzeichnis aller Pakete (Land, Stand, Grösse, Prüfsumme, Download-Adressen). Die App liest nur diese Datei; ziehen die Pakete einmal um, ändern sich nur die Adressen hier. |
| [`souvenirs.json`](souvenirs.json) | Souvenir-Termine von geocaching.com (#1672): je Eintrag Name mehrsprachig, Zeitraum, Art und der Link zur Ankuendigung. Groundspeak bietet keine Schnittstelle fuer kuenftige Souvenirs, darum wird diese Liste hier gepflegt; die App holt sie hoechstens einmal taeglich und arbeitet danach offline. Sie ist so gut, wie sie gepflegt wird - ein kurzfristig angekuendigtes Souvenir steht erst drin, wenn es jemand eingetragen hat. Die Tage zaehlen in UTC, so wie Groundspeak einen Souvenir-Tag zaehlt. |
| [Releases](../../releases) | Die Pakete selbst, ein Release je Land und Stand, z. B. `routing-ch-2026-11-02`. Pakete über 1,9 GB sind in Teile `…zip.001`, `…zip.002` aufgeteilt. GitHub nimmt **höchstens 1000 Anhänge je Release**; die Höhendaten für Europa (1396 Kacheln) liegen darum in `hoehen-…-<stand>` und `hoehen-…-<stand>-teil2`. Der Katalog nennt je Kachel die genaue Adresse, für die App macht die Aufteilung keinen Unterschied. |
| [`.github/workflows/hoehen.yml`](.github/workflows/hoehen.yml) | Höhendaten (#213): Copernicus DEM GLO-90 (Standard) bzw. GLO-30 → 1°-Kacheln SRTM-HGT (`.hgt.gz`) je Land bzw. Region (gleiche Gebiete wie der Routing-Verbund), Raster 3″ (1201², Standard) oder 1″ (3601², nur dieses liest Valhalla) → Release `hoehen-<quelle>-<raster>-<stand>` (eine Datei je Kachel) → Katalog, Abschnitt `hoehen`. Pull Requests messen nur (Grösse, Laufzeit, Valhalla-Probe). |
| [`hoehen/bau-buildpc.sh`](hoehen/bau-buildpc.sh), [`hoehen/veroeffentlichen-buildpc.sh`](hoehen/veroeffentlichen-buildpc.sh) | Dieselben Schritte auf dem Build-PC, wenn die Menge für CI zu gross ist: ganz Europa in einem Lauf, Veröffentlichung mit automatischer Aufteilung auf mehrere Releases. |
| [`karten/bau-buildpc.sh`](karten/bau-buildpc.sh) | Vektorkacheln je Land (PMTiles, OpenMapTiles-Schema) mit planetiler, mit Grössen- und Zeitmessung je Land (#1332). Siehe [`karten/QUELLEN.md`](karten/QUELLEN.md). |
| [`.github/workflows/routing-land.yml`](.github/workflows/routing-land.yml) | Erzeugung: Geofabrik-Auszug des Landes → Valhalla 3.9.0 → Paket im GSAK-NG-Paketformat 1 → Release → Katalog. Nur von Hand gestartet. |

Aktualisierung etwa alle drei Monate. Ältere Stände bleiben als Releases erhalten, der Katalog zeigt je Land den neusten.

## Paketformat 1

Ein ZIP (ungepackt gespeichert) mit `gsakng-routing.json` (Beschreibung: Land, Bounding Box, Stand, Quellenangabe),
`valhalla.json`, `valhalla_tiles.tar` (Valhalla 3.9.0, valhalla-mobile 0.6.4) und `tzdata.tar` (Zeitzonen für iOS).

## Höhendaten (Format 1)

Eine Datei je 1°-Kachel, z. B. `N47E008.hgt.gz`: SRTM-HGT 1201 × 1201 (3″) bzw. 3601 × 3601 (1″, `raster` im Katalog), Int16 big-endian,
Meter, -32768 = keine Daten, gzip. Die Höhen entlang von Offline-Routen liefert Valhalla aus den Routing-Kacheln (beim Bau mit Höhen
erzeugt); HGT-Kacheln braucht die App für «Höhen aktualisieren», Valhalla nur mit 1″ (`valhalla: true`). Der Katalog
nennt je Gebiet die Kacheln und die Summe der Grössen, je Kachel Adresse, Grösse und SHA-256. Kacheln an Grenzen gehören zu mehreren Gebieten;
die App lädt jede nur einmal.

## Lizenz und Quellen

- **Daten:** © OpenStreetMap-Mitwirkende, verfügbar unter der [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
  Die Pakete sind eine aus OpenStreetMap abgeleitete Datenbank und stehen ebenfalls unter der ODbL.
  Quelle der Auszüge: [Geofabrik](https://download.geofabrik.de/).
- **Höhendaten** für die Steigungsberechnung: öffentliche Terrain-Kacheln (Mapzen/AWS Terrain Tiles,
  [Quellenangaben](https://github.com/tilezen/joerd/blob/master/docs/attribution.md)).
- **Höhendaten** (Abschnitt `hoehen` im Katalog, Releases `hoehen-…`): Copernicus DEM GLO-90 bzw. GLO-30,
  © DLR e.V. 2010-2014 und © Airbus Defence and Space GmbH 2014-2018, bereitgestellt unter COPERNICUS durch die Europäische Union und ESA;
  alle Rechte vorbehalten. Verändert (HGT-Kacheln). Details und englischer Wortlaut: [`hoehen/QUELLEN.md`](hoehen/QUELLEN.md).
- **Routing-Engine:** [Valhalla](https://github.com/valhalla/valhalla) (MIT); Zeitzonen-Daten aus
  [valhalla-mobile](https://github.com/Rallista/valhalla-mobile).
- Fragen und Rückmeldungen: [GSAK-NG-Community](https://github.com/burgerre/GSAK-NG-Community).
