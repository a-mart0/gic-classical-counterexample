# gic-classical-counterexample

This repository contains the work-in-progress manuscript and reference material for the paper **"A Simple Classical Algorithm for Choi's Explicit GIC Construction"** by Alex J. Martin.

## Motivation

A recent paper by V. Choi introduced GIC graphs---a family of planted maximum independent set (MIS) instances---and claimed that the non-stoquastic quantum annealing algorithm Dic-Dac-Doa solves them in polynomial time with an exponential speedup over classical solvers. It was further claimed that solving these instances classically would require exponential time unless P=NP and conjectured that no tailored classical algorithm could solve them efficiently.

However, since Choi's explicit GIC construction plants a maximum independent set $R$ among competing local solutions, every non-planted vertex outside a block remains connected to every planted vertex, which this work identifies as a vulnerability.

By exploiting this fact, a simple classical elimination procedure (as described in this work) can isolate the planted set $R$ by taking the intersection of closed non-neighborhoods for non-adjacent pairs of vertices.

Such a simple operation quickly finds the planted maximum independent set using only the input graph, perhaps ruling out any exponential classical-to-quantum advantage for this specific family of graphs.

-----

## Contents & status

  - Paper: Draft and manuscript source for *"A Simple Classical Algorithm for Choi's Explicit GIC Construction".*
  - Code (in progress): While this algorithm can be demonstrated for small graphs using pen-and-paper, I am currently working on a Python implementation / benchmark script to demonstrate the algorithm for large graphs, verify correctness across instances, and validate the expected runtime bound of $\mathcal{O(N^4).}$

-----

## Citation

``` bibtex
@article{martin2026choi,
  title={A Simple Classical Algorithm for Choi's Explicit GIC Construction},
  author={Martin, Alex J.},
  institution={The University of Winnipeg},
  year={2026}
}

```
