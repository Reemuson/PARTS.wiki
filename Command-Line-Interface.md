Once PARTS is [installed](https://github.com/Reemuson/PARTS/wiki/Getting-Started), one command turns a job file into a PDF:

```bash
python main.py my-parts.json --output drawer.pdf
```

| Option | What it does |
| --- | --- |
| `my-parts.json` or `--config my-parts.json` | The job to print |
| `--output drawer.pdf` | Where to write the PDF. The name must end in `.pdf` |
| `--compat` | Accept a job written for v0.5.0: some errors become warnings |
| `--json` | Report the result as JSON, for scripts |
| `--quiet` | Print errors only |

Without `--output`, the PDF goes to `out/labels/<date>_<title>.pdf` under the folder you run it from.

The whole job is checked before anything is written. If it has an error, no PDF is made and an existing file of that name is left alone. Errors name the label and field, counting from zero:

```text
ERROR[3]: Invalid schema-v1 configuration (labels[0].spec.resistance: unit category must be resistance)
```

[Troubleshooting](https://github.com/Reemuson/PARTS/wiki/Troubleshooting) goes through the common ones.

## In a script

`--json` prints one line, and the exit code is zero only when the PDF was written:

```json
{"ok": true, "result": {"labels_rendered": 3, "pages_rendered": 1, "output_path": "drawer.pdf", "warnings": []}}
```

To render every job in a folder with PowerShell:

```powershell
Get-ChildItem jobs/*.json | ForEach-Object { python main.py $_ --output "out/$($_.BaseName).pdf" }
```

or with a Unix shell:

```bash
for job in jobs/*.json; do python main.py "$job" --output "out/$(basename "$job" .json).pdf"; done
```

For anything more involved, call the [Python API](https://github.com/Reemuson/PARTS/wiki/Python-Recipes) instead.

## Jobs from v0.5.0

v0.6.0 is stricter. A value in the wrong unit, a field that belongs to another device or a package that does not suit the part is now an error. `--compat` prints the old job and lists those findings as warnings, so you can fix them when it suits you.
