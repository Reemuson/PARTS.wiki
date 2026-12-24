Because the M3 and M4 screws always end up in the same drawer.

![Six metric labels: a socket cap screw, a button head, a countersunk screw, a hex bolt, a nylon insert lock nut and a plain washer](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/fasteners-metric.png)

```json
{
  "kind": "fastener",
  "subtype": "socket_cap_screw",
  "spec": {
    "thread": "M4",
    "length": "12 mm",
    "standard": { "id": "ISO 4762" },
    "property_class": "12.9",
    "finish": "black_oxide"
  }
}
```

The side view is drawn in proportion, so an M4 × 12 looks shorter than an M4 × 30.

## Types

| Type | Subtypes | Needs |
| --- | --- | --- |
| Screws and bolts | `socket_cap_screw`, `button_head_screw`, `flanged_button_head_screw`, `countersunk_screw`, `hex_bolt`, `hex_screw` | `thread`, `length` |
| Set screws | `flat_point_set_screw`, `cone_point_set_screw`, `dog_point_set_screw`, `cup_point_set_screw` | `thread`, `length` |
| Nuts | `hex_nut`, `high_hex_nut`, `thin_hex_nut`, `nylon_insert_lock_nut`, `thin_nylon_insert_lock_nut` | `thread` |
| Washers | `plain_washer`, `chamfered_plain_washer`, `small_series_plain_washer`, `large_series_plain_washer` | `nominal_size` |

A `hex_bolt` is part-threaded and a `hex_screw` is threaded to the head.

## Sizes

- **Metric:** M2 to M12. `M4` means the coarse pitch; write `M4x0.5` for a fine one.
- **Inch:** #0 to 1/2 in, with the thread count and series, such as `#6-32 UNC` or `1/4-28 UNF`.

Inch lengths can be fractions: `"1/2 in"` or `"1 1/4 in"`.

![Three inch labels: a #6-32 socket cap screw, a 1/4-28 hex head screw and a #10-32 cup point set screw](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/fasteners-inch.png)

```json
{
  "kind": "fastener",
  "subtype": "hex_screw",
  "spec": {
    "thread": "1/4-28 UNF",
    "length": "1 in",
    "grade": "SAE J429 Grade 5",
    "finish": "zinc_clear"
  }
}
```

## Strength, material and finish

| Field | Values |
| --- | --- |
| `property_class` | Metric screws and bolts: `8.8`, `10.9`, `12.9`, `A2-70`. Set screws: `45H`, `A2-21H`. Nuts: `8`, `A2-70`, or `04`, `A2-035` for thin ones |
| `grade` | Inch: `SAE J429 Grade 5` and similar |
| `hardness_class` | Washers: `200 HV`, `300 HV` |
| `material` | `steel`, `alloy_steel`, `stainless_a2`, `stainless_a4`, `brass`, `nylon` |
| `finish` | `plain`, `black_oxide`, `zinc_plated`, `zinc_clear`, `zinc_yellow` |

The finish sets the colour of the drawing. A class that does not belong with the thread or type is an error.

## Standards

`standard` is optional. Give one and PARTS prints its number and draws to representative dimensions from it. DIN 912, DIN 934, DIN 985 and ISO 7380 only cover a few small coarse sizes; other sizes keep the number and get the generic drawing.

| Type | Standards |
| --- | --- |
| Socket cap | ISO 4762, AS 1420, DIN 912 |
| Button head, flanged, countersunk | ISO 7380-1, ISO 7380-2, ISO 10642 |
| Hex bolt, hex screw | ISO 4014 and AS 1110.1, ISO 4017 and AS 1110.2 |
| Set screws | ISO 4026 to ISO 4029 |
| Nuts | ISO 4032, 4033, 4035, 7040, 10511, AS 1112.1, DIN 934, DIN 985 |
| Washers | ISO 7089, 7090, 7092, 7093-1 |
| Inch | ASME B18.3, B18.2.1, B18.2.2, B18.16.6, B18.21.1 |

A label records the standard you say the part was sold to. It is for finding the right screw, not for certifying it.

## Drawing scale

Fasteners are drawn at half their real size. If one is too big for that, it is drawn smaller and the label says so: the **45%** in the corner of the nut and washer labels above means 45 % of real size.

## Odd sizes

`dimensions` replaces a standard or default size, in millimetres or inches:

```json
{
  "kind": "fastener",
  "subtype": "plain_washer",
  "spec": {
    "nominal_size": "M6",
    "material": "stainless_a2",
    "dimensions": { "outer_diameter": "18 mm", "thickness": "1.6 mm" }
  }
}
```

The names of the dimensions for each type, and the rules for combining them, are in the [fastener documentation](https://github.com/Reemuson/PARTS/blob/main/docs/mechanical-fasteners.md).
