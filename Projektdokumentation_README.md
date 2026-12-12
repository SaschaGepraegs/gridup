# NOODLE – dein Studi-Campus

**Projektdokumentation des Quellcodes**  
DHBW Heidenheim · Wirtschaftsinformatik · Webprogrammierung  
Stand: 12. Dezember 2026

## 1. Projektbeschreibung

NOODLE ist ein responsiver Frontend-Prototyp für den digitalen Studienalltag. Die Idee entstand aus unseren eigenen Erfahrungen zu Studienbeginn: Stundenpläne, Abgaben, Noten und Lernmaterialien sollen an einer zentralen Stelle übersichtlich zugänglich sein. Studierende sind die Nutzenden; Hochschulen sind die potenziellen Kunden der vorgestellten Lizenzmodelle.

Ziel des Studienprojekts ist es, eine verständliche, einheitliche und möglichst barrierearme Benutzeroberfläche ausschließlich mit HTML und CSS umzusetzen. Die Webseite verwendet Beispieldaten und ist kein produktives Hochschulportal.

### Aufgabenverteilung

Die bisherige Projektdokumentation nennt folgende Seitenverantwortlichkeiten:

| Teammitglied | Seiten |
| --- | --- |
| Julia Zwickel | Dashboard, Impressum |
| Laura Wiese | Noten, Module | 
| Noemi Weß | Stundenplan, Klausuren |
| Sascha Geprägs | Dokumente |
| Tara Brandl | Krankmeldung, Abgaben, NOODLE für Hochschulen |

Die ursprünglich geplante Login-Seite ist nicht Bestandteil der finalen Version.

## 2. Aufbau der Webseite

| Datei | Inhalt und Funktion |
| --- | --- |
| `index.html` | Dashboard mit Studienfortschritt, nächster Vorlesung, Notenschnitt, Abgaben, Klausuren und Modulen. |
| `pages/stundenplan.html` | Wochenplan mit acht interaktiven Informationsdialogen zu Lehrveranstaltungen. |
| `pages/abgaben.html` | Offizielle Abgaben, Einreichungsformular, persönliche Aufgaben mit Statuswechsel und Formular zum Ergänzen von Aufgaben. |
| `pages/noten.html` | Notenschnitt, bestandene Module, ECTS, Notentabelle und Demo-Formular zur Noteneingabe. |
| `pages/module.html` | Modulübersicht, gegliedert nach drei Studienjahren mit aufklappbaren Bereichen. |
| `pages/klausuren.html` | Klausurtermine und beispielhafter Lern- bzw. Vorbereitungsstand. |
| `pages/dokumente.html` | Dokumentenübersicht nach Kursen und Unterordnern mit Beispieldateien, Suchfeld und Filtern als Demo. |
| `pages/krankmeldung.html` | Krankmeldeformular, Ablaufbeschreibung, bedingter Klausurhinweis, bisherige Krankmeldungen und FAQ. |
| `pages/tarife.html` | Lizenzmodelle Standard, Plus und Premium, Leistungsvergleich, Vorteile, Preisgestaltung, FAQ und Demo-Lizenzanfrage. |
| `pages/impressum.html` | Teamvorstellung, Projektidee, Mission, Kontakt und Hinweis zum Studienprojekt. |

### Ordnerstruktur

```text
NOODLE/ (Projektordner im ZIP: gridup/)
├── index.html
├── Projektdokumentation_README.md
├── css/
│   └── style.css
├── img/
│   ├── img_JZ.jpeg
│   ├── img_LW.jpeg
│   ├── img_NW.jpeg
│   ├── img_SG.jpeg
│   ├── img_TB.jpeg
│   ├── noodle_icon.png
│   ├── noodle_logo_mit_icon.png
│   └── noodle_schriftzug.png
├── pages/
│   ├── stundenplan.html
│   ├── abgaben.html
│   ├── noten.html
│   ├── module.html
│   ├── klausuren.html
│   ├── dokumente.html
│   ├── krankmeldung.html
│   ├── tarife.html
│   └── impressum.html
└── .github/
    └── workflows/
        ├── main.yml
        └── static.yml
```

