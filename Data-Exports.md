# Data exports and interpretation

[Administration](Administration) · [Impact and LCA](Impact-and-LCA)

Data exports are administrative tools. They can contain participant and household
information. Keep downloaded files private; do not upload them to this public wiki
or the public source repository.

## Export participant data

Open **Admin → User Data Export** (`/admin/userdata`). For an individual, enter the
project ID and download the available CSV. For batch export, upload the requested
TXT/CSV list of project IDs, review it and use the offered download action. The
batch workflow produces an Excel workbook; supported CSV output is section-based.

The reviewed frontend expects export schema version **2**. A message requesting a
backend update means the connected backend has not returned the expected new
structure. Updating only frontend files or generated types does not deploy the
export backend.

## Workbook sections

The following describes the reviewed schema-v2 implementation. Some older sections
are omitted when they have no rows; the new behaviour/check-in sections include
headers even when empty.

| Sheet/section | Contents |
| --- | --- |
| Participants | Exported participant/profile information. |
| Challenges | Challenge state, including existing ordinary task/challenge `lcaResponses` in their original format. |
| Tasks | Task progress. |
| Personal Tasks / Personal Task Progress | Available personal-task definitions and progress. |
| Habits | Habit/progress information; separate from individual occurrence rows. |
| Badges | Exported achievements. |
| Challenge Behaviour | One context row for a challenge occurrence slot, including included/empty state and its linked check-in/report. |
| Habit Check-ins | Source occurrence rows with date/time, habit, savings status and challenge links. |
| Habit LCA Entries | Product-level rows from canonical habit occurrence reports. |
| Export Guide | Definitions and counting guidance included in the workbook. |
| Errors | Failed batch items, when present. |

## Which rows should be counted?

**Ordinary task LCA** remains in the existing challenge response structure. Preserve
its task/request context when analysing it.

**Challenge Behaviour** supplies context: which occurrence a challenge includes,
its required occurrence count and its savings status. `isContextCopy=true` means
that row is a contextual view of savings stored elsewhere. Do not sum those rows
across challenges as new savings events.

**Habit Check-ins** contains occurrence-level source records. `includedChallengeIds`
represents actual links; `challengeIds` is the check-in's original snapshot and
must not be treated as an always-current membership list.

**Habit LCA Entries** contains product-level savings. For unique habit savings,
count reported source rows once using the documented `projectId` and `sourceKey`.
Do not add those same amounts again from Challenge Behaviour or from a copied
challenge summary. When combining exports from different dates, first select a
single intended snapshot/version; a later edit is not another physical event.

Example: one check-in with two saved products can be included in two challenges.
There are still two canonical product entries, not four separate savings events.

## Status meanings

| Value | Meaning |
| --- | --- |
| `UNREPORTED` | A check-in exists but its LCA answer is missing. |
| `NONE` | The user explicitly reported no product savings. |
| `REPORTED` | A savings report was submitted. |
| `NOT_COMPLETED` | No occurrence is included in that slot. |
| `MISSING_CHECK_IN` | A source reference could not be resolved; no replacement report was fabricated. |
| `LEGACY` | Historical scope retained by the export; inspect rather than assuming a current canonical link. |

A zero and a missing answer are not interchangeable. Use the status and reference
fields, not only the numeric total, when evaluating completion.

## SmartBin export

**Admin → SmartBin Export** is a separate administrative view/export of device
weight data, including weekly summaries in the reviewed implementation. Those
figures come from SmartBin measurement aggregation, not the LCA product reports.
Read the [aggregation limitations](SmartBin-Cloud-Integration) before treating a
chart/export as a complete sensor history or comparing windows.

## Verify an export update

Use synthetic cases: an ordinary task report; a habit with no answer; an explicit
no-savings answer; a multi-product report; and one occurrence shared by two
challenges. Check that source records, contextual links and statuses remain distinct.
This page documents the code's export contract, not a fresh successful download
from the live deployment.
