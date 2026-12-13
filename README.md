# GuardianFSM — Runtime Hardware Trojan Detection System

**GuardianFSM** is a low-cost, real-time hardware security monitor built to detect physical circuit tampering and Hardware Trojans during live operation. It pairs a discrete **74LS-series Ring Oscillator Physical Unclonable Function (RO-PUF)** with a **50 MHz Altera MAX II EPM240T100C5N CPLD** running a 6-state Verilog Finite State Machine (`guardian_fsm.v`) and an **Arduino Uno R3** serial telemetry bridge.

![GuardianFSM Hardware Prototype](<img width="1744" height="770" alt="Screenshot From 2026-11-18 21-27-13" src="https://github.com/user-attachments/assets/fe9f1a0d-eb67-4db2-ab57-533f6d04e29b" />
)

---

## Why GuardianFSM?

Software antivirus tools operate above the hardware layer and cannot detect physical wire taps, micro-probes, or unauthorized gate modifications. Traditional factory tests also miss stealthy Hardware Trojans with rare triggers.

However, even a dormant Trojan—or a physical probe touching a circuit—adds **5–30 pF of parasitic capacitance**, increasing local gate propagation delay ($t_{pd}$) and shifting the oscillation frequency ($f_{RO} = \frac{1}{2 \cdot N \cdot t_{pd}}$) of a Ring Oscillator. GuardianFSM continuously measures this frequency in hardware every **100 ms** and latches an alarm the instant tampering occurs.

---

## Key Specifications

| Parameter | Specification |
| :--- | :--- |
| **Target CPLD** | Altera MAX II `EPM240T100C5N` (240 LEs, 50 MHz onboard crystal, 3.3 V LVTTL) |
| **RO-PUF Sensor** | `74LS04` Hex Inverter + `74LS86` Quad XOR Gate (+5 V TTL) |
| **Digitization & Latch** | `2× 74LS161` 8-bit cascaded counter + `4× 74LS74` 8-bit snapshot latch |
| **Measurement Window** | Exact **10.0 µs** (`500` ticks @ 50 MHz) + `1.0 µs` pre-latch settle |
| **Full Acquisition Cycle** | **14.02 µs** (`2 µs` clear + `10 µs` measure + `1 µs` settle + `1 µs` latch + `20 ns` check) |
| **Polling Rate & Latency** | Every **100 ms** (`5,000,000` ticks) — detection latency **≤ 100.02 ms** |
| **Noise Tolerance** | `TOLERANCE = 35` counts (filters breadboard thermal/supply drift) |
| **Telemetry Link** | Custom 4-byte `9600-baud` 8N1 UART (`BAUD_DIV = 5207`) → Arduino Uno → `115200-baud` PC |
| **Observability** | 8 bit-aligned live LEDs + latched Red Alert LED + live PC Serial Monitor |

---

## System Architecture

![System Block Diagram](media/block_diagram.png)

### 6-State Verilog FSM (`guardian_fsm.v`)
1. **`IDLE` (`3'd0`)** — Waits for `enroll_btn`; once enrolled, triggers a new check every `100 ms`. Before enrollment, outputs all zeros (`00000000`).
2. **`CLR_CNT` (`3'd1`)** — Pulls `counter_rst_n` LOW for `2.0 µs` (`100` ticks) to wipe both `74LS161` counters.
3. **`MEASURE` (`3'd2`)** — Drives `trigger_en` HIGH for `10.0 µs` (`500` ticks), then LOW for `1.0 µs` (`50` ticks) so counter outputs settle.
4. **`LATCH` (`3'd3`)** — Pulses `latch_en` HIGH for `1.0 µs` (`50` ticks) to freeze the 8-bit count inside the `74LS74` flip-flops.
5. **`CHECK` (`3'd4`)** — Triggers UART transmission; saves `golden_fingerprint` during enrollment, or checks `|puf_val - golden_fingerprint| > 35`.
6. **`ALERT` (`3'd5`)** — Permanently latches `alert_led` ON and streams `TROJAN ALERT!` every `100 ms` until `reset_btn` is pressed.

### 4-Byte Binary UART Frame (`9600 baud`, `4.17 ms` / packet)
`[ 0xAA (Sync) | Golden Key (0–255) | Live PUF (0–255) | Status Byte ]`
* `0x50` → `IDLE [Press Enroll]`
* `0x52` → `MONITORING [SAFE]`
* `0x53` → `TROJAN ALERT! [LED ON]`

---

## Verified CPLD Pinout (`EPM240T100C5N`)

| Signal | CPLD Pin | Direction | Connection |
| :--- | :--- | :--- | :--- |
| `clk` | `PIN_12` | Input | Onboard 50 MHz crystal oscillator |
| `trigger_en` | `PIN_26` | Output | `74LS86` Pin 2 (RO Active-HIGH Enable) |
| `latch_en` | `PIN_27` | Output | All four `74LS74` Pins 3 & 11 (Latch Clock) |
| `counter_rst_n` | `PIN_28` | Output | Both `74LS161` Pin 1 (Active-LOW Clear) |
| `puf_data[0..7]` | `PIN_30, 33–39` | Input | `74LS74` true `Q` outputs (Pins 5 & 9) |
| `uart_tx` | `PIN_40` | Output | Arduino Uno Digital Pin 2 (`SoftwareSerial` RX) |
| `puf_led[0..7]` | `PIN_41–44, 47–50` | Output | 8 Live LEDs via `220–330 Ω` resistors (skips P45–46) |
| `enroll_btn` | `PIN_75` | Input | Active-LOW tactile push-button to GND |
| `reset_btn` | `PIN_76` | Input | Active-LOW tactile push-button to GND |
| `alert_led` | `PIN_77` | Output | Red Alert LED via `220–330 Ω` resistor to GND |
| `GND` | Header GND | Power | Common Ground across Breadboard, CPLD & Arduino |

---

## Build & JTAG Flashing (Ubuntu Linux)

1. **Compile in Quartus Prime Lite 25.1:**
   * Open the project with `rtl/guardian_fsm.v`, `rtl/guardian_fsm.sdc`, and `rtl/guardian_fsm.qsf`.
   * Run full compilation to generate `.pof`, then convert to `.svf` using **Quartus Programmer**.
2. **Flash via OpenOCD & Altera USB-Blaster:**
   *(Disconnect breadboard jumper wires before flashing so they do not load the JTAG lines.)*
   ```bash
   sudo killall jtagd 2>/dev/null
   sudo openocd -f interface/altera-usb-blaster.cfg \
     -c "jtag newtap epm240 tap -irlen 10 -expected-id 0x020a10dd" \
     -c "init" \
     -c "svf bitstream/guardian_fsm.svf progress" \
     -c "shutdown"
