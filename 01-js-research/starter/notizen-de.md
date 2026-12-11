# Recherchebogen: JavaScript und DOM

## 1. Browser, Node.js oder beide?

## 1. Browser, Node.js oder beide?

Trage direkt daneben ein auf wen die Aussage zutrifft: **Browser**, **Node.js** oder **beide**.

- Führt JavaScript aus. — beide
- Stellt einer Webseite `document` und das DOM bereit. — Browser
- Kann JavaScript außerhalb einer Webseite ausführen. — Node.js
- Kann mit HTML-Elementen einer geladenen Seite arbeiten. — Browser
- Bietet Funktionen für den Zugriff auf das Dateisystem. — Node.js
- Ist eine Laufzeitumgebung für JavaScript. — beide

## 2. DOM-Quiz

### Wofür stehen die Buchstaben DOM?

Document Object Model

### Welche Beschreibung passt? 
Kreuze die richtige Antwort an (ein x in Klammer eintragen [x])

- [ ] Das DOM ist eine zweite Programmiersprache neben JavaScript.
- [x] Das DOM ist die Darstellung eines Dokuments als Baum aus Knoten und Objekten.
- [ ] Das DOM ist eine CSS-Datei, die der Browser automatisch erzeugt.

### Bringe die Schritte in die richtige Reihenfolge

Nummeriere von 1 bis 4.

- [4] JavaScript kann Elemente im DOM finden und verändern.
- [1] Der Browser liest das HTML-Dokument.
- [3] Die veränderte Seite wird im Browser sichtbar.
- [2] Der Browser baut daraus einen DOM-Baum.

### Vervollständige den vereinfachten DOM-Baum

Nutze dafür `starter/dom-research.html`.

body
├── header.site-header
│   ├── p.eyebrow
│   └── h1
├── main#content
│   ├── section.intro-card
│   │   ├── h2
│   │   └── p
│   └── section.clue-card
│       ├── h2
│       ├── ul
│       └── a#info-link
└── footer

### Erkläre das DOM in einem eigenen Satz

Das DOM ist eine Baumstruktur, die der Browser aus HTML erstellt. JavaScript kann damit HTML-Elemente finden und verändern.

## 3. Fundstücke aus den DevTools

Füge zu den gesuchten Elementen den Elementnamen und die Klasse oder ID hinzu:

große Überschrift: h1
eine Karte: section.card.intro-card
gelber Link: a#info-link

### Was passiert nach dem Neuladen mit deiner Änderung im Elements-Tab? Warum?

Die Änderung ist nach dem Neuladen verschwunden, weil sie nur im Browser vorgenommen wurde und nicht in der HTML-Datei gespeichert ist.

### Was zeigt `document.querySelector("h1")` in der Konsole?

Es zeigt das erste h1-Element der Webseite als HTML-Element an.