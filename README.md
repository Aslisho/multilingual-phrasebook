# 📖 Multilingual Phrasebook — EN · RU · TG

A clean, fast, open-source phrasebook for **English**, **Russian**, and **Tajik** — built with pure HTML, CSS, and JavaScript. No frameworks, no dependencies, no installs. Just open and use.

🌐 **[Live Demo →](https://your-username.github.io/multilingual-phrasebook)**  
*(Replace `your-username` with your GitHub username after deploying)*

---

## Preview

![Phrasebook Screenshot](screenshot.png)

---

## Features

- 🔍 **Search in any language** — type English, Russian, or Tajik and results appear instantly
- 🗂️ **Category filter** — browse by Greetings, Basics, Numbers, Travel, Food, Everyday, Emergency, and more
- ✨ **Search highlighting** — matched words are highlighted in results
- 📱 **Fully responsive** — works on mobile and desktop
- ⚡ **Zero dependencies** — one single HTML file, no build tools needed
- 🌙 **Dark theme** — easy on the eyes

---

## Why I Built This

I speak English, Russian, and Tajik natively. I noticed there was no simple, open phrasebook that covered all three languages together — especially one that included Tajik, which is underrepresented online.

This project is for:
- Travelers visiting Central Asia
- Language learners studying Russian or Tajik
- Developers who want to fork and add their own languages

---

## Getting Started

### Option 1 — Just open it
Download `index.html` and open it in any browser. That's it.

### Option 2 — Clone the repo
```bash
git clone https://github.com/your-username/multilingual-phrasebook.git
cd multilingual-phrasebook
open index.html
```

---

## How to Add More Phrases

Open `index.html` and find the `phrases` array. Add a new object following this pattern:

```javascript
{ category: "Greetings", en: "Good night", ru: "Спокойной ночи", tg: "Шаби хуш" },
```

**Available categories:**
`Greetings` · `Basics` · `Numbers` · `Travel` · `Food` · `Everyday` · `Emergency` · `Time` · `Family` · `Shopping`

To add a **new category**, just use a new category name — it will appear automatically in the filter bar.

---

## How to Add a New Language

1. Add a new field to every phrase object (e.g. `pm` for Pamiri)
2. Add a new `.phrase-row` block in the `render()` function
3. Add a CSS color variable for the new language label

---

## Project Structure

```
multilingual-phrasebook/
│
├── index.html      ← Everything: HTML + CSS + JS + phrase data
└── README.md       ← This file
```

---

## Phrase Categories & Count

| Category   | Phrases |
|------------|---------|
| Greetings  | 10      |
| Basics     | 15      |
| Numbers    | 15      |
| Time       | 10      |
| Travel     | 20      |
| Food       | 20      |
| Everyday   | 20      |
| Family     | 10      |
| Shopping   | 15      |
| Emergency  | 15      |
| **Total**  | **150+** |

---

## Contributing

Contributions are welcome! If you want to:
- Fix a translation
- Add more phrases
- Add a new language
- Improve the UI

Please open a pull request or create an issue.

---

## Roadmap

- [ ] Add Pamiri (Бадахшонӣ) as a 4th language
- [ ] Add audio pronunciation
- [ ] Add a "copy phrase" button
- [ ] Export phrases as PDF
- [ ] Add more languages (Persian, Uzbek)

---

## License

MIT License — free to use, modify, and distribute.

---

*Built by [your-name] · Dushanbe, Tajikistan*
