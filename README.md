# Calculator (Tailwind Version)

A simple web-based calculator project built using **Tailwind CSS**.

## Overview

This repository contains a minimal calculator web app built with **HTML, Tailwind CSS, and JavaScript**.
Tailwind CLI is used to generate the `style.css` file in the `output/` folder. The app provides basic arithmetic operations and a clean, responsive UI.

## Files

| File Name                   | Description                                                                      |
| --------------------------- | -------------------------------------------------------------------------------- |
| `index.html`                | Main HTML file that loads the app.                                               |
| `styles/input.css`          | Your Tailwind source file where you write Tailwind directives and custom styles. |
| `output/style.css`          | Generated CSS from Tailwind CLI. Link this in your HTML.                         |
| `scripts/app.js`            | Main application logic.                                                          |
| `scripts/vendor.js`         | Third-party/vendor JS (if any).                                                  |
| `assets/font/Rubik/static/` | Local font files used by the UI.                                                 |

## Installation

Install Tailwind CLI locally using npm:

```bash
npm install tailwindcss @tailwindcss/cli
```

## How to run

1. Build the Tailwind CSS using CLI:

```bash
npx tailwindcss -i ./styles/input.css -o ./output/style.css --watch
```

2. Open `index.html` in a web browser.
   Tailwind CSS will automatically update as you save changes to your input file.

Optional: serve locally with a simple HTTP server (recommended to avoid CORS issues when loading fonts):

* Python 3:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Development

* Edit `scripts/app.js` to change behavior.
* Edit `styles/input.css` to change Tailwind utilities or add custom styles.
* Tailwind CLI will generate updated `output/style.css` automatically.

## Contribution

Feel free to open issues or submit pull requests. Keep changes small and focused.

## License

Add a license file if you plan to publish this project publicly.
