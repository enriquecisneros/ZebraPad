# Zebra Pad
A fast, lightweight HTML5 development environment with automated build tools for rapid prototyping and web development projects.

**Author:** Rick Cisneros

## Prerequisites

- Node.js and npm installed

## Installation

1. Clone or download this repository
2. Switch to the correct Node.js version:

```bash
nvm use
```

3. Install dependencies:

```bash
npm ci
```

## Usage

#### Start the app
Start the development server with live reloading:

```bash
npm start
```

This will:
- Compile SCSS files from `app/scss/` to `dist/`
- Minify JavaScript files from `app/js/` to `dist/`
- Start a local server
- Watch for file changes and auto-reload the browser

#### Stop the app
To stop the app just use `ctrl + c ` or `cmd + c` on Mac

## Project Structure

```
.
├── app/
│   ├── scss/       # SCSS source files
│   └── js/         # JavaScript source files
├── dist/           # Compiled/minified output
├── index.html      # Main HTML file
└── gulpfile.js     # Build configuration
```

## Technologies

- Gulp 5
- Sass
- PostCSS with cssnano
- Terser (JS minification)
- Browser-sync
