# vZEV Stromauswertung für BKW

Abrechnungstool für **virtuelle Zusammenschlüsse zum Eigenverbrauch (vZEV)** im Netzgebiet der BKW.
Es verteilt den Solarstrom anhand der 15-Minuten-Messdaten so auf die Teilnehmenden, wie die BKW
es tut, und erstellt pro Teilnehmer eine Rechnung mit Swiss QR-Zahlteil.

**Online nutzen:** https://vzev-ogimatte.vercel.app – keine Installation, keine Anmeldung.
Die Messdaten werden nur im Browser verarbeitet und nirgends hochgeladen.

---

## Was das Tool macht

- **Messdaten einlesen:** CSV- oder Excel-Export aus dem BKW-vZEV-Portal.
- **Solarstrom verteilen** wie die BKW, Intervall für Intervall:
  1. Die PV-Anlage deckt zuerst den Verbrauch am eigenen Anschluss (Eigenverbrauch).
  2. Der Überschuss wird im Verhältnis zum Restbedarf auf alle Teilnehmenden verteilt.

  Im Abgleich mit der *Energieübersicht* der BKW (April–August 2026) stimmen die Werte auf die
  Hundertstel-kWh.
- **Virtuelle Summenzählpunkte erkennen:** Die BKW liefert im Export zusätzlich die Summen des
  Zusammenschlusses (Netzbezug und Rücklieferung) als eigene Messpunkte. Das Tool erkennt sie
  automatisch und schliesst sie aus, damit nichts doppelt gezählt wird.
