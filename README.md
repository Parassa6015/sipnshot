# sip'n shot

**sip'n shot** is a mobile-first AI party drink guide. Describe your party in plain language, save your taste profile and allergies, and get AI-powered drink suggestions — with responsible pacing, quantity, and safety guidance built in.

Winner — Social Impact Award, recognizing its focus on alcohol awareness, allergy/tolerance-aware recommendations, and safer, more considerate party planning.

## What It Does

- **Prompt-first setup** — describe the party in natural language on the home screen and get instant suggestions
- **Personal taste profile** — tastes, allergies, tolerance, budget, and disliked categories, saved per user
- **Guest-aware party setup** — guest count, vibe, allergies, and preferences factored into every suggestion
- **AI-powered recommendations** — OpenAI-backed suggestions grounded in a local alcohol catalog, with strict anti-hallucination and region-aware brand rules (no invented drinks, no mismatched regional brands)
- **Mocktail / low-ABV mode** — suggestions can flip to fully non-alcoholic when needed
- **Party pacing & safety** — quantity guidance, water-break cadence, and a safety/caution note with every suggestion
- **Shopping list** — bottle/quantity calculator based on guest count and event length
- **Guest RSVP** — shareable QR-code RSVP flow so guests can respond and share their own preferences
- **Local Picks** — region-aware suggestions and an in-app OpenAI key override

## Tech Stack

- [Next.js](https://nextjs.org/) (App Router) + React + TypeScript
- [Zod](https://zod.dev/) for request/response validation
- OpenAI API (`gpt-4o-mini` by default) for the recommendation layer
- `qrcode.react` for guest RSVP codes
- A local, curated alcohol catalog (`data/alcohol-catalog.json`) used to ground and rank AI suggestions

## Run Locally

1. Install dependencies:

   ```bash
   npm install
   ```

2. Add a local `.env` file:

   ```env
   APP_URL="http://localhost:3000"
   OPENAI_API_KEY=""
   OPENAI_MODEL="gpt-4o-mini"
   ```

   Notes:
   - `OPENAI_API_KEY` powers the live recommendation route. Without it, you can still add it later from the in-app **Local Picks** settings page.
   - `OPENAI_MODEL` is optional and defaults to `gpt-4o-mini`.

3. Start the app:

   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000)

## Main Routes

| Route | Purpose |
|---|---|
| `/` | Start Here — natural-language party prompt |
| `/contacts` | My Taste — personal taste profile, allergies, tolerance, budget |
| `/drafts` | Party Setup — guest count, vibe, allergies, preferences |
| `/itinerary` | Party Plan — pacing itinerary for the event |
| `/shopping` | Shopping List — bottle/quantity calculator |
| `/settings` | Local Picks — region settings + OpenAI key override |
| `/guest` | Guest RSVP — shareable QR-code RSVP flow |

## Recommendation Flow

- Frontend trigger: home screen `Get suggestions`
- Backend route: `/api/recommendations`
- Candidates are first filtered/ranked from the local alcohol catalog, then passed to OpenAI with a strict JSON schema
- The model is constrained to only choose from the provided candidates for its main suggestions, and to use real, region-appropriate brands for alternatives
- Environment key: `OPENAI_API_KEY` (optional in-app override in **Local Picks**)

## Disclaimer

sip'n shot does not promote excessive or irresponsible alcohol consumption. It's designed to provide responsible pacing guidance, budget estimation, and safer environment suggestions for events. Please drink responsibly.
