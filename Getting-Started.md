# Getting Started

## Prerequisites

- A static web server. `app.js` is loaded with `type="module"`, and browsers block ES modules on `file://`.
- Your own OpenWeatherMap API key if you want the weather panel to work reliably (see below).

## Clone

```bash
git clone https://github.com/dawidolko/WidgetMart-Project-HTML-CSS-JS.git
cd WidgetMart-Project-HTML-CSS-JS
```

## Set the weather API key

Open [js/api.js](https://github.com/dawidolko/WidgetMart-Project-HTML-CSS-JS/blob/main/js/api.js) and set the `APIKey` variable to your own OpenWeatherMap key. The key is a plain string in the source; there is no `.env` file.

## Run

```bash
python3 -m http.server   # then open http://localhost:8000
```

## Tests and lint

There are no tests and no lint configuration. The `kss/` and `jsDoc*/out` folders are committed output; no script to regenerate them is in the repo.
