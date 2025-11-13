💡 ESP32 Smart Contactor — GenAI-Controlled High-Power Automation

This project showcases my ESP32-based Smart Contactor “brain”, designed in KiCad.
It enables Wi-Fi-based intelligent control of high-power AC loads (up to 30A) through an isolated relay interface, integrating seamlessly with GenAI assistants like Google Home and Alexa via Home Assistant and ESPHome firmware.

The board acts as a low-voltage USB-powered controller, safely interfacing with external contactors and bridging cloud-based voice control with real-world high-power switching.

🧠 Technical Overview
🧩 System Architecture & Power Design

Core & Connectivity

Powered by ESP32-WROOM-32, providing Wi-Fi and Bluetooth connectivity.

Integrated CH340C USB–UART bridge enables direct firmware upload via USB-C.

Automatic boot sequence handling (EN/GPIO0 control) — no need for manual flashing buttons.

Power Management

Utilizes AMS1117-3.3 LDO to step down 5V VBUS to 3.3V.

Decoupled with 10µF and 0.1µF capacitors to stabilize the 3.3V rail for RF performance.

Isolated Output Stage

5V Relay (SRD-05VDC-SL-C) driven by S8050 NPN transistor.

1N4007 flyback diode ensures safe relay switching and protects against inductive spikes.

Designed for logic-level control of external 30A AC contactors.

User Interface

Includes header support for an I²C SSD1306 OLED display for real-time status and feedback.

⚙️ Layout & DFM Compliance (4-Layer PCB Design)

To ensure robust power distribution and signal integrity, this board uses a 4-layer stackup optimized for manufacturability and performance.

Layer Assignment:

In1.Cu → Ground Plane

In2.Cu → 3.3V Power Plane

F.Cu / B.Cu → Signal Routing with Ground-filled copper zones for shielding.

Track Widths:

Predefined widths of 0.3 mm and 0.5 mm were used for signal and power routing.

Design Rule Checks (DRC):

Critical constraints (clearance, track_width, copper_edge_clearance) set to error severity.

Minimum Clearances:

Copper edge clearance: 0.5 mm

Hole-to-hole clearance: 0.25 mm

Reliability Enhancements:

Teardrops applied to SMD pads, vias, and through-holes to improve drill alignment and board strength.

🔌 Applications

Smart control hub for high-power devices — EV chargers, water pumps, heaters, etc.

Adds Wi-Fi + GenAI control to existing high-current “dumb” appliances via external contactors.

Serves as a development platform for ESPHome-based IoT and home automation systems.

🧭 Technical Conclusion

The ESP32 Smart Contactor offers a reliable and safe method for cloud-integrated control of high-power loads.

The CH340C USB interface simplifies development and flashing.

The 4-layer power-ground plane design ensures stable, low-noise operation.

The isolated relay driver enhances safety and system reliability.
The layout has been fully validated against defined DRC parameters to ensure production readiness and long-term durability.