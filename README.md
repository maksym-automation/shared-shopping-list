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

```mermaid
flowchart LR
  subgraph Phone
    UI[Screens] --> R[Rules<br/>merge, parsing, search]
    UI --> S3[3D basket<br/>three.js]
    UI --> L[(IndexedDB)]
    SW[Service worker<br/>offline cache]
  end
  L -- changed fields only --> API[Python server]
  API --> DB[(SQLite)]
  API --> F[Photos on disk]
```

- **Front end**: plain JavaScript modules, no framework and no build step. The list and all actions work even if 3D does not start.
- **Rules**: merging, parsing and search live in one file of pure functions. Their examples are stored as JSON, so a future native app can run the same cases.
- **Server**: Python standard library and SQLite, no dependencies. One container with a read-only file system, no extra privileges and a 128 MB memory limit. It is reachable only over a private network.
- **Photos**: the phone shrinks and re-encodes a photo before sending, which also removes the location tag.

## Decisions

- **Opinions belong to a package, not to a product.** "Milk" is neither good nor bad; one particular carton is. That is why ratings sit next to photos.
- **The product id comes from its name.** Two phones without a connection create the same row, so there is nothing to merge later.
- **Nothing is erased.** Removed items are only marked, and every action can be undone.
- **Real sizes.** An egg, a cucumber and a carton of milk keep one scale. Sizes are never adjusted to fill the basket.

## Problems worth telling about

**The shelf that froze.** Scrolling the catalogue stuttered on phones while the server was idle. After each thumbnail the code released its material, three.js threw away the compiled shader, and the next tile built it again: 58 builds in three seconds.
Materials now stay in memory, and a test fails if the same shader is compiled twice.

**The iPhone that would not scroll.** All tests passed in Chrome, but on an iPhone nothing moved. WebKit applies a parent's touch restriction to everything inside it, including a list with its own scrolling.
I changed the layout and added a test that swipes in the iPhone simulator, in Safari and in the installed app. It puts the finger on a picture and on a label separately, because one of them worked while the other did not.

**One bad record that stopped the sync.** An emoji typed without a name produced an empty product id. The server rejected the whole request, and the phone kept sending it again and again.
Such input no longer reaches the queue: everything stored for sending has to pass the same checks the server makes.

**18 MB for one lemon.** All 3D models shared one cache version, so replacing a single model made every phone download the whole set. Each file now has its own version, and only the changed one is downloaded.

## Testing

Unit tests cover the rules and the server. End-to-end tests run in Chrome against the real server with a temporary database: lost connection, two people changing the same list, a photo taken offline, no WebGL, screens from 375 to 1280 px.
Touch and scrolling are checked separately in the iPhone simulator.

## Status

A web app (PWA) on a home server, in early use. A native iPhone app may follow if the list proves itself in daily shopping.

## Stack

JavaScript · three.js · Python · SQLite · Docker · PWA

## Credits

- Basket and part of the products: [Poly Haven](https://polyhaven.com/models), CC0.
- Food models under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), resized and partly recoloured: [Loïc Norgeot](https://sketchfab.com/3d-models/lowpoly-fruits-vegetables-d3be8fed96eb48be88b47bbe8d2951e1), [vertexgrocer](https://sketchfab.com/vertexgrocer), [Meerschaum Digital](https://sketchfab.com/meerschaumdigital), [ScanWOW.com](https://sketchfab.com/scanwow), [Rainbow](https://sketchfab.com/encoded01), [xaqior](https://sketchfab.com/xaqior), [plaggy](https://sketchfab.com/plaggy).
- 3D engine: [three.js](https://threejs.org/), MIT.
