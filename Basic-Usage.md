PARTS generates PDF label sheets from a JSON configuration file.

---

## Running PARTS

```bash
python main.py /config/example_config.json
```

The output PDF will be written to the default output directory `/out` named after the config file name with a timestamp.

For more information on the command line interface see the **[here](https://github.com/Reemuson/PARTS/wiki/Command-Line-Interface)**.

---

## Label Layouts

The label sheet is selected using the `layout` field in the config:

```json
{
  "layout": "AVERY_L7144"
}
```

Supported layouts depend on what is implemented in `src/layouts`.

---

## Output

The generated PDF is ready for:

- Printing
- Archiving
- Sharing with collaborators

---