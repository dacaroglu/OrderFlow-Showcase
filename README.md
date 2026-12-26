# OrderFlow

**Production planning for small 3D printing shops** · [See the parts queue](#from-products-to-parts) · [Mobile workflow](#on-the-shop-floor) · [Backend design](#backend-design)

I built OrderFlow because the first question I ask when I walk up to a printer is “What can I put on this plate?” A list of orders makes me open each sale and count parts by hand. OrderFlow groups compatible parts across orders, checks the material on hand and keeps track of who needs each piece.

![OrderFlow production queue showing five open orders, 12 units to assemble and one material shortage](https://raw.githubusercontent.com/dacaroglu/OrderFlow-Showcase/main/images/queue-desktop.png)

## From products to parts

In this example, **five orders** contain three different products. Each needs the same removable basket. I can print those baskets together even though the shells and colours differ.

| Product | Orders | Units | Shared baskets |
| --- | ---: | ---: | ---: |
| Sakura Hide | 2 | 5 | 5 |
| Shire Hide | 2 | 3 | 3 |
| Hive Hide | 1 | 4 | 4 |
| **Total** | **5** | **12** | **12** |

Twelve baskets take 264 g of PETG. With 200 g on the shelf, the operator needs another **64 g**. The queue also accounts for finished parts on hand. Five Sakura hides require just four new bases because one is already in stock.

![Components view with four bases to print, one in stock, and a shortage for the twelve baskets](https://raw.githubusercontent.com/dacaroglu/OrderFlow-Showcase/main/images/components-desktop.png)

## On the shop floor

| Check demand | Plan a batch | See a new sale |
| :---: | :---: | :---: |
| ![Mobile queue identifying a 64 gram shortage](https://raw.githubusercontent.com/dacaroglu/OrderFlow-Showcase/main/images/queue-phone.png) | ![Mobile batch planner for a selection of Sakura parts](https://raw.githubusercontent.com/dacaroglu/OrderFlow-Showcase/main/images/plan-phone.png) | ![Simulated sale showing products, destination and total](https://raw.githubusercontent.com/dacaroglu/OrderFlow-Showcase/main/images/alert-phone.png) |

The planner separates **reserved** material from **used** material. Imagine receiving 100 g, planning all 12 baskets and then losing two prints partway through.

| Event | On hand | Reserved | Still to schedule |
| --- | ---: | ---: | ---: |
| Receive 100 g, then reserve enough for 12 | 300 g | 264 g | 0 |
| Finish the first six | 168 g | 132 g | 0 |
| Finish four more and record 18 g of waste | 62 g | 0 g | 2 |
| Reprint the last two successfully | 18 g | 0 g | 0 |

The failed pieces return to the queue. The operator records the actual waste, so a failed print doesn't automatically cost a full piece of filament. Assembly consumes printed parts without charging for the same filament twice.

## Backend design

**Python · Django REST Framework · PostgreSQL · React · TypeScript · Celery · Redis**

```mermaid
flowchart LR
    A[Manual and CSV orders] --> B[Django API]
    B --> C[(PostgreSQL)]
    B --> D[Production planner]
    D --> C
    B -->|Order events| E[React workspace]
    E -->|Batch results| B
```

Three failures shaped the backend.

- **Two people plan the same batch.** A short database transaction serializes changes in one workspace. A conflicting request gets fresh quantities. The trade-off is lower write concurrency within a busy shop.
- **A response gets lost.** The API looks up the idempotency key before checking the record version. Retrying the same result returns the previous answer without consuming stock again. A changed payload under the same key returns a conflict.
- **A store filter hides an earlier deadline.** The planner allocates parts across the whole workspace first. Filtering the screen cannot take a part away from another order.

## What you can see here

These screenshots use a fictional workshop and simulated store events. The application supports manual orders and CSV imports. The [hosted workspace](https://orderflow.dacaroglu.ca/) requires an invitation. This walkthrough is public and needs no account.

OrderFlow is proprietary. This repository contains the product walkthrough and selected demo images. Application source and customer data stay private.

[Deniz Acaroglu](https://github.com/dacaroglu) · [LinkedIn](https://www.linkedin.com/in/dacaroglu/)
