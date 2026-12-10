# Planetarium Programme

## Goal

Use JavaScript to change a prepared webpage when it loads.

![Target](reference.png)

The HTML and CSS are complete. Only work in `starter/script.js`.

## Preparation

1. Open `starter/index.html` with Live Server.
2. Open the browser console.
3. Inspect `index.html` and pay attention to its elements, classes, and IDs.

## Task

First inspect `index.html`: Which element contains the visible text or image that you want to change? Then decide which CSS selector uniquely selects that element.

Select every required element with `document.querySelector()` and store it in a clearly named `const` variable.

After loading, the page should have this state:

| Area | New value |
| --- | --- |
| large main heading | `Eine Nacht bei Saturn` |
| status display | `Heute geöffnet` |
| start of the show | `Beginn: 20:30 Uhr` |
| programme image file | `../assets/saturn.svg` |
| image alternative text | `Illustration des Saturns vor einem Sternenhimmel` |

Use `textContent` for the text changes.

## Help with the selectors

- Compare the visible placeholder texts with the HTML.
- You can select a heading using its element name.
- The status display has a class.
- The time and image each have a unique ID.
- Write classes with `.` and IDs with `#`, just like in CSS.

```javascript
const element = document.querySelector("MATCHING-CSS-SELECTOR");
element.textContent = "New text";
```

Replace the placeholder in the example with a selector from `index.html`.

## Help for the image

A selected `img` element has properties for its HTML attributes:

```javascript
const picture = document.querySelector("#example-image");

picture.src = "../assets/example.svg";
picture.alt = "Description of the image";
```

The values in this example do not belong to your page. Use the values from the task.

## Testing

- Save after every step and reload the page.
- Check that exactly the intended element changes.
- Watch the browser console for error messages.
- Inspect the image in DevTools. Check that `src` and `alt` have changed, then look at the existing `title`.

## Finished when

- you have used an element, class, and ID selector
- all three texts change when the page loads
- the Saturn image is displayed
- JavaScript sets the image's `src` and `alt`
- the browser console contains no error messages

## Bonus: Add a CSS class with JavaScript

Use MDN to research how JavaScript can add another class to an existing element:

- [MDN: `Element.classList`](https://developer.mozilla.org/en-US/docs/Web/API/Element/classList)

1. Add a new `.highlight` class at the end of `starter/style.css`.
2. Give it clearly visible styles, such as a new background colour, text colour, and border.
3. In `script.js`, reuse the existing variable for the status display.
4. Find the appropriate `classList` method on the MDN page and use it to add the `highlight` class.
5. Inspect the status display in the Elements panel.

The existing `status` class must remain. The element should contain both classes in the browser's HTML afterwards.
