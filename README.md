# The Hidden Torque – Digital Menu

Mobile-first QR-code menu for **The Hidden Torque** (Coffee Bar & Rice Bowls).
Guests scan a QR code at the table and browse the menu on their phone.

## Project structure

- `index.html` – the whole website (HTML, CSS and JavaScript in one file)
- `README.md` – this file

No framework, no build step, no packages to install.

## How it works

- Menu data (dishes, prices, Veg / Non-Veg / Seafood / Best Seller tags) is written in the `D` list inside the `<script>` section of `index.html`.
- Each section looks like: `S('Section name','flags','Dish~price;Dish~price')`
  - flags: `v` veg, `n` non-veg, `s` seafood, `b` best seller, `z` seasonal
  - two prices for one dish: `Dish~170/260` (shown as separate buttons)
- The "My Table List" lives only in the guest's browser. Nothing is sent to a server.
- Only external dependency: Google Fonts (loaded from the internet).

## Run locally

Double-click `index.html` to open it in a browser.

## Deploy

Hosted on Netlify. Updating the menu:
1. Edit `index.html` and commit the change on GitHub.
2. If the repository is linked to Netlify, the live site updates automatically.
   Otherwise, drag the project folder onto the site's Deploys page in Netlify.
