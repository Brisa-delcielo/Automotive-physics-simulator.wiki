# Physics Theory and Formulas

The Automotive Physics Simulator relies on classical mechanics and standard automotive engineering equations to compute vehicle dynamics in real time. Below is the detailed breakdown of the formulas implemented in the simulator.

---

## 1. Power-to-Weight Ratio ($R$)

$$R = \frac{m}{P}$$

* **Description:** Measures how many kilograms of mass each horsepower (HP) of the engine has to pull.
* **Variables:**
  - $m$: Vehicle mass / weight in kilograms ($\text{kg}$).
  - $P$: Engine power in horsepower ($\text{HP}$).
* **Engineering Impact:** A lower ratio means the vehicle has more thrust relative to its weight, resulting in faster and more agile acceleration. Supercars and race cars typically aim for very low power-to-weight ratios.

---

## 2. Braking Distance ($d$)

$$d = \frac{v^2}{2 \cdot \mu \cdot g}$$

* **Description:** Estimates the stopping distance in meters from a given speed, relying purely on the friction between the tires and the road surface.
* **Variables:**
  - $v$: Velocity in meters per second ($\text{m/s}$).
  - $\mu$: Coefficient of friction (e.g., $\approx 0.80$ for dry asphalt).
  - $g$: Acceleration due to gravity ($9.81 \, \text{m/s}^2$).
* **Key Takeaway:** Because velocity is squared ($v^2$), **doubling your speed quadruples your braking distance**. 

---

## 3. Aerodynamic Drag ($F_d$)

$$F_d = 0.5 \cdot \rho \cdot C_x \cdot A \cdot v^2$$

* **Description:** Calculates the aerodynamic resistance force in Newtons ($\text{N}$) opposing the vehicle's forward motion.
* **Variables:**
  - $0.5$: Physical constant from the drag equation.
  - $\rho$: Air density (defaulted to $\approx 1.225 \, \text{kg/m}^3$ at sea level).
  - $C_x$: Drag coefficient (set to $0.32$ as a standard car baseline).
  - $A$: Frontal area of the vehicle (set to $2.2 \, \text{m}^2$).
  - $v^2$: Velocity squared.
* **Key Takeaway:** Just like braking, drag increases exponentially with speed due to the velocity-squared factor, making high-speed acceleration much harder to sustain.

---

## 4. Traction Force & Adhesion Limit ($F_t$)

$$F_t = \frac{P_{watts}}{v_{ms}} \quad \text{and} \quad F_{max} = \mu \cdot m \cdot g$$

* **Description:** Computes the theoretical engine thrust based on power and speed, while enforcing a strict grip limit based on tire adhesion.
* **How it works in the simulation:**
  1. The engine power is converted to Watts ($P_{watts} = P_{hp} \times 745.7$) and divided by the vehicle's speed in $\text{m/s}$ to find the raw thrust.
  2. The maximum available grip ($F_{max}$) is calculated using the friction coefficient, mass, and gravity.
  3. A `Math.min()` function ensures that if the engine's theoretical thrust exceeds the tire's grip, the force is capped at $F_{max}$, simulating wheelspin.

---

## 5. Net Acceleration ($a$)

$$a = \frac{F_{traction} - F_{aero}}{m}$$

* **Description:** Applying Newton's Second Law ($F = m \cdot a$), the simulator calculates the net acceleration by subtracting the aerodynamic drag from the traction force and dividing the resulting net force by the vehicle's mass.