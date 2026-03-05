# 📖 Insane Sound System V4 – Der ultimative Aufbau-Guide & FAQ

Willkommen im Maschinenraum! Das **Insane Sound System V4** ist kein simples Steckbrett-Projekt mehr, sondern ein hochintegriertes Custom-Board. Damit beim Zusammenbau alles glattgeht und das System am Ende auch wirklich rauschfrei und "insane" klingt, gibt es hier die wichtigsten Pro-Tipps und Lösungen für häufige Fehler.

---

## 🛠️ 1. Bauteil-Beschaffung
Das Board ist so designt, dass du keine exotischen Teile von teuren Spezial-Distributoren brauchst.
* **Alles aus einer Hand:** Du kannst die komplette Stückliste (BOM) in größeren, günstigen Sets bei **AliExpress** oder für eine schnellere Lieferung bei **Amazon** bestellen. 
* **Achtung beim Mainboard:** Achte beim Kauf des ESP32-S3 *zwingend* darauf, dass es die Variante **N16R8** (16MB Flash, 8MB Octal-PSRAM) ist. Ohne die 8MB PSRAM wird der Audio-Puffer für die Webradio-Streams nicht funktionieren!

---

## 🔥 2. Löten & Hardware-Aufbau (Die Top 5 Regeln)

### 1. Das TPA3110D2 Hitze-Pad (Exposed Pad)
Der Class-D Verstärker arbeitet bei 24V am oberen Limit. Auf der Unterseite des Chips befindet sich ein metallisches Pad. **Dieses Pad MUSS zwingend und flächig mit den Thermal-Vias (den kleinen Löchern) auf der Platine verlötet werden.** Die Hitze muss in die Kupferfläche der Platine abfließen können. Nutze hierfür am besten etwas Lötpaste und Heißluft oder einen Lötkolben mit ordentlich Power.

### 2. Die 22-Ohm I2S-Terminierung
Auf der Platine sind kleine SMD-Pads (22 bis 33 Ohm) direkt an den Audio-Datenleitungen der beiden ESPs vorgesehen. **Lass diese nicht weg!** Sie verhindern Signalreflexionen auf den Leiterbahnen. Sie sitzen absichtlich extrem nah an den ESP-Pins, um das I2S-Signal perfekt sauber zum Multiplexer zu schicken (kein Knacken, kein Jitter).

### 3. Der Star-Ground Jumper (GNDC)
Um Störgeräusche vom 24V-Netzteil oder den LEDs aus dem Audio-Signal fernzuhalten, nutzt das Board getrennte Masseflächen (GND und GND-E). **Ganz wichtig:** Wenn du mit dem Bestücken fertig bist, musst du den Jumper "GNDC" mit einem kleinen Löttropfen oder einer Stiftleiste schließen! Nur hier dürfen sich die beiden Massen berühren.

### 4. VORSICHT: Der MP1584 Step-Down Wandler
Bevor du das MP1584-Modul fest auf das Board lötest oder den 5V-Lüfter / die LEDs anschließt: Schließe 24V an den Eingang des Moduls an und **miss die Ausgangsspannung mit einem Multimeter!** Drehe an dem kleinen Potentiometer auf dem Modul, bis exakt **5.0V** anliegen. Wenn du das vergisst, jagt das Modul im schlimmsten Fall 24V in deinen 5V-Kreis und grillt deine Komponenten.

### 5. Kabelquerschnitte (Wire Gauge)
Unterschätze nicht den Strom bei voller Lautstärke und 4 LED-Zonen! Nutze für den **24V-Stromeingang** und die **Lautsprecherausgänge** mindestens Kabel mit 1.5mm² (AWG 15/16) Querschnitt. Zu dünne Kabel führen zu Spannungsabfällen bei tiefen Bässen.

---

## 💻 3. Flashen & Software-Setup

### Der Bluetooth-ESP (D1 Mini)
* **Gefahr beim Flashen:** Wenn der D1 Mini bereits auf die Hauptplatine gelötet ist, **ZIEHE DAS 24V-NETZTEIL AB**, bevor du das USB-Kabel in den D1 Mini steckst. PC-USB-Strom und 24V-Bordspannung dürfen sich nicht in die Quere kommen.

### Das Mainboard (ESP32-S3 via ESPHome)
* **Die `secrets.yaml` vorbereiten:** Damit das ESP32-S3 Mainboard erfolgreich kompiliert wird, musst du in deinem ESPHome-Verzeichnis die `secrets.yaml` korrekt anlegen. Trage dort exakt deine Werte für `api encryption`, `ota password`, `wifi ssid`, `wifi password` und `ap password` ein. 
* **PSRAM Aktivierung:** In der `ESPHome` Konfiguration für den S3 ist der PSRAM-Block (`mode: octal`, `speed: 80MHz`) bereits korrekt hinterlegt. Prüfe beim ersten Start im Log, ob dort `PSRAM: 8192 KB found` steht. Nur dann ist das Biest wirklich wach!

---

## ❓ 4. Häufige Fragen & Troubleshooting (FAQ)

**Q: Warum wird der TPA3110 und der MP1584 so warm, obwohl gerade gar keine Musik läuft?**
> Das ist völlig normal! Bei 24V Versorgungsspannung entstehen hohe Schaltverluste. Der Class-D Verstärker taktet intern permanent hin und her, auch wenn es still ist. Die Hitze steigt quadratisch mit der Spannung. Genau dafür ist der 5V-Gehäuselüfter (gesteuert über GPIO 42) vorgesehen!

**Q: Mein System bleibt komplett stumm. Was ist los?**
> 1. Checke den **Mux-Trigger**: Liegt GPIO 18 auf dem korrekten Pegel? (LOW = Bluetooth, HIGH = WLAN). 
> 2. Checke den **Amp-Standby**: GPIO 14 (Amp Power) muss auf HIGH stehen, sonst schläft der Verstärker.
> 3. Checke den **GND-Jumper (GNDC)**: Ist er geschlossen?

**Q: Der Sound über WLAN stottert oder bricht ab!**
> Der PSRAM des ESP32-S3 wird nicht erkannt. Ohne PSRAM läuft der Speicherpuffer sofort voll. Prüfe in den ESPHome-Logs, ob der 8MB Speicher initialisiert wurde und kontrolliere deine Lötstellen an den Pins 33 bis 37 (diese müssen zwingend frei bleiben!).

**Q: Die WS2811 LEDs flackern wild oder reagieren falsch.**
> Prüfe die Lötstellen am **SN74AHCT125N** (Level-Shifter). Der ESP gibt nur 3.3V Datensignale aus, die WS2811 brauchen aber saubere 5V Signale. Wenn der Level-Shifter nicht richtig sitzt oder keine sauberen 5V vom Step-Down bekommt, fangen die LEDs an zu spinnen.

**Q: Das I2C-Bussystem (LM75AD Sensoren) streikt.**
> Du hast drei Temperatur-Sensoren verbaut. Prüfe die Lötbrücken (A0, A1, A2) an den Sensoren selbst. Jeder LM75AD muss eine einzigartige I2C-Hardware-Adresse haben, sonst blockieren sie sich gegenseitig auf dem Bus.