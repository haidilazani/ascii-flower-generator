<div align="center">

# ASCII Florist

**Describe a bouquet in plain words and watch it bloom in coloured text.**

<p>
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-B59B00?style=flat-square&logo=javascript&logoColor=white">
  <img alt="Canvas 2D" src="https://img.shields.io/badge/Canvas%202D-6D28D9?style=flat-square">
  <img alt="HTML" src="https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white">
  <img alt="CSS" src="https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white">
</p>

### [Try it live](https://aidilazani.netlify.app/demos/florist/)

<img src="docs/screenshots/roses.jpg" alt="A bouquet of red roses and white lilies drawn in coloured letters" width="900">

</div>

Type "a lush bouquet of red roses and white lilies", or drag flowers into a vase yourself. Every petal is drawn in code, turned into characters, and sways in the wind.

## Features

- **Plain-language prompts** that understand flowers, colours and vases
- **16 plants** to arrange by hand: drag to move, resize, recolour or remove
- **6 vase shapes and 8 materials**, from glass to terracotta
- **5 letter styles**: classic, letters, code, binary, or your own words
- **Atmosphere controls** for detail, wind, shimmer, bloom speed, glow and sparkles
- **Save and share** as a PNG, plain text or a link that holds the whole bouquet

<div align="center">
<img src="docs/screenshots/sunflowers.jpg" alt="Sunflowers and lavender in a terracotta jar, drawn in coloured letters" width="820">
</div>

## Run it

Open `index.html` in a browser. There is nothing to install or build.

## How it works

```mermaid
flowchart LR
    P["Your words"] --> A["parser.js<br/>picks and arranges flowers"]
    A --> B["flowers.js, vase.js<br/>draw the scene"]
    B --> C["ascii.js<br/>turns it into coloured characters"]
    C --> D["app.js<br/>animation and controls"]
```

The animation is gentler for people who ask their device for reduced motion.

---

<div align="center">

Built by **Aidil Azani** in Kuala Lumpur · [Portfolio](https://aidilazani.netlify.app) · [LinkedIn](https://linkedin.com/in/azuhaidilazani) · [More projects](https://github.com/haidilazani)

</div>
