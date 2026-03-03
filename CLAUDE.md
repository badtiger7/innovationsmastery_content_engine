# Innovations Mastery — Content Engine

## Channel Identity
- **Channel:** Innovations Mastery (Facebook Reels)
- **Niche:** Daily reels about how companies were created — business origin stories with surprising twists
- **Format:** Short-form video reels (100-140 seconds)
- **Posting:** Daily, typically 17:00-21:00

## Project Goal
Fully automated content engine: topic discovery → fact research → viral script generation.

## Project Structure
```
creation_im/
├── CLAUDE.md                    # This file — the complete engine
├── data/
│   ├── *.csv                    # Facebook performance data exports
│   ├── viral_examples/          # Full scripts of top-performing reels
│   └── viral_counter_examples/  # Full scripts of underperforming reels
├── scripts/                     # Generated scripts (output)
│   └── _tracker.md              # Master tracking sheet
└── research/                    # Company research notes
```

---

## 1. Command Vocabulary

| Command | What it does |
|---------|-------------|
| `suggest topics` | Returns 5-7 scored company suggestions with VPS scores and draft hooks |
| `research [Company]` | Web-searches facts about the company, saves structured notes to `/research/[company].md` |
| `write a script about [Company]` | Writes a full 10-beat viral script, saves to `/scripts/[company].md` |
| `check the script` | Runs the 20-item quality checklist against the most recent script |
| `what have we covered?` | Lists all covered companies from the Already Covered list + tracker |

### Command Details

**`suggest topics`**
1. Generate 5-7 company ideas that fit the viral patterns
2. Score each using the VPS system (Section 4)
3. Apply kill criteria — remove any that fail
4. For each surviving topic, draft a hook in the format: `[Company] [counterintuitive action]… [surprising billion-dollar result]⚡️`
5. Rank by VPS score, highest first
6. Check every suggestion against the Already Covered list (Section 6) — reject duplicates

**`research [Company]`**
1. First check if the company is in the Already Covered list — if yes, warn and stop
2. Run the Research Protocol (Section 8)
3. Save findings to `/research/[company-lowercase].md`
4. End with a VPS score and go/no-go recommendation

**`write a script about [Company]`**
1. Check Already Covered list — if covered, refuse and suggest alternatives
2. Check if `/research/[company].md` exists — if not, run research first
3. Write the script using the 10-Beat Structure (Section 2) and Style Rules (Section 3)
4. Save to `/scripts/[company-lowercase].md` with metadata header
5. Auto-run the quality checklist (Section 9)
6. Add the company to the tracker (`/scripts/_tracker.md`)

**`check the script`**
1. Read the most recently written script from `/scripts/`
2. Run all 20 quality checklist items (Section 9)
3. Report pass/fail for each item
4. Flag any items that need fixing

**`what have we covered?`**
1. Print the full Already Covered list (Section 6)
2. Check `/scripts/_tracker.md` for any new scripts not yet in the list

---

## 2. The 10-Beat Viral Script Structure

Extracted from analyzing 19 proven top-performing scripts. Every script MUST follow this exact structure:

| Beat | Name | Duration | What happens |
|------|------|----------|-------------|
| 1 | **Hook statement** | ~10s | Repeat the paradox from the title. First 2-3 sentences. Must match the reel title exactly. |
| 2 | **Anchor in time/place** | ~12s | Year. City. Founder name. Age or situation. Short punchy fragments. |
| 3 | **The problem/obstacle** | ~15s | One clear business problem stated plainly. Use dialogue from critics/doubters. |
| 4 | **The counterintuitive move** | ~12s | The decision that seemed crazy. Frame as a question or bold declaration. |
| 5 | **Resistance/expert doubt** | ~10s | Critics, board, family react badly. Use quoted dialogue (min 2 quotes). |
| 6 | **The payoff** | ~12s | How and why the move worked. Concrete early results with numbers. |
| 7 | **Scale/exponential growth** | ~15s | "By [year]? [metric]." pattern repeated 2-4 times. Accelerating pace. |
| 8 | **"Today?" pivot** | ~10s | Current state. Big dollar number. Impressive stat. Always starts with "Today?" |
| 9 | **Business lesson** | ~8s | 2-3 punchy sentences. Mirrors the hook paradox. Actionable takeaway. |
| 10 | **CTA** | ~3s | "Follow for more innovations history." — NEVER varies. |

