# CFD Analysis of a NACA 2414 Airfoil

![Results Animation showing various contours](Media/airfoil_results_animation.gif)

## Project Overview

This repository contains a complete computational fluid dynamics (CFD) analysis of a NACA 2414 airfoil profile. The geometry was created in SolidWorks and then imported into Ansys Workbench for meshing and simulation using Ansys Fluent.

The goal of this simulation was to analyze the aerodynamic properties of the airfoil by visualizing key flow-field variables like pressure, velocity, density , eddy viscosity and temperature.

## Simulation Setup

-   **Geometry:** 2D NACA 2414 airfoil profile.
-   **Meshing:** A C-grid mesh was generated around the airfoil to ensure high-quality cells near the leading and trailing edges, with an inflation layer to capture the boundary layer.
-   **Physics:**
    -   Solver: Pressure-based
    -   Model: K-epsilon turbulence model
-   **Boundary Conditions:**
    -   Inlet: Velocity inlet defined.
    -   Outlet: Pressure outlet defined.
    -   Airfoil Surface: No-slip wall condition.

## Results

The primary results of the simulation are the contour plots of the flow field. The animation above cycles through the following contours:
-   Static Pressure
-   Velocity Magnitude
-   Density
-   Temperature
-   eddy viscosity

## Repository Structure

-   `/CAD`: Contains the original SolidWorks part file for the airfoil.
-   `/Ansys_Project`: Contains the Ansys Workbench project file (`.wbpj`) and associated setup files. Note: Large result files are ignored by `.gitignore`.
-   `/Media`: Contains the final results animation/images.

## Tools Used

-   SolidWorks 2019
-   Ansys Workbench (Fluent) 2021 R2
