# Autocut — Studio Editing & Auto-Prompt Package (v3)

Zero API key. Everything is copy-paste into Gemini, ChatGPT, Claude, Google Flow, Higgsfield or any image AI.
Niches, style locks, lock lines and prompt templates come from the `niche-generate` skill.

## Files
- `studio-editing-standalone.html` — one file, open in a browser
- `studio-editing.html` / `.css` / `.js` — same app, split files
- `autocut-autoprompt.user.js` — Tampermonkey / Violentmonkey userscript that auto-fills the prompts into AI sites

Items / Furniture (AI Drama) has an **AI planner prompt**: copy it into any AI, paste the reply back, and **Fill Items & Furniture** reads the last two lines (`KEY ITEMS:` and `FURNITURE:`).

## What's in it
1. **12 niches** (same numbering as niche-generate): AI Drama, Roblox Town Story, What-If, 3D Stickman, Horror Folklore, 2D Stickman, Geography, History, POV 3D Story, Anime Ghibli-style, Anime, Science.
2. **Script & clip prompts** — niche-aware. AI Drama uses the Flow Mode order (bible, setting lock lines, timed + dialogue script, 10-second scene prompts with FLAWLESS LOCK, credit budget). Flow niches use the STYLE LOCK + clip rules. Code-rendered niches get a script prompt.
3. **Text to Image** — Master Character Prompt (5 variants) and Master Location Prompt from the skill, plus a site picker (Google Flow, Higgsfield, Nano Banana, other). **AI Drama auto-selects Google Flow and locks the picker.**
4. **Frame to Video (AI Drama only, auto)** — first-frame prompt, last-frame prompt, and the 10-second Frames-mode clip prompt.
5. **Items / Furniture (AI Drama only, auto)** — prop reference sheet and furniture/interior prompt.
6. **Random 5 Stories** — Roblox, What-If, 2D Stickman, 3D Stickman (change `STORY_PICKER_NICHES` in the JS to adjust).
7. Channel name: **Suggest Names** chips and **Let AI Choose** (copies the AI prompt) sit right under the Channel Name field. Plus thumbnail, profile picture, banner/background prompts (platform sizes + niche style lock).

## Notes (also shown inside the app)
1. **Items / Furniture:** the skill had no items or furniture prompt, only interior and location prompts. These two were written new, in the same lock-line format as the Master Location Prompt. Read them before production.
2. **Story picker mapping:** Random 5 Stories is on Roblox Town Story, What-If, 2D Stickman and 3D Stickman. Change `STORY_PICKER_NICHES` in `studio-editing.js` to adjust.
3. **Style locks:** Geography, History, POV, Ghibli-style, Anime, Science, 3D Stickman and What-If use the skill's text word for word. Roblox, 2D Stickman and Horror have no single style-lock string in the skill, so their style lines are condensed from the pipeline docs. Paste the full pipeline look before final production.
4. **Auto select:** for AI Drama the text-to-image site is chosen and locked (Google Flow, Image mode); Frame to Video and Items / Furniture appear only for AI Drama.
5. **Image models:** prompts say "newest Nano Banana in your picker" instead of a version number. Check the site's model list before generating.

## AutoPrompt userscript (Tampermonkey / Violentmonkey)
1. In the extension create a **New script**, paste `autocut-autoprompt.user.js`, save.
2. Local file use: allow file URL access for the extension (Chrome: Extensions > Tampermonkey > Details > Allow access to file URLs). Otherwise use **Copy queue JSON** in Studio and **Import clipboard** in the panel.
3. In Studio click **Send to AutoPrompt**. The status line confirms how many prompts arrived.
4. Open an AI site. The **Autocut AutoPrompt** panel appears (draggable). **Fill next** pastes one prompt; tick **Auto-submit** and use **Run all** to submit them with a delay between each.
5. The panel shows only the right kinds per site by default: chat sites (Gemini, Claude, AI Studio) get script, planner and name prompts; image/video sites (Google Flow, Higgsfield, Midjourney) get the image and clip prompts; ChatGPT gets chat and image. Tick chat/image/video to override.
6. If the box or button isn't found, use **Pick prompt box** / **Pick generate button** once; it is remembered per site.
7. Other sites: add them under the script's **User matches** (Tampermonkey) or **Custom match** (Violentmonkey). The script runs only on the listed sites, never on every page.

Safety defaults: Auto-submit is OFF, Run all asks for confirmation and warns about credits (Google Flow video is 10 credits per 10 seconds), and prompt text is only typed into the box, never executed.
Not verified: it was tested in a simulated page only, not on the live sites. Site layouts change, so expect to use the Pick buttons now and then. Some sites restrict automation in their terms; use your own account and realistic delays.
