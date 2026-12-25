A capacitor label shows the value, the type and dielectric, and a body that looks like the one in the drawer.

![Six capacitor labels: a ceramic disc, an MLCC, a box film capacitor, radial and axial electrolytics and a tantalum chip](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/capacitors.png)

```json
{
  "kind": "capacitor",
  "subtype": "monolithic",
  "package": { "id": "0805" },
  "spec": {
    "capacitance": "100 nF",
    "tolerance": "10 %",
    "rated_voltage": "50 V",
    "dielectric": "X7R"
  }
}
```

The small code under the drawing (`104K` here) is worked out from the capacitance and tolerance.

## Which subtype?

| Subtype | Use it for |
| --- | --- |
| `ceramic` | Disc ceramics |
| `monolithic` | MLCCs, chip or leaded |
| `film`, `mica`, `paper` | As named |
| `electrolytic`, `tantalum`, `polymer`, `supercapacitor` | As named, with the polarised symbol |
| `variable`, `trimmer` | Tuning and trimmer capacitors |
| `standard` | Prints as Ceramic |

## Bodies

| Package | Sizes you can set |
| --- | --- |
| `CAP-RADIAL` | `body_diameter_mm`, `body_height_mm`, `lead_pitch_mm` |
| `CAP-AXIAL` | `body_length_mm`, `body_diameter_mm` |
| `CAP-DISC` | `body_diameter_mm`, `lead_pitch_mm` |
| `CAP-BEAD` | `body_length_mm`, `body_width_mm`, `lead_pitch_mm` |
| `CAP-BOX` | `body_length_mm`, `body_height_mm`, `body_width_mm`, `lead_pitch_mm` |
| `0402` … `2512`, `EIA-3216-18` and the other EIA tantalum sizes | None, the name fixes the size |

Set the size when it is how you tell your capacitors apart. A 6.3 × 11 mm electrolytic looks different from a squat one, and a radial can also has its size and lead pitch printed on the label. Discs, beads and boxes print the pitch.

```json
{
  "kind": "capacitor",
  "subtype": "electrolytic",
  "package": { "id": "CAP-RADIAL", "body_diameter_mm": 6.3, "body_height_mm": 11, "lead_pitch_mm": 2.5 },
  "spec": {
    "capacitance": "100 µF",
    "tolerance": "20 %",
    "rated_voltage": "25 V",
    "temperature_range": "-40 °C..+105 °C"
  }
}
```

## Variable capacitors

These take a range instead of a single value:

```json
{
  "kind": "capacitor",
  "subtype": "trimmer",
  "spec": { "minimum_capacitance": "5 pF", "maximum_capacitance": "30 pF", "rated_voltage": "100 V" }
}
```

## Other fields

`esr`, `ripple_current` and `leakage_current` are there for electrolytics and power supply work, and `test_frequency` for the values that depend on it.