Der interne `.git`-Verwaltungsordner ist hier nicht dargestellt. `static.yml` enthält die Konfiguration für das Deployment über GitHub Pages; aus dem Vorhandensein der Workflow-Dateien folgt kein Nachweis eines erfolgreichen Deployments oder einer automatisierten WCAG-Prüfung.

## 3. Technische Grundlagen und Entscheidungen

### 3.1 HTML – Struktur und Semantik

HTML beschreibt Inhalt und Struktur der Webseite. Neben allgemeinen Containern (`div`) verwenden wir semantische Elemente, damit Browser und assistive Technologien die Funktion der Seitenbereiche besser erkennen können.

| Element | Verwendung im Projekt |
| --- | --- |
| `aside`, `nav` | Seitenspalte und Hauptnavigation |
| `header`, `main`, `footer` | Kopfbereich, Hauptinhalt und Fußbereich |
| `section`, `article` | Thematische Bereiche und eigenständige Inhaltskarten |
| `table`, `th`, `td` | Tabellarische Daten, z. B. Noten und Abgaben |
| `form`, `label`, `input`, `select`, `textarea` | Eingabeformulare und Beschriftungen |
| `fieldset`, `legend` | Zusammengehörige Eingabefelder, z. B. bei der Krankmeldung |
| `details`, `summary`, `dialog` | Native interaktive Bereiche |

Die Hauptnavigation besteht aus relativen Links (`a href`). Die aktuell ausgewählte Seite wird optisch über die Klasse `active` und semantisch über `aria-current="page"` gekennzeichnet. Die gemeinsame Grundstruktur wird in den HTML-Dateien wiederholt, da keine Templates oder Skripte eingesetzt werden. Änderungen an der Navigation müssen deshalb auf allen Seiten nachvollzogen werden.

### 3.2 CSS – zentrale Gestaltung

Alle zehn HTML-Dateien verwenden dieselbe externe CSS-Datei. Dadurch werden Inhalt und Gestaltung getrennt und gemeinsame Designänderungen können zentral vorgenommen werden.

Einbindung in `index.html`:

```html
<link rel="stylesheet" href="css/style.css">
```

Einbindung in den HTML-Dateien unter `pages/`:

```html
<link rel="stylesheet" href="../css/style.css">
```

Wichtige Entscheidungen:

| Technik | Zweck und Begründung |
| --- | --- |
| CSS-Variablen (`:root`, `var()`) | Wiederverwendbare Farben, Fokusfarben, Rahmen und Rundungen; erleichtern einheitliche Anpassungen. |
| Flexbox | Anordnung von Seitenspalte, Hauptinhalt, Navigation und Bedienelementen. |
| CSS Grid | Flexible Kartenraster, Formulare und mobile Navigation. |
| Media Queries (`@media`) | Anpassung des Layouts an verschiedene Bildschirmbreiten. |
| Wiederverwendbare Klassen (`.card`, `.btn`, `.pill`) | Einheitliches Erscheinungsbild ohne wiederholte Gestaltung in den HTML-Dateien. |
| Pseudoklassen und Selektoren | Zustandsabhängige Gestaltung ohne JavaScript, z. B. `:checked`, `:target`, `:has()` und `:focus-visible`. |

Das Design verwendet Dunkelblau für zentrale Übersichten und wichtige Bedienelemente, helle neutrale Flächen für Inhalte und Pastellfarben als gezielte Akzente. Statusangaben werden zusätzlich durch Text gekennzeichnet. Lokale Bilder, CSS-basierte Symbole und Systemschriften vermeiden zusätzliche Abhängigkeiten für die Darstellung.

### 3.3 Responsive Design und Dark Mode

Am Desktop stehen die Seitenspalte und der Hauptinhalt nebeneinander. Bei schmaleren Bildschirmbreiten werden Karten und Formulare neu angeordnet. Ab einer maximalen Breite von 760 CSS-Pixeln steht die Navigation oberhalb des Inhalts und verwendet ein flexibles Grid mit Zeilenumbruch. Breite Datentabellen können innerhalb ihres Containers horizontal gescrollt werden, ohne die gesamte Seite zu verbreitern.

