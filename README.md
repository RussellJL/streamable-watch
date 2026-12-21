# Streamable Watch (standalone)

SortaStupid reaction catalog as plain static pages, built to watch in Web Video Caster.

- Index: `index.html` — searchable catalog of all 3,005 posts.
- One page per video: `videos/<Title>.html` — the file name IS the video title, in the
  format from his watched list, e.g. `Adventure Time S2 Episode 1-2 Reaction - Sorta Stupid.html`.
  Web Video Caster names a video after the HTML file's name, not its `<title>` tag,
  which is why the Muse-wrapped page (always "Streamable Watch") could not be fixed in place.
- Each video page embeds a fresh signed Streamable MP4 link baked in at build time.
  Built Dec 21, 2026 06:28 PM ET; links expire from Dec 24, 2026 05:26 PM ET.
  Refreshing the page does not renew them — only a rebuild does. No update schedule set yet.
- Counts: 3,005 posts, 2,873 linked, 132 unlinked (131 with no Streamable link in the
  backup, plus Gumball S6 Episode 45-47, Streamable 404).