**Total target: 109-132 seconds (280-350 words)**

### Beat Examples from Top Performers

**Beat 1 (Hook):** "Levi Strauss couldn't sell his fabric stock... And accidentally created the world's most famous jeans."
**Beat 2 (Anchor):** "1853. Levi Strauss arrives in San Francisco. German immigrant. 24 years old."
**Beat 4 (Move):** "What if I turn this into pants?"
**Beat 5 (Resistance):** "You need cities." "You need density." "Rural America can't support retail."
**Beat 7 (Scale):** "By 1990? Walmart is everywhere. 1,928 stores." / "By 2000? 100 locations. By 2010? 400 locations."
**Beat 8 (Today):** "Today? Levi's does $6.2 billion annually."
**Beat 9 (Lesson):** "Your excess inventory might be your next product. What you can't sell today could define tomorrow."

---

## 3. Writing Style Rules

These rules are non-negotiable. They define the channel's voice.

### Sentence Structure
- Sentences average 2-8 words. Maximum 12 words — split anything longer.
- Sentence fragments are correct and intentional ("Middle of nowhere." / "Dead serious.")
- One idea per sentence. No compound sentences with "and" or "but" joining two clauses.
- Paragraphs don't exist — it's a continuous stream of short sentences.

### Tense & Voice
- Present tense for past events during the dramatic core (Beats 2-7): "He arrives." "She refuses." "They launch."
- Past tense only for setup context: "had been" / "was already"
- Second person for lessons (Beat 9): "Your critics don't matter." "Build for the people who get it."
- Active voice always. Never passive.

### Dialogue & Numbers
- At least 3 quoted dialogue lines per script (ideally 4-5)
- Dialogue in double quotes: "We need to raise the price."
- Dollar amounts appear minimum 4 times throughout the script
- Use specific numbers, not ranges: "$6.2 billion" not "billions"
- Tiny→huge trajectory must be clear: "$5,000 investment" → "$130 billion empire"

### Rhythm & Emphasis
- Repetition for emphasis is intentional and encouraged: "Every Pizza Hut? Only Pepsi. Every Taco Bell? Only Pepsi. Every KFC? Only Pepsi."
- Question-answer pairs: "Why? Because that $1.50 hot dog says: 'We're on your side.'"
- Lists of three for rhythm: "Scratches. Misalignments. Broken parts."
- The word "But" starts a new dramatic turn — use it to pivot between beats

### Hook/Title Format
```
[Company] [counterintuitive action]… [surprising billion-dollar result]⚡️
[Short punchy business lesson — motto-style]
#companyname #facts #technology
```
- The ⚡️ emoji ALWAYS ends the main hook line
- Second line is a short business lesson (motto/imperative style)
- Hashtags: #companyname (one word, lowercase) #facts #technology

---

## 4. Topic Scoring System — VPS (Viral Potential Score) 0-10

**This is the most critical piece of the engine. Topic choice determines 80% of performance.**

### Scoring Dimensions

| Dimension | Points | How to score |
|-----------|--------|-------------|
| **Paradox strength** | 0-3 | 3 = true paradox ("lost money on purpose → became richest"), 2 = strong contrast, 1 = mild surprise, 0 = no twist |
| **Relatability** | 0-2 | 2 = food/restaurant/everyday brand everyone knows, 1 = known brand but not everyday, 0 = niche/B2B/obscure |
| **Story obscurity** | 0-2 | 2 = almost nobody knows this story, 1 = moderately known, 0 = famous/well-known story |
| **Underdog factor** | 0-1 | 1 = founder was broke/immigrant/dropout/young/failed, 0 = already wealthy/connected |
| **Number anchors** | 0-1 | 1 = clear tiny→huge trajectory ($25 → $2B), 0 = no dramatic number contrast |
| **Story type fit** | 0-1 | 1 = cleanly fits origin/bold_move/comeback archetype, 0 = messy/unclear narrative |

