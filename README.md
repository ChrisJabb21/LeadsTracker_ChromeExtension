# Project Description

Lightweight Chrome Extension to save tabs or links while browsing the web.

Taken from the concept of a bookmarking tool used by sales representatives, freelancers, and recuriters to quickly retain client URLs while browsing.

- *Replace* copying and pasting links to a spreadsheet and *cluttering* your browser bookmarks bar or menus.

## Getting Started & Local Installation

Install the dependencies and run the project

```bash, zsh, sh, etc.
npm install
npm start
```

1. Clone or download this repository and unzip the folder.
2. Open Google Chrome and navigate to `chrome://extensions/`.
3. Enable **Developer mode** using the toggle in the top-right corner.
4. Click **Load unpacked** in the top-left corner.
5. Select the root project folder containing the `manifest.json` file.
6. *(Optional)* Click the **Extensions** icon in the Chrome toolbar and pin **Leads Tracker** for easy access.

Head over to the [Vite documentation](https://vitejs.dev/) to learn more about configuring Vite.

## Concepts Covered and Learned

- `JSON` object that provides functions to convert JavaScript values to and/or from JSON (JavaScript Object Notation) format
  - .parse()
  - .stringify()

- Difference between the `const`, `let`, and `var` in relation to the lexical environment and scoping within JavaScript.

- `addEventListener()`

- `input.value`

- `innerHTML` for rendering HTML elements on a web app or page.

- Template Strings

- Function parameters vs function arguments.
  - for function definition or function invocation, respectively

- `localStorage` to persist stored data across pages within a chrome browser.

- objects in arrays
  - tabs object array to save current tabs onto the tracker extension.
  
Taken from Scrimba Learn JavaScript Track and improved upon.
