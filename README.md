# 🎨 NotebookLM Slide Styles — AI Assistant Skill

Easily turn any brand guideline, mood, image, or style idea into structured custom instructions for your NotebookLM slides.

This repository contains a ready-to-use AI skill (`SKILL.md`) that teaches your favorite AI assistant (Claude, ChatGPT, Gemini, etc.) how to convert design concepts into standard YAML slide layouts.

### Examples of Result

|                         Without Custom Styles                        |                                                            ✨ With Custom Styles                                                            |
| :--------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------------------------------------: |
| ![Default NotebookLM Slide Placeholder](https://i.imgur.com/8cW1Qsm.png) | ![Custom Styled NotebookLM Slide Placeholder](https://notebooklm-prompt-styles.vercel.app/preview/creative_notebook/creative_notebook_3.webp) |

---

## 📽️ See It in Action

Want to see what this skill can do? Check out the video below to explore slide deck results generated using these custom styles:

👉 **[Watch the Demo Video on YouTube](https://www.youtube.com/watch?v=x3vWKEqKBpY)**

---

## 🔗 Main Repository

This skill is a modular component designed to complement the master project:
👉 **[notebooklm-prompt-styles](https://github.com/YamilAyma/notebooklm-prompt-styles)** (Curated presets, custom prompts, and full customization guides for NotebookLM).

---

## 🚀 How to Set Up (Direct AI Prompt)

You don't need complex code to use this. Just copy the prompt below and paste it into your favorite AI chat assistant (like ChatGPT, Claude, or Gemini) to activate the skill.

### Copy & Paste Prompt:

```text
Please adopt the NotebookLM Slide Styles skill from this repository: https://github.com/YamilAyma/notebooklm-slide-style-skill

Your role is to translate my brand guidelines, moodboards, color palettes, or style ideas into a clean, standardized YAML format that I can paste into NotebookLM's Custom Instructions to style my slide decks.

When I provide you with an image or a design concept:
1. Analyze the typography, color palette, and visual elements.
2. Map these to slide templates (Covers, split layouts, processes, timelines, and profiles).
3. Generate image prompts to match the style.
4. Output a clean YAML code block matching the system specifications.

Reply with "Ready" if you understand, and I will provide my first design request.
```

*Note: You can find the complete raw instructions in [SKILL.md](skills/notebooklm-slide-styles/SKILL.md). Copy & Paste.*

---

## 💡 How It Works

```
🎨 Share your Idea/Image ➔ 🤖 AI Assistant processes it ➔ 📋 Copy the YAML ➔ 🛝 Paste into NotebookLM
```

1. **Input**: You describe a vibe (e.g., "Scandinavian Minimalist") or upload an image/brand book.
2. **AI Action**: The AI extracts colors, fonts, layout balances, and creates matching prompts for image generators.
3. **Output**: You get a valid YAML layout configuration.
4. **Result**: You paste the YAML into NotebookLM to generate beautifully styled, consistent slides.

---

### Result examples

|                  Example 1                  |                  Example 2                  |
| :-----------------------------------------: | :-----------------------------------------: |
| ![Example 1 ](https://notebooklm-prompt-styles.vercel.app/preview/kawaii_playful/kawaii_playful_1.webp) | ![Example 2 ](https://notebooklm-prompt-styles.vercel.app/preview/whimsical_animation/whimsical_animation_3.webp) |
| ![Example 3 ](https://notebooklm-prompt-styles.vercel.app/preview/monster_party/monster_party_3.webp) | ![Example 4 ](https://notebooklm-prompt-styles.vercel.app/preview/science_sketch/science_sketch_2.webp) |
| ![Example 5 ](https://notebooklm-prompt-styles.vercel.app/preview/digital_nomad/digital_nomad_3.webp) | ![Example 6 ](https://notebooklm-prompt-styles.vercel.app/preview/soft_editorial/soft_editorial_2.webp) |

---

## 📂 Repository Structure

* [SKILL.md](skills/notebooklm-slide-styles/SKILL.md): Core instruction file that teaches the AI how to generate slide styles.
* [example_styles.yaml](skills/notebooklm-slide-styles/references/example_styles.yaml): Pre-configured ready-to-use YAML style configurations.

---

## 📄 License

This project is open-source and licensed under the MIT License.
