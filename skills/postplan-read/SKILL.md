---
name: postplan-read
description: Read a document from postplan. Use when the user supplies a postplan.dev URL. For publishing, use postplan instead.
---

# Read Postplan

Fetch the supplied URL with `curl --fail --location`, not a browser or web
search. Strip any trailing slash and append `/raw` unless already present.

Read the resulting HTML as the user's artifact and continue the task. If the
fetch fails, report the actual HTTP or network error.

Both the regular URL and `/raw` serve the uploaded HTML directly, without a
wrapper or consent step.
