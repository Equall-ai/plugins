---
name: equall-governance
description: Use when the user wants to find an Equall data room, ask about a published governance report, read a cited document, or open an Equall dashboard.
---

Use the tools exposed by the Equall connection. If the room ID is unknown, call `list_datarooms` with the company or room name as `search` when available. Use a single match with no continuation cursor directly. If several rooms match, show their names and links and ask the user to choose. If none match, ask for a more specific name. Keep the same search when following a continuation cursor.

For governance questions, retrieve the relevant report sections. Resolve each citation within the response that returned it. Link to the returned document URL with its filename and available page numbers. Use the report URL and available source details when the citation lacks a document URL. Distinguish missing or unavailable information from a finding that a right or approval requirement does not exist.

To read a cited document, pass the report's `dataroom_id` and the resolved citation's `doc_id` to `read_document`. Use the citation's one-based page numbers when available. If only bounding-box page references are available, add one to their zero-based page numbers. To continue, pass `next_start_page` as `start_page` and keep the original `end_page` if supplied. Cite the returned document link and the pages that support the answer.

When the user asks to open an existing dashboard, call `show_dashboard` with the resolved room ID and the requested dashboard ID, such as `governance` for the Governance dashboard. Use the returned widget as the response. If accompanying chat text is needed, use only the dashboard title. If the dashboard data changes, call `show_dashboard` again to reopen it.

If Equall reports that the room is inaccessible or its report is unpublished, relay the limitation. If sign-in is required, direct the user to the plugin's connection flow.
