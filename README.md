# Rootcastle Linear System Lab

Professional, mobile-first state-space analysis tool for **3×3 first-order linear ODE systems**.

---

## Index

1. [Overview](#overview)
2. [Features](#features)
3. [How It Works](#how-it-works)
4. [Interface Sections](#interface-sections)
5. [Applications](#applications)
6. [Technology](#technology)
7. [Usage](#usage)
8. [Engineering Notes](#engineering-notes)
9. [Limitations](#limitations)

---

## Overview

Rootcastle Linear System Lab is a browser-based engineering utility for analyzing systems in the form:

\[
X'(t) = AX
\]

It provides fast matrix-based diagnostics and visual interpretation tools directly in a single HTML file, with no external package or CDN requirement.

---

## Features

- **Solve linear ODE systems (3×3):** Analyze first-order state-space models from user-defined matrix coefficients.
- **Eigenvalue analysis:** Computes cubic roots (including complex modes) from the characteristic polynomial.
- **Eigenvector computation:** Estimates real-mode eigenvectors via lightweight null-space cross-product logic.
- **Characteristic polynomial generation:** Displays symbolic polynomial form based on matrix invariants.
- **State-space representation output:** Shows mode-based general solution components.
- **Stability classification:** Identifies asymptotically stable, marginal, or unstable behavior using eigenvalue real parts.
- **Phase projection visualization:** Draws a qualitative x–y plane trajectory plot using Euler integration.
- **Mobile-first interface:** Responsive layout for desktop and handheld devices.
- **Engineering workflow support:** Includes quick validation checks and reliability notes for practical use.

---

## How It Works

Given a 3×3 matrix \( A \), the app computes:

- **Trace** and **determinant**
- Sum of principal 2×2 minors
- Cubic characteristic equation:
  \[
  \det(\lambda I - A) = 0
  \]
- Eigenvalues from a Cardano-based cubic solver
- Real-mode eigenvector estimates
- Stability interpretation from dominant real part

Results are presented in tabbed panels for quick engineering review.

---

## Interface Sections

### 1) Matrix Input
- Enter coefficients of matrix \( A \)
- Actions:
  - **Analyze System**
  - **Load Example**
  - **Random Stable**
  - **Download This App**

### 2) System Summary
- Displays trace, determinant, discriminant type (real/complex), and dominant mode.
- Includes a stability status pill.

### 3) Results Tab
- Characteristic polynomial
- Eigenvalues
- Eigenvectors
- Stability interpretation

### 4) General Solution Tab
- Mode-wise state-space solution expression
- Practical guidance for handoff to MATLAB / SciPy / Julia / embedded workflows

### 5) Phase Plot Tab
- x–y projection generated from multiple initial conditions
- Intended for qualitative behavior inspection

### 6) Validation Tab
- Acceptance checks for input and consistency signals
- Threat/reliability notes for engineering caution

---

## Applications

- Control Systems
- Robotics
- Signal Processing
- Mechanical Vibrations
- Telemetry Systems
- Embedded Engineering
- Applied Mathematics

---

## Technology

- Pure HTML5
- CSS3
- Vanilla JavaScript
- No external dependencies

---

## Usage

1. Open `index.html` in a modern browser.
2. Enter matrix coefficients in the input panel.
3. Click **Analyze System**.
4. Review the tabs: **Results**, **General Solution**, **Phase Plot**, and **Validation**.
5. Optionally export via browser print-to-PDF or use **Download This App**.

---

## Engineering Notes

- Designed for **fast exploratory analysis** and educational/prototyping workflows.
- Includes finite-input checks and basic consistency hints.
- Supports dark/light theme preference via local storage.

---

## Limitations

- Eigenvectors for complex modes are intentionally simplified in this lightweight browser build.
- Numerical sensitivity may increase for large or ill-conditioned matrices.
- Phase plot uses simple Euler integration and should be treated as qualitative only.
- For safety-critical systems, validate with high-precision numerical tools, independent tests, and reproducible solver logs.
