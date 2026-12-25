[← All chapters](../README.md)

# 2A. Shear Force and Bending Moment Diagrams

Python notebooks for the chapter *Shear Force and Bending Moment Diagrams* of the lecture notes of **Mechanics of Solids (ME21203)**, IIT Kharagpur.
Each notebook can be read here on GitHub, or run in Google Colab with the button at its top (nothing to install).

## The examples of the notes

Each notebook has the problem, its figure, and the working. The diagrams are drawn twice: from the expressions region by region (or by cuts), as in the notes, and by the recipe of the notes (jumps at the forces and couples, areas under the SFD). The two must agree.

| Notebook | Example | In the notes |
|---|---|---|
| [Example_01](Example_01.ipynb) | A point load at the middle (and anywhere else) | worked in the text |
| [Example_02](Example_02.ipynb) | A cantilever with a uniform load (cut, and integration by strips) | worked in the text |
| [Example_03](Example_03.ipynb) | A load on a bracket (a jump in the BMD) | worked in the text |
| [Example_04](Example_04.ipynb) | A triangular load (where is M largest?) | worked in the text |
| [Example_05](Example_05.ipynb) | A couple in the middle of a shaft | model solution |
| [Example_06](Example_06.ipynb) | An eccentric pull on a pipe | model solution |
| [Example_07](Example_07.ipynb) | An industrial robot | model solution |
| [Example_08](Example_08.ipynb) | An overhanging beam | model solution |
| [Example_09](Example_09.ipynb) | A support which is spread out (and the trap of using resultants) | model solution |
| [Example_10](Example_10.ipynb) | An end which can slide | model solution |
| [Example_11](Example_11.ipynb) | A crate on an overhang (how much the width of the bearing matters) | outline |
| [Example_12](Example_12.ipynb) | A compound beam | model solution |
| [Example_13](Example_13.ipynb) | Almost the same compound beam (a jump at the pin, or not?) | model solution |
| [Example_14](Example_14.ipynb) | Two brackets | outline |
| [Example_15](Example_15.ipynb) | A curved beam | model solution |
| [Example_16](Example_16.ipynb) | A parabolic load | outline |

Draw the diagrams by hand first. Where the notes give only an outline, write out the full solution yourself, as in an answer script, and then use the notebook to check it.

## Explore

| Notebook | What it shows |
|---|---|
| [Explore_1_moving_load](Explore_1_moving_load.ipynb) | A load that moves across a beam: the envelope of the bending moment, and why with two wheels the worst moment is not at the middle (beyond the notes) |

## Other files

`figures/` holds the figures of the problems as images. The notebooks already contain them, so you need these only to use a figure elsewhere.
