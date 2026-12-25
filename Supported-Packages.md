The drawing should match the part in your hand, so packages go by their proper names. `package` is always an object:

```json
{
  "kind": "diode",
  "subtype": "schottky",
  "part_number": "SS14",
  "package": { "id": "DO-214-AC" },
  "spec": { "reverse_voltage": "40 V", "forward_current": "1 A" }
}
```

![Drawings of 24 packages: diode, transistor and chip outlines, capacitor bodies, a 5 mm LED and the BPW34 photodiode](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/packages.png)

## By family

| Family | Package ids |
| --- | --- |
| Axial diodes | `DO-201-AA` `DO-201-AD` `DO-204-AH` `DO-204-AL` `R-6` `T-18` |
| Surface-mount diodes | `DO-213-AB` `DO-214-AA` `DO-214-AB` `DO-214-AC` |
| Small-outline | `SOT-23` `SOT-323` `TO-243-AA` |
| Leaded transistors | `TO-226-AA` `TO-218-AA` `TO-220-AB` `TO-220-AC` `TO-225-AA` `TO-247` `TO-264` |
| Metal cans | `TO-204-AA` `TO-205-AD` `TO-206-AA` |
| Chips | `01005` `0201` `0402` `0603` `0805` `1206` `1210` `1812` `2010` `2512` |
| Resistor bodies | `RES-AXIAL` `MELF-0102` `MELF-0204` `MELF-0207` |
| Capacitors | `CAP-RADIAL` `CAP-AXIAL` `CAP-DISC` `CAP-BEAD` `CAP-BOX` `CAP-TANTALUM` |
| Tantalum chips | `EIA-3216-12` `EIA-3216-18` `EIA-3528-12` `EIA-3528-21` `EIA-6032-15` `EIA-6032-28` `EIA-7343-20` `EIA-7343-31` `EIA-7343-43` `EIA-7360-38` |
| Optical | `LED-3MM` `LED-5MM` `LED-8MM` `LED-10MM` `LED-5MM-FLAT` `LED-RECT-2X5` `PLCC-2-3528` `LED-2835` `BPW34` |
| Press-packs | `DO-200-AA` `DO-200-AB` `DO-200-AC` |
| Name only, no drawing | `DO-200` `DO-200-AD` |

## The name you know

Many parts have an older or more common name. These work as they are:

| You can write | Same as |
| --- | --- |
| `DO-35`, `DO-41` | `DO-204-AH`, `DO-204-AL` |
| `SMA`, `SMB`, `SMC` | `DO-214-AC`, `DO-214-AA`, `DO-214-AB` |
| `TO-92`, `TO-126` | `TO-226-AA`, `TO-225-AA` |
| `TO-3`, `TO-39`, `TO-18` | `TO-204-AA`, `TO-205-AD`, `TO-206-AA` |
| `SOT-89`, `SC-62` | `TO-243-AA` |
| `Case A` to `Case D`, tantalum only | `EIA-3216-18`, `EIA-3528-21`, `EIA-6032-28`, `EIA-7343-31` |
| `T-1`, `T-1 3/4` | `LED-3MM`, `LED-5MM` |
| `1608M`, `2012M` and so on | Metric chip sizes: `0603`, `0805` |

The label prints the standard name first and yours after it, `DO-214-AA (SMB)`, where there is room.

`TANT-A` to `TANT-D` stopped working in v0.6.1. Use the EIA size, or `Case A` to `Case D`.

If your package is not here, leave out `package`, and `pinout` with it. You still get the symbol and the ratings. Then [ask for it](https://github.com/Reemuson/PARTS/wiki/Contributing#new-packages).

A package has to suit the part: a BJT in `LED-5MM` is an error. Tube bases are listed under [Vacuum Tubes](https://github.com/Reemuson/PARTS/wiki/Vacuum-Tubes#bases).
