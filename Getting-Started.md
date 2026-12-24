You need Python 3.10 or newer, and Git to fetch the repository. If you would rather not install anything, use the [Label Designer](https://github.com/Reemuson/PARTS/wiki/Label-Designer).

## Install

```bash
git clone https://github.com/Reemuson/PARTS.git
cd PARTS
```

Windows PowerShell:

```powershell
py -m venv .venv
.venv/Scripts/Activate.ps1
python -m pip install -r requirements.txt
```

macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Run PARTS from the repository folder. It finds its fonts and schema there.

## Print something

```bash
python main.py config/examples/mixed_components.json
```

The PDF lands in `out/labels/`, named with the date and the job title. This one is a sheet of diodes, resistors and transistors:

![A sheet of Avery L7144 labels made from the mixed components example](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/sheet-mixed.png)

## Your first job

Save this as `my-parts.json`:

```json
{
  "schema_version": 1,
  "title": "My parts",
  "layout": "AVERY_L7157",
  "options": { "draw_outlines": true },
  "labels": [
    {
      "kind": "resistor",
      "subtype": "fixed",
      "spec": { "resistance": "4.7 kΩ", "tolerance": "5 %" }
    },
    {
      "kind": "diode",
      "subtype": "signal",
      "part_number": "1N4148",
      "package": { "id": "DO-204-AH", "material": "glass" },
      "spec": {
        "reverse_voltage": "100 V",
        "forward_current": "150 mA",
        "reverse_recovery_time": "4 ns"
      }
    },
    {
      "kind": "transistor",
      "subtype": "bjt",
      "part_number": "BC547",
      "package": { "id": "TO-92" },
      "pinout": { "1": "c", "2": "b", "3": "e" },
      "spec": {
        "polarity": "npn",
        "collector_emitter_voltage": "45 V",
        "peak_collector_current": "100 mA",
        "power_dissipation": "500 mW",
        "dc_current_gain_min": "110",
        "dc_current_gain_max": "800",
        "transition_frequency": "300 MHz"
      }
    }
  ]
}
```

Change `layout` if you have [different labels](https://github.com/Reemuson/PARTS/wiki/Layouts-and-Printing). Then:

```bash
python main.py my-parts.json --output my-parts.pdf
```

![The three labels from the job above: a 4.7 kΩ resistor, a 1N4148 and a BC547](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/first-job.png)

Print it at 100 %, on plain paper first. [Layouts and Printing](https://github.com/Reemuson/PARTS/wiki/Layouts-and-Printing) explains how to check that it lines up with your labels.

## From here

- Look through [`config/examples/`](https://github.com/Reemuson/PARTS/tree/main/config/examples). Copying a label that is close to what you want is the quickest way to start.
- [Configuration Reference](https://github.com/Reemuson/PARTS/wiki/Configuration-Reference) explains each part of the file.
- [Supported Components](https://github.com/Reemuson/PARTS/wiki/Supported-Components) links to the page for each family.

Your editor can help as well. Put this line straight after the opening `{`, and VS Code and others will complete field names and mark mistakes as you type:

```text
"$schema": "https://raw.githubusercontent.com/Reemuson/PARTS/main/schema/parts-job-v1.schema.json",
```
