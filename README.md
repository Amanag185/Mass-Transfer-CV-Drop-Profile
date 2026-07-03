# 💧 Mass Transfer: CV & Drop Profile

> A Computer Vision–Driven Mass Transfer Analysis Framework for Quantifying Drop Dynamics, Shape Deformation, and Overall Mass Transfer Coefficients in Liquid–Liquid Extraction Systems.

---

## Overview

Traditional single-drop mass transfer experiments assume that droplets remain perfectly spherical throughout their motion. While this simplification eases calculations, it neglects real-world hydrodynamic phenomena such as deformation, oscillation, volume shrinkage, and shape-induced variations in interfacial area.

This project develops a **Computer Vision (CV)-based analysis framework** to track falling droplets in real time and quantify how dynamic drop geometry affects mass transfer behavior.

By integrating image processing, trajectory analysis, ellipsoidal geometry modeling, and transport phenomena, the study challenges the conventional spherical-drop assumption and provides a more accurate estimation of overall mass transfer coefficients.

---

## Problem Statement

How accurate is the conventional spherical-drop assumption in predicting mass transfer coefficients during liquid-liquid extraction?

Can real-time computer vision and shape-aware modeling improve the estimation of:

- Terminal velocity
- Interfacial area
- Volume shrinkage
- Drag forces
- Overall Mass Transfer Coefficient (Kₒd)

---

## Project Objectives

### Primary Objectives

- Quantify the effect of drop size on terminal velocity.
- Analyze the influence of drop geometry on overall mass transfer coefficients.
- Study mass transfer enhancement during drop formation and free-fall regimes.
- Evaluate the validity of spherical-drop assumptions using image-based measurements.

### Advanced Objectives

- Develop a computer vision pipeline for real-time droplet tracking.
- Model droplets as oblate spheroids instead of ideal spheres.
- Quantify shape-induced errors in conventional mass transfer calculations.
- Investigate hydrodynamic effects on mass transfer enhancement.

---

## Experimental Setup

### Continuous Phase

- Methyl Isobutyl Ketone (MIBK)

### Dispersed Phase

- Acetic Acid Solution

### Visualization

- Methyl Orange dye for enhanced contrast

### Data Acquisition

- High-speed smartphone video capture
- Image processing–based droplet detection
- Frame-by-frame trajectory extraction

---

## Methodology

### Step 1: Video-Based Drop Tracking

A computer vision pipeline was developed to:

- Detect droplet boundaries
- Track centroid motion
- Extract drop coordinates
- Compute velocity profiles

### Dataset Statistics

| Metric | Value |
|----------|----------|
| Video Frames Processed | 1,695 |
| Total Drop Detections | 75+ |
| Valid Falling Drops | 77 |
| Total Trajectories Generated | 118 |
| Free-Fall Duration | ~9.6 s |
| Formation Time | 0.13 – 0.83 s |

---

## Computer Vision Pipeline

```text
Video Capture
      │
      ▼
Frame Extraction
      │
      ▼
Drop Detection
      │
      ▼
Contour Segmentation
      │
      ▼
Ellipse Fitting
      │
      ▼
Geometry Extraction
      │
      ▼
Trajectory Tracking
      │
      ▼
Velocity & Shape Analysis
      │
      ▼
Mass Transfer Calculation
```

---

## Geometric Modeling

### Conventional Model

Assumes:

- Perfect Sphere
- Constant Diameter
- Constant Interfacial Area

### Proposed Model

Each droplet is modeled as an:

### Oblate Spheroid

Characterized by:

- Major Axis (a)
- Minor Axis (b)

Measured ranges:

| Parameter | Range |
|------------|----------|
| Major Axis (a) | 1.6 – 4.2 mm |
| Minor Axis (b) | 1.1 – 3.0 mm |
| Aspect Ratio (a/b) | 1.1 – 1.6 |
| Mean Aspect Ratio | 1.3 – 1.5 |

This allows real-time estimation of:

- Dynamic Volume
- Dynamic Surface Area
- Shape Evolution
- Deformation Effects

---

## Transport Phenomena Framework

### Mass Transfer Rate

The overall mass transfer rate is calculated using:

- Overall Mass Transfer Coefficient (Kₒd)
- Dynamic Interfacial Area
- Log Mean Driving Force (ΔCₗₘ)

