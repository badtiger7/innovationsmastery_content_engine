# Innovations Mastery — Content Engine

## Channel Identity
- **Channel:** Innovations Mastery (Facebook Reels)
- **Niche:** Daily reels about how companies were created — business origin stories with surprising twists
- **Format:** Short-form video reels (100-140 seconds)
- **Posting:** Daily, typically 17:00-21:00

## Project Goal
Fully automated content engine: topic discovery → fact research → viral script generation.

## Workflow Steps
1. **Topic Discovery** — Suggest companies/topics with high viral potential based on proven patterns
2. **Fact Research** — Gather surprising, counterintuitive facts about the company's origin/strategy
3. **Script Writing** — Write a complete script using the viral formula below

## Viral Formula (from data analysis of 57 reels)

### Hook Structure (Title = Hook)
`[Company] [counterintuitive action]… [surprising billion-dollar result]⚡️`
- Second line: Short punchy business lesson
- Hashtags: #companyname #facts #technology

### What Goes Viral (ranked by impact)
1. **Accidental success / mistake origins** — "bought by mistake", "accidentally created" (Hilton 2M, Levi's 1.6M)
2. **Generosity / giving stuff away** — "gave away for free", "lost money on free X" (Vans 1.5M, Five Guys 1.4M)
3. **Extreme constraint / simplicity** — "smallest menu", "stopped production", "refused to sell" (In-N-Out 1.3M, Toyota 2.4M, Rolex 815K)
4. **Underdog / started from nothing** — "started with $25", "started in parking lot" (Culver's 1.2M, Krispy Kreme 705K)
5. **Food & restaurant brands** — Massively overindex vs other categories

### What Flops (avoid)
- Companies where the story is already well-known (Amazon, Netflix)
- Luxury brands people can't relate to (Bentley)
- Stories without a strong emotional "twist" or paradox
- Tech companies without a surprising origin story
- Hooks that don't have a clear counterintuitive element

### Script Parameters
- **Duration:** 109-132 seconds (sweet spot)
- **Target avg watch time:** 40-50 seconds (viral threshold)
- **Tone:** Energetic, punchy, educational — like telling a friend a crazy business story
- **Structure:** Hook → Origin story → The counterintuitive move → Why it worked → Business lesson takeaway

### Topic Selection Criteria
When suggesting new topics, prioritize companies that have:
- [ ] A surprising or counterintuitive origin story
- [ ] A moment where they did the OPPOSITE of what seemed logical
- [ ] Relatability (food, retail, everyday brands > obscure B2B)
- [ ] A clear dollar amount to anchor the result ($X billion empire)
- [ ] An emotional hook (underdog, accident, generosity, defiance)
- [ ] NOT been covered yet (check data/performance_data.csv)

## Project Structure
```
creation_im/
├── CLAUDE.md                    # This file — project instructions
├── data/
│   ├── *.csv                    # Facebook performance data exports
│   ├── viral_examples/          # Full scripts of top-performing reels
│   └── viral_counter_examples/  # Full scripts of underperforming reels
├── scripts/                     # Generated scripts (output)
└── research/                    # Company research notes
```

## Important Notes
- The title of each reel IS the hook — first thing viewers see and hear
- Always include the ⚡️ emoji at the end of the main hook line
- Second line is a short, punchy business lesson (motto-style)
- Hashtags format: #companyname #facts #technology
- All scripts are in English
- The viral formula will be refined once script examples are provided and compared
