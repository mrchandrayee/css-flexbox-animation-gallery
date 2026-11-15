# CSS Flexbox Animation Gallery

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/css-flexbox-animation-gallery/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A runnable reconstruction of the five complete CSS Flexbox animation demos shown in the uploaded 18.87-second screen recording.

## Demos
1. **Expanding Flex Cards** — hover a card to expand its flex factor and lift it.
2. **Bouncing Flex Dots** — five dots bounce with staggered animation delays.
3. **Flex Slide Menu Pills** — navigation pills lift and change gradient on hover.
4. **Flex Rotating Stack** — gradient blocks rotate around the Y axis with staggered timing.
5. **Flex Equalizer Bars** — gradient bars pulse with different heights and delays.

## Run locally
No build process or dependencies are required.

```bash
python -m http.server 8000
```

Open http://localhost:8000.

## Project files
- `index.html` — all demo sections and code excerpts
- `style.css` — Flexbox layouts, hover interactions, keyframes and responsive styles

## Extraction details
The recording title is **CSS Flexbox Animation**. Readable CSS shown in the video includes:
- Expanding cards: `display: flex`, `gap: 14px`, `height: 220px`, `flex: 1`, `transition: all .55s ease`, hover `flex: 3`, `translateY(-8px)`.
- Bouncing dots: flex layout with `gap: 18px`, `align-items: flex-end`, `bounceDots 1.2s infinite ease-in-out`, staggered delays `.15s` and `.3s`, and a `translateY(-60px)` keyframe.
- Slide menu pills: `display: flex`, `gap: 12px`, `flex-wrap: wrap`, `justify-content: center`, hover `translateY(-10px) scale(1.05)`.
- Rotating stack: `display: flex`, `gap: 16px`, `perspective: 900px`, `spinStack 3.5s infinite ease-in-out`, Y rotation from `0deg` to `180deg`.
- Equalizer bars: flex aligned to the bottom, `gap: 14px`, `width: 32px`, `barsWave 1.3s infinite ease-in-out`, scaling from `.75` to `1.2`.

The video ends as the heading **Flex Flip Cards Row** begins. Its full demo and source code are not visible, so it is not represented as an extracted section here. All remaining markup, detailed keyframes, stagger timings and responsive rules are reconstructed to create a complete working project. No JavaScript is needed for these CSS-driven effects.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
