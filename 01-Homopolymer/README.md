# Homopolymer partitioning

[← All tutorials](../README.md) · [Open in Google Colab](https://colab.research.google.com/github/PolyIC-OSE/Poly-Interactive-Tutorials/blob/main/01-Homopolymer/K_homopolyme.ipynb)

This tutorial calculates and plots the partition coefficient for an unfunctionalized homopolymer in a slit-like pore.

## What you'll explore

- How the polymer-to-pore size ratio $g=R_G/R_P$ changes the partition coefficient $K$.
- How the ordinary-unit wall interaction parameter $\lambda$ changes the curves.
- How numerical root finding and a finite sum approximate the model equation.

## Run in Google Colab

Open the notebook with the Colab link above, connect to a runtime, and select **Runtime → Run all**. The notebook uses Python, NumPy, Matplotlib, and IPython, which are available in standard Colab runtimes. If Matplotlib is unavailable, run `%pip install "matplotlib>=3.9,<4"` in a code cell and rerun the notebook.

To keep changes, use **File → Save a copy in Drive**. Save plots from the cell output before closing the runtime.

## Run locally

Follow the [local setup instructions](../README.md#run-locally), open [K_homopolyme.ipynb](K_homopolyme.ipynb) in Jupyter, and choose **Run → Run All Cells**.

Both plots appear inline. The example PNG is left unchanged.

## What to change

Edit `lambda_values` to compare attraction (negative $\lambda$), repulsion (positive $\lambda$), and the neutral case ($\lambda=0$). Change the range of `g_values` to explore different polymer-to-pore size ratios.

The default `terms=101` includes the 51 odd modes from 1 through 101; it does not mean 101 terms are summed.

## Files and credit

- `K_homopolyme.ipynb`: explained calculation and plot.
- `reproduced_graph.png`: example output.
- `requirements.txt`: tutorial-specific dependency list.

Original work: [shivanshsinglaggn123](https://github.com/shivanshsinglaggn123). Original project folder: [Homopolymer Graph](https://github.com/shivanshsinglaggn123/shivanshsinglaggn123.github.io/tree/main/Homopolymer%20Graph).
