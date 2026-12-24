![Six diode labels: 1N4007, 1N4148, SS14, 1N4742, BAV99 and MBR20100CT](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/diodes.png)

```json
{
  "kind": "diode",
  "subtype": "zener",
  "part_number": "1N4742",
  "package": { "id": "DO-204-AL", "material": "glass" },
  "spec": { "zener_voltage": "12 V", "power_dissipation": "1 W" }
}
```

Every diode needs a `part_number`. For the package, `DO-41` works as another name for `DO-204-AL`, but DO-35 (the 1N4148) has to be entered as `DO-204-AH`.

`material` sets the look of an axial body: leave it out for the usual finish (glass for `DO-204-AH`, black epoxy for `DO-204-AL`), or use `glass`, `blue` or `metallic`.

## Useful fields

| Subtype | Fields |
| --- | --- |
| `rectifier`, `signal`, `fast_recovery` | `reverse_voltage`, `forward_current`, `forward_voltage`, `reverse_recovery_time` |
| `schottky` | `reverse_voltage`, `forward_current`, `forward_voltage` |
| `zener` | `zener_voltage`, `zener_test_current`, `power_dissipation` |
| `tvs` | `directionality`, `stand_off_voltage`, `breakdown_voltage`, `clamp_voltage`, `peak_current`, `peak_power` |
| `varactor` | `minimum_capacitance`, `maximum_capacitance`, `reverse_voltage` |
| `photodiode` | `reverse_voltage`, `wavelength`, `viewing_angle`, `power_dissipation`, `minimum_capacitance`, `maximum_capacitance`, `test_voltage` |
| `led` | See [LEDs](https://github.com/Reemuson/PARTS/wiki/Diodes-and-LEDs#leds) |

`directionality` is `unidirectional` or `bidirectional`, and changes the symbol.

## Dual diodes

Give the pinout and the junction type:

```json
{
  "kind": "diode",
  "subtype": "dual_common_cathode",
  "part_number": "MBR20100CT",
  "package": { "id": "TO-220-AB" },
  "pinout": { "1": "A1", "2": "K", "3": "A2" },
  "spec": { "junction": "schottky", "reverse_voltage": "100 V", "forward_current": "20 A" }
}
```

Axial, MELF and two-lead SMD diodes do not need a pinout: pin 1 is the anode and pin 2 the cathode unless you say otherwise. For an LED or a `TO-220-AC` diode, give one if you want the leads named.

## LEDs

The wavelength sets the colour, so the label looks like the LED.

![Six LED labels: red 3 mm, green 5 mm, water-clear blue 5 mm, yellow flat-top, red rectangular and a blue 0805 chip](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/leds.png)

```json
{
  "kind": "diode",
  "subtype": "led",
  "part_number": "Blue 5 mm",
  "package": { "id": "LED-5MM" },
  "pinout": { "1": "A", "2": "K" },
  "spec": {
    "wavelength": "470 nm",
    "forward_current": "20 mA",
    "forward_voltage": "3.2 V",
    "lens": "water clear"
  }
}
```

For generic LEDs with no part number, use a description as the `part_number`, as here.

- `lens` is `diffused` or `water clear`.
- Round LEDs get their A and K captions when you give the pinout.
- `luminous_intensity` (in mcd) and `viewing_angle` (`"30°"`) print too.

Bodies: `LED-3MM`, `LED-5MM`, `LED-8MM`, `LED-10MM`, `LED-5MM-FLAT`, `LED-RECT-2X5` and the chip sizes.