Der Light-/Dark-Mode-Wechsel erfolgt über eine Checkbox (`#theme-toggle`). Der Geschwisterselektor `~` ermöglicht es, den Zustand der Checkbox auf den nachfolgenden `.app`-Container zu übertragen. Im Dark Mode werden unter anderem die CSS-Variablen für Text, Hintergrund, Rahmen und Fokus überschrieben.

Der Wechsel benötigt kein JavaScript. Eine dauerhafte, seitenübergreifende Speicherung der Theme-Auswahl ist nicht implementiert.

## 4. Technische Besonderheiten im Quellcode

### 4.1 Aufklappbare Bereiche

**Dateien:** `dokumente.html`, `module.html`, `abgaben.html`, `krankmeldung.html`, `tarife.html`.

`details` und `summary` bilden native aufklappbare Bereiche. Der Browser übernimmt das Öffnen und Schließen einschließlich der grundlegenden Tastaturbedienung. So lassen sich beispielsweise Kurse und Unterordner auf der Dokumentenseite platzsparend darstellen.

### 4.2 Modale Informationsfenster im Stundenplan

**Datei:** `pages/stundenplan.html` · CSS: Abschnitte 09 und 26 sowie Theme-Regeln.

Ein Button mit `commandfor="info-wi-mo"` und `command="show-modal"` öffnet den zugehörigen nativen `<dialog id="info-wi-mo">`. `aria-labelledby` verknüpft den Dialog mit seiner Überschrift. Der Schließen-Button verwendet `command="close"` und erhält über `autofocus` den anfänglichen Fokus.

Der modale Dialog verhindert, dass hinter dem geöffneten Fenster liegende Seitenbereiche normal bedient werden. Er kann auch per Escape geschlossen werden. Damit wird ein möglicher verdeckter Tastaturfokus gegenüber der früheren Popover-Lösung vermieden. Für `command` und `commandfor` ist ein aktueller, unterstützender Browser erforderlich.

### 4.3 Statuswechsel bei persönlichen Aufgaben

**Datei:** `pages/abgaben.html` · CSS: Abschnitte 10.4 und 10.5.

Eine Checkbox wird über `id` und `for` mit ihrem Label verbunden. Die beiden Statusangaben „Offen“ und „Erledigt“ stehen im HTML. CSS bestimmt abhängig vom Checkboxzustand, welcher Text sichtbar ist:

```css
.persoenliche-aufgabe .status-erledigt,
.persoenliche-aufgabe input:checked ~ .aufgaben-status .status-offen {
    display: none;
}

.persoenliche-aufgabe input:checked ~ .aufgaben-status .status-erledigt {
    display: inline;
}

.persoenliche-tabelle tr:has(input:checked) td:first-child {
    text-decoration: line-through;
}
```

`:checked` erkennt die aktivierte Checkbox. `~` wählt das nachfolgende Statuslabel aus. `:has(input:checked)` erkennt eine Tabellenzeile mit aktivierter Checkbox und streicht deren erste Zelle durch. Der Aufgabenname bleibt durch die Klasse `sr-only` zusätzlich als Bestandteil der zugänglichen Beschriftung erhalten. Die doppelte sichtbare Beschriftung wurde entfernt; der Status bleibt anklickbar. Änderungen werden nicht dauerhaft gespeichert.

### 4.4 Formularprüfung und Demo-Hinweise

**Dateien:** `abgaben.html`, `noten.html`, `krankmeldung.html`, `tarife.html` · CSS: Abschnitte 15 und 26.

Die Formulare verwenden native HTML-Eingabetypen, Beschriftungen und `required` für Pflichtfelder. Beim Absenden prüft der Browser die dafür vorgesehenen Eingaben. Eine serverseitige oder fachliche Validierung (z. B. ob ein Krankheitszeitraum plausibel ist) findet nicht statt.

Beispiel aus der Krankmeldung (gekürzter Auszug):

```html
<form action="#krank-hinweis" method="get" class="demo-form krank-form">
  <!-- Eingabefelder und Absende-Button -->
</form>
<p class="demo-hinweis" id="krank-hinweis" role="status" tabindex="-1">
  Das Formular wurde geprüft. Es wurde keine Krankmeldung eingereicht und kein Nachweis hochgeladen.
</p>
```

