# Subaru ECUFlash definitions

Expanded ECUFlash definitions for several Subaru 32-bit (Denso SH7058) ECUs, with extra tables, help text, worked examples for transient (Tau) fueling, and notes on how the ECU logic works.

> **Not tested on a car.** Every file parses as XML, and table values were read back from a ROM. Only the 2016 STI and S209 files are known to have been opened in ECUFlash. Definitions can be wrong. Check a table before changing it, keep a copy of your original ROM, and log after any change. A bad tune can destroy an engine. Use at your own risk.

## Which file for which ROM

Match the internal ID of your ROM, not just the car. The same car can have several ROM versions, and addresses move between them.

| Car | ROM ID | File | Also needs |
|---|---|---|---|
| 2005 Legacy GT, manual | A2WC521N | `stock/A2WC521N.xml` | base |
| 2006 Legacy GT, manual | A2WF200N | `stock/A2WF200N.xml` | base |
| 2005 Outback XT, manual | A2WC522S | `stock/A2WC522S_plus.xml` | `A2WC521N.xml`, base |
| 2006 Outback XT, manual | A2WF200S | `stock/A2WF200S_plus.xml` | `A2WF200N.xml`, base |
| 2009 Forester XT, automatic | AZ1G101R | `stock/AZ1G101R_plus.xml` | base |
| 2010 Impreza 2.5i, automatic | EZ1GB10H | `stock/EZ1GB10H_plus.xml` | base |
| 2008/09 STI, manual | AZ1G202I | `stock/AZ1G202I_plus.xml` | base |
| 2015 STI, earlier ROM | AE5R100V | `stock/AE5R100V_plus.xml` | base |
| 2015 STI, later ROM | AE5R101V | `stock/AE5R101V_plus.xml` | base |
| 2016 STI | AE5T200V | `stock/AE5T200V_plus_AVCS.xml` | base |
| 2018 STI | AE5Z000V | `stock/AE5Z000V_plus.xml` | base |
| 2019 STI S209 | AE5Z322T | `stock/AE5Z322T_plus.xml` | base |
| 2009 Forester XT with DimeMod | ZZ1G101R_DM24000 | `dimemod/ZZ1G101R_DM24000_EF_plus.xml` | `AZ1G101R_plus.xml`, base |
| 2015 STI with DimeMod | ZE5R101V_DM23100 | `dimemod/ZE5R101V_DM23100_EF_plus_AVCS.xml` | `AE5R101V_plus.xml`, base |

"Base" is `base/32BITBASE_plus.xml`. The two Legacy GT files are the existing public definitions, not expanded. They are here because the Outback files build on them. The DimeMod files are only useful with a DimeMod ROM.

## Install

1. Back up your ECUFlash `rommetadata` folder.
2. Copy in the file for your ROM and the files it needs.
3. Remove any other file with the same ID, including your existing `32BITBASE.xml`. ECUFlash should only see one file per ID.
4. Restart ECUFlash and open your ROM.

## Notes

- [Transient (Tau) fueling](notes/tau-transient-fueling.md)
- [Dash MPG correction](notes/dash-mpg-correction.md)
- [2005 and 2006 Outback XT](notes/outback-xt-2005-2006.md)
- [2009 Forester XT](notes/forester-xt-2009.md)
- [2010 Impreza 2.5i, including valve lift (AVLS)](notes/impreza-2.5i-2010.md)
- [2008/09 STI](notes/sti-2008-2009.md)
- [2015 and 2016 STI](notes/sti-2015-2016.md)
- [2018 STI](notes/sti-2018.md)
- [S209 and its factory strategy](notes/sti-s209.md)
- [32BITBASE changes](notes/32bitbase-changes.md)

## Credits

This builds on work by the RomRaider community and SubaruDefs contributors (Merp, RomRaider, TD-D), Tactrix, Riley McDowell's OpenFlatFour, Dmitry Ilatovsky's DimeMod and MattPerser's SubaruRoms. Claude (Anthropic) helped match tables, trace code and write the notes.

**See [CREDITS.md](CREDITS.md) for who did what.** Please keep the credits if you share these files.

If something is wrong, open an issue with your ROM ID and the table name.
