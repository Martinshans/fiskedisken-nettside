# Fiskedisken – Nettside (demo)

Statisk demo-nettside for **Fiskedisken** – fersk sjømat levert hjem på Østlandet.
Importert fra et Claude Design-prosjekt og deployet på Vercel.

> Alle besøkende møter en pop-up: «Dette er en demo på hvordan nettsiden kan se ut.»

## Innhold
- `index.html` – siden (rendres via `support.js`, Design Canvas-runtime)
- `support.js` – runtime for `<x-dc>`-komponenten
- `assets/` – logo og bilder

## Kjøre lokalt
```bash
python3 -m http.server 8137
# åpne http://localhost:8137
```
