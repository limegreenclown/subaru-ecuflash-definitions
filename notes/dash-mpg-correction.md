# Dash MPG correction

Table: `Cluster Display Fuel Consumption Correction`. Injector flow in cc per second, a unit inferred from the math in the code. Not tested on a car.

| ROM | Address | Stock |
|---|---|---|
| AE5R100V, AE5R101V, ZE5R101V_DM23100 | C1264 | 9.025 (541.5 cc/min) |
| AE5T200V | C1268 | 9.025 |
| AE5Z000V | C1250 | 9.025 |
| AE5Z322T (S209) | C138C | 10.728 (644 cc/min) |
| AZ1G101R, ZZ1G101R_DM24000 | C0F0C | 9.025 |
| A2WC522S, A2WF200S | C1428 | 8.75 (525 cc/min) |
| EZ1GB10H | C0B48 | 4.588 (275 cc/min) |

Fuel rate = injector pulse width x this value x rpm, sent to the dash over CAN. It does not affect fueling. It is separate from Injector Flow Scaling, so the dash reads wrong after an injector change until this is changed too.

- **After an injector change:** new value = current value x new injector size / old injector size.
- **Fine tuning:** multiply by dash MPG / pump MPG.

The S209 supports this. Subaru gave it larger injectors and raised this value 18.9%, while flow scaling went up 17.4%.
