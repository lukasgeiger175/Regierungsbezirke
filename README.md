# Lernwebsite Erdkunde: Deutschlands Nachbarn, Europa und Bayern

Eine Lernwebsite für ein Uni-Seminar mit zwei Themen, die gleich aufgebaut sind.

## Startseite: Deutschlands Nachbarländer und Europa

1. **Infoseite** (`index.html`): Gemeinsamkeiten-Treppe (EU, Euro, Sprache), Klapp-Karten zum Thema Grenze, Himmelsrichtungs-Kompass mit Rhein, interaktive Karte mit Entdecker-Pass (9 Stempel) und sortierbare Vergleichstabelle.
   Mit allen 9 Stempeln wird **„Ganz Europa entdecken“** freigeschaltet: eine echte Europakarte mit allen übrigen Ländern (inkl. Kleinstaaten), einfärbbar nach Teilräumen, EU-Mitgliedern und Euro-Ländern. Die Karte lässt sich zoomen (Strg/⌘ + Mausrad, Doppelklick, Ziehen, auf dem Handy mit zwei Fingern; oben rechts steht die Zoomstufe in Prozent). Kleinstaaten sind von weitem als Kreis markiert und zeigen beim Heranzoomen ihre echten Grenzen. Beim Freischalten läuft ein Glanzstreifen einmal von West nach Ost über die Karte. Jedes Land hat einen Steckbrief mit Flagge, Hauptstadt, Sprache, Währung, Fläche, Einwohnern, Rangplatz in Europa und zwei Fun-Facts. Zusätzlich wird in der Vergleichstabelle der Reiter „Ganz Europa“ (47 Länder) freigeschaltet.
2. **Quizseite** (`quiz-nachbarlaender.html`): 10 Fragen, freigeschaltet mit allen 9 Stempeln, Auswertung in vier Stufen.
3. **Europa-Quiz** (`quiz-europa.html`): 10 zufällige Fragen aus 30 (Hauptstädte, Rekorde, Fun-Facts aus den Steckbriefen), wird zusammen mit „Ganz Europa“ freigeschaltet.

Noch gesperrte Teile sind ausgegraut. Ganz unten im Fußbereich gibt es den kleinen Knopf **„Nachbarländer-Pass sofort freischalten“** für Lehrkräfte (z. B. zum Vorführen); ein zweiter Klick setzt den Pass wieder zurück.

## Zweites Thema: Bayerns Regierungsbezirke

4. **Infoseite** (`bayern.html`): Ebenen-Treppe, Klapp-Karten, Kompass, interaktive Karte mit Entdecker-Pass (7 Stempel), Vergleichstabelle.
5. **Quizseite** (`quiz.html`): 10 Fragen, freigeschaltet mit allen 7 Stempeln, Auswertung in vier Stufen.

Ganz unten auf jeder Infoseite führt ein Knopf zum jeweils anderen Thema.

## Dateien

- `index.html` – Startseite: Nachbarländer und Europa
- `quiz-nachbarlaender.html` – Quiz Nachbarländer
- `quiz-europa.html` – Quiz ganz Europa
- `bayern.html` – Bayerns Regierungsbezirke
- `quiz.html` – Quiz Bayern
- `nachbarlaender.html` – Weiterleitung auf `index.html` (damit alte Links weiter funktionieren)
- `style.css` – gemeinsames Design aller Seiten

## Veröffentlichung

Die Seite wird über GitHub Pages veröffentlicht (Settings → Pages).

## Quellen

- Einwohnerzahlen Bayern: Bayerisches Landesamt für Statistik, Stand 31.12.2025 (gerundet)
- Einwohnerzahlen Nachbarländer: Eurostat, Stand 1.1.2025 (gerundet)
- Grenzlängen: Statistisches Bundesamt
- EU und Euro: Stand 2026 (27 EU-Mitglieder, 21 davon mit dem Euro; Bulgarien seit 1.1.2026)
- Europakarte: Natural Earth (gemeinfrei), vereinfacht; Krim der Ukraine zugeordnet
- Karten Bayern und Nachbarländer sowie Symbole: eigene, vereinfachte Darstellung (direkt als SVG eingebaut, keine Bilddateien nötig)
- Einwohner der übrigen Länder Europas: Eurostat 2025, sonst UN-Schätzung 2025
- Flaggen: Paket „flag-icons“ (MIT-Lizenz), geladen über das jsDelivr-CDN; ohne Internet erscheint stattdessen das Länderkürzel
