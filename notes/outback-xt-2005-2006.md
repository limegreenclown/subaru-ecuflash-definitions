# 2005 and 2006 Outback XT

Both files are for the **manual** ROMs. Automatic-only tables were left out. The 2005 file does not fit A2WC500R (automatic), which has different addresses.

- **2006 (A2WF200S):** 41 tables added. Table records were matched to the Forester and 2016 STI by order, axes, scaling and data. The surge, hard acceleration, overheat, overrun, transition and Timing Compensation B tables were also checked in the code. The A/F correction limits, low pulse width and post cranking tables rest on the data match alone.
- **2005 (A2WC522S):** 68 tables added, matched to the 2006 by machine code. No untouched stock ROM was available, so "factory value" in its help text means the 2006 stock value.

| Item | 2005 | 2006 | 2006 stock value |
|---|---|---|---|
| Surge Retard gears 1-5 | C9B68 C9BB8 C9C08 C9C58 C9CA8 | C9BB8 C9C08 C9C58 C9CA8 C9CF8 | up to -25, -30, -30, -25, -25 deg |
| Hard Accel Enrichment rpm | C7448 | C7330 | 2,000-3,400 |
| Hard Accel Enrichment load max / min | C7450 / C7454 | C7338 / C733C | 2.8 / 1.2 g/rev |
| Overheat enrichment on / off | C7178 / C717C | C7244 / C7248 | 212 / 208 F |
| Timing during CL to OL transition | CA844 | CA830 | up to -3.9 deg above 4,000 rpm |
| Overrun fuel resume rpm | C8100 | C84E8 | 900 warm |
| Cam Parking RPM / Coolant Window | CDA74 / CDA84 | CDBA8 / CDBB8 | 500/600/1100/1200, 122/212 F |

- Timing Compensation B (IAT) only applies while Hard Accel Enrichment is active. On a manual that needs 3rd, 4th or 5th gear at 2,000-3,400 rpm.
- The ECU works out the gear from speed and rpm, so a transmission or final drive swap needs new gear thresholds.
