# Documentation scope and maintenance

[Home](Home)

This documentation was prepared on **1 December 2026** using the supplied CIRCLEUP
public source snapshot and two SmartBin reference documents. The participant and
admin pages describe functionality found in source routes, components, localized
text and export code. They have not been independently verified by completing every
workflow in the live application.

## Important boundaries

- The running deployment may be older/newer than the source used here.
- Country, role, content availability and challenge configuration affect what a person sees.
- SB1100 v11 is the main hardware reference; older prototype details remain explicitly labelled as background.
- No new hardware build, firmware flash, laboratory test, AWS provisioning or live export download was performed for this guide.
- The full v11 firmware, mechanical files and manufacturing package were not supplied; see [reproduction status](SmartBin-Reproduction-Status).

## Source map for maintainers

The following public repository files support the user/admin guide:

| Subject | Main source |
| --- | --- |
| Navigation and onboarding | `src/routes/_onboarding/`, `src/routes/_authed/`, `public/locales/en/onboarding.json` |
| Profile/household | `ProfileDashboard`, `ProfileHousehold`, profile routes and localized profile text |
| Challenges | Challenge routes, `ChallengeFlowShell`, `challengePanel` and availability/progression utilities |
| Habits | `HabitTrackerPage`, `HabitTracker`, `HabitCard`, `HabitChallengeSlots`, `HabitCheckInMemberships` |
| Savings | `ChallengeImpactCards`, `ChallengeLcaDialog`, `HabitSavingsPanel`, `LcaProductForm` and savings hooks/shared logic |
| Resources | Resource routes, `ileResources`, learning journal and notes components |
| Community | Community/group/event routes, post forms and story components |
| Administration | `src/routes/admin/` and admin content editors |
| Exports | `src/routes/admin/userdata/index.tsx`, `src/utils/userDataExport.ts` and backend export handling |

[Public application source](https://github.com/RitvarsFreimanis/CIRCLEUP-public)

## Keep it current

When changing a feature, update its guide page, navigation and examples in the same
release process. Record the reviewed app/source version. Keep UI labels practical;
translated labels can differ from these English examples.

Before adding screenshots, use a test account and synthetic content. Remove
personal data, device mappings and credentials. Do not upload research exports or
raw operational logs to a public wiki. Obtain permission for separately supplied
photographs, hardware files and source documents before redistributing them.

This wiki has its own Git history. Editing or deleting a page does not itself
remove its previous contents from that history. Keep secrets out from the start.
