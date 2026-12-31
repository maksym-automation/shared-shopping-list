# A shared shopping list with a 3D basket

**English** · [Українська](README.uk.md)

A phone app for two people who shop for one home. Whoever remembers the milk adds it, whoever is in the shop buys it, and both see which milk to take.
The list lives in a basket: every product is a 3D object, sized as in real life.

> The working repository is private. The names, brands and package photos on the screenshots are made up. The interface is in Ukrainian.

| Basket | Which one to take | In the shop |
|---|---|---|
| ![The basket with the list below](docs/screens/basket.png) | ![Product card with three rated brands](docs/screens/product.png) | ![The list in the shop with three items taken](docs/screens/store.png) |

## What it does

- **Adding**: type "2 l milk" or tap a tile on the shelf. The app separates the name from the amount and recognises other forms of the same word, so "10 eggs" does not create a second "Egg".
- **Which one to take**: photograph the package once and say yes or no, with a reason if you like. Each person has their own opinion, and the list shows the brand to buy.
- **In the shop**: large rows grouped by category. One tap marks an item as taken, a second tap brings it back.
- **No signal**: everything works without a connection, including photos. Changes wait on the phone and go out later.

| Shelf | Bakery and dry goods | One package |
|---|---|---|
| ![Shelf with vegetables](docs/screens/shelf.png) | ![Shelf with bread and dry goods](docs/screens/shelf-bread.png) | ![A package photo with an opinion](docs/screens/pack.png) |

On a wide screen the basket and the list sit side by side:

![Desktop layout](docs/screens/desktop.png)

## How it is built

Plain JavaScript and three.js with no framework, a small Python server with SQLite. Changes and photos are stored on the phone first and sent when the connection returns. Photos are re-encoded before sending, which removes the location tag.

## Stack

JavaScript · three.js · Python · SQLite · Docker · PWA

## Credits

- Basket and part of the products: [Poly Haven](https://polyhaven.com/models), CC0.
- Food models under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), resized and partly recoloured: [Loïc Norgeot](https://sketchfab.com/3d-models/lowpoly-fruits-vegetables-d3be8fed96eb48be88b47bbe8d2951e1), [vertexgrocer](https://sketchfab.com/vertexgrocer), [Meerschaum Digital](https://sketchfab.com/meerschaumdigital), [ScanWOW.com](https://sketchfab.com/scanwow), [Rainbow](https://sketchfab.com/encoded01), [xaqior](https://sketchfab.com/xaqior), [plaggy](https://sketchfab.com/plaggy).
- The Norgeot set is built from scans by the authors listed on its model page.
- 3D engine: [three.js](https://threejs.org/), MIT.
