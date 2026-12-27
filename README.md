# Enzyme Kinetics Tools

A small Python-based project for analyzing enzyme kinetics data using common biochemical methods.

## Overview

This project provides simple tools for processing and visualizing enzyme kinetics experiments. It focuses on analyzing reaction rates at different substrate concentrations and fitting experimental data to the Michaelis–Menten equation.

The goal is to make basic enzyme kinetics analysis easier to reproduce without having to perform every calculation manually in Excel.

## Features

- Calculate initial reaction velocities from experimental data.
- Generate plots of reaction velocity against substrate concentration.
- Fit experimental data to the Michaelis–Menten equation.
- Estimate kinetic parameters (Km and Vmax).
- Visualize results using Python plotting libraries.

## Background

The Michaelis–Menten equation describes the relationship between substrate concentration and reaction velocity:

\[
v = \frac{V_{\max}[S]}{K_m + [S]}
\]

Where:
- **v** = initial reaction velocity
- **Vmax** = maximum reaction velocity
- **Km** = Michaelis constant
- **[S]** = substrate concentration

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- Jupyter Notebook

## Installation

Clone the repository:

```bash
git clone https://github.com/joshlandd/enzyme-kinetics-tools.git
cd enzyme-kinetics-tools
```

Install the required packages:

```bash
pip install numpy pandas matplotlib scipy jupyter
```

## Usage

The project is intended to be used with experimental enzyme kinetics data.

A typical workflow involves:

1. Importing experimental substrate concentration and reaction velocity data.
2. Processing and organizing the measurements.
3. Plotting the Michaelis–Menten curve.
4. Fitting the data to estimate Km and Vmax.
5. Reviewing the resulting plots and calculated parameters.

## Project Status

This project is currently under development. Additional analysis functions, example datasets, and documentation may be added over time.

## Disclaimer

This project is intended for educational purposes and basic biochemical data analysis. Results should be independently checked before being used in formal research.

## License

MIT License.
