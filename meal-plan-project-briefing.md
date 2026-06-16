# 🍽 Meal Plan Project — Briefing for Cursor

Hey! Dad asked me to put this together so you have everything you need to take this project and run with it.

---

## What This Is

A static recipe website built so recipes can be imported directly into **AnyList** via the Safari browser extension. Each recipe page uses **Schema.org JSON-LD structured data** — the same format major recipe sites use — so AnyList can automatically pull in the recipe name, ingredients, instructions, nutrition info, and category.

There are currently **14 recipe pages** (7 dinners, each split into a separate main dish and side dish) plus an index homepage.

---

## Live Site

👉 **[https://polite-elf-3a1831.netlify.app](https://polite-elf-3a1831.netlify.app)**

This is the current deployed version. Open any recipe in Safari and tap Share → AnyList to test the import.

---

## Current Stack

- **Pure HTML + CSS** — no framework, no build step, no dependencies
- **Schema.org JSON-LD** in each page's `<head>` for structured recipe data
- **Netlify Drop** for hosting (drag `public/` folder to [drop.netlify.com](https://drop.netlify.com) → instant live URL)
- **No backend** — everything is static files

---

## Project Structure

```
mealplan-v2/
├── public/                        ← Deploy this folder
│   ├── index.html                 ← Homepage, links all 14 recipes
│   ├── recipe-monday-main.html    ← Slow Cooker Salsa Chicken
│   ├── recipe-monday-side.html    ← Cilantro Lime Rice
│   ├── recipe-tuesday-main.html   ← Grilled Salmon
│   ├── recipe-tuesday-side.html   ← Grilled Zucchini & Corn
│   ├── recipe-wednesday-main.html ← Slow Cooker Pot Roast
│   ├── recipe-wednesday-side.html ← Mashed Potatoes
│   ├── recipe-thursday-main.html  ← Shrimp Stir-Fry
│   ├── recipe-thursday-side.html  ← Steamed White Rice
│   ├── recipe-friday-main.html    ← Grilled NY Strip Steak
│   ├── recipe-friday-side.html    ← Asparagus & Baked Potato
│   ├── recipe-saturday-main.html  ← Slow Cooker Turkey Chili
│   ├── recipe-saturday-side.html  ← Steamed Broccoli
│   ├── recipe-sunday-main.html    ← BBQ Chicken Thighs
│   └── recipe-sunday-side.html    ← Roasted Sweet Potatoes
└── README.md
```

---

## Run Locally in Cursor

```bash
cd public
python3 -m http.server 8080
```

Then open `http://localhost:8080` in Safari to test AnyList imports.

---

## How the AnyList Import Works

Each recipe page has a `<script type="application/ld+json">` block in the `<head>`. AnyList's Safari extension reads this when you tap Share → AnyList. The key fields it picks up:

```json
{
  "@context": "https://schema.org",
  "@type": "Recipe",
  "name": "Recipe Name",
  "image": "https://...",
  "recipeCategory": "Dinner",        ← maps to AnyList collection
  "recipeYield": "1 serving",
  "recipeIngredient": ["..."],
  "recipeInstructions": [{ "@type": "HowToStep", "text": "..." }],
  "nutrition": {
    "@type": "NutritionInformation",
    "calories": "320 calories",
    "proteinContent": "42 g"
  }
}
```

**Collection mapping:**
- `recipeCategory: "Dinner"` → imports into Dinner / Main Dishes
- `recipeCategory: "Side Dishes"` → imports into Side Dishes

---

## Hosting Options

Dad wants to talk through hosting together, but here are the options ranging from zero effort to full control:

| Option | Effort | Cost | Notes |
|--------|--------|------|-------|
| **Netlify Drop** | 30 seconds | Free | Drag `public/` to drop.netlify.com. No account needed. URL changes each deploy. |
| **Netlify (with account)** | 15 min setup | Free tier | Connect GitHub repo → auto-deploys on every push. Stable URL. Recommended. |
| **GitHub Pages** | 15 min setup | Free | Deploy from a `/docs` folder or `gh-pages` branch. Good if staying in GitHub ecosystem. |
| **Vercel** | 10 min setup | Free tier | Similar to Netlify, slightly faster deploys. Great DX. |
| **Custom domain** | 1 hr setup | ~$12/yr for domain | Any of the above support custom domains (e.g. `recipes.familyname.com`) |

**Recommendation:** Netlify + GitHub repo is the sweet spot. Push to main → site updates automatically. Dad can even make changes through GitHub's web editor without touching code.

---

## Design Conventions (keep these consistent)

- **Orange badge** (`#e07a3a`) = Main dish
- **Blue badge** (`#4a90a4`) = Side dish
- Food photos from [Unsplash](https://unsplash.com) — search dish name, copy URL, append `?w=800`
- Nutrition is per serving, listed as: calories, protein, carbs, fat

---

## Ideas to Expand (Dad's wishlist + suggested additions)

### Short term
- [ ] Add breakfast and lunch recipes (AnyList collections already exist for both)
- [ ] Add more weekly dinner plans (Week 2, Week 3, etc.)
- [ ] Add a **freezer inventory tracker** — list of what's been vacuum-sealed and frozen
- [ ] Scale servings dynamically with a slider or buttons (JS, no backend needed)

### Medium term
- [ ] Move all recipe data into a **`recipes.json`** file and generate HTML pages from a template (eliminates copy-paste errors, makes adding recipes much faster)
- [ ] Add **filter/search** on the index page by cook method (slow cooker, grill, stovetop, oven) or protein type
- [ ] Build a **weekly nutrition summary** page — total calories and macros across the 7 days
- [ ] **Shopping list generator** — checkboxes on index to select meals, button generates a combined ingredient list

### Longer term
- [ ] **React or Next.js rewrite** if the site grows — would make templating, filtering, and state much cleaner
- [ ] Simple **admin page** to add/edit recipes without touching code (could use a free headless CMS like Contentlayer or even a Google Sheet as the data source)
- [ ] **AnyList API integration** if they ever open one up — auto-push recipes directly

---

## Notes on Dad's Setup

- Cooks for **1 person** — grill and stovetop recipes are scaled to single servings
- Slow cooker recipes (chicken, pot roast, chili) make **4–6 servings** intentionally — he freezes extras in vacuum bags
- Has a **Saber infrared grill** which runs hotter than standard gas — grill times in recipes reflect this
- **No microwave** — all reheating is stovetop; reheat instructions use low heat + splash of water/broth
- Goals: **high protein, fat loss** — recipes are built around ~40–50g protein per main dish

---

## Questions? 

Dad is using Claude (claude.ai) to build and iterate on this — you can continue the conversation there to generate more recipes, adjust the design, or get help with any of the expansion ideas above. The full project history is in that chat.

Good luck — this is a fun one to build out! 🍳
