# 🎮 Gray Zone Warfare - Hideout Checklist

An interactive checklist for the materials you need to build out your Hideout in **Gray Zone Warfare 0.5 "Rogue Ops"**.

**Languages:** [English](README.md) | [Deutsch](README-de.md)

**Live:** https://vims.github.io/gray-zone-warfare-hideout/

## ✨ Features

- 🧱 **52 parts, 28 materials** - the full level 1 build, summed up as one shopping list
- ➕ **Counters** - track how many of each material you already have
- ✅ **12 stations** - tick off what you have built across all three rooms
- 🟢 **Live coverage** - a station's material turns green once you have enough of it
- 📊 **Progress bar** - parts collected and stations built at a glance
- 🧭 **Build order** - prerequisites are called out where one station needs another
- 🗺️ **Spawn notes** - where the materials come from, with confidence marked
- 💾 **Auto-save** - progress is kept locally in your browser
- 🌐 **Bilingual** - switch between English and German
- 🌙 **Dark Mode** - comfortable dark theme
- 📱 **Responsive** - works on desktop, tablet & mobile
- ⚡ **Offline** - works without an internet connection

## 🚀 Usage

### Online (GitHub Pages)
Open the website directly in your browser - no installation needed!

**URL:** https://vims.github.io/gray-zone-warfare-hideout/

### Locally
```bash
# Clone the repository
git clone https://github.com/VimS/gray-zone-warfare-hideout.git
cd gray-zone-warfare-hideout

# Open with Live Server (VS Code Extension) or simply open index.html in your browser
```

## 🏚️ What the Hideout Needs

The Hideout unlocks at **Lab Rat 2 + Artisan 2**. Smuggling tasks need **Banshee 3**. A fourth room is visible but still locked in 0.5.

### Utility Room (1 station)
Generator - powers everything else, so build it first.

### Laboratory (6 stations)
Heat Source • Extraction Vessel • Reaction Vessel • Filtration • Glassware • Analysis

### Electronics Workshop (5 stations)
Hardware • Software • Micro Electronics • Machine Tools • Storage Equipment

Level 1 builds cost materials only. Cash enters at level 3, roughly $30,000 to $45,000 per station.

## 📐 How Accurate Is This?

The level 1 costs agree across four independent community guides. They are **not** from official patch notes, so check them against the in-game build screen if in doubt, especially after a hotfix.

Levels 2 and 3 are largely undocumented in public. Only six recipes are backed up by a source; the rest are blank in every wiki checked. Those gaps are shown as gaps rather than guessed at.

Sources are listed at the bottom of the page. State: update 0.5 Rogue Ops (22 October 2026), hotfix 0.5.0.2.

## 💾 Data Storage

The checklist automatically saves your progress in **browser storage (localStorage)**:
- Device-specific (not synced between devices)
- Personal (only you can see your data)
- Persistent (until you clear your browser cache)

**Export your data:** Copy from the browser console:
```javascript
localStorage.getItem('gzw-hideout-data')
```

## 🔧 Development

Make changes directly in `index.html`. The file is self-contained and requires no build tools.

### Adding or correcting a station
In the `<script>` section where `ROOMS` is defined:
```javascript
{
  key: 'heat',
  name: 'Heat Source',
  dev: 'Open Fire Pit',
  fx: '+1 Heat Control',
  pre: { de: 'braucht +1 Heat Control', en: 'requires +1 Heat Control' },
  cost: { steel: 3, constr: 2, wood: 1 }
}
```
The `cost` keys refer to `MAT`. The shopping list and the totals in the progress bar are **calculated from the stations**, so correcting a cost is enough - the list cannot drift out of sync.

### Adding a material
Add it to `MAT` with a category (`struct`, `mech`, `chem`, `elec`, `tool`), then reference its key in a station's `cost`.

### Adding translations
Edit the `translations` object to add new languages or update existing ones. Material and station names stay in English on purpose - that is how they are labelled in-game.

## 📝 License

Free to use - feel free to modify and share!

## 🌐 Languages

- 🇬🇧 **English** - [README.md](README.md) (main)
- 🇩🇪 **Deutsch** - [README-de.md](README-de.md)

Switch languages in the app using the 🌐 button at the top.

## 🐛 Troubleshooting

- **Progress disappeared?** → Your browser cache was cleared (localStorage)
- **Styling looks broken?** → Clear your browser cache (Ctrl+Shift+Del)
- **Nothing works?** → Make sure JavaScript is enabled
- **A cost does not match the game?** → The in-game build screen wins; please open an issue

---

**Made with ❤️ for Task Force operators on Lamang**
