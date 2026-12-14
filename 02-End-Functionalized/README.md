# End-functionalized polymers

[← All tutorials](../README.md) · [Open in Google Colab](https://colab.research.google.com/github/PolyIC-OSE/Poly-Interactive-Tutorials/blob/main/02-End-Functionalized/end_functionalized_plots.ipynb)

This tutorial compares the partition coefficient for an unfunctionalized homopolymer with linear chains that have one or two functional end groups.

## What you'll explore

- How one functional end changes the homopolymer partition coefficient.
- How adding a second end introduces an additional two-end contact term.
- How the results change with polymer-to-pore size ratio $g=R_G/R_P$ and chain length $N$.

The equations are implemented from equations (3), (4), (9), and (10) of the supplied paper. The parameter $\lambda$ describes interactions of ordinary chain units with the pore wall; $q_a$ and $q_b$ describe the additional interactions of the functional ends. In the Python code, these are named `lambda_value`, `q_a`, and `q_b`.

## Run in Google Colab

Open the notebook with the Colab link above, connect to a runtime, and select **Runtime → Run all**. The notebook uses Python, NumPy, Matplotlib, and IPython, which are available in standard Colab runtimes. If Matplotlib is unavailable, run `%pip install "matplotlib>=3.9,<4"` in a code cell and rerun the notebook.

To keep changes, use **File → Save a copy in Drive**. Save plots from the cell output before closing the runtime.

## Run locally

Follow the [local setup instructions](../README.md#run-locally), open [end_functionalized_plots.ipynb](end_functionalized_plots.ipynb) in Jupyter, and choose **Run → Run All Cells**.

Both plots appear inline. The chain-length cell also writes `singly_doubly_functionalized_K_vs_N.png` in the working directory, replacing any previous file with that name.

## What to change

- Change the end-group parameters $q_a$ and $q_b$ by editing the Python variables `q_a` and `q_b`. Setting both to zero should recover the homopolymer result.
- Change `lambda_value` to explore attraction or repulsion of the ordinary chain units (the model parameter $\lambda$).
- Adjust the ratio $b/R_P$ in the chain-length plotting cell to control how chain length maps to $g$.
- Change the `chain_lengths` range to explore a different span of chain lengths.

The default `terms=101` includes the 51 odd modes from 1 through 101; it does not mean 101 terms are summed. The parameter values in the plotting cells are demonstration settings, not experimental measurements.

## Files and credit

- `end_functionalized_plots.ipynb`: explained equations, calculations, and plots.
- `requirements.txt`: tutorial-specific dependency list.

Original work: [shivanshsinglaggn123](https://github.com/shivanshsinglaggn123). Original project folder: [End-functionalized Plots](https://github.com/shivanshsinglaggn123/shivanshsinglaggn123.github.io/tree/main/End-functionalized%20Plots).
