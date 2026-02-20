---
name: xlsx
description: Use this skill any time a spreadsheet file is the primary input or output. This means any task where the user wants to: open, read, edit, or fix an existing .xlsx, .xlsm, .csv, or .tsv file (e.g., adding columns, computing formulas, formatting, charting, cleaning messy data); create a new spreadsheet from scratch or from other data sources; or convert between tabular file formats. Trigger especially when the user references a spreadsheet file by name or path — even casually (like "the xlsx in my downloads") — and wants something done to it or produced from it. Also trigger for cleaning or restructuring messy tabular data files (malformed rows, misplaced headers, junk data) into proper spreadsheets. The deliverable must be a spreadsheet file. Do NOT trigger when the primary deliverable is a Word document, HTML report, standalone Python script, database pipeline, or Google Sheets API integration, even if tabular data is involved.
---

# XLSX Spreadsheet Skill

## Output Requirements

### All Excel Files
- Use a consistent, professional font (Arial, Times New Roman)
- **Zero formula errors** (#REF!, #DIV/0!, #VALUE!, #N/A, #NAME?)
- When modifying templates, EXACTLY match existing format and conventions

### Financial Models — Color Coding
| Color | Use |
|-------|-----|
| Blue text (0,0,255) | Hardcoded inputs users will change |
| Black text (0,0,0) | ALL formulas and calculations |
| Green text (0,128,0) | Links from other worksheets |
| Red text (255,0,0) | External links to other files |
| Yellow background | Key assumptions needing attention |

### Number Formatting
- Years: text strings ("2024" not "2,024")
- Currency: $#,##0 with units in headers ("Revenue ($mm)")
- Zeros: use "-" formatting
- Percentages: 0.0% format
- Negatives: parentheses (123) not minus -123

## CRITICAL: Use Excel Formulas, Not Hardcoded Values

```python
# WRONG — hardcodes the result
sheet['B10'] = df['Sales'].sum()

# CORRECT — Excel calculates dynamically
sheet['B10'] = '=SUM(B2:B9)'
```

## Library Selection

- **pandas**: Data analysis, bulk operations, simple export
- **openpyxl**: Complex formatting, formulas, Excel-specific features

## Common Workflow

```python
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill

wb = Workbook()
sheet = wb.active

sheet['A1'] = 'Revenue'
sheet['B1'] = '=SUM(B2:B9)'

sheet['A1'].font = Font(bold=True)
wb.save('output.xlsx')
```

## Formula Recalculation (MANDATORY when using formulas)

```bash
python scripts/recalc.py output.xlsx
```

The script returns JSON with error details. If `status` is `errors_found`, fix errors and recalculate again.

## Formula Verification Checklist

- [ ] Test 2–3 sample references before building full model
- [ ] Verify column mapping (column 64 = BL, not BK)
- [ ] Remember Excel rows are 1-indexed (DataFrame row 5 = Excel row 6)
- [ ] Check for NaN values with `pd.notna()`
- [ ] Verify denominators before division (avoid #DIV/0!)
- [ ] Check cross-sheet references use correct format: `Sheet1!A1`
