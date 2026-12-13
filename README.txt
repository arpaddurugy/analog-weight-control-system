ANALOG WEIGHT CONTROL SYSTEM FOR A STORAGE SHELF
LTspice simulation project - Árpád Durugy, Technical University of Cluj-Napoca, 2025/2026

##Repository structure

README.md
.gitignore
docs/      → the 2 PDFs
images/    → the 3 PNGs
simulation/ → the 3 .asc files
 
 
WHAT IT DOES
------------
This circuit watches how much weight is on a shelf and lights one of three LEDs:
 
  - Underload  (less than 40 kg)      -> purple LED
  - Normal     (40 kg to 120 kg)      -> red LED
  - Overload   (more than 120 kg)     -> purple LED
 
The whole circuit is analog. It uses op amps, resistors and transistors, with no
microcontroller and no code.
 
 
HOW IT WORKS (STEP BY STEP)
---------------------------
1. Weight sensor
   The sensor is a resistor whose value grows with the weight on it: 7 kOhm at
   25 kg up to 22 kOhm at 140 kg.
 
2. Wheatstone bridge
   The sensor sits in a bridge with three 7 kOhm resistors. When the shelf is
   empty the bridge is balanced and outputs 0 V. As weight is added, a small
   voltage difference appears.
 
3. Differential amplifier
   An op amp amplifies that small difference by about 3.4x, so the output
   (V_sensor) goes from 0 V (empty) to about 14 V (full load).
 
4. Window comparator
   Two op amps compare V_sensor with two fixed reference voltages:
     - 3.31 V  = the 40 kg limit
     - 12.7 V  = the 120 kg limit
   Each one switches its output when its limit is crossed. A small amount of
   positive feedback (hysteresis) stops the LEDs from flickering near a limit.
 
5. Transistor logic
   2N2222 transistors work as NOT and AND gates. The red "normal" LED turns on
   only when neither the underload nor the overload signal is active.
 
6. LEDs
   Resistors in series with each LED keep the current at about 17-22 mA.
 
 
HOW IT WAS TESTED
-----------------
Three simulations in LTspice:
 
  - Parametric sweep: the sensor was swept through its full range. At every
    point exactly one LED is on.
  - Monte Carlo: 30 runs with random +/-1% resistor tolerances. The circuit
    worked correctly in every run, and the switching points moved by only
    about +/-4 kg.
  - Performance sweep: plots V_sensor against both reference voltages, showing
    where the circuit switches between states.

HOW TO RUN
----------
1. Install [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) (free).
2. Clone the repo: `git clone https://github.com/<your-username>/analog-weight-control-system.git`
3. Open any `.asc` file in `simulation/` and press **Run**.
4. Probe `V_sensor`, `V_REF_HIGH`, `V_REF_LOW` or the LED currents to reproduce the plots.

SKILLS DEMONSTRATED
-------------------

- Analog front-end design (Wheatstone bridge, differential amplifier)
- Comparator design with hysteresis
- BJT switching and discrete logic gates
- Hand calculation of gain, thresholds and bias resistors
- SPICE verification: parameter sweeps, Monte Carlo tolerance analysis, `.meas` directives
- Technical writing and documentation

AUTHOR
------
Durugy Árpád – Telecommunications student, Technical University of Cluj-Napoca
[LinkedIn] https://www.linkedin.com/in/durugy-%C3%A1rp%C3%A1d-633156245/
[Email] arpaddurugy@gmail.com

*University project, Analog Circuit Design, 2025/2026.*