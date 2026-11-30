# Penang Aesthetic Trail by FEESA

A static, multi-page Penang travel site based on the local visual mockup. It uses shared CSS and JavaScript in `assets/` and can be hosted from the repository root on GitHub Pages.

## Pages

- `index.html`: mockup-inspired home with a hero, building sketch, six clickable exploration cards, featured itinerary banner and Muslim-friendly travel section.
- `explore.html`: overview of the six experiences.
- `food.html`, `culture.html`, `entertainment.html`, `places.html`, `heritage.html`, `mosques.html`: one page for each exploration card. The navbar's Explore Penang menu links to these same files.
- `about.html`, `itinerary.html`, `packages.html`, `essentials.html`, `accommodation.html`, `contact.html`: the main navigation destinations.
- `credits.html`: sources and licenses for the additional Penang photographs.

The package prices and inclusions come from `site-additional-info.docx`. Four local attraction photos in `assets/` were extracted from that document. `assets/george-town-hero.png` and `assets/penang-food-spread.png` are AI-generated artistic depictions used for the mockup-inspired design, not documentary photographs. `assets/Colonial Church Under Palm-Lined Skies.png` is the sketch style illustration in the About Our Journey section. Additional food, Penang Hill and mosque photographs are loaded remotely and credited in `credits.html`. The itinerary is a suggested flow that FEESA must confirm.

The contact form opens a prepared message in the visitor's email app. It does not send or store enquiries on the site. Verify `hello@feesa-penang.com` before publishing. The Starter and Signature package briefs do not specify whether their starting prices are per person.

## Preview

Open `index.html` in a browser, or serve the directory:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy

In GitHub repository Settings → Pages, select the `main` branch and `/ (root)` folder. No build step is needed.

The source document and local mockup are ignored by Git. Keep the extracted site assets tracked.
