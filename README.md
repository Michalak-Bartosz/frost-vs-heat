# Frost vs Heat (Remigiusz Mróz vs Remigiusz Upał) ❄️🔥

An interactive side-by-side literary parody web app contrasting iconic, chillingly absurd quotes by Polish crime fiction author **Remigiusz Mróz** ("Frost") with their fiery, polar-opposite counterparts written by his fictional twin brother, **Remigiusz Upał** ("Heat").

## ✨ Features

* **Side-by-Side Comparison:** Contrast icy quotes on the left with their scorching-hot opposites on the right.
* **Built-in Local AI (Gemini Nano):** Automatically generates humorous, polar-opposite quotes directly in the browser using Chrome's Prompt API (`LanguageModel`)—no API keys or backend required.
* **Smart Fallback:** Seamlessly falls back to an optional user-provided Gemini API key or manual input mode on browsers without local AI support.
* **Atmospheric Ice & Fire UI:** Falling snowflakes, rising glowing embers, frost shimmer, and heat-wave card animations.
* **Zero-Build Static Architecture:** Single-file HTML/Tailwind CSS/JS setup ready for instant deployment on GitHub Pages.

## 📁 Project Structure

* `index.html` – Complete single-file application (UI, animations, local storage state, and Gemini Nano / API integration).
* `.nojekyll` – Tells GitHub Pages to serve static files directly without Jekyll processing.
* `README.md` – Project documentation.
