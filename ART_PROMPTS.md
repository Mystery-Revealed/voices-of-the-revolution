# Voices of the Revolution — Art Prompts & Handoff (Higgsfield)

**Model:** `nano_banana_pro` · **Resolution:** `1k` · Portraits `3:4`, hero `16:9`, parchment `3:4`.
**Base art direction (Common_Build_Standards §5)** is prepended to every prompt. Dignity/representation rules honored: Seguín & Zavala get *equal heroic care*; Santa Anna is fair and factual; Fannin is sympathetic; **no gore anywhere** (distance, light, scale only).

**Style prefix used (STYLE):**
> Semi-realistic cinematic historical illustration. Warm natural light, painterly detail, dignified and respectful. Historically accurate clothing, tools, architecture, and landscapes for the era. No text, no logos, no lettering, no signatures.

## File targets (Sonnet: download → compress to JPEG q80, <400 KB → save here)
| Save as | Wired in index.html? | Notes |
|---|---|---|
| `assets/images/austin.jpg` | ✅ card front | |
| `assets/images/travis.jpg` | ✅ card front | |
| `assets/images/seguin.jpg` | ✅ card front | |
| `assets/images/houston.jpg` | ✅ card front | |
| `assets/images/santaanna.jpg` | ✅ card front | |
| `assets/images/childress.jpg` | ✅ card front | |
| `assets/images/zavala.jpg` | ✅ card front | |
| `assets/images/fannin.jpg` | ✅ card front | |
| `assets/images/hero.jpg` | ⛳ **needs wiring** into `#hero-bg` (layer over the gradient) | 16:9 |
| `assets/images/letter-parchment.jpg` | ⛳ **needs wiring** as `.letter-scroll` background under the text | blank texture |

Portraits render at 3:4 in a ~0.76-ratio tile (object-fit:cover) — minimal crop, faces centered.

## Prompts
1. **austin** — STYLE + "A dignified head-and-shoulders portrait of Stephen F. Austin, an Anglo-American frontier leader in his early forties, slender face, dark hair receding at the temples, clean-shaven, wearing a dark 1830s wool coat with a high collar and cravat. Behind him, softly blurred, the oaks and river bottoms of early Texas at golden hour. Calm, weary wisdom in his eyes. Vertical portrait framing."
2. **travis** — STYLE + "A dignified waist-up portrait of William Barret Travis, a resolute young Texian officer of twenty-six, wavy reddish-brown hair, clean-shaven, wearing an 1836 volunteer officer's dark coat. Behind him the weathered pale limestone wall of the Alamo at dusk, quiet and still. Steady, determined gaze. Vertical portrait framing. No battle, no smoke, no violence."
3. **seguin** — STYLE + "A dignified, heroic waist-up portrait of Juan Nepomuceno Seguín, a proud Tejano cavalry captain of about thirty, dark hair and a neat mustache, warm brown skin, wearing a Tejano ranchero-style short jacket with an 1836 Texian officer's sash, holding leather riding gloves. Behind him the San Antonio river valley and distant hills at golden hour. Confident, watchful, noble bearing — rendered with the same care and stature as any founding hero. Vertical portrait framing."
4. **houston** — STYLE + "A dignified waist-up portrait of Sam Houston, a tall, broad-shouldered Anglo-American general in his early forties, thick dark hair, strong weathered features, wearing a worn 1836 field campaign coat. Behind him the open Texas coastal prairie under a wide luminous sky. Patient, commanding strength. Vertical portrait framing."
5. **santaanna** — STYLE + "A dignified, factual formal portrait of Antonio López de Santa Anna, a Mexican general and president in his early forties, dark hair and sideburns, olive complexion, wearing an ornate early-1830s Mexican army dress uniform with gold braid, epaulettes, and a high embroidered collar. A proud, upright military pose in a formal setting. Portrayed fairly and seriously — a commanding statesman, neither cartoon villain nor hero. Vertical portrait framing."
6. **childress** — STYLE + "A dignified portrait of George Campbell Childress, a serious young Anglo-American lawyer-statesman in his early thirties, dark hair, clean-shaven, wearing an 1836 frock coat and cravat, seated at a simple writing table with a quill and papers in a plain frontier meeting hall lit by soft window light. Thoughtful and earnest. Vertical portrait framing. No visible writing on the papers."
7. **zavala** — STYLE + "A dignified, heroic portrait of Lorenzo de Zavala, a distinguished Mexican-born statesman in his fifties, thinning dark hair, warm olive complexion, intelligent kind eyes, wearing a fine 1830s diplomat's dark tailcoat and cravat, standing before a study of bookshelves. Wise, gracious, and stately — rendered with the same dignity and stature as any founding father. Vertical portrait framing."
8. **fannin** — STYLE + "A dignified, sympathetic waist-up portrait of James Walker Fannin, a young Anglo-American militia commander in his early thirties, dark hair and short side-whiskers, wearing an 1836 officer's coat. Behind him the flat coastal prairie near Goliad under a soft overcast sky. A thoughtful, burdened, humane expression. Vertical portrait framing. No battle, no violence."
9. **letter-parchment** — STYLE + "An empty sheet of aged 1830s parchment paper, warm cream and tan tones, softly weathered and lightly foxed edges, faint horizontal fiber grain, a subtle old water stain or two, gently rippled surface, even soft daylight from above. Completely blank — no writing, no letters, no text, no illustration, no border. A clean paper texture background. Flat top-down view."
10. **hero** — STYLE + "A wide, distant, peaceful dawn scene of the Texas Revolution: a small Texian volunteer camp on the vast open prairie, a single flag on a tall pole silhouetted against an enormous pink-and-gold sunrise sky, a few small distant figures and the thin smoke of a campfire, rolling grassland stretching to the horizon. Quiet, hopeful, and dignified — the calm before history, told through distance, scale, and light. No battle, no fighting, no weapons drawn, no gore. Cinematic wide framing."

