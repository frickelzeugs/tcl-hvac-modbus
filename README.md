# TCL – Modbus RTU / TCP Register Map & Integration
TCL Modbus RTU / TCP Register Map for MN24DW1 and maybe other models (not tested)

Documentation and reverse-engineered Modbus register map for the **TCL MN24DW1** HVAC / air conditioning unit. This repository covers serial communication parameters, register scaling formulas, functional register mappings, and integration notes for **Tasmota Modbus TCP Bridge** and home automation systems (such as **OpenHAB** or **Home Assistant**).

---

## 1. Communication Parameters (Modbus RTU)

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| **Protocol** | Modbus RTU (over RS-485) | Standard function codes (`0x03` Read Holding Registers, `0x06` / `0x10` Write) |
| **Baud Rate** | `9600` bps | Verified via direct RS-485 USB adapter and Tasmota Bridge |
| **Data Bits** | `8` | |
| **Parity** | `None` (`N`) | |
| **Stop Bits** | `1` | |
| **Serial Frame Config** | `8N1` | Tasmota setting: `ModbusSerialConfig 8N1` |

> **Addressing Note (0-based vs. 1-based):**  
> Direct Modbus RTU PDU reads (e.g., via Python `pymodbus` or QModMaster RTU in 0-based mode) use the exact protocol addresses listed below. When accessing the unit via **Tasmota Modbus TCP Bridge** or clients using 1-based PLC register numbering, an offset of `+1` may apply depending on client configuration (e.g., PDU address `512` / `0x0200` corresponds to 1-based register `513`).

---

## 2. Value Scaling & Formulas

### Temperature Registers (Measured / Sensor Values)
Measured sensor temperatures use a fixed **`+1000` offset** (to represent negative temperatures cleanly as unsigned 16-bit integers) and a resolution of **`0.1 °C`**:

$$T\ [^\circ\text{C}] = \frac{\text{Raw Value} - 1000}{10}$$

* **Examples:**
  * `1000` $\rightarrow 0.0\ ^\circ\text{C}$
  * `1216` $\rightarrow 21.6\ ^\circ\text{C}$
  * `1503` $\rightarrow 50.3\ ^\circ\text{C}$

### Setpoint Temperature Register
Target temperature setpoints (e.g., Address `515`) use a direct **`0.1 °C` scaling** without an offset:

$$T_{\text{set}}\ [^\circ\text{C}] = \frac{\text{Raw Value}}{10}$$

* **Example:** `200` $\rightarrow 20.0\ ^\circ\text{C}$

---

## 3. Register Map

### Block 1: Control & Target Settings (`512` – `522` / `0x0200` – `0x020A`)

| Addr (Dec) | Addr (Hex) | Sample Value | Access | Description & Observations |
| :--- | :--- | :--- | :--- | :--- |
| `512` | `0x0200` | – | R/W | Base register of control block (maps to `513` in 1-based TCP/PLC views) |
| `513` | `0x0201` | `1` | R/W | **Target Power State** (`0` = Off, `1` = On) |
| `514` | `0x0202` | `1` | R/W | **Target Operating Mode** (`1` = Cool, `3` = Fan, `4` = Heat, `5` = Auto) |
| `515` | `0x0203` | `200` | R/W | **Target Setpoint Temperature** in `0.1 °C` (`200` = `20.0 °C`, `240` = `24.0 °C`) |
| `516` | `0x0204` | `2` | R/W | **Target Fan Speed** (observed values: `2`, `4`, `6` corresponding to wired remote fan steps) |
| `520` | `0x0208` | `1` | R/W | **Silent / Quiet Mode** (`0` = Off, `1` = Active; forces fan speed target `785` to `8` and RPM `790` to `800`) |

---

### Block 2: Status & Sensor Telemetry (`784` – `794` / `0x0310` – `0x031A`)

| Addr (Dec) | Addr (Hex) | Sample Value | Access | Description & Observations |
| :--- | :--- | :--- | :--- | :--- |
| `784` | `0x0310` | `1` | R | **Active Operating Mode** (`1` = Cool, `3` = Fan, `4` = Heat) |
| `785` | `0x0311` | `8` | R | **Active Fan Speed Level** (`2` = Low, `4` = Med, `6` = High, `8` = Silent/Quiet) |
| `790` | `0x0316` | `800` | R | **Indoor Fan Motor Speed / RPM** (e.g., `800` in Silent, `870` on Low, `940` on Med, `1120` on High) |
| `791` | `0x0317` | – | R | **Fan Actual Feedback / Control Value** |
| `792` | `0x0318` | `1216` | R | **Active Control Temperature** (`(val - 1000) / 10` °C). Follows the **"I Feel / Follow Me"** setting: evaluates the wired remote control sensor when active, and falls back to the internal unit return-air sensor when inactive. |
| `794` | `0x031A` | `1269` | R | **Discharge / Indoor Coil Temperature** (`(val - 1000) / 10` °C). Verified during heating (`1503` = `50.3 °C`) followed by rapid decay in Fan mode (`1269` = `26.9 °C`). |

---

### Block 3: Outdoor / Refrigeration Telemetry (`42496+` / `0xA600+`)

| Addr (Dec) | Addr (Hex) | Sample Value | Access | Description & Observations |
| :--- | :--- | :--- | :--- | :--- |
| `42496` | `0xA600` | `10` | R | Start of outdoor / refrigeration telemetry register block (further mapping in progress) |

---

## 4. Tasmota Modbus TCP Bridge Setup

To expose the TCL MN24DW1 RS-485 bus to **OpenHAB** or **Home Assistant** over Wi-Fi/Ethernet, an ESP32 running **Tasmota** (compiled with `USE_MODBUS_BRIDGE` and `USE_MODBUS_BRIDGE_TCP`) can act as a transparent Modbus TCP-to-RTU gateway.

### Hardware Pin Assignment
In Tasmota **Configure Module**, assign two free GPIOs to the hardware/software serial transceiver (e.g., MAX485 / auto-direction RS-485 module):
* **`ModBr Tx`** $\rightarrow$ RS-485 DI / TX
* **`ModBr Rx`** $\rightarrow$ RS-485 RO / RX

### Console Configuration & Autostart Rule
Run the following commands in the Tasmota Web Console to configure `9600 8N1`, launch the TCP bridge on port `502`, and persist the configuration across reboots:

```text
ModbusBaudRate 9600
ModbusSerialConfig 8N1
ModbusTCPStart 502

Rule1 ON System#Boot DO Backlog ModbusBaudRate 9600; ModbusSerialConfig 8N1; ModbusTCPStart 502 ENDON
Rule1 1
```

## Disclaimer
This register map was determined experimentally via bus observation on a **TCL MN24DW1** unit. Use write commands (`0x06` / `0x10`) at your own risk and verify register behavior on your specific firmware revision.
