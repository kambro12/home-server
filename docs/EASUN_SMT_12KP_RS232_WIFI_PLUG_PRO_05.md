# EASUN ISOLAR SMT-12KP (VMII-10000) + WiFi Plug Pro 05 (ESP8266 / ESPHome)

Instrukcja uruchomienia pełnej komunikacji RS232, sterowania oraz odczytu obu stringów **PV1 + PV2** na falowniku **EASUN ISOLAR SMT-12KP** za pomocą oryginalnego dongla **WiFi Plug Pro 05** (ESP8266) i **ESPHome**.

---

## 1. Sprzęt i parametry UART

* **Falownik:** EASUN ISOLAR SMT-12KP (w protokole `QMN` zgłasza się jako `VMII-10000`).
* **Dongiel:** WiFi Plug Pro 05 (`esp07s` / ESP8266).
* **Komunikacja RS232 (UART0):**
  * `tx_pin`: `GPIO1`
  * `rx_pin`: `GPIO3`
  * `baud_rate`: `2400`
  * **Ważne:** w sekcji `logger:` należy ustawić `baud_rate: 0`, ponieważ sprzętowy UART0 dzieli piny `GPIO1`/`GPIO3` z konsolą logów.

```yaml
esp8266:
  board: esp07s

logger:
  level: DEBUG
  baud_rate: 0

uart:
  - id: uart_0
    baud_rate: 2400
    tx_pin: GPIO1
    rx_pin: GPIO3
```

---

## 2. Dwa równoległe protokoły falownika (`Q` oraz `H`)

Ten model falownika obsługuje jednocześnie dwa protokoły na tym samym porcie RS232:

1. **Stary protokół `Q` (Voltronic PI30, z sumą kontrolną CRC16-XMODEM):**
   * `QPIGS` – odczyt sieci, wyjścia AC, baterii oraz **tylko PV1**.
   * `QPIRI` – odczyt parametrów i limitów (prąd ładowania, napięcie Bulk/Float, priorytety).
   * `QMOD` – tryb pracy (`L` = sieć/Line, `B` = bateria/Battery).
   * *Uwaga:* komendy `QPIGS2` oraz `QPGS0` **nie są zaimplementowane** w tym firmware (zwracają `NAK` lub brak danych).

2. **Nowy protokół `H` (bez sumy CRC na wysyłaniu i odbieraniu):**
   * `HPV\r` – szczegółowy odczyt **PV1**.
   * `HPVB\r` – odczyt **PV2** (kolejno pola: `Napięcie PV2 [V]`, `Prąd PV2 [A]`, `Moc PV2 [W]`).
   * **Kluczowe:** komendy `H` wysyła się jako zwykły tekst zakończony `\r` (`0x0D`) **bez 2 bajtów CRC**, a falownik również odsyła odpowiedź **bez CRC**.

---

## 3. Komendy sterujące (co działa, a co zwraca `NAK`)

Przetestowane bezpośrednio na porcie szeregowym falownika:

| Funkcja | Komenda | Status | Opis |
| :--- | :--- | :--- | :--- |
| Priorytet wyjścia: **SOL** | `POP00` | Działa (`ACK`) | Sieć / Panele-Sieć-Bateria (wymusza tryb sieciowy) |
| Priorytet wyjścia: **SUB** | `POP01` | Działa (`ACK`) | Panele-Sieć-Bateria (przejście na pracę z baterii/PV) |
| Priorytet wyjścia: **SBU** | `POP02` | **Odrzucana (`NAK`)** | Nieobsługiwana w tym firmware (należy używać `POP01`) |
| Priorytet ładowarki: **CSO** | `PCP00` | Działa (`ACK`) | Najpierw panele (wyłącza ładowanie z sieci) |
| Priorytet ładowarki: **CUB** | `PCP01` | Działa (`ACK`) | Najpierw sieć (pełna moc ładowania z sieci) |
| Priorytet ładowarki: **SNU** | `PCP02` | Działa (`ACK`) | Panele i sieć jednocześnie (w dzień przy PV potrafi dławić prąd AC) |
| Priorytet ładowarki: **OSO** | `PCP03` | **Odrzucana (`NAK`)** | Nieobsługiwana w tym firmware (należy używać `PCP00`) |
| Maks. prąd ładowania AC | `MUCHGC050` | Działa (`ACK`) | Np. `MUCHGC030` = 30 A, `MUCHGC050` = 50 A |
| Napięcie Float baterii | `PBFT55.5` | Działa (`ACK`) | Np. `PBFT54.0` = 54.0 V, `PBFT55.5` = 55.5 V |

---

## 4. Odczyt PV1 + PV2 w komponencie `pipsolar`

Aby odczytywać jednocześnie **PV1** (z `QPIGS`) i **PV2** (z `HPVB`) na jednym donglu ESP8266:

1. W komponencie `pipsolar` (własna kopia w `esphome/components/pipsolar/`):
   * Dodano `POLLING_HPVB` do `ENUMPollingCommand` i podpięto pod niego sensory `pv2_input_voltage`, `pv2_input_current_for_battery`, `pv2_charging_power`.
   * W `send_next_poll_()` oraz `STATE_POLL_COMPLETE` dodano wyjątek dla komend zaczynających się od `'H'` (wysyłanie i odbiór **bez CRC**).
   * Zaimplementowano parser `handle_hpvb_()`, który odczytuje napięcie, prąd i moc PV2.
2. W pliku konfiguracyjnym dongla (`esphome/esphome-wifi-plug-pro-05.yaml`):
   * Odblokowano sensory `pv2_input_voltage`, `pv2_input_current_for_battery`, `pv2_charging_power`.
   * Dodano sumowanie mocy obu stringów (`pv1_power + pv2_power`) w sensorze `MOC Z PANEL`.
   * Dodano dwukierunkową synchronizację (`on_value`) dla encji `select` (priorytet wyjścia, priorytet ładowarki, maksymalny prąd AC, napięcie Float), dzięki czemu po restarcie dongla Home Assistant nie nadpisuje ustawień falownika domyślnymi wartościami.

---

## 5. Przydatne wskazówki

* **Zasilanie dongla / limit połączeń API:** ESP8266 obsługuje maksymalnie 4 jednoczesne połączenia API ESPHome.
* **Kalibracja SOC przy 100% (JK BMS):** Jeśli falownik kończy ładowanie za wcześnie (np. na 99% SOC), należy dopasować napięcie Float (`PBFT`) do progu `SOC 100% Volt` ustawionego w BMS (np. `55.5 V`–`56.0 V` dla progu `3.49 V`/celę przy 16S LiFePO4).
