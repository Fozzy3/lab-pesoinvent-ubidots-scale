<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="PesoInvent: Counts stock by weight from a Ubidots scale"></p>

A one-page dashboard from February 2025 that counts products by weight. It reads the last value a scale sent to Ubidots, and, once you save the weight of one unit of a product, it divides the total weight by it to estimate how many units are on the scale.

> **Status:** finished in 2025. Kept as an archive; not maintained.

## What it does

- Reads the latest `peso` value of the `pesoinvent` device from the Ubidots REST API and shows the total weight in grams.
- Saves a product with a name and the current weight as its unit weight, through a modal.
- Lists saved products; picking one shows its unit weight and the estimated count (total weight ÷ unit weight, rounded).
- Keeps the product list in memory only: it is lost on reload.

```mermaid
flowchart LR
  S[Scale] -->|weight| U[Ubidots]
  P[index.html] -->|GET last value| U
```

## Stack

HTML · Bootstrap 5.3 · Axios · Ubidots REST API · GitHub Actions for GitHub Pages

## Run it

Untested since 2025. Open `index.html` in a browser; it needs a Ubidots account with a `pesoinvent` device, and you put your Ubidots token in the empty `TOKEN` constant in the script at the bottom of the page. `.github/workflows/static.yml` deploys the repository to GitHub Pages on every push to `main`.

## Structure

```
index.html                     the whole dashboard: markup, styles and script
.github/workflows/static.yml   GitHub Pages deployment
```

## Credits

Carlos Mora.
