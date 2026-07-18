# Voices of the Revolution — Copy (FILLED — Fable pass complete)

**This file is the content workbench.** Opus pinned the *facts*; Fable filled the student-facing prose below at a 5th-grade reading level. The Travis letter text is a verbatim 1836 primary source — do **not** edit it. Build phase (Opus): consume the `story` / `voice` / `found` / `alt` fields and the gloss map as-is.

## Voice & reading-level rules (from Common_Build_Standards §2, §9)
- 7th-grade content at a **5th-grade reading level**. Short sentences. Flag anything over ~20 words.
- Warm, adventurous, respectful. Define hard words on first use.
- **Dignity is non-negotiable.** Seguín and Zavala get the *same heroic care* as the Anglos — Tejanos and Mexican-born founders fought and built Texas too.
- Santa Anna: fair and factual — name both his skill *and* his cruelty; no cartoon villain.
- Fannin: told **without mockery** — his hesitation is the Revolution's hardest lesson, and he and his men paid for it. Sympathy, not scorn.
- **No gore.** The Alamo and Goliad are conveyed by courage and loss, not spectacle.
- Voice quotes: **Travis's is real** (from his letter). All others are framed as *reported or traditional* — write them in that spirit; don't invent fake exact quotations. A good pattern: "As he saw it, …" or "The story goes that he said…".

## The spine: everything points to April 1836
The hook of this app is **"where history found each voice in April 1836."** April 1836 is San Jacinto (Apr 21) — the month Texas won. Note the poignant truth: **Travis and Fannin were already dead by April** (Alamo fell Mar 6; Goliad Mar 27) — so for them, April found their *words and their loss* echoing as the battle cries "Remember the Alamo! Remember Goliad!" Each `found` line should land this spine.

## Data schema the build (Opus, next phase) will consume
```js
people: [{
  id,            // slug (given below)
  name,          // full name (given)
  tag,           // 3–5 word role label (given; tweak wording if you like)
  story,         // ✍️ 3–4 SHORT sentences, 5th-grade level
  voice,         // ✍️ one-line "voice" quote (real=Travis; others reported/traditional)
  found,         // ✍️ one line: "April 1836 found him …"
  image,         // assets/images/<id>.jpg  (Opus/Higgsfield fills art)
  alt            // ✍️ short descriptive alt text for the portrait
}]
// Travis also carries a `letter` object (verbatim text + gloss map) — see bottom.
```

---

## The eight voices — verified facts (turn each into `story` + `voice` + `found`)

### 1. austin — Stephen F. Austin — tag: "The Peacemaker"
FACTS: Called the "Father of Texas." Brought the first 300 American families to Texas (the "Old Three Hundred") and worked for years to keep the peace between colonists and Mexico. Went to Mexico City to ask for reforms; was **jailed there in 1834** on suspicion of stirring up revolt. Freed in 1835, he came home saying peace was over — war was the only road left. Led the volunteer army at the **Siege of Béxar** (late 1835), then was sent to the **United States** to raise money and support.
APRIL 1836 FOUND HIM: in the U.S. as a Texas commissioner, pleading for money, arms, and friends for the new republic. (He died that December.)
story: "Stephen F. Austin brought the first 300 American families to Texas. For years he kept the peace between his colonists and Mexico. Then Mexico jailed him for over a year, though he had broken no law. He came home in 1835 sure of a hard truth: war was the only road left."
voice: "\"War is our only resource.\" — his own written words, 1835"
found: "April 1836 found him far away in the United States, asking for money, arms, and friends for the brand-new republic."
alt: "Portrait of Stephen F. Austin, a calm, thoughtful man in an 1830s dark coat."

### 2. travis — William B. Travis — tag: "The Alamo's Voice"
FACTS: The Alamo's **26-year-old** commander. On **Feb 24, 1836**, besieged by Santa Anna's army, he wrote a letter "To the People of Texas & All Americans in the World" begging for help and vowing never to give up. He died when the Alamo fell on **March 6, 1836**. His letter survived him and swept across Texas and the U.S., pulling volunteers to the cause. (His tile opens the real letter — see bottom.)
APRIL 1836 FOUND HIM: gone since March 6 — but his words "Victory or Death" had become the heartbeat of the fight. "Remember the Alamo!" was shouted at San Jacinto.
story: "William B. Travis was just 26 when he took command of the Alamo. Surrounded by Santa Anna's army, he wrote a letter to the world asking for help. He promised never to give up — and he never did. He died when the Alamo fell on March 6, 1836, but his letter outlived him."
voice: "\"I shall never surrender or retreat… Victory or Death.\" — his real letter, February 24, 1836"
found: "April 1836 found his words still fighting. At San Jacinto, soldiers charged shouting \"Remember the Alamo!\""
alt: "Portrait of William B. Travis, a young commander with steady eyes, the Alamo wall behind him."

