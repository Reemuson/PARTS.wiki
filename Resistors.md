The value goes in big letters, next to the colour bands and the codes you might find printed on the part.

![Nine resistor labels: 4.7 kΩ with no tolerance, 5 % and 1 %, a single 5-band axial body, 0.22 Ω, a zero-ohm link, and three chip resistors](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/resistors.png)

```json
{
  "kind": "resistor",
  "subtype": "fixed",
  "spec": { "resistance": "4.7 kΩ", "tolerance": "1 %" }
}
```

With no package, the label shows both the 4-band and 5-band versions and the matching 3 and 4-digit SMD codes, so one label suits a drawer of mixed stock.

The tolerance band is drawn only if you give a tolerance. PARTS will not assume 5 %.

## One particular axial resistor

Choose `RES-AXIAL` and a band count to show a single body:

```json
{
  "kind": "resistor",
  "subtype": "fixed",
  "package": { "id": "RES-AXIAL" },
  "spec": { "resistance": "4.7 kΩ", "tolerance": "1 %", "power_rating": "0.25 W", "band_count": 5 }
}
```

`band_count` is 4 or 5 and needs a tolerance.

## Chip resistors

Give the package and, if you like, the code printed on the part:

```json
{
  "kind": "resistor",
  "subtype": "fixed",
  "package": { "id": "1206" },
  "spec": {
    "resistance": "1 kΩ",
    "tolerance": "1 %",
    "power_rating": "0.25 W",
    "marking": { "kind": "code", "text": "01B" }
  }
}
```

| Code | Style | Value |
| --- | --- | --- |
| `472` | 3-digit | 4.7 kΩ |
| `4701` | 4-digit | 4.7 kΩ |
| `01B` | EIA-96 | 1 kΩ |
| `R22` | R as the decimal point | 0.22 Ω |
| `000` | Zero-ohm link | 0 Ω |

PARTS decodes the marking and refuses it if it disagrees with the resistance. Handy when you are squinting at a reel. For tiny parts with nothing on them, use `{ "kind": "unmarked" }`.

Sizes run from 01005 to 2512, plus three MELF sizes. Metric names such as `2012M` work too.

## Pots and trimmers

Set `subtype` to `potentiometer`, `trimmer_potentiometer`, `trimmer`, `trimmer_resistor`, `preset`, `variable`, `adjustable` or `rheostat` to get the matching symbol:

```json
{
  "kind": "resistor",
  "subtype": "potentiometer",
  "spec": { "resistance": "10 kΩ", "tolerance": "20 %" }
}
```

## Fields

| `spec` field | Example |
| --- | --- |
| `resistance` (required) | `"4.7 kΩ"` |
| `tolerance` | `"1 %"` |
| `power_rating` | `"0.25 W"` |
| `temperature_coefficient` | `"100 ppm/°C"` |
| `temperature_range` | `"-55 °C..+155 °C"` |
| `band_count`, `marking` | Fixed resistors only, as above |
