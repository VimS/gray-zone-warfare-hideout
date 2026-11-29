# 🎮 Gray Zone Warfare - Hideout Checkliste

Eine interaktive Checkliste für die Materialien, die du zum Ausbau deines Hideouts in **Gray Zone Warfare 0.5 „Rogue Ops"** brauchst.

**Sprachen:** [English](README.md) | [Deutsch](README-de.md)

**Live:** https://vims.github.io/gray-zone-warfare-hideout/

## ✨ Features

- 🧱 **52 Teile, 28 Materialien** - der komplette Stufe-1-Ausbau als eine Einkaufsliste
- ➕ **Zähler** - festhalten, wie viel du von jedem Material schon hast
- ✅ **12 Stationen** - abhaken, was über alle drei Räume hinweg steht
- 🟢 **Live-Abgleich** - ein Material an der Station wird grün, sobald du genug davon hast
- 🔬 **23 Spezialteile** - die seltenen Sachen, an denen Stufe 2 und 3 hängen (Oszilloskop, Laserröhre, CNC-Bohrer, Kühlschmiermittel und der Rest), mit Gesamtbedarf über alle Stufen und der Station, die sie frisst
- 🗺️ **9 Loot-Routen** - nach Orten sortiert statt nach Gegenständen, damit du siehst, was ein Abstecher einbringt
- 📊 **Fortschrittsbalken** - gesammelte Teile, gebaute Stationen und gefundene Spezialteile auf einen Blick
- 🧭 **Baureihenfolge** - Voraussetzungen stehen dort, wo eine Station eine andere braucht
- 🚩 **Ehrliche Lücken** - Teile, zu denen niemand einen Fundort gemeldet hat, stehen als unbekannt da statt geraten
- 💾 **Auto-Speicher** - Fortschritt wird lokal im Browser gespeichert
- 🌐 **Zweisprachig** - Deutsch & Englisch Unterstützung
- 🌙 **Dark Mode** - komfortables dunkles Theme
- 📱 **Responsive** - funktioniert auf Desktop, Tablet & Mobile
- ⚡ **Offline** - wirklich eigenständig: die Schriften liegen im Repo, es wird nichts nachgeladen
- 🔒 **Keine Cookies, kein Tracking** - kein Analytics, keine Drittanbieter, nichts verlässt dein Gerät

## 🚀 Verwendung

### Online (GitHub Pages)
Öffne die Website direkt im Browser - keine Installation nötig!

**URL:** https://vims.github.io/gray-zone-warfare-hideout/

### Lokal
```bash
# Repository clonen
git clone https://github.com/VimS/gray-zone-warfare-hideout.git
cd gray-zone-warfare-hideout

# Mit Live Server öffnen (VS Code Extension) oder einfach index.html im Browser öffnen
```

## 🏚️ Was das Hideout braucht

Das Hideout schaltet sich bei **Lab Rat 2 + Artisan 2** frei. Schmuggel-Aufträge brauchen **Banshee 3**. Ein vierter Raum ist sichtbar, in 0.5 aber noch gesperrt.

### Utility Room (1 Station)
Generator - liefert den Strom für alles Weitere und gehört deshalb zuerst gebaut.

### Laboratory (6 Stationen)
Heat Source • Extraction Vessel • Reaction Vessel • Filtration • Glassware • Analysis

### Electronics Workshop (5 Stationen)
Hardware • Software • Micro Electronics • Machine Tools • Storage Equipment

Stufe-1-Bauten kosten ausschließlich Material. Geld kommt ab Stufe 3 dazu, grob $30.000 bis $45.000 pro Station.

## 🔬 Wo sich die seltenen Teile ballen

Zwei Orte decken den Großteil der Spezialteile ab:

- **Northern Reach, Supply Yard** - Oscilloscope, HEPA Filter, CNC Drill Bits, Tooling Coolant, Stainless Steel Sheet, Fine Metal Mesh
- **Tiger Bay, Labor im UNLRA HQ** - Laser Tube, Complex Glass Electrode, Microscope, Mechanical Pipette, Crystal Prism, alles aus einem codegesicherten Raum

Die Infirmary in Fort Narith ist der Ausweichort für die Laborsachen, wenn das UNLRA-Labor schon leergeräumt ist. Der Rest steht auf der Seite.

## 📐 Wie belastbar sind die Zahlen?

Alles hier stammt aus Community-Quellen, **nicht** aus offiziellen Patch Notes - prüf es im Zweifel an der Baumaske im Spiel nach.