### 3. seguin — Juan N. Seguín — tag: "Tejano Captain"
FACTS: A **Tejano** (Texan of Mexican descent) captain from San Antonio. He was *inside* the Alamo, then Travis sent him out through enemy lines as a **courier** to carry a plea for help — which is how he lived. He raised a company of **Tejano cavalry** and fought at **San Jacinto**. A living reminder that Tejanos fought and bled for Texas too. (In 1837 he returned to bury the Alamo defenders with honor.)
APRIL 1836 FOUND HIM: riding with Houston's army — a Tejano captain charging at San Jacinto on April 21.
story: "Juan Seguín was a Tejano — a Texan with Mexican roots — from San Antonio. He stood inside the Alamo during the siege. Travis chose him to ride through the enemy lines and carry a call for help. He lived to fight at San Jacinto — and in 1837, he returned to bury the Alamo's defenders with honor."
voice: "As he saw it, Texas was Tejano ground too — his home, worth every mile he rode."
found: "April 1836 found him on horseback at San Jacinto, leading Tejano cavalry in the charge that freed Texas."
alt: "Portrait of Juan N. Seguín, a young Tejano cavalry captain, confident and watchful."

### 4. houston — Sam Houston — tag: "The General Who Waited"
FACTS: Commander-in-chief of the Texian army. As Santa Anna advanced, Houston **retreated east** for weeks (the "Runaway Scrape"), drilling his men and waiting — even as people begged him to fight. Then at **San Jacinto on April 21, 1836**, he struck. The battle was won in about **18 minutes**, and Santa Anna was captured the next day. Texas was free.
APRIL 1836 FOUND HIM: choosing his one moment — turning at San Jacinto and winning Texas its independence.
story: "Sam Houston led the Texas army by doing the hardest thing: waiting. For weeks he retreated east, training his soldiers while angry voices begged him to turn and fight. He was saving his army for one right moment. At San Jacinto he found it — and won Texas in about eighteen minutes."
voice: "As he saw it, retreat wasn't running away. It was choosing the ground where Texas would win."
found: "April 1836 found him striking at last — April 21, San Jacinto, victory, and Santa Anna captured the very next day."
alt: "Portrait of Sam Houston in a worn campaign coat, weathered and determined."

### 5. santaanna — Antonio López de Santa Anna — tag: "Napoleon of the West"
FACTS (fair + factual): President and general of Mexico, who called himself the "Napoleon of the West." A bold, gifted commander — and a harsh one. He led the assault that took the Alamo and **ordered the executions at Goliad**. At **San Jacinto** his army was surprised and crushed; he was captured on April 22, 1836. Brilliance and cruelty lived in one man.
APRIL 1836 FOUND HIM: captured after San Jacinto — the "Napoleon of the West" a prisoner of the republic he tried to crush.
story: "Antonio López de Santa Anna was Mexico's president and its top general. Bold and gifted, he called himself the \"Napoleon of the West.\" To him, Texans were rebels breaking his country's laws. His skill was real — and so was his cruelty, at the Alamo and at Goliad."
voice: "He named himself the \"Napoleon of the West\" — and he meant it."
found: "April 1836 found him a prisoner. Surprised at San Jacinto, the \"Napoleon of the West\" was captured by the republic he tried to crush."
alt: "Portrait of Antonio López de Santa Anna in a gold-trimmed general's uniform, proud and commanding."

### 6. childress — George Childress — tag: "The Declaration's Pen"
FACTS: The man who **wrote the Texas Declaration of Independence**, adopted **March 2, 1836**, at Washington-on-the-Brazos. He led the small committee that drafted it in a day or two, giving the new nation its founding words while the Alamo was still under siege.
APRIL 1836 FOUND HIM: watching the young republic he'd put on paper fight to survive — the words of March defended on the field in April.
story: "While the Alamo fought for its life, George Childress sat down to write. At Washington-on-the-Brazos, he led the small committee that drafted the Texas Declaration of Independence. He finished in about a day. On March 2, 1836, Texas signed his words and became a nation — on paper, at least."
voice: "As he saw it, a new nation needed its reasons written down for the whole world to read."
found: "April 1836 found him watching the republic he put on paper fight to stay alive — and win at San Jacinto."
alt: "Portrait of George Childress at a writing desk, quill in hand, focused and earnest."

