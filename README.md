# Supermarket (Java, OOP + JavaFX)

A small supermarket app built to practise object-oriented design and the MVC pattern. Users pick products from three categories, and add them to a cart that keeps a running total, using a JavaFX GUI or a console interface.

## Features
- Three product types (grocery, dairy, beverage) with type-specific attributes such as fat type and sugar level
- A cart with running totals, and stock checks that stop you buying more than is available
- A JavaFX GUI and a console interface sharing the same model

## Design
- **Model:** `GroceryProduct` is an abstract base class extended by `DairyProduct` and `Beverage`; `Supermarket` manages stock; `Cart` holds the selection
- **View / Controller:** `SupermarketView`, `SupermarketGUI` (JavaFX `Application`), `SupermarketConsole`
- **Custom exception:** `NotEnoughProduct` is thrown when a requested quantity exceeds stock
- Enums (`FatType`, `SugarLevel`) for type-safe product attributes

## Run
Open `SuperMarket/supermarket-main/SupermarketFull` in your IDE with JavaFX configured and run `supermarket.controller.SupermarketGUI` (or `SupermarketConsole` for the text version).