**Raw score: 0-10**

### Multipliers
- **Food/restaurant brand:** raw score × 1.3 (food massively overindexes)
- **Unrelatable luxury brand:** raw score ÷ 1.2 (audience can't connect)

### Kill Criteria (auto-reject regardless of score)
- [ ] Story is already widely known (Netflix origin, Amazon garage, Apple garage)
- [ ] The "counterintuitive move" is actually negligence or luck, not strategy
- [ ] The lesson isn't aspirational (audience can't apply it to their life)
- [ ] Company already covered (check Section 6)
- [ ] No clear dollar amount to anchor the result
- [ ] The story requires too much industry context to understand

### VPS Benchmarks from Real Data
| VPS Range | Expected Performance | Examples |
|-----------|---------------------|----------|
| 9-10 | 1M+ views likely | Culver's (1.2M), Five Guys (1.4M), Vans (1.5M), Levi's (1.6M) |
| 7-8 | 400K-1M views | Mercedes (746K), Krispy Kreme (705K), Dunkin' (751K) |
| 5-6 | 100K-400K views | Snickers (256K), Ford (300K), Chipotle (519K) |
| Below 5 | Under 100K — likely flop | Bentley (68K), Nintendo (73K), Netflix (67K), Amazon (63K) |

---

## 5. What Works vs. What Flops (Data-Backed)

### What Goes Viral (ranked by impact, with real view counts)

1. **Accidental success / mistake origins** — "bought by mistake", "accidentally created"
   - Hilton 2.0M, Levi's 1.6M, Vans 1.5M

2. **Generosity / giving stuff away** — "gave away for free", "lost money on free X"
   - Five Guys 1.4M, Vans 1.5M, Costco (from scripts)

3. **Extreme constraint / simplicity** — "smallest menu", "stopped production", "refused to sell"
   - In-N-Out 1.3M, Toyota 2.4M, Rolex 815K, Culver's 1.2M

4. **Underdog / started from nothing** — "started with $25", "started in parking lot"
   - Culver's 1.2M, Krispy Kreme 705K, Dave's Hot Chicken 263K

5. **Food & restaurant brands** — massively overindex vs. other categories
   - 7 of the top 10 performing reels are food/restaurant brands

### What Flops (avoid at all costs)

1. **Well-known stories** — Netflix (67K), Amazon (63K) — zero surprise factor, audience already knows
2. **Unrelatable luxury** — Bentley (68K), Cadillac (90K) — audience can't connect emotionally
3. **Negligence framed as strategy** — Nintendo (73K) — shipping broken controllers isn't genius, it's negligence
4. **Tech without a surprising origin** — WhatsApp (90K), eBay (80K) — tech stories need extra-strong hooks
5. **No clear paradox in the hook** — if the hook doesn't make you go "wait, what?" it won't stop the scroll

### Category Performance (average views)
| Category | Avg Views | Count | Verdict |
|----------|-----------|-------|---------|
| Food/Restaurant | 680K+ | 15 | Best category by far |
| Automotive | 350K+ | 10 | Strong if story is surprising |
| Retail/Consumer | 300K+ | 12 | Good with strong paradox |
| Luxury brands | 150K | 8 | Risky — needs very strong hook |
| Tech | 100K | 7 | Weakest — avoid unless exceptional story |

---

## 6. Already Covered — NEVER Repeat

