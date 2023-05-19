
# Artemis
**Artemis** is the system that manages HIS exclusive fares and acts like GDS. The satellite module in Artemis is designed to create fare products by combining the tariff, ACS and inventory data.

## Artemis configuration
Artemis is composed of three systems as follows
```mermaid
graph LR
A[Artemis] --- Tariff-- Fare -->C((HIS exclusive fare productcircle))
A[Artemis] --- Inventory-- Inventory -->C
A[Artemis] --- ACS-- Flight schedule -->C
```

## Tariff
Tariff configures fare related information.


## Inventory(#[Inventory-Management](https://github.com/bobaenoto/his_trial-/wiki/Inventory-Management))

Inventory configures inventory related information.

## Air cache

Air cache configures flight schedule related information which acquires from GDS
