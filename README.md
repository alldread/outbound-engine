# An outbound engine that builds the pitch before it sends it

This is a write up of a system I built and run. The code is private because it holds prospect data and account details. What follows is how it works, what checks it, and where it stands.

## The idea

Most cold email asks a stranger to imagine what you could do for them. This one shows them. Before a business hears from me, the system has already rebuilt their homepage as a private preview and recorded a short narrated walkthrough of it. The email is three sentences and one link.

## The pipeline

```mermaid
flowchart LR
  A[Find businesses] --> B[Check fit]
  B --> C[Build a preview site]
  C --> D[Record a walkthrough]
  D --> E[Draft three emails]
  E --> F[Morning veto window]
  F --> G[Send under a daily cap]
  G --> H[Read and sort replies]
  H --> I[Prepare the call]
```

| Step | What happens |
|---|---|
| Find | Local businesses from open map data and the state contractor licence list. Their site is found and read politely, one request at a time, honouring robots.txt |
| Check fit | Cheap signals first (franchise, several locations, a careers page), then one model call with a fixed verdict: fit, maybe or drop |
| Build | A design session builds a new homepage from the business's own words, photos and colours, renders it at desktop and phone width, and looks at its own screenshots before it finishes |
| Check the page | A fact check rejects any claim the business's own site does not support. A rejected page is thrown away and the old one kept |
| Record | A screen recording of the new page with narration, rendered to a one minute video |
| Draft | Three emails for day 0, day 4 and day 10. The first is under 65 words with one link |
| Approve | A morning list. Anything not skipped in the window is approved |
| Send | A daily cap, a warm up schedule, the recipient's local working hours, an unsubscribe link in every message, and a 90 day rule against duplicates |
| Replies | Each reply is sorted into interested, question, not now, not interested, unsubscribe or out of office, and I get one line on my phone |
| Call prep | A booked call produces a one page brief before it starts |

## What keeps it honest

- **Every claim on a preview page must come from the business's own site.** In one run this check rejected the same page three times, twice for pictures of the wrong trade and once for a caption naming a part the business never mentions.
- **Generated pictures are checked before a page may use them.** A picture with a face, a camera in frame or readable text is remade or dropped.
- **The build fails if a page uses a colour, font or price that is not in the brand file.**
- **Sending has several independent gates.** A bounce rate over the limit pauses cold sending by itself.
- **182 automated tests and 16 scheduled jobs**, with health checks that alert only after two failures in a row.

## Where it stands

It went live in November 2026. In its first weeks it contacted 82 businesses and drew one reply and no sale yet. The system is ahead of its results, and I would rather say so than imply otherwise.

## What I would do differently

- Start with the reply data, not the build. I built the page generator before I knew which trades answer.
- Put the picture check in from day one. The first night of generated pictures had a photographer standing in most of the shots, and nothing caught it until a person looked.

## How it was made

I direct AI coding agents and verify with tests, logs and the rendered result. The stack is Node, Playwright, Remotion, Postgres on Supabase and Vercel.
