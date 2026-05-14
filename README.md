# buildusingai.org

Source for [buildusingai.org](https://buildusingai.org) — the home page and lesson decks for the **Build Using AI** community (DFW).

- Plain HTML + CSS landing page in `index.html`
- Lesson decks under `content/lessons/`, each rendered live in the browser via [slidetime](https://github.com/Build-Using-AI/slidetime)
- Hosted on GitHub Pages with `CNAME` → `buildusingai.org`

## Community

- Meetup — https://www.meetup.com/build-using-ai/
- Slack — https://build-using-ai.slack.com/
- LinkedIn — https://www.linkedin.com/company/build-using-ai/

## Local preview

```bash
python3 -m http.server 8000
open http://localhost:8000
```

## Adding a lesson

```
content/lessons/<n>-<slug>/
  index.html      # slidetime scaffold (CDN-pinned)
  lesson.md       # the deck content
  assets/...      # any images the deck references
```

Then add an entry to the `Lessons` list in `index.html`.
