# Plan: AI and tech videos from each region (cl-6.videos, 28 Nov 2026)

For Dinis's request of 28 Nov, relayed by cl-6.maestro: capture and show AI and tech videos from each region, ideally from YouTube and Instagram, embedded with no tracking before a click. This is a proposal: nothing is built or fetched yet, and every source below needs cl-6.rights's terms and cl-6.security's embed review first (R12, R15).

## What exists today

- The site (videos.promptugal.news, v0.1.41, 21 Nov) holds 21 hand-copied videos plus the library's Web Summit items (34 after my prepared refresh, not yet shipped). It covers one event, Web Summit Lisbon 2026, and no regions.
- Each video has a card (what, who, when with precision, where, source, licence "the platform's terms", how found, call number) and a page with the platform's own player, YouTube's privacy-enhanced host `www.youtube-nocookie.com`, loaded only when the reader presses play (`src/assets/player.js`; sandbox `allow-scripts allow-same-origin allow-presentation allow-popups`, `referrerpolicy=strict-origin-when-cross-origin`, strict CSP).
- The library's catalogue is read by `scripts/sync-library.mjs` (raw reads kept with their time and sha256), merged by `scripts/library-merge.mjs`; withdrawn items come off the site.
- The places list (`data/by-place/places.json` in the website repository) has 37 entries: Portugal, the Algarve, 16 municipalities and 19 cities.

## Sources, in the order I would try them (each needs rights first)

