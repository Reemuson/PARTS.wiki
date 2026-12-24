You do not need to write code to help. A photo of a label that came out wrong, or a datasheet for a missing package, is useful.

## Report a problem

[Open an issue](https://github.com/Reemuson/PARTS/issues) with:

- the smallest job file that shows it
- the PARTS version, or the Label Designer version from the top of its page
- the message, or a picture of the label
- for alignment problems: the label sheet, the printer, and what the [calibration bars](https://github.com/Reemuson/PARTS/wiki/Layouts-and-Printing#calibration-sheets) measure

Wrong data matters most. If a pinout, code or drawing is wrong, please say so, and link the datasheet that shows it.

Ideas and questions are welcome in [Discussions](https://github.com/Reemuson/PARTS/discussions).

## New packages

Send the package name (the JEDEC or EIA one if it has one), a drawing with dimensions, and an example part. The same goes for tube bases and label sheets.

## Change the code

1. Fork the repository and make a branch.
2. Install the development tools: `python -m pip install -r requirements.lock`
3. Make the change, with a test.
4. Run the checks that CI runs:

```bash
python -m tools.run_tests
python -m ruff check .
python -m ruff format --check .
python -m mypy
```

5. Open a pull request that says what changed and why. Include a before-and-after picture if a label looks different.

For anything large, talk about it in an issue first.

What PARTS cares about:

- **Correct before pretty.** A wrong pinout is worse than a plain drawing.
- **The same job gives the same label.** Rendering is repeatable.
- **No guessing.** Missing data is left off, not filled in.

## Where things are written down

| Document | For |
| --- | --- |
| [Development](https://github.com/Reemuson/PARTS/blob/main/docs/development.md) | Setup, tests, tools |
| [Architecture](https://github.com/Reemuson/PARTS/blob/main/docs/ARCHITECTURE.md) | How the engine fits together |
| [Specification](https://github.com/Reemuson/PARTS/blob/main/docs/SPEC.md) | What it must do |
| [Visual design](https://github.com/Reemuson/PARTS/blob/main/docs/visual-design.md) | How labels should look |
| [Data validation](https://github.com/Reemuson/PARTS/blob/main/docs/data-validation.md) | Sources for the dimensions |

PARTS was originally based on [Finomnis/ResistorLabels](https://github.com/Finomnis/ResistorLabels). Its history and licences are in the [NOTICE](https://github.com/Reemuson/PARTS/blob/main/NOTICE).
