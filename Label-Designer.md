The [Label Designer](https://tools.ryandynamics.com.au/tools/parts-labels/) is PARTS in a web page. Add your components, check the sheet, download the PDF. The job and everything you type into it stay in your browser.

![The Label Designer with a list of entries on the left, the properties of an IRLZ44N in the middle and a preview of the label sheet on the right](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/designer-workspace.png)

## Make a sheet

1. Select **New**, name the job and choose the **Sheet format** that matches your label stock.
2. Select **Add component** and search for a type, package or tube number. Choose a result, select **Configure**, fill in the values, then **Add to job**.
3. Set the quantity of each entry in the table.
4. Select **Generate** to draw the sheet. The button reads **Update** after that. Select a label, or **Inspect**, to see it large.
5. Select **Download PDF** and print it at 100 %, on plain paper first. [Layouts and Printing](https://github.com/Reemuson/PARTS/wiki/Layouts-and-Printing) shows how to check that it lines up.

The first preview downloads the renderer, about 9 MB. After that your browser has it cached.

Labels fill the sheet left to right, then down, in table order. Sorting or filtering the table does not change the print order.

Halfway through a sheet of labels? Use **Insert blank** to skip the positions you have already peeled off.

## Finding a component

The search understands the way parts are usually described: `PNP`, `N-channel`, `TO-220`, `pentode`, `ECC83`. Tube presets come with their pinout and ratings filled in and can go straight onto the sheet with **Add preset**.

![Add component search for ecc8, showing the ECC81, ECC82 and ECC83 presets and a preview of the ECC81 label](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/designer-add-component.png)

## Fill a resistor drawer in one go

**Batch** makes a run of labels from a preferred-value series or your own list. E12 from 10 Ω to 1 MΩ is 61 labels, which just fits on one sheet of L7144.

![Batch generate set to E12 resistors from 10 Ω to 1 MΩ, with a summary of the 61 entries it will add](https://raw.githubusercontent.com/wiki/Reemuson/PARTS/images/designer-batch.png)

Fill in the tolerance, power rating and package first and every label in the batch gets them.

## Typing values

Shorthand works:

| You type | You get |
| --- | --- |
| `4k7`, `0R22` | 4.7 kΩ, 0.22 Ω |
| `100n`, `4u7` | 100 nF, 4.7 µF |
| `3V3`, `500mV` | 3.3 V, 500 mV |
| `1/4 W` | 0.25 W |
| `1/2"` | 1/2 in, for a fastener length |

Case matters: `m` is milli and `M` is mega.

This shorthand belongs to the Designer. In a job file you write by hand, use the full form, such as `"4.7 kΩ"`.

## Saving and opening jobs

**Save** writes an ordinary PARTS job file (`.json`) and **Open** reads one. The file also runs from the [command line](https://github.com/Reemuson/PARTS/wiki/Command-Line-Interface).

The Designer keeps one recovery copy in your browser, and starting another job replaces it. Save a file for anything you want to keep. **Job settings** has the switch to turn recovery off, and a button to delete what is stored.

## Job settings

- **Sheet format** can be changed at any time; the job is laid out again.
- **Print an outline around every label** is handy for test prints.
- **Tube defaults** set how tubes are drawn. If your printer only has black, set the heater pins to black here.

## When something is wrong

**Problems** lists what PARTS found, and **Go to** takes you to the field. An error stops the PDF. A warning does not, but have a look at the label: it usually means text was made smaller or a value was left off.

A job can hold 5,000 label positions. The Designer has been tested in current desktop Chrome, Edge and Firefox; Safari and phones have not been verified yet.

The Designer has its own [user guide](https://tools.ryandynamics.com.au/tools/parts-labels/guide/).
