# Excel Formula Notebook

A personal reference built while cleaning the Nigerian fintech dataset. Entries are organised by the problem being solved.

## Fix messy capital letters and extra spaces
**Formula:** `=PROPER(TRIM(J2))`
- `TRIM` removes extra spaces at the start and end of text.
- `PROPER` gives each word a capital first letter.
- Excel solves the inside first, so the spaces go before the capitals are fixed.
- Example: `"  lagos "` becomes `"Lagos"`.

## Flag text that is not written the clean way
**Formula:** `=IF(EXACT(J2,PROPER(TRIM(J2))),"OK","CHECK")`
- `EXACT` compares two pieces of text including capital letters. A normal `=` comparison ignores capitals.
- `IF` shows one result when the test is TRUE and another when it is FALSE.
- Use it as a check column, then filter for CHECK to find the problem rows.

## Fill a blank using other rows for the same customer
**Formula:** `=IF(K2<>"",K2,LOOKUP(2,1/((B$2:B$5001=B2)*(K$2:K$5001<>"")),K$2:K$5001))`
- If the cell is already filled, keep it. If it is blank, search the other rows.
- `(B$2:B$5001=B2)*(K$2:K$5001<>"")` marks rows with the same customer and a filled value.
- `1/(...)` turns the unwanted rows into errors, and `LOOKUP` ignores them.
- The `$` locks the range when the formula is copied down.
- An advanced pattern. `INDEX` with `MATCH` is a common alternative.

## Find the smallest and largest value in a column
**Formulas:** `=MIN(F2:F5001)` and `=MAX(F2:F5001)`
- Errors often hide at the extremes: negative amounts, zeros, or a number with an extra zero typed by mistake.
- A very large value is not always an error. Ask whether it could really happen before removing it.

## Count rows where several conditions are true at once
**Formula:** `=COUNTIFS(H2:H5001,"Failed",G2:G5001,">0")`
- Pattern: `COUNTIFS(range1, condition1, range2, condition2)`.
- Use `""` for empty cells and `"<>"` for cells that are not empty.
- Used here to test business rules, such as a failed transaction earning a fee. The expected answer was 0.

## Techniques (no formula needed)
- **Remove Duplicates** (Data tab): tick all columns to remove only rows that are identical everywhere.
- **Paste Special, Values:** pastes the result of a formula without the formula, which avoids circular references.
- **Filter** (Data tab): the filter list shows every unique value in a column, which is a quick way to spot spelling variants.
- **Name Box:** type a range such as `K2:K5001` to select an exact area.
- **Ctrl + End:** jumps to the last cell of the data, which is a quick row count check.

## Lessons learned
- Type formulas with no spaces between the function name and the bracket. `= MIN (F2:F5001)` gives `#NAME?`.
- Before any step that changes data, check which sheet tab is active.
- Clear filters before copying a formula down or pasting, or only the visible rows are affected.
- Never edit the raw data. Keep a backup sheet.
