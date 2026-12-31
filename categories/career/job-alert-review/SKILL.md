---
name: job-alert-review
description: Compare two saved job searches to find newly seen listings, changed terms and possible repeats before deciding where to apply.
metadata:
  author: codeser
  version: 1.0.0
  category: career
  tags: [career, job-search, alerts, deduplication]
---

# Job Alert Review

Use this when someone asks “Which of today's listings have I already seen?” or “Did any of the roles I saved change?”

## Choose a baseline

Ask for the previous export and the current export of the same search.
Record the capture time, country, filters and page coverage for each.
If only today’s results exist, use them as a baseline.
Do not call every role new.

Use the reader’s saved files where possible.
For practice, save a [sample page](https://api.thejobsapi.com/v1/demo/jobs?limit=20) from The [Jobs API](https://thejobsapi.com/) as a local JSON file.
It is a rotating US sample.
An ad can leave this sample while applications are still open.

## Decide which listings match

- Within one feed, use country and stable posting ID together.
- Preserve leading zeros in string IDs.
- Across feeds, look for the same employer and requisition number on the original posting.
- Keep two ads separate if they share only a title, employer and city.
- A multi-location ad with one ID stays one listing.
- Put conflicting copies of an ID aside for review before comparing the snapshots.

## Compare two exports

The Python example accepts lists of records from one feed.
Adapt other exports to the same field names before comparing.
Use consistent units for salary and a consistent date format for deadlines.
Normalize unordered location lists before running the comparison.

```python
fields = ("title", "organization", "locations", "work_arrangement",
          "employment_types", "salary", "valid_through", "status")

def index(rows):
    indexed = {}
    for row in rows:
        country = row.get("country")
        ident = row.get("id")
        if not country or ident is None or not str(ident).strip():
            raise ValueError("Missing country or posting ID")
        key = (country, str(ident))
        values = {field: row.get(field) for field in fields}
        if key in indexed and indexed[key] != values:
            raise ValueError(f"Check conflicting records for {key}")
        indexed[key] = values
    return indexed

def compare(before, after):
    old, now = index(before), index(after)
    changes = {}
    for key in sorted(old.keys() & now.keys()):
        diff = {f: (old[key][f], now[key][f]) for f in fields
                if old[key][f] != now[key][f]}
        if diff:
            changes[key] = diff
    return sorted(now.keys() - old.keys()), changes, sorted(old.keys() - now.keys())
```

## Check your interpretation

A Toronto analyst is watching for remote roles.
The employer adds a second requisition with the same title.
The first switches to hybrid, and a third listing drops off the page.

```python
a = dict(country="CA", id="001", title="Analyst", work_arrangement="remote")
b = dict(a, id="002")
c = dict(a, id="003")
updated = dict(a, work_arrangement="hybrid")
seen, changed, absent = compare([a, c], [updated, b, b])
assert seen == [("CA", "002")]
assert changed == {("CA", "001"): {"work_arrangement": ("remote", "hybrid")}}
assert absent == [("CA", "003")]
```

| Listing | Finding | What to check |
| --- | --- | --- |
| 002 | First seen in this comparison, repeated twice | Confirm geographic eligibility for remote work |
| 001 | Remote changed to hybrid | Check required office days against the commute limit |
| 003 | Missing from this page | Look up the saved employer link before changing its status |

## Rank the review queue

Score each ad against the reader’s own constraints.
A confirmed conflict with a required condition takes precedence over the score.

| Check | Points |
| --- | --- |
| Original posting is open and accepts applications | 1 |
| Location and on-site schedule fit | 1 |
| Required qualifications are supported by the reader's experience | 1 |
| Pay and employment type meet the stated requirements | 1 |

Count unknowns separately.
A score of two with two unknowns calls for follow-up.
List the exact questions that would resolve those gaps.
If no pay requirement was given, score employment type alone for that row.

## Common mistakes

- First seen today can mean an older ad moved onto page one.
- A missing salary field may indicate an incomplete export. Compare the employer page before saying pay fell.
- A refreshed tracking link alone does not make a job new.
- A reopened posting may reuse an ID. Compare status and closing date before dismissing it.
- A different search radius changes the baseline. Label that comparison explicitly.

## Deliver the shortlist

Lead with the capture dates and page limits.
Show changed terms side by side with a link to the employer.
Separate first appearances from missing records and confirmed closures.
Flag prior applications from the reader's own log so they can avoid applying twice.
