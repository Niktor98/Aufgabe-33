# JS-Research: Browser, Node.js und DOM

## Ziel

Finde heraus, wo JavaScript ausgeführt werden kann und was der Begriff DOM mit einer Webseite zu tun hat.

Du arbeitest in der `starter/notizen-de.md`.

## 1. Browser oder Node.js?

Öffne den offiziellen Artikel:

- [Node.js: Differences between Node.js and the Browser](https://nodejs.org/learn/getting-started/differences-between-nodejs-and-the-browser)

Lies nur die erste Seite. Die nachfolgende Seite zur V8-Engine brauchst du nicht zu lesen.

Ordne danach die sechs Aussagen den Kategorien **Browser**, **Node.js** oder **beide** zu.


## 2. Was ist das DOM?

Öffne die deutsche MDN-Seite:

- [MDN: Document Object Model (DOM)](https://developer.mozilla.org/de/docs/Web/API/Document_Object_Model)

Lies bis zur Überschrift **DOM und JavaScript** und hör dort auf. Die weiteren APIs, Schnittstellen und Beispiele sind für heute nicht relevant.

Beantworte die Fragen zum DOM und vervollständige den kleinen DOM-Baum.

## 3. DOM-Research im Browser

1. Öffne `starter/dom-research.html` mit Live Server.
2. Öffne die DevTools und dort den Tab **Elements** oder **Inspector**.
3. Nutze den Element-Auswahlpfeil und klicke nacheinander auf:
   - die große Überschrift
   - eine der beiden Karten
   - den gelben Link
4. Finde im angezeigten HTML den Elementnamen und, falls vorhanden, die Klasse oder ID. Ergänze die Einträge in deinen Notizen.
5. Ändere den Text der großen Überschrift direkt im Elements-Tab zu `DOM entdeckt!`.
6. Lade die Seite neu. Beobachte, was mit deiner Änderung passiert.

## Kurzer Konsolencheck

Öffne die Browserkonsole und gib nacheinander ein:

```javascript
document
document.querySelector("h1")
```

- Klappe das Ergebnis von `document` auf.
- Fahre mit der Maus über das gefundene `h1`-Element.
- Beobachte, welches Element der Browser auf der Seite markiert.

Du musst sonst keinen eigenen JavaScript-Code schreiben.

## Fertig, wenn

- du Browser, Node.js oder beide richtig zugeordnet hast
- du DOM ausschreiben und in einem Satz erklären kannst
- du den Zusammenhang zwischen HTML und DOM-Baum beschreiben kannst
- du Elemente im DevTools-Inspektor gefunden hast
- du erklären kannst, warum die Änderung im Elements-Tab nach dem Neuladen verschwindet
