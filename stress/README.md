[← All chapters](../README.md)

# 6A. Stress

Python notebooks for the chapter *Stress* of the lecture notes of **Mechanics of Solids (ME21203)**, IIT Kharagpur.
Each notebook can be read here on GitHub, or run in Google Colab with the button at its top (nothing to install).

Examples 1, 2 and 5 are JC's own notebooks for these problems (formerly `TS6/TS6-Q1`, `TS6-Q2` and `TS6-Q13`), with small edits. Each notebook finds the principal stresses twice: with $\sigma_{\rm avg} \pm R$, and as the eigenvalues of the stress matrix (`numpy.linalg.eig`). The Mohr's circles are drawn with the functions `Mohr2D` and `Mohr3D` of the notebook [Mohr_Circle](../Mohr_Circle.ipynb).

## The examples of the notes (§14)

Each notebook has the problem, its figure, and the working.

| Notebook | Example | In the notes |
|---|---|---|
| [Example_01](Example_01.ipynb) | The two elements that matter (which angle goes with which principal stress) | model solution |
| [Example_02](Example_02.ipynb) | Two planes at a point | model solution |
| [Example_03](Example_03.ipynb) | Two states of stress at one point (and why principal stresses cannot be added) | model solution |
| [Example_04](Example_04.ipynb) | An element with one free face (three Mohr's circles) | model solution |
| [Example_05](Example_05.ipynb) | Same plane, three values of $\sigma_{zz}$ (and why the other triplets are wrong) | model solution |

## Explore

| Notebook | What it shows |
|---|---|
| [Explore_1_every_plane](Explore_1_every_plane.ipynb) | Turning the element of Example 1 through every angle: the principal planes carry no shear, and the point goes round Mohr's circle at twice the angle. Then 20 000 random planes in three dimensions, from Cauchy's law: all lie between the three Mohr's circles (beyond the notes; Question 10 of Tutorial Sheet 6) |

`figures/` holds the figures of the notes, which the notebooks show.
