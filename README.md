# 32-Bit Binary Adder & Subtractor

Standalone 32-bit binary adder and two's complement subtractor hardware prototype built with 74LS TTL logic ICs on dual prototype PCBs inside a custom Autodesk Fusion 3D-printed case.

![TTL Logic](https://img.shields.io/badge/Logic-74LS%20TTL-1B365D)
![Simulation](https://img.shields.io/badge/Simulation-Logisim-334E68)
![Hardware](https://img.shields.io/badge/PCB-Dual%209x15cm-243B53)
![CAD](https://img.shields.io/badge/Enclosure-Autodesk%20Fusion-102A43)

---

## Project Snapshot

| Overview | Process | Results |
| :--- | :--- | :--- |
| ![Overview Preview](assets/overview.png) | ![Process Preview](assets/process.png) | ![Results Preview](assets/results.png) |
| **32-bit binary adder & subtractor** built on dual 9×15 cm prototype PCBs. | Verified a **4-bit stage in Logisim first**, then cascaded 8 stages for 32-bit ripple-carry & `SUB` logic. | Working 32-bit hardware adder/subtractor inside a custom 3D-printed case. |
| Uses **8x 74LS283** (4-bit adders) and **8x 74LS86** (quad XOR gates). | Wired switches (`+5V`/`GND`/input) and soldered dual-board connections cleanly. | Clean 33-LED output (32-bit result + final `Cout` indicator). |
| **65 slide switches** (A, B, `SUB`) and **33 green LEDs** (32 sum + final `Cout`). | Regulated 9V battery to 5V via KCD1 switch and MP1584EN buck converter. | Short-free, organized wiring across dual boards despite high soldering density. |
| Powered by a **9V battery** stepped down to 5V inside a custom Fusion case. | Modeled and 3D-printed the **Autodesk Fusion casing** (angled PCB tray + two-compartment foot with removable battery cover). | Self-contained, portable unit with clean power routing and easy battery access. |

---

## System Architecture & Logic Design

* **4-Bit Modular Design to 32-Bit Cascade:** Designed and verified a single 4-bit adder/subtractor stage in Logisim using one `74LS283` 4-bit binary full adder and one `74LS86` quad 2-input XOR gate, then duplicated and cascaded 8 identical stages for 32-bit operation.
* **Ripple-Carry & Two's Complement Control:** Each stage's carry-out (`Cout`) feeds into the next stage's carry-in (`Cin`). A shared `SUB` bus drives all `74LS86` XOR gates to conditionally invert Operand B (`B XOR SUB`) and connects directly to `Cin` of only the first (LSB / far-right) `74LS283` stage to add `+1` for two's complement subtraction.
* **33-LED Output & Final Carry-Out (`Cout`):** 32 green LEDs display bits `S0–S31`, while the 33rd LED connects to `Cout` of the final (8th / MSB) `74LS283` IC—indicating unsigned carry-out / unsigned overflow in addition (`SUB = 0`) and no-borrow status in subtraction (`SUB = 1`), distinct from signed overflow (`Cin31 XOR Cout31`).

---

## Hardware Assembly

| Component | Qty | Role / Specification |
| :--- | :---: | :--- |
| **SN74LS283 / 74283 IC** | 8x | 4-bit binary full adder with carry look-ahead (in 16-pin DIP sockets) |
| **74LS86 / 7486 IC** | 8x | Quad 2-input XOR gate for conditional B inversion (in 14-pin DIP sockets) |
| **16-Pin & 14-Pin DIP Sockets** | 8x each | IC sockets for all 16 TTL logic ICs |
| **SS12D00 Slide Switches** | 65x | 3-pin SPDT vertical slide switches (32 for A, 32 for B, 1 for `SUB`) |
| **5mm Green LEDs** | 33x | 32 output sum bits + 1 final carry-out (`Cout`) indicator |
| **470Ω Resistors** | 33x | 1/4W metal film current-limiting resistors (one per LED) |
| **MP1584EN Buck Converter** | 1x | 3A DC-DC step-down module regulated to 5V fixed output |
| **PUJIMAX 6F22 9V Battery** | 1x | 9V rechargeable lithium battery |
| **KCD1 Rocker Switch** | 1x | Main power switch |
| **Double-Sided Prototype PCB** | 2x | 9×15 cm fiberglass universal prototype boards joined together |
| **Jumper Wires** | Assorted | Point-to-point signal routing and power/ground rails |

### Assembly & Custom Enclosure Process

* **PCB Layout & Switch Wiring:** Mounted the 16 DIP sockets, 65 switches, 33 LEDs, and 33 resistors across both joined 9×15 cm prototype boards before point-to-point wiring and soldering. Each 3-pin SPDT slide switch has its top pin tied to `+5V`, bottom pin to `GND`, and middle pin routed to the logic input to avoid floating TTL inputs.
* **Regulated 5V Power Stage:** Wired the 9V rechargeable battery through the KCD1 rocker switch into the MP1584EN buck converter to supply a steady 5V rail across the logic ICs and output LEDs.
* **Autodesk Fusion 3D-Printed Casing:** Built a custom two-part enclosure consisting of an angled upper PCB case (with a wire pass-through hole for power leads) and a two-compartment base foot—housing the KCD1 switch and MP1584EN on the left, and the 9V battery under a removable battery cover on the right.

---

## Features

* **32-Bit Addition & Two's Complement Subtraction:** Performs full 32-bit binary addition and subtraction using 8 cascaded `74LS283` adders and 8 `74LS86` quad XOR gates controlled by a dedicated `SUB` mode switch.
* **65 Manual Slide Switch Inputs:** Provides individual tactile switch control for two 32-bit operands (`A` and `B`) plus a shared `SUB` control input with defined `+5V` and `GND` states.
* **33-LED Visual Readout:** Displays all 32 sum/difference bits (`S0–S31`) alongside a dedicated 33rd LED for final `Cout` (unsigned carry-out/overflow in addition, no-borrow flag in subtraction).
* **Self-Contained 5V Power & 3D-Printed Enclosure:** Runs off a rechargeable 9V battery regulated to 5V via an MP1584EN buck converter inside an angled Autodesk Fusion case with a two-compartment base foot and removable battery cover.

---

## Challenges

* **High-Density Point-to-Point Wiring:** Routing hundreds of individual interconnects across 65 switches, 16 ICs, 33 LEDs, and inter-board ripple-carry lines on joined 9×15 cm perfboards required strict wire organization and color-coding to keep track of every signal path.
* **Short-Circuit Prevention on Dense Solder Rails:** Building continuous `+5V` and `GND` solder bridges alongside tightly packed IC socket and switch pins demanded careful soldering discipline and thorough inspection to avoid accidental bridges or shorts on the underside of the PCB.

---

## Key Takeaways

* **Step-by-Step Validation:** Taking the project step-by-step and validating each stage before moving forward kept the core logic reliable and made hardware assembly and troubleshooting much smoother.
* **Understanding Ripple Carry:** Gained practical, hands-on insight into how carry bits propagate across cascaded 4-bit adder stages (`Cout` to `Cin`) and how two's complement subtraction works at the gate level.
* **3D Modeling Experience:** Gained more 3D modeling experience in Autodesk Fusion by designing a multi-part, angled casing with dedicated power compartments and a removable battery cover.