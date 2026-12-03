Bei diesem Projekt handelt es sich um unser Website-Projekt.

Aufgabenverteilung der Pages:

Julia:	Dashboard, Impressum
Sascha:	Dokumente, Login (Login fällt raus jetzt)
Noemi:	Stundenplan, Klausuren
Laura:	Noten, Module
Tara:	Krankmeldung, Abgaben, Noodle Hochschulen


++++++++++++++++++++++++++++++++++++++++++

Ordnerstruktur Stand 05.11.2026:



NOODLE/

│

├── index.html

│

├── css/

│   └── style.css

│

├── img/

│   ├── noodle\_logo\_mit\_icon.png

│   └── teamfoto.jpg

│

└── pages/

&#x20;   ├── stundenplan.html

&#x20;   ├── abgaben.html

&#x20;   ├── noten.html

&#x20;   ├── module.html

&#x20;   ├── klausuren.html

&#x20;   ├── dokumente.html

&#x20;   ├── krankmeldung.html

&#x20;   ├── tarife.html

&#x20;   └── impressum.html

++++++++++++++++++++++++++++++++++++++++++



CAMPUSFLOW - ANLEITUNG FUER VISUAL STUDIO CODE



1\. Diesen Ordner in VS Code oeffnen (Datei > Ordner oeffnen).

2\. index.html im Browser oeffnen.

3\. Alle HTML-Dateien sind mit Einrueckungen und unsichtbaren HTML-Kommentaren versehen.

4\. style.css enthaelt formatierte CSS-Regeln und Erklaerkommentare.

5\. HTML-Kommentare: <!-- Text -->; CSS-Kommentare: /\* Text \*/.

&#x20;  Sie werden auf der Website nicht angezeigt, nur im Quellcode.

6\. Farben stehen ganz oben in style.css unter :root.

7\. HTML-Seiten verweisen ueber <link rel="stylesheet" href="style.css"> auf das Design.

8\. Krankmeldung ist nur eine Demo. Keine echten sensiblen Daten eingeben.



Keine JavaScript-Dateien, keine Frameworks.

+++++++++++++++++++++++++++++++++++++++++



CampusFlow – HTML/CSS-Studienprojekt



START: index.html im Browser öffnen.

Alle Dateien im selben Ordner behalten.

Keine Installation und kein Internet erforderlich.



WICHTIG: Alle Namen, Daten, Termine und Noten sind fiktiv.

Das Krankmeldungsformular sendet oder speichert keine Daten.

Bitte nur Testdaten eingeben.



Die vollständige Dokumentation und das ICP stehen in PROJEKTDOKUMENTATION.md.

+++++++++++++++++++++++++++++++++++++++++



\# CampusFlow – Projektdokumentation



\## 1. Ausgangssituation

Wir sind ein fünfköpfiges Team im ersten Semester Wirtschaftsinformatik. In vielen Studienportalen sind Informationen über verschiedene Bereiche verteilt. Unser Entwurf bündelt die wichtigsten Informationen auf einer übersichtlichen Startseite. Die Annahme, dass andere Studierende dieselben Probleme haben, muss durch Interviews überprüft werden.



\## 2. Ziel

Ein verständlicher, responsiver Frontend-Prototyp für Studierende, umgesetzt ausschließlich mit HTML5 und CSS3. Die Navigation soll wenige Klicks benötigen, eine klare Hierarchie haben und auch auf kleinen Bildschirmen funktionieren.



\## 3. Funktionen

\- Dashboard: Schnellzugriff auf alle Bereiche, nächste Vorlesung, nächste Abgaben.

\- Stundenplan: Tabelle mit Wochentagen, Zeiten, Kursen und Räumen.

\- Abgabenkalender: Statische Monatsansicht mit markierten Terminen.

\- Notenübersicht: Beispielnoten, Status und rechnerisch passender einfacher Durchschnitt.

\- Kurse: Kurzbeschreibung, Lehrperson, Raum, Sprechzeit und anklickbare Beispiel-E-Mail.

\- Dokumente: Kurszentrierte Übersicht der Lehrveranstaltungen. Durch Aufklappen eines Kurses werden Unterordner wie Skripte, Übungsblätter, Prüfungsvorbereitung oder Vorlagen sichtbar. Die Unterordner zeigen anschließend die jeweiligen Beispieldateien mit Dateityp, Aktualisierungsdatum und Dateigröße.

\- Krankmeldung: HTML-Formular mit Pflichtfeldern, Datumsauswahl und Demoseite. Keine Übermittlung, Speicherung oder Prüfung.



\## 4. Projektdateien

`index.html` Startseite; `stundenplan.html` Stundenplan; `abgaben.html` Kalender; `noten.html` Noten; `module.html` Kursübersicht; `dokumente.html` kurs- und ordnerbasierte Dokumentenübersicht; `krankmeldung.html` Formular; `bestaetigung.html` lokale Demonstrationsseite; `style.css` gemeinsames Design.



\## 5. Technischer Aufbau

HTML beschreibt den Inhalt: `header` für den Kopfbereich, `nav` für die Navigation, `main` für den Seiteninhalt, `section` für Gruppen, `article` für einzelne Kacheln, `table` für tabellarische Daten und `form` für Eingabefelder. Links (`a href`) verbinden die Seiten. `link rel="stylesheet"` lädt die CSS-Datei.



CSS gestaltet die Elemente. `:root` enthält wiederverwendbare Farben. `.layout` erzeugt das zweispaltige Grundgerüst aus Seitenleiste und Inhalt. `.grid` ist ein Raster mit zwölf Spalten. `.wide`, `.small`, `.half` und `.full` legen fest, wie viel Platz eine Kachel einnimmt. `.card` bestimmt Rundungen, Abstand, Rand und Schatten. `.mint`, `.lilac`, `.cream` und `.pink` färben einzelne Kacheln. `@media` passt die Anordnung an schmalere Bildschirme an. `:hover` verändert die Farbe beim Überfahren mit der Maus.

Für die Dokumentenseite werden native HTML-Elemente `details` und `summary` verwendet. Dadurch lassen sich Kurse, Unterordner und Dokumentinformationen ausschließlich mit HTML und CSS öffnen und schließen. Es werden keine JavaScript-Funktionen, externen Bibliotheken oder Upload-Schnittstellen eingesetzt. Die Kursnamen und Dozenten auf der Dokumentenseite orientieren sich an den Beispieldaten des Stundenplans, darunter Doz. Frey, Doz. Blodig, Doz. Schwenker, Doz. Keppler und Doz. Zwicker.



\## 6. Designbegründung

Das Referenzbild inspiriert die Grundaufteilung: feste Seitenleiste am Desktop, große Begrüßung und abgerundete Kacheln. Pastellfarben gliedern die Inhalte, ohne zu überladen. Türkis greift die Markenfarbe auf; dunkle Schrift sorgt für Kontrast. Der Prototyp verwendet keine externen Schriften, Skripte oder Bilder und läuft lokal im Browser.



\## 7. Lokal starten und verändern

1\. ZIP-Datei entpacken.

2\. Alle HTML-Dateien und `style.css` im selben Ordner lassen.

3\. `index.html` per Doppelklick im Browser öffnen.

4\. In VS Code Texte innerhalb der HTML-Tags bearbeiten.

5\. Farben oben in `style.css` unter `:root` ändern.

6\. Für neue Kurse vorhandene Kacheln in `kurse.html` kopieren und Inhalte anpassen.

7\. Änderungen speichern und die Browserseite neu laden.



\## 8. Grenzen des Prototyps

Die Website besitzt keine Anmeldung, Datenbank, Benutzerkonten, serverseitige Validierung oder Speicherung. Daten sind frei erfundene Beispiele und nicht aktuell. Ein echtes Einreichen von Krankmeldungen ist mit HTML/CSS allein nicht möglich. Die Demoseite ist keine Eingangsbestätigung der Hochschule. Beim Testen keine echten personenbezogenen Daten verwenden. Für ein Produkt braucht es unter anderem Authentifizierung, Rollenrechte, Datenschutzprüfung, sichere Übertragung, Hosting und Schnittstellen zu Hochschulsystemen.



\## 9. Qualitätssicherung

Prüfen: Alle Navigationslinks funktionieren; Darstellung am Smartphone und Desktop; Formulare markieren Pflichtfelder; Tabellen sind auf schmalen Bildschirmen horizontal scrollbar; E-Mail-Links öffnen das Mailprogramm; keine echten Daten werden verwendet. Eine formale Barrierefreiheitsprüfung und Nutzertests stehen noch aus.



\## 10. Teamarbeit – Vorschlag

Person 1: Dashboard und Navigation. Person 2: Stundenplan und Kalender. Person 3: Kurse und Noten. Person 4: Formular und Tests. Person 5: Dokumentation, ICP und Pitch. Alle fünf führen gemeinsam eine Abschlusskontrolle durch. Für die Abgabe sollte jede Person ihre tatsächlich erbrachten Beiträge dokumentieren.



\## 11. Entwicklungsplan

Phase 1: Problem durch 5–10 Studierendeninterviews validieren. Phase 2: Navigation und Entwurf testen. Phase 3: Statischen Prototyp fertigstellen. Phase 4: Nutzertests mit klaren Aufgaben und Zeitmessung. Phase 5: Für ein mögliches echtes Produkt Backend, Schnittstellen, Sicherheitskonzept und Datenschutz planen.



\## 12. Elevator Pitch

„Studierende wollen studieren, statt Informationen zu suchen. CampusFlow bringt Stundenplan, Abgaben, Noten, Kurse und wichtige Anträge in eine einzige verständliche Oberfläche. Hochschulen erhalten ein modernes, anpassbares Portal, das sich am tatsächlichen Studienalltag orientiert.“



\## 13. Ideal Customer Profile (ICP)

\### Zielkunde – Hochschule (B2B)

Typ: Staatliche oder private Hochschule mit mehreren Studiengängen und einer bestehenden digitalen Lern- oder Campusverwaltung. Besonders interessant sind mittelgroße Hochschulen, die ihr Portal modernisieren möchten und ein Budget sowie technische Integrationsmöglichkeiten haben. Die Studierenden sind die Nutzenden, aber die Hochschule ist die zahlende Kundin.



\### Entscheider und Beteiligte

Wirtschaftliche Entscheidung: Hochschulleitung, Kanzleramt oder IT-Leitung (je nach Beschaffungsstruktur). Fachliche Beteiligte: Studienorganisation, Prüfungsamt, Lehrende, Datenschutzbeauftragte, IT-Sicherheit und Studierendenvertretung. Für einen Kauf sind IT-Integration, Ausschreibung/Beschaffung, Datenschutz, Barrierefreiheit und langfristiger Support entscheidend.



\### Probleme und Nutzenhypothesen

Probleme: verstreute Informationen, unklare Navigation, häufige Rückfragen, schlecht nutzbare mobile Ansicht. Nutzenhypothesen: weniger Suchzeit, schnellerer Zugriff auf Fristen, geringerer Supportaufwand, einheitlicher Auftritt. Diese Wirkungen sind noch nicht nachgewiesen und müssen getestet werden.



\### Endnutzer-Persona (Beispiel)

Mia, 19, studiert Wirtschaftsinformatik im ersten Semester. Sie nutzt vor allem ihr Smartphone, wechselt häufig zwischen Stundenplan, Lernmaterialien und Abgabefristen und möchte Informationen mit wenigen Klicks finden. Sie schätzt verständliche Bezeichnungen und klare Prioritäten. Die Persona ist eine Arbeitshypothese, keine empirische Studie.