### From CSV Performance Data (57 reels + 3 other posts)
| # | Company | Views | Date |
|---|---------|-------|------|
| 1 | Toyota | 2,412,993 | 2025-12-22 |
| 2 | Hilton | 2,041,320 | 2025-12-30 |
| 3 | Levi's | 1,567,369 | 2026-01-25 |
| 4 | Vans | 1,503,219 | 2025-12-26 |
| 5 | Five Guys | 1,370,762 | 2026-02-03 |
| 6 | In-N-Out | 1,291,798 | 2025-12-25 |
| 7 | Culver's | 1,208,803 | 2026-02-13 |
| 8 | Pepsi | 1,078,737 | 2026-02-01 |
| 9 | Ben & Jerry's | 939,883 | 2026-01-14 |
| 10 | Rolex | 814,822 | 2026-01-21 |
| 11 | Dunkin' | 751,127 | 2026-01-17 |
| 12 | Mercedes | 745,918 | 2026-01-30 |
| 13 | Krispy Kreme | 704,932 | 2026-02-06 |
| 14 | Lowe's | 651,876 | 2026-02-08 |
| 15 | Dodge | 645,830 | 2026-01-16 |
| 16 | Rolls-Royce | 635,932 | 2026-01-20 |
| 17 | Harley Davidson | 549,662 | 2026-01-06 |
| 18 | Trader Joe's | 533,012 | 2025-12-29 |
| 19 | Chipotle | 519,349 | 2026-01-18 |
| 20 | Porsche | 472,334 | 2026-01-02 |
| 21 | GM | 461,295 | 2026-01-22 |
| 22 | Patek Philippe | 449,183 | 2026-02-07 |
| 23 | Airbnb | 409,627 | 2026-01-04 |
| 24 | Marriott | 402,104 | 2026-01-26 |
| 25 | Ralph Lauren | 393,296 | 2026-01-31 |
| 26 | Wendy's | 352,441 | 2026-02-14 |
| 27 | Shake Shack | 302,620 | 2026-01-12 |
| 28 | Ford | 300,302 | 2026-01-03 |
| 29 | Dave's Hot Chicken | 262,631 | 2026-02-02 |
| 30 | Snickers | 255,906 | 2026-01-28 |
| 31 | Chick-fil-A | 251,597 | 2026-02-15 |
| 32 | Red Bull | 228,262 | 2026-01-23 |
| 33 | Menards | 224,895 | 2026-02-12 |
| 34 | Microsoft (Xbox) | 174,496 | 2026-02-10 |
| 35 | Apple | 174,273 | 2025-12-21 |
| 36 | Cartier | 145,729 | 2026-02-11 |
| 37 | Home Depot | 141,593 | 2026-01-15 |
| 38 | Burberry | 137,258 | 2026-01-13 |
| 39 | Best Buy | 128,397 | 2026-01-05 |
| 40 | Chanel | 127,499 | 2026-01-19 |
| 41 | IKEA | 127,257 | 2025-12-28 |
| 42 | Nespresso | 120,365 | 2026-01-11 |
| 43 | Taco Bell | 118,857 | 2025-12-23 |
| 44 | BMW | 117,288 | 2026-01-10 |
| 45 | YouTube | 116,946 | 2025-12-31 |
| 46 | DoorDash | 112,551 | 2025-12-18 |
| 47 | M&M's | 110,987 | 2026-01-27 |
| 48 | Whole Foods | 109,232 | 2026-01-01 |
| 49 | Ritz-Carlton | 94,597 | 2026-02-09 |
| 50 | Cadillac | 89,675 | 2025-12-24 |
| 51 | WhatsApp | 89,673 | 2026-01-07 |
| 52 | Target | 83,836 | 2026-02-05 |
| 53 | eBay | 80,380 | 2026-01-24 |
| 54 | Sephora | 79,951 | 2026-01-08 |
| 55 | Lay's | 79,112 | 2026-01-29 |
| 56 | AT&T | 73,356 | 2026-01-09 |
| 57 | Nintendo | 72,986 | 2025-12-27 |

