<p align="center">
  <img src="https://raw.githubusercontent.com/BeGiBue/home-assistant-boiler-room-scheme-card/main/docs/assets/logo-160.png?v=2" alt="Boiler Room Scheme Card" width="160">
</p>

# Boiler Room Scheme Card

**English** | [Deutsch](https://github.com/BeGiBue/home-assistant-boiler-room-scheme-card#deutsch)

## English

Home Assistant card (`custom:heizungsanlage-card`) that shows a gas or oil heating system as an animated diagram with live values and history. It shows the boiler, hot water tank, pumps, radiator, gas and water meters and water softener. The defaults fit a Viessmann system with the ViCare integration (Vitocrossal 300 & Vitocell 100-V). Everything can be changed in the visual editor.

<img src="https://raw.githubusercontent.com/BeGiBue/home-assistant-boiler-room-scheme-card/main/screenshots/boiler-heating-350-closed-light.png?v=2" width="350" alt="Heating mode, 350 px, details closed"> <img src="https://raw.githubusercontent.com/BeGiBue/home-assistant-boiler-room-scheme-card/main/screenshots/boiler-heating-350-diagrams-light.png?v=2" width="350" alt="Heating mode, 350 px, charts open">

<img src="https://raw.githubusercontent.com/BeGiBue/home-assistant-boiler-room-scheme-card/main/screenshots/boiler-heating-800-light.png?v=2" width="800" alt="Full diagram in heating mode, 800 px">

### Features

- Animated pipes and spinning pumps while the pump or water flow is active
- Burner flame sized by modulation with a 24-hour chart of modulation and boiler temperature
- Hot water tank: the fill level in the tank window shows the tank temperature, not a water level. A 24-hour temperature history shows setpoint and limits
- Gas and water from the Energy dashboard. Units are converted (m³, l/h)
- Water softener: last regeneration, salt level and estimated regenerations left, e.g. from [Water Softener Refill Sensor](https://github.com/BeGiBue/home-assistant-water-softener-refill-sensor). You can hide it in the editor
- Compact view for phones and small portrait displays. Tap any value for the entity dialog

The card uses German when Home Assistant is set to German and English otherwise.

### Requirements

- A set-up device integration with matching entities. The card does not include a ViCare, meter or softener integration.
- For automatic gas and water values: matching sources in the Energy dashboard or configured meter entities.
- The entities must be recorded in history for the 24-hour charts.
- The card only displays states and opens the entity dialog. It does not call heating services itself and does not replace system monitoring.

### Installation

1. Open the card in the Marketplace and install it:

   [![Open in the Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=BeGiBue&repository=home-assistant-boiler-room-scheme-card&category=plugin)

   Without the button: go to Settings → Marketplace and search for "Boiler Room Scheme Card". Before Home Assistant 2026.11 the same button opens HACS.
2. Reload the browser. The Marketplace adds the dashboard resource itself. If you manage resources in YAML, add the line shown in the install dialog.
3. Edit the dashboard, select "Add card" and choose "Boiler Room Scheme Card".

### Which entity drives what?

| Animation / display | Trigger |
|---|---|
| Flame and glow in the burner window | `burner_active` is on or `burner_modulation` > 0 |
| Flame size | `burner_modulation` |
| Gas pipe | Burner active |
| Heating circuit pipes, pump wheel, radiator tint | `heating_pump` |
| Charging circuit to the tank, pump wheel | `charge_pump` |
| Hot water circulation, pump wheel | `dhw_circ_pump` |
| Cold water pipes, drops at the tap | `water_flow` > 0 |
| Fill level in the tank window (shows temperature, not water level) | `tank_temp`, scaled between the `tank_range` limits (default 20–65 °C) |

Independent community project with no affiliation to Viessmann or Home Assistant. Brand and product names belong to their respective owners. License: [AGPL-3.0-only](https://github.com/BeGiBue/home-assistant-boiler-room-scheme-card/blob/main/LICENSE).

## Deutsch

[English](https://github.com/BeGiBue/home-assistant-boiler-room-scheme-card#english) | **Deutsch**

Home-Assistant-Karte (`custom:heizungsanlage-card`), die eine Gas- oder Ölheizung als animiertes Anlagenschema mit Live-Werten und Verläufen darstellt. Zu sehen sind Kessel, Warmwasserspeicher, Pumpen, Heizkörper, Gas- und Wasserzähler und Enthärtungsanlage. Die Standardwerte passen zu einer Viessmann-Anlage mit der ViCare-Integration (Vitocrossal 300 & Vitocell 100-V). Alles lässt sich im grafischen Editor anpassen.

<img src="https://raw.githubusercontent.com/BeGiBue/home-assistant-boiler-room-scheme-card/main/screenshots/boiler-heating-350-closed-light.png?v=2" width="350" alt="Heizbetrieb, 350 px, Details geschlossen"> <img src="https://raw.githubusercontent.com/BeGiBue/home-assistant-boiler-room-scheme-card/main/screenshots/boiler-heating-350-diagrams-light.png?v=2" width="350" alt="Heizbetrieb, 350 px, Diagramme geöffnet">

<img src="https://raw.githubusercontent.com/BeGiBue/home-assistant-boiler-room-scheme-card/main/screenshots/boiler-heating-800-light.png?v=2" width="800" alt="Vollständiges Schema im Heizbetrieb, 800 px">

### Funktionen

- Animierte Leitungen und drehende Pumpen, solange Pumpe oder Durchfluss aktiv sind
- Brennerflamme nach Modulation mit 24-h-Diagramm für Modulation und Kesseltemperatur
- Warmwasserspeicher: Die Füllanzeige im Speicherfenster zeigt die Speichertemperatur und keinen Wasserstand. Ein 24-h-Temperaturverlauf zeigt Soll- und Grenzlinien
- Gas und Wasser aus dem Energie-Dashboard. Einheiten werden umgerechnet (m³, l/h)
- Enthärtungsanlage: letzte Regeneration, Salzstand und geschätzte Rest-Regenerationen, z. B. aus [Water Softener Refill Sensor](https://github.com/BeGiBue/home-assistant-water-softener-refill-sensor). Im Editor lässt sie sich ausblenden
- Kompakte Ansicht für Handy und kleine Hochformat-Displays. Tippen auf einen Wert öffnet den Entitätsdialog

Ist Home Assistant auf Deutsch eingestellt, erscheint die Karte auf Deutsch. Sonst erscheint sie auf Englisch.

### Voraussetzungen

- Eine eingerichtete Geräteintegration mit passenden Entitäten. Die Karte liefert keine ViCare-, Zähler- oder Enthärtungsintegration mit.
- Für automatische Gas- und Wasserwerte passende Quellen im Energie-Dashboard oder konfigurierte Zählerentitäten.
- Für die 24-h-Verläufe müssen die Entitäten im Verlauf aufgezeichnet werden.
- Die Karte zeigt nur Zustände an und öffnet den Entitätsdialog. Sie ruft selbst keine Heizungsdienste auf und ersetzt keine Anlagenüberwachung.

### Installation

1. Karte im Marketplace öffnen und installieren:

   [![Im Marketplace öffnen](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=BeGiBue&repository=home-assistant-boiler-room-scheme-card&category=plugin)

   Ohne Button: Einstellungen → Marketplace, nach „Boiler Room Scheme Card“ suchen. Vor Home Assistant 2026.11 führt derselbe Button zu HACS.
2. Browser neu laden. Die Dashboard-Ressource trägt der Marketplace selbst ein. Wer Ressourcen in YAML pflegt, ergänzt die Zeile aus dem Installationsdialog.
3. Dashboard bearbeiten, „Karte hinzufügen“ und „Boiler Room Scheme Card“ wählen.

### Welche Entität schaltet was?

| Animation / Anzeige | Auslöser |
|---|---|
| Flamme und Glühen im Brennerfenster | `burner_active` ist an oder `burner_modulation` > 0 |
| Flammengröße | `burner_modulation` |
| Gasleitung | Brenner aktiv |
| Heizkreis-Leitungen, Pumpenrad, Heizkörper-Tönung | `heating_pump` |
| Ladekreis zum Speicher, Pumpenrad | `charge_pump` |
| Warmwasser-Zirkulation, Pumpenrad | `dhw_circ_pump` |
| Kaltwasserleitungen, Tropfen am Hahn | `water_flow` > 0 |
| Füllung im Speicherfenster (zeigt Temperatur, keinen Wasserstand) | `tank_temp`, skaliert zwischen den Grenzen aus `tank_range` (Standard 20–65 °C) |

Unabhängiges Community-Projekt ohne Verbindung zu Viessmann oder Home Assistant. Marken und Produktnamen gehören ihren jeweiligen Rechteinhabern. Lizenz: [AGPL-3.0-only](https://github.com/BeGiBue/home-assistant-boiler-room-scheme-card/blob/main/LICENSE).
