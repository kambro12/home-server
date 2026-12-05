# EASUN ISOLAR SMT-12KP (VMII-10000) + WiFi Plug Pro 05 (ESP8266 / ESPHome)

Complete guide to setting up full RS232 communication, inverter control, and dual-MPPT (**PV1 + PV2**) monitoring on an **EASUN ISOLAR SMT-12KP** inverter using the stock **WiFi Plug Pro 05** dongle (ESP8266) and **ESPHome**.

---

## 1. Hardware & UART Configuration

* **Inverter:** EASUN ISOLAR SMT-12KP (reports as `VMII-10000` on `QMN` query).
* **Dongle:** WiFi Plug Pro 05 (`esp07s` / ESP8266).
* **RS232 / UART0 pins:**
  * `tx_pin`: `GPIO1`
  * `rx_pin`: `GPIO3`
  * `baud_rate`: `2400`
  * **Important:** `baud_rate: 0` must be set under `logger:`, because hardware UART0 shares `GPIO1`/`GPIO3` with the serial logger.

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

## 2. Dual Protocols (`Q` and `H`)

This inverter firmware runs two parallel serial protocols over the same RS232 port:

1. **Legacy `Q` protocol (Voltronic PI30, with CRC16-XMODEM checksum):**
   * `QPIGS` – grid, AC output, battery, and **PV1 only**.
   * `QPIRI` – inverter settings and limits (charging currents, Bulk/Float voltages, priorities).
   * `QMOD` – operating mode (`L` = Line/Grid, `B` = Battery).
   * *Note:* `QPIGS2` and `QPGS0` are **not implemented** in this firmware.

2. **New `H` protocol (no CRC checksum on TX or RX):**
   * `HPV\r` – detailed **PV1** telemetry.
   * `HPVB\r` – **PV2** telemetry (fields in order: `PV2 Voltage [V]`, `PV2 Current [A]`, `PV2 Power [W]`).
   * **Key detail:** `H` commands must be sent as plain ASCII terminated with `\r` (`0x0D`) **without the 2 CRC bytes**, and the inverter response also **does not include CRC**.

---

## 3. Control Commands (Tested `ACK` vs `NAK`)

Verified directly on the inverter's serial port:

| Function | Command | Status | Notes |
| :--- | :--- | :--- | :--- |
| Output priority: **SOL** | `POP00` | Works (`ACK`) | Solar-Utility-Battery (forces Line/Grid mode) |
| Output priority: **SUB** | `POP01` | Works (`ACK`) | Solar-Utility-Battery (switches back to Battery/PV) |
| Output priority: **SBU** | `POP02` | **Rejected (`NAK`)** | Unsupported in this firmware (use `POP01` instead) |
| Charger priority: **CSO** | `PCP00` | Works (`ACK`) | Solar first (disables AC grid charging) |
| Charger priority: **CUB** | `PCP01` | Works (`ACK`) | Utility first (full AC charging power) |
| Charger priority: **SNU** | `PCP02` | Works (`ACK`) | Solar & Utility simultaneously (throttles AC charging during daytime PV) |
| Charger priority: **OSO** | `PCP03` | **Rejected (`NAK`)** | Unsupported in this firmware (use `PCP00` instead) |
| Max AC charging current | `MUCHGC050` | Works (`ACK`) | e.g. `MUCHGC030` = 30 A, `MUCHGC050` = 50 A |
| Battery Float voltage | `PBFT55.5` | Works (`ACK`) | e.g. `PBFT54.0` = 54.0 V, `PBFT55.5` = 55.5 V |

---

## 4. Reading PV1 + PV2 in the `pipsolar` Component

To poll both **PV1** (via `QPIGS`) and **PV2** (via `HPVB`) on a single ESP8266 dongle:

1. In the custom `pipsolar` component (`esphome/components/pipsolar/`):
   * Added `POLLING_HPVB` to `ENUMPollingCommand` and mapped `pv2_input_voltage`, `pv2_input_current_for_battery`, and `pv2_charging_power` to `HPVB`.
   * Added an exception in `send_next_poll_()` and `STATE_POLL_COMPLETE` for commands starting with `'H'` (send & receive **without CRC**).
   * Implemented `handle_hpvb_()` to parse PV2 voltage, current, and power.
2. In the ESPHome YAML (`esphome/esphome-wifi-plug-pro-05.yaml`):
   * Enabled `pv2_input_voltage`, `pv2_input_current_for_battery`, and `pv2_charging_power`.
   * Added a template sensor summing `pv1_power + pv2_power` for total PV power.
   * Added bidirectional `on_value` sync for `select` entities (output priority, charger priority, max AC current, float voltage) so ESPHome reboots never overwrite inverter settings with stale defaults.

---

## 5. Additional Notes

* **ESPHome API connection limit:** ESP8266 supports up to 4 concurrent ESPHome API connections.
* **100% SOC calibration (JK BMS):** If charging stops at 99% SOC, match the inverter Float voltage (`PBFT`) to your BMS `SOC 100% Volt` threshold (e.g. `55.5 V`–`56.0 V` for `3.49 V`/cell on a 16S LiFePO4 pack).
