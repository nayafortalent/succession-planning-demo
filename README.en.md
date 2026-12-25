[Русский](README.md) · **English**

# Succession Planning — DEMO

An interactive prototype of a succession planning tool: which key positions have successors, where the risks are, and who else could be proposed.

> The company, people, positions and figures are **fictional**. There is no real employee data here.

**[▶ Open the prototype in your browser](https://nayafortalent.github.io/succession-planning-demo/)**

![OrgChart tab: reporting tree and successors](docs/images/orgchart-en.png)

## How to open

**Online:** [nayafortalent.github.io/succession-planning-demo](https://nayafortalent.github.io/succession-planning-demo/).

**Offline:** click the green **Code** button → **Download ZIP**, unpack the archive and double-click `index.html`. Nothing to install.

Use a computer with Chrome or Edge and a window at least 1280 pixels wide; the prototype is not designed for phones. It opens in Russian: click **EN** in the header to switch.

## What is inside

| Tab | The question it answers |
|---|---|
| **Metrics** | How many positions have successors, and where are the risk zones? |
| **OrgChart** | Who reports to whom, and who succeeds whom? |
| **Validation** | Do we confirm the proposed successors? |
| **Candidates** | Who else could be proposed for a position? |

The sample has 44 positions in 5 departments and 74 candidates.

### Metrics
![Metrics tab](docs/images/metrics-en.png)

### Validation
![Position panel on the Validation tab](docs/images/position-en.png)

### Candidates
![Candidate profile on the Candidates tab](docs/images/candidates-en.png)

## A five-minute tour

1. **Metrics** — click the "No Ready successors" tile to list those positions.
2. **OrgChart** — click "+ 14" under a director to open that team, then click any card.
3. **Validation** — click "Start validation", open a position and change a candidate's status.
4. **Candidates** — search for a word from someone's experience and click "Propose for a position".
5. Click "Save to file" to export the result to Excel.

To start over, click **DEMO ↺** under the logo.

## Documentation

- [User guide](docs/guide.en.md) — tabs, statuses, how the metrics are counted
- [Data file format](docs/data-format.en.md) — the structure of the Excel file the tool loads

## Where the data lives

- Everything runs inside the browser; the tool sends nothing to the internet.
- Your changes are saved in the browser where you made them. They will not appear on another computer.
- You can open the prototype in several tabs: marks from all of them are kept, and the tool tells you when another tab has new ones.
- "Upload" accepts your own Excel file. Please do not add files with real employee data to this repository.

## Repository contents

| File | What it is |
|---|---|
| `index.html` | The prototype itself, a single file |
| `data/demo-data.xlsx` | Fictional data in the upload format |
| `docs/` | Guide, data format, images |
| `THIRD-PARTY-NOTICES.md` | Third-party libraries inside the prototype and their licences |

## Status

This is a prototype for demonstration and discussion, not a finished system: no sign-in, shared database or collaboration. No licence for reuse has been chosen.