Die Stufe-1-Kosten stimmen über mehrere unabhängige Guides überein. Die Fundorte sind durchweg Spielermeldungen, keiner davon ist ein garantierter Spawn - die Beute hängt an gemeinsamen Container-Pools, dieselbe Kiste kann beim nächsten Mal etwas ganz anderes enthalten. Bei **Zinc Electrode, Server CPU und Vapor Lamp** hat bisher niemand einen Fundort gemeldet; sie stehen als unbekannt da statt mit einer Vermutung gefüllt.

Drei Stationen (Laboratory Storage, Ventilation System, RF Sensors) haben öffentlich noch kein vollständiges Stufe-1-Rezept, die Einkaufsliste deckt also 12 der 15 Stationen ab.

Die Quellen stehen unten auf der Seite. Stand: 0.5.1.1, Stationsdaten geprüft im November 2026.

## 💾 Datenspeicherung

Die Checkliste speichert deine Fortschritte automatisch im **Browser-Speicher (localStorage)**:
- Geräte-spezifisch (nicht synchronisiert zwischen Geräten)
- Persönlich (nur du kannst deine Daten sehen)
- Dauerhaft (bis du deinen Browser-Cache löschst)

**Daten exportieren:** Kopiere aus der Browser-Konsole:
```javascript
localStorage.getItem('gzw-hideout-data')
```

## 🔒 Datenschutz

Die Seite setzt **keine Cookies**, nutzt kein Analytics und ruft keine Drittanbieter auf. Es gibt nichts einzuwilligen und kein Banner wegzuklicken.

Gespeichert werden drei Schlüssel im `localStorage` des Browsers — dein Fortschritt, dein Theme und deine Sprache, mehr nicht. Das Merken der Häkchen *ist* der Zweck der Seite, damit fällt es unter die unbedingt erforderliche Speicherung nach § 25 Abs. 2 TDDDG und braucht keine Einwilligung. Die Daten verlassen dein Gerät nicht und sind für niemanden sonst lesbar.

Die drei Schriften liegen **lokal in `fonts/`** statt bei Google Fonts, es wird also keine Besucher-IP an Google übertragen. Sie stehen unter der SIL Open Font License 1.1, die Lizenztexte liegen daneben:

- Saira Condensed - Copyright 2016 The Saira Project Authors (`fonts/OFL-SairaCondensed.txt`)
- Barlow - Copyright 2017 The Barlow Project Authors (`fonts/OFL-Barlow.txt`)
- JetBrains Mono - Copyright 2020 The JetBrains Mono Project Authors (`fonts/OFL-JetBrainsMono.txt`)

Nach außen gehen nur die Quellen-Links im Fuß, und die tun erst etwas, wenn man sie anklickt. GitHub Pages protokolliert als Hoster die Besucher-IPs, darauf hat dieses Repository keinen Einfluss.

## 🔧 Entwicklung

Änderungen direkt in `index.html` vornehmen. Die Datei ist selbstständig und benötigt keine Build-Tools.

### Station hinzufügen oder korrigieren
Im `<script>`-Bereich, in dem `ROOMS` definiert ist:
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
Die Schlüssel in `cost` verweisen auf `MAT`. Einkaufsliste und Gesamtzahlen im Fortschrittsbalken werden **aus den Stationen berechnet** - eine korrigierte Kostenangabe genügt also, die Liste kann gar nicht auseinanderlaufen.

### Material hinzufügen
In `MAT` eintragen, mit Kategorie (`struct`, `mech`, `chem`, `elec`, `tool`), danach den Schlüssel in der `cost` einer Station verwenden.

### Übersetzungen hinzufügen
Das `translations`-Objekt bearbeiten, um neue Sprachen hinzuzufügen oder bestehende zu aktualisieren. Material- und Stationsnamen bleiben bewusst englisch - so heißen sie im Spiel.

## 📝 Lizenz

Frei verwendbar - gerne auch modifizieren und teilen!

## 🌐 Sprachen

- 🇬🇧 **English** - [README.md](README.md) (Hauptversion)
- 🇩🇪 **Deutsch** - [README-de.md](README-de.md)

Die Sprache in der App kann über den 🌐 Button oben umgeschaltet werden.

## 🐛 Probleme?

- **Fortschritt weg?** → Dein Browser-Cache wurde geleert (localStorage)
- **Styling fehlerhaft?** → Browser-Cache leeren (Strg+Shift+Entf)
- **Funktioniert nicht?** → JavaScript muss aktiviert sein
- **Eine Kostenangabe passt nicht zum Spiel?** → Die Baumaske im Spiel gewinnt, gerne ein Issue aufmachen

---

**Made with ❤️ für Task-Force-Operator auf Lamang**
