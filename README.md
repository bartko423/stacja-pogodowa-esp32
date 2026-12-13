# Stacja pogodowa — uruchomienie w VS Code

## Wykorzystane podzespoły

| **ESP32 DevKit C V4** | Główny sterownik systemu. Odczytuje dane z czujników, zarządza połączeniem Wi-Fi, serwerem WWW i wyświetlaczem oraz udostępnia dane przez API `/api`. |
| **DHT22** | Mierzy temperaturę otoczenia i wilgotność względną. Dane są odczytywane co 3 sekundy na pinie GPIO 15. |
| **BMP180** | Mierzy temperaturę, ciśnienie atmosferyczne i szacuje wysokość względem ustalonego ciśnienia na poziomie morza (101325 Pa). Współpracuje z ESP32 przez magistralę I2C. |
| **OLED SSD1306 128×64** | Wyświetla bieżącą temperaturę i wilgotność z DHT22 oraz temperaturę i ciśnienie z BMP180. Komunikacja odbywa się przez I2C pod adresem `0x3C`. |
| **Płytka stykowa mini** | Łączy moduły BMP180 i OLED z ESP32 oraz rozpina wspólną magistralę I2C i zasilanie. |

### Magistrala I2C i połączenia

- **SDA:** GPIO 21 — wspólna linia danych dla BMP180 i OLED.
- **SCL:** GPIO 22 — wspólna linia taktowania dla BMP180 i OLED.
- **DHT22:** sygnał na GPIO 15.
- **Zasilanie:** czujniki i wyświetlacz są zasilane z napięcia 3V3 ESP32, a wspólny punkt masy to GND.

## 1. Zainstaluj narzędzia

1. Zainstaluj [Visual Studio Code](https://code.visualstudio.com/).
2. Zainstaluj [Arduino CLI](https://arduino.github.io/arduino-cli/latest/installation/).
3. W VS Code zainstaluj rozszerzenie **Wokwi for VS Code**.
4. Naciśnij `F1`, uruchom `Wokwi: Request a new License` i dokończ autoryzację w przeglądarce.

Nie trzeba instalować rozszerzenia Arduino do kompilacji — używany jest Arduino CLI.

## 2. Przygotuj Arduino CLI

W terminalu wykonaj:

```powershell
arduino-cli core update-index
arduino-cli core install esp32:esp32
arduino-cli lib install "Adafruit GFX Library" "Adafruit SSD1306" "DHT sensor library" "Adafruit Unified Sensor" "Adafruit BMP085 Library"
```

## 3. Zbuduj i uruchom symulator

Otwórz w VS Code folder projektu zawierający `Pogodynka.ino`, `diagram.json` i `wokwi.toml`. W terminalu, w tym folderze, zbuduj firmware:

```powershell
arduino-cli compile --fqbn esp32:esp32:esp32 --output-dir build .
```

Następnie naciśnij `F1` i wybierz **Wokwi: Start Simulator**. Monitor portu szeregowego jest dostępny w panelu symulatora.

## 4. Otwórz stronę stacji

Przy uruchomionej symulacji otwórz:

- Strona: <http://127.0.0.1:9080/>
- Dane API: <http://127.0.0.1:9080/api>

Przekierowanie portu 9080 jest skonfigurowane w `wokwi.toml`; nie uruchamiaj osobno `wokwigw.exe`.
