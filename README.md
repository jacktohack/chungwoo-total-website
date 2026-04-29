# CHUNGWOO TOTAL - Company Website

Official website for CHUNGWOO TOTAL Co., Ltd. — a plant civil & structural engineering firm based in Seoul, Korea.

## Overview

A single-page responsive website showcasing 30+ years of plant engineering expertise across petrochemical, power generation, and industrial/environmental sectors.

## Features

- Single-page responsive design
- Multi-language support (Korean / English / Japanese / Chinese)
- Scroll animations (number count-up, fade-in)
- Mobile-optimized
- No server required (static hosting)

## Tech Stack

- HTML5 / CSS3 / Vanilla JS
- Google Fonts (Inter, Noto Sans KR)
- No framework, no build step

## Deploy

Static files — deploy to any of the following:

- **GitHub Pages**: Settings > Pages > main branch
- **Netlify**: Drag & drop folder
- **Cloudflare Pages**: Git auto-deploy

## Structure

```
├── index.html          # Main page
├── style.css           # Stylesheet
├── script.js           # i18n + animations
├── lang/
│   ├── ko.json         # Korean
│   ├── en.json         # English
│   ├── ja.json         # Japanese
│   └── zh.json         # Chinese
├── assets/             # Images (to be added)
└── README.md
```

## Local Development

```bash
python3 -m http.server 8888
# Open http://localhost:8888
```

## License

© 2024 CHUNGWOO TOTAL Co., Ltd. All Rights Reserved.
