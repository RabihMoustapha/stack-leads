# Leads Tracker — Chrome Extension

A lightweight Chrome extension built with Manifest V3 and vanilla JavaScript. It lets users save typed notes or capture the URL of the active browser tab for later reference.

## Features

- Save a manually entered note or URL.
- Capture the active tab's URL with one click.
- Persist saved items in browser local storage.
- Open a saved URL from the list.
- Clear all saved entries.
- Compact popup interface.

## Technology

- HTML5
- CSS3
- JavaScript (ES6+)
- Chrome Extensions API
- Manifest V3
- Browser local storage

## Project structure

```text
.
├── icon.png
├── index.html
├── manifest.json
├── scripts.js
├── styles.css
└── README.md
```

## Install locally

1. Clone the repository:

```bash
git clone https://github.com/RabihMoustapha/stack-leads.git
cd stack-leads
```

2. Open Google Chrome and navigate to `chrome://extensions`.
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the project directory containing `manifest.json`.

## Use the extension

- Open the extension from the Chrome toolbar.
- Enter a note or URL and save it.
- Use the tab-saving action to capture the current page.
- Select a saved link to open it in a browser tab.
- Use the clear action to remove saved entries.

## Project focus

This project demonstrates browser extension structure, Manifest V3 configuration, browser tab interaction, local data persistence, and JavaScript-driven popup interfaces.
