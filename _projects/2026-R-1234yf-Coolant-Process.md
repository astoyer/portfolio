---
layout: project 
title: Automobile Air-Conditioning System R-1234yf compared to R-134a
description: The analysis comparing the efficiency and performance of an automotive air-conditioning system when changing refrigerants from R-134a to R-1234yf.
technologies:
  - thermodynamic analysis
featured: true
image: /assets/images/Refrigeration-Cycle.jpeg
imagealt: Image of the R-1234yf refrigeration cycle
---

## Executive Summary and Assumptions 
This automotive air-conditioning system is a conventional vapor-compression refrigeration cycle consisting of a compressor, condenser, expansion valve, and evaporator.
The refrigerants (R-1234yf and R-134a) follow the sequence: 1 --> 2 --> 3 --> 4 --> 1

![Refrigeration Cycle](https://astoyer.github.io/portfolio/assets/Refrigeration-Cycle.jpeg)

The following requirements apply to the original R-134a system and the replacement R-1234yf system

![Refrigeration Cycle](https://astoyer.github.io/portfolio/assets/Cycle-Requirements.jpeg)

I am using the following assumptions:
1. This is a steady state operation
2. There are negligible pressure losses in the evaporator, condenser, and connecting lines.
3. Saturated vapor enters the compressor (zero suction superheat) and Saturated liquid leaves the condenser (zero liquid subcooling)
4. The expansion valve is isenthalpic
5. Compressor isentropic efficiency is 75% for both refrigerants
6. The changes in kinetic and potential energy are negligible

## Operating Pressures Calculations
The following analysis below determines the condenser and evaporator pressures of R-1234yf and shows the pressure ratio to compare to that of R-134a

[View Operating Pressures Calculations](https://astoyer.github.io/portfolio/assets/Operating-Pressures.pdf)

## Thermodynamic States
The following analysis contains and establishes all of the state property calculations of the R-1234yf refrigeration cycle needed for the important properties of this cycle. These include pressure, temperature, specific enthalpy, entropy, specific volume, and mixture quality. 

[View Thermodynamic State Property Calculations](https://astoyer.github.io/portfolio/assets/Thermodynamic-States.pdf)

## Final Comparison Table

![View Final Comparison Table](https://astoyer.github.io/portfolio/assets/Comparison-Table.jpeg)

The document below contains all calculations and analysis for this comparison table.

[View Comparison Analysis](https://astoyer.github.io/portfolio/assets/R-1234yf-System-Performance-Calculations.pdf)

## Engineering Discussion

Changing refrigerant may require changes to the compressor and expansion valve even when the cooling capacity and evaporator temperature are unchanged because R-1234yf has different thermodynamic properties when compared to R-134a (the original refrigerant). Shown by my calculations, the refrigeration effect decreases by 25.178% while needing an increase of 33.651% of refrigerant mass just to maintain the same capacity of cooling. Due to this, there must be a compressor volumetric displacement increase of 14.52%. Also, due to the increased mass flow rate, the expansion valve may need to be resized. Due to all of these reasons, changing the refrigerant may cause the changes to the compressor and expansion valve. 

## Property Tables Used

[View Property Tables](https://astoyer.github.io/portfolio/assets/R-1234yf-Property-Tables.pdf)


