---
layout: post
title: Ein Jahr Smart Meter, dynamischer Stromtarif und Heimspeicher (ohne PV)
subtitle: 'Ein praxisorientierter Erfahrungsbericht: Nutzen, Kosten, Technik und Beantragung'
description: >-
  Erfahrungen mit iMS, dynamischem Stromtarif und Heimspeicher ohne PV – von der Beantragung bis zur automatisierten Speichersteuerung.
image: >-
  /assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/00_rabot-boersenpreis-tagesverlauf_title.png
optimized_image: >-
  /assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/00_rabot-boersenpreis-tagesverlauf_title.png
category: how-to
tags:
  - Smart Meter
  - intelligentes Messsystem
  - dynamischer Stromtarif
  - Heimspeicher
  - Energiewende
  - Rabot Energy
  - ENTEGA
  - Marstek
author: gregorherda
paginate: true
---

_Wen diese Statistik unten zu Deutschlands Smart-Meter-Ausbau im europäischen Vergleich genauso beschämt wie mich und wer daran etwas ändern will, gerne weiterlesen ([Quelle Dresdner Neueste Nachrichten](https://www.dnn.de/wirtschaft/eu-schlusslicht-warum-der-smart-meter-ausbau-in-deutschland-stockt-PYGAPDOSUBFNLBGHT6T7CBBWWE.html))._

![Smart-Meter-Ausbau: Deutschland ist EU-Schlusslicht](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/01_smart-meter-ausbau-eu-vergleich.png)

| ![Podcast Lage der Nation](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/02_podcast-lage-der-nation.png){: width="90"} | **Zum Einstieg: Der Podcast „Lage der Nation"**<br>Wer sich vor dem Lesen einen Hintergrund anhören möchte: Der Politik-Podcast „Lage der Nation" von Philip Banse und Ulf Buermeyer hat dem Thema mehrere Segmente gewidmet.<br>**15 Min. Hintergrund** – „[Energiewende: Deutschlands Smart Meter Desaster](https://pca.st/episode/3793b4ae-d7b3-44bb-9cb6-7149c8a976f3?t=2284)" (intelligente Messsysteme mit Smart-Meter-Gateway vs. moderne Messeinrichtungen), Folge 423, ab ca. 38:00<br>**25 Min. Nachtrag** – „[SmartMeter: Eure Erfahrungen und einige Updates](https://pca.st/episode/f0fd9bb3-7ea4-49d4-a710-c3379be86a8a?t=5466)", Folge 424, ab ca. 1:31:00 |

- [Was bringt mir ein Smart Meter und ein dynamischer Stromtarif? {#was-bringt-mir-ein-smart-meter-und-ein-dynamischer-stromtarif}](#was-bringt-mir-ein-smart-meter-und-ein-dynamischer-stromtarif-was-bringt-mir-ein-smart-meter-und-ein-dynamischer-stromtarif)
  - [Direkte finanzielle Vorteile {#direkte-finanzielle-vorteile}](#direkte-finanzielle-vorteile-direkte-finanzielle-vorteile)
  - [Systemischer Nutzen {#systemischer-nutzen}](#systemischer-nutzen-systemischer-nutzen)
- [Wie sieht so eine App eines dynamischen Tarifs aus? {#wie-sieht-so-eine-app-eines-dynamischen-tarifs-aus}](#wie-sieht-so-eine-app-eines-dynamischen-tarifs-aus-wie-sieht-so-eine-app-eines-dynamischen-tarifs-aus)
- [Wer kann einen Smart Meter bekommen und was kostet der Einbau bzw. der Betrieb? {#wer-kann-einen-smart-meter-bekommen-und-was-kostet-der-einbau-bzw-der-betrieb}](#wer-kann-einen-smart-meter-bekommen-und-was-kostet-der-einbau-bzw-der-betrieb-wer-kann-einen-smart-meter-bekommen-und-was-kostet-der-einbau-bzw-der-betrieb)
  - [Pflichtgruppe vs. optionaler und freiwilliger Einbau {#pflichtgruppe-vs-optionaler-und-freiwilliger-einbau}](#pflichtgruppe-vs-optionaler-und-freiwilliger-einbau-pflichtgruppe-vs-optionaler-und-freiwilliger-einbau)
  - [Kostenüberblick {#kostenueberblick}](#kostenüberblick-kostenueberblick)
- [Was ist der Unterschied zwischen „intelligentem Messsystem (iMS)" und „moderner Messeinrichtung"? {#was-ist-der-unterschied-zwischen-intelligentem-messsystem-ims-und-moderner-messeinrichtung}](#was-ist-der-unterschied-zwischen-intelligentem-messsystem-ims-und-moderner-messeinrichtung-was-ist-der-unterschied-zwischen-intelligentem-messsystem-ims-und-moderner-messeinrichtung)
  - [Begriffsklärung {#begriffsklaerung}](#begriffsklärung-begriffsklaerung)
  - [Nachrüstung einer modernen Messeinrichtung per Zusatzgerät {#nachruestung-einer-modernen-messeinrichtung-per-zusatzgeraet}](#nachrüstung-einer-modernen-messeinrichtung-per-zusatzgerät-nachruestung-einer-modernen-messeinrichtung-per-zusatzgeraet)
  - [Technische Voraussetzung: Kommunikationsanbindung des Smart-Meter-Gateways {#technische-voraussetzung-kommunikationsanbindung-des-smart-meter-gateways}](#technische-voraussetzung-kommunikationsanbindung-des-smart-meter-gateways-technische-voraussetzung-kommunikationsanbindung-des-smart-meter-gateways)
  - [Ein Gateway für mehrere Messsysteme {#ein-gateway-fuer-mehrere-messsysteme}](#ein-gateway-für-mehrere-messsysteme-ein-gateway-fuer-mehrere-messsysteme)
- [Bei wem muss ich den Smart Meter beantragen? {#bei-wem-muss-ich-den-smart-meter-beantragen}](#bei-wem-muss-ich-den-smart-meter-beantragen-bei-wem-muss-ich-den-smart-meter-beantragen)
  - [Der Prozess in der Theorie {#der-prozess-in-der-theorie}](#der-prozess-in-der-theorie-der-prozess-in-der-theorie)
  - [Der Prozess in der Praxis: ein Erfahrungsbericht (Oktober 2025 bis Juni 2026) {#der-prozess-in-der-praxis-ein-erfahrungsbericht-oktober-2025-bis-juni-2026}](#der-prozess-in-der-praxis-ein-erfahrungsbericht-oktober-2025-bis-juni-2026-der-prozess-in-der-praxis-ein-erfahrungsbericht-oktober-2025-bis-juni-2026)
  - [Erfahrungsbericht zur zeitnahen Dateneinsicht {#erfahrungsbericht-zur-zeitnahen-dateneinsicht}](#erfahrungsbericht-zur-zeitnahen-dateneinsicht-erfahrungsbericht-zur-zeitnahen-dateneinsicht)
- [Fazit: Das Verhältnis zum Stromsystem und dem eigenen Verbrauch verändert sich grundlegend {#fazit-das-verhaeltnis-zum-stromsystem-und-dem-eigenen-verbrauch-veraendert-sich-grundlegend}](#fazit-das-verhältnis-zum-stromsystem-und-dem-eigenen-verbrauch-verändert-sich-grundlegend-fazit-das-verhaeltnis-zum-stromsystem-und-dem-eigenen-verbrauch-veraendert-sich-grundlegend)
- [Der Game Changer: Heimspeicher (ohne PV!) {#der-game-changer-heimspeicher-ohne-pv}](#der-game-changer-heimspeicher-ohne-pv-der-game-changer-heimspeicher-ohne-pv)

## Was bringt mir ein Smart Meter und ein dynamischer Stromtarif? {#was-bringt-mir-ein-smart-meter-und-ein-dynamischer-stromtarif}

Ein dynamischer Stromtarif koppelt den Strompreis an den stündlichen oder viertelstündlichen Börsenstrompreis (Day-Ahead- bzw. Intraday-Markt), statt wie klassische Tarife einen über Monate fixen Cent-Betrag pro kWh zu berechnen. Damit lohnt es sich, den eigenen Verbrauch – etwa das Laden eines E-Autos, den Betrieb einer Wärmepumpe oder das Anwerfen der Waschmaschine – gezielt in günstige oder sogar negative Preisfenster zu verlegen.

### Direkte finanzielle Vorteile {#direkte-finanzielle-vorteile}

- Niedrigere Durchschnittskosten: In Stunden mit hohem Angebot an Wind- und Solarstrom fällt der Börsenpreis oft deutlich unter den Durchschnitt.

| ![Rabot App: Börsenpreis im Tagesverlauf](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/03_rabot-boersenpreis-tagesverlauf.png) | ![Cockpit App: negativer Börsenpreis am 1. Mai 2026](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/04_cockpit-negativer-boersenpreis-1-mai-2026.png) |

> Im Bild oben rechts ein Extrembeispiel vom 1. Mai 2026 mit einem Börsenpreis von -50.00ct/kWh. Die Preise des Folgetages werden täglich gegen 13/14 Uhr bekanntgegeben (daher „Day-Ahead“), womit sich Verbräuche von Tag zu Tag besser planen lassen.

- Kein pauschaler Risikoaufschlag: Klassische Fixpreistarife kalkulieren einen Risikopuffer für Preisschwankungen ein; dynamische Tarife geben die Marktpreise direkt weiter, ohne diesen Aufschlag.

- Transparenz: Verbrauchs- und Preisdaten stehen, je nach App, in der Regel taggenau oder viertelstundengenau zur Verfügung (siehe Abschnitt 2).

### Systemischer Nutzen {#systemischer-nutzen}

- Netzdienliches Verhalten wird finanziell belohnt – wer seinen Verbrauch an Erzeugungsspitzen ausrichtet, entlastet das Stromnetz und trägt zur Integration erneuerbarer Energien bei.

- Ein Smart Meter (intelligentes Messsystem) ist technische Voraussetzung für dynamische Tarife, da nur er die dafür nötige viertelstündliche Messung und Übermittlung der Verbrauchsdaten liefert.

Wichtig einzuordnen: Ob sich ein dynamischer Tarif tatsächlich rechnet, hängt stark vom individuellen Lastprofil ab. Haushalte mit steuerbaren Großverbrauchern (Wärmepumpe, Wallbox, Batteriespeicher) und der Bereitschaft, Verbrauch aktiv zu verschieben, profitieren am meisten. Ohne solche Flexibilität bleibt der Vorteil gegenüber einem guten Fixpreistarif oft gering.

## Wie sieht so eine App eines dynamischen Tarifs aus? {#wie-sieht-so-eine-app-eines-dynamischen-tarifs-aus}

Die folgende Tabelle stellt die Apps zweier Anbieter von dynamischen Stromtarifen gegenüber, die ich beide (mit Stromanbieterwechsel im Juli 2026) nacheinander im Live-Betrieb genutzt habe: der Cockpit-App von Energy Market Solutions/ENTEGA und der App von Rabot Energy. Beide zeigen Verbrauch und Preis im Zeitverlauf, unterscheiden sich aber in Detailtiefe und Zusatzfunktionen.

| **Cockpit App (Energy Market Solutions / ENTEGA)** | **Rabot Energy App** |
|:---:|:---:|
| ![Monatsverbrauch in kWh](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/05_cockpit-monatsverbrauch-kwh.jpg) | ![Monatsverbrauch in kWh](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/06_rabot-monatsverbrauch-kwh.jpg) |
| _Balkendiagramm des Tagesverbrauchs (kWh) im Monatsverlauf, überlagert von einer Linie des Day-Ahead-Börsenpreises (ct/kWh). Antippen einer Säule öffnet ein Detail-Popup mit Verbrauch und Preis des jeweiligen Tages._ | _Ebenfalls Balken- plus Preislinien-Diagramm, ergänzt um eine Statistik-Kachelreihe: Monats-Gesamtverbrauch, Tages-Durchschnitt, höchster und niedrigster Tagesverbrauch inkl. Datum. Hinweis, dass viertelstündlich („zu 15-Minuten-Preisen") abgerechnet wird._ |
| ![Tagesverbrauch in Euro](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/07_cockpit-tagesverbrauch-euro.jpg) | ![Tagesverbrauch in kWh](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/08_rabot-tagesverbrauch-kwh.jpg) |
| _Tagesansicht als Flächendiagramm der Kosten (€) über 24 Stunden, überlagert mit der Preislinie. Verbrauchsspitzen lassen sich visuell mit Niedrigpreis- oder Negativpreisfenstern abgleichen._ | _Tagesansicht als Balkendiagramm, und Kachelansicht inkl. höchstem und niedrigstem Stundenverbrauch samt Uhrzeit sowie Gesamt-Tagesverbrauch – granularer aufgeschlüsselt als die Cockpit-Tagesansicht._ |
| ![Monatskosten in Euro](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/09_cockpit-monatskosten-euro.png) | ![Monatskosten in Euro](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/10_rabot-monatskosten-euro.jpg) |
| _Monatskosten-Ansicht mit Balkendiagramm der Tageskosten inkl. der jeweiligen Börsenpreise im Tagesdurchschnitt._ | _Monatskosten-Ansicht mit Balkendiagramm der Tageskosten inkl. der jeweiligen Börsenpreise im Tagesdurchschnitt.sowie einer scrollbaren Liste „Tägliche Kosten" mit Einzelwerten pro Tag._ |
| ![Push-Benachrichtigung zu Extrempreisen](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/11_cockpit-push-negative-preise.jpg) | ![Börsenpreiskurve inkl. Folgetag](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/12_rabot-boersenpreis-folgetag.png) |
| _Proaktive Push-Benachrichtigungen, z. B. „Morgen gibt es negative Preise!" mit konkretem Zeitfenster – hilfreich, um Verbrauch aktiv zu verschieben, ohne die App offen zu haben. Einschließen/Ausschließen von Steuern/Abgaben im Börsenpreis nicht möglich._ | _Gegen 13/14 Uhr Erweiterung der Börsenpreiskurve um die des Folgetages zur besseren Planung des Verbrauchs, jedoch keine Einordnung (besonders hoch oder niedrig) oder Push-Benachrichtigung wie bei Cockpit. Radio-Button, um den Strompreis inklusive/exklusive Steuern und Abgaben anzuzeigen._ |
| ![Verbrauchsvergleich mit Vormonat und ähnlichen Haushalten](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/13_cockpit-verbrauchsvergleich.png) | ![Monatsübersicht und Ersparnisse](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/14_rabot-monatsuebersicht-ersparnisse.png) |
| _Vergleich des Durchschnittsverbrauchs im aktuellen Monat mit denen im Vormonat sowie mit ähnlichen Haushalten_ | _Bis-dato Monatsverbrauch in kWh und EUR sowie „Ersparnisse“ in CO2 und EUR, obwohl Berechnungsgrundlage aus dem Tooltip nicht hervorgeht. Kein Äquivalent der Cockpit-Vergleichsfunktion._ |

**Fazit:** Beide Apps bieten im Kern dieselben Bausteine – Monats- und Tagesansicht, Umschalter zwischen kWh und €, Überlagerung von Verbrauch und Börsenpreis. Cockpit punktet mit proaktiven Preisalarmen und der Vergleichsfunktion, Rabot mit einer eleganteren Optik, dichteren, kachelbasierten Kennzahlendarstellung, und der wahlweisen Darstellung der Steuern-/Abgabenkomponente des Strompreises.

## Wer kann einen Smart Meter bekommen und was kostet der Einbau bzw. der Betrieb? {#wer-kann-einen-smart-meter-bekommen-und-was-kostet-der-einbau-bzw-der-betrieb}

### Pflichtgruppe vs. optionaler und freiwilliger Einbau {#pflichtgruppe-vs-optionaler-und-freiwilliger-einbau}

Das Messstellenbetriebsgesetz (MsbG) unterscheidet drei Fallgruppen ([Bundesnetzagentur](https://www.bundesnetzagentur.de/DE/Vportal/Energie/Metering/start.html)):

- *Pflichteinbau:* gilt automatisch bei einem Jahresverbrauch über 6.000 kWh, bei registrierender Leistungsmessung (RLM), bei steuerbaren Verbrauchseinrichtungen nach § 14a EnWG (z. B. Wärmepumpe, Wallbox) und bei Erzeugungsanlagen mit mehr als 7 kW installierter Leistung.

- *Optionaler Einbau:* bei Jahresverbrauch bis 6.000 kWh oder Erzeugungsanlagen mit 1–7 kW kann der grundzuständige Messstellenbetreiber (MSB) freiwillig ein intelligentes Messsystem statt einer modernen Messeinrichtung einbauen – die Entscheidung ist dann für die Kundschaft bindend und muss geduldet werden.

- **<u>Freiwilliger Einbau auf Kundenwunsch:</u> seit 2025 kann jede Kundin und jeder Kunde den vorzeitigen Einbau eines intelligenten Messsystems selbst beim MSB beantragen, auch außerhalb der Pflichtgruppe.**

### Kostenüberblick {#kostenueberblick}

Die Bundesnetzagentur legt gesetzliche Preisobergrenzen (POG) für Einbau und Betrieb durch den grundzuständigen MSB fest. Die folgende Tabelle fasst die für Privathaushalte relevanten Werte zusammen:

| **Kostenart** | **Höhe** | **Wann fällig?** |
|----|----|----|
| Einmaliges Entgelt für freiwilligen Einbau (außerhalb Pflichtgruppe) | Bis 100 € (Angemessenheit gesetzlich vermutet) | Einmalig bei Bestellung/nach Einbau |
| Jährliches Entgelt bei optionalem Einbaufall (\< 6.000 kWh bzw. ≤ 7 kW Erzeugungsleistung) | Bis 30 € brutto/Jahr (Angemessenheit gesetzlich vermutet) | Laufend, ab Einbau |
| Preisobergrenze Pflichteinbau, 6.000–10.000 kWh/Jahr | 40 €/Jahr | Laufend |
| Moderne Messeinrichtung (Einbau + Betrieb) | Max. 25 €/Jahr, unabhängig vom Verbrauch | Laufend |
| Umbau/Vergrößerung des Zählerschranks, falls kein Platz für SMGW | Kein gesetzlicher Deckel – Einzelfallpreis, in der Praxis bis zu mehreren hundert bis rund 2.000 € möglich | Einmalig, falls nötig; trägt i. d. R. die anschlussnehmende Person (Vermieter/-in) |

## Was ist der Unterschied zwischen „intelligentem Messsystem (iMS)" und „moderner Messeinrichtung"? {#was-ist-der-unterschied-zwischen-intelligentem-messsystem-ims-und-moderner-messeinrichtung}

### Begriffsklärung {#begriffsklaerung}

**Moderne Messeinrichtung (mME):** ein digitaler Stromzähler, der Verbrauchswerte tages-, wochen-, monats- und jahresbezogen direkt am Gerät anzeigt, aber nicht in ein Kommunikationsnetz eingebunden ist. Die Daten müssen vor Ort ausgelesen werden.

**Intelligentes Messsystem (iMS bzw. iMSys):** besteht aus einer modernen Messeinrichtung plus einem Smart-Meter-Gateway (SMGW), das die Messwerte verschlüsselt über ein Kommunikationsnetz an den Messstellenbetreiber, Netzbetreiber und – mit Zustimmung – an den Stromlieferanten übermittelt.

**<u>ACHTUNG: Nur ein iMS ermöglicht Fernablesung, monatliche Verbrauchsübersichten vom MSB und den Abschluss eines dynamischen Stromtarifs.</u>**

### Nachrüstung einer modernen Messeinrichtung per Zusatzgerät {#nachruestung-einer-modernen-messeinrichtung-per-zusatzgeraet}

Moderne Messeinrichtungen besitzen eine offene Infrarot-Schnittstelle am Zähler. Über diese lässt sich mit einem handelsüblichen optischen Zusatzgerät – etwa dem [Tibber Pulse](https://tibber.com/de/pulse) oder einem „Watt Wächter" – der Zählerstand quasi in Echtzeit auslesen und in eine App übertragen. Für die Erstkonfiguration ist üblicherweise die Eingabe eines vom Netzbetreiber vergebenen PIN-Codes über eine spezielle App per Infrarot nötig.

- **Wichtige Einschränkung:** Ein solches Zusatzgerät liest nur lokal aus und ersetzt nicht die offizielle, eichrechtlich verbindliche Messwertübermittlung an den Messstellenbetreiber. Es kann daher als Komfortfunktion für die eigene Optimierung dienen, ist aber kein rechtlicher Ersatz für ein iMS, wenn der Lieferant für die Abrechnung eines dynamischen Tarifs auf viertelstundengenaue, vom MSB gelieferte Werte angewiesen ist.

- Ein **Erfahrungsbericht**, der verdeutlich, dass die technischen Vorraussetzungen teils unterschiedlich widergegeben werden: DIGImeto (der Messstellenbetreiber) erklärte mir, ein Zusatzgerät reiche für einen zeitvariablen Tarif aus. Energy Market Solutions/ENTEGA (der Stromlieferant) widersprach dem ausdrücklich und bestand darauf, dass für die Abrechnung eines viertelstündlichen dynamischen Tarifs ein iMS „zwingend erforderlich" sei, weil der Lieferant ausschließlich mit den vom MSB übermittelten Werten abrechnet. Sachlich ist die Position des Lieferanten hier nachvollziehbar: Ein dynamischer Tarif mit viertelstündlicher Abrechnung setzt eine offizielle, automatisierte Datenübermittlung voraus, die nur ein iMS bietet – ein privates Zusatzgerät liefert diese Daten nicht in der vom Lieferanten benötigten, rechtlich verwertbaren Form.

- Bietet der zuständige (grundzuständige) MSB keine intelligenten Messsysteme oder Zusatzgeräte in zumutbarer Zeit an, steht es Kundinnen und Kunden grundsätzlich frei, für den Messstellenbetrieb zu einem wettbewerblichen MSB zu wechseln – dieser ist allerdings nicht an die gesetzlichen Preisobergrenzen des grundzuständigen MSB gebunden, sodass ein Wechsel im Einzelfall teurer ausfallen kann.

### Technische Voraussetzung: Kommunikationsanbindung des Smart-Meter-Gateways {#technische-voraussetzung-kommunikationsanbindung-des-smart-meter-gateways}

Das Smart-Meter-Gateway verbindet sich über seine WAN-Schnittstelle (Wide Area Network) mit dem sogenannten Gateway-Administrator und weiteren berechtigten Marktteilnehmern, um Messwerte sicher und verschlüsselt zu übertragen. Für diese WAN-Anbindung kommen in der Praxis mehrere Technologien in Frage: Mobilfunk (LTE/GPRS), Breitband-Powerline (PLC) oder eine feste Internetanbindung über Ethernet. In den meisten realen Installationen – insbesondere dort, wo kein separater Internetanschluss im Zählerschrank verfügbar ist – wird die WAN-Anbindung über ein eigenes, im Gateway integriertes Mobilfunkmodul realisiert. Ausreichender Mobilfunkempfang am Einbauort (häufig im Keller) ist deshalb in der Praxis regelmäßig eine faktische Voraussetzung für eine reibungslose Inbetriebnahme.

![WAN-Mobilfunkantenne des Smart-Meter-Gateways](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/15_smgw-mobilfunkantenne.jpg)

_Außerhalb des Zählerschranks montierte WAN-Mobilfunkantenne des Smart-Meter-Gateways._

### Ein Gateway für mehrere Messsysteme {#ein-gateway-fuer-mehrere-messsysteme}

Nach dem Einbau des ersten intelligenten Messsystems mit Smart-Meter-Gateway in einem Zählerschrank können sich weitere moderne Messeinrichtungen über dasselbe Gateway anbinden lassen – dies wird als sogenannte „1:n-Lösung" bezeichnet (ein Gateway, mehrere Zähler). Die Anbindung erfolgt entweder per Kabel über das Local Metrological Network (LMN) oder – bei neueren Lösungen – per Funk (Wireless M-Bus nach OMS-Standard), was den Einbau deutlich vereinfacht, da kein für Verkabelung geeigneter, gemeinsamer Zählerschrank mehr erforderlich ist. In der Praxis wurden bereits Installationen mit bis zu 20–30 Zählern an einem einzigen Gateway umgesetzt ([Wikipedia](https://de.wikipedia.org/wiki/Smart-Meter-Gateway)).

- Praktische Einschränkung: Seit der Gesetzesnovelle vom 25.02.2025 können die Preisobergrenzen für jeden zusätzlichen Zählpunkt, an dem ein weiteres iMS eingebaut wird (z. B. für eine separat gemessene Wärmepumpe), gesondert addiert werden – die 1:n-Technik spart zwar Hardware- und Installationskosten, hebt die Kostenpflicht pro Zählpunkt aber nicht auf.

## Bei wem muss ich den Smart Meter beantragen? {#bei-wem-muss-ich-den-smart-meter-beantragen}

### Der Prozess in der Theorie {#der-prozess-in-der-theorie}

Für die Beauftragung eines intelligenten Messsystems gibt es laut den grundzuständigen Messstellenbetreibern grundsätzlich zwei Wege:

- **Über den Stromlieferanten:** Wer einen dynamischen Tarif abschließt, meldet dies in der Regel beim Lieferanten an; dieser übernimmt üblicherweise die Beauftragung des passenden Tarifanwendungsfalls (TAF) beim MSB im Rahmen des sogenannten Universalbestellprozesses.

- **Direkt durch die Kundin oder den Kunden:** Unabhängig vom Lieferanten – oder wenn der Lieferant auf den MSB verweist – kann der Einbau auch selbst über ein Bestellformular beim grundzuständigen Messstellenbetreiber beauftragt werden.

In der Theorie klingt das nach einem klaren, arbeitsteiligen Prozess: Der Lieferant meldet den Tarifwechsel und den benötigten Tarifanwendungsfall, der MSB führt den Einbau durch, der Netzbetreiber erhält die Messwerte zur Netznutzungsabrechnung. In der Praxis kann diese Arbeitsteilung jedoch zu genau der Verantwortungslücke führen, die im nächsten Abschnitt beschrieben ist.

### Der Prozess in der Praxis: ein Erfahrungsbericht (Oktober 2025 bis Juni 2026) {#der-prozess-in-der-praxis-ein-erfahrungsbericht-oktober-2025-bis-juni-2026}

In meinem konkreten Fall wird deutlich, wie die noch recht junge Branche und nicht ganz eingespielten Abläufe zwischen Stromlieferanten (hier Energy Market Solutions/ENTEGA), Messstellenbetreiber (hier DIGImeto) und Netzbetreiber (hier SachsenNetze) in der Praxis zu Verzögerungen und widersprüchlichen Aussagen führen kann:

- Mitte Oktober 2025: Ankündigung *des Netzbetreibers* (nicht des MSB) des geplanten Einbaus einer mME ab Februar 2026 – daraufhin meine Anfrage Ende Oktober zur Bestätigung, ob es sich tatsächlich um eine mME oder einen Smart Meter handelt (ich war damals noch recht unbelesen zu dem Thema).

- Mitte *Dezember* 2025: Weiterleitung der Anfrage vom Netzbetreiber an den MSB, welcher bestätigt, dass es sich um eine mME handelt, und erklärt, der freiwillige Einbau eines iMS koste einmalig 100 € brutto, und verweist bezüglich der TAF-Bestellung auf den Stromlieferanten (zugleich hält der MSB, wie oben erwähnt, auf meine Anfrage ein Infrarot-Zusatzgerät für ausreichend, was dem späteren Standpunkt des Stromlieferanten widerspricht).

- Ende Januar 2026: der Stromlieferant erklärt, „laut Aussage des MSB“—Schriftverkehr hatte ich weitergeleitet—müsse der Antrag direkt vom Nutzer der Verbrauchsstelle gestellt werden (was der MSB im Schriftverkehr nie formuliert hatte) – der Stromlieferant könne diesen nicht stellvertretend einreichen. Dies steht im Spannungsverhältnis zur allgemeinen Erwartung, dass der Stromlieferant die TAF-Bestellung übernimmt.

- Februar 2026: MSB teilt, wiederum auf meine Anfrage, mit, dass der Zählerwechselauftrag noch nicht an den Serviceleister weitergegeben wurde, und stellt fest, dass ohne Beauftragung durch den Lieferanten standardmäßig lediglich eine mME statt eines iMS eingebaut würde. MSB teilte mir außerdem mit, eine schriftliche Bestätigung vom Lieferanten zu beschaffen, falls der Lieferant den Universalbestellprozess nicht auslösen könne.

- Ende Februar 2026: der Lieferant verweist mich für den Smart-Meter-Einbau *an den Netzbetreiber*; der Netzbetreiber verweist mich im Anschluss postwendend zurück an den Stromlieferanten. Der Netzbetreiber ist dabei ohnehin nicht die richtige Adresse, da für den Messstellenbetrieb – anders als für das Netz – der MSB zuständig ist. *Dem Wahnsinn nahe*, leite ich den Schriftverkehr parallel sowohl an den MSB und den Lieferanten weiter.

- Anfang März 2026: Der MSB antwortet „vielen Dank, dass Sie uns den Nachweis von Ihrem Stromlieferanten geschickt haben. Wir bedauern, dass dieser die Beauftragung für den Einbau eines intelligenten Messsystems ablehnt.“ Der MSB löst nun selbst endlich den Einbauauftrag aus und teilt einen Montage-Termin für 27.3. mit. Da die Datenweiterleitung aber immer 1. eines Monats eingerichtet worden sein muss, startet die Abrechnung per Lastgangprofil (also tatsächlichem viertelstündlichem Verbrauch erst zum

- 1.5.2026, <u>sechs Monate nach der ersten Anfrage an den Netzbetreiber:</u> die Abrechnung per Lastgangprofil beginnt endlich.

Im Ergebnis verwies jede Partei – Lieferant, Messstellenbetreiber und Netzbetreiber –auf eine andere, ohne dass eine von ihnen den Vorgang aktiv zum Abschluss brachte. Für Betroffene in einer ähnlichen Lage lohnt es sich, auf Basis dieser Erfahrung von Anfang an schriftlich (auch per E-Mail) zu kommunizieren, explizit und mehrmals nach dem Bearbeitungsstand des Universalbestellprozesses beim MSB zu fragen und sich – wie in diesem Fall geschehen – eine schriftliche Zuständigkeitsklärung geben zu lassen, sobald sich Lieferant, MSB und Netzbetreiber gegenseitig die Verantwortung zuschieben.

### Erfahrungsbericht zur zeitnahen Dateneinsicht {#erfahrungsbericht-zur-zeitnahen-dateneinsicht}

Es dauerte anschließend noch bis Anfang Juni, bis die Verbrauchsdaten, mit einer Verzögerung von ca. 2-3 Tagen in der App des Stromlieferanten auftauchten. Zuvor waren lediglich Prognosedaten und nur vereinzelte „Verbrauchsdaten“ einzusehen. Auf mehrmalige telefonische Anfrage teilte der EMS-Kundendienst mit, der MSB übermittle die Daten immer nur einmal im Monat, am Anfang des Monats (auch nicht zum 1. eines jeden Monats für den Vormonat, sondern zu einem „unbestimmten Zeitpunkt“). Dies war nachweislich eine falsche Aussage, da die Daten letztlich doch fortlaufend und mit einer Verzögerung von nur ca. 2-3 Tagen (bei Rabot sogar am Folgetag) in der App einsehbar waren. Dies zeigt, dass selbst die eigenen Kundendienstmitarbeiter von Stromlieferanten teilweise noch unzureichend geschult sind.

Der MSB stellt die Verbrauchsdaten zusätzlich über eine eigene Online-Plattform („VDIS“) zur Verfügung, in der die Verbräuche noch detaillierter als in der App des Stromlieferanten, nämlich auf viertelstündlicher Basis, eingesehen werden können. Auf die Existenz dieser Plattform wird jedoch nur versteckt über eine auf der Internetseite des MSB verfügbare PDF hingewiesen. Die Zugangsdaten hierfür wurden erst nach mehrmaliger Nachfrage des Kunden bereitgestellt. Eine automatische Bereitstellung der Zugangsdaten—z.B. gleich nach Installation und Live-Schaltung des iMS—erfolgte nicht.

## Fazit: Das Verhältnis zum Stromsystem und dem eigenen Verbrauch verändert sich grundlegend {#fazit-das-verhaeltnis-zum-stromsystem-und-dem-eigenen-verbrauch-veraendert-sich-grundlegend}

Bereits am ersten Tag, an dem das tatsächliche Lastgangprofil übermittelt wurde, stellte sich bei mir eine Veränderung der eigenen Wahrnehmung ein: jede Tasse Tee, jeder Betrieb des Geschirrspülers oder der Waschmachine, ja sogar das Aufladen von Handy, Powerbank und Staubsauger, stand nun in einer viel direkteren Verbindung zum Wind, zur Sonne, und dem Verbrauch der anderen Netzteilnehmer – transparent und unmissverständlich visualisiert durch die täglich vorhersehbaren Aufs und Abs des Strompreises.

Es ist schwer in Worte zu fassen, welche Bewusstseinsveränderung hier von statten geht, aber sie ist faszinierend und nachhaltig. Mancher mag sich fragen, ob man sich nicht dem ständigen Blick auf die Strompreise unterwirft, doch ich finde den Effekt gerade ermächtigend. Genau wie Wind und Wetter im ständigen Wandel begriffen sind, passt sich der eigene Verbrauch nun zeitlich an dieses dynamische, atmende Stromsystem an. Hatte ich zuvor jemals die Zeitvorwahlfunktion meines Geschirrspülers oder meiner Waschmachine benutzt? Never. Wozu auch? Strom ist immer da und man bezahlt, was man bezahlt – egal ob man zur stromtechnischen Rush Hour verbraucht oder nicht.

Und jetzt? Die Frage stellt sich fast gar nicht.

## Der Game Changer: Heimspeicher (ohne PV!) {#der-game-changer-heimspeicher-ohne-pv}

Ein letzter Nachtrag: nach meinem Wechsel zu Rabot Energy, bin ich auf ihr [Rabot Flow](https://www.rabot.energy/batteriespeicher/) Angebot aufmerksam geworden.

Und darum geht‘s: Was wäre, wenn man den Strom, wenn er günstig ist, speichern und, wenn er teuer ist, einfach selbst nutzen könnte? Besser noch: was wäre, wenn ich alles, was ich an günstigem Speicherstrom *nicht* verbrauche (z.B. weil ich weiterhin meine Verbräuche auf die „Täler“ der Strompreiskurve verlagere), dann zu den höheren Preisen ins Netz einspeisen könnte und noch dafür bezahlt werde?

Geht das alles automatisch, ohne Elektriker und ohne PV-Anlage?

**Geht!**

Sobald der Heimspeicher von Marstek (ein modular erweiterbarer Venus A mit 2,12 kWh Kapazität) in der App und im [Marktstammdatenregister](https://www.marktstammdatenregister.de/MaStR) registriert ist, erfahre ich transparent aufgeschlüsselt, was ich an Mehrausgaben für Ladekosten habe, was ich durch den Eigenverbrauch der günstigeren Energie spare und was ich durch die Einspeisung ins Netz eingenommen habe.

![Rabot Flow: Preisvorteil des Heimspeichers](/assets/img/uploads/2026-12-08-smart-meter-dynamischer-stromtarif-heimspeicher/16_rabot-flow-preisvorteil.png)

Am Ende des Monats bekomme ich die Differenz direkt auf mein Konto überwiesen. Einfacher geht es nicht.
