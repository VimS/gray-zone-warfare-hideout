# 🎮 Gray Zone Warfare - Hideout Checkliste

Eine interaktive Checkliste für die Materialien, die du zum Ausbau deines Hideouts in **Gray Zone Warfare 0.5 „Rogue Ops"** brauchst.

**Sprachen:** [English](README.md) | [Deutsch](README-de.md)

**Live:** https://vims.github.io/gray-zone-warfare-hideout/

## ✨ Features

- 🧱 **52 Teile, 28 Materialien** - der komplette Stufe-1-Ausbau als eine Einkaufsliste
- ➕ **Zähler** - festhalten, wie viel du von jedem Material schon hast
- ✅ **12 Stationen** - abhaken, was über alle drei Räume hinweg steht
- 🟢 **Live-Abgleich** - ein Material an der Station wird grün, sobald du genug davon hast
- 📊 **Fortschrittsbalken** - gesammelte Teile und gebaute Stationen auf einen Blick
- 🧭 **Baureihenfolge** - Voraussetzungen stehen dort, wo eine Station eine andere braucht
- 🗺️ **Fundorte** - woher die Materialien kommen, mit Angabe der Verlässlichkeit
- 💾 **Auto-Speicher** - Fortschritt wird lokal im Browser gespeichert
- 🌐 **Zweisprachig** - Deutsch & Englisch Unterstützung
- 🌙 **Dark Mode** - komfortables dunkles Theme
- 📱 **Responsive** - funktioniert auf Desktop, Tablet & Mobile
- ⚡ **Offline** - funktioniert ohne Internetverbindung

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

## 📐 Wie belastbar sind die Zahlen?

Die Stufe-1-Kosten stimmen über vier unabhängige Community-Guides hinweg überein. Sie stammen **nicht** aus offiziellen Patch Notes - prüf sie im Zweifel an der Baumaske im Spiel nach, besonders nach einem Hotfix.

Stufe 2 und 3 sind öffentlich kaum dokumentiert. Nur sechs Rezepte sind durch eine Quelle belegt, der Rest steht in jedem geprüften Wiki leer. Diese Lücken sind als Lücken ausgewiesen und nicht geraten.

Die Quellen stehen unten auf der Seite. Stand: Update 0.5 Rogue Ops (22. Oktober 2026), Hotfix 0.5.0.2.

## 💾 Datenspeicherung

Die Checkliste speichert deine Fortschritte automatisch im **Browser-Speicher (localStorage)**:
- Geräte-spezifisch (nicht synchronisiert zwischen Geräten)
- Persönlich (nur du kannst deine Daten sehen)
- Dauerhaft (bis du deinen Browser-Cache löschst)

**Daten exportieren:** Kopiere aus der Browser-Konsole:
```javascript
localStorage.getItem('gzw-hideout-data')
```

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