Das Formularziel verweist auf die ID des Hinweises. Nach dem Absenden kann CSS den passenden Hinweis über `:target` einblenden:

```css
.demo-hinweis,
.tarif-anfrage-hinweis {
    display: none;
}

.demo-hinweis:target,
.tarif-anfrage-hinweis:target {
    display: block;
    margin-top: 16px;
    padding: 12px;
    background: #ddf6ef;
    border-radius: 9px;
}
```

`role="status"` kennzeichnet die Meldung für assistive Technologien. `tabindex="-1"` ermöglicht eine gezielte Fokussierung, ohne den Hinweis in die normale Tab-Reihenfolge aufzunehmen. Die tatsächliche Screenreader-Ausgabe ist noch gesondert zu prüfen. Der Hinweis ist keine Bestätigung einer realen Übermittlung.

### 4.5 Bedingter Hinweis bei Krankmeldungen

**Datei:** `pages/krankmeldung.html` · CSS: Abschnitt 13.

Die beiden Radiobuttons zur Frage „Ist eine Klausur betroffen?“ besitzen denselben Namen und erlauben dadurch nur eine Auswahl. Über `#krank-ja:checked ~ .krank-klausurhinweis` wird der ergänzende Hinweis zu den Prüfungsregelungen eingeblendet. Die Auswahl der Veranstaltungen erfolgt über Checkboxen; eine automatische Verknüpfung der Option „Alle Veranstaltungen“ mit den einzelnen Checkboxen ist nicht implementiert.

## 5. Barrierefreiheit nach WCAG 2.2 (Level A und AA)

