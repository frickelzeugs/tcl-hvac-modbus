# TCL MN24DW1 – Modbus RTU / TCP Register Map & Integration
Since I couldn't find any official documentation for the BMS interface on my TCL MN24DW1 air conditioning unit, I teamed up with my best friend Gemini for a protocol analysis and reverse-engineering session. By changing settings via the wired remote control and monitoring the bus traffic, we identified several useful registers and observed how their values behave.

**Disclaimer: This register map was determined experimentally via bus observation on a **TCL MN24DW1** unit. No guarantee is given for the accuracy or completeness of this information. Use write commands (`0x06` / `0x10`) at your own risk and verify register behavior on your specific firmware revision.**

This documentation covers serial communication parameters, register scaling formulas, the complete discovered register table with field observations, and integration notes for **Tasmota Modbus TCP Bridge** and home automation systems (such as **OpenHAB** or **Home Assistant**).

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
>
> Direct Modbus RTU PDU reads (e.g., via Python `pymodbus` or QModMaster RTU in 0-based mode) use the exact protocol addresses listed below. When accessing the unit via **Tasmota Modbus TCP Bridge** or clients using 1-based PLC register numbering, an offset of `+1` may apply depending on client configuration (e.g., PDU address `512` / `0x0200` corresponds to 1-based register `513`).

## 2. Value Scaling & Formulas

### Temperature Registers (Measured / Sensor Values)

Measured sensor temperatures use a fixed **`+1000` offset** (to represent negative temperatures cleanly as unsigned 16-bit integers) and a resolution of **`0.1 °C`**:

$$
T\ [^\circ\text{C}] = \frac{\text{Raw Value} - 1000}{10}
$$

* **Examples:**
  * `1000` $\rightarrow 0.0\ ^\circ\text{C}$
  * `1216` $\rightarrow 21.6\ ^\circ\text{C}$
  * `1503` $\rightarrow 50.3\ ^\circ\text{C}$

### Setpoint Temperature Register

Target temperature setpoints (Address `515` / `0x0203`) use a direct **`0.1 °C` scaling** without an offset:

$$
T_{\text{set}}\ [^\circ\text{C}] = \frac{\text{Raw Value}}{10}
$$

* **Example:** `200` $\rightarrow 20.0\ ^\circ\text{C}$

## 3. Complete Register Map

### Block 1: Control & Target Settings (`513` – `534` / `0x0201` – `0x0216`)

| Register (dec) | Register (hex) | Value on Scan | Observation |
| :--- | :--- | :--- | :--- |
| `513` | `0x0201` | `1` | **Target Power state:** `0` = Off, `1` = On |
| `514` | `0x0202` | `1` | **Target Operating Mode:** `1` = Cool, `2` = Dry, `3` = Fan, `4` = Heat, `5` = Auto |
| `515` | `0x0203` | `200` | **Target Setpoint Temperature** scaled by 10 (e.g., `240` = `24.0 °C`, `200` = `20.0 °C`). |
| `516` | `0x0204` | `2` | **Target fan speed:** `1` = Auto, `2` = Fan Speed 1, `3` = Fan Speed 2, `4` = Fan Speed 3, `5` = Fan Speed 4, `6` = Fan Speed 5 |
| `517` | `0x0205` | `0` | **Up/down swinging:** `0` = Invalid, `1` = Off, `2` = On |
| `518` | `0x0206` | `0` | **left/right swinging:** `0` = Invalid, `1` = Off, `2` = On |
| `519` | `0x0207` | `1` | **Turbo mode:** `0` = Off, `1` = Turbo active (but only if register `516` = `6`) |
| `520` | `0x0208` | `1` | **Silent mode:** `0` = Off, `1` = Silent active (but only when register `516` = `2`) |
| `521` | `0x0209` | `1` | **AI Eco mode:** `0` = Off, `1` = On |
| `522` | `0x020A` | – | **Sleep mode:** `0` = Off, `1` = On |
| `525` | `0x020D` | `1` | *(Unmapped / observed static on scan)* |
| `530` | `0x0212` | `1` | *(Unmapped / observed static on scan)* |
| `533` | `0x0215` | `31` | *(Unmapped / observed static on scan)* |
| `534` | `0x0216` | `16` | *(Unmapped / observed static on scan)* |

### Block 2: Indoor Status & Sensor Telemetry (`768` – `796` / `0x0300` – `0x031C`)

