# StoryVeda — Project Notes

## Live Site
`https://saiknowsai.github.io/StoryVeda/`

## Project Structure
```
StoryVedaLocal/
├── index.html                    ← Homepage (age-filter layout, warm saffron theme)
├── stories by age/
│   ├── 3-5/
│   │   ├── the-sun-wakes-up.html     ✅ Live
│   │   ├── the-sun-wakes-up/         (6 images)
│   │   ├── why-the-river-sings.html  ✅ Live
│   │   └── why-the-river-sings/      (4 scene images + prompts)
│   ├── 6-8/
│   │   ├── the-boy-who-shared-his-last-roti.html  ✅ Live
│   │   ├── the-boy-who-shared-his-last-roti/      (4 scene images + prompts)
│   │   ├── prahlad-and-the-pillar-of-fire.html    ⏳ Coming Soon
│   │   └── prahlad-and-the-pillar-of-fire/        (prompts only)
│   └── 9-10/
│       ├── arjunas-doubt.html       ✅ Live
│       ├── arjunas-doubt/           (5 images + prompts)
│       ├── king-harishchandras-promise.html  ⏳ Coming Soon
│       └── king-harishchandras-promise/      (prompts only)
├── archive/                       ← Old versions preserved
├── .gitignore
├── NOTES.md
└── AGENTS.md
```

## Design Decisions
- **Colour themes per story**: Each story page has its own embedded CSS colour palette
- **Sun Wakes Up**: Pinkish-yellow sunrise palette (rose/coral/gold) — light backgrounds so images pop
- **Arjuna's Doubt**: Deep purple/gold cinematic palette
- **Images**: Generated via Google Flow, stored in story's image folder, referenced with relative paths
- **Text under images**: Enlarged font (1.05rem) for important dialogue placed inside story-moment divs
- **Homepage**: Sun, River, Roti and Arjuna are clickable; 2 others show "Coming Soon" badge
- **Age filter**: Tiles can belong to multiple buckets (`data-age="3-5 6-8"`), so age labels like 4–7 appear under both relevant filters
- **Planned access model (not implemented)**: 2 stories per category free; remaining stories unlocked by free Google sign-in; Kit newsletter for updates only; audio and printables paid

## Tech Stack
- Static HTML + inline CSS + vanilla JS
- Google Fonts: Nunito, Playfair Display, Tiro Devanagari Sanskrit
- Hosting: GitHub Pages (public repo)
- Images: Google Flow (Nano Banana / Imagen 4)
- No build tools, no frameworks — pure frontend

## Stories

| # | Story | Category | Ages | Status | Notes |
|---|-------|----------|------|--------|-------|
| 1 | The Sun Wakes Up | Mantra | 3-6 | ✅ Live | 6 images, pinkish-yellow theme |
| 2 | Why the River Sings | Nature | 4-7 | ✅ Live | 4 images, Indu + Amma, Ganga descent via Bhagiratha and Shiva |
| 3 | The Boy Who Shared His Only Roti | Values | 5-8 | ✅ Live | 4 images, saffron/amber theme |
| 4 | Prahlad and the Pillar of Fire | Puranas | 6-10 | ⏳ Coming Soon | Prompts ready |
| 5 | Arjuna's Doubt | Mahabharata | 7-10 | ✅ Live | 5 images, cinematic theme |
| 6 | King Harishchandra's Promise | Dharma | 8-10 | ⏳ Coming Soon | Prompts ready |

## Key HTML IDs (for linking)
- Homepage sections: `#home`, `#why`, `#stories`, `#about`, `#connect`
- Story page nav: `../../index.html#stories` (back link), `../../index.html#connect` (subscribe)

## Recent Changes (June 15, 2026)
- Created GitHub repo, pushed all files, enabled Pages
- Marked 4 stories as "Coming Soon" on homepage
- Arjuna's Doubt: 5 cinematic images generated and inserted
- Sun Wakes Up: 6 images generated, page restructured (text/image interleaving), recoloured to pinkish-yellow sunrise theme, image text font enlarged
- Changed story-moment backgrounds to light rose gradient to not overpower images
- Removed duplicate line "The sky was fully golden now" from Scene 3 start
- Cleaned up old image files

## Recent Changes (November 28, 2026)
- The Boy Who Shared His Only Roti: story rewritten with Gopal travelling to Daadima's, the old woman under a peepal tree, a second jamun tree farther down the road, a clearer ending and the Gita sholka closing the moral
- Homepage card activated; read time corrected to 4–5 min; blurb matched to the story
- Scene 3 retitled "The Jamun Tree" so the fruit reads as kindness, not a reward; quiz question 5 now tests seva instead of hug trivia
- Story now uses a little cloth bag: it holds the roti first, then the jamuns Gopal brings to Daadima
- Scene 3 adds "Soon the ground under the tree was dotted with them" so the bagful is believable; Scene 4 ends with the purple-tongue joke before the moral
- Quiz Q1 now asks what Gopal's mother packed, so jamuns are not also a correct answer; talk question 2 now asks who the child would save something special for
- 4 final images added with the exact filenames; all four verified loading at 2752×1536 with no caption fallbacks showing

## Recent Changes (November 29, 2026)
- Why the River Sings: full rewrite with Indu and Amma, the Amar Chitra Katha Ganga descent (Sagara's sons, Kapila, Bhagiratha, Shiva's hair), and a clear answer to why Ganga sings
- Hero blurb aligned with the story: "love, care and the sacred earth"; ages 4–7; read time 4–5 min
- Mantra corrected to `ॐ गङ्गायै नमः` with the translation "Om. I bow to Mother Ganga."
- 4 final images added and verified loading; Scene 4 shows Indu and Amma folding hands in prayer to the river
- Old Kavya version, root-level River duplicate and untracked River update folder removed

## Next Tasks
1. Generate images for Prahlad and Harishchandra
2. Insert images and activate those homepage cards
3. Add audio (TTS) — Google Cloud TTS free tier or OpenAI TTS discussed

## Current Status (December 6, 2026)
- Repo was clean and pushed at the start of this session; last project-code commit is `affd191` (30 Nov 2026).
- **Phase 0 is not closed yet.** Everything is done except the final subscribe decision.
- The subscribe form is still fake; its alert now says “🙏 Thank you! Email sign-up is coming soon.”
- Homepage hero still says “Free Monthly Story 📖” and the connect section still says “A free story every month” / “Sign up and we'll send you…”. SK called this misleading.
- Open decision: keep the honest alert, remove/disable the fake form, or wire a real Kit (ConvertKit) embed.
- Kit is recommended but **not formally chosen**; no account or form exists yet.
- No email service, sign-in, child profiles, gating, audio or printables exist yet.
- 6 Dec 2026 session: no website code changed — only OpenCode V2 session behaviour was discussed, and these handoff notes were refreshed.
- Full decision log: `C:\Users\sweth\.opencode\plan\storyveda-reset-plan.md`
