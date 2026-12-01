# Малка Трапеза (Baby Table) — seasonal meal picker for ages 15 months to 10 years.

A single-file, self-hosted web app. No backend, no database, no external
calls except the Google Fonts CSS (remove that `<link>` in `index.html`
if you need it fully offline — it'll fall back to system fonts).

## Run it

Any of these work:

- **Just open it.** Double-click `index.html` — it works straight from
  disk in any modern browser.
- **Serve it locally** (nicer for phones on the same wifi):
  ```
  cd babyapp
  python3 -m http.server 8080
  ```
  then visit `http://<your-computer-ip>:8080` from another device.
- **Self-host properly**: copy `index.html` to any static hosting —
  nginx, Caddy, Apache, a Raspberry Pi, a NAS's web share, GitHub Pages
  (private repo), etc. It's one file, so deployment is just "put the
  file somewhere a browser can reach."



## What this app deliberately does *not* do

It has no medical logic. It won't account for:
- calorie/protein targets during post-surgical recovery,
- neutropenic food-safety precautions if immune status is still
  recovering from treatment,
- reintroducing textures/volumes after a hospital stay,
- allergies

Those should come from the child's oncology dietitian or paediatrician
— treat this as a seasonal/logistics tool on top of whatever plan
they set, not a replacement for it.
