# Configuration Reference

PARTS is configured using a JSON file.

---

## Top-Level Fields

| Field   | Description |
|--------|-------------|
| title  | Optional title for the label sheet |
| layout | Label sheet template |
| options | Options for the label sheet |
| labels | List of components to render |

---

## Example Structure

```json
{
  "title": "My Components",
  "layout": "AVERY_L7157",
  "options": {
		"draw_outlines": true
	},
  "labels": []
}
```

---

## Label Entries

Each item in `labels` defines a single component.

Common fields:

- `kind`
- `part_number`
- `subtype`
- `package`
- `spec`

Exact fields depend on the component type.

Component-specific details are documented in **Supported Components**.