# Commands

The main command for AdamantineShield is `/ashield`, but the alias `/as` is available to save time.

Command parameters shown in `<>` are required, parameters shown in `[]` are optional.

## Lookup Commands

### /ashield inspect
* **Aliases:** `i`
* **Permission:** `adamantineshield.use.lookup`
* **Usage:** `/ashield inspect`
* **Description:** This toggles the inspector, causing left and right mouse clicks to lookup the logs of the block you interact with. Refer to the [[Lookup]] page for more information.

### /ashield lookup
* **Aliases:** `l`
* **Permission:** `adamantineshield.use.lookup`
* **Usage:** `/ashield lookup <filters>`
* **Description:** Performs a lookup with the specified filters from your current location. Refer to the [[Lookup]] page for more information, and the [[Filters]] page for a list of available filters.

### /ashield filter
* **Aliases:** `f`
* **Permission:** `adamantineshield.use.lookup.filter`
* **Usage:** `/ashield filter <filters>`
* **Description:** Applies the specified filters on your last lookup result, relative to your current location, to refine the results. Refer to the [[Filters]] page for a list of available filters.

### /ashield page
* **Aliases:** `p`
* **Permission:** `adamantineshield.use.lookup`
* **Usage:** `/ashield page <page>`
* **Description:** Navigates to the specified page of your last lookup result.

### /ashield nextpage
* **Aliases:** `next`
* **Permission:** `adamantineshield.use.lookup`
* **Usage:** `/ashield nextpage`
* **Description:** Navigates to the next page of your last lookup result.

### /ashield prevpage
* **Aliases:** `prev`
* **Permission:** `adamantineshield.use.lookup`
* **Usage:** `/ashield prevpage`
* **Description:** Navigates to the previous page of your last lookup result.