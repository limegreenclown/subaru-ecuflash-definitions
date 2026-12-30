# Transient (Tau) fueling

Traced in the OpenFlatFour AE5T110V decompile and matched in each ROM. Not tested on a car.

## How it works

Fuel added or removed = (Fast + Slow + Third) x After Start Multiplier. The result is a fraction of fuel, so 0.05 is 5%.

- **Fast:** load change over two cylinder firings. Base Amount x ECT x Load x RPM.
- **Slow:** load compared with a slow average. Load difference x Gain x ECT x Load x RPM.
- **Third:** a small extra. Off on the 2009 Forester XT (gain 0) and not found on the Outbacks. The 2010 Impreza has a falling load version too.
- Rising tables add fuel on tip-in. Falling tables remove fuel on lift.
- After Start Multiplier applies to rising load only and is capped at 8.
- Load is manifold pressure on the STIs, Forester and Impreza, where Slow and Third use psi / 1.93 (the ECU works in units of 100 mmHg). It is g/rev on the Outbacks.
- This is separate from Throttle Tip-in Enrichment, which works from throttle movement.

The help text in each file has the formula and an example using factory values.

## Addresses

| Table | AE5R101V | AE5T200V | AZ1G101R | A2WF200S |
|---|---|---|---|---|
| Fast Rising ECT, TGV closed / open | D3162 / D3142 | D31E0 / D31C0 | C9E82 / C9E62 | C7B7A |
| Fast Rising RPM | D3204 | D3280 | C9F24 | - |
| Fast Rising Load | D3590 | D360C | CA2B0 | C7C58 |
| Fast Falling ECT, closed / open | D31A2 / D3182 | D3220 / D3200 | C9EC2 / C9EA2 | C7B9A |
| Fast Falling RPM | D3264 | D32E0 | C9F84 | - |
| Fast Falling Load | D35D4 | D3650 | CA2F4 | C7C9C |
| Fast Base Amount | D3548 | D35C4 | CA268 | C7C10 |
| Fast Minimum Load Change | D371C | D3798 | CA43C | C7CD4 |
| Slow Rising ECT/Load, closed / open | D6C78 / D6BE8 | D6D64 / D6CD4 | CD5CC / CD560 | C912C |
| Slow Falling ECT, closed / open | D32A4 / D3284 | D3320 / D3300 | C9FC4 / C9FA4 | C7BBA |
| Slow Rising / Falling Load | D3618 / D365C | D3694 / D36D8 | CA338 / CA37C | - |
| Slow Rising / Falling Gain | D1724 / D1728 | D1754 / D1758 | C8638 / C863C | C6E6C / C6E70 |

## Correction to the public names

RomRaider's Forester names "Tau Input Falling Load Activation A (ECT) 1-3" (C9E42, C9E62, C9E82) are used when load is **rising**.
