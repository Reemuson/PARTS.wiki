A job is one JSON file: a title, a label sheet and a list of labels.

```json
{
  "schema_version": 1,
  "title": "Bench stock",
  "layout": "AVERY_L7144",
  "options": { "draw_outlines": false },
  "labels": [
    { "kind": "resistor", "subtype": "fixed", "spec": { "resistance": "10 kΩ", "tolerance": "1 %" } },
    null,
    { "kind": "resistor", "subtype": "fixed", "spec": { "resistance": "22 kΩ", "tolerance": "1 %" } }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `schema_version` | Always `1`. Required |
| `title` | Required. Used for the default file name |
| `layout` | Required. One of the four [layouts](https://github.com/Reemuson/PARTS/wiki/Layouts-and-Printing) |
| `labels` | Required. Filled left to right, then down. `null` leaves a position blank |
| `options.draw_outlines` | `true` prints an outline around every label |
| `vacuum_tube` | Defaults and custom bases for [tubes](https://github.com/Reemuson/PARTS/wiki/Vacuum-Tubes) |
| `metadata` | Your own notes. Never printed |

There is no quantity field. For five of the same label, list it five times, or let the [Designer](https://github.com/Reemuson/PARTS/wiki/Label-Designer) or a [short script](https://github.com/Reemuson/PARTS/wiki/Python-Recipes) do it.

## A label

```json
{
  "kind": "transistor",
  "subtype": "mosfet",
  "part_number": "IRLZ44N",
  "package": { "id": "TO-220-AB" },
  "pinout": { "1": "g", "2": "d", "3": "s" },
  "spec": {
    "channel": "n",
    "mode": "enhancement",
    "drain_source_voltage": "55 V",
    "continuous_drain_current": "47 A"
  },
  "metadata": { "location": "Drawer 12" }
}
```

| Field | Meaning |
| --- | --- |
| `kind`, `subtype` | What the part is. See [Supported Components](https://github.com/Reemuson/PARTS/wiki/Supported-Components) |
| `part_number` | The title of the label. A resistor or capacitor without one is titled by its value |
| `package` | Always an object with an `id`. See [Supported Packages](https://github.com/Reemuson/PARTS/wiki/Supported-Packages) |
| `pinout` | Pin number to terminal name |
| `spec` | The values to print |
| `metadata` | Your notes: supplier, location, datasheet. Never printed |

Leave out what you do not know. PARTS prints what you give it and does not guess a tolerance, a rating or a pinout.

## Values and units

Write a value as a string, with a number and a unit:

| Quantity | Units |
| --- | --- |
| Resistance | `mΩ` `Ω` `kΩ` `MΩ` (or `ohm`) |
| Capacitance | `pF` `nF` `µF` `mF` `F` |
| Voltage | `mV` `V` `kV` `VAC` `VDC` |
| Current | `µA` `mA` `A` |
| Power | `mW` `W` |
| Time | `ns` `µs` `ms` `s` |
| Frequency | `Hz` `kHz` `MHz` `GHz` |
| Length | `mm`; also `in` for fasteners |
| Wavelength | `nm` |
| Luminous intensity | `mcd` |
| Temperature | `°C` |
| Temperature coefficient | `ppm/°C` `ppm/K` |
| Transconductance | `µS` `mS` `S` `mA/V` |
| Charge | `nC` `µC` `mC` |
| Energy | `µJ` `mJ` `J` |
| Angle | `°` |
| Tolerance | `%`, or an absolute value such as `0.5 pF` |

If µ is awkward to type, `uF`, `uA` and `us` work. A range has two dots: `"-40 °C..+105 °C"`.

The unit has to suit the field, so a resistance in volts is an error. Write `0.25 W` rather than `1/4 W`; the label turns it into a fraction. The [quantity contract](https://github.com/Reemuson/PARTS/blob/main/docs/config-quantities.md) has the complete rules.

## Package options

Some packages take more than an `id`:

| Option | Use |
| --- | --- |
| `material` | `glass`, `blue` or `metallic` body on an axial diode |
| `lead_pitch_mm` | Radial, disc and box capacitors |
| `body_diameter_mm`, `body_height_mm`, `body_length_mm` | Capacitor bodies, to match the one in your hand |

```json
{
  "kind": "capacitor",
  "subtype": "electrolytic",
  "package": { "id": "CAP-RADIAL", "body_diameter_mm": 6.3, "body_height_mm": 11, "lead_pitch_mm": 2.5 },
  "spec": { "capacitance": "100 µF", "rated_voltage": "25 V", "tolerance": "20 %" }
}
```

Fasteners have [dimension overrides](https://github.com/Reemuson/PARTS/wiki/Fasteners#odd-sizes) and tubes can have [custom bases](https://github.com/Reemuson/PARTS/wiki/Vacuum-Tubes#bases-that-are-not-listed).

## Pinouts

Pinouts vary between makers, even for the same package, so a transistor's leads are only named when you give them. A `pinout` needs a `package` to go with it.

- Transistors: `b` `c` `e`, `g` `d` `s`, `g` `c` `e`, or `mt1` `mt2` `g`
- Diodes: `A` and `K`. Axial, MELF and two-lead SMD diodes default to 1 = A, 2 = K
- Shared pins: `K1/A2`
- TO-204-AA (TO-3): pins `1` and `2`, and `case`

## The complete definition

The [job schema](https://github.com/Reemuson/PARTS/blob/main/schema/parts-job-v1.schema.json) is the machine-readable definition, and the [specification](https://github.com/Reemuson/PARTS/blob/main/docs/SPEC.md) describes the behaviour behind it.
