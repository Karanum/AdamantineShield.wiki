# Getting Started

## Installation

To install AdamantineShield, download the plugin from the [Releases page](https://github.com/Karanum/AdamantineShield/releases) (recommended version is 0.2.0 for MC 1.10.2) and place it in the mods folder of your server. 

Upon starting the server, AdamantineShield will generate the configuration file and a local H2 database. Stop the server and edit the configuration file as needed. Visit the [[Configuration]] page for more information on how to do this.

If a remote database will be used for storing the logs, it is safe to remove the "database" folder in the configuration folder.

---

## Usage

First, set the permissions for all players that should have access to the AdamantineShield commands. The following wildcard permissions can be used to make the permission setup easier:
* `adamantineshield.use.lookup` - for the lookup/inspector commands.
* `adamantineshield.use.rollback` - for the rollback commands. **(Currently not yet implemented)**
* `adamantineshield.admin` - for powerful administrative commands, such as database purging.

Check the [[Commands]] page for a full list of commands and their respective permissions.

For an in-depth explanation about lookups, refer to the [[Lookup]] page.