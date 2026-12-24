# PARTS — Package And Reference Tagging System

PARTS is a Python-based labelling engine for electronic components and fasteners. It generates PDF label sheets with electrical symbols, package drawings and key specifications, for electronics labs, workshops and makerspaces.

Most label tools only print text. PARTS prints meaning:

- Electrical symbols that match the device type
- Package drawings that match the real component, with the pins named
- Key electrical limits at a glance
- The same format for every part in the drawer

![Nine PARTS labels: a 4.7 kΩ resistor with its colour bands, an electrolytic capacitor, a 1N4148, a red LED, a BC547, an IRLZ44N, ECC83 and EL84 tubes and an M4 socket cap screw](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/labels-mixed.png)

## Ways to use PARTS

| You want to… | Use |
| --- | --- |
| Make a sheet of labels in the browser | [Label Designer](https://github.com/Reemuson/PARTS/wiki/Label-Designer): nothing to install |
| Run jobs from files, or keep them in Git | [Getting Started](https://github.com/Reemuson/PARTS/wiki/Getting-Started) with Python |
| Turn a parts spreadsheet into labels | [Python Recipes](https://github.com/Reemuson/PARTS/wiki/Python-Recipes) |

Both use the same engine and the same JSON job file, so you can start in the Designer and move to Python later, or the other way around.

## What it labels

| Family | Covers |
| --- | --- |
| [Resistors](https://github.com/Reemuson/PARTS/wiki/Resistors) | Colour bands, SMD codes, potentiometers and trimmers |
| [Capacitors](https://github.com/Reemuson/PARTS/wiki/Capacitors) | Ceramic, film, electrolytic, tantalum, supercapacitors, variables |
| [Diodes and LEDs](https://github.com/Reemuson/PARTS/wiki/Diodes-and-LEDs) | Rectifier, signal, Schottky, Zener, TVS, varactor, photodiode, dual diodes, LEDs in their own colour |
| [Transistors and Thyristors](https://github.com/Reemuson/PARTS/wiki/Transistors-and-Thyristors) | BJT, Darlington, MOSFET, JFET, IGBT, SCR, TRIAC |
| [Vacuum Tubes](https://github.com/Reemuson/PARTS/wiki/Vacuum-Tubes) | Symbols, base pinouts and 40 ready-made presets |
| [Fasteners](https://github.com/Reemuson/PARTS/wiki/Fasteners) | Metric and inch screws, bolts, nuts, set screws and washers |

Integrated circuits are not supported yet.

## Reference

- [Supported Components](https://github.com/Reemuson/PARTS/wiki/Supported-Components) and [Packages](https://github.com/Reemuson/PARTS/wiki/Supported-Packages): everything it can draw
- [Configuration Reference](https://github.com/Reemuson/PARTS/wiki/Configuration-Reference): the job file, units, packages and pinouts
- [Layouts and Printing](https://github.com/Reemuson/PARTS/wiki/Layouts-and-Printing): label stock, and getting it to line up
- [Troubleshooting](https://github.com/Reemuson/PARTS/wiki/Troubleshooting): error messages and common questions
- [Contributing](https://github.com/Reemuson/PARTS/wiki/Contributing): bugs, ideas, new packages

PARTS is not an inventory management system or CAD tool.

This wiki covers PARTS v0.6.0 and Label Designer 0.3.0. See the [changelog](https://github.com/Reemuson/PARTS/blob/main/CHANGELOG.md) for what is new.
