# Mass Balance Calculations

## 1. Objective

Determine the required feed flow rates for a continuous industrial mixing system producing 2500 kg/h of a sugar solution with a concentration of 22 wt%.

## 2. Engineering Assumptions

- Steady-state operation 
- No material losses
- No chemical reactions
- Homogeneous mixing
- The solution consists only of sugar and water

## 3. Total Mass Balance

A + B = 2500

## 4. Sugar Mass Balance

0.40A + 0.10B = 0.22 × 2500

Substituting B = 2500 - A:

0.40A + 0.10(2500 - A) = 550

0.30A = 300

A = 1000 kg/h

B = 1500 kg/h

## 5. Product Composition

Sugar flow = 0.22 × 2500 = 550 kg/h

Water flow = 0.78 × 2500 = 1950 kg/h

## 6. Stream Table

| Parameter | Feed A | Feed B | Product |
|---|---:|---:|---:|
| Total flow (kg/h) | 1000 | 1500 | 2500 |
| Sugar (wt%) | 40 | 10 | 22 |
| Water (wt%) | 60 | 90 | 78 |
| Sugar flow (kg/h) | 400 | 150 | 550 |
| Water flow (kg/h) | 600 | 1350 | 1950 |

## 7. Engineering Validation

Total mass balance:

1000 + 1500 = 2500 kg/h

Sugar balance:

400 + 150 = 550 kg/h

Water balance:

600 + 1350 = 1950 kg/h

Mass balance error: 0 kg/h

## 8. Conclusion

The required feed flow rates are 1000 kg/h for Feed A and 1500 kg/h for Feed B.

The calculated flow rates satisfy the required production capacity and product concentration. Both the total and component mass balances have been validated.

These calculations will serve as the basis for developing an automated Excel and Python calculation model.
