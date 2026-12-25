[← All chapters](../README.md)

# 8. Axisymmetric Problems

Python notebooks for the chapter *Axisymmetric Problems* (thick-walled vessels, disks, spheres) of the lecture notes of **Mechanics of Solids (ME21203)**, IIT Kharagpur.
Each notebook can be read here on GitHub, or run in Google Colab with the button at its top (nothing to install).

The problems of this chapter are mostly derivations. In these notebooks `sympy` does the algebra, and you do the physics: which version of Hooke's law, and which boundary conditions. Every derivation follows the same steps: $u = A_1r + A_2/r$ (or $A_2/r^2$ for the sphere), the strains, Hooke's law, the boundary conditions, and `solve`.

## Tutorial Sheet 9

| Notebook | Question | In the notes |
|---|---|---|
| [stress_eqb_cyl](../stress_eqb_cyl.ipynb) | Q1: the equilibrium equations in cylindrical coordinates | §1.3 |
| [TS9_Q2](TS9_Q2.ipynb) | Pressure only from the inside | §4.1 |
| [TS9_Q3](TS9_Q3.ipynb) | Pressure only from the outside | §4.2 |
| [TS9_Q4](TS9_Q4.ipynb) | When is a wall thin? | §4.3 |
| [TS9_Q5](TS9_Q5.ipynb) | Can we make the wall as strong as we like? | §4.4 |
| [TS9_Q6](TS9_Q6.ipynb) | The thin disk: plane stress (same stresses, different displacements) | §5.2 |
| [TS9_Q7](TS9_Q7.ipynb) | A disk on a rigid rod (a condition on the displacement) | §5.3 |
| [TS9_Q8](TS9_Q8.ipynb) | The thick-walled sphere, and the check against the thin-walled one | §6 |
| [TS9_Q9](TS9_Q9.ipynb) | A vessel with two layers (four conditions, and the shortcut of the notes) | §7.2 |

Q10 is a question for thinking: no notebook.

## Explore

| Notebook | What it shows |
|---|---|
| [Explore_1_thin_or_thick](Explore_1_thin_or_thick.ipynb) | The error of the thin-walled formula as the wall gets thicker, for the cylinder and the sphere, with the inner, mean or outer radius |
| [Explore_2_two_materials](Explore_2_two_materials.ipynb) | How two bonded layers share the hoop stress, for any ratio of stiffnesses (beyond the notes) |
| [Explore_3_by_numbers](Explore_3_by_numbers.ipynb) | Solving the equations numerically: a check against the closed form, then a wall whose stiffness changes across it (beyond the notes) |

## Other files

`figures/` holds the figures of the problems as images. The notebooks already contain them, so you need these only to use a figure elsewhere.
