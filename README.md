# GrondGrip paaltools

Mobiele webapp met rekenhulpen voor paalproductie op de bouwplaats
(hoogtemaatvoering, afwijkingsmelding, groutverbruik schroefinjectiepaal met deelbaar plaatje, GEF-sonderingen).

Publieke link: https://tools.palen.info (Netlify-site `grondgriptools`).

## Inhoud

| Pad | Wat |
|---|---|
| `index.html` | De app (gebouwde versie, alles in één bestand) |
| `icon180.png` | App-icoon (beginscherm) |
| `flyer/flyer.html` | Infoflyer (los te openen, afbeeldingen ingebakken) |
| `flyer/paaltools_flyer_A4.pdf` | Flyer A4 voor afdrukken |
| `flyer/paaltools_flyer_telefoon.png` | Flyer als telefoonplaatje |
| `bron/` | Bronbestanden met placeholders, worden niet gepubliceerd |
| `wordpress/` | Snippet en instructie om de app in een WordPress-pagina in te sluiten (niet gepubliceerd) |

## Publiceren

Netlify deployt automatisch bij elke push naar `main`: geen build command, publish directory `.`
(zie `netlify.toml`).