### From Scripts Only (posted before CSV date range)
| # | Company | Source |
|---|---------|--------|
| 58 | Walmart | viral_examples/scripts.md |
| 59 | Nike | viral_examples/scripts.md |
| 60 | Costco | viral_examples/scripts.md |
| 61 | Google | viral_examples/scripts.md |
| 62 | Crocs | viral_examples/scripts.md |
| 63 | Aldi | viral_examples/scripts.md |
| 64 | Bugatti | viral_examples/scripts.md |

### Also covered (counter-examples — posted but flopped)
Netflix, Amazon, Bentley, Nintendo are already in the CSV list above.

**Total: 64 unique companies covered. NEVER script any of these again.**

---

## 7. Priority Topic Queue (Pre-Scored)

Ready-to-go topics, ranked by VPS. Pick from the top.

| Company | VPS | Story Type | Draft Hook |
|---------|-----|-----------|------------|
| **Lego** | 10 | comeback | Lego was 48 hours from bankruptcy… then built a $15B toy empire⚡️ |
| **Domino's** | 9 | comeback | Domino's admitted their pizza was terrible… then became the #1 pizza chain on Earth⚡️ |
| **Raising Cane's** | 9 | origin | Raising Cane's only sells one thing… and makes $3.7B a year doing it⚡️ |
| **Subway** | 9 | origin | A 17-year-old opened Subway to pay for college… and built the largest restaurant chain on Earth⚡️ |
| **Wingstop** | 9 | origin | Wingstop refused to sell burgers… and became a $5B chicken empire⚡️ |
| **Stanley (thermos)** | 9 | comeback | Stanley made thermoses for 110 years and nobody cared… then one TikTok video made them a $750M brand⚡️ |
| **Jersey Mike's** | 8 | origin | A 17-year-old bought a failing sandwich shop… and turned it into a $7B empire⚡️ |
| **Panda Express** | 8 | origin | Panda Express started inside a mall food court… and became a $5B Chinese food empire⚡️ |
| **Old Spice** | 8 | comeback | Old Spice was a dying grandpa brand… then one ad made it the #1 body wash in America⚡️ |
| **Chuck E. Cheese** | 8 | origin | The founder of Atari opened a pizza restaurant for kids… and it became a $1B empire⚡️ |
| **Dollar Tree** | 8 | bold_move | Dollar Tree refused to charge more than $1… and built a $30B empire⚡️ |
| **Abercrombie & Fitch** | 8 | comeback | Abercrombie & Fitch was the most hated brand in America… then staged a $4B comeback⚡️ |

---

## 8. Research Protocol

When running `research [Company]`, follow these steps:

### Step 1: Web Search Clusters
Run 5 targeted searches:
1. **Founding moment:** "[Company] founding story origin" / "[Founder name] how they started"
2. **Counterintuitive move:** "[Company] surprising decision" / "[Company] strategy that seemed crazy"
3. **Current scale:** "[Company] revenue 2024 2025" / "[Company] number of locations employees"
4. **Founder quote:** "[Founder name] famous quote" / "[Company] founder interview"
5. **Resistance/critics:** "[Company] critics doubted" / "[Company] early struggles failure"

### Step 2: Fact Template
Save to `/research/[company-lowercase].md` with this structure:

```markdown
# [Company] — Research Notes

## Quick Facts
- **Founded:** [Year]
- **Founder(s):** [Names]
- **Location:** [City, State/Country]
- **Founder age/situation at founding:** [e.g., "22 years old, college dropout"]
- **Initial investment:** [$X]
- **Current valuation/revenue:** [$X]
- **Number of locations/employees:** [X]

## The Origin Story
[2-3 paragraphs of the founding narrative]

## The Counterintuitive Move
- **What they did:** [One sentence]
- **Why it seemed crazy:** [One sentence]
- **Who doubted them:** [Names/roles + what they said]

## Key Numbers (for script)
- Starting amount: $[X]
- First milestone: $[X] by [year]
- Growth trajectory: [year] → [metric], [year] → [metric]
- Current state: $[X] revenue, [X] locations

## Usable Quotes
- "[Quote 1]" — [Who said it, context]
- "[Quote 2]" — [Who said it, context]
- "[Quote 3]" — [Who said it, context]

## VPS Score
| Dimension | Score | Reasoning |
|-----------|-------|-----------|
| Paradox strength | X/3 | ... |
| Relatability | X/2 | ... |
| Story obscurity | X/2 | ... |
| Underdog factor | X/1 | ... |
| Number anchors | X/1 | ... |
| Story type fit | X/1 | ... |
| **Raw total** | **X/10** | |
| Multiplier | ×X | [reason] |
| **Final VPS** | **X** | |

## Go / No-Go
[GO or NO-GO] — [One sentence reason]

## Red Flags
- [Any issues found during research]
```