Bei der Entwicklung wurde [WCAG 2.2](https://www.w3.org/TR/WCAG22/) als Zielstandard berücksichtigt. Folgende Maßnahmen sind im Quellcode umgesetzt:

| Bereich | Technische Maßnahme | Relevante Kriterien |
| --- | --- | --- |
| Struktur und Orientierung | Semantische Elemente, Alternativtexte, Seitentitel, `lang="de"`, Sprunglink, aktive Navigation | 1.1.1, 1.3.1, 2.4.1, 2.4.2, 3.1.1, 3.2.3 |
| Beschriftung und Eingabezweck | Verknüpfte Labels, ARIA-Beschreibungen, `sr-only`, `autocomplete` für Hochschule, Name und E-Mail | 1.3.5, 2.5.3, 3.3.2, 4.1.2 |
| Kontraste | Abgestimmte Textfarben und kontrastreichere Rahmen für Eingabefelder im Light und Dark Mode | 1.4.3, 1.4.11 |
| Tastaturbedienung | Sichtbarer Fokus, native Dialoge, fokussierbare Tabellencontainer | 2.1.1, 2.4.7, 2.4.11 |
| Bedienflächen | Unter anderem 24 × 24 CSS-Pixel große Checkboxen bei persönlichen Aufgaben | 2.5.8 |
| Responsive Darstellung | Umbruch der mobilen Navigation, flexible Raster und Textumbrüche | 1.4.10, 1.4.12 |
| Statusmeldungen | `role="status"`, fokussierbare Demo-Hinweise | 4.1.3 |

Die Zuordnung beschreibt umgesetzte Maßnahmen, nicht den abschließenden Nachweis der jeweiligen Erfolgskriterien. Eine vollständige Konformität mit WCAG 2.2 AA ist noch nicht bestätigt.

## 6. Dokumentation und Lesbarkeit des Quellcodes

Die HTML-Dateien besitzen Kommentare zur Orientierung und zur Erklärung ausgewählter technischer Besonderheiten. Insbesondere `abgaben.html`, `krankmeldung.html` und `tarife.html` verwenden eine hierarchische Kommentierung mit Klassenbereichen, Hauptbereichen (`# ... #`), Unterbereichen (`## ... ##`) und Erklärungen zu einzelnen Tags.

Die `css/style.css` enthält ein Inhaltsverzeichnis, eine Zuordnung zu den einzelnen Seiten sowie 26 nummerierte Hauptabschnitte mit Unterüberschriften.

| Abschnitte | Gültigkeit und Inhalt |
| --- | --- |
| 01–06 | Allgemeine Grundlagen, Navigation, Layout und responsive Regeln |
| 07–14 | Dashboard, Stundenplan, Abgaben, Noten, Klausuren, Krankmeldung, Tarife |
| 15 | Theme-Umschalter, Dark Mode, Tarifkosten, FAQ und Demo-Hinweise |
| 16–21 | Lizenzvergleich, Impressum, Module, Dokumente, Einreichung von Aufgaben, Noten |
| 22–26 | Barrierefreiheit, Light Mode, Dark Mode und Layout-Ergänzungen |

Die Kennzeichnungen `ALLGEMEIN`, `GEMEINSAM`, Seitenname, `LIGHT MODE`, `DARK MODE`, `WCAG` und `RESERVE` erleichtern die Zuordnung. Mit `Strg + F` lassen sich Abschnittsnummern und Seitennamen direkt finden.

Die Reihenfolge der CSS-Regeln wurde bei der Formatierung bewusst beibehalten, damit sich durch die CSS-Kaskade keine unbeabsichtigten Designänderungen ergeben. Theme- und WCAG-Ergänzungen stehen deshalb teilweise in späteren Abschnitten. Als `RESERVE` gekennzeichnete ältere Bausteine wurden nicht gelöscht.

## 7. Starten und Testen der Webseite

### 7.1 Lokal starten

1. ZIP-Datei vollständig entpacken und die Ordnerstruktur beibehalten.
2. Den Projektordner (`gridup`) in Visual Studio Code öffnen.
3. `index.html` in einem aktuellen Browser öffnen. Alternativ die VS-Code-Erweiterung Live Server verwenden und `index.html` über „Open with Live Server“ starten.
4. Über die Navigation die übrigen Seiten öffnen.
5. Änderungen am Quellcode speichern und die Browseransicht neu laden.

Für die Webseite sind keine Frameworks, Paketinstallation, JavaScript-Dateien oder Backend-Dienste erforderlich. Ein lokaler Webserver ist für die abschließende Prüfung der Formularnavigation empfehlenswert.

### 7.2 Prüfstand

Bei der Aktualisierung dieser README wurde der finale Quellcode erneut statisch geprüft:

- Alle zehn HTML-Dateien laden das zentrale Stylesheet, enthalten genau eine Hauptüberschrift, eine deutsche Sprachangabe und einen Sprunglink. Alle Bild-Tags besitzen ein `alt`-Attribut.
- 237 lokale Verweise in `href`, `src` und `action` wurden auf vorhandene Dateien bzw. Fragmentziele geprüft. Es wurden keine fehlenden Ziele gefunden. Das ersetzt keine tatsächliche Browsernavigation.
- Die geprüften `aria-describedby`-, `aria-labelledby`-, `for`- und `commandfor`-Verweise besitzen passende IDs; innerhalb der Seiten wurden keine doppelten IDs gefunden.
- Keine der zehn HTML-Dateien enthält einen `script`-Tag.

Aus der vorangegangenen WCAG-Optimierung sind Browser-Teilprüfungen für Light und Dark Mode, Bildschirmbreiten von 320, 640, 1280 und 1920 Pixeln, Textabstände, acht Stundenplan-Dialoge und fünf Demo-Hinweise dokumentiert. Die mobile Navigation wurde anschließend zusätzlich manuell bestätigt. Diese Browserprüfungen wurden bei der reinen README-Aktualisierung nicht erneut ausgeführt.

## 8. Grenzen des Prototyps

NOODLE demonstriert die Benutzeroberfläche und ausgewählte Interaktionen. Es gibt keine echte Anmeldung, keine Datenbank, keine serverseitige Verarbeitung und keine dauerhafte Speicherung von Aufgaben, Noten oder Krankmeldungen. Studienkennzahlen, Termine, Statuswerte und Lernfortschritte sind Beispieldaten und werden nicht dynamisch berechnet. Suche und Filter sind Demo-Funktionen; die Dokumentenübersicht enthält keine echten Download-Dateien. Lizenzmodelle sind ein Produktkonzept und keine bereits angebotene Softwareleistung.