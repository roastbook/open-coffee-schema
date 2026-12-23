# 0007: Coffee drinks family

Status: accepted (2026-12-23)

Café menus name drinks (cappuccino, flat white, cortado) that differ mostly in what is added to the coffee and how much. Brew-methods describes how the coffee is made, not the drink it ends up in. The **coffee drinks** family (`coffee-drinks`, from v0.5.2) describes the drinks as records.

## Design

- `layers` lists ingredients from the bottom of the cup to the top, each with a typical amount in millilitres. The order is where each ingredient sits or goes in, so a latte macchiato (milk, then espresso, then foam) differs from a caffè latte (espresso, then milk). Amounts are a common middle; cafés and regions vary, and the schema says so instead of storing ranges.
- `ingredient` is a closed list of plain ingredients (espresso, steamed milk, milk foam, ice …). Brand syrups, plant milks and sweeteners are choices made when ordering, not part of the drink, and stay out.
- `brew_methods` references brew-method ids for the coffee (`espresso`, `ristretto`, `cold-brew`, `phin`); it is absent when any brewed coffee works.
- `vessel` and `temperature` are plain facts about how the drink is served; `origin_country_code` is given only when the origin is generally agreed.
- Alcoholic coffee drinks are out of scope for now.
