# Smart Street Light Controller using Verilog HDL on Basys 3 FPGA

A digital hardware project implementing an automatic **Smart Street Light Controller** in **Verilog HDL** on the **Digilent Basys 3 (Artix-7)** FPGA board using **Xilinx Vivado**. The system adapts LED brightness dynamically based on ambient light and motion inputs to save energy.

---

## Key Features
- **3-State Finite State Machine (FSM):**
  - `DAY` — Light OFF (0% duty cycle)
  - `NIGHT-DIM` — Standby mode (30% PWM duty cycle)
  - `NIGHT-ACTIVE` — Full brightness on motion detection (100% PWM duty cycle)
- **8-bit PWM Generator:** Smooth brightness control between standby and active modes.
- **Sensor Simulation:** Onboard switches `SW0` and `SW1` simulate LDR (light) and PIR (motion) sensors.
- **Timing & Display:** 27-bit clock divider, 30-second motion timeout counter, and real-time 7-segment display showing the active FSM state.
- **Energy Savings:** Estimated **70% reduction** in energy consumption compared to always-on lighting.

---

## Tools & Hardware
- **Language:** Verilog HDL
- **FPGA Board:** Digilent Basys 3 (Xilinx Artix-7)
- **Software:** Xilinx Vivado & Vivado Simulator
- **Deployment:** USB-JTAG

---

## Verification & Debugging
- Verified full RTL behavior in **Xilinx Vivado Simulator** before hardware deployment.
- Debugged and fixed a **7-segment display anode/cathode signal mapping bug** by cross-checking the segment truth table in simulation.

---

## Author
**Pravin K**  
[LinkedIn](https://www.linkedin.com/in/pravin-k-a142632a6) • [GitHub](https://github.com/praveen-2715) • [Portfolio](https://praveen-2715.github.io)
