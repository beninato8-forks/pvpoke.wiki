PvPoke's Rankings and Team Builder rely on two key data structures, cups and formats.

* A _cup_ contains a specific set of rules that define which Pokemon are eligible. Cup data is stored in `data/gamemaster/cups` directory in individual JSON files. Cup data is league agnostic - they can take place in any league.
* A _format_ includes a league CP and a cup name that refers to the cup data described above. Format data is stored in `data/gamemaster/formats.json`.

## Cup Data Structure

A cup JSON object can contain the following properties and values. You can quickly create a cup JSON object by with Custom Rankings feature's Import/Export Settings.

### name
Lowercase string used as a cup ID in formats and URLs. The cup name must contain alphanumeric characters only.

### title
String displayed in the UI, only visible in the Custom Rankings advanced settings.

### include
Array of filter objects that define Pokemon eligibility. A Pokemon must match all `include` filters to be eligible, or be explicitly listed in an `id` filter.

A filter object has the following properties:

* `filterType` - A string defining the type of filter. Common values include `type`, `id`, and `tag`. A full list of filters can be found on the Custom Rankings page.
* `values` - An array of values for the filter.
* `includeShadows` (optional) - A boolean for the `id` filter that defines if the filter includes Shadow versions of the listed Pokemon. This value is `false` by default for `include` filters and `true` by default for `exclude` filters.

### exclude
Array of filter objects that define excluded or banned Pokemon. A Pokemon is excluded if it matches any `exclude` filter. See above for filter object properties.

### levelCap (optional)
Integer with default value of `50`. This value can be set to `40` for classic cups. `40` and `50` are the only supported values.

### partySize (optional)
Integer with default value of `6`. Supported values are `3` for GO Battle League cups, and `8` for show 8 ban 2 formats. This value is used by the Train feature to disable the "Tournament (6v6)" mode for these cups. It is also used by the Team Builder to set the default team size to `8` for cups with a `partySize` value of `8`.

### restrictedPicks (optional)
Integer that defines the number of restricted Pokemon allowed on a team.

### restrictedPokemon (optional)
Array of Pokemon ID's that defined a cup's restricted Pokemon. Shadow Pokemon don't need to be explicitly listed.

### tierRules (optional)
An object that defines points and eligibility in tier-based formats. This object has the following properties:

* `max` - Integer maximum number of points allowed on a team.
* `floor` - Integer point value for Pokemon that are eligible in the cup but not defined in a tier (ie the lowest tier).
* `tiers` - Array of tier objects that define points and eligibility per tier.

A `tier` object has the following properties:

* `points` - Integer value for the point cost of a Pokemon in the tier.
* `pokemon` - Array of Pokemon ID's. Shadow versions of the listed Pokemon are automatically included in point calculation and don't need to be explicitly listed.