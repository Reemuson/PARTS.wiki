The command line is a thin layer over a small Python API. Save each script in the repository folder and run it from there, with the [environment set up](https://github.com/Reemuson/PARTS/wiki/Getting-Started).

## A drawer of resistors

E12 values from 10 Ω to 820 kΩ, which is 60 labels on one sheet of L7144:

```python
import src.api as parts

E12 = ("1.0", "1.2", "1.5", "1.8", "2.2", "2.7", "3.3", "3.9", "4.7", "5.6", "6.8", "8.2")
DECADES = ((10, "Ω"), (100, "Ω"), (1, "kΩ"), (10, "kΩ"), (100, "kΩ"))

labels = [
    {
        "kind": "resistor",
        "subtype": "fixed",
        "spec": {"resistance": f"{float(value) * scale:g} {unit}", "tolerance": "1 %"},
    }
    for scale, unit in DECADES
    for value in E12
]
job = {"schema_version": 1, "title": "E12 resistors", "layout": "AVERY_L7144", "labels": labels}

with open("resistors.pdf", "wb") as pdf:
    pdf.write(parts.render_job_pdf(job))
```

## From a spreadsheet

Export your parts as `parts.csv`:

```csv
part_number,subtype,package,reverse_voltage,forward_current,quantity
1N4007,rectifier,DO-41,1000 V,1 A,2
1N5819,schottky,DO-41,40 V,1 A,1
1N4148,signal,DO-204-AH,100 V,150 mA,3
```

Then turn each row into labels:

```python
import csv
import src.api as parts

labels = []
with open("parts.csv", encoding="utf-8-sig", newline="") as source:
    for row in csv.DictReader(source):
        label = {
            "kind": "diode",
            "subtype": row["subtype"],
            "part_number": row["part_number"],
            "package": {"id": row["package"]},
            "spec": {
                "reverse_voltage": row["reverse_voltage"],
                "forward_current": row["forward_current"],
            },
        }
        labels += [label] * int(row["quantity"])

job = {"schema_version": 1, "title": "Diodes", "layout": "AVERY_L7157", "labels": labels}
report = parts.validate_job(job)
for problem in report.errors:
    print(f"Label {problem.label_index}: {problem.path}: {problem.message}")

if report.ok:
    with open("diodes.pdf", "wb") as pdf:
        pdf.write(parts.render_job_pdf(job))
```

`validate_job` reports every label that fails, which beats fixing a long spreadsheet one error at a time.

## Your tubes, from presets

```python
import src.api as parts

shelf = ["ecc83", "ecc83", "el84", "el84", "gz34"]
job = {
    "schema_version": 1,
    "title": "Tube shelf",
    "layout": "EJ_RANGE_24",
    "labels": [parts.label_from_vacuum_tube_preset(name) for name in shelf],
}
with open("tubes.pdf", "wb") as pdf:
    pdf.write(parts.render_job_pdf(job))

print([preset.preset_id for preset in parts.vacuum_tube_presets()])
```

## Start part-way down a sheet

```python
import json
import src.api as parts

with open("config/examples/smd_resistors.json", encoding="utf-8") as source:
    job = json.load(source)

already_used = 7
job["labels"] = [None] * already_used + job["labels"]
with open("continued.pdf", "wb") as pdf:
    pdf.write(parts.render_job_pdf(job))
```

## Just the artwork

The symbols and packages are available as SVG, for documentation or a parts picker:

```python
from src.artwork import list_packages, render_package, render_symbol

mosfet = render_symbol("transistor.mosfet", configuration={"channel": "p"})
with open("p-mosfet.svg", "w", encoding="utf-8") as svg:
    svg.write(mosfet.to_dict()["svg"])

to220 = render_package("TO-220-AB", width=320, height=240)
with open("to-220.svg", "w", encoding="utf-8") as svg:
    svg.write(to220.to_dict()["svg"])

print([package["id"] for package in list_packages()])
```

You are welcome to use generated labels and individual illustrations in your own work, including things you sell. Large collections of the artwork sold as a library need permission; the [README](https://github.com/Reemuson/PARTS/blob/main/README.md#generated-output-and-branding) has the terms.

## Reference

- [Job API](https://github.com/Reemuson/PARTS/blob/main/docs/api.md): validation, planning, rendering, capabilities
- [Artwork API](https://github.com/Reemuson/PARTS/blob/main/docs/artwork-api.md): packages, symbols and components as SVG
