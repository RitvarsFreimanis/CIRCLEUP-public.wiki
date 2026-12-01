# Administration overview

[Home](Home)

The admin panel is for authorized project staff. Its presence in a public guide
does not grant access: the application account needs the configured admin role.
Open `/admin` in the relevant deployment and confirm that you are in the intended
environment before editing.

| Admin area | Purpose |
| --- | --- |
| Challenges | Challenge definitions, dates and progression graph. |
| Content | Country-specific articles, tasks, quizzes, LCA content, ILEs and other node content. |
| ILE Page | Rich-text introduction above the ILE resource cards for each country. |
| Habits | Habit catalogue titles, descriptions and interval/default settings. |
| Personal Tasks | Administrative view of personal tasks. |
| Map | Places and map configuration. |
| Documents | Country-specific application documents, such as SmartBin instructions and privacy information. |
| FAQ | Help and information entries. |
| Stories | Administrative story management. |
| Moderation | Review image/content status and available approval/rejection actions. |
| Reports | Review participant-submitted reports. |
| Notifications | Prepare/send notifications through the configured service. |
| User Data Export | Export participant challenge, habit and LCA data. |
| SmartBin Export | View registered devices and export available weight data. |

## Editing practice

Choose the correct country and content record before making changes. Save, wait for
the success message, then reopen or refresh the relevant participant view to check
the result. Content editing changes stored application data; changing a local
source ZIP does not automatically update those records.

For rich text, use the editor's formatting and media controls. Check that images
load after saving and that embedded resources open for participants. Do not place
internal notes, passwords or participant exports into public-facing documents.

Different admin modules save different things. Editing the ILE introduction does
not change an individual simulation; editing a habit's general settings does not
necessarily change the required occurrence count on each challenge.

## Moderation, reports and notifications

Use moderation status to distinguish pending, approved and rejected uploads. Apply
approval/rejection/deletion actions deliberately and review the item concerned.
Participant reports and image moderation are separate review queues.

For notifications, verify recipients, language and message before sending. A public
wiki documents the feature; it is not a channel for storing recipient lists or
server-side messaging credentials.

See [Content and ILEs](Admin-Content-and-ILE), [Challenges and habits](Admin-Challenges-and-Habits)
and [Data exports](Data-Exports) for detailed workflows.