- **Tarife automatisch laden:** Energie, Netznutzung, Grundpreise, Messung und Konzessionsabgabe
  kommen aus der öffentlichen [BKW-Tarifdatei](https://www.bkw.ch/fileadmin/user_upload/tarife-json.json),
  jeweils für das Jahr der Abrechnungsperiode.
- **Grundkosten nach effektiven BKW-Kosten:** Grundpreise einmal pro vZEV, Messung pro Zähler
  und virtuelle Messung – tagesgenau und gleichmässig oder nach Netzbezug aufgeteilt.
- **Rechnungen erstellen:** Ein Wizard fragt Absender, IBAN und die Adressen der Teilnehmenden ab
  und erstellt pro Teilnehmer ein PDF:
  - Seite 1: Positionen, Total und Swiss QR-Zahlteil
  - Seite 2: Messwerte pro Monat, Herkunft des Stroms und Tagesverlauf (Ø 15-Minuten-Profil)
- **Auswertung im Browser:** Monatsübersicht, Kosten pro Teilnehmer, Tagesprofile, Zeitverlauf
  und Hinweise, wann sich Verbrauch am besten verschieben lässt.

## Voraussetzungen

- Ein vZEV im Netzgebiet der **BKW Energie AG**, angemeldet und mit Messdaten im vZEV-Portal.
- Die Teilnehmenden beziehen **Energy Blue im Einheitstarif** (Netzebene 7, Niederspannung).
  Doppeltarif sowie Energy Green und Grey sind nicht abgebildet.
- Für den QR-Zahlteil eine **IBAN oder QR-IBAN eines Schweizer oder Liechtensteiner Kontos**.

## So gehts

1. **Messdaten exportieren:** Im BKW-vZEV-Portal den gewünschten Zeitraum als CSV herunterladen
   (Dateiname z. B. `Messdaten_vZEV_<Name>.csv`). Am besten quartalsweise oder pro Kalenderjahr,
   siehe [Einschränkungen](#einschränkungen).
2. **Hochladen:** Datei auf die Seite ziehen.
3. **Messpunkte prüfen:** Für jeden Messpunkt Typ (*Verbrauch* / *Produktion*), Bezeichnung und
   **Zählernummer** eintragen. PV-Anlage und Verbrauch am selben Anschluss müssen dieselbe
   Zählernummer haben – nur dann wird der Eigenverbrauch zuerst gedeckt und der Zähler einmal
   gezählt. Virtuelle Summenzählpunkte stehen bereits auf *Ignorieren*.
4. **Tarife prüfen** (nach dem Hochladen, weil das Tool dabei die Tarife des passenden Jahres setzt):
   - **Rückliefervergütung:** steht nicht in der Tarifdatei. Den Satz der BKW-Rechnung
     (*Energy Return*) eintragen.
   - **Konzessionsabgabe:** ist auf die Gemeinde Reichenbach im Kandertal voreingestellt
     (1.50 Rp./kWh exkl. MWSt.). Für eine andere Gemeinde den Satz der eigenen BKW-Rechnung
     × 1.081 (MWSt.) eintragen.
   - **vZEV-Preis:** Anteil des Einheitstarifs für Solarstrom (Standard 90 %).
5. **Auswertung erstellen** und mit der BKW-Energieübersicht vergleichen.
6. **Rechnungen erstellen:** Absender & Konto → Empfänger → Vorschau / Download.
   Die Eingaben bleiben lokal im Browser gespeichert und sind beim nächsten Mal vorausgefüllt.

Vor dem ersten Versand eine Rechnung mit der eigenen Banking-App scannen.

### Format der Messdaten

Semikolon-getrennte CSV (so exportiert die BKW) oder Excel mit diesen Spalten:

```text
Messpunkt;Datum;Strombezug [kWh];Stromeinspeisung [kWh];Messdatengüte
CH1022201234500000000000000092766;1.4.2026 00:00:00;0.156;;W
```

Eine Vorlage mit Anleitung liegt unter [`vZEV_Import_Template.xlsx`](vZEV_Import_Template.xlsx).

## Wie gerechnet wird

| Position | Grundlage |
|---|---|
| Energie Einheitstarif | Netzbezug × (Energy Blue + Netznutzung) × 1.081. Die Netznutzung der Tarifdatei enthält bereits Systemdienstleistungen, Stromreserve, solidarisierte Kosten und die gesetzliche Förderabgabe. |
| Solarstrom | zugeteilter Solarstrom × vZEV-Preis (Anteil des Einheitstarifs) |
| Konzessionsabgabe | Netzbezug × Abgabe der Gemeinde × 1.081 |
| Grundpreise BKW | (Grundpreis Energie + Netz) pro Jahr × Tage / 365, einmal pro vZEV |
| Messung BKW | (Zähler × Messtarif + virtuelle Messung) pro Jahr × Tage / 365 |

Alle Beträge verstehen sich inkl. MWSt. Jede Zeile wird auf Rappen gerundet, das Total ist die
Summe der gerundeten Zeilen.

## Rechtliches

Massgebend sind Art. 16–16b der [Energieverordnung (EnV, SR 730.01)](https://www.fedlex.admin.ch/eli/cc/2017/763/de#art_16):

- Messung, Datenbereitstellung, Verwaltung und Abrechnung müssen im **vZEV-Vertrag schriftlich
  festgehalten** sein – also auch vZEV-Preis und Aufteilung der Grundkosten.
- **Unter Eigentümerinnen und Eigentümern** ist die Aufteilung frei vereinbar.
- **Mit Mieterinnen, Mietern, Pächterinnen oder Pächtern** gilt:
  - Externe Kosten werden verbrauchsabhängig verrechnet, ausgenommen die Messung
    (Art. 16a Abs. 2) → Aufteilung *Mieter-konform* wählen.
  - Solarstrom darf pauschal höchstens **80 %** des Standardtarifs kosten (Art. 16b Abs. 2).
    Mehr ist nur mit Nachweis der effektiven Kosten zulässig (Art. 16b Abs. 3).

Das Tool ersetzt keine Rechtsberatung. Es wird ohne Gewähr bereitgestellt; bitte die Ergebnisse
mit der BKW-Rechnung und der BKW-Energieübersicht abgleichen.

## Datenschutz

- Messdaten, Adressen und IBAN bleiben im Browser. Es gibt kein Konto und keine Datenbank.
- Die Eingaben des Rechnungs-Wizards (inkl. Logo) werden im `localStorage` des Browsers gespeichert.
- Der einzige Serveraufruf ist `/api/tarife`: Er lädt die öffentliche Tarifdatei der BKW und
  liefert nur die benötigten Werte zurück.

## Einschränkungen

- **Ein Tarifjahr pro Auswertung:** Reicht der Zeitraum über einen Jahreswechsel, gelten die
  Tarife des Anfangsjahres (das Tool warnt). Die Jahre deshalb getrennt auswerten.
- **Nur Einheitstarif Energy Blue**, Netzebene 7, Messung ohne Wandler.
- **Konzessionsabgabe und Rückliefervergütung** müssen für andere Gemeinden bzw. pro Quartal von
  Hand angepasst werden.
- **Batteriespeicher** werden nicht gesondert behandelt.

## Eigene Instanz

Das Repository ist eine statische Seite plus eine Vercel-Funktion; es braucht weder Build-Tool noch
`npm install`.

**Auf Vercel:** Repository forken, in Vercel importieren, fertig. `vercel.json` setzt den
Build-Schritt (`node scripts/build-version.js`, schreibt den Deployment-Stand), `api/tarife.js` läuft
als Serverless-Funktion.

**Lokal:**

```bash
npx --yes http-server -p 4173 -c-1 .
```

Dann `http://127.0.0.1:4173` öffnen. Die Tariffunktion läuft lokal nicht; das Tool verwendet dann
die in `index.html` hinterlegten Werte 2026 und zeigt einen Hinweis.

**Anpassen an den eigenen vZEV:**

| Datei | Was |
|---|---|
| `js/config.js` | `KNOWN`: eigene Messpunkte mit Typ, Bezeichnung und Zählernummer, damit sie beim Hochladen vorausgefüllt werden |
| `api/_lib/bkw-tarife.js` | `DEFAULTS`: Gemeinde (`municipality`, BKW-Gemeindenummer aus der Tarifdatei), Produkt, Netzebene, MWSt. |
| `index.html` | Rückfallwerte der Tarife, Standard für den vZEV-Preis |

Die BKW-Gemeindenummer steht in der Tarifdatei bei den Konzessionsabgaben
(`municipalityTaxes[].municipalityNumber`, z. B. `15143` für Reichenbach im Kandertal). Sie ist
nicht die BFS-Nummer. Für einen einmaligen Test liefert `/api/tarife?gemeinde=<Nummer>` die Werte
einer anderen Gemeinde.

## Aufbau

```text
index.html               Seite (Upload, Konfiguration, Auswertung, Rechnungs-Wizard)
css/main.css
js/parser.js             CSV/Excel einlesen, virtuelle Summenzählpunkte erkennen
js/calculator.js         Verteilung des Solarstroms, Grundkosten, Tagesprofil
js/renderer.js           Tabellen und Diagramme (Chart.js)
js/tariffs.js            Tarife von /api/tarife übernehmen
js/invoice.js            Rechnungs-PDF (jsPDF)
js/qrbill.js             Swiss QR-Zahlteil (SIX IG QR-bill v2.3)
js/wizard.js             Rechnungs-Wizard
js/version.js            Anzeige des Deployment-Stands
api/tarife.js            Vercel-Funktion: BKW-Tarifdatei laden
api/_lib/bkw-tarife.js   Tarife pro Jahr aus der BKW-Datei berechnen
scripts/build-version.js schreibt version.json beim Build
```

Bibliotheken (per CDN): SheetJS, Chart.js, jsPDF, qrcode-generator.

## Mitmachen

Fehler, Abweichungen zur BKW-Rechnung oder Wünsche bitte als
[Issue](https://github.com/matteotrachsel/vZEV/issues) melden – am besten mit dem Zeitraum und den
betroffenen Positionen der BKW-Rechnung.

Dieses Projekt ist unabhängig und steht in keiner Verbindung zur BKW Energie AG.
