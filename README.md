# Simulation Analysis Report

This repository contains the simulation analysis report for our project. The analysis covers various scenarios, methodologies, and outcomes. It serves as a comprehensive guide for understanding the data and results obtained from the simulations.

In particular, this report includes an efficiency analysis of a wing flap modified with an additional aerodynamic feature. The study evaluates performance based on key parameters such as:

- Flap angle
- Velocity
- Drag force
- Angle of Attack (AOA)
- Alpha and Beta angles
- Coefficient of Lift
- Coefficient of Drag
- Lift Force
- Drag Force

The goal is to assess how these variables influence aerodynamic efficiency and performance under different conditions.
# Methodology

To enhance aerodynamic efficiency, we designed a modified wing flap feature aimed at increasing drag force in controlled conditions. The process involved:

- **Design Phase**: A custom flap geometry was integrated into the aircraft wing using CAD tools, targeting drag modulation.
- **Meshing & Setup**: The geometry was meshed using ANSYS Fluent with high-resolution grids to capture flow behavior accurately.
- **Parameter Variation**: We ran 60 simulations across different combinations of:
  - Angle of Attack (AOA)
  - Alpha and Beta flap deflection angles
  - Velocity inputs
- **Simulation Execution**: Each case was analyzed for lift coefficient (CL), drag coefficient (CD), and overall aerodynamic efficiency.
- **Data Collection**: Results were compiled to identify optimal configurations for maximum efficiency.

---

#  Results

The simulation results revealed clear trends:

| Test Range | AOA | Alpha | Beta | Max Efficiency |
|------------|-----|-------|------|----------------|
| 1–10       | 4°  | 1     | 10   | 13.86          |
| 11–20      | 4°  | 2     | 0    | 15.86          |
| 21–30      | 4°  | 2     | 1    | 15.71          |
| 31–40      | 4°  | 2     | 2    | 15.50          |
| 41–50      | 4°  | 2     | 3    | 15.24          |
| 51–60      | 4°  | 2     | 4    | 15.09          |

- **Peak Efficiency** was observed in Test 11–20, with Alpha = 2 and Beta = 0.
- Efficiency decreased gradually with increasing Beta values, indicating diminishing aerodynamic returns.



# Conclusion

The simulation study confirms that:

- A flap design with Alpha = 2 and Beta = 0 yields the highest aerodynamic efficiency.
- Increasing Beta improves drag but compromises lift-to-drag ratio.
- The optimal configuration balances lift and drag to achieve superior performance.

This analysis provides a strong foundation for future design iterations and experimental validation.
