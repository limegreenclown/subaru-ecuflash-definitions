# 2009 Forester XT, automatic

`AZ1G101R_plus.xml` is for the stock ROM. The DimeMod file covers ZZ1G101R_DM24000 and needs the stock file as its parent. In the calibration area, the stock ROM and the unmodified DimeMod ROM differ only in ID text, checksums and MAF Limit (Maximum).

Sources: 44 tables from the OpenFlatFour decompile, matched by machine code, and 182 named in RomRaider's definition with scalings checked against the ROM's own table records. RomRaider's post-start, Tau and O2 heater delay scalings were wrong and were corrected.

| Item | Address | Stock value |
|---|---|---|
| Shift Retard (Transmission Request) | CF764 | up to -20 deg around 8% request, back to 0 by 25% |
| Surge Retard, automatic, gears 1-5 | CF7D0 CF820 CF870 CF8C0 CF910 | 0, 0, -20, -20, -20 |
| Timing during CL to OL transition | D1960 | -4.9 deg in the top load row from 4,200 rpm |
| Hard Accel Enrichment rpm / load | C8C0C / C8C14 | 1,700-3,800 / 1.2-2.8 g/rev |
| Overheat enrichment | C8A40, C8A54, C8A64-C8A70 | +10% from 214 F, +20% from 221 F |
| Requested Torque Limit (IAM / rpm) | DD404 | 500 Nm everywhere, off |
| Timing Comp Per Gear | D1A68-D1B28 | all zero, off |

- Hard Accel Enrichment on an automatic only arms when the drive mode byte equals 4 (Sport Sharp). Timing Compensation B (IAT) depends on it.
- The "Knock Threshold Level Final Limit" names look swapped: "Max" is the floor and "Min" is the ceiling.

Unconfirmed: dwell in ms assumes a 4 microsecond clock, the knock window angle reference, and the surge retard rpm range.
