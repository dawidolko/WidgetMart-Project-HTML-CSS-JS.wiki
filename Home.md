# WidgetMart

![WidgetMart: a picture of the project above a band with its logo, its name and projekt2.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/WidgetMart-Project-HTML-CSS-JS/images/banner.jpg)

WidgetMart is a responsive shop front built with plain HTML, CSS and JavaScript, with no framework and no backend. It was made as a university project for an internet technologies course: the cart, theme, cookie consent, appointment time and weather search history are all kept in the browser's `localStorage`.

**Live demo:** https://projekt2.dawidolko.pl

## Features

- Nine pages: home, product, gallery, cart, services, about, FAQ, contact and privacy (plus `404.html`)
- Cart in `localStorage` with add, list, remove, a header counter and a checkout form validated in JavaScript (no payment, no backend)
- Weather panel on the home page: current weather, UV index and forecast from the OpenWeatherMap API, with a list of searched cities
- Chat-style side panel that fetches a random quote from `dummyjson.com`
- Light and dark theme, remembered between visits
- Live clock and an appointment-time picker that remembers the chosen time
- Cookie banner that stays dismissed, animated logo
- Accessibility panel (text size, contrast, font, motion) on every page

![Section one (gallery)](https://raw.githubusercontent.com/dawidolko/WidgetMart-Project-HTML-CSS-JS/main/img/description/photo5.webp)

![Third section (slider)](https://raw.githubusercontent.com/dawidolko/WidgetMart-Project-HTML-CSS-JS/main/img/description/photo8.webp)

## Tech stack

- HTML5 and CSS3, one stylesheet per page in `css/`
- Vanilla JavaScript in `js/`; `app.js` is loaded as an ES module
- External APIs: OpenWeatherMap, dummyjson.com quotes
- No package.json and no build step
- Course extras: a KSS style guide in `kss/` and JSDoc 4.0.2 output in `jsDoc1/out` and `jsDoc2/out`

## Documentation

- [README_POLISH.md](https://github.com/dawidolko/WidgetMart-Project-HTML-CSS-JS/blob/main/README_POLISH.md) - the original Polish project description
- [docs/Documentatnion.pdf](https://github.com/dawidolko/WidgetMart-Project-HTML-CSS-JS/blob/main/docs/Documentatnion.pdf) - course documentation

Licence: MIT ([LICENSE](https://github.com/dawidolko/WidgetMart-Project-HTML-CSS-JS/blob/main/LICENSE)).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