### 7. zavala — Lorenzo de Zavala — tag: "First Vice President"
FACTS (equal heroic care): A respected **Mexican statesman** — once a governor and a diplomat for Mexico — who came to believe in Texas and helped found it. He **signed the Texas Declaration of Independence** and was chosen the republic's **first interim vice president** in March 1836. His own home near the battlefield became a **hospital** after San Jacinto. He crossed a border of loyalty to help build something new.
APRIL 1836 FOUND HIM: serving as vice president of a days-old nation — and opening his home to the wounded of San Jacinto.
story: "Lorenzo de Zavala had already lived a full life in Mexico — governor, lawmaker, diplomat. When Santa Anna seized power, Zavala made a brave choice: Texas. He signed the Texas Declaration of Independence and became the republic's first vice president. After San Jacinto, he opened his own home to the wounded as a hospital."
voice: "As he saw it, he had not left his ideals — his ideals had led him to Texas."
found: "April 1836 found him vice president of a nation only weeks old, tending the wounded of San Jacinto in his own house."
alt: "Portrait of Lorenzo de Zavala, a distinguished statesman in a dark coat, wise and kind-eyed."

### 8. fannin — James Fannin — tag: "The Hard Lesson"
FACTS (no mockery — tragedy, not blame): Commander at **Goliad**. When ordered to fall back, he **hesitated** and delayed too long. His men were surrounded at the Battle of Coleto, surrendered, and about **340 of them — and Fannin — were executed** on Santa Anna's orders on **March 27, 1836**. A brave man whose one hard hesitation became the Revolution's most painful lesson. His men were not forgotten.
APRIL 1836 FOUND HIM: gone since March 27 — but "**Remember Goliad!**" rode into battle at San Jacinto beside "Remember the Alamo!"
story: "James Fannin commanded nearly 400 men at Goliad. When the order came to fall back, he hesitated — a few days too long. His army was caught on open prairie, fought bravely, and surrendered. On March 27, 1836, Santa Anna ordered the prisoners executed, and Fannin died with his men."
voice: "The story goes that he faced the end like a soldier — calm, and thinking of his men."
found: "April 1836 found him gone — but \"Remember Goliad!\" charged beside \"Remember the Alamo!\" at San Jacinto."
alt: "Portrait of James Fannin in a militia officer's coat, earnest and carrying a heavy weight."

---

## Travis's letter — VERBATIM primary source (do NOT edit the words)
Reproduce exactly (it is public domain, 1836). Original spelling/dashes kept. The build renders it on aged parchment; **glossed words are wrapped in <g> tags** so a tap reveals the kid-friendly meaning.

> Commandancy of the Alamo—
> Bejar, Feby. 24th, 1836—
>
> To the People of Texas & All Americans in the World—
>
> Fellow citizens & <g word="compatriots">compatriots</g>—
>
> I am <g word="besieged">besieged</g>, by a thousand or more of the Mexicans under Santa Anna—I have sustained a continual <g word="bombardment">Bombardment</g> & <g word="cannonade">cannonade</g> for 24 hours & have not lost a man—The enemy has demanded a <g word="surrender-at-discretion">surrender at discretion</g>, otherwise, the garrison are to be <g word="put-to-the-sword">put to the sword</g>, if the fort is taken—I have answered the demand with a cannon shot, & our flag still waves proudly from the walls—**I shall never surrender or retreat.** Then, I call on you in the name of Liberty, of <g word="patriotism">patriotism</g> & everything dear to the American character, to come to our aid, with all <g word="dispatch">dispatch</g>—The enemy is receiving <g word="reinforcements">reinforcements</g> daily & will no doubt increase to three or four thousand in four or five days. If this call is neglected, I am determined to sustain myself as long as possible & die like a soldier who never forgets what is due to his own honor & that of his country—**Victory or Death.**
>
> William Barret Travis
> Lt. Col. comdt.
>
> P.S. The Lord is on our side—When the enemy appeared in sight we had not three bushels of corn—We have since found in deserted houses 80 or 90 bushels & got into the walls 20 or 30 head of <g word="beeves">Beeves</g>.—Travis

### Gloss definitions (FILLED — 5th-grade level, tap-to-reveal)
- **compatriots** — "People who share your country — your fellow countrymen."
- **besieged** — "Surrounded by an enemy army so no one can get in or out."
- **bombardment** — "A long, heavy attack with cannon fire that does not stop."
- **cannonade** — "The roar of many cannons firing again and again."
- **surrender at discretion** — "Give up with no promises — the winner decides what happens to you."
- **put to the sword** — "An old phrase that means killed, with no mercy shown."
- **patriotism** — "Strong love for your country and the will to stand up for it."
- **dispatch** — "An old word for speed — it means hurry, come fast."
- **reinforcements** — "Fresh soldiers sent to make an army stronger."
- **beeves** — "An old word for cattle — food on the hoof for hungry soldiers."