\### Kaufanlässe

Ein geplanter Relaunch, Beschwerden über das aktuelle Portal, eine neue Digitalisierungsstrategie oder der Wunsch nach einer mobilfreundlichen Oberfläche.



\### Gegenargumente

„Wir haben bereits ein Campusmanagementsystem.“ Antwort: CampusFlow wäre perspektivisch eine nutzerfreundliche Oberfläche mit Schnittstellen, kein sofortiger Ersatz für alle Kernsysteme. „Was ist mit Datenschutz?“ Antwort: Die Demo verarbeitet keine Daten; ein Produkt benötigt ein geprüftes Datenschutz- und Sicherheitskonzept. „Was kostet die Integration?“ Antwort: Abhängig von vorhandenen Schnittstellen; muss individuell kalkuliert werden.



\## 14. Geschäftsmodell – drei hypothetische Pakete

\*\*Basis:\*\* Standarddesign, Grundnavigation, Dashboard und Standardmodule. Für Hochschulen mit geringem Anpassungsbedarf.



\*\*Campus Plus:\*\* Basisfunktionen plus eigene Farben, Logo, Themes und konfigurierbare Startseite. Für Hochschulen mit eigenem Corporate Design.



\*\*Campus Pro:\*\* Individuelle Funktionen, zusätzliche Workflows und geplante Anbindung an bestehende Hochschulsysteme nach technischer Prüfung. Für Hochschulen mit besonderen Prozessen.



Die Pakete sind eine Produktidee, keine derzeit lieferbaren SaaS-Leistungen. Preise erst nach Gesprächen mit Hochschulen und Kostenkalkulation festlegen. Möglich sind einmalige Einrichtungsgebühr plus jährliche Lizenz/Support; Integrationsprojekte gesondert.



\## 15. Messbare Erfolgskriterien

Mit 5–10 Testpersonen typische Aufgaben durchführen lassen: „Finde den Raum der nächsten Vorlesung“, „Finde die nächste Abgabefrist“, „Finde die E-Mail einer Lehrperson“ und „Öffne das Skript für Grundlagen der Informatik über die Kursübersicht“. Erfolgsquote, benötigte Zeit, Fehlklicks und Zufriedenheit dokumentieren. Für einen überzeugenden Pitch die neue Oberfläche mit dem bisherigen Portal vergleichen, ohne ungetestete Verbesserungswerte zu behaupten.



\## 16. Pitch-Aufbau (8 Folien)

1\. Titel und Team. 2. Problem im Studienalltag. 3. Zielgruppe und Persona. 4. CampusFlow als Lösung. 5. Live-Demo mit drei Aufgaben. 6. Nutzen für Hochschule und Studierende. 7. Drei Pakete und offene Integrationsfragen. 8. Nächste Schritte und Pilotprojekt.



\## 17. Rechtliche und organisatorische Fragen

Bei einem echten Hochschulprodukt sind insbesondere DSGVO, mögliche besonders schützenswerte Angaben im Krankmeldeprozess, Rollen- und Zugriffskonzepte, Barrierefreiheit, Auftragsverarbeitung, Sicherheitsmaßnahmen, Hosting, Aufbewahrung/Löschung und institutionelle Beschaffungsregeln zu prüfen. Krankmeldungen sollten keine unnötigen Diagnosen abfragen.



\## 18. Fazit

CampusFlow zeigt, dass sich mit einfachen Webtechnologien ein verständliches Interface entwickeln lässt. Die Stärke des Semesterprojekts liegt im nutzerzentrierten Aufbau und einer klaren Demonstration. Die kommerzielle Umsetzung ist eine mögliche Weiterentwicklung und setzt technische, rechtliche und wirtschaftliche Validierung voraus.









