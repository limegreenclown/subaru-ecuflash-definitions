# 2019 STI S209

ROM AE5Z322T, ECU ID C02A924207. 496 tables, built from the 2018 file and matched by machine code. No public definition was found for this ROM.

## Source ROM warning

The only copy found was posted on the RomRaider forum (topic 18232), described there as a stock read. It fails its main checksum (stored BCC3655D, contents need 36FE7166). The 11 smaller block checksums pass, and 1,180 of 1,344 table records equal a stock 2019 STI. A read error seems more likely than a tune, but neither is proven. **Good for study, not for flashing.** A second read from another S209 would settle it.

## Boost target at full throttle

Psi above 760 mmHg:

| rpm | 2018 STI | S209 |
|---|---|---|
| 2000 | 8.3 | 2.7 |
| 2400 | 10.4 | 5.4 |
| 2800 | 11.6 | 10.4 |
| 3200 | 13.5 | 17.8 |
| 3600 | 14.5 | 18.6 |
| 4800 | 13.7 | 18.6 |
| 6000 | 14.7 | 18.4 |
| 6400 | 13.1 | 18.2 |

## Timing and fueling at 2.95 g/rev

2018 -> S209. Map values, not measured. The sum leaves out compensations.

| rpm | Base | Knock advance max | Sum | AFR |
|---|---|---|---|---|
| 3200 | 2.5 -> 4.6 | 8.4 -> 6.0 | 10.9 -> 10.6 | 10.9 -> 9.9 |
| 4000 | 3.9 -> 8.1 | 9.5 -> 6.0 | 13.4 -> 14.1 | 10.8 -> 10.3 |
| 4800 | 8.5 -> 11.6 | 9.5 -> 6.7 | 18.0 -> 18.3 | 11.3 -> 10.4 |
| 5600 | 10.9 -> 12.7 | 7.0 -> 6.7 | 18.0 -> 19.4 | 10.6 -> 9.9 |
| 6400 | 16.9 -> 15.5 | 4.6 -> 6.7 | 21.5 -> 22.2 | 10.5 -> 9.6 |

## Other changes from the 2018

- **Heat:** more timing pulled for hot intake air: 104 F -1.1 -> -2.1, 122 F -3.2 -> -7.0, 140 F -4.9 -> -8.1. The stock 2019 STI also pulls 2.1 at 104 F, so the S209 difference starts around 122 F.
- **Cams:** at 2.5 to 2.95 g/rev, intake advance is 25 deg to 3,200 rpm (2018: 20).
- **Torque limits:** 1st 385, 2nd to 5th 432, 6th falls from 432 to 280 between 5,600 and 6,400 rpm (table units).
- **Injector Flow Scaling:** 562 -> 660 cc/min. MAF Limit 300 -> 385 g/s. Rev limit unchanged at 6,700.
- **Boost cut:** same logic as the 2018. About 22.4 psi at sea level, against 18.6.
- **Base timing:** has the same two sets of non-cruise maps as the 2018. Change both.
- **Trouble codes off from the factory:** P0174, P0175, P0305, P0306, P2098, P2099, P2227, P0140, U0140, U0422, P145A. The stock 2018 has the same eleven off.
