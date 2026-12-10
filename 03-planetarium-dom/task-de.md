# Planetarium-Programm

## Ziel

Verändere eine vorbereitete Webseite beim Laden mit JavaScript.

![Ziel der Aufgabe](reference.png)

Das HTML und CSS sind bereits fertig. Du arbeitest nur in `starter/script.js`.

## Vorbereitung

1. Öffne `starter/index.html` mit Live Server.
2. Öffne die Browserkonsole.
3. Schau dir `index.html` an und achte auf die vorhandenen Elemente, Klassen und IDs.

## Arbeitsauftrag

Untersuche zuerst `index.html`: Welches Element enthält den sichtbaren Text oder das Bild, das du verändern möchtest? Entscheide dann selbst, welcher CSS-Selektor dieses Element eindeutig auswählt.

Wähle jedes benötigte Element mit `document.querySelector()` aus und speichere es mit `const` in einer sinnvoll benannten Variable.

Die Seite soll nach dem Laden so verändert sein:

| Bereich | Neuer Wert |
| --- | --- |
| große Hauptüberschrift | `Eine Nacht bei Saturn` |
| Statusanzeige | `Heute geöffnet` |
| Beginn der Vorstellung | `Beginn: 20:30 Uhr` |
| Bilddatei des Programms | `../assets/saturn.svg` |
| Alternativtext des Bildes | `Illustration des Saturns vor einem Sternenhimmel` |


Für die Texte verwendest du `textContent`.

## Hilfe bei den Selektoren

- Vergleiche die noch sichtbaren Platzhaltertexte mit dem HTML.
- Eine Überschrift kannst du über ihren Elementnamen auswählen.
- Die Statusanzeige besitzt eine Klasse.
- Zeit und Bild besitzen jeweils eine eindeutige ID.
- Schreibe Klassen mit `.` und IDs mit `#`, genau wie bei CSS.

```javascript
const element = document.querySelector("PASSENDER-CSS-SELEKTOR");
element.textContent = "Neuer Text";
```

Ersetze den Platzhalter im Beispiel durch einen Selektor aus `index.html`.

## Hilfe für das Bild

Ein ausgewähltes `img`-Element besitzt Eigenschaften für seine HTML-Attribute:

```javascript
const picture = document.querySelector("#example-image");

picture.src = "../assets/example.svg";
picture.alt = "Beschreibung des Bildes";
```

Die Werte aus dem Beispiel musst du anpassen.

## Testen

- Speichere nach jedem Schritt und lade die Seite neu.
- Prüfe, ob sich genau das gewünschte Element verändert.
- Achte auf Fehlermeldungen in der Browserkonsole.
- Untersuche das Bild in den DevTools. Prüfe, ob `src` und `alt` geändert wurden, und schau dir den vorhandenen `title` an.

## Fertig, wenn

- du einen Element-, einen Klassen- und einen ID-Selektor verwendet hast
- die drei Texte nach dem Laden verändert sind
- das Saturn-Bild angezeigt wird
- `src` und `alt` des Bildes durch JavaScript gesetzt werden
- die Browserkonsole keine Fehlermeldung zeigt

## Bonus: Eine CSS-Klasse mit JavaScript ergänzen

Recherchiere auf MDN, wie JavaScript eine weitere Klasse zu einem vorhandenen Element hinzufügen kann:

- [MDN: `Element.classList`](https://developer.mozilla.org/de/docs/Web/API/Element/classList)

1. Erstelle am Ende von `starter/style.css` eine neue Klasse `.highlight`.
2. Gib ihr gut sichtbare Styles, zum Beispiel eine neue Hintergrundfarbe, Textfarbe und einen Rahmen.
3. Nutze in `script.js` die bereits vorhandene Variable für die Statusanzeige.
4. Finde auf der MDN-Seite die passende `classList`-Methode und ergänze damit die Klasse `highlight`.
5. Untersuche die Statusanzeige im Elements-Tab.

Die bisherige Klasse `status` soll erhalten bleiben. Im HTML des Browsers sollten danach beide Klassen am Element stehen.
