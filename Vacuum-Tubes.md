Valves, tubes, bottles. As of v0.6.0, PARTS draws the symbol and the base with every pin named. No more counting around a B9A socket with a data book open.

![Nine tube labels: ECC83, EL84, GZ34, 300B, EM84, 0A2, 2D21, ZM1020 and 6CM5](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/tubes.png)

Bases are drawn **from below**, the way you see them when you are soldering the socket. Heater pins are ochre, and hollow pins are `ic` or `nc`: leave them alone.

## Start with a preset

There are 40, each with its pinout and ratings copied from a maker's datasheet:

| Type | Presets |
| --- | --- |
| Double triodes | `ecc81` `ecc82` `ecc83` `6sn7gta` |
| Power and output | `300b` `el34` `el84` `6l6gc` `6v6gta` `6f6g` `kt66` `6cm5` |
| Small pentodes | `ef86` `6ak5` `6u7g` `1t4` `5636` |
| Triode, directly heated | `26` |
| Mixed sections | `ecl82` `ech81` `6bl8` `6am8` |
| Rectifiers and diodes | `ez81` `gz34` `5y3gt` `eaa91` `6al5` `6h6` |
| Tuning indicators | `em34` `em80` `em84` `em87` |
| Regulators and references | `0a2` `0b2` `0d3` `85a2` |
| Nixies | `zm1020` `zm1040` |
| Thyratrons | `2d21` `2050` |

