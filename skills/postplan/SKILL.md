---
name: postplan
description: Publish or update a plan, proposal, brief, or similar document on Postplan. For reading a postplan.dev URL, use postplan-read instead.
---

# Postplan

Publish a complete static HTML document and return its Postplan URL.

Copy `template.html` beside this skill. Keep its CSS and structure intact;
write the document in `<main>` and fill in the footer's intended audience,
keeping the Postplan stamp. A short contextual phrase is fine; omit dates.
Use an `h1` title and one-line subtitle, and link the first mention of tools,
projects, and documents with public HTTPS pages. If there are sources, end with
a Sources section linking each public source and saying what it contributed;
use a descriptive name when no public page exists.

Save to `/tmp/postplan-<slug>.html`, with the kebab-case title truncated to 40
characters, then upload with `pnpm dlx postplan upload <path>`. Return the draft
URL and delete the temporary file. Don't write the HTML in the workspace.

The CLI maps absolute paths to draft IDs in `~/.postplan/drafts.json`, even
after deletion. For revisions, use the same path to update the draft in place;
only use `--new` when explicitly asked for a fresh draft. The printed raw URL
serves the same HTML and can be shared with another agent.

## Layout and safety

Use the template's styles and semantic HTML. For content that needs an unusual
layout, add a separate style block with new, scoped classes using the template's
variables. Don't override the frozen rules, restyle existing elements or
callouts, or change the page's colors, fonts, or measure. A `.wide` element may
break out of the default measure; preserve its `width`, `position`, `left`, and
`transform`, and use `margin-block` for vertical spacing.

HTTPS or data URL images are allowed when needed. Exclude scripts, event
handlers, `javascript:` URLs, forms, embeds, iframes, objects, applets, meta
refreshes, secrets, private URLs, and local paths.

## CLI Notes

Postplan stores CLI auth and draft mappings in `~/.postplan`. The CLI prints
both a draft URL and a `Raw HTML` URL. Either works for any client; hand the
`Raw HTML` URL to another agent when you want the most explicit form.