### Governing Concepts

- Overall Mass Transfer Resistance
- Reynolds Number
- Drag Force Analysis
- Force Balance on Falling Drops
- Terminal Velocity Estimation

---

## Advanced Diagnostics

### 1. Velocity Profiling

Generated complete velocity-time profiles for all tracked droplets.

Key observations:

- Rapid initial acceleration phase
- Convergence toward terminal velocity
- Strong dependence on size and shape

### Results

| Parameter | Value |
|------------|----------|
| Terminal Velocity Range | 0.6 – 23 cm/s |
| Dominant Velocity Regime | 20 – 23 cm/s |
| Median Terminal Velocity | 21.9 cm/s |

---

### 2. Shape Evolution Analysis

Real-time monitoring revealed:

- Continuous droplet deformation
- Oscillatory behavior
- Non-uniform volume shrinkage

Findings show that droplet geometry cannot be assumed constant during mass transfer operations.

---

### 3. Drop Formation vs Free-Fall Analysis

A separate analysis was performed to compare:

- Formation Region
- Stable Free-Fall Region

### Key Insight

Although the formation stage lasts less than 1 second:

- Hydrodynamic instability is highest
- Interfacial renewal is strongest
- Mass transfer rates increase significantly

Meanwhile:

- Free-fall becomes relatively stable
- Incremental transfer rates decrease

---

## Key Findings

### Volume Error due to Spherical Assumption

| Metric | Error |
|----------|----------|
| Average Volume Error | 22.4% |
| Maximum Volume Error | 55% |

### Surface Area Error

| Metric | Error |
|----------|----------|
| Average Surface Area Error | 13.4% |

### Mass Transfer Coefficient Error

| Metric | Value |
|----------|----------|
| Overestimation in Kₒd | Up to 20% |
| Average Shape Correction | 7.8% |

---

## Engineering Insights

### Observation 1

As aspect ratio increases:

```text
Higher a/b
      ↓
Greater Deformation
      ↓
Larger Geometric Error
      ↓
Higher Kₒd Overestimation
```

---

### Observation 2

Velocity and deformation are strongly coupled.

```text
Higher Velocity
      ↓
Greater Flattening
      ↓
Increased Drag Effects
      ↓
Modified Mass Transfer Dynamics
```

---

### Observation 3

Hydrodynamics significantly influence transport rates.

Mass transfer is governed not only by concentration gradients but also by:

- Drop deformation
- Interfacial renewal
- Oscillation
- Flow instability

---

## Results Summary

### Quantitative Outcomes

✅ Processed 1,695 video frames through a custom CV pipeline

✅ Tracked and analyzed 77 valid droplet trajectories

✅ Extracted real-time geometric profiles using ellipse fitting

✅ Demonstrated up to 20% overestimation of Kₒd under spherical assumptions

✅ Identified a 7.8% shape-correction factor for improved coefficient estimation

✅ Quantified 22.4% average volume underestimation caused by spherical modeling

✅ Established hydrodynamic drop-formation regimes as dominant contributors to mass transfer enhancement

---

## Technologies Used

### Programming & Analysis

- Python
- NumPy
- Pandas
- OpenCV
- Matplotlib
- SciPy

### Computer Vision

- Contour Detection
- Object Tracking
- Ellipse Fitting
- Shape Profiling

### Chemical Engineering Concepts

- Mass Transfer Operations
- Liquid-Liquid Extraction
- Terminal Velocity Analysis
- Reynolds Number
- Drag Force Modeling
- Log Mean Driving Force
- Overall Mass Transfer Coefficient (Kₒd)

---

## Impact

This work demonstrates that integrating Computer Vision with Transport Phenomena provides a more realistic representation of droplet behavior than conventional theoretical assumptions.

The framework enables:

- More accurate mass transfer coefficient estimation
- Better extraction-column design
- Improved hydrodynamic understanding
- Data-driven validation of classical chemical engineering models

The methodology can be extended to:

- Extraction columns
- Bubble columns
- Multiphase reactors
- Spray systems
- Industrial liquid-liquid contactors

---

## 👥 Contributors

* **Aman Agrawal** - [@Amanag185](https://github.com/Amanag185)
