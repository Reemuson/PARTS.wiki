Every label has a `kind` and a `subtype`. The subtype picks the symbol and decides which values make sense.

| `kind` | `subtype` | Page |
| --- | --- | --- |
| `resistor` | `fixed`, `adjustable`, `variable`, `rheostat`, `preset`, `trimmer_resistor`, `potentiometer`, `trimmer_potentiometer`, `trimmer` | [Resistors](https://github.com/Reemuson/PARTS/wiki/Resistors) |
| `capacitor` | `standard`, `ceramic`, `monolithic`, `film`, `mica`, `paper`, `electrolytic`, `tantalum`, `polymer`, `supercapacitor`, `variable`, `trimmer` | [Capacitors](https://github.com/Reemuson/PARTS/wiki/Capacitors) |
| `diode` | `standard`, `rectifier`, `signal`, `fast_recovery`, `schottky`, `zener`, `led`, `photodiode`, `varactor`, `tunnel`, `tvs`, `dual_series`, `dual_common_cathode`, `dual_common_anode` | [Diodes and LEDs](https://github.com/Reemuson/PARTS/wiki/Diodes-and-LEDs) |
| `transistor` | `bjt`, `darlington`, `mosfet`, `jfet`, `igbt`, `scr`, `triac` | [Transistors and Thyristors](https://github.com/Reemuson/PARTS/wiki/Transistors-and-Thyristors) |
| `vacuum_tube` | 18 types, from `diode` to `thyratron` | [Vacuum Tubes](https://github.com/Reemuson/PARTS/wiki/Vacuum-Tubes) |
| `fastener` | 19 types of screw, bolt, nut and washer | [Fasteners](https://github.com/Reemuson/PARTS/wiki/Fasteners) |

Integrated circuits are not supported yet. The schema has a place for them, but the engine will reject the label.

## Symbols

![The 28 schematic symbols PARTS draws for capacitors, diodes, resistors and transistors](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/symbols.png)

The symbol follows the data. An N-channel enhancement MOSFET and a P-channel depletion one get different drawings, and a bidirectional TVS is not drawn as a unidirectional one. Tube symbols are built from the pinout you enter; see [Vacuum Tubes](https://github.com/Reemuson/PARTS/wiki/Vacuum-Tubes).

For the bodies and leads, see [Supported Packages](https://github.com/Reemuson/PARTS/wiki/Supported-Packages).
