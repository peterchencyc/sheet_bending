# Metal Sheet Deforming Simulation

[]([https://files08.oaiusercontent.com/file-1d1wuSnmtbbw6mwYjz3jKg?se=2025-08-09T14%3A53%3A50Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D299%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3Da92a5fe9-abd4-49df-93f7-942573abc09d.png&sig=vq3zmGaU6rH2WQU7BJO/1uSIr8KkXbJNr28jfcXDx30%3D](https://www.google.com/imgres?q=sheet%20bending&imgurl=https%3A%2F%2Fwww.komaspec.com%2Fmedia%2Fprwhkkp4%2Fsheet-metal-bending.jpg&imgrefurl=https%3A%2F%2Fwww.komaspec.com%2Fabout-us%2Fblog%2Fguide-to-sheet-metal-bending%2F&docid=VESOXC1Ox_oxrM&tbnid=ojHmceT04YxAOM&vet=12ahUKEwjYzIGx_v2OAxV0BjQIHYwJJuIQM3oECBAQAA..i&w=1200&h=802&hcb=2&ved=2ahUKEwjYzIGx_v2OAxV0BjQIHYwJJuIQM3oECBAQAA))<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/d42c44fd-202a-4649-b026-aa9ebd3c6e27" />


## Goal
Simulate metal sheet deforming using NVIDIA Warp.

Starting point:  
[FEM cloth model colliding with a rigid body mesh](https://github.com/NVIDIA/warp/blob/bc7d427f70e281b41007518a0775fd84cba4f404/warp/examples/sim/example_cloth.py)

---

## TODO

- **Increase bending stiffness (`ke`, `kd`)** to realistically model metal behavior.  
- **Two rigid objects bend the sheet:**
  - **Bottom apparatus:** Approximate with two boxes (no detailed mesh needed).
  - **Top intruder:** Model with either a box or a sphere.
- **Plastic deformation** *(optional, bonus points)*:  
  - In reality, the sheet undergoes plastic deformation.  
  - Simulate by changing the rest angle over time.

---

## Notes

- Warp supports multiple time integrators. The provided example uses `euler`, but you may choose another.  
- Any tools are allowed, including generative AI.
