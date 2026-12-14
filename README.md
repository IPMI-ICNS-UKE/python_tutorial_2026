# Python and Microscopy Image Analysis

A three-part course for medical students, combining Google Colab notebooks, an interactive pixels workshop, and AI-assisted learning.

## Contents and flow

1. **Python tutorial** — [Python basics notebook](01-python-basics/basics_hands_on_student_med2026.ipynb) using synthetic microscopy-study data, exercises, AI support, and student-written checks.

   ![Python tutorial flow: Explore examples, read exercise, try it yourself, get AI help, explain what you learned, and write and run checks.](assets/flowcharts/python-basics.png)

2. **Pixels workshop** — Image representation, conventional segmentation, and evaluation. Includes the [interactive workshop](02-pixels-workshop/index.html), [finding-cells lab](02-pixels-workshop/finding_cells.ipynb), and [final challenge](02-pixels-workshop/final_challenge.ipynb).

   ![Pixels workshop flow: Inspect images, explore methods, build a segmentation pipeline, fix settings, and evaluate on held-out images.](assets/flowcharts/pixels-workshop.png)

3. **Cellpose** — Pretrained cell segmentation with [Cellpose-SAM](03-cellpose/run_Cellpose_SAM.ipynb), plus restoration and segmentation with [Cellpose3](03-cellpose/run_cellpose3.ipynb).

   ![Cellpose flow: Set up Colab GPU, load images, select model and settings, run segmentation, and inspect results.](assets/flowcharts/cellpose.png)

**Course sequence:** Python foundations → Conventional image processing → Deep-learning segmentation.
