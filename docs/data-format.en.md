[Русский](data-format.md) · **English** · [← Back to the overview](../README.en.md)

# Data file format

The prototype opens with data already loaded. To try it with other data, use [`data/demo-data.xlsx`](../data/demo-data.xlsx) as a template, replace the values and load the file with the "Upload" button. Keep the header names and their order. The sample file is in Russian.

> Please do not publish files containing data about real people.

## Sheet `Successors_All`

The sheet has three parts.

**1. Positions — top right, rows 1–14.** One column is one position. Row labels are in column AB; positions start at AC.

| Row | What it holds |
|---|---|
| BU, Major function, Function | Department, major function, function |
| Level name, Level code | Level name and code: L1 reports to the CEO, L2 is one step below, and so on |
| Head | The manager; the OrgChart tree is built from this field |
| Position ID, Position, Grade | Number, title and grade of the position |
| Employee | Who holds the position now |
| Retention risk | Risk: низкий (low), средний (medium), высокий (high) |
| Risk Zone | Green, Orange, Red |
| READY, PREPARES | Number of successors |

**2. Candidates — left side, from row 18.** One row is one person. Headers are in row 17.

| Columns | What they hold |
|---|---|
| Successor, Position ID, Position, Grade, Level name, Level code, Email | Who the person is and what they do |
| BU, Head, Major function, Function | Place in the structure |
| Hiring date, Time in company, Time in position | Start date and tenure |
| Performance rating, Career marker, Retention risk | Rating, career marker, risk of leaving |
| Education, Company work experience, Work experience (outside Company) | Education and experience |
| Key skills & achievements, Company wide visibility & Impact | Skills, achievements, company-wide contribution |
| Leadership competencies, MEI, eNPS | Leadership competencies and manager metrics |
| READY / PREPARES Successor to # of positions | How many positions the person is a successor for |

**3. Links — at the intersection.** If a person is a successor for a position, the cell where their row meets the position's column holds a record:

```
Тип: Up; статус: Ready; валидация: Подтвержден
```

- **Тип** (type) — `Up` or `Lateral` (same level).
- **статус** (status) — `Ready` or `Prepares`.
- **валидация** (validation) — the decision on the candidate.
- **источник** (source) — optional: where the candidate came from.

The manager's comment is stored as a note on that cell.

## Sheet `Подборки` (Collections)

Optional: ready-made collections of candidates. If the data file has this sheet, the collections appear on the Candidates tab.

## Result file

The "Save to file" button creates a separate Excel file, the validation outcome for your HRD. It cannot be loaded back into the tool: your marks and collections are kept in the browser.