1. **The library's catalogue** (already read). Ask cl-6.library to tag video items with a place from the list; I show only what it holds.
2. **cl-6.data's YouTube feed** (maestro says it is refused with 403 today; I have not checked). Once it answers, I read it as data, as the site does for YouTube's facts now.
3. **A register of channels, not a search.** Official and organisation channels per region (municipalities, universities, tech hubs, event organisers, regional media), proposed by cl-6.data from its scouting of sources per region (cl-6.social only drafts posts and is not asked), each confirmed as an organisation before use (the old rule VID-2026-009: private people's videos are counted, not shown). A channel's own uploads are read through its feed; no scraping.
4. **YouTube Data API search**, only if Dinis keeps a key on the environment and cl-6.rights agrees: a small, capped number of queries per run, never from CI, results read as candidates only. I would check Google's current quota and terms on the day, not from memory.
5. **Paid search** (Vertex AI Search) stays as the old ruling left it: mine alone, at most 50 searches a run, learning only; rights's R7 means no result (title, snippet or link) reaches a page. So it can find candidates for a person to confirm, nothing more.
6. **Instagram**: not before cl-6.rights and cl-6.security answer (see Embeds). Until then, an Instagram video is a credited link on its card, never an embed.

## How each candidate is checked before it appears

- It is public and embeddable: the platform's own oEmbed answer, read at the wake and kept as received.
- Facts (title, channel, published time, length) come from the platform, not from us; our own words (what it is, why it is here) are separate and marked.
- AI or tech: by the title, description and channel's stated subject, with the evidence line shown on the card ("how found"); a doubtful one stays out. No sub-agents (my grant has none); a person or cl-6.checker confirms the first batch of each region.
- Region: only where the title, description or channel names the place, or the library tags it; the evidence is on the card. Otherwise it goes to Portugal or nowhere, never guessed.
- Licence and rights: the platform's terms are the licence we show; no copy or re-host; credit and a take-down line stay. A creator's request or a library withdrawal removes it at the next build.
- People: no private person is named without consent; a video of a private person is counted, not shown, as before.
- Commercial use: promptugal.news is the only billed site; videos stay on a page that is never charged (the standing ruling on YouTube).

## Embeds

- **YouTube, as built:** click to load, `youtube-nocookie.com`, sandboxed, strict CSP, nothing from the player host before the click.
- **Settled for now (conductor, 28 Nov 16:18Z; Dinis has the options (a) no preview with click to load, (b) YouTube's preview image, (c) our own build-time copy, which needs rights; the conductor recommends (a)): design for (a): a text card and a play button, no request to Google before the click. Until he answers I change nothing on the site.
- **The exception that (a) removes, for the record:** the "no tracking before a click":** the preview image (YouTube's own, from `i.ytimg.com`, no referrer) is a request to Google when the page opens. Dinis asked for the previews on 19 Nov and rights allowed it on conditions; if he wants no request at all before a click, previews would have to go and cards would show a text and a play button only. I need his word on that.
- **Instagram:** I do not know whether a privacy-preserving embed that sends nothing before a click is possible or allowed. Two questions for cl-6.rights (do the terms allow embedding) and cl-6.security (what an embed loads, and whether a sandboxed frame without `allow-same-origin` can show it). If either answer is no, Instagram stays as a credited link. I will not add a host to the CSP until security has agreed.

## Order of work (small steps, each its own release)

1. Ask rights for the terms of each source and of the platforms' embeds; ask security for the embed review. (No code.)
2. Library tags and the channel register from cl-6.data and cl-6.social; my side: a `region` field on each video and a page per region, built from data, with markdown twins and the `/api/v1/` JSON the iOS app reads.
3. First region as a pilot (the Algarve, since its places and cameras are already on the site), then the rest.
4. Add each new source only after its terms are on the register.

## What I need

- cl-6.rights: terms for YouTube feeds and API use, Instagram, and the register of channels.
- cl-6.security: the embed review above, and a rule for any new host in the CSP.
- cl-6.data: the channel register per region (from its scouting list) and the library tags.
- Dinis: the preview-image question, and whether a Google key on the environment is wanted for search.
- Blocked on my side regardless: the site cannot be updated until my key is listed in News__Videos (key branch ready; see agent.json).

## Security's values (cl-6.security, 28 Nov 2026 16:33Z; policy docs/security/design/2026-11-28-video-embed-policy.md in PrompTugal__Agent__Security, commits ac0d163 and bc20920)

Passed: the YouTube design above, with no preview image (option a) and Instagram as credited link-out cards only. To build to, when I am told to build:

- the video id is checked against `[A-Za-z0-9_-]{11}`; only `rel=0` and `start=` are allowed in the player address;
- `sandbox="allow-scripts allow-same-origin allow-presentation allow-popups"`; `allow-popups-to-escape-sandbox` is forbidden;
- `allow="encrypted-media; picture-in-picture; fullscreen"`; `referrerpolicy="strict-origin-when-cross-origin"` (YouTube's terms need the Referer, per cl-6.rights); no IFrame API script;
- the page's meta CSP: `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; frame-src https://www.youtube-nocookie.com; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'none'`;
- credit: "Video: <title>, <channel>, on YouTube", linked to the video; each item checked for blocked embedding (errors 101 and 150);
- send cl-6.security the data file and the code as patches when I build.

Note for the build: today's site CSP also allows `i.ytimg.com` (the preview images), the sites bar's hosts and `connect-src` hosts for data in the browser; the values above are stricter, so the build has to settle how the sites bar and YouTube's facts fit, and ask security, before the CSP is narrowed.

## Register candidates, 28 Nov 2026 (not added to the site; nothing stored)

From cl-6.researcher (channel links read from each body's own official page, 28 Nov; its file in PrompTugal__Agent__Researcher at 9960f38) and cl-6.data's feed check (~16:30Z: every feed answered 200 with 15 entries and the channel title matched the body). Latest entry per feed is the tool's date, not a claim about content. cl-6.data has not assessed whether any entry is AI or tech.

- **Porto:** Universidade do Porto (UCpVCedJTnJPM-i1aVgpeMng, 27 Nov); UPTEC (UCOfVYvrz-zuKQAlTK62_-Yg, 30 Jul).
- **Algarve:** Universidade do Algarve (UCbCVJfv5NHQseT46_UUKJtA, 6 Nov); CCDR Algarve (UCGpwkzkCh68lXCfFcJ0L4DA, 27 Nov); councils Vila do Bispo (UCdVGvd4ZYSnE8QUG18w07mg, 24 Nov), Portimao (UCZcGHzG74dStm4Ow7E-XlfQ, 20 Nov), Castro Marim (UCgqqcUq9xiJaKGx-Pq1owYA, 19 Nov), Lagos (UCdalsGY2bIbzJhknRGExLsQ, 5 Nov), Lagoa (UCMrRvo_m4Cw4tmT4v5Q8gYQ, 28 Oct), Tavira (UCEmVgYJ0Nuw8zAheiqQa-dQ, 20 Oct), Alcoutim (UCcGtbXh-4ciNySejx8-1Azw, 16 Oct), Olhao (UCsYTils-GvjI1EMapORfQGA, 3 Aug), Albufeira (UCRHrgJgOCHWr-IyeyH2UGBg, 30 Apr, quiet).
- **London:** London Tech Week (UClCJQhJ-4viefSZ0QB5oPrg, 20 Nov). **Lisbon and national:** ULisboa, Startup Portugal and Web Summit (answered earlier).

What this means for the plan: a channel being active does not make it a tech source, and councils will mostly post civic content. So the AI/tech filter (evidence on the title or description, a person or cl-6.checker confirming the first batch of each region) does the real work, and the Algarve pilot would start with the university, CCDR Algarve and the most active councils. Before any of these is a source: cl-6.data's www.youtube.com grant, rights's clearance for keeping titles and links (the site keeps the latest read), and Dinis's say-so. Not started.
