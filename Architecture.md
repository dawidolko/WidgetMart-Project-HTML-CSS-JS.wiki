# Architecture

A multi-page static site. Each page loads its own stylesheet and a set of plain scripts; all state lives in `localStorage`, and the only network calls go to two public APIs.

## Folder structure

```text
WidgetMart-Project-HTML-CSS-JS/
├── index.html  product.html  gallery.html  cart.html
├── services.html  aboutUs.html  faq.html  contact.html  privacy.html  404.html
├── css/        # one stylesheet per page, plus fonts.css and a11y.css
├── js/         # page scripts (below)
├── a11y/       # accessibility panel
├── fonts/  img/
├── kss/        # copies of pages and styles, plus the KSS style guide
├── jsDoc1/  jsDoc2/   # JSDoc input copies and generated out/ folders
└── docs/       # course documentation (PDF, DOCX)
```

## Scripts

| File | Loaded on | What it does |
| --- | --- | --- |
| `app.js` (module) | all pages | Theme switch and restore, chat panel, random quote from dummyjson.com |
| `cart.js` | all pages | Cart in `localStorage` (`cart`), counter, removal, checkout validation |
| `darkbrightness.js` | all pages except home | Older theme toggle on the nav button; `app.js` intercepts the click first |
| `api.js` | home | OpenWeatherMap weather, UV index, forecast, city history (`cityname`) |
| `clock.js` | home | Live clock and appointment time (`umowiona_wizyta`) |
| `cookie.js` | home | Cookie banner (`cookieAccepted`) |
| `logoAnimation.js` | home | Logo animation |
| `NoteManager.js` | none | Exported class that stores notes under `notes`; no page imports it |

## Data flow

```mermaid
flowchart LR
  P[HTML page] --> S[page scripts]
  S <--> LS[(localStorage<br/>cart, theme, cityname,<br/>cookieAccepted, umowiona_wizyta)]
  S -- api.js --> OWM[OpenWeatherMap API]
  S -- app.js --> DJ[dummyjson.com quotes]
```
