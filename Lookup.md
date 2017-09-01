# Lookup

There are two methods of performing a log lookup: the inspector and the lookup command. The inspector is only capable of checking a single block at a time, whereas the lookup command allows you to check a larger area at once, as well as specify filters to search for certain logs. Regardless of which method is used, the filter command can be used to further refine the lookup result.

You can hover over a lookup result to view additional information (currently only the coordinates, but this will include block data in future versions).

![Lookup info example](https://image.prntscr.com/image/_K-UiLwERNS32wrXv4azDg.png)

## Inspector

The inspector can be toggled with `/ashield inspector` (or `/as i` for short). When in inspector mode, the left and right mouse buttons can be used to perform a lookup on a single block. Filters can not be applied on the initial lookup.

**Left mouse button:** Checks the block change logs of the currently targeted block.

**Right mouse button:** Checks the block <u>in front of</u> the block that is currently targeted. When a container such as a Chest or a Furnace is targeted, it checks the inventory change logs of that container instead.

## Lookup Command

The lookup command can be used with `/ashield lookup` (or `/as l` for short), followed by a set of filters. This will check all logs in an area around you as specified by the filters. If no radius is specified in the filters, the default radius as set in the configuration file will be used.

Depending on the radius, the result of this command can be quite sizable. If many players are able to perform lookups, this can have an impact on the memory usage of the server. Always lookup responsibly!

A list of all available filters can be found on the [[Filters]] page.

## Lookup Filtering

After performing a lookup, sometimes there are too many logs, or they show a lot of blocks and players that are uninteresting. Do you perform a new lookup with different filters? Of course not!

AdamantineShield proudly presents the `/ashield filter` command (or `/as f` for short)! Use the filter command, followed by a set of filters, to remove all lines from your lookup result that do not match these filters!

A list of all available filters can be found on the [[Filters]] page.