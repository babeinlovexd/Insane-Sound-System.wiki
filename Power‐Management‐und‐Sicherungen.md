# ⚡ Power-Management & Absicherung (Insane Sound System V4)

Das **Insane Sound System V4** ist ein echtes Kraftpaket. Da wir hier einen 24V Class-D Verstärker und bis zu 4 Zonen mit 24V WS2811-LED-Streifen (ausgelegt für z. B. insgesamt 24 LED-Streifen) über ein einziges Board jagen, fließen hier gewaltige Ströme. 

Damit dein Setup sicher läuft und die Platine nicht in Rauch aufgeht, **müssen** die folgenden Spezifikationen und Sicherungswerte zwingend eingehalten werden!

---

## 📏 1. Leiterbahnen & Maximale Belastung

Das Custom-PCB wurde speziell für hohe Lasten geroutet. Die Leiterbahnen für die LED-Power-Ausgänge besitzen eine **Breite von 2mm** bei einer Standard-Kupferdicke von **1oz (35µm)**.

* **Das Limit:** Die Physik erlaubt bei diesen Maßen eine dauerhafte, sichere Belastung von **max. 3,5 bis 4,0 Ampere pro einzelner LED-Zone**.
* **Die Leistung:** Bei 24V Versorgungsspannung entspricht das fetten **~90 Watt pro Zone**! 
* **Verteilung:** Wenn du ein massives Setup (z. B. 24 LED-Streifen) planst, verteile die Streifen gleichmäßig auf alle 4 Zonen (Z1 bis Z4), damit keine einzelne 2mm-Leiterbahn überlastet wird.

---

## 🛡️ 2. Welche Sicherungen müssen verbaut werden?

Auf dem Board befinden sich 5 klassische Glassicherungsträger für **5x20mm Glassicherungen**. Diese sind dein Lebensretter bei Kurzschlüssen.

**WICHTIG (Die Charakteristik):** Kaufe zwingend Sicherungen mit der Auslösecharakteristik **Träge (T)** oder **Mittelträge (M)**. Verwende niemals *Flinke (F)* Sicherungen! LEDs und Verstärker ziehen beim Einschalten für den Bruchteil einer Sekunde einen extrem hohen Startstrom (Inrush-Current). Eine flinke Sicherung würde bei jedem Einschalten sofort durchbrennen.

### 🔌 Die Main-Sicherung (Haupteingang)
Diese Sicherung sitzt direkt hinter der 24V-Einspeisung und schützt das gesamte Board.
* **Empfohlener Wert:** `10A (Träge)`
* **Warum?** 10 Ampere bei 24V entsprechen 240 Watt Gesamtleistung. Das reicht problemlos für den TPA3110 Verstärker unter Volllast plus eine ordentliche LED-Beleuchtung auf allen 4 Kanälen.

### 💡 Die Zonen-Sicherungen (LED 1 bis LED 4)
Diese vier Sicherungen schützen explizit die 2mm breiten Leiterbahnen der einzelnen LED-Ausgänge.
* **Empfohlener Wert:** `3A oder max. 4A (Träge)`
* **Warum?** Falls ein LED-Streifen am Ende des Raumes einen Kurzschluss hat, brennt diese kleine 3A/4A-Sicherung sofort durch, **bevor** die Kupferbahn auf deiner Platine überhitzt und Schaden nimmt. Setze hier **niemals** eine größere Sicherung als 4A ein!

---

## ⚠️ 3. Goldene Regeln für das Power-Setup

1. **Kabelquerschnitt beachten:** Wenn du 10 Ampere über das 24V-Netzteil in das Board schickst, muss das Zuleitungskabel dick genug sein! Verwende für die Haupteinspeisung mindestens **1,5mm² (AWG 15/16)** Kupferkabel.
2. **Niemals überbrücken:** Ein Sicherungsträger ist kein Platzhalter für ein Stück Draht oder Alufolie. Wenn eine Sicherung fliegt, hat sie gerade dein Board gerettet. Finde den Kurzschluss, bevor du eine neue einsetzt!
3. **Power-Injection:** Wenn deine 24V-LED-Streifen extrem lang werden und hinten dunkler leuchten, ziehe ein separates Stromkabel vom Netzteil zum Ende des Streifens (Power-Injection). Jage diesen Zusatzstrom **nicht** mit über die kleine Leiterbahn des Mainboards!