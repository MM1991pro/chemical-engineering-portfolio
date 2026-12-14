# Technical Engineering Report

## Industrial Mixing System

**Project:** 01 – Mass Balance

**Author:** Mohamed Mohamud

**Revision:** 00

**Status:** Educational conceptual design

## 1. Executive Summary

This project investigates the conceptual design of a continuous industrial mixing system for producing 2500 kg/h of a sugar solution containing 22 wt% sugar.

Mass balance calculations were performed manually and implemented using Microsoft Excel and Python. A process flow diagram was developed using Draw.io.

## 2. Project Objective

The objective is to determine the required feed flow rates, develop reusable engineering calculation tools and verify the conservation of mass under different operating conditions.

## 3. Design Basis

| Parameter | Value |
|---|---:|
| Production capacity | 2500 kg/h |
| Feed A concentration | 40 wt% |
| Feed B concentration | 10 wt% |
| Product concentration | 22 wt% |
| Operating mode | Continuous |

## 4. Engineering Assumptions

- Steady-state operation
- No chemical reactions
- No material losses
- Homogeneous mixing
- Binary mixture of sugar and water

## 5. Calculation Methodology

The system was evaluated using the conservation of mass.

Total mass balance:

A + B = F

Sugar component balance:

A × x_A + B × x_B = F × x_P

General solution:

A = F × (x_P - x_B) / (x_A - x_B)

B = F - A

The calculations were implemented manually, in Excel and in Python.

## 6. Engineering Results

| Parameter | Feed A | Feed B | Product |
|---|---:|---:|---:|
| Mass flow (kg/h) | 1000 | 1500 | 2500 |
| Sugar (wt%) | 40 | 10 | 22 |
| Water (wt%) | 60 | 90 | 78 |
| Sugar flow (kg/h) | 400 | 150 | 550 |
| Water flow (kg/h) | 600 | 1350 | 1950 |

## 7. Sensitivity Analysis

Two additional operating scenarios were investigated using the Excel calculation model.

| Parameter | Base case | Scenario 1 | Scenario 2 |
|---|---:|---:|---:|
| Capacity (kg/h) | 2500 | 4000 | 2500 |
| Sugar concentration | 22% | 22% | 30% |
| Feed A (kg/h) | 1000 | 1600 | 1666.67 |
| Feed B (kg/h) | 1500 | 2400 | 833.33 |

Increasing production capacity increases both feed flow rates proportionally when concentrations remain unchanged.

Increasing the required product concentration increases the proportion of Feed A.

## 8. Engineering Validation

The total mass balance, sugar balance and water balance were verified.

The Python model includes input validation and automatic mass balance verification.

An impossible product concentration of 50 wt% was tested and successfully rejected.

The increased-capacity Python calculation also agreed with the Excel results.

## 9. Process Flow Diagram

![Industrial Mixing System](PFD-001_Industrial_Mixing_System.drawio.png)

Drawing reference: PFD-001, Revision 00.

## 10. Engineering Tools and Deliverables

- Microsoft Excel – Automated mass balance calculations
- Python – Calculation automation and input validation
- Draw.io – Process flow diagram development
- GitHub – Technical documentation and version control

## 11. Project Limitations

This project represents a simplified conceptual design.

Equipment sizing, mixing power, residence time, energy consumption, hydraulic calculations and process control are outside the current project scope.

The Excel model does not automatically reject all invalid input conditions. Not every Python input validation condition has been tested.

Further engineering analysis is required before industrial implementation.

## 12. Conclusion

The required feed flow rates for the specified production capacity and sugar concentration are 1000 kg/h for Feed A and 1500 kg/h for Feed B.

The calculated results satisfy the total and component mass balances.

The project demonstrates the application of fundamental chemical engineering principles, numerical calculations, engineering validation, process visualization and technical documentation.

## 13. Supporting Documents

- [Mass balance calculations](mass_balance.md)
- [Excel calculation model](mass_balance_calculator.xlsx)
- [Python calculation notebook](mass_balance_calculator.ipynb)
- [Process flow diagram](PFD-001_Industrial_Mixing_System.drawio.png)
- [Editable engineering drawing](PFD-001_Industrial_Mixing_System.drawio)
