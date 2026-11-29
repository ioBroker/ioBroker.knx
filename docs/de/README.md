![Logo](../../admin/knx.png)

# ioBroker.knx — Bebilderte Anleitung (How-to-Use)

* [English README](../../README.md)
* [Русская документация](../ru/README.md)

---

## Inhaltsverzeichnis

* [Voraussetzungen & Lizenz](#voraussetzungen--lizenz)
* [Installation](#installation)
* [1. Lizenz aktivieren](#1-lizenz-aktivieren)
* [2. Gateway & KNX IP Secure einrichten](#2-gateway--knx-ip-secure-einrichten)
* [3. ETS-Projekt (`.knxproj`) importieren & Prüfdialog](#3-ets-projekt-knxproj-importieren--prüfdialog)
* [4. Objekte, Flags & Datenpunkttypen (DPT)](#4-objekte-flags--datenpunkttypen-dpt)
* [5. GA-Tools: Eigenschaften, Mehrfachauswahl, Status/Aktor & Direktsteuerung](#5-ga-tools-eigenschaften-mehrfachauswahl-statusaktor--direktsteuerung)
* [6. Direct Link: KNX mit fremden ioBroker-States verbinden](#6-direct-link-knx-mit-fremden-iobroker-states-verbinden)
* [7. Praxis-Tipps & Fehlerbehebung](#7-praxis-tipps--fehlerbehebung)

---

## Voraussetzungen & Lizenz

### Systemvoraussetzungen

* **Node.js** `>= 22.19.0`
* **ioBroker.admin** `>= 7.6.20`
* **ioBroker.js-controller** `>= 6.0.11`

### Lizenzmodell

* **Bis 500 Datenpunkte:** Kostenlos nutzbar — keine Registrierung und kein Lizenzschlüssel erforderlich.
* **Mehr als 500 Datenpunkte:** Erfordert eine Jahres- oder Dauerlizenz über [https://iobroker.net/www/pricing](https://iobroker.net/www/pricing).

> **Vorbereitung in der ETS:** Stelle sicher, dass jedem Kommunikationsobjekt ein gültiger DPT zugewiesen ist und alle Geräte in der Gebäudestruktur einsortiert sind.

---

## Installation

1. Öffne die ioBroker-Admin-Oberfläche und wechsle in den Tab **Adapter**.
2. Suche nach **KNX** (`iobroker.knx`) und klicke auf **Installieren (+)**.
3. Nach dem Anlegen der Instanz (`knx.0`) öffnet sich der Konfigurationsdialog automatisch.

---

## 1. Lizenz aktivieren

> Wenn dein ETS-Projekt **maximal 500 Gruppenadressen** umfasst, kannst du diesen Schritt überspringen und direkt mit [Schritt 2](#2-gateway--knx-ip-secure-einrichten) fortfahren.

Beim ersten Start zeigt der Adapter deine System-/Host-ID sowie den Lizenzstatus an:

* **(1)** Deine **System-/Host-ID** (wird für die Lizenzierung auf `iobroker.net` benötigt).
* **(2)** Klicke hier, um eine Lizenz einzutragen oder online abzurufen.

![Lizenz beim Erststart](../pictures/knxV2-first-start-mod.jpg)

Du kannst die Lizenz auf zwei Wegen hinterlegen:

* **(1)** Lizenz direkt online aus deinem `iobroker.net`-Konto abrufen, **oder**
* **(2)** Einen zuvor auf [https://iobroker.net](https://iobroker.net/) erstellten Lizenzschlüssel manuell einfügen.

![Lizenzoptionen](../pictures/knxV2-2-1-Install-License-mod.jpg)

Beim Online-Abruf **(1)** gibst du deine Zugangsdaten für `iobroker.net` ein:

![Online-Lizenz Login](../pictures/knxV2-2-2-Install-License-online-mod.jpg)

Wähle anschließend die gewünschte Lizenz aus der Liste aus:

![Lizenz auswählen](../pictures/knxV2-2-3-Install-License-online-mod.jpg)

Speichere den Dialog — die lizenzierten Datenpunkte stehen danach sofort zur Verfügung:

![Lizenz gespeichert](../pictures/knxV2-2-4-Install-License-online-mod.jpg)

---

## 2. Gateway & KNX IP Secure einrichten

Im Tab **KONFIGURATION** richtest du die Verbindung zum KNX/IP-Gateway, optional **KNX IP Secure** sowie den ETS-Projektimport ein:

![Konfiguration und KNX IP Secure](../pictures/knx-config-secure-import.jpg)

### Standard-Gateway-Einstellungen

| Nr. | Feld | Beschreibung |
|---|---|---|
| **(1)** | **KNX Gateway IP** | IPv4-Adresse deiner KNX/IP-Schnittstelle bzw. deines KNX/IP-Routers (z. B. `192.168.1.20`). |
| **(2)** | **KNX Gateway Port** | Port des KNX/IP-Gateways (Standard: `3671`). |
| **(3)** | **Physikalische KNX-Adresse** | Physikalische Adresse dieser ioBroker-Instanz (z. B. `1.1.250`). **Wichtig:** Dies ist **nicht** die Adresse des Gateways selbst und darf **nicht** auf `.0` enden! |
| **(4)** | **KNX Pakete pro Sekunde** | Begrenzt die maximale Senderate auf den Bus (Standard `20`–`25`, empfohlen max. `40`). Bei Verbindungsabbrüchen des Gateways diesen Wert reduzieren. |
| **(5)** | **Lokale ioBroker IP** | Netzwerkschnittstelle, an die sich der Adapter bindet (`0.0.0.0` = alle Schnittstellen; bei mehreren Netzwerken oder Docker gezielt die LAN-IP wählen). |
| **(6)** | **Loglevel** | Protokollierungsstufe (`Info` im Normalbetrieb, `Debug`/`Silly` für die Fehlersuche). |
| **(11)** | **Lizenzstatus** | Zeigt Host-ID, Gültigkeit und aktuelle Anzahl der genutzten/erlaubten Datenpunkte. |
| **(12)** | **GA-TOOLS** | Wechselt in die [GA-Tools](#5-ga-tools-eigenschaften-mehrfachauswahl-statusaktor--direktsteuerung). |

### KNX IP Secure (TCP Tunneling)

Nutzt dein KNX/IP-Interface **KNX IP Secure**, kannst du die verschlüsselte Verbindung direkt in der Karte **KNX IP Secure** konfigurieren:

* **(7) KNX IP Secure (TCP Tunneling) aktivieren:** Schaltet auf verschlüsseltes KNX IP Secure Tunneling über TCP (Port `3671`) um.
* **(8) `.KNXKEYS`-DATEI IMPORTIEREN:** Lade den aus der ETS exportierten Schlüsselbund (`.knxkeys`) hoch und gib das dazugehörige Schlüsselbund-Passwort ein.
  * Der Adapter liest Schnittstelle, verfügbare **Tunneling-Benutzer**, **User ID**, **Passwort** und die **physikalische Tunneling-Adresse** automatisch aus.
  * **Wichtig:** Wähle immer einen **Tunneling-Benutzer** (`User ID >= 2`), **nicht** den Inbetriebnahme-Benutzer (`User ID = 1`).
  * Alle sensiblen Zugangsdaten werden **AES-192-CBC-verschlüsselt** in ioBroker gespeichert.

> Klicke unten auf **Speichern**, um die Gateway-Einstellungen zu übernehmen.

---

## 3. ETS-Projekt (`.knxproj`) importieren & Prüfdialog

In der Karte **KNX-Projektdatei hochladen** (siehe Abbildung oben):

* **(9) Nur neue Datenpunkte importieren:**
  * **Aktiv (Standard):** Bestehende Gruppenadressen, manuelle Flags, Status-Aktor-Beziehungen und Direct Links bleiben erhalten; es werden nur neue Gruppenadressen angelegt.
  * **Inaktiv:** Bestehende Gruppenadressen werden ebenfalls aus der `.knxproj`-Datei neu erzeugt.
* **(10) Drag & Drop / Dateiauswahl:** Ziehe deine aus **ETS 4, ETS 5 oder ETS 6 (bis ETS 6.4+)** exportierte `.knxproj`-Datei in das Feld oder klicke zur Auswahl.
  * **Passwortgeschützte `.knxproj`-Dateien** werden vollständig unterstützt — auch bei Zugriff über unverschlüsseltes HTTP. Bei Bedarf erscheint automatisch eine Passwortabfrage.

### ETS-Import-Prüfdialog (Review & Korrektur)

Vor dem Schreiben in ioBroker prüft der Adapter alle eingelesenen Gruppenadressen auf fehlende/ungültige DPTs (inklusive Bitgrößen-Abgleich mit dem ETS-Kommunikationsobjekt), fehlende Flags und doppelte Objekt-IDs. Bei Auffälligkeiten öffnet sich automatisch der **Prüf- und Korrekturdialog**:

![ETS Import Prüfdialog](../pictures/knx-import-review-dialog.jpg)

* **Status-Chips (oben):** Zeigen auf einen Blick Gesamtanzahl, fehlende/ungültige DPTs, fehlende Flags und doppelte IDs.
* **Bitgrößen-gefilterte DPT-Auswahl:** Fehlt einer GA der DPT oder passt die Bitbreite nicht, listet das Dropdown automatisch nur DPTs mit exakt passender Bitlänge (z. B. *nur 1-Bit-DPTs*: `DPT1.001 — Switch`, `DPT1.002 — Boolean`, `DPT1.008 — Up/Down`).
* **Sammelkorrekturen (Quick-Fix-Buttons):**
  * **Doppelte IDs eindeutig machen** — löst Namenskollisionen automatisch auf.
  * **Fehlende Read/Write-Flags aktivieren** — setzt sinnvolle Standard-Flags.
  * **Ungelöste abwählen** — schließt noch fehlerhafte Zeilen vom Import aus, sodass alle gültigen Objekte sauber importiert werden.
* **Änderungen übernehmen & importieren:** Schreibt die ausgewählten Objekte und lädt die Änderungen per **Hot-Reload direkt im laufenden Adapter** — ein manueller Neustart ist nicht erforderlich.
* **Hintergrund-Abgleich beim Start:** Nach dem Verbinden oder Hot-Reload liest der Adapter Anfangswerte für GAs mit Lese- und Schreib-Flag asynchron im Hintergrund ein, ohne den laufenden Busbetrieb zu blockieren.

---

## 4. Objekte, Flags & Datenpunkttypen (DPT)

### Objektstruktur
Unter `knx.0` entsteht exakt die Gruppenadressstruktur aus deiner ETS (Hauptgruppe → Mittelgruppe → Gruppenadresse). Geräte werden gemäß der ETS-Gebäudestruktur zusätzlich Räumen zugeordnet.

### Übersetzung von KNX-Flags nach ioBroker-Flags

| KNX Lesen (`L`/`R`) | KNX Schreiben (`S`/`W`) | KNX Übertragen (`Ü`/`T`) | ioBroker `read` | ioBroker `write` | Verhalten |
|:---:|:---:|:---:|:---:|:---:|---|
| – | – | – | – | – | Wert wird passiv bei Busverkehr aktualisiert |
| `x` | – | – | `x` | `x` | Schreiben auf den State sendet ein `GroupValue_Read` auf den Bus |
| – | `x` | – | – | `x` | Schreiben auf den State sendet ein `GroupValue_Write` auf den Bus |
| – | – | `x` | `x` | – | State wird bei `GroupValue_Response` / `Write` aktualisiert |
| `x` | – | `x` | `x` | `x` | Empfängt Bus-Updates **und** erlaubt aktives Abfragen per `GroupValue_Read` |

### Automatische Status-/Aktor-Erkennung
Da ETS-Exporte keine feste Zuordnung zwischen Schalt-GA (Aktor) und Rückmelde-GA (Status) enthalten, erkennt der Adapter passende Paare anhand von Schlüsselwörtern (`status` / `state`), >90 % Namensähnlichkeit und kompatiblen DPTs.
*Tipp: Einheitliche Benennung in der ETS verwenden, z. B. `EG Wohnen Decke Licht schalten` und `EG Wohnen Decke Licht schalten status`.*

### Datenpunkttypen (DPT)
Alle Standard-DPTs der KNX Association (`DPT1` bis `DPT232` u. a.) werden unterstützt — von einfachen Werten (`DPT1.001` Schaltbefehl, `DPT5.001` 0–100 %, `DPT9.001` °C, `DPT16.001` 14-Byte-Text, `DPT10`/`DPT11`/`DPT19` Zeit/Datum) bis zu zusammengesetzten Typen wie `DPT3.007` (Dimmen, z. B. `"0,5"`) und `DPT232.600` (RGB-Farbe).

---

## 5. GA-Tools: Eigenschaften, Mehrfachauswahl, Status/Aktor & Direktsteuerung

Über den Tab **GA-TOOLS (12)** lassen sich Gruppenadressen komfortabel bearbeiten, verknüpfen und live testen — ohne erneuten ETS-Import.

### Eigenschaften einer GA bearbeiten

![GA-Tools Eigenschaften](../pictures/knxV2-3-6-GATools-mod.jpg)

1. **GA-Baum & Auswahl:** Gruppenadressen durchsuchen und auswählen.
2. **Name / Objekt-ID** der ausgewählten GA.
3. **ioBroker-Flags** (`read`, `write`, `autoread`) direkt anpassen.
4. **DPT auswählen oder korrigieren.**
5. **Erkannte Aktor-GA** / **6. Erkannte Status-GA.**

### Mehrfachauswahl (Batch-Bearbeitung)

Markiere mehrere Gruppenadressen (ohne bestehende Beziehung), um Flags oder DPTs in einem Schritt für alle anzupassen:

![GA-Tools Mehrfachauswahl](../pictures/knxV2-3-4-GATools-mod.jpg)

1. Ausgewählte Gruppenadressen.
2. Gemeinsam änderbare Eigenschaften.
3. Gesperrte Felder bei Mehrfachauswahl.

### Status-Aktor-Beziehungen verwalten

Bestehende Beziehung anzeigen oder trennen:

![Status-Aktor Beziehung entfernen](../pictures/knxV2-3-2-GATools-mod.jpg)

1. Anzeige der verknüpften Status-/Aktor-GA.
2. Beziehung bei Bedarf löschen.

Neue Beziehung anlegen: GA **(1)** wählen, Verknüpfen **(2)** klicken und im Dialog **(3)** die zugehörige Gegenstelle auswählen:

![Status-Aktor Beziehung anlegen](../pictures/knxV2-3-5-GATools-mod.jpg)

### Direktsteuerung (Live-Test auf dem KNX-Bus)

Im Bereich **Direktsteuerung** der ausgewählten GA kannst du direkt aus der Admin-Oberfläche heraus:
* **Vom Bus lesen (`GroupValue_Read`):** Aktuellen Wert sofort vom KNX-Bus abfragen.
* **Auf den Bus schreiben (`GroupValue_Write`):** Testwerte direkt an den Bus senden (z. B. Licht schalten oder Dimmwert prüfen) — ideal für Inbetriebnahme und DPT-Kontrolle.

---

## 6. Direct Link: KNX mit fremden ioBroker-States verbinden

Mit **Direct Link** verknüpfst du jede KNX-Gruppenadresse direkt mit einem beliebigen fremden ioBroker-State (z. B. Zigbee-Taster, Homematic-Aktoren, Shelly, Philips Hue, WLED, Sonos, Wetterstationen oder Zeit-/Datum-Adapter) — **ganz ohne Blockly oder JavaScript**.

![Direct Link Architektur und Datenfluss](../pictures/knx-directlink-flow.jpg)

Vorteile der Direct-Link-Engine:
* **Volle Koexistenz mit Status-/Aktor-Beziehungen:** Eine Aktor-GA kann gleichzeitig eine **Status-GA** *und* einen **Direct Link** besitzen!
* **Automatische Antwort auf `GroupValue_Read`:** Fragt ein KNX-Gerät eine verknüpfte GA aktiv ab (Richtung `Beide` oder `Nur ioBroker -> KNX`), antwortet der Adapter automatisch mit dem aktuellen Wert des fremden ioBroker-States.
* **Echo- & Schleifenschutz:** Verhindert Rückkopplungen (inklusive Alias-Objekten und DPT9-Rundungstoleranz).

### Direct Link in den GA-Tools einrichten

![GA-Tools Direct Link Konfiguration](../pictures/knx-gatools-directlink.jpg)

1. **(1) KNX-Gruppenadresse auswählen** (verknüpfte GAs erhalten ein Link-Symbol).
2. **(2) Status-Aktor-Beziehung (optional):** Eine vorhandene Status-GA (z. B. `1/1/11`) bleibt voll aktiv und dient im **Toggle**-Modus automatisch als aktuelle Zustandsquelle!
3. **(3) Fremden ioBroker-State wählen:** Über die Lupe öffnet sich der Objekt-Browser:

![Objekt-Browser für Direct Link](../pictures/knxV2-3-8-GATools-DirectLink-mod.jpg)

   Gewünschten Nicht-KNX-State **(1)** auswählen und mit **OK (2)** bestätigen.

4. **(4) Richtung festlegen:**
   * **Beide Richtungen (`both`):** Änderungen auf KNX aktualisieren den ioBroker-State und umgekehrt.
   * **Nur ioBroker -> KNX (`toKnx`):** Sendet nur Änderungen des fremden States auf den KNX-Bus (ideal für Taster, Sensoren, Wetterdaten, Uhrzeit).
   * **Nur KNX -> ioBroker (`fromKnx`):** Überträgt nur KNX-Telegramme an den fremden State (ideal für KNX-Wandtaster zur Steuerung von Hue/Shelly/Sonos).
5. **(5) Optionen konfigurieren** und mit **SPEICHERN** übernehmen (bzw. mit **LÖSCHEN** entfernen).

### Übersicht aller Direct-Link-Optionen

| Option | Verfügbar bei | Standard | Beschreibung |
|---|---|---|---|
| **Richtung** | Alle DPTs | `Beide` | `Beide` (KNX ↔ ioBroker), `Nur ioBroker -> KNX` oder `Nur KNX -> ioBroker`. |
| **Initialer Abgleich bei Start/Verbindung** | Alle DPTs | `Aus` | Gleicht den aktuellen Wert nach Adapterstart bzw. Gateway-Verbindung automatisch ab. |
| **Wiederholte gleiche Werte senden** | Alle DPTs | `Aus` | Leitet Events auch weiter, wenn sich der Wert nicht geändert hat (wichtig für Taster-Events wie Zigbee `single_click`, die immer `true` senden). |
| **Nur bestätigte Werte (`ack=true`)** | Alle DPTs | `Aus` | Verarbeitet nur bestätigte Zustandsmeldungen (`ack=true`) des Fremdadapters und ignoriert unbestätigte Steuerbefehle (`ack=false`). |
| **Toggle (Ein/Aus umschalten)** | `DPT1.*` (1-Bit) bei Richtung mit `ioBroker -> KNX` | `Aus` | Liest bei jedem eingehenden Event den aktuellen Zustand der **verknüpften Status-GA** (falls nicht vorhanden, der eigenen GA) und sendet den **invertierten** Schaltwert (`true → false`, `false → true`) an KNX. |
| **Wert invertieren** | `DPT1.*` / numerische DPTs | `Aus` | Kehrt Bool-Werte um (`true ↔ false`) oder spiegelt numerische Wertebereiche (`min ↔ max`). |
| **Min/Max-Bereich skalieren** | Numerische DPTs (z. B. `DPT5`, `DPT7`, `DPT9`) | `Aus` | Rechnet Werte linear zwischen `common.min`/`common.max` des Fremd-States (z. B. `0..255`) und dem KNX-DPT-Bereich (z. B. `0..100 %`) um. |

### Unterstützte State-Typen & automatische Konvertierung

| ioBroker `common.type` | Automatische Umsetzung mit KNX DPT |
|---|---|
| `boolean` | Direkt für `DPT1.*` (sowie `0`/`1` bei numerischen DPTs); unterstützt **Invertieren** und **Toggle**. |
| `number` | Für `DPT5`, `DPT6`, `DPT7`, `DPT8`, `DPT9`, `DPT12`, `DPT13`, `DPT14`, `DPT17`, `DPT18`, `DPT20`; optional mit **Min/Max-Skalierung** & **Invertieren**; `> 0` / `0` für `DPT1.*`. |
| `string` | Für `DPT16.*` (14-Byte-Text), `DPT232.600` (RGB-Hex `#RRGGBB`), `DPT10`/`DPT11`/`DPT19` (ISO-Datum/Zeit) sowie Parsen von `"true"`/`"on"`/Zahlenstrings. |
| `array` / `object` / `mixed` | RGB-Arrays `[r, g, b]` / `{r, g, b}` für `DPT232.600`, `Date`/Timestamps für `DPT10`/`DPT11`/`DPT19` sowie generische Werte bei `mixed`. |
| `file` | Nicht unterstützt (wird automatisch herausgefiltert). |

### Praxisbeispiele (Kochrezepte)

* **Zigbee- / Homematic-Funktaster → KNX-Licht umschalten (mit Status-GA):**
  1. Vergewissere dich, dass an deiner KNX-Schalt-GA (z. B. `1/1/10`, `DPT1.001`) die passende Status-GA (`1/1/11`) verknüpft ist.
  2. Wähle im **Direct Link** den Taster-Event-State (z. B. `zigbee.0.xxxx.single_click`).
  3. Setze **Richtung** = `Nur ioBroker -> KNX`.
  4. Aktiviere **Wiederholte gleiche Werte senden**, **Nur bestätigte Werte (`ack=true`)** und **Toggle (Ein/Aus umschalten)**.
  5. Ergebnis: Jeder Tastendruck liest den echten Lichtstatus (`1/1/11`) und schaltet das KNX-Licht zuverlässig ein bzw. aus!
* **Philips Hue / WLED Dimmer (`0..255`) ↔ KNX Dimmer (`DPT5.001`, `0..100 %`):**
  1. Verknüpfe die `DPT5.001`-GA mit dem Helligkeits-State von Hue/WLED.
  2. Setze **Richtung** = `Beide` und aktiviere **Min/Max-Bereich skalieren**.
  3. Ergebnis: `0..255` und `0..100 %` werden in beide Richtungen sauber ohne Echo-Schleifen umgerechnet.
* **Wetterstation → KNX-Anzeige (`DPT9.001`):**
  1. Verknüpfe die Außentemperatur-GA (`DPT9.001`) mit dem Sensor-State.
  2. Setze **Richtung** = `Nur ioBroker -> KNX` und aktiviere **Initialer Abgleich bei Start/Verbindung**.
  3. Ergebnis: KNX-Displays erhalten Updates automatisch und bekommen auf `GroupValue_Read` jederzeit den aktuellen Messwert zurück.

---

## 7. Praxis-Tipps & Fehlerbehebung

* **Sauberes ETS-Projekt:** Allen Kommunikationsobjekten gültige DPTs zuweisen und Sonderzeichen `",./;&%$§[]"` in GA-Namen vermeiden.
* **Einheitliche Benennung:** Aktor- und Status-GAs konsequent benennen (z. B. `EG Wohnen Licht schalten` & `EG Wohnen Licht schalten status`), damit die automatische Paarung zuverlässig greift.
* **Physikalische Adresse prüfen:** Niemals die Adresse des KNX/IP-Gateways selbst eintragen und niemals eine Adresse mit `.0` am Ende (wichtig bei Linienkopplern).
* **KNX IP Secure prüfen:** Sicherstellen, dass ein **Tunneling-Benutzer (`User ID >= 2`)** statt des Inbetriebnahme-Benutzers (`User ID = 1`) gewählt wurde, TCP-Port `3671` erreichbar ist und die `.knxkeys`-Datei zum programmierten ETS-Stand passt.
* **Buslast & Abbrüche:** **KNX Pakete pro Sekunde** maximal auf `40` stellen (bei älteren Gateways besser `15`–`25`).
* **Fehlersuche im Log:** Bei Verbindungs- oder Telegrammproblemen das **Loglevel** im Tab Konfiguration vorübergehend auf `Debug` stellen.