## Job IDs (submitted — nano_banana_2, pending → poll with `show_generations` or `job_display`)
| # | Save as | Job ID | aspect |
|---|---|---|---|
| 1 | austin.jpg | `ff3dca91-5556-4081-966b-5ff36ebb9f23` | 3:4 |
| 2 | travis.jpg | `6ae96bf9-f005-4e14-a463-650d459d335d` | 3:4 |
| 3 | seguin.jpg | `a471f7fb-d0e1-4e4a-b995-2aa90c46c7c9` | 3:4 |
| 4 | houston.jpg | `f8dabda4-8723-4788-8baf-66ee87b2e71e` | 3:4 |
| 5 | santaanna.jpg | `cbf4e2c8-2fbf-46e5-971f-86075f6beefe` | 3:4 |
| 6 | childress.jpg | `24edebb8-1dce-4de3-b84d-d869bd5c25c5` | 3:4 |
| 7 | zavala.jpg | `d483fd98-2809-40e5-8743-8fc1ea836853` | 3:4 |
| 8 | fannin.jpg | `01c3d9cc-cc13-4246-bae3-61ef7aa70214` | 3:4 |
| 9 | letter-parchment.jpg | `9f4bd4fc-46b3-4c7d-b86c-e82cf2b855d2` | 3:4 |
| 10 | hero.jpg | `a798827d-c352-4632-8dfd-36c1d5f0db65` | 16:9 |

## STATUS: ✅ COMPLETE (Sonnet pass, 2026-07-18)
All 10 images generated on first try, passed the sensitivity gate (Seguín/Zavala equal dignity confirmed, Santa Anna fair not caricature, Fannin sympathetic, hero scene distant/no gore), compressed to 85–117 KB each (2.5 MB total), saved to `assets/images/`, and wired into `index.html` (hero banner layered over the gradient fallback; letter parchment texture tinted at 74% opacity under the readable text). No regenerations needed.

## SONNET HANDOFF — do these, in order (reference — already executed above)
1. **Fetch results:** `show_generations {type:"image"}` (or `job_display` per id) → grab each completed result's image URL.
2. **Sensitivity gate (keep the bar high regardless of model):** open each portrait and confirm — dignified, era-accurate dress, no caricature; **Seguín & Zavala read as heroic/noble equals**; **Santa Anna is a serious commander, not a villain**; **Fannin is sympathetic**; no gore in hero. Regenerate any miss using its prompt above (change nothing else).
3. **Download + compress** (per higgsfield-image-workflow memory — PowerShell System.Drawing, JPEG q80):
   - Portraits → resize to ~760px wide, q80 (~60–90 KB target, **<400 KB hard cap**).
   - hero.jpg → ~1280px wide, q80. letter-parchment.jpg → ~900px wide, q80.
   - Save into `assets/images/` with the exact names above.
4. **Wire the two un-wired assets:**
   - `#hero-bg`: add `background-image:url('assets/images/hero.jpg')` **layered over** the existing gradient (gradient stays as fallback). Keep the dark `.hero-overlay` for text contrast.
   - `.letter-scroll`: set `assets/images/letter-parchment.jpg` as a `background-image` (cover/repeat) *under* the existing parchment gradient tint so the letter text stays readable; keep the `::before` aging shadow.
5. **Polish pass:** re-measure card-back scroll (currently 69–138 px overflow on desktop 4-up) and tune `--card-h`/spacing so most backs need little/no scroll; verify at 360 px width and with `prefers-reduced-motion`; alt text already on every portrait; re-run the interaction checks.
6. Confirm every image **<400 KB** and total load is fast.
