<div align="center">

# 🔢 32-Bit Binary Adder & Subtractor

A hands-on 32-bit binary calculator built from classic logic gates turn the switches on or off to add and subtract binary numbers

</div>

---


| |  |  |
| :--- | :--- | :--- |
| <p align="center"><img src="./Photos/overview.png" width="350" alt="32bit"></p> | <p align="center"><img src="./Photos/process.png" width="270" alt="schematic and Case"></p> | <p align="center"><img src="./Photos/results.png" width="220" alt="Full Build"></p> |
| <p align="center"> Overview (What?) </p> | <p align="center"> Process (How?) </p> |  <p align="center"> Result </p>|
| • **32-bit binary adder & subtractor** built on dual 9×15 cm prototype PCBs. | • Verified a **4-bit stage in Logisim first**, then cascaded 8 stages for 32-bit ripple-carry & `SUB` logic. | • Working 32-bit hardware adder/subtractor inside a custom 3D-printed case. |
| • Uses **8x 74LS283** (4-bit adders) and **8x 74LS86** (quad XOR gates). | • Wired switches (`+5V`/`GND`/input) and soldered dual-board connections cleanly. | • Clean 33-LED output (32-bit result + final `Cout` indicator). |
| • **65 slide switches** (A, B, `SUB`) and **33 green LEDs** (32 sum + final `Cout`). | • Regulated 9V battery to 5V via KCD1 switch and MP1584EN buck converter. | • Short-free, organized wiring across dual boards despite high soldering density. |
|  | • Modeled in **Autodesk Fusion** and 3D-printed the **casing**. | • Self-contained, portable unit with clean power routing and easy battery access. |

---

## 🧠 System Architecture & Logic Design

* **4-Bit Modular Design to 32-Bit Cascade:** Designed and verified a single 4-bit adder/subtractor stage in Logisim using one `74LS283` 4-bit binary full adder and one `74LS86` quad 2-input XOR gate, then duplicated  8 identical stages for 32-bit operation.
* **Ripple-Carry & Subtraction Control:** Each stage's carry-out (`Cout`) feeds into the next stage's carry-in (`Cin`). A shared `SUB` bus drives all `74LS86` XOR gates to conditionally invert Operand B (`B XOR SUB`) and connects directly to `Cin` of only the first (LSB / far-right) `74LS283` stage to add `+1` for two's complement subtraction.
* **33-LED Output & Final Carry-Out:** 32 green LEDs display bits `S0–S31`, while the 33rd LED connects to `Cout` of the final `74LS283` IC—indicating overflow in addition and no-borrow status in subtraction.

---

## 🛠️ Hardware Assembly

* **PCB Layout & Switch Wiring:** Mounted the 16 DIP sockets, 65 switches, 33 LEDs, and 33 resistors across both joined 9×15 cm prototype boards before point-to-point wiring and soldering. Each 3-pin SPDT slide switch has its top pin tied to `+5V`, bottom pin to `GND`, and middle pin routed to the logic input to avoid floating TTL inputs.
* **Regulated 5V Power Stage:** Wired the 9V rechargeable battery through the Toggle switch into the MP1584EN buck converter to supply a steady 5V rail across the logic ICs and output LEDs.
* **Autodesk Fusion 3D-Printed Casing:** Built a custom two-part enclosure consisting of an angled upper PCB case and a two compartment base foot housing the Toggle switch and MP1584EN on the left, and the 9V battery under a removable battery cover on the right.

---

## ✨ Features

* **32-Bit Addition & Two's Complement Subtraction:** Performs full 32-bit binary addition and subtraction using 8 cascaded `74LS283` adders and 8 `74LS86` quad XOR gates controlled by a dedicated `SUB` mode switch.
* **65 Manual Slide Switch Inputs:** Provides individual tactile switch control for two 32-bit operands (`A` and `B`) plus a shared `SUB` control input with defined `+5V` and `GND` states.
* **33-LED Visual Readout:** Displays all 32 sum/difference bits (`S0–S31`) alongside a dedicated 33rd LED for final `Cout`.
* **Self-Contained 5V Power & 3D-Printed Enclosure:** Runs off a rechargeable 9V battery regulated to 5V via an MP1584EN buck converter inside an angled case with a two-compartment base foot and removable battery cover.

---

## ⚠️ Challenges

* **High-Density Point-to-Point Wiring:** Routing hundreds of individual interconnects across 65 switches, 16 ICs, 33 LEDs, and inter-board ripple-carry lines on joined 9×15 cm perfboards required strict wire organization and color-coding to keep track of every signal path.
* **Short-Circuit Prevention on Dense Solder Rails:** Building continuous `+5V` and `GND` solder bridges alongside tightly packed IC socket and switch pins demanded careful soldering discipline and thorough inspection to avoid accidental bridges or shorts on the underside of the PCB.

---

## 🎓 Key Takeaways

* **Step-by-Step Validation:** Taking the project step-by-step and validating each stage before moving forward kept the core logic reliable and made hardware assembly and troubleshooting much smoother.
* **Understanding Ripple Carry:** Gained practical, hands-on insight into how carry bits propagate across cascaded 4-bit adder stages (`Cout` to `Cin`) and how two's complement subtraction works at the gate level.
* **3D Modeling Experience:** Gained more 3D modeling experience in Autodesk Fusion by designing a multi-part, angled casing with dedicated power compartments and a removable battery cover.
