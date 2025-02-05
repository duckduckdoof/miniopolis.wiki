This document is intended to be a "master list" of features desirable for the game. This will include the core mechanics/features, and further desired mechanics/features to be added to the development roadmap.

# Core Features

Miniopolis is intended to be a blend between Micropolis (Sim-City) and Factorio. We want to start with a small, manned development, and build outwards, gathering resources and using them to make our development larger. The following are core features for the game:

* 2-D world space
* real-time environment, with set interval of time as "months" (for resource costs from tiles)
* Manpower, Food, Water, Power, Wood, Metal, Rock resource types
* Pulling any resource is at a rate specified by the tile type
* Certain tiles require connection to resource providers (ex: housing needs connection to food, water)
* Expansion can only happen adjacent to foundation tiles (which cost resources); i.e. - you cannot just build anywhere on the map
* Tiles can be upgraded to increase capacity/throughput, but at a steep cost (tradeoff between horizontal/vertical space)
* Ground resources have a limited supply
* Placing tiles of any kind require them to have been made by a factory. Factories can only produce one tile type at any given time.

# Tile Types

## Environment Tiles

Environment tiles represent the initial game world, before any development is made by the player.

### Ground

Ground tiles represent bare, but potential area for developmental growth. A player cannot place structural tiles unless the ground is first covered by a Foundation Tile.

### Water

Water can be used two ways:

* Hydro Power (by placing a Hydro Power tile on water): used for distributing power to your structures.
* Pumping (by placing a Junction tile on water): used for distributing water to structures which need it (i.e. - Crops, Houses)

### Trees

Trees can be used to harvest wood resources, using a Sawmill tile.

### Rocks

Rocks can be used to harvest rock resources, using a Quarry tile.

### Metals

Metals can be used to harvest metal resources, using a Mine tile.

## Structural Tiles

Structural tiles are tiles placed which expand your development and harvest resources.

### Foundation

Foundations must be placed on Ground tiles before any other structural tiles are placed. *Foundations can only be placed adjacent to other foundations*. Foundations can be placed on water tiles; this creates a bridge structure. When a foundation is placed on an environment tile, the tile, and any resource on it, is now *workable*.

### Junction

A Junction is a catch-all structure for connecting structures to resources such as water, power, food, etc. A junction can transport multiple resources types between structures. Note, two adjacent structures have inherent connection as if they were connected by a junction. Junctions placed on water (without a Hydro Power Tile adjacent) act as pumps, and supply water at a rate per unit time.

### Hydro Power

Hydro Power tiles must be placed on workable water tiles. These can provide power at a rate per unit time, and can be connected to other structures via Junctions. They must be manned by X manpower.

### Crop Field

Crop Fields must be placed on workable ground tiles. These provide food resources at a rate per unit time, store their food resources, and can be connected to other structures via Junctions. They must be manned by X manpower.

### Sawmill

Sawmills must be placed on workable Tree tiles. These provide wood resources at a rate per unit time, and can be connected to other structures via Junctions. They must be manned by X manpower.

### Mine

Mines must be placed on workable Metal tiles. These provide metal resources at a rate per unit time, and can be connected to other structures via Junctions. They must be manned by X manpower.

### Quarry

Quarries must be placed on workable Rock tiles. These provide rock resources at a rate per unit time, and can be connected to other structures via Junctions. They must be manned by X manpower.

### Storage

There are multiple storage-type tiles:

* Silos (for metals, rocks, wood)
* Crop Fields (which produce food and store it)
* Capacitors (for power)
* Water Towers (for water)

These tiles hold up to a maximum amount of a given resource; upon maxing out their capacities, they will no longer accept resources from connected structures, and connected producers will stop yielding resources.

### Factory

Factories are needed to make any structure, and each structure has a recipe of basic resources necessary for crafting. A factory must be connected to the resources it needs to make them, and a single factory can only make a single structure at a time. Building structures takes both manpower and time (expressed in rates).

# Future Features

* Underground, where metals/rocks are abundant (but require special structures to keep cave-ins from happening); would require special tile to allow the player to connect their development to underground.
* Moving entities on the map (like animals for food)
* Natural Disasters (each with their own affects/movement)
* Alternate energy forms (solar, wind, nuclear)
* Fog-of-war (adds risk to exploration)
* Damage + Upkeep costs (or penalties for "bad placement" of tiles)