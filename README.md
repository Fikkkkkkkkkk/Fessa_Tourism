# Penang Aesthetic Trail by FEESA

A static Penang travel homepage based on the local visual mockup. New secondary pages will be built separately. The homepage uses shared CSS and JavaScript in `assets/` and can be hosted from the repository root on GitHub Pages.

## Current site

- `index.html` is the only page. Its navigation links to sections of the homepage.
- `assets/site.css` and `assets/site.js` provide styling and navigation behavior.
- The George Town street and Penang food spread are AI-generated artistic depictions. The colonial church SVG is the sketch illustration in the About section. Externally hosted image credits are listed below.
- The Plan Your Trip link opens a draft email. Verify `hello@feesa-penang.com` before publishing.

## Image credits

- Penang Hill funicular: [HundenvonPenang](https://commons.wikimedia.org/wiki/File:Penang_Hill_funicular_railway.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- Kapitan Keling Mosque: [Mohammed Al-Naser](https://commons.wikimedia.org/wiki/File:Kapitan_Keling_Mosque.jpg), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/).

## Preview

Open `index.html` in a browser, or serve the directory:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy

In GitHub repository Settings → Pages, select the `main` branch and `/ (root)` folder. No build step is needed.

The source document and local mockup are ignored by Git. Keep the extracted site assets tracked.
