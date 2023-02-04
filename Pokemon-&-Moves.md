PvPoke's data for Pokemon stats and moves can be found in `data/gamemaster/pokemon.json` and `data/gamemaster/moves.json`.

## Pokemon Data Structure

`pokemon.json` contains a list of JSON objects, each which corresponds to a specific form of a Pokemon. 

 - `dex` is the number of the Pokemon in the Pokedex
 - `speciesId` is the internal name.
    - Multiple species can have the same `dex` number, but their `speciesId` will be different, like `giratina_origin` and `giratina_altered`
 - `speciesName` is the display name.
 - `baseStats` is an object that contains entries for `atk`, `def`, and `hp`, which correspond to the attack, defense, and stamina values for the species of Pokemon.
 - `types` is a list of 2 strings. These correspond to the type of the Pokemon (lowercase). If the Pokemon only has one type, the second should be `"none"`.
 - `fastMoves` contains all the fast moves a Pokemon can learn. It is an array of strings that correspond to a `moveId` found in `moves.json`. 
 - `chargedMoves` contains all the charged moves a Pokemon can learn. It is an array of strings that correspond to a `moveId` found in `moves.json`. 
 - Moves that require an elite tm are in the `eliteMoves` list, no matter if they are fast or charged.
 - Moves that are not possible to get even with an elite TM (such as `Bullet Seed` on Lileep) are found in the `legacyMoves` list, no matter if they are fast or charged.
 - `defaultIVs` is an object containing default values level and attack/defense/stamina ivs for different league CPs.
 - `released` is if a Pokémon should be included in the rankings, as there are unreleased Pokémon that we know the stats for.
 - `level25CP` is used to determine if the Pokémon has access to the charged move `RETURN`, as purifying sets the level to 25.
   - The Pokémon must also have the tag `shadoweligible` for this.
 - `searchPriority` determines where a Pokémon is placed when searching. Higher means it will show up first.
 - `buddyDistance` is how many KM you must walk with the Pokemon as your buddy to get a candy.
 - `thirdMoveCost` is how much stardust is required for unlocking a second charged move.
 - `family` contains an object with a family `id` and a list of `evolutions` for the Pokemon.
 - `tags` can be used for filtering custom rankings / searching
    - These include tags like `regional`, `legendary`, `starter`, and `mega`.

### Example Pokemon Object

```json
{
    "dex": 150,
    "speciesName": "Mewtwo",
    "speciesId": "mewtwo",
    "baseStats": {
        "atk": 300,
        "def": 182,
        "hp": 214
    },
    "types": ["psychic", "none"],
    "fastMoves": ["CONFUSION", "PSYCHO_CUT"],
    "chargedMoves": ["FLAMETHROWER", "FOCUS_BLAST", "HYPER_BEAM", "ICE_BEAM", "PSYCHIC", "SHADOW_BALL", "THUNDERBOLT", "PSYSTRIKE"],
    "tags": ["legendary", "shadoweligible"],
    "defaultIVs": {
        "cp500": [4.5, 12, 15, 15],
        "cp1500": [13, 8, 14, 11],
        "cp2500": [22, 4, 13, 10]
    },
    "level25CP": 2641,
    "eliteMoves": ["PSYSTRIKE", "SHADOW_BALL", "HYPER_BEAM"],
    "buddyDistance": 20,
    "thirdMoveCost": 100000,
    "released": true
}
```

## Moves Data Structure

`moves.json` contains a list of JSON objects, each which corresponds to a specific move. 

 - Each entry corresponds to either a fast move or a charged move.
 - `moveId` is the internal name of the move. It does not include the `_FAST` that the real gamemaster uses.
 - `name` is the value displayed to users for the move.
 - `type` is the type of the move (water / grass / fire / etc)
 - `power` is how much damage the move does per use.
 - `energy` is how much the move costs to use. This is 0 for fast moves.
 - `energyGain` is how much energy per use a fast move generates. It is 0 for charged moves.
 - `cooldown` is the number of milliseconds a move takes. All charged moves are 500 (1 turn = 0.5 seconds).
 - `buffs` is an array for attack or defense stage increases or decreases.
 - `buffTarget` is `"opponent"` or `"self"` defending on who the status effects are for.
 - `buffApplyChance` is a string that corresponds to the probability for a buff to happen. 0 is a 0% chance, 1 is 100% chance.
 - `archetype` is a category for the move, like "Spam/Bait" or "Fast Charge"
 - `abbreviation` is an option override for how to abbreviate the move. The default is to concatenate the first letter of each word in `moveId` split by `_`.

### Example Charged Move Object

```json
{
    "moveId": "SUPER_POWER",
    "name": "Superpower",
    "type": "fighting",
    "power": 85,
    "energy": 40,
    "energyGain": 0,
    "cooldown": 500,
    "buffs": [-1, -1],
    "buffTarget": "self",
    "buffApplyChance": "1",
    "archetype": "Self-Debuff Spam"
}
```

### Example Fast Move Object

```json
{
    "moveId": "SHADOW_CLAW",
    "name": "Shadow Claw",
    "type": "ghost",
    "power": 6,
    "energy": 0,
    "energyGain": 8,
    "cooldown": 1000,
    "archetype": "Multipurpose"
}
```