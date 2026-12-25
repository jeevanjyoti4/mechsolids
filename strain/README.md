[← All chapters](../README.md)

# 7. Strain

Python notebooks for the chapter *Strain* of the lecture notes of **Mechanics of Solids (ME21203)**, IIT Kharagpur.
Each notebook can be read here on GitHub, or run in Google Colab with the button at its top (nothing to install).

Examples 1 to 3 use one short function, `principal_strains`, for all such problems: it takes $\varepsilon_{xx}$, $\varepsilon_{yy}$ and $\gamma_{xy}$, and decides which direction goes with which principal strain by substitution. Examples 2 and 3 find the state of strain from the rosette readings by solving the three rosette equations as a linear system (`rosette`), which works for gauges at any angles. Examples 5 and 6 are derivations, checked with `sympy`.

## The examples of the notes (§10)

Each notebook has the problem, its figure (where there is one), and the working.

| Notebook | Example | In the notes |
|---|---|---|
| [Example_01](Example_01.ipynb) | Strains at a point on a gear tooth (and the factor of two between $\gamma_{xy}$ and $\varepsilon_{xy}$) | model solution |
| [Example_02](Example_02.ipynb) | A 45° rosette | model solution |
| [Example_03](Example_03.ipynb) | A 60° rosette | model solution |
| [Example_04](Example_04.ipynb) | From a strain to a load | model solution |
| [Example_05](Example_05.ipynb) | The hidden principal stress in plane strain | model solution |
| [Example_06](Example_06.ipynb) | Connecting the two sets of formulas (every step checked symbolically) | model solution |

## Tutorial Sheet 7

| Notebook | What it does |
|---|---|
| [TS7_Q13](TS7_Q13.ipynb) | JC's notebook for Question 13: the strain–displacement relations in polar coordinates, from the Cartesian ones and the transformation rules (formerly `TS7-Q13_polar_strain-displ.ipynb` at the top of the repository) |

## Explore

| Notebook | What it shows |
|---|---|
| [Explore_1_how_small_is_small](Explore_1_how_small_is_small.ipynb) | How good the small strain tensor is: a deformed square, the error against the exact stretch as the displacement gradient grows, and a rigid rotation (beyond the notes) |

`figures/` holds the figures of the notes, which the notebooks show.
