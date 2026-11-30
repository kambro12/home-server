# 🌬️ ESPHome Compit C14 Component — ECS CWP360 & Awenta Auros

Natywny komponent ESPHome do lokalnej integracji central wentylacyjnych (rekuperatorów) opartych na automatyce **Compit AERO** (np. ECS seria CWP, Awenta Pro Auros) z systemem **Home Assistant** przez magistralę **C14 (RS-485)**.

Działa w 100% lokalnie, bez chmury producenta (bypasuje moduł Compit iNext).

---

## 🚀 Kluczowe Cechy

* **Pełna kompatybilność z centralami ECS CWP (np. CWP 360/160, 360/200):**
  * Obsługa ściennego panelu **Compit NANO XS** (adres Master: `62 / 0x3E`).
  * Automatyczna detekcja panelu Master (`41` dla Nano Color / `62` dla Nano XS).
* **Pełny zestaw sensorów i sterowania w Home Assistant:**
  * **Klimat / Termostat (`climate`):** Nastawa temperatury, tryby HVAC, wietrzenie.
  * **Wentylator (`fan`):** Wybór biegu wentylacji (1, 2, 3, wietrzenie/party, wyłączony).
  * **Temperatury:** Czerpnia, nawiew, wywiew, wyrzutnia, temperatura zadana.
  * **Diagnostyka:** Sprawność odzysku ciepła (%), prędkości wentylatorów nawiewu i wywiewu, pozycja bypassu, zapotrzebowanie na chłodzenie.
  * **Przełączniki (`switch`):** Tryb wietrzenia (*Airing*), tryb poza domem (*Away*), wakacje (*Holiday*), tryb kominek (*Fireplace*).
* **Działa równolegle z fabrycznym panelem ściennym:**
  * Panel Nano pozostaje Masterem na magistrali C14. ESPHome podsłuchuje ruch i wstrzykuje ramki sterujące w dedykowanych slotach czasowych (odpowiednik iNext slot).

---

## 🔌 Schemat Podłączenia Sprzętowego

Układ wpinamy **równolegle** do 4-pinowego złącza **C14** w rekuperatorze (panel ścienny Nano pozostaje wpięty!).

```text
Złącze C14 Rekuperatora             Przetwornica MP1584           Wemos D1 mini (ESP8266)
┌──────────────────────┐            ┌─────────────────┐           ┌─────────────────┐
│              [U] 12V ├───────────►│ IN+        OUT+ ├──────────►│ 5V / VIN        │
│                      │            │   (ustaw 5.0V)  │           │                 │
│              [G] GND ├──────┬────►│ IN-        OUT- ├──┬───────►│ GND             │
│                      │      │     └─────────────────┘  │        │                 │
│              [A] RS+ ├──┐   │                          │        │     RX (GPIO3)  │◄──┐
│                      │  │   │     Konwerter RS-485     │        │     TX (GPIO1)  ├───┼──┐
│              [B] RS- ├┐ │   │     ┌─────────────────┐  │        └─────────────────┘   │  │
└──────────────────────┘│ │   │     │             VCC │◄─┘                              │  │
                        │ │   └────►│ GND         GND │◄────────────────────────────────┘  │
                        │ └────────►│ A+          TXD ├────────────────────────────────────┘  │
                        └──────────►│ B-          RXD │◄──────────────────────────────────────┘
                                    └─────────────────┘
```

> ⚠️ **Uwaga:** Na zacisku `U` jest napięcie ~12V DC. Przed podłączeniem przetwornicy MP1584 do Wemosa, wyreguluj na jej wyjściu dokładnie **5.0V** za pomocą multimetru!

---

## ⚙️ Przykładowa Konfiguracja YAML (ESPHome)

Wklej poniższy kod do panelu ESPHome w Twoim Home Assistant:

```yaml
esphome:
  name: rekuperator-ecs-8266
  friendly_name: "Rekuperator ECS CWP360"

esp8266:
  board: d1_mini

# Pobieranie komponentu bezpośrednio z tego repozytorium
external_components:
  - source:
      type: git
      url: https://github.com/kambro12/home-server
      path: esphome/components
    components: [ awenta_auros ]

uart:
  - id: c14_uart
    tx_pin: GPIO1
    rx_pin: GPIO3
    baud_rate: 9600
    data_bits: 8
    parity: NONE
    stop_bits: 1

awenta_auros:
  id: awenta_hub
  uart_id: c14_uart

climate:
  - platform: awenta_auros
    name: "Wentylacja ECS"

fan:
  - platform: awenta_auros
    name: "Wentylator Rekuperatora"

sensor:
  - platform: awenta_auros
    intake_temperature:
      name: "Temperatura Czerpnia"
    supply_temperature:
      name: "Temperatura Nawiew"
    extract_temperature:
      name: "Temperatura Wywiew"
    exhaust_temperature:
      name: "Temperatura Wyrzutnia"
    target_temperature:
      name: "Temperatura Zadana"
    target_fan_speed:
      name: "Aktualny Bieg Wentylatora"
    supply_fan_speed:
      name: "Prędkość Nawiewu"
    exhaust_fan_speed:
      name: "Prędkość Wywiewu"
    supply_efficiency:
      name: "Sprawność Odzysku Ciepła"

  - platform: wifi_signal
    name: "Siła sygnału Wi-Fi"
    update_interval: 60s

  - platform: uptime
    name: "Czas pracy urządzenia"
    update_interval: 60s

binary_sensor:
  - platform: awenta_auros
    bypass_position:
      name: "Pozycja Bypassu"
    cooling_demand:
      name: "Zapotrzebowanie na Chłodzenie"

switch:
  - platform: awenta_auros
    airing:
      name: "Wietrzenie"
    away:
      name: "Tryb Poza Domem"
    holiday:
      name: "Tryb Wakacje"
    fireplace:
      name: "Tryb Kominek"

text_sensor:
  - platform: awenta_auros
    active_fan_speed:
      name: "Aktywny Tryb Pracy"
    thermostat_mode:
      name: "Tryb Termostatu"

  - platform: wifi_info
    ip_address:
      name: "Adres IP"
    ssid:
      name: "Połączona sieć Wi-Fi"

button:
  - platform: restart
    name: "Restart ESP"

wifi:
  ap:
    ssid: "Rekuperator-ECS-Setup"
  reboot_timeout: 0s

captive_portal:

web_server:
  port: 80
  version: 2
  local: true

ota:
  - platform: esphome
  - platform: web_server

api:
  reboot_timeout: 0s

logger:
  baud_rate: 0
```
