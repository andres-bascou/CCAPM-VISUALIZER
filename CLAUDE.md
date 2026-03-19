# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Interactive visualizer for the **two-period CCAPM (Consumption Capital Asset Pricing Model)** consumer equilibrium problem, built for ICS3413 — Finanzas at PUC. The entire app lives in a single `index.html` file (no build step, no dependencies to install).

## Running

Open `index.html` directly in a browser — no server required. External CDN dependencies (Plotly 2.35.2, MathJax 3) are loaded at runtime.

## Architecture

`index.html` is a self-contained SPA with inline CSS and JS:

- **Model layer** (JS functions): `wealth()`, `optimalC()`, `budgetLine()`, `indiffCurve()`, `util()` — implements the optimization max ln(c₁) + β ln(c₂) subject to the intertemporal budget constraint.
- **Rendering**: Plotly.js for the chart (budget lines, indifference curves, optimal/endowment points, dashed projection lines). MathJax renders LaTeX in the subtitle.
- **Controls**: Five sliders (y₁, y₂, r, β, a₁) wired to `update()`, which recomputes everything and calls `Plotly.react()`. A collapsible settings panel allows manual axis range overrides.
- **Info panel**: Right sidebar showing computed values (W₁, c₁*, c₂*, U*, TMS₁₂, saving/borrowing decision).

All trace objects are pre-created in a `traces` dict and mutated in-place by `update()`. The `traceKeys` array controls z-order layering.

## Conventions

- UI text is in Spanish; variable names follow economics notation (y₁, c₁, β, a₁, W₁)
- Slider values for `r` and `β` are stored as integers (0–100) and divided by 100 in `params()`
- `filterPositive()` clips curves to displayable ranges before passing to Plotly
