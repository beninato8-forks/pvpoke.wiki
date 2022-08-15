The _gamemaster_ refers to the JSON files that contain Pokemon, move, and other game data for PvPoke's resources.

## Gamemaster Files

The primary JSON files loaded by the project are `data/gamemaster.json` and `data/gamemaster.min.json`. The project uses the minified version by default. If the hostname includes "localhost", the project uses the non-minified version.

The files above are compiled from separate JSON files for each category of data. These are located in the `data/gamemaster` directory. These files include:

* `base.json` contains the base data structure into which all other JSON data is inserted. It includes basic game settings, ranking scenario settings, Pokemon tags, Pokemon traits, generation definitions, and the list of current Shadow Pokemon.
* `formats.json` contains data that defines which formats and metas appear in the Rankings, Team Builder, and Multi-Battle dropdowns. This file does not contain cup rules data (see below).
* `moves.json` contains all Fast Move and Charged Move game data.
* `pokemon.json` contains all Pokemon game data, including base stats, types, moves, tags, and more.
* The `data/gamemaster/cups` directory contains cup rule files for each cup. The contents of each file placed in this directory is compiled into `gamemaster.json`. The `data/gamemaster/cups/archive` directory contains the cup rule files for inactive cups. These are not compiled into `gamemaster.json` but exist for fast reference and can be moved into the active cup directory.

These files are separated to help maintain the game data and make searching for specific data entries easier.

## GameMaster.js

The `GameMaster.js` script is loaded on almost all pages and contains methods to load and interact with the gamemaster files above. It is a singleton object (only one instance of it can exist at a time) and this instance can be globally access through `GameMaster.getInstance()`. It is usually assigned the variable name `gm` for shorthand.

In addition to its normal utility functions, `GameMaster.js` also contains developer functions to help maintain the gamemaster files above. These functions include:

* `generateDefaultIVs()` generates default IV combinations for each Pokemon entry. Default IVs are calculated with specific IV floor and rank parameters defined in the function. They are calculated for each league, and for classic formats for Ultra League and Master League. This function outputs an updated version of `pokemon.json` in the developer console.
* `updateShadowStatus()` creates new entries for each Shadow Pokemon listed in the `shadowPokemon` array of `base.json`. It outputs an updated version of `pokemon.json` in the developer console.

Both of these functions can be triggered from the Developer Panel.
