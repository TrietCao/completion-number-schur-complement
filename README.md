# Completion Number of a Graph via the Schur Complement

Undergraduate research on bounding the **completion number** of graphs, using partial Hermitian
matrices, the **Schur complement**, and Cauchy interlacing.

🔗 **Repo:** https://github.com/TrietCao/completion-number-schur-complement
📍 Purdue Experimental Mathematics Lab · advisor **Dr. Thomas Sinclair** · Spring 2026

## Background
A partial matrix has some entries fixed and others free. Its **completion number** asks how many
free entries a positive-semidefinite completion needs. The problem connects matrix theory,
convex optimization, and chordal graph structure.

## What this project does
- Converts a graph into a **partial Hermitian matrix** and runs a partial-positivity test
- Implements a recursive **chordality check** by searching for a valid elimination ordering
- Uses **Cauchy interlacing** and the **Schur complement** to reason about completions
- Derives an **upper bound** on the completion number of the *n*-vertex cycle, via a custom
  loss function minimized with convex optimization

## Contents
- `Completion_Number_Schur_Complement.ipynb` — the working notebook (theory + computation)
- `Spring_2026_Final_Completion_Number_Project_ENG.pdf` — final write-up / poster

## Run it
```bash
pip install numpy scipy cvxpy networkx matplotlib
jupyter notebook Completion_Number_Schur_Complement.ipynb
```

## Stack
Python · NumPy / SciPy · convex optimization · graph theory (chordality, elimination ordering)
