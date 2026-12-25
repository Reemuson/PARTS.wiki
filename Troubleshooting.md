## Labels do not line up

Nearly always scaling. Print at 100 %, check the paper size, then work through [Layouts and Printing](https://github.com/Reemuson/PARTS/wiki/Layouts-and-Printing#printing).

## Error messages

An error names the label and the field. Counting starts at zero, so `labels[0]` is the first label.

| Message | What to do |
| --- | --- |
| `unsupported unit 'k7'` | Shorthand such as `4k7` works in the Designer only. Write `"4.7 kΩ"` |
| `unit category must be resistance` | The unit does not suit the field |
| `expected a decimal magnitude followed by a recognised unit` | Write `0.25 W`, not `1/4 W` |
| `labels[0].package: 'DO-35'` | Unknown package name. See [the name you know](https://github.com/Reemuson/PARTS/wiki/Supported-Packages#the-name-you-know) |
| `'DO-204-AH' is not of type 'object'` | Write `"package": { "id": "DO-204-AH" }` |
| `Additional properties are not allowed ('value_ohms' was unexpected)` | A misspelt field, or a job from v0.1. See [below](https://github.com/Reemuson/PARTS/wiki/Troubleshooting#my-old-job-no-longer-works) |
| `does not apply to subtype mosfet` | The value belongs to another kind of device, or the subtype is wrong |
| `'473' decodes to 4.7E+4 Ω, not 4700.0 Ω` | The SMD marking and the resistance disagree |
| `unknown kind 'valve'; use 'vacuum_tube'` | Change the `kind` to `vacuum_tube` |
| `Unsupported component family (labels[0].kind: integrated_circuit)` | Integrated circuits are not supported yet |

## Warnings

The PDF is still made. Look at the label and decide.

| Warning | Meaning |
| --- | --- |
| `W_TEXT_REDUCED` | Text was made smaller to fit |
| `W_FIELD_NOT_PRINTED` | You gave a value that the label does not show |
| `W_PACKAGE_TEXT_ONLY` | There is no drawing for that package, so its name is printed |
| `W_ILLUSTRATION_TEXT_ONLY` | A tube label fell back to a list of pins |

## My old job no longer works

From v0.6.0, with a package `TANT-A` to `TANT-D`: the error names the EIA size to use instead. The Label Designer replaces it when you open the job.

From v0.5.0: run it with `--compat`, which turns the new checks into warnings.

From v0.1, with fields such as `value_ohms`, `vr` or `"package": "DO-35@glass"`: the format has changed and the job needs rewriting. For example:

| Then | Now |
| --- | --- |
| `"value_ohms": 4700` | `"spec": { "resistance": "4.7 kΩ" }` |
| `"vr": "100V"` | `"reverse_voltage": "100 V"` |
| `"package": "DO-35@glass"` | `"package": { "id": "DO-204-AH", "material": "glass" }` |

## A tube label will not fit

`E_ILLUSTRATION_UNFIT` means the drawing you chose and the required values do not fit on that label. Use `AVERY_L7157` or `EJ_RANGE_24`, set `"on_unfit": "text_only"`, or leave `illustration` out. See [Choosing the drawing](https://github.com/Reemuson/PARTS/wiki/Vacuum-Tubes#choosing-the-drawing).

## Questions

**Can I sell labels made with PARTS?**
Yes, printed or as files. The [README](https://github.com/Reemuson/PARTS/blob/main/README.md#generated-output-and-branding) has the exact terms.

**Is PARTS open source?**
v0.6.1 is source-available under the [PolyForm Shield License 1.0.0](https://github.com/Reemuson/PARTS/blob/main/LICENSE). You can read it, use it and change it, but not use it to compete with it. Versions up to v0.4.0 were released under the MIT licence and stay that way.

**Why is there no tolerance band on my resistor?**
You did not give a tolerance. PARTS does not make one up.

**Why are there no letters on the leads of my transistor?**
Add a `pinout`.

**Does the Designer upload my parts list?**
No. The job is processed in your browser.

**Can I add another label sheet?**
Not from a job file. [Ask for it](https://github.com/Reemuson/PARTS/wiki/Contributing) with the maker's code and dimensions.

**Do the ratings come from a datasheet?**
They come from you, or from the maker's sheet named in a tube preset.

Still stuck? [Open an issue](https://github.com/Reemuson/PARTS/issues) with the job file and the full message.
