# Namaste React App

A simple React app that renders a heading using React 18 loaded from CDN scripts.

## Features

- React and React DOM loaded from unpkg
- Heading created with `React.createElement`
- Rendered into the `root` element
- Basic heading styling

## Project structure

```text
.
├── index.html
├── App.js
├── index.css
└── README.md
```

## Getting started

No build step or package installation is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/USERNAME/REPO.git
   cd REPO
   ```

2. Start a local web server:

   ```bash
   python3 -m http.server 8000
   ```

3. Open `http://localhost:8000` in your browser.

## How it works

[App.js](App.js) creates an `<h1>` element and uses `ReactDOM.createRoot` to render it in the `root` element from [index.html](index.html).

## Technologies

- HTML
- CSS
- React 18
- React DOM 18
