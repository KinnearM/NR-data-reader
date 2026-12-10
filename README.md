## NR-data-reader

A Python toolkit for reading, processing, and analysing data from numerical relativity simulations. This project uses `numpy`, `pandas` and `SciPy` to transform raw, multi-level simulation output into clean, analysis-ready datasets and generates plots of several physical quantities.

## Features

-   Automatically scans a directory to discover all available physical variables.
-   All complex file parsing and data processing logic is encapsulated within th `NRDataReader` class which implements pandas data frames to reshape the irregular data.
-   Combines data from multiple Adaptive Mesh Refinement levels, ensuring that data from the finest available grid is always used.
-   **Numerical Methods:**
    -   Deals with singularities by regularising divergent quantities before performing some operations.
    -   Uses numerical integration (`scipy.integrate.quad`) to calculate derived quantities like proper distance.
-    Generates plots using Matplotlib with LaTeX support.

## Contents

1.  **`NR_data_reader.py`:** A Python file containing the self-contained `NRDataReader` class. This is the reusable "toolkit" for loading any data that follows the BAM output format.
2.  **`analysis_notebook.ipynb`:** A Jupyter Notebook that imports the `NRDataReader` class and uses it to perform the analysis and generate the final plots.

   I intended to include some complementary data to demonstrate the use of the data reader but it was too big for github! Maybe I'll add some zipped data later.

## Requirements

-   Python 3.x
-   `numpy`
-   `pandas`
-   `SciPy`
-   `matplotlib`



