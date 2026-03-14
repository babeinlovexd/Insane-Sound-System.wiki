# ⚡ Power-Management & Absicherung (Insane Sound System V5)

Das **Insane Sound System V5** ist ein echtes Kraftpaket. Da wir hier einen 24V Class-D Verstärker und bis zu 4 Zonen mit 24V WS2811-LED-Streifen über ein einziges Board jagen, fließen hier gewaltige Ströme. 

Damit dein Setup sicher läuft und die Platine nicht in Rauch aufgeht, **müssen** die folgenden Spezifikationen und Sicherungswerte zwingend eingehalten werden!

---

## 📏 1. Leiterbahnen & Maximale Belastung

Das Custom-PCB wurde speziell für hohe Lasten geroutet. Die Leiterbahnen für die LED-Power-Ausgänge besitzen eine **Breite von 4mm** bei einer Standard-Kupferdicke von **1oz (35µm)**.

* **Das Limit:** Die Physik erlaubt bei diesen Maßen eine dauerhafte, sichere Belastung von max. 3,5 bis 4,0 Ampere pro einzelner LED-Zone.
* **Die Leistung:** Bei 24V Versorgungsspannung und der empfohlenen Zonen-Absicherung von 3A entspricht das satten **72 Watt pro Zone**! 
* **Verteilung:** Wenn du ein massives Setup planst, verteile die Streifen gleichmäßig auf alle 3 Zonen, damit keine einzelne Leiterbahn überlastet wird.

---

## 🛡️ 2. Das SMD-Sicherungskonzept (Bauform 2410)

Schluss mit den alten Glassicherungen! Das V5-Board setzt auf ein professionelles **SMD-Sicherungskonzept der Bauform 2410**. 

**WICHTIG (Die Charakteristik):** Kaufe zwingend Sicherungen mit der Auslösecharakteristik **Träge (T)**. Verwende niemals *Flinke (F)* Sicherungen! LEDs und Verstärker ziehen beim Einschalten für den Bruchteil einer Sekunde einen extrem hohen Startstrom (Inrush-Current). Eine flinke Sicherung würde beim ersten Einschalten sofort durchbrennen.

Die V5 teilt die Absicherung in dedizierte Bereiche auf:

### 💡 Die LED-Hauptsicherung (LED Section)
Diese Sicherung schützt den gesamten Stromzweig, der zu den drei LED-Ausgängen fließt.
* **Wert:** `8A (Träge)`
* **Warum?** 8 Ampere bei 24V erlauben 192 Watt reine LED-Leistung. Das fängt den extremen Strombedarf ab, wenn auf allen Zonen gleichzeitig weiße Lauflicht-Effekte auf voller Helligkeit gefahren werden.

### 🔊 Die Verstärker-Sicherung (TPA3110D2)
Der Class-D Verstärker bekommt in der V5 seinen eigenen Schutz direkt vor der Spannungsversorgung.
* **Wert:** `3.15A (Träge)`
* **Warum?** Der Chip liefert maximal 2x15 Watt. 3.15A bei 24V (ca. 75 Watt) geben ihm genug Headroom für massive Bass-Kicks, ohne dass die Sicherung bei jedem Drop fliegt. Gleichzeitig schützt sie den Chip sofort bei einem saftigen Kurzschluss an den Lautsprecherklemmen.

### 🧠 Die Logik-Sicherung (MP1584 Step-Down)
Diese kleine Sicherung sitzt direkt vor dem 5V-Spannungswandler und schützt damit das Herzstück (den ESP32, das Bluetooth-Modul und die I2S-Chips).
* **Wert:** `0.5A (Träge)`
* **Warum?** Das Mainboard zieht im Normalbetrieb (WLAN, Bluetooth, Audio-Processing) kaum Strom. Ein halbes Ampere bei 24V (12 Watt) ist perfekt dimensioniert. Zieht die Logik-Schiene mehr, liegt definitiv ein fataler Kurzschluss vor und die 24V werden abgetrennt, bevor der ESP32 brennt.

### 🚥 Die Zonen-Sicherungen (LED 1 bis LED 3)
Diese drei Sicherungen sitzen an den Ausgängen und schützen explizit die 2mm breiten Leiterbahnen des Mainboards.
* **Wert:** `3A pro Zone (Träge)`
* **Warum?** Falls ein LED-Streifen am anderen Ende des Raumes durchtrennt wird und einen Kurzschluss verursacht, brennt diese kleine 3A-Sicherung sofort durch, **bevor** die Kupferbahn auf deiner Platine überhitzt und sich ablöst.

---

## ⚠️ 3. Goldene Regeln für das Power-Setup

1. **Die Netzteil-Leistung (WICHTIG):** Dein Netzteil muss die geforderte Leistung auch liefern können! Wenn du die 8A (LEDs) und 3.15A (Audio) voll ausreizt, zieht das System über 11 Ampere bei 24V. Ein zu schwaches Netzteil (z. B. ein kleines 3A-Steckernetzteil) wird bei Bassschlägen sofort einbrechen, was zu Neustarts und Abstürzen des ESP32 führt. Plane dein Netzteil immer mit **20 % Leistungs-Puffer**.
2. **Kabelquerschnitt beachten:** Wenn du massiv Strom über das 24V-Netzteil in das Board schickst, muss das Zuleitungskabel dick genug sein! Verwende für die Haupteinspeisung mindestens **1,5mm² (AWG 15/16)** Kupferkabel.
3. **Niemals überbrücken:** Eine SMD-Sicherung ist kein Platzhalter für einen dicken Tropfen Lötzinn. Wenn eine Sicherung fliegt, hat sie gerade deine Platine gerettet. Finde den Kurzschluss, bevor du eine neue einlötest!
4. **Power-Injection:** Wenn deine 24V-LED-Streifen extrem lang werden und am Ende dunkler leuchten, ziehe ein separates Stromkabel vom Netzteil direkt zum Ende des Streifens (Power-Injection). Jage diesen Zusatzstrom **nicht** mit über die kleine Leiterbahn des Mainboards!