# NaN•Web Episode 0: Platform Philosophy in the CnAI Era

This directory contains the script, presentation slides, translations, and rendering automation configurations for Episode 0 of the NaN•Web Vlog series.

## 📖 Episode Resources

### 📜 Script Translations
We believe in linguistic sovereignty and universal access to clean technical philosophy. The script for this episode is translated into the following languages:
*   **[English (Original)](en/script.md)**
*   **[Ukrainian (Українська)](uk/script.md)**
*   **[Spanish (Español)](es/script.md)**
*   **[French (Français)](fr/script.md)**
*   **[Arabic (العربية)](ar/script.md)**

### 📊 Presentation Slides
*   **Markdown Source:** [English](en/slides.md) | [Ukrainian](uk/slides.md)
*   **Interactive HTML Presentation:** [slides.html](en/slides.html) (with auto-rendered Mermaid diagrams)
*   **Compiled PDF Presentation:** [NaN•Web Episode 0 Slides.pdf](NaN•Web%20Episode%200%20Slides.pdf)

### 📄 Written Manifesto
*   **Medium Article:** [medium_article.md](medium_article.md)
*   **Cover Banner:** [medium_banner.png](medium_banner.png)

---

## 🎬 Shorts Production Pipeline

Each Shorts clip is isolated in its own folder under the `shorts/` directory, containing:
*   `config.yaml` — Parameters for clipping timestamps, font settings, and layout positioning.
*   `captions.sbv` — Segmented subtitles (max 8-10 words per line).
*   `short.md` — Platform-ready titles, descriptions, and hashtags.

To render any of the Shorts locally, use the rendering engine:
```bash
./generate_short.py shorts/short_<name>_en/config.yaml
```
