CHE-226 Programming and Data Science Project
===============================

This repository contains the Python project for our CHE-226 Programming and Data Science course (Section ChE 18B). We built a compiled colab notebook that handles tank hydraulics, Darcy friction factor calculations, head loss, pump operating points, and pipe sizing based on material quality and cost.


Group Members and Work Split
----------------------------
- Ahsan Asad (555203): Part 1 - Core setup, problem parameters, and initial flow calculations.
- Abdullah (559879): Part 2 - Friction factor modeling and iterative solver functions.
- Ahsen Ali (549251): Part 3 - Head loss, pump head, and system curve calculations.
- Wasif Waqar (541663): Part 4 - Pipe sizing optimization, material cost estimation, and final outputs.
- Muhammad Talha Khan (571249): Project presentation, demonstration video, and documentation.

(Note: Individual code sections and revisions were compiled into the final notebook for a clean submission.)

How to Run
----------
1. Download the .ipynb file from this repository (or open it directly in Google Colab).
2. Make sure you have NumPy, Pandas, and Matplotlib installed if you are running it locally in Jupyter.
3. Run the cells in order from the top.

All fluid and pipe parameters are provided directly by the user when prompted. You can optionally tweak the code in the last section (Task 4) to add extra material grades and their costs separately alongside the built-in ones (PVC, Galvanized Iron, and Commercial Steel).
