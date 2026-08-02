# ✈️ Travel Planner

Eine einfache, lokal laufende Web-App zur Planung von Reisen: Budget, Tagesprogramm,
Ziele, Hotels, Transport, Packliste, wichtige Dokumente, interaktive Karte, Notizen
und ein professioneller PDF-Export – alles in einer einzigen Seite, ganz ohne
Server, Konto oder Internetzugang (bis auf Karte/Geocoding).

## Inhaltsverzeichnis

- [Features](#features)
- [Schnellstart](#schnellstart)
- [Technischer Aufbau](#technischer-aufbau)
- [Projektstruktur](#projektstruktur)
- [Datenhaltung](#datenhaltung)
- [Bekannte Einschränkungen](#bekannte-einschränkungen)
- [Benutzerhandbuch](#benutzerhandbuch)

## Features

- **Mehrere Reisen** anlegen, bearbeiten, löschen und zwischen ihnen wechseln
- **Budgetplaner** mit Kategorien, Fortschrittsbalken und Restbudget-Anzeige
- **Tagesprogramm** (Itinerary) mit Zeitstrahl, Aktivitäten und geschätzten Kosten
- **Ziele/Sehenswürdigkeiten** mit Adresse, Besuchszeit und Google-Maps-Link
- **Hotels** mit Check-in/-out, Preis, Buchungsnummer, Kontakt
- **Transportmittel** (Flug, Zug, Bus, Taxi, Mietwagen, Fähre …)
- **Packliste** mit Kategorien, Ankreuzfeldern und Fortschrittsanzeige
- **Wichtige Dokumente** (Reisepass, Visum, Versicherung, Notfallkontakte)
- **Interaktive Karte** (Leaflet/OpenStreetMap) mit automatischer Geocodierung
  von Zielen und Hotels
- **Notizen** (freier Text)
- **PDF-Export**: druckfertiges Reisedokument mit Deckblatt, Inhaltsverzeichnis,
  Zusammenfassung, Tagesprogramm, Hotels, Budget, Zielen, Transport und Packliste
- **Drag & Drop**, Duplizieren und Löschen für alle Listeneinträge
- **Dark Mode** und automatisches Speichern nach jeder Eingabe

## Schnellstart

Die App braucht keinen Build-Schritt und keine Installation von Abhängigkeiten.

1. `index.html` im Browser öffnen (Doppelklick genügt in den meisten Fällen), **oder**
2. Für die Kartenfunktion zuverlässig lauffähig zu machen (manche Browser blockieren
   `fetch`-Aufrufe von `file://`-Seiten), einen einfachen lokalen Server starten:

   ```bash
   npx serve .
   # oder
   python -m http.server 8080
   ```

   und danach `http://localhost:8080` aufrufen.

Es ist kein Backend, keine Datenbank und kein Account nötig.

## Technischer Aufbau

Reines Vanilla-JavaScript (kein Framework, kein Build-Tool). Externe Bibliotheken
werden per CDN eingebunden:

| Bibliothek     | Zweck                                  |
|-----------------|-----------------------------------------|
| [Leaflet](https://leafletjs.com/)        | Interaktive Karte (OpenStreetMap-Kacheln) |
| [SortableJS](https://sortablejs.github.io/Sortable/) | Drag-&-Drop-Sortierung von Listen |
| [jsPDF](https://github.com/parallax/jsPDF) + [jsPDF-AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable) | PDF-Generierung |
| [Nominatim (OpenStreetMap)](https://nominatim.org/) | Geocoding von Adressen für die Karte |

## Projektstruktur

```
index.html                  Grundgerüst, Sidebar, Navigation, Templates
css/styles.css               Design (Ubuntu/Yaru-Farbschema, Light/Dark Mode)
js/utils.js                  Hilfsfunktionen (Formatierung, Toasts, Konstanten)
js/storage.js                Datenmodell + localStorage-Persistenz + Theme
js/dynamicList.js            Wiederverwendbare Listen-Komponente (Karten, Formulare,
                              Hinzufügen/Löschen/Duplizieren/Verschieben)
js/app.js                    App-Shell, Routing zwischen Sektionen, Reise-Modal
js/sections/overview.js      Übersicht & Reiseverwaltung
js/sections/budget.js        Budgetplaner
js/sections/itinerary.js     Tagesprogramm
js/sections/destinations.js  Ziele
js/sections/hotels.js        Hotels
js/sections/transportation.js Transport
js/sections/packing.js       Packliste
js/sections/documents.js     Wichtige Dokumente
js/sections/map.js           Interaktive Karte
js/sections/notes.js         Notizen
js/sections/pdfExport.js     PDF-Generierung
```

Jede Datei in `js/sections/` registriert eine Funktion unter `Sections.<name>`,
die vom Router in `app.js` beim Wechsel der Navigation aufgerufen wird.

## Datenhaltung

Alle Daten werden ausschließlich **lokal im Browser** unter dem `localStorage`-Key
`travelPlanner.v1` gespeichert (Theme separat unter `travelPlanner.theme`). Es gibt
**keine Server-Kommunikation** außer:

- Kartenkacheln von OpenStreetMap laden
- Adressen über die Nominatim-API in Koordinaten umwandeln (nur wenn die Karte
  geöffnet und „Locate All“ verwendet wird)

Das bedeutet auch:

- Daten sind an den jeweiligen Browser/Gerät gebunden. Ein anderer Browser oder
  ein privates/Inkognito-Fenster sieht andere (leere) Daten.
- Löschen des Browser-Verlaufs/Cache/Website-Daten löscht auch alle Reisen.
- Es gibt aktuell **keinen Export/Import** der Rohdaten (JSON) – nur den PDF-Export
  als druckfertiges Dokument.

## Bekannte Einschränkungen

- Kein Mehrbenutzerbetrieb, keine Synchronisation zwischen Geräten
- Geocoding über Nominatim ist rate-limitiert (ca. 1 Anfrage/Sekunde) – bei vielen
  Zielen kann „Locate All“ etwas dauern
- Karte funktioniert am zuverlässigsten über `http://` statt `file://`

## Benutzerhandbuch

Eine ausführliche, bebilderte Anleitung für Endnutzer befindet sich in
[`docs/handbuch.html`](docs/handbuch.html) – einfach im Browser öffnen.
