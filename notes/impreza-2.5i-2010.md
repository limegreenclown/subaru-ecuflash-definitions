# 2010 Impreza 2.5i, automatic (non-turbo)

ROM EZ1GB10H, ECU ID 6E12148007. 367 tables, against 290 in the public definition. All 126 trouble codes match the ROM's own list.

## Valve lift (AVLS)

The intake valves have a low and a high lift setting. Factory switching rules:

| Condition | Value | Address |
|---|---|---|
| Always high lift above / may drop below | 3,200 / 3,100 rpm | D22D0 |
| High lift allowed above / back to low at | 1,500 / 1,300 rpm | D22F4 |
| Throttle needed, warm | 0% plus 4.8% hysteresis | D2538, D22C8 |
| Hot oil mode on above / off below | 239 / 235.4 F | D22C0 |
| Hot oil mode, rpm on / off | 2,100 / 2,000 | D22FC / D2300 |
| Hot oil mode, throttle | 100% to 2,000 rpm, 50% at 2,400, 0% at 2,800 | D2570 |

## Renamed maps

The code picks these by valve lift. This engine has no AVCS.

| Public name | Name here | Address |
|---|---|---|
| Base Timing Primary Cruise / Non-Cruise | Base Timing Low Lift Cruise / Non-Cruise | CDE48 / CDFD8 |
| Base Timing Reference Cruise / Non-Cruise (AVCS related) | Base Timing High Lift Cruise / Non-Cruise | CE168 / CE2F8 |
| Knock Correction Advance Max Cruise / Non-Cruise | Knock Correction Advance Max Low Lift / High Lift | see file |

High lift base timing is mostly 2 to 10 degrees higher from 1,400 to 4,000 rpm, and identical from 4,400 rpm.

- Timing Compensation (ECT) A and B are low lift. C and D are high lift.
- The settled idle target (CFA98, 650 rpm warm) was missing and is now Idle Speed Target Settled.
- Idle and closed loop fueling tables here are the automatic copies.

Not traced: the AVLS cold flag, idle modes 5 and 6, and what picks Idle Speed Target A or B.
