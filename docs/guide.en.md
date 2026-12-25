[Русский](guide.md) · **English** · [← Back to the overview](../README.en.md)

# User guide

There is also a short guide inside the tool: the **i** button in the header. Each tab has its own.

## Common to all tabs

- **RU / EN** — the language of the whole prototype, including names and job titles.
- **All / Senior / Middle** — the level of positions.
- **Filters** — department, major function, function.
- **DEMO ↺** under the logo — restore the original data and clear your changes.

## Metrics

How well positions are covered by successors. Click a tile, a figure or a table row to see the positions with successor names.

| Metric | What it means | Target |
|---|---|---|
| Ready Succession coverage | Share of positions with at least one Ready successor | 70% |
| Prepares Succession coverage | The same for Prepares successors: the future pipeline | — |
| Avg Ready successors per position | Average number of Ready successors for positions that have them | 2 or more |

The figures come from the original data. To include your own decisions, click "Update from validation".

**Why Metrics shows 29 of 44 positions while Validation and OrgChart show 27.** Metrics counts every Ready successor in the original data; Validation and OrgChart count only the confirmed ones.

## OrgChart

![OrgChart tab](images/orgchart-en.png)

A reporting tree from the CEO down. Grey lines show who reports to whom.

- **One branch** opens one director's team so everything fits the screen width. **Full tree** opens all of them; drag the map with the mouse.
- **"+ 14"** under a card opens its branch (14 cards inside), **"−"** collapses it.
- Hover over a numbered square to see lines to the successors. Click to pin them; "Clear links" removes them.
- Click a card for details about the position and its successors.
- Decisions made in Validation reach the map through the "Refresh" button.

| Symbol | What it means |
|---|---|
| Green square with a number | Number of Ready successors |
| White square with a number | Number of Prepares successors |
| ↑ n | This employee is a successor for n higher positions (Up) |
| → n | This employee is a successor for n positions at the same level (Lateral) |
| Grey card | A successor from outside your domain |
| Dashed line | The other side of the link is not shown on the map |

## Validation

![Validation tab](images/validation-en.png)

This is where a manager confirms successors. It opens on "Results", which is view only. To change statuses:

1. Click "Start validation".
2. Open a position and set a status and readiness for each candidate.
3. If you need someone else, click "Add successor" at the bottom of the panel.
4. Click "Save to file" ("Save results to file" on a wide screen). The Excel file goes to your downloads folder.

| Status | What it means |
|---|---|
| Confirmed | Successor for this position with the given readiness |
| Not confirmed | Removed from this position only |
| Under discussion | More information is needed |

| Readiness | Time frame |
|---|---|
| READY | 0–1 year |
| PREPARES | 1–2 years |

| Risk zone | When it applies |
|---|---|
| Green | A confirmed READY exists and the vacancy risk is low or medium |
| Red | No confirmed READY and the risk is high or medium |
| Orange | All other cases |

**Vacancy risk** is about the position: it may become vacant. **Retention risk** is about the person: they may leave.

## Candidates

![Candidates tab](images/candidates-en.png)

All candidates, grouped by department and grade. Click a person to open the profile; the ← → keys move through the list.

**Search**

| Type this | To find |
|---|---|
| `marketplace B2B` | Both words |
| `B2B OR B2C` | At least one of them |
| `NOT delivery` or `-delivery` | Profiles without the word |
| `"product management"` | The exact phrase |
| `marketplace (B2B OR B2C)` | Conditions can be grouped with brackets |

**Collections.** Tick people and click "Add to collection". Collections live in the left panel: hover over the bookmark at the left edge.

**Propose for a position.** The candidate appears in Validation as a grey card. Click "Take into validation" there and choose a status. The tool warns you if the person is already a READY successor for 3 positions, has performance below expectations, or has a high retention risk.
