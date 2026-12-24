PARTS supports four label sheets. A job file calls this the `layout`; the Designer calls it **Sheet format**.

| Layout | Paper | Labels | Label size | Good for |
| --- | --- | --- | --- | --- |
| `AVERY_L7144` | A4 | 65 (5 × 13) | 38.1 × 21.2 mm | Small drawers, resistors |
| `AVERY_L7157` | A4 | 33 (3 × 11) | 64.0 × 24.3 mm | Most parts |
| `EJ_RANGE_24` | A4 | 24 (3 × 8) | 63.5 × 33.9 mm | Tubes, anything with a lot to say |
| `AVERY_5260` | US Letter | 30 (3 × 10) | 66.7 × 25.4 mm | Most parts, on US Letter |

The same label scales to suit each one:

![The same IRLZ44N label on the four layouts](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/layouts.png)

A crowded label has its text reduced a little to fit, and you get a warning when that happens. If the result is too small to read, a larger layout is the easy fix.

## Printing

1. Print at **100 %** or **Actual size**. "Fit to page" is the usual reason labels do not line up.
2. Set the paper size to match the layout: A4 or US Letter.
3. Print on plain paper first, hold it against the label sheet in front of a light and check the corners.

Turn on outlines for the test print: `draw_outlines` in a job file, or **Print an outline around every label** in the Designer. Every label gets an outline, which makes any drift easy to see. Turn them off for the real sheet unless you like the look.

## Calibration sheets

For a proper check, the [Python version](https://github.com/Reemuson/PARTS/wiki/Getting-Started) can make a test page for every layout:

```bash
python -m tools.generate_calibration_sheets --output out/calibration
```

Each cell has an outline and its row and column number. The first cell also has a 25 mm horizontal and a 15 mm vertical bar to measure.

| What you see | Likely cause |
| --- | --- |
| The bars measure short or long | The printer is scaling. Check the print dialogue |
| Everything is shifted by the same amount | Paper tray or feed alignment |
| The error grows across the page | Wrong label stock, or slight scaling |
| It changes from sheet to sheet | The printer is feeding unevenly |

The [print setup guide](https://github.com/Reemuson/PARTS/blob/main/docs/commissioning.md) has the full procedure.

## Using a part-used sheet

Put a `null` in `labels` for every position that is already gone. In the [Designer](https://github.com/Reemuson/PARTS/wiki/Label-Designer), use **Insert blank**.

Check that your printer is happy with part-used label sheets first. A label that peels off inside a laser printer is a bad afternoon.

## Black-only printers

Colour bands and LED colours need a colour printer. On a black-only printer, resistor labels still carry the value and the printed codes. For tubes, set [`heater_pins`](https://github.com/Reemuson/PARTS/wiki/Vacuum-Tubes#job-wide-settings) to `black`, so the heater pins are not broken up into dots.
