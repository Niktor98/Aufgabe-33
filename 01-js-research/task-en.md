# JS Research: Browser, Node.js, and the DOM

## Goal

Find out where JavaScript can run and what the term DOM has to do with a webpage.

You will work through three short research stations. Record your findings in `starter/notes-en.md`.

## Station 1: Browser or Node.js?

Open the official article:

- [Node.js: Differences between Node.js and the Browser](https://nodejs.org/learn/getting-started/differences-between-nodejs-and-the-browser)

Read this page and stop before the next page, **The V8 JavaScript Engine**.

Then sort six statements in your notes into **browser**, **Node.js**, or **both**.

## Station 2: What is the DOM?

Open the MDN page:

- [MDN: Document Object Model (DOM)](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)

Read up to the **DOM and JavaScript** heading and stop there. You can skip the later APIs, interfaces, and examples today.

Then complete the DOM quiz and the small DOM tree in your notes.

## Station 3: DOM research in the browser

1. Open `starter/dom-research.html` with Live Server.
2. Open DevTools and switch to **Elements** or **Inspector**.
3. Use the element picker and click:
   - the large heading
   - one of the two cards
   - the yellow link
4. In the displayed HTML, find the element name and its class or ID if it has one. Fill in the table in your notes.
5. Change the large heading directly in the Elements panel to `DOM discovered!`.
6. Reload the page and observe what happens to your change.

## Short console check

Open the browser console and enter these lines one after another:

```javascript
document
document.querySelector("h1")
```

- Expand the result of `document`.
- Move your mouse over the returned `h1` element.
- Observe which part of the page the browser highlights.

You do not have to write your own JavaScript code yet.

## Finished when

- you have correctly assigned browser, Node.js, or both
- you can write out DOM and explain it in one sentence
- you can describe the connection between HTML and the DOM tree
- you have found elements in the DevTools inspector
- you can explain why the change in the Elements panel disappears after reloading
