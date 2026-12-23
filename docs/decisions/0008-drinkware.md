# 0008: Drinkware family and coffee drinks v0.6.0

Status: accepted (2026-12-23)

A drink is partly defined by what it comes in: a cortado in a Gibraltar glass, a galão in a tall glass, Turkish coffee in a fincan, South Indian filter coffee in a tumbler and davara. Coffee drinks v0.5.2 had only six generic vessel kinds, which could neither tell these apart nor be drawn true to size. The **drinkware** family (`drinkware`, from v0.6.0) describes the vessels as records, and coffee drinks v0.6.0 references them.

## Design

- A drinkware record is a vessel type, not a product: typical `capacity_ml`, outside `dimensions` (rim, base, height, and the belly or stem where the shape needs them), `profile` (straight, rounded or tulip), `material`, and whether it has a `handle`, a `saucer` and a `foot` or stem. Those few numbers are enough to recognise and draw it; makers vary around them.
- Coffee drinks v0.6.0 replaces the `vessel` enum with `drinkware`, a drinkware id. It is a breaking change, hence the minor bump. The data checks also require a drink's layers to fit in its vessel's capacity.
- Ingredients grow to cover the classic drinks of each coffee culture: `coffee_foam` (frappé, dalgona, Cuban espumita), `cold_foam`, `cream` (pouring cream, Viennese Obers), `evaporated_milk` (kopi-c, Hong Kong), `egg_foam` (Vietnamese egg coffee), `coconut`, `sugar`, `syrup`, `spirit` and `tea` (yuenyeung). A layer may carry a `name` for the specific thing (rum, Licor 43, almond syrup, instant coffee), so the list stays short.
- Alcoholic classics (Irish coffee, carajillo, caffè corretto, Pharisäer) are now in scope; the `spirit` layer marks them.
- `temperature` adds `cold` for drinks shaken or chilled with ice and served without it, such as caffè shakerato.
- Both families carry `xref.wikidata` where Wikidata has an item, so records can be traced and linked.
