<div align="center">

# 启灵占心 · Qiling Zhanxin

**Tarot · Lenormand · Liuren · Plum Blossom Numerology — a quick-divination site built for the moment you can't decide**

[中文](README.md) | **English**

🔮 **Try it online: [abugccca.github.io/qiling-zhanxin](https://abugccca.github.io/qiling-zhanxin/)**

</div>

> The whole site switches between Chinese and English with one tap: use the **EN / 中文** button in the top-right corner. You can also open it in English directly with [`?lang=en`](https://abugccca.github.io/qiling-zhanxin/?lang=en).

---

## Contents

- [Why I built this](#why-i-built-this)
- [The four methods at a glance](#the-four-methods-at-a-glance)
- [How to use it](#how-to-use-it)
- [Features in detail](#features-in-detail)
- [Direct links](#direct-links)
- [Technical notes](#technical-notes)
- [Running locally and deploying](#running-locally-and-deploying)
- [Sources and copyright](#sources-and-copyright)
- [Disclaimer](#disclaimer)

---

## Why I built this

Everyday life is full of small decisions you get stuck on: Should I send that message? Should I go tonight or not? A or B? None of them are big, but they keep looping in your head.

**Qiling Zhanxin is a quick-divination tool with one goal: give you a direction in a few seconds so you can make the call and move on.**

- **Instant results**: all four methods give an answer the moment you draw your cards or pick a time. No waiting, no queue.
- **Usable without any background**: every result is marked as favorable or unfavorable, so even if you know nothing about tarot or the I Ching, you can tell at a glance whether the answer leans *yes* or *no*.
- **Easy to go deeper**: want a fuller reading? Take a screenshot of the result and send it to ChatGPT, Claude or any other AI tool, then keep asking. Card names, positions, upright/reversed states and hexagrams are all spelled out on the page, so the AI can read them directly.
- **Made for in-the-moment hesitation**: it isn't meant for life planning. It's meant to give you a nudge the moment you're hesitating: fast, light, effortless.

---

## The four methods at a glance

| Section | How you start | Result | What to look at first | Good for |
|---|---|---|---|---|
| 🌙 **Tarot** | Pick a spread, draw cards from the fan | As soon as cards flip | Upright / reversed, overall reading | Feelings, relationships, mindset, trends |
| 🌊 **Lenormand** | Pick a spread, draw or lay out the full table | As soon as cards flip | Each card tagged *favorable / neutral / caution*; neighbors combine into a sentence | Concrete people and events, what happens next |
| 🏮 **Liuren** (六壬) | Calculated from the current time | Instantly on open | Xiao Liuren gives a direct favorable / unfavorable; Da Liuren shows the three transmissions | Will it work out, will they come, will I find it |
| 🌸 **Plum Blossom** (梅花易数) | A time, two numbers, or a Chinese character | As soon as you type | Body–use relation graded from very favorable to unfavorable | The outcome of a matter and where it goes next |

> Fastest options: **Xiao Liuren** gives a one-word verdict the moment you open it; a **single tarot card** or **single Lenormand card** is enough for a quick nudge.

---

## How to use it

1. **Get clear on your question.** Specific beats vague: "Should I ask them out tonight?" works better than "How's my love life?"
2. **Pick a section.** The top bar has Tarot, Lenormand, Liuren and Plum Blossom; the second bar switches between drawing and the card library, or between Xiao and Da Liuren.
3. **Draw or cast.** For tarot and Lenormand, tap cards by intuition. Liuren and Plum Blossom use the current time by default; you can change the time, or cast with numbers or a character.
4. **Read the result.** Start with the favorable/unfavorable tag and the summary. If that answers it, go make your decision.
5. **(Optional) Screenshot and ask an AI.** Want the *why* or the *what next*? Screenshot the result page and keep the conversation going with any AI tool.

---

## Features in detail

### 🌙 Tarot · violet starry night

- **Full 78-card deck** using the original 1909 Smith–Waite artwork, with reversals on or off.
- **8 spreads**, laid out in their real spatial shapes:

  | Spread | Cards | Shape |
  |---|---|---|
  | Single guidance | 1 | One card |
  | Flow of time | 3 | Past, present, future in a row |
  | Heart triangle | 3 | Triangle: their thoughts, feelings, actions |
  | Lovers' pyramid | 4 | Diamond: both sides, current state, direction |
  | Cross | 5 | Up, down, left, right and center |
  | Two choices | 5 | V-shaped fork |
  | Hexagram | 7 | Six points and a center |
  | Celtic Cross | 10 | Cross (challenge card laid across the present) plus a four-card staff |

- **Readings**: position meaning, keywords and upright/reversed interpretation for every card, plus an overall summary (share of Major Arcana, dominant suit, number of reversals, outcome card).
- **Extras**: shuffle and flip animations, one-tap copy of the reading, draw history (kept only in your own browser), and a searchable library of all 78 cards.

### 🌊 Lenormand · deep sea blue and silver

- **36 original line-drawn cards**, each with its traditional playing-card inset.
- **5 spreads**: single message, three-card sentence, five-card line, 3×3 grid (center card surrounded by eight), and the Grand Tableau (all 36 cards).
- **Combination reading**: Lenormand has no reversals; meaning comes from neighboring cards modifying each other. The site pairs neighbors into short phrases, for example Rider + Heart reads as "news about love".
- **Grand Tableau**: choose your significator (Woman or Man). Once the table is laid out, your card gets a gold frame and its neighbors a blue frame, with a reading of your position and the bottom four "final outcome" cards.

### 🏮 Liuren · ink black and gold

- **Xiao Liuren (小六壬)**: counts the lunar month, day and hour around six palm positions — 大安, 留连, 速喜, 赤口, 小吉, 空亡 — and returns a direct favorable/unfavorable verdict with element, direction and a short reading. A palm diagram marks where the month, day and hour each land.
- **Da Liuren (大六壬)**: picks the monthly general from the solar term, then lays out the full heaven-and-earth plates, twelve heavenly generals, four lessons and three transmissions (using simplified versions of the nine classic selection methods, including 伏吟 and 返吟, suitable as an introductory reference), with six-relation and void markers and a reference reading.
- Casting time defaults to now and can be edited; it is converted to the lunar calendar and four pillars automatically.

### 🌸 Plum Blossom Numerology · rice paper and plum red

- **Three ways to cast**:
  - **By time**: from the lunar year, month, day and hour;
  - **By numbers**: any two numbers you think of;
  - **By character**: write the Chinese character(s) on your mind and cast from the stroke count (simplified characters).
- **Full hexagram set**: primary, nuclear and changed hexagrams drawn side by side, the moving line in red, and the calculation shown step by step.
- **Body–use analysis**: judges the present by the five-element relation between the body and use trigrams, then reads the changed use trigram for where things go next.

---

## Direct links

Add these to the URL to open a section directly, handy for sharing:

| Suffix | Page |
|---|---|
| [`#draw`](https://abugccca.github.io/qiling-zhanxin/#draw) | Tarot draw (default) |
| [`#cards`](https://abugccca.github.io/qiling-zhanxin/#cards) | Tarot card library |
| [`#lenormand`](https://abugccca.github.io/qiling-zhanxin/#lenormand) | Lenormand draw |
| [`#lcards`](https://abugccca.github.io/qiling-zhanxin/#lcards) | Lenormand card library |
| [`#xlr`](https://abugccca.github.io/qiling-zhanxin/#xlr) | Xiao Liuren |
| [`#dlr`](https://abugccca.github.io/qiling-zhanxin/#dlr) | Da Liuren |
| [`#meihua`](https://abugccca.github.io/qiling-zhanxin/#meihua) | Plum Blossom Numerology |

---

## Technical notes

- **Front end only**: a single `index.html` holds all styles and scripts. No server, database or build step.
- **Deterministic rules**: card draws use the browser's cryptographic RNG (`crypto.getRandomValues`); Liuren and Plum Blossom follow traditional rules, so results are reproducible and checkable.
- **Privacy**: your questions and draw history stay in your own browser and are never uploaded.
- **Bilingual**: one tap switches every label, card meaning and reading between Chinese and English, without losing your current draw; your choice is remembered. Add `?lang=en` or `?lang=zh` to a link to open it in a given language.
- **Responsive**: works on phones, tablets and desktops; spreads scale to the screen.

### File layout

```
index.html      The whole site (styles and scripts inline)
cards/          78 tarot images (m00–m21 Major Arcana; w / c / s / p 01–14 = Wands, Cups, Swords, Pentacles)
deco/           Star-and-moon decorations
README.md       Readme (Chinese)
README.en.md    Readme (English)
```

### External dependencies

Loaded from CDNs at runtime (internet connection required):

| Dependency | Purpose | License |
|---|---|---|
| [lunar-javascript](https://github.com/6tail/lunar-javascript) 1.7.7 | Lunar calendar, stems and branches, solar terms | MIT |
| [cnchar](https://github.com/theajack/cnchar) 3.2.6 | Chinese character stroke counts | MIT |
| Google Fonts | Noto Serif SC, Noto Sans SC, Ma Shan Zheng | OFL |

---

## Running locally and deploying

**Local preview**: double-click `index.html`, or serve it for a closer match to production:

```bash
git clone https://github.com/AbugCcca/qiling-zhanxin.git
cd qiling-zhanxin
python3 -m http.server 8000
# open http://localhost:8000
```

**GitHub Pages**: Settings → Pages, Source "Deploy from a branch", branch `main`, folder `/ (root)`, save. The site goes live in a minute or two and updates on every push.

**Custom domain**: enter it under Settings → Pages → Custom domain, then add a CNAME record pointing to `abugccca.github.io` at your DNS provider.

---

## Sources and copyright

- **Tarot images**: scans of Pamela Colman Smith's original 1909 artwork, from the public-domain scans collected by [tarot-json](https://github.com/metabismuth/tarot-json). The artwork is in the public domain in the US; Smith died in 1951, so it is also public domain in most countries that use a life-plus-70-years term.
  - "Rider-Waite" is a registered trademark of U.S. Games Systems; this project refers to the deck as the classic Waite deck instead.
  - Recolored editions from 1971 onward remain under copyright and are not used here.
- **Lenormand cards**: original line drawings rendered as SVG in the page.
- **Decorations** (`deco/`): made by the author.
- **Card meanings and readings**: original writing.

---

## Disclaimer

All readings on this site are for entertainment and self-reflection only and are not medical, legal, financial or any other professional advice. For important decisions, consider your actual circumstances and consult a qualified professional when needed.

---

<div align="center">

Made by **[AbugCcca](https://github.com/AbugCcca) · A bug Lab**

</div>
