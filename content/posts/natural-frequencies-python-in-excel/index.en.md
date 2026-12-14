---
title: "Natural Frequencies in Excel with Python"
subtitle: "Modal analysis of a cantilever in a single Python cell"
summary: "A short video: the natural frequencies of a two-member cantilever with point masses, computed in one Python in Excel cell. The workbook is free to download."
date: 2026-12-14
draft: false
translationKey: "natural-frequencies-python-in-excel"
categories: ["Python"]
tags: ["python", "Excel", "dynamics"]
featuredImagePreview: "thumbnail.png"
---

This is a follow-up to my [Python In Excel](/en/blog/python-in-excel/) post. This time it's a short video: computing the natural frequencies of a cantilever with Python in Excel.

{{< youtube Qbw1PnBZFTk >}}

## What's in the Workbook

The model is a vertical cantilever made of two members, each with its own stiffness, cross-section and self-weight, plus point masses at the nodes. In the example it's an IPE 400 at the bottom, an IPE 300 on top and a 100 kg mass at the tip.

The inputs are ordinary Excel tables: material properties, member properties, and nodes that define the geometry and the masses.

- **One Python cell does the analysis.** It builds the stiffness and mass matrices, solves the eigenvalue problem with scipy and returns a data frame shown as Excel values: mode number, mode type, frequency and period. Bending about both axes and axial modes are included, and torsion can be switched on.
- **A second Python cell plots the mode shapes** in 3D. The number of modes to show is an input.
- **The *Modal-Analytical* sheet solves the same problem with plain Excel formulas.** The results are identical, but the matrices take up hundreds of rows. The Python version is much cleaner.

## Download

[Download the workbook (.xlsx)](/pliki/modal-analysis-two-member-cantilever.xlsx)

The workbook is free to use, share and modify. It is provided "as is", without warranty of any kind, so check the results yourself before relying on them.

You need Microsoft 365 with Python in Excel. If a Python cell shows `#CONNECT!`, use **Reset Runtime** on the Formulas tab.
