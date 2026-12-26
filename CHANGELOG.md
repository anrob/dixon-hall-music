# Changelog

## 2026-12-25 — Fan club signups switched off (bot)
- A bot added 13 fake signups in one day, and each address got the welcome email. Fresh's call: switch the form off.
- `api/subscribe.js` now refuses every signup (`SIGNUPS_OPEN = false`); the page hides the form and says signups are back soon (`FAN_CLUB_OPEN = false`).
- Before reopening: add a human check verified on the server, plus a limit on repeats.

## 2026-08-12 — "Beautiful Life" official video on the site — The Reel unhidden, one film only
- John's ask: get the official **"Beautiful Life" music video** (YouTube `5AKRNcBj3Zk`, 3:54, released 8.7.26) onto the site. The kill-switched Reel section was built for exactly this — flipped `REEL_ENABLED` back on (section numbering self-restored, On Film = 02).
- **Fresh's call: only that one video on the site.** So The Reel is now a single-film section — the main screen plays Beautiful Life as a YouTube embed (`youtube-nocookie.com`) inside the lights-down theater; poster hotlinked from the video's own thumbnail; closing the theater removes the iframe (which is what stops playback).
- Everything else went: the Wistia live teaser + Interview cards, the scrub sprite, the ambient loop, and the whole custom `<video>` player (controls/progress/keyboard) — the embed brings its own chrome. `site/assets/reel/` (2.1 MB) deleted. All of it is recoverable from commit `361a72a` if films ever come back.
- `VideoObject` JSON-LD added inside the section, linked to the `#band` entity. `llms.txt` + memory updated with the video + the now-live YouTube channel (@dixonhallband).
- Built on branch `claude/dixon-hall-video-g1vtok` — merging to `main` deploys it (Vercel is git-connected).
- Generated via gpt-image-2-kie (Fresh's Kie account, ~$0.50 total): two poster-style graphics (`dixon-hall-admirals-cup-jul8.*` typographic, `-crest.*` image-to-image with the real logo) and **three engagement scene concepts** (`fb-jul8-truck|dog|crabs.*`) — cinematic tailgate, dog-in-cowboy-hat at the bar, Baltimore crab feast, each with tag-a-friend captions.
- **Direction LOCKED (Fresh: "now we are talking, i love these"):** scenes with diegetic gig info beat poster graphics for feed engagement. Recorded in memory.md; posters reserved for print/story use.

## 2026-07-03 — GHL prompts (design kit, gig post, hero fix) + first social media pair
- Added the three GHL Ask AI prompts that were drafted in chat but never actually written to disk last session (caught mid-session): `content/ghl-design-kit-prompt.md`, `content/ghl-gig-post-prompt.md`, `content/ghl-hero-fix-prompt.md`. Alongside the already-committed `ghl-vibe-clone-prompt.md`, `content/` now has the full GHL toolkit: clone the site, build the design kit, generate gig posts (reusable across all 5 July dates), fix the hero image fit on mobile.
- `media/` — first live photo + caption pair: `dixonhallband-natalies-seafood-kitchen.jpg` (shot at Natalie's Seafood Kitchen, Fallston MD — credit John Dixon Hall Jr) + matching `.txt` with venue/city fields, a real caption in brand voice, and hashtags. Established convention: image + text file share a basename; skip fields (venue/date) that aren't actually known rather than guessing.

## 2026-07-02 — DEPLOYED to Vercel production 🚀
- Live at **https://dixon-hall-music.vercel.app** (project `anrobs-projects/dixon-hall-music`, deployed from `site/`).
- Env vars `AIRTABLE_TOKEN` + `AIRTABLE_BASE_ID` set (Production). `/api/content` verified serving live Airtable data (incl. uploaded cover art) through Vercel. No runtime errors in post-deploy scan.
- Preview-env vars wouldn't stick via CLI — previews fall back to baked-in content (by design). Add via dashboard if ever needed.
- dixonhallmusic.com DNS **not** repointed yet — old site still live until Fresh flips it.
- Also this session: reverted the 3 hero-experiment commits (`6b1e000`) — site back to the Band HQ-era crest hero.

## 2026-07-02 — Airtable content backend (songs + shows)
- Client asked how he'll add songs on release; Fresh promised "a backend." Architecture: **Airtable** (never pauses, unlike Supabase's 2-active free cap — Fresh's call) → `site/api/content.js` Vercel serverless proxy (token in env var, CDN-cached 5 min) → data layer in index.html renders Music + Shows.
- Music section fully data-driven: featured/newest song, Upcoming (countdown + Pre-Save) vs Released ("Available Now" + Listen), streaming buttons auto-hide when empty, uploaded cover art replaces the crest placeholder. Shows: upcoming only, soonest first, past auto-hides.
- **Bulletproof fallback:** fetch fails or unconfigured → baked-in content stays, zero console errors (verified).
- `npm run dev` serves the same function locally (`.env`). Added `.env.example` + `docs/backend.md` (schema, setup checklist, John's workflow).
- **Blocked:** Airtable MCP connector needs re-auth (workspace scope) before Claude can create + seed the base. Then: PAT + Vercel env vars at deploy.

## 2026-07-01 — Full site build (awwwards-grade) + Listen Now nav rework
- Built out the complete one-page site with real copy pulled from dixonhallmusic.com. Used the frontend-design + ui-ux-pro-max skills for direction (one hero element per section, 112px+ rhythm, restraint, contained widths, no parallax).
- **Type system:** Anton (heavy display) × Marcellus/Marcellus SC (serif labels/nav) × Barlow (body); metallic silver gradient on display headings to echo the crest.
- **Sections:** Music/Single (huge "Beautiful Life", live countdown to 7.31.26, pre-save + streaming row, cover-art card built from the crest), About (real bio narrative + both member cards — Hall / Glaze-ex-Pantera), Shows (editorial tour ledger, 5 real MD/PA dates + booking), Media (band photo + branded crest tile + follow tile), Store (5 real merch items w/ prices + placeholder note), Fan Club newsletter (real copy), footer.
- **Nav rework:** removed the pinned/fixed Listen Now. It now scrolls away with the hero nav and **docks as the last item** in the sticky top bar (gold CTA). Nav order: Home · Music · About · Shows · Media · Store · Listen Now.
- Scroll-reveals (IntersectionObserver, no parallax), marquee strip, hover micro-interactions, reduced-motion support. Verified every section + mobile stacking; no console errors.

## 2026-07-01 — Logo loading screen
- Added a cinematic preloader (`#loader`): the metallic Dixon Hall crest with a gold **light-sweep sheen** (CSS `mask-image` of logo.png over a moving gradient, so the shine follows the crest shape), a subtle gold glow, the equalizer motif pulsing below, and "No Limit Country" set in Marcellus SC.
- Reveal logic: shows for a 2s minimum (so the animation always reads), waits for `window.load`, then fades out and unlocks scroll. 6s hard-cap fallback. Respects `prefers-reduced-motion`.
- Verified: mask applies, loader auto-hides to the hero, scroll unlocks, no console errors.

## 2026-07-01 — Hero headroom fix + scroll-dock nav
- **Headroom:** biased the hero crop toward the top (`object-position: center 18%`) and softened the zoom (1.0→1.05) so the space above the crest breathes instead of the tuning pegs jamming the top edge.
- **Scroll-dock nav:** restructured the nav. The bottom split-nav (Home/Music/About · Shows/Media/Store) now crossfades into a sticky top nav bar (logo + links) as you scroll; the Listen Now button is `position:fixed`, stays pinned through the early scroll, then fades out once the top nav docks. Verified the opacity/pointer-events handoff at every scroll depth.
- Added a starter **Shows** section (real MD/PA tour dates) below the hero so the scroll behavior is demonstrable. Marked as placeholder in the footer.
- Mobile: hamburger + pinned Listen Now; top bar (logo + burger) fades in on scroll.

## 2026-07-01 — Project set up + hero built
- Carved `dixon-hall-music` into its own project (own repo, out of the FreshOS monorepo).
- Imported the Claude Design handoff bundle; preserved both hero directions (v1 + v2) in `docs/design-handoff/`.
- Built `site/index.html` from the **v2** design: converted the proprietary `.dc.html` syntax into clean, responsive production HTML — real `:hover` states, SEO/OG meta, favicon, wired social links (FB/IG/TikTok real), and a mobile hamburger menu.
- Confirmed band facts against dixonhallmusic.com (members, single "Beautiful Life" 7.31.26, shows, socials, merch).
- Not deployed — GitHub remote + Vercel staged for Fresh's approval.