### Step 3: Red Flags That Kill a Topic
- Cannot find a clear counterintuitive moment → NO-GO
- The "twist" is common knowledge → NO-GO
- Cannot find specific dollar amounts for the trajectory → NO-GO
- The lesson boils down to "they got lucky" → NO-GO
- Company is private with no reliable revenue estimates → flag but can proceed with "estimated" / "valued at"

---

## 9. Quality Checklist (20 Items)

Run this against every script before it's considered production-ready. All 20 must pass.

### Hook (4 items)
- [ ] **H1:** Title follows format: `[Company] [counterintuitive action]… [result]⚡️`
- [ ] **H2:** Second line is a short punchy business lesson (under 10 words)
- [ ] **H3:** Hashtags present: `#companyname #facts #technology`
- [ ] **H4:** First 2-3 sentences of script repeat/expand the hook paradox

### Structure (4 items)
- [ ] **S1:** All 10 beats are present in correct order
- [ ] **S2:** "Today?" pivot exists and includes a big dollar number
- [ ] **S3:** Script ends with exactly "Follow for more innovations history."
- [ ] **S4:** Business lesson (Beat 9) mirrors the hook paradox

### Style (5 items)
- [ ] **ST1:** No sentence exceeds 12 words
- [ ] **ST2:** At least 3 quoted dialogue lines present
- [ ] **ST3:** Dollar amounts appear minimum 4 times
- [ ] **ST4:** Present tense used for dramatic core (Beats 2-7)
- [ ] **ST5:** Sentence fragments used naturally ("Middle of nowhere." / "Dead serious.")

### Content (4 items)
- [ ] **C1:** Company is NOT in the Already Covered list
- [ ] **C2:** The counterintuitive move is genuine strategy, not negligence or luck
- [ ] **C3:** The lesson is aspirational — audience can apply it
- [ ] **C4:** Specific numbers used throughout (not vague "billions")

### Duration (3 items)
- [ ] **D1:** Word count is 280-350 words
- [ ] **D2:** Estimated duration is 109-132 seconds (word count ÷ 2.6)
- [ ] **D3:** No single beat exceeds ~20 seconds of content

### Scoring
- **20/20:** Production-ready
- **18-19/20:** Minor fix needed — identify and fix before posting
- **Below 18/20:** Rewrite required

---

## 10. Script File Format

Every script saved to `/scripts/` must use this format:

```markdown
# [Company Name]

**Title:** [Full hook with ⚡️]
**Subtitle:** [Business lesson line]
**Hashtags:** #companyname #facts #technology
**Story Type:** [origin / bold_move / comeback]
**VPS Score:** [X]
**Word Count:** [X]
**Est. Duration:** [X seconds]
**Date Written:** [YYYY-MM-DD]
**Status:** [draft / ready / posted]

---

## Script

[Full script text here]

---

## Quality Checklist
[Results of the 20-item checklist]
```

---

## Important Reminders
- The title of each reel IS the hook — first thing viewers see and hear
- Always include the ⚡️ emoji at the end of the main hook line
- All scripts are in English
- When in doubt, study the proven scripts in `data/viral_examples/scripts.md`
- The 4 flop scripts in `data/viral_counter_examples/scripts.md` follow the same structure — the scripts weren't the problem, the topic choice was
- **Topic selection is 80% of the outcome. When in doubt, pick a food brand with an unknown story.**
