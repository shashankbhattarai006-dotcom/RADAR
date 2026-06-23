This **180-Degree Tactical Radar** is a hardware-software mapping system that scans a physical environment and visualizes obstacles in real time, mimicking a classic military sonar tracking station.

Here is exactly how the project works from the hardware to your laptop screen:

### 1. The Physical Scan (Servo & Sonar)

* The Arduino acts as the "brain," telling the **Servo Motor** to sweep back and forth continually between $0^\circ$ and $180^\circ$.
* Mounted on top of the servo is the **Ultrasonic Sensor**. As it rotates, it acts like a bat, firing high-frequency sound pulses into the room. If a pulse hits an object, it bounces back.

### 2. The Data Calculation (Arduino)

* The Arduino measures exactly how many microseconds it took for the echo to return (Time-of-Flight).
* Using the speed of sound, it converts that time into a physical distance in centimeters.
* It bundles this information into a simple packet—`Angle, Distance`—and shoots it out instantly.

### 3. The Local HUD (OLED Display)

* Right on the device, the **OLED Screen** acts as a portable dashboard.
* It displays live, rapidly updating text showing the current scanning angle and whether a threat/target is detected in its path, allowing you to monitor the radar even if it's disconnected from a computer.

### 4. The Tactical Visualization (Processing)

* On your laptop, the **Processing** software listens to the incoming serial data packet.
* It performs trigonometry to translate those angles and distances into X/Y coordinates on your screen.
* It then renders a glowing, retro-military style HUD, painting a **green sweep line** and marking any detected obstacles as **bright red target blips** that slowly fade away as the radar continues its sweep.

---

Ultimately, it takes cheap, simple hobbyist components and links them together via a smart software pipeline to create a functional, high-tech tracking system!