In the [Designer](https://github.com/Reemuson/PARTS/wiki/Label-Designer), search for the type and select **Add preset**. In Python:

```python
import src.api as parts

label = parts.label_from_vacuum_tube_preset("ecc83")
pdf = parts.render_label_pdf(label, layout="AVERY_L7157")
open("ecc83.pdf", "wb").write(pdf)
```

A preset is a transcription of one sheet, for labelling. Check the data for your own tube before you design with it.

There are complete jobs in [`vacuum_tube_collection.json`](https://github.com/Reemuson/PARTS/blob/main/config/examples/vacuum_tube_collection.json) and [`vacuum_tubes.json`](https://github.com/Reemuson/PARTS/blob/main/config/examples/vacuum_tubes.json).

## Any other tube

Name the base, then say what is on each pin:

```json
{
  "kind": "vacuum_tube",
  "subtype": "pentode",
  "part_number": "EL84",
  "base": "B9A",
  "pinout": {
    "1": "ic", "2": "g1", "3": "k,g3", "4": "h", "5": "h",
    "6": "ic", "7": "a", "8": "ic", "9": "g2"
  },
  "spec": {
    "equivalents": ["6BQ5"],
    "heater": {
      "type": "indirect",
      "supplies": [{ "voltage": "6.3 V", "current": "0.76 A" }]
    },
    "ratings": {
      "maker": "Philips",
      "system": "design_centre",
      "values": { "anode_voltage": "300 V", "anode_dissipation": "12 W" }
    }
  }
}
```

The symbol is drawn from that pinout. Tie `g3` to the cathode, as here, and the symbol shows it tied.

### Electrodes

| Write | For |
| --- | --- |
| `a` `k` `g` | Anode, cathode, the only grid |
| `g1` to `g5` | Numbered grids |
| `h` `hct` | Heater and its centre tap |
| `f` `fct` | Filament and its centre tap, when it is the cathode |
| `bp` `s` | Beam plates, internal shield |
| `d` `target` | Deflector and target of a tuning indicator |
| `pr` | Primer |
| `ic` `nc` | Internal connection (leave it alone), no connection |

- Two electrodes on a pin: `"k,g3"`.
- Two sections in one bottle: add a letter, as in `a@A` and `g@B`. A triode-pentode uses `@T` and `@P`.
- Nixie cathodes are `k@0` to `k@9`.
- A top cap is a pin called `cap`: `"cap": "a"`. For a second one, use `cap2`.

### Subtypes

`diode`, `double_diode`, `rectifier`, `triode`, `double_triode`, `tetrode`, `beam_tetrode`, `pentode`, `heptode`, `triode_pentode`, `triode_hexode`, `triode_heptode`, `multi_section`, `tuning_indicator`, `voltage_regulator`, `voltage_reference`, `numeric_indicator` and `thyratron`.

![Representative symbols for the 18 tube subtypes](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/tube-symbols.png)

### Bases

| Base | Pins |
| --- | --- |
| `B7G`, `B9A` | Miniature 7 and 9-pin (noval) |
| `OCTAL` | 8, with a spigot |
| `UX4` `UX5` `UX6` `UX7` | Pre-octal 4 to 7-pin |
| `MAGNOVAL` `DECAL` `DUODECAR` | 9, 10 and 12-pin |
| `B8A` | Rimlock, turned by the nib on the side of the envelope |
| `NEO-EIGHTAR`, `DUODECAL` | Neo Eightar and duodecal |
| `B13B` | 13-pin nixie base |
| `E8-10` | Subminiature, 8 flying leads |

## Ratings

The black tag tells you what kind of limit you are looking at:

| Tag | `system` |
| --- | --- |
| `DES CTR` | `design_centre` |
| `DES MAX` | `design_maximum` |
| `ABS MAX` | `absolute_maximum` |
| None | `not_stated` |

It matters. A design-centre 300 V already allows for ordinary supply variation; an absolute-maximum 300 V does not. Take all the limits on a label from the same sheet, and name its maker in `maker`.

## Choosing the drawing

![The ECC83 label with symbol and base, with the base only, and as text only](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/tube-modes.png)

| `illustration` | You get |
| --- | --- |
| `auto` | Symbol and base if they fit, otherwise the base, otherwise a list of pins. The default |
| `symbol_base`, `symbol`, `base` | Exactly that, or an error if it does not fit |
| `text_only` | A list of pins |

The symbol needs a label at least 55 mm wide, so `AVERY_L7144` never has one. `EJ_RANGE_24` has the most room and prints every preset in full.

### Job-wide settings

```json
{
  "schema_version": 1,
  "title": "Tube box",
  "layout": "AVERY_L7144",
  "vacuum_tube": { "illustration": "base", "on_unfit": "text_only", "heater_pins": "black" },
  "labels": [
    {
      "kind": "vacuum_tube",
      "subtype": "rectifier",
      "part_number": "GZ34",
      "base": "OCTAL",
      "pinout": { "1": "ic", "2": "h", "4": "a@A", "6": "a@B", "8": "h,k" },
      "spec": { "heater": { "type": "indirect", "supplies": [{ "voltage": "5 V", "current": "1.9 A" }] } }
    }
  ]
}
```

- `on_unfit`: `text_only` falls back to a pin list instead of stopping with an error. ECL82, ECH81, 6BL8 and the nixies need it on `AVERY_L7144`.
- `heater_pins`: use `black` on a black-only printer.

### Bases that are not listed

Describe the base once in the job and use its name in any label:

```json
{
  "schema_version": 1,
  "title": "Odd tubes",
  "layout": "AVERY_L7157",
  "vacuum_tube": {
    "bases": {
      "MY_BASE": {
        "designation": "Custom 5-pin",
        "view": "bottom",
        "layout": "circle",
        "positions_from": "schematic",
        "position_count": 5,
        "numbering": "clockwise"
      }
    }
  },
  "labels": [
    {
      "kind": "vacuum_tube",
      "subtype": "triode",
      "part_number": "Mystery triode",
      "base": "MY_BASE",
      "pinout": { "1": "h", "2": "a", "3": "g", "4": "k", "5": "h" },
      "spec": { "heater": { "type": "indirect", "supplies": [{ "voltage": "4 V", "current": "1 A" }] } }
    }
  ]
}
```

Pins can also be placed by coordinates, for flat or irregular bases. That, and everything else about tube labels, is in the [vacuum tube documentation](https://github.com/Reemuson/PARTS/blob/main/docs/vacuum-tubes.md).
