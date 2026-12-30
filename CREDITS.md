# Credits

Most of what is here rests on work other people did first. This project expands it and is not affiliated with or endorsed by any of them.

## Definitions

**RomRaider community and SubaruDefs contributors**
The table names, scalings, descriptions and most of the original addresses come from the public Subaru definitions developed on the [RomRaider forum](http://www.romraider.com) and in SubaruDefs: [Merp](https://github.com/Merp/SubaruDefs), [RomRaider](https://github.com/RomRaider/SubaruDefs) and [TD-D](https://github.com/TD-D/SubaruDefs) (Alpha branch).

- `base/32BITBASE_plus.xml` is the community 32BITBASE with edited descriptions.
- `stock/A2WC521N.xml` and `stock/A2WF200N.xml` are community definitions in the versions Tactrix cleaned up and merged from the RomRaider Alpha branch in 2014. They are included unchanged because the Outback files need them.
- The 2018 STI and 2010 Impreza files start from the TD-D Alpha branch definitions.
- The Forester file also uses table names and addresses from RomRaider's AZ1G101R definition.
- The 2008/09 STI file starts from RomRaider's AZ1G201I definition, with its extended tables ported from the Forester file (same ECU generation and model year).

**DimeMod, by Dmitry Ilatovsky**
The DimeMod ROMs, their features and the original ZE5R101V_DM23100 and ZZ1G101R_DM24000 definitions. The files in `dimemod/` are expanded versions of those definitions. They only work with a DimeMod ROM, which has to be bought from its author. If you are the author and want them changed or removed, open an issue and they will be.

## Research

**[OpenFlatFour](https://github.com/rileymcdowell/OpenFlatFour), by Riley McDowell and contributors**
The decompile and documentation of the 2016 STI ROM AE5T110V. Many of the added tables, and much of the explanation of how the ECU uses them, were traced from it. Copyright (c) 2026, dual-licensed MIT or Apache-2.0. The MIT license is in [`licenses/`](licenses/OpenFlatFour-LICENSE-MIT.txt).

**[SubaruRoms](https://github.com/MattPerser/SubaruRoms), by MattPerser**
The stock ROM collection used for comparison.

**The S209 owner on the RomRaider forum (topic 18232)**
Shared the only S209 ROM read found, which made that definition possible.

## Tools

**ECUFlash, by Tactrix**
The editor these definitions are written for. Tactrix also prepared the 2014 versions of the Legacy GT files.

**Claude, by Anthropic**
Used to match tables between ROMs, trace code, write help text and write the notes.

## Rights

Subaru, STI and DENSO are trademarks of their owners. This is an unofficial project and includes no factory ROM images.

The SubaruDefs copy used here had no license file, and no license terms were found in the DimeMod definitions. For that reason this repo does not grant a license over their work. Please keep these credits if you share or build on these files.

Missing or credited wrong? Open an issue.
