# Lookup

There are two methods of performing a log lookup: the inspector and the lookup command. The inspector is only capable of checking a single block at a time, whereas the lookup command allows you to check a larger area at once, as well as specify filters to search for certain logs. Regardless of which method is used, the filter command can be used to further refine the lookup result.

## Inspector

The inspector can be toggled with `/ashield inspector` (or `/as i` for short). When in inspector mode, the left and right mouse buttons can be used to perform a lookup on a single block. Filters can not be applied on the initial lookup.

**Left mouse button:** Checks the block change logs of the block that is currently targeted.

**Right mouse button:** Checks the block in front of the block that is currently targeted. When a container such as a Chest or a Furnace is targeted, it checks the inventory change logs of that container instead.

## Lookup Command

The lookup command can be used with `/ashield lookup` (or `/as l` for short), followed by a set of filters.