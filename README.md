# Mohamed_Al_Sawafi_201932470_Source_Code.ipynb
Mohamed_Al_Sawafi_201932470_Source_Code Final dissertaion 
# Genetic Algorithm for Multi-Network Resource Management in IoT and Edge Devices

## MSc Project

**Author:** Mohamed Al Sawafi  
**Student ID:** 201932470  
**Programme:** MSc Advanced Computer Science (Artificial Intelligence)  
**School:** School of Computer Science, University of Leeds  
**Academic Year:** 2025/2026

## Overview

This repository contains the Python implementation developed for my MSc dissertation, **"Genetic Algorithm for Multi-Network Resource Management in IoT and Edge Devices."**

The project investigates criticality-aware QoS resource allocation across heterogeneous communication networks with finite bandwidth capacity. The proposed Seeded Genetic Algorithm jointly optimises communication network selection and criticality-aware QoS assignment for message flows.

The implementation compares the proposed approach with four deterministic baseline algorithms:

- First Fit (FF)
- Best Fit (BF)
- Criticality-Aware Best Fit (CABF)
- Criticality-Aware Best Fit Inverse (CABFinv)

## Implementation

The Jupyter Notebook includes:

- Synthetic heterogeneous network and message-flow generation
- Common allocation and fitness evaluation
- FF, BF, CABF and CABFinv baseline algorithms
- Heuristic-seeded Genetic Algorithm initialisation
- Tournament selection
- Uniform crossover
- Mutation
- Capacity-feasibility repair
- Local improvement
- Elitism
- GA parameter tuning
- Main benchmark experiments
- Large-scale scalability experiments
- Convergence analysis
- Seeded versus random GA initialisation comparison
- Statistical significance and effect-size analysis
- Exact MILP optimisation for solution-quality validation
- Experimental result visualisation and CSV export

## Source Code

The complete implementation is provided in:

`Mohamed_Al_Sawafi_201932470_Source_Code.ipynb`

The notebook contains the implementation and experimental analysis used to support the results presented in the dissertation.

## Requirements

The implementation uses Python and the following main libraries:

- pandas
- NumPy
- Matplotlib
- SciPy
- statsmodels

The experiments were developed and executed in a Jupyter Notebook environment.

## Reproducibility

Random seeds are used throughout the experimental framework to support reproducible scenario generation and controlled comparisons. Benchmark experiments use matched scenarios where appropriate so that algorithms are evaluated under the same resource allocation conditions.

## Dissertation

This repository accompanies the MSc dissertation submitted to the **School of Computer Science, University of Leeds**, in partial fulfilment of the requirements for the degree of MSc Advanced Computer Science (Artificial Intelligence).

## Academic Use

This repository is provided for academic and research purposes. If this work or code is reused, appropriate acknowledgement and citation should be provided.
