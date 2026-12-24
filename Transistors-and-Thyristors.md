The thing you always look up is the pinout, so PARTS prints it on the leads.

![Six transistor labels: BC547, IRLZ44N, J113, MJ15003 in a TO-204 can, C106D and BT136-600E](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/transistors.png)

```json
{
  "kind": "transistor",
  "subtype": "bjt",
  "part_number": "BD135",
  "package": { "id": "TO-225-AA" },
  "pinout": { "1": "e", "2": "c", "3": "b" },
  "spec": {
    "polarity": "npn",
    "collector_emitter_voltage": "45 V",
    "peak_collector_current": "1.5 A",
    "power_dissipation": "10 W",
    "dc_current_gain_min": "63",
    "dc_current_gain_max": "250"
  }
}
```

Take the pinout from the datasheet of the exact part. Two makers' versions of the same transistor can be wired differently, and PARTS prints what you tell it.

## What each type needs

| Subtype | Say this | Pin names |
| --- | --- | --- |
| `bjt`, `darlington` | `polarity`: `npn` or `pnp` | `b` `c` `e` |
| `mosfet` | `channel`: `n` or `p`; `mode`: `enhancement` or `depletion` | `g` `d` `s` |
| `jfet` | `channel` | `g` `d` `s` |
| `igbt` | `channel` | `g` `c` `e` |
| `scr` | | `a` `k` `g` |
| `triac` | | `mt1` `mt2` `g` |

## Ratings

| For | Fields |
| --- | --- |
| BJT, Darlington | `collector_emitter_voltage`, `continuous_collector_current`, `peak_collector_current`, `power_dissipation`, `dc_current_gain_min`, `dc_current_gain_max`, `transition_frequency` |
| MOSFET | `drain_source_voltage`, `continuous_drain_current`, `drain_source_on_resistance`, `gate_threshold_voltage`, `gate_charge`, `power_dissipation` |
| JFET | `drain_source_voltage`, `zero_gate_drain_current`, `gate_source_cutoff_voltage`, `transconductance` |
| IGBT | `collector_emitter_voltage`, `continuous_collector_current`, `collector_emitter_saturation_voltage` |
| SCR, TRIAC | `repetitive_peak_off_state_voltage`, `rms_on_state_current`, `gate_trigger_current`, `gate_trigger_voltage`, `holding_current` |

Pick the four or five that help you choose a part. More will fit on a bigger [layout](https://github.com/Reemuson/PARTS/wiki/Layouts-and-Printing), but the label is there to save you a trip to the datasheet, not to replace it.

## TO-3 cans

`TO-204-AA` is the JEDEC name for TO-3. Its third terminal is the can itself:

```json
{
  "kind": "transistor",
  "subtype": "bjt",
  "part_number": "MJ15003",
  "package": { "id": "TO-204-AA" },
  "pinout": { "1": "b", "2": "e", "case": "c" },
  "spec": {
    "polarity": "npn",
    "collector_emitter_voltage": "140 V",
    "continuous_collector_current": "20 A",
    "power_dissipation": "250 W"
  }
}
```
