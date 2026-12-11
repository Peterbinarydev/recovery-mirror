# Trading & Investment Fraud Lawyers — static mirror

Offline mirror of `https://richboytech.com/recovery/`, captured from the rendered DOM.
Same markup, same Tailwind config, same Alpine components, same imagery — served as plain static files.

## Run

```
python -m http.server 8097 --bind 127.0.0.1 --directory .
```

## Notes

- Tailwind, Alpine.js, Lucide and all imagery are vendored into `assets/`; nothing loads from a CDN.
- Internal links point back to the live site (only the landing page is mirrored).
- The Poppins font files 404 on the source site, so it renders with the same system fallbacks.
