# FoodieGo UI

FoodieGo is a mobile ordering design covering meal selection, customisation, checkout and delivery.

Created as a Syntecxhub UI/UX design project.

[Live showcase](https://abdurrah0006.github.io/foodie-go-ui/) · [Case study](https://abdurrah0006.github.io/#/projects/foodie-go-ui)

![FoodieGo UI preview](screenshots/cover.webp)

## What it does

Product screens put options near the item. The cart and payment views repeat the order details before confirmation.

- Menu browsing
- Meal customisation
- Cart
- Payment screens
- Order confirmation

## Technology

`Figma` · `Auto Layout` · `Components`

I used Figma components for product cards, controls and confirmation sheets, then grouped the exported screens into a browsable flow.

## Run locally

From the repository root, serve the site with Python 3.

```sh
python -m http.server 5500 --directory "showcase"
```

Open [localhost:5500](http://localhost:5500/) in a browser.

Open the original Figma file in Figma to inspect the design. The [presentation PDF](FoodieGo.pdf) and exported screens are available in the repository. The web gallery displays the design and does not process real transactions.

## Implementation notes

Variations and add-ons can crowd the main action. Repeating the same arrangement on each food screen makes comparison easier.

I learned to check the order as a sequence, from the first item tap through the confirmation state.

## More screenshots

![FoodieGo UI view 2](screenshots/view-1.webp)

![FoodieGo UI view 3](screenshots/view-2.webp)

![FoodieGo UI view 4](screenshots/view-3.webp)

## Deployment

The Pages workflow publishes from `main`. [View the workflow](.github/workflows/pages.yml).
