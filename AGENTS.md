# StoryVeda — AI Assistant Context

## Project Identity
**StoryVeda** — Children's Vedic storytelling website. Ancient wisdom through beautiful stories for ages 3-10.

## Working Directory
`C:\Users\sweth\Documents\StoryVedaLocal`

## Live Site
`https://saiknowsai.github.io/StoryVeda/`

## Git
- `git` is not on PATH; use GitHub Desktop's bundled copy.
- Current path: `C:\Users\sweth\AppData\Local\GitHubDesktop\app-3.7.1\resources\app\git\cmd\git.exe`
- This path changes when GitHub Desktop updates. If missing, locate it with:
  `Get-ChildItem "C:\Users\sweth\AppData\Local\GitHubDesktop" -Recurse -Filter git.exe`
- User: saiknowsai
- Repo: https://github.com/saiknowsai/StoryVeda (public)
- Last project-code commit: `affd191` (30 Nov 2026)

## Session / Handoff Docs
- `AGENTS.md` (this file) — project context for any AI session
- `NOTES.md` — project status, changelog, next tasks
- `C:\Users\sweth\.opencode\plan\storyveda-reset-plan.md` — decision log and current open questions (outside the repo, not committed)

## File Structure
```
StoryVedaLocal/
├── index.html                    ← Homepage (age-filter layout, 6 story cards, 4 active + 2 coming soon)
├── stories by age/
│   ├── 3-5/
│   │   ├── the-sun-wakes-up.html     ✅ Live · Mantra (pinkish-yellow sunrise theme, 6 images)
│   │   ├── the-sun-wakes-up/         (6 scene images)
│   │   ├── why-the-river-sings.html  ✅ Live · Nature (teal/silver theme, 4 images)
│   │   └── why-the-river-sings/      (4 scene images + prompts)
│   ├── 6-8/
│   │   ├── the-boy-who-shared-his-last-roti.html  ✅ Live
│   │   ├── the-boy-who-shared-his-last-roti/      (4 scene images + prompts)
│   │   ├── prahlad-and-the-pillar-of-fire.html    ⏳ Coming Soon
│   │   └── prahlad-and-the-pillar-of-fire/        (image-prompts.txt only)
│   └── 9-10/
│       ├── arjunas-doubt.html       ✅ Live · Mahabharata (cinematic theme, 5 images)
│       ├── arjunas-doubt/           (5 scene images + image-prompts.txt)
│       ├── king-harishchandras-promise.html  ⏳ Coming Soon
│       └── king-harishchandras-promise/      (image-prompts.txt only)
├── archive/                       ← Old versions preserved
├── .gitignore
├── NOTES.md
└── AGENTS.md
```

## Key Conventions
- Each story in its own age folder under `stories by age/`
- Each story has a matching image folder (e.g., `arjunas-doubt/` for `arjunas-doubt.html`)
- Story pages follow template: hero → scenes (text + image interleaved) → mantra/quote → value box → reflection → interactive quiz → nav
- Homepage sections: `#home`, `#why`, `#stories`, `#about`, `#connect`
- Story nav back-links: `../../index.html#stories`
- Subscribe link: `index.html#connect`
- Homepage age filter supports multiple buckets per tile via space-separated `data-age` values (e.g. `3-5 6-8`), so labels like ages 4–7 appear under both relevant filters
- Sun Wakes Up, Why the River Sings, The Boy Who Shared His Only Roti and Arjuna's Doubt are clickable; others marked "Coming Soon"

## Live Stories (4/6)
1. **The Sun Wakes Up** — Mantra · ages 3-6 · Gayatri Mantra · gratitude · pinkish-yellow sunrise theme · 6 cinematic images
2. **Why the River Sings** — Nature · ages 4-7 · Ganga · love/care/sacred earth · teal/silver theme · 4 images
3. **The Boy Who Shared His Only Roti** — Values · ages 5-8 · generosity · saffron/amber theme · 4 images
4. **Arjuna's Doubt** — Mahabharata · ages 7-10 · courage · deep purple/gold theme · 5 cinematic images

## Coming Soon (2/6)
5. **Prahlad and the Pillar of Fire** — Puranas · ages 6-10 · faith
6. **King Harishchandra's Promise** — Dharma · ages 8-10 · truth

## Planned Access Model (not yet implemented)
- 2 stories per category free without sign-in
- Remaining stories unlocked by free Google sign-in (Phase 1 Firebase Auth)
- Kit newsletter is for updates only; it does not gate pages
- Audio (including SK-recorded Sanskrit/mantra lines) and printables are paid extras

## Image Naming Convention
- `scene{N}-{description}.jpg` — one per scene, stored in story's image folder
- Arjuna uses spaces in filenames: `scene1-armies final.jpg` etc.
- Sun uses hyphens: `scene1-tiptoe.jpg` etc.
- Roti uses hyphens: `scene1-dusty-road.jpg`, `scene2-old-woman.jpg`, `scene3-squirrel-jamuns.jpg`, `scene4-daadima-door.jpg`
- River uses hyphens: `scene1-river-hum.jpg`, `scene2-lost-horse.jpg`, `scene3-ganga-descends.jpg`, `scene4-indu-listens.jpg`

## Notes
- Root-level `arjunas-doubt.html`, `sun-wakes-up.html`, `Arjunas-Doubt/`, `Sun-Wakes-Up/` are legacy — kept in git for reference
- Old root-level River copies and `storyveda-river-update/` were removed after the 2026 rewrite; the old version remains in git history
- Original full index.html is in `archive/`
- User is in India, prefers free/low-cost tools
- Static HTML project (no build tools, no frameworks)
- Story pages use embedded CSS, no external stylesheets
- Images generated via Google Flow; prompts in image-prompts.txt files
