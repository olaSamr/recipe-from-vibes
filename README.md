# Recipe From Vibes

Tell it a mood. It feeds you.

Don't tell it what ingredients you have. Don't tell it what cuisine you want. Tell it a *feeling* — "lazy summer afternoon", "aggressive and crunchy", "2am hunger that won't quit" — and it generates a recipe that matches the energy.

## How It Works

1. Type a vibe into the big text box (or hit "Surprise Me" for a random mood)
2. Optionally toggle dietary restrictions (vegetarian, vegan, gluten-free, dairy-free)
3. Get a beautifully formatted recipe card with:
   - A creative recipe name
   - Why this recipe matches your vibe
   - Full ingredients list
   - Step-by-step instructions written like a friend talking to you
   - Time estimate and difficulty rating

## Setup

Just open `index.html` in a browser. That's it. No build step, no dependencies, no npm install.

### With Claude API (recommended)

1. Click the gear icon in the top-right
2. Paste your Claude API key (starts with `sk-ant-...`)
3. Claude will generate unique recipes tailored to your exact vibe

Your API key is stored only in your browser's localStorage and never sent anywhere except Anthropic's API.

### Without API Key

The app ships with 10+ curated vibe-recipe pairs that it matches against your input using keyword matching. Not as magical as the AI version, but still fun and the recipes are genuinely good.

## Features

- **Vibe-based generation**: The core concept. Mood in, recipe out.
- **Dietary restrictions**: Toggle vegetarian, vegan, gluten-free, or dairy-free. Modifies the prompt when using the API.
- **Recipe history**: All past vibes and their recipes are saved to localStorage. Click any to revisit.
- **Print-friendly**: Hit the print button and get a clean, ink-friendly recipe card.
- **Surprise Me**: Random vibe generator for when you can't articulate the feeling.
- **Animated loading**: Cooking icons bounce while your recipe generates.
- **Responsive design**: Works on mobile, tablet, and desktop.
- **No dependencies**: Single HTML file with inline CSS and JS.

## Tech Stack

- HTML/CSS/JS (vanilla, no frameworks)
- Google Fonts (Playfair Display, Inter, Caveat)
- Claude API via direct fetch (claude-sonnet-4-20250514 model)
- localStorage for persistence

## Design Notes

The UI is designed to feel like a modern cookbook crossed with a food magazine. Warm cream backgrounds, terracotta and honey accent colors, serif display type for headings, and a handwritten font for the casual annotations. The subtle cross-hatch texture pattern in the background adds a tactile quality without being distracting.

## File Structure

```
recipe-from-vibes/
├── index.html    # Everything lives here - HTML, CSS, and JS
└── README.md     # You're reading it
```
