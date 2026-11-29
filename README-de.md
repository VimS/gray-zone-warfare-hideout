# 🎮 Gray Zone Warfare - Hideout Checkliste

Eine interaktive Checkliste für die Materialien, die du zum Ausbau deines Hideouts in **Gray Zone Warfare 0.5 „Rogue Ops"** brauchst.

**Sprachen:** [English](README.md) | [Deutsch](README-de.md)

**Live:** https://vims.github.io/gray-zone-warfare-hideout/

## ✨ Features

- 🎯 **Einkaufsliste, die deinem Fortschritt folgt** - „Noch offen" zeigt nur, was die *nicht* abgehakten Stufen brauchen; die Liste schrumpft beim Bauen
- 🧱 **Sechs Ansichten** - noch offen, nur seltene, Stufe 1, Stufe 2, Stufe 3 oder Komplettausbau (331 Teile, 46 Materialien, 340.000 $)
- 🗂️ **Nach Materialart gruppiert** - Bau, Mechanik, Chemie, Elektronik, Werkzeug, seltene Teile je Gruppe oben
- 💎 **Seltene Teile bringen ihr Detail mit** - ein Klick auf die Karte klappt auf, welche Ausbaustufen sie verbrauchen und wo sie spawnen, an Ort und Stelle
- 🔗 **Alles untereinander verlinkt** - ein Material an einer Station oder in einem Rezept springt zu seinem Eintrag in der Einkaufsliste, bei Bedarf mit Ansichtswechsel
- ➕ **Zähler** - festhalten, wie viel du von jedem Material schon hast
- ✅ **15 Stationen, 36 Ausbaustufen** - jede Stufe einzeln abhakbar, mit Fortschritt je Station
- 🧪 **22 Craft-Rezepte** - jede Zutat direkt am Rezept abhaken; das Rezept meldet sich von selbst als bereit, sobald alle Zutaten stehen
- 🧫 **44 Zutaten mit Herkunft** - jede Rezeptzutat mit Quelle, der Stand ist mit den Rezepten geteilt
- ♻️ **13 Disassembly-Rezepte** - welche Militärelektronik welche Bauteile liefert, **und wo jedes Gerät zu finden ist**
- 🧭 **Sprungnavigation** - mitlaufende Marken, die zeigen wo du gerade bist
- 🟢 **Live-Abgleich** - ein Material an der Stufe wird grün, sobald du genug davon hast
- 🔬 **23 Spezialteile** - die seltenen Sachen, an denen Stufe 2 und 3 hängen (Oszilloskop, Laserröhre, CNC-Bohrer, Kühlschmiermittel und der Rest), mit Gesamtbedarf über alle Stufen und der Station, die sie frisst
- 🗺️ **9 Loot-Routen** - nach Orten sortiert statt nach Gegenständen, damit du siehst, was ein Abstecher einbringt
- 📊 **Fortschrittsbalken** - gesammelte Teile, gebaute Stationen und gefundene Spezialteile auf einen Blick
- 🧭 **Baureihenfolge** - Voraussetzungen stehen dort, wo eine Station eine andere braucht
- 🚩 **Ehrliche Lücken** - Teile, zu denen niemand einen Fundort gemeldet hat, stehen als unbekannt da statt geraten
- 💾 **Auto-Speicher** - Fortschritt wird lokal im Browser gespeichert
- 🌐 **Zweisprachig** - Deutsch & Englisch Unterstützung
- 🌙 **Dark Mode als Standard** - helles Theme einen Klick entfernt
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

### Laboratory (8 Stationen)
Heat Source • Extraction Vessel • Reaction Vessel • Filtration • Glassware • Analysis • Storage Equipment • Ventilation System

### Electronics Workshop (6 Stationen)
Hardware • Software • Micro Electronics • Machine Tools • RF Sensors • Storage Equipment

Nicht jede Station hat drei Stufen. Extraction Vessel, Filtration, Glassware, Analysis, Software, Machine Tools und RF Sensors enden bei 2, Ventilation System springt von 1 direkt auf 3. Macht zusammen 36 Stufen, neun davon kosten zusätzlich Geld - 340.000 $ für den Komplettausbau.

Rezepte werden weder gekauft noch gefunden: Sie schalten sich automatisch frei, sobald ein Raum genug Kapazitätspunkte liefert, und die kommen aus den Stufen, die du gebaut hast.

## 🔬 Wo sich die seltenen Teile ballen

Zwei Orte decken den Großteil der Spezialteile ab:

- **Northern Reach, Supply Yard** - Oscilloscope, HEPA Filter, CNC Drill Bits, Tooling Coolant, Stainless Steel Sheet, Fine Metal Mesh
- **Tiger Bay, Labor im UNLRA HQ** - Laser Tube, Complex Glass Electrode, Microscope, Mechanical Pipette, Crystal Prism, alles aus einem codegesicherten Raum

Die Infirmary in Fort Narith ist der Ausweichort für die Laborsachen, wenn das UNLRA-Labor schon leergeräumt ist. Der Rest steht auf der Seite.

Bei den **Zutaten der Hacking-Tools** läuft die Kette andersherum: Keine davon ist Loot, alle fallen beim Zerlegen eines bestimmten Geräts an. Am ergiebigsten sind das UNLRA Field Terminal auf dem Hüttentisch am Blue Lagoon, die Counter IED/Jammer Unit im Containergebäude in Northern Reach (ca. 171,152, unter dem Tarnnetz) und der IMSI Catcher in der Kantine südlich der Schießstände von Hunter's Paradise.

Die **Chemie- und Medizin-Zutaten** haben überhaupt keine brauchbaren Fundortdaten - acht stehen als blankes „loose loot" ohne Ort, achtzehn haben gar nichts, und kein Händler verkauft sie. Die Seite sagt das so, statt Orte zu erfinden: einfach mitnehmen, was kommt.

## 📐 Wie belastbar sind die Zahlen?

Alles hier stammt aus Community-Quellen, **nicht** aus offiziellen Patch Notes - prüf es im Zweifel an der Baumaske im Spiel nach. Drei Stufen von Verlässlichkeit:

**Baukosten - gegengeprüft.** Die Summe der Einzelkosten über alle 36 Stufen ergibt exakt die Gesamtwerte, die gzwhideout.com unabhängig davon ausweist: 92 Steel, 27 Mechanical Parts, 23 Plumbing Parts, 11 Construction Material, 11 Glass und 340.000 $. Zwei unabhängige Rechenwege auf demselben Ergebnis - besser wird es bei Community-Daten selten.

**Rezepte - teilweise strittig.** Bei den Produktionszeiten der Morphin-Kette widersprechen sich die Quellen, deshalb stehen dort Spannen statt einer Zahl. Gray Heroin, Pure White Heroin und USP Morphine Sulfate tauchen nur auf einer von vier geprüften Seiten auf und sind als Einzelquelle markiert.

**Fundorte - reine Spielermeldungen.** Keiner davon ist ein garantierter Spawn; die Beute hängt an gemeinsamen Container-Pools, dieselbe Kiste kann beim nächsten Mal etwas ganz anderes enthalten. Bei **Zinc Electrode, Server CPU und Vapor Lamp** hat bisher niemand einen Fundort gemeldet; sie stehen als unbekannt da statt mit einer Vermutung gefüllt.

Die Quellen stehen unten auf der Seite. Stand: 0.5.1.1, geprüft im November 2026.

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
