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

## 💻 3. Software-Setup & Flashing

### ⚠️ WICHTIGER SICHERHEITSHINWEIS
**Bevor du ein USB-Kabel anschließt:** Trenne unbedingt das **24V-Netzteil** von der Platine! Eine gleichzeitige Versorgung über 24V (Bordspannung) und USB (vom PC) kann zur Zerstörung der ESP32-Module, deines USB-Ports oder deines gesamten Rechners führen.

---

### 3.1 Erst-Installation (Kabelgebunden)

#### Bluetooth-Modul (ESP32 D1 Mini)
Das Bluetooth-Gehirn läuft auf einem ESP32 D1 Mini mit dem Projekt "INSANE-BL V4".

1. **Verkabelung:** Schließe den D1 Mini direkt via Micro-USB an deinen PC an (24V muss getrennt sein!).
2. **Arduino IDE:** Öffne die Datei `insane_bl_v4_ino.ino`.
3. **Konfiguration:** Wähle als Board "ESP32 Dev Module".
4. **Upload:** Nach dem erfolgreichen Flashen startet der Chip im WiFi-Manager-Modus, falls kein WLAN bekannt ist.

#### Haupt-Controller (ESP32-S3 via ESPHome)
Das Mainboard nutzt einen ESP32-S3-DevKitC-N16R8 für die Steuerung und das WLAN-Streaming.

1. **Vorbereitung:** Erstelle im ESPHome-Verzeichnis eine `secrets.yaml` und trage dort deine Zugangsdaten für `api_encryption_key`, `ota_password`, `wifi_ssid` und `wifi_password` ein.
2. **PSRAM-Check:** Die Konfiguration für den **8MB Octal PSRAM** ist im YAML bereits für volle Leistung hinterlegt (`mode: octal`, `speed: 80MHz`).
3. **Flash:** Verbinde den S3 via USB mit deinem PC und starte die Installation über das ESPHome Dashboard ("Install" -> "Plug into this computer").

---

### 🔄 3.2 Komfort-Updates via OTA (Over-the-Air)

Sobald die Erst-Installation abgeschlossen ist und beide Chips in deinem WLAN hängen, musst du das Gehäuse für Updates nie wieder öffnen.

#### Bluetooth-Updates (Arduino)
* Das Modul erscheint in der Arduino IDE unter **Tools -> Port** als Netzwerk-Gerät mit dem Hostnamen `INSANE-BL-V4`.
* Wähle diesen Port aus, um Code-Änderungen an der Audio-Logik oder den Metadaten kabellos einzuspielen.

#### Mainboard-Updates (ESPHome)
* Nutze das ESPHome Dashboard, klicke bei deinem Projekt auf **"Install"** und wähle **"Wireless"**.
* Das System nutzt das in deiner `secrets.yaml` definierte Passwort für eine sichere Übertragung.

> **Pro-Tipp:** Nutze OTA-Updates bevorzugt, während die Anlage normal über das 24V-Netzteil versorgt wird. Dies ist der sicherste Weg, da keine physische Verbindung zwischen der Elektronik und deinem Computer besteht.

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