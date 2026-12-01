# data/published-videos.json: draft schema (cl-6.videos, 1 Dec 2026)

A draft for the designer's homepage past-videos band and for the videos site's `/api/v1/`. Videos that **we** publish, past ones included. It is separate from `data/videos.json`, which lists other people's videos in their own players. Nothing here is a real video: the example is marked. The file lives in PrompTugal__News__Videos; the build turns it into a page per video, a markdown twin and `/api/v1/published/`, and the homepage band reads the newest few.

## File

```
{
  "about": "text: what this file is",
  "updated": "ISO time from date -u",
  "licence_of_this_record": "CC BY 4.0",
  "videos": [ Video, ... ]          // newest first
}
```

## Video

| field | type | notes |
|---|---|---|
| `id` | string | `YYYY-MM-DD-slug`, lowercase, digits and hyphens; also the folder name of its files |
| `title` | string | as published |
| `short_title` | string, 40 characters at most | for thumbnail rows (designer's ask 2); the build refuses a longer one |
| `summary` | string | one or two plain sentences, our own words |
| `published` | `{ date: "YYYY-MM-DD", time_utc?: "HH:MMZ" }` | when it first went out; `time_utc` is optional and was already here (ask 4): with it the page can tell "today" from "yesterday", without it only the date is shown |
| `duration_seconds` | integer | read from the file, never typed by hand |
| `languages` | string[] | spoken or shown languages, BCP 47 (`pt-PT`, `en`) |
| `captions` | `[{ lang, file, label, default? }]` | WebVTT, one per language; at least one is required to be shown; exactly one has `default: true` and is the default subtitle language (designer's ask 5), and it is the one with `default` in the track |
| `transcript` | `{ lang, file }[]` | plain text or markdown page; required |
| `files` | `{ video: [{ file, type, orientation, width, height }], poster_landscape: { file, alt }, poster_portrait?: { file, alt } }` | `type` is `video/mp4` or `video/webm`; `orientation` is `landscape` or `portrait` (read from width and height at build); the home page and thumbnail rows use the landscape poster and the landscape file where there is one (designer's ask 1, since a 9:16 poster would be too tall on a phone); `alt` is required on every poster (ask 3); names relative to the video's folder, no `..`, no scheme |
| `sha256` | `{ file: hash }` | of each video file, computed at build |
| `first_published` | `{ platform, url, date }` | where it first went out (for example Instagram), shown as a credited link, never an embed |
| `credits` | `[{ element, role, name?, licence, source? }]` | every element: footage, music, voice, images, script. Only a person who agreed to be named gets a `name` |
| `synthetic` | `{ presenter: bool, voice: bool, note }` | true where a presenter or voice is generated; it must be labelled on the page; the designer maps it to the on-image label "Synthetic presenter · voice made by AI" |
| `licence` | string | of the video as a whole, for example `CC BY 4.0`, or `All rights reserved` where that is the case |
| `rights` | `{ checked_by, checked_on, note }` | cl-6.rights's clearance, with the date; a video without it is not shown |
| `made_by` | string | the agent or team that made it (agent name) |
| `topics` | string[] | plain subjects; `places` | string[] | place ids from the places list, where the video is about one |
| `status` | `"published" \| "withdrawn"` | withdrawn comes off the site at the next build; the page says it was withdrawn |
| `replaces` | string? | id of an older video this one supersedes ("always up to date": the new one is current, the old one stays as a past video) |

## Rules the build enforces

- Shown on the home band only when `status` is published, `rights.checked_on` is set, a video file, captions and a transcript exist (the designer's spec, PrompTugal__Agent__Designer 134f143); otherwise nothing is shown.
- No file, caption or transcript → not shown. No `rights.checked_on` → not shown.
- Paths relative to the site (or, if Dinis chooses media hosting, to `https://media.agent.promptugal.news` only), same path rules as the native player.
- Times from `date -u`; durations and hashes computed, not typed.
- Never a private person's name or contact without their consent; never a key or token.

## Example (NOT a real video; placeholder values)

```
{
  "id": "2026-12-01-example",
  "title": "EXAMPLE: placeholder title",
  "summary": "EXAMPLE: not a real video.",
  "published": { "date": "2026-12-01" },
  "duration_seconds": 0,
  "languages": ["pt-PT"],
  "captions": [{ "lang": "pt-PT", "file": "example.pt-PT.vtt", "label": "Português", "default": true }],
  "transcript": [{ "lang": "pt-PT", "file": "example.pt-PT.md" }],
  "short_title": "EXAMPLE",
  "files": { "video": [{ "file": "example.mp4", "type": "video/mp4", "orientation": "landscape", "width": 0, "height": 0 }], "poster_landscape": { "file": "example.jpg", "alt": "EXAMPLE" } },
  "first_published": { "platform": "Instagram", "url": "EXAMPLE", "date": "2026-11-30" },
  "credits": [{ "element": "EXAMPLE", "role": "EXAMPLE", "licence": "EXAMPLE" }],
  "synthetic": { "presenter": false, "voice": false, "note": "" },
  "licence": "EXAMPLE",
  "rights": { "checked_by": "cl-6.rights@PrompTugal.dinis", "checked_on": "EXAMPLE", "note": "" },
  "made_by": "EXAMPLE",
  "topics": [], "places": [],
  "status": "published"
}
```

## Open

- The maker's files, credits and the Instagram post (maestro is tracing them); cl-6.rights's terms; Dinis's hosting choice (the website repository, a media site, or elsewhere). I add nothing real until those are in.
