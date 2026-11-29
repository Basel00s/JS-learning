# JS-learning

Notes and a small practice app from my JavaScript course (week 10): a product list built with plain HTML, CSS and JavaScript.

## What it does

- A form to add a product: name, price, category, image, description
- Products are stored in an array and rendered as cards
- A delete helper that removes an item by position
- `js/script.js` also holds my notes on array methods, CRUD and browser storage (cookies, sessionStorage, localStorage)

## Stack

- HTML, CSS, vanilla JavaScript
- Bootstrap 5.3 (CDN), Google Fonts (Work Sans), Font Awesome

## Run

No build step. Clone the repo and open `index.html` in a browser.

```bash
git clone https://github.com/Basel00s/JS-learning.git
cd JS-learning
python -m http.server 8000   # optional, then open http://localhost:8000
```

## Structure

```
index.html
css/       # style.css, media.css
js/        # script.js
imgs/      # sample product images
webfonts/  # Font Awesome fonts
```

## Status

Learning project. Saving to localStorage and a few buttons are unfinished.