| Register (dec) | Register (hex) | Value on Scan | Observation |
| :--- | :--- | :--- | :--- |
| `768` | `0x0300` | `10` | *(Unmapped / observed static on scan)* |
| `772` | `0x0304` | `8208` | *(Unmapped / observed static on scan)* |
| `774` | `0x0306` | `24` | *(Unmapped / observed static on scan)* |
| `780` | `0x030C` | `1` | *(Unmapped / observed static on scan)* |
| `782` | `0x030E` | `168` | *(Unmapped / observed static on scan)* |
| `783` | `0x030F` | `1` | *(Unmapped / observed static on scan)* |
| `784` | `0x0310` | `1` | **Reported / Feedback current Operating Mode** (`1` = Cool, `2` = Dry, `3` = Fan, `4` = Heat). Useful when `514` is in Auto mode. |
| `785` | `0x0311` | `8` | **Active operating / fan feedback state:** `1` = Fan off, `2` = Fan Speed 1, `3` = Fan Speed 2, `4` = Fan Speed 3, `5` = Fan Speed 4, `6` = Fan Speed 5, `7` = Turbo, `8` = Silent |
| `788` | `0x0314` | `8` | Some status indicator observed switching from `0` to `8` during active cooling cycle. |
| `790` | `0x0316` | `800` | **Control / Fan RPM target value** (`0` in standby, `~800` in Stage 1 / base run, `870` in Stage 2, `900` in Stage 3, `940` in Stage 4 / Cool start, `1010` in Stage 5, `1120` in Stage 6, `1540` in Turbo; ramps down in steps of `20` when Turbo turns off). |
| `791` | `0x0317` | `799` | **Control / Fan RPM actual feedback value**; ramps up on start (overshoots to `~1179`) and settles tightly around Register `790` (e.g., `798–801`). |
| `792` | `0x0318` | `1215` | **Measured actual room/return temperature** in `0.1 °C` with a `+1000` offset: $T\ [^\circ\text{C}] = (\text{value} - 1000) / 10$ (e.g., `1215` = `21.5 °C`, `1216` = `21.6 °C`). Follows the **"I Feel / Follow Me"** setting: evaluates the remote control sensor when active, and the internal unit sensor otherwise. |
| `794` | `0x031A` | `1209` | **Indoor Coil Temperature** in `0.1 °C` with `+1000` offset: $T\ [^\circ\text{C}] = (\text{value} - 1000) / 10$ (rose to `50.3 °C` during Heat, then cooled rapidly to `26.9 °C` in Fan mode). |
| `796` | `0x031C` | `240` | *(Unmapped / observed static on scan)* |
| `801` | `0x0321` | `-` | Total failure of the internal machine (1 = malfunction, 0 = normal). Found this error register explanation in a documentation for a other TCL AC Unit, not verified yet! |
| `802` | `0x0322` | `-` | Internal unit fault bitmask (1 = malfunction, 0 = normal):<br>• `bit0`: Capacity DIP switch / dial code exception<br>• `bit1`: Reserved<br>• `bit2`: EEPROM communication failure<br>• `bit3–bit5`: Reserved<br>• `bit6`: Indoor coil / middle pipe temperature sensor failure<br>• `bit7`: Reserved<br>• `bit8`: Ambient temperature sensor failure<br>• `bit9`: Communication failure between internal and external unit<br>• `bit10–bit11`: Reserved<br>• `bit12`: Anti-freezing protection<br>• `bit13`: Reserved<br>• `bit14`: Water full fault<br>• `bit15`: Malfunction of the internal machine |


### Block 3: Outdoor / Refrigeration Telemetry (`42496` – `42544` / `0xA600` – `0xA630`)

| Register (dec) | Register (hex) | Value on Scan | Observation |
| :--- | :--- | :--- | :--- |
| `42496` | `0xA600` | `10` | *(Unmapped / start of outdoor / refrigeration block)* |
| `42500` | `0xA604` | `16` | *(Unmapped / observed static on scan)* |
| `42506` | `0xA60A` | `16` | Outdoor / refrigeration block transient pulse (`0` $\rightarrow$ `16` [`0x0010`] $\rightarrow$ `0` for `~3 s` during mode switch). |
| `42507` | `0xA60B` | `64` | Outdoor / refrigeration block status bitmask (`0` $\rightarrow$ `64` [`0x0040`] during standby/regulation phases). |
| `42508` | `0xA60C` | `32768` | Outdoor / refrigeration block status bitmask (`0` $\rightarrow$ `32768` [`0x8000`] after mode switch, clears back to `0` later). |
| `42515` | `0xA613` | `80` | Outdoor / refrigeration block dynamic value; `0` in pure Fan mode, ramps up to `42–80` during Auto/Cool operation and resets to `0` on pause. |
| `42518` | `0xA616` | `1050` | **Outdoor ambient temperature** in `0.1 °C` with `+1000` offset: `T [°C] = (value - 1000) / 10` (scan `1050` = `5.0 °C`; observed stepping in increments of `10` between `1010` [`1.0 °C`] and `1080` [`8.0 °C`]). |
| `42519` | `0xA617` | `1350` | **Inverter exhaust / discharge gas temperature** in `0.1 °C` with `+1000` offset: `T [°C] = (value - 1000) / 10` (scan `1350` = `35.0 °C`; observed `1000` [`0.0 °C`] at idle/start, rising to `1650` [`65.0 °C`] during active heating mode, and stepping in increments of `10–20` between `1000` and `3530` in logs). |
| `42543` | `0xA62F` | `220` | Outdoor / refrigeration block sensor/telemetry value (observed between `207` and `222`, oscillating `±1` around `213–221`). |
| `42544` | `0xA630` | `130` | Outdoor / refrigeration block dynamic value; `0` in pure Fan mode, steps in increments of `10` up to `130` during Auto/Cool operation. |

## 4. Tasmota Modbus TCP Bridge Setup

To expose the TCL MN24DW1 RS-485 bus to **OpenHAB** or **Home Assistant** over Wi-Fi/Ethernet, an ESP32 running **Tasmota** (compiled with `USE_MODBUS_BRIDGE` and `USE_MODBUS_BRIDGE_TCP`) can act as a transparent Modbus TCP-to-RTU gateway.

### Hardware Pin Assignment

In Tasmota **Configure Module**, assign two free GPIOs to the RS-485 transceiver (e.g., MAX485 / auto-direction RS-485 module):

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


