# Filters

All lookup filters come in the format `<prefix>:<argument>` (e.g.: `u:Karanum`). Different filters should be separated by a space. Some filters allow multiple arguments, in which case they should be separated by a single comma without a space.

For the `u:` filter, it is possible to leave out the prefix and colon. For example, `Karanum` is the same as `u:Karanum`.

This is a list of all available filters:

Prefix | Description
--- | ---
`r` | Sets the filter radius, based on your current position.
`u`/`c` | Filters on these player names or other causes. Add `#` in front to filter on non-player causes (e.g.: `#sheep`, `#lava` or `#growth`). Multiple causes should be comma-separated.
`a` | Filters on this action types. See below for a list of action types. Accepts only a single action type. If this filter is not specified, a combination of `block` and `flow` will be used by default.
`i` | Filters to include only these blocks/items in the result. For Vanilla IDs, the "minecraft:" prefix may be omitted. Multiple IDs should be comma-separated.
`e` | Filters to exclude these blocks/items from the result. For Vanilla IDs, the "minecraft:" prefix may be omitted. Multiple IDs should be comma-separated.
`t` | Only shows log entries newer than the specified time. Time should be in "dhms" format (e.g.: `1d`, `5h` or `1d12h30m55s`).
`b` | Only shows log entries older than the specified time. Time should be in "dhms" format.

## Action Types
These are the action types that can be used with the `a:` filter:

- `block` - Shows all blocks that were placed and destroyed.
- `+block` (or `place`) - Shows all blocks that were placed.
- `-block` (or `destroy`) - Shows all blocks that were destroyed.
- `container` - Shows all items that were added to or taken from containers.
- `+container` (or `add`) - Shows all items that were added to containers.
- `-container` (or `remove`) - Shows all items that were taken from containers.
- `flow` - Shows all liquids that have flowed outwards.
- `chat` - Shows all chat messages sent by players.
- `command` - Shows all commands used by players.

## Special Filters
There are some filters that have special effects. These must be used without a prefix, unlike the filters listed above.

- `#global` - Ignores the default radius and performs the command on the entire world it is used in. **Use with care!** Requires the `adamantineshield.target.global` permission.

---

## Examples
These are some examples of commands that use filters to demonstrate how they can be used.

- `/ashield lookup Karanum t:1d r:20` - Shows all changes made by Karanum within 20 blocks in the last 24 hours.
- `/ashield lookup a:-container i:diamond,pixelmon:rare_candy` - Shows all Diamonds and Rare Candies (from the Pixelmon mod) that were taken from chests within the default radius.
- `/ashield lookup e:stone #global` - Shows all block changes that are not Stone in the entire world. This may produce enormous results, so be careful.
- `/ashield filter #enderman` - Filters all changes from the last lookup to only include those made by an Enderman.