### Pairings
An iOS app that tells you what to actually order at a restaurant.

Status: beta-ready, not yet launched. The code lives in a private repo. This page explains what the product does, the decisions behind it, and where it currently falls short.

## The problem

At an unfamiliar restaurant, the menu is the obstacle. Too many options, no context for which ones are actually good, and a real fear of ordering wrong and missing what the place does best. Diners call it analysis paralysis. Review sites don't solve it, because they tell you whether a restaurant is good, not what YOU should order there.

Most recommendation tools also stop at the individual dish. Pairings composes a whole meal, so the dishes balance each other across flavor, texture, spice, and cost.

## What it does

Learns your palate. An eight-screen signup builds a profile across twelve-plus taste dimensions: spice, sweetness, umami, acidity, bitterness, salt, how adventurous you are, textures you like, regional leanings, temperature, and drink pairings. Dietary restrictions and hard no-go ingredients are captured separately.

Composes a meal, not a list. Pick a restaurant, say what the occasion is and how hungry you are, and it builds a full order from that menu. Every dish comes with a confidence score, five match dimensions, and a short explanation. There's a written summary of why the meal works together.

Takes allergies seriously. Dietary restrictions are enforced twice, once before the AI ever sees the menu and once after it picks. Anything it can't verify gets flagged rather than quietly served.

Remembers and improves. Save meals to a cellar, rate them overall or dish by dish, swap dishes you don't want, and re-order at a place you liked.

Helps you at the table. A server-facing card showing the order, dish modifiers, and an allergen summary.

Also: search and trending restaurants, full dark mode, notification digests, GDPR data export, and account deletion.

## How the recommendation works

Stage one: rules. Eleven fixed filters cut the menu down before any AI is involved. Dietary restrictions and guardrails are hard exclusions. Spice, sweetness, umami, acidity, bitterness, and salt are matched against the profile. Adventure level, price tier, and meal balance across starters, mains, and desserts are applied by party size. If filtering leaves fewer than three dishes, constraints relax progressively rather than returning nothing.

Stage two: the model. Gemini ranks the survivors and explains its picks. The backend does not trust the output: it drops dishes the model invented, caps duplicate quantities, and recomputes the bill from real menu prices rather than the model's arithmetic. Malformed output triggers a retry. A timeout falls back to an older model version.

Stage three: a safety pass. If the user has restrictions, a second, narrower AI call checks the chosen dishes and returns safe, unsafe, or unsure for each. Unsafe dishes are dropped. Unsure ones stay with a caution note.

Why it's built this way. The safety logic is fixed rules on both ends, and the AI only handles the part that is genuinely a matter of taste. It never gets the final word on whether something is safe to eat.

## Decisions worth explaining

The model choice is a cost decision, not a permanent one. Gemini is what runs today because its free tier makes the economics work while the product is pre-revenue. That tier allows 15 requests per minute per model rather than in total, so when the newest model is rate-limited the request drops to the next version down, then the next, which gets roughly three times the usable throughput at no cost. I'm evaluating other providers for the version that has real users behind it. If all three models fail, the user gets a clear error and a retry, not a confident-sounding recommendation built on nothing.

The allergen check fails open, on purpose. If that second AI call breaks, the meal still comes back, marked unverified, with a "check with the restaurant" note in the app. Blocking someone's dinner because a background service hiccuped is a worse outcome than showing them a caution.

Every request is traceable. Each one carries an ID through the logs, so a user reporting a problem can be traced to the exact request that failed instead of guessing.

User text is treated as untrusted. Anything a user types is sanitized and wrapped before it reaches an AI prompt, so nobody can talk the recommender into ignoring its own rules.

## Where it stands today

Done: the full app, the recommendation engine, accounts, saving, rating, dark mode, and 287 automated tests that all pass.

Not done:

No users yet. Nobody outside the project has used it.
Four restaurants loaded, against a target of 20 to 30 for a beta. easy to do with workflow created so saving this to be closer to deployment. 
Never deployed. The backend is containerized and configured but has only run locally.
Menu data is the bottleneck. The ingestion tooling works. Sourcing complete, structured menus at volume is the open problem, and it is the main thing standing between four restaurants and a real beta.

## By the numbers
	
Mobile screens	38
Reusable components	22
API endpoints	21
Automated tests	287 (193 backend, 94 mobile)
Database tables	10
Taste dimensions captured	12+
Filter rules before the AI runs	11
Restaurants loaded	4
Users	0

Built solo, using Claude Code and AI-assisted development. I owned the architecture, the scope calls, the review, and the debugging.
