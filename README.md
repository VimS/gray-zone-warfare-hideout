# 🎮 Gray Zone Warfare - Hideout Checklist

An interactive checklist for the materials you need to build out your Hideout in **Gray Zone Warfare 0.5 "Rogue Ops"**.

**Languages:** [English](README.md) | [Deutsch](README-de.md)

**Live:** https://vims.github.io/gray-zone-warfare-hideout/

## ✨ Features

- 🎯 **Shopping list that follows your progress** - "Still open" lists only what the levels you have *not* ticked still need, so the list shrinks as you build
- 🧱 **Six views** - still open, rare only, level 1, level 2, level 3, or the full build-out (331 parts, 46 materials, $340,000)
- 🗂️ **Grouped by material type** - structural, mechanical, chemical, electronic, tools, with rare parts sorted to the top of each group
- 💎 **Rare parts carry their own detail** - one click on a card unfolds which station levels consume it and where it spawns, in place, without leaving the list
- 🔗 **Everything cross-linked** - a material on a station or in a recipe jumps to its entry in the shopping list, switching the view if needed
- ➕ **Counters** - track how many of each material you already have
- ✅ **15 stations, 36 upgrade levels** - every level individually tickable, with per-station progress
- 🧪 **22 crafting recipes** - tick each ingredient right on the recipe; a recipe marks itself ready once all of its inputs are ticked
- 🧫 **44 ingredients with sources** - every recipe input, each saying where it comes from, sharing its state with the recipes that use it
- ♻️ **13 disassembly recipes** - which military electronics yield which components, **and where to find each device**
- 🧭 **Page navigation** - sticky jump links that follow where you are
- 🟢 **Live coverage** - a level's material turns green once you have enough of it
- 🔬 **23 special parts** - the rare items levels 2 and 3 hinge on (Oscilloscope, Laser Tube, CNC Drill Bits, Tooling Coolant and the rest), with the total need across all levels and which station eats them
- 🗺️ **9 loot routes** - sorted by location rather than by item, so you can see what a detour is worth
- 📊 **Progress bar** - parts collected, stations built and special parts found at a glance
- 🧭 **Build order** - prerequisites are called out where one station needs another
- 🚩 **Honest gaps** - items nobody has reported a location for are marked as such instead of guessed at
- 💾 **Auto-save** - progress is kept locally in your browser
- 🌐 **Bilingual** - switch between English and German
- 🌙 **Dark by default** - with a light theme a click away
- 📱 **Responsive** - works on desktop, tablet & mobile
- ⚡ **Offline** - genuinely self-contained: fonts are in the repo, nothing is fetched from anywhere
- 🔒 **No cookies, no tracking** - no analytics, no third-party requests, nothing leaves your device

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

### Laboratory (8 stations)
Heat Source • Extraction Vessel • Reaction Vessel • Filtration • Glassware • Analysis • Storage Equipment • Ventilation System

### Electronics Workshop (6 stations)
Hardware • Software • Micro Electronics • Machine Tools • RF Sensors • Storage Equipment

Not every station has three levels. Extraction Vessel, Filtration, Glassware, Analysis, Software, Machine Tools and RF Sensors stop at 2, and Ventilation System jumps straight from 1 to 3. That makes 36 levels in total, nine of which cost cash on top of materials - $340,000 for the complete build-out.

Recipes are not bought or found: they unlock automatically once a room supplies enough capability points, and those points come from the station levels you have built.

## 🔬 Where the Rare Parts Cluster

Two locations cover most of the special parts:

- **Northern Reach, Supply Yard** - Oscilloscope, HEPA Filter, CNC Drill Bits, Tooling Coolant, Stainless Steel Sheet, Fine Metal Mesh
- **Tiger Bay, UNLRA HQ laboratory** - Laser Tube, Complex Glass Electrode, Microscope, Mechanical Pipette, Crystal Prism, all from one code-locked room

Fort Narith's infirmary is the fallback for the lab items when the UNLRA lab is already stripped. The page lists the rest.

For the **hacking tool ingredients** the chain runs the other way: none of them is loot, they all come out of disassembling a specific device. The most productive are the UNLRA Field Terminal on the shack table at Blue Lagoon, the Counter IED/Jammer Unit in the container building at Northern Reach (around 171,152, under the camouflage netting) and the IMSI Catcher in the cafeteria south of the Hunter's Paradise shooting ranges.

The **chemical and medical inputs** have no usable location data at all - eight are listed as plain "loose loot" with no place, eighteen have nothing, and no vendor sells any of them. The page says so rather than inventing spots: pick them up as you go.

## 📐 How Accurate Is This?

Everything here comes from community sources, **not** from official patch notes, so check it against the in-game build screen if in doubt. The three tiers of confidence:

**Build costs - cross-checked.** Summing the per-level costs of all 36 levels reproduces exactly the aggregate totals gzwhideout.com publishes independently: 92 Steel, 27 Mechanical Parts, 23 Plumbing Parts, 11 Construction Material, 11 Glass and $340,000. Two independent derivations landing on the same numbers is about as good as community data gets.

**Recipes - partly contested.** Sources disagree on the morphine chain's production times, so ranges are shown rather than a single figure. Gray Heroin, Pure White Heroin and USP Morphine Sulfate appear on only one of the four sites checked and carry a "single source" marker.

**Locations - player reports only.** None is a guaranteed spawn; loot draws from shared container pools, so the same crate can hold something entirely different next time. For **Zinc Electrode, Server CPU and Vapor Lamp** nobody has reported a location at all; they are marked as unknown rather than filled with a guess.

Sources are listed at the bottom of the page. State: 0.5.1.1, checked in November 2026.

## 💾 Data Storage

The checklist automatically saves your progress in **browser storage (localStorage)**:
- Device-specific (not synced between devices)
- Personal (only you can see your data)
- Persistent (until you clear your browser cache)

**Export your data:** Copy from the browser console:
```javascript
localStorage.getItem('gzw-hideout-data')
```

## 🔒 Privacy

The page sets **no cookies**, runs no analytics, and makes no requests to third parties. There is nothing to consent to and no banner to click away.

It stores three keys in your browser's `localStorage` — your progress, your theme and your language — and that is all. Remembering your ticks *is* the point of the page, so this is the strictly necessary kind of storage that needs no consent under GDPR/ePrivacy. The data never leaves your device and is never readable by anyone else.

The three fonts are **self-hosted in `fonts/`** rather than loaded from Google Fonts, so no visitor IP is passed to Google. They are licensed under the SIL Open Font License 1.1; the license texts ship alongside them:

- Saira Condensed - Copyright 2016 The Saira Project Authors (`fonts/OFL-SairaCondensed.txt`)
- Barlow - Copyright 2017 The Barlow Project Authors (`fonts/OFL-Barlow.txt`)
- JetBrains Mono - Copyright 2020 The JetBrains Mono Project Authors (`fonts/OFL-JetBrainsMono.txt`)

The only outbound links are the source references in the footer, and those only do anything when you click them. GitHub Pages logs visitor IPs as the host, which is outside this repository's control.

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
