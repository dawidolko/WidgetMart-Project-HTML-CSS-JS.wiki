# FAQ

### The page loads but nothing works when I open it from disk.

`js/app.js` is a module (`type="module"`), and browsers refuse to load modules from `file://`. Run `python3 -m http.server` and open `http://localhost:8000`.

### The weather panel shows nothing.

The panel needs a valid OpenWeatherMap key in the `APIKey` variable of `js/api.js`. Replace it with your own key. Anything in that file is public, because it is sent to the browser.

### Is there a note manager on the site?

The README describes one, but no page uses it. `js/NoteManager.js` exports a `NoteManager` class and nothing imports it.

### Why are there two theme scripts?

`darkbrightness.js` is an older toggle that still adds a listener to the nav button on most pages. `app.js` registers a capture-phase listener on the document that stops the click before it reaches that listener, so the theme, both button labels and the chat panel stay in sync. Keep this in mind if you remove or reorder either script.

### What does checkout check?

`validateAndCheckout()` in `js/cart.js` checks a 9-digit phone number, an address of at least 5 characters, a 16-digit card number, a valid expiry month and year, and a 3-digit CVV. Error messages are in Polish and shown with `alert()`. Nothing is sent anywhere.

### Some messages are in Polish.

The interface is in English, but checkout alerts and the appointment message in `js/clock.js` are in Polish, as written for the course.

### How do I reset everything?

Clear `localStorage` for the site. The keys are `cart`, `theme`, `cityname`, `cookieAccepted` and `umowiona_wizyta`.

### What is in jsDoc2?

A second set of JSDoc input scripts and its generated `out/` folder. It includes `main.js` and `modal.js`, which are not part of this site's `js/` folder. `jsDoc1/out` documents the site's own scripts, including `NoteManager`.
