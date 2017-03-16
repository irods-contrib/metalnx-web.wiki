## Migrating from Metalnx 1.0.X to Metalnx 1.1.0

If you already have an instance of Metalnx up and running on your environment and want to upgrade it to the latest version make sure you read this note. There are some configuration parameters that have been added and are required by the application to work properly with microservices.

After downloading the Metalnx package and installing it, run `python /opt/emc/setup_metalnx.py`. This script will set up the environment for you. Well, in the particular case of migration, everything is already set up and your configuration files already have the correct values for your **current** environment.

However, there is a very important step in the script that deserves special attention when migrating Metalnx. The fifth step of the set up process, the script will ask whether or not you want to use your current set up. Make sure you answer ***no***.

```
[*] Executing config_existing_setup (5/13)
   - It will save your current installed of metalnx and will restore them after update
    * Detected current installation of Metalnx.
Do you wish to use the current setup instead of creating a new one? (yes, no) [no]:
```

By answering ***no***, the script will be forced to ask you the credentials once again, but most importantly, it will ***update*** your configuration files and they will now be compatible with the latest Metalnx version. 

***Do not worry about having to retype everything again, Metalnx keeps the values you last typed in, so you do not have to write things that you already have defined before.***


## Setup iRODS Negotiation
Before running the Metalnx set up script, you need to make sure your iRODS negotiation paramaters are correct.

By default, iRODS is configured as `CS_NEG_DONT_CARE` in the `core.re` file, which means that the server can use SSL or not to communicate with the client. `CS_NEG_REQUIRE` and `CS_NEG_REFUSE` can be also used. `CS_NEG_REQUIRE` means that iRODS will always use SSL communication while `CS_NEG_REFUSE` tells iRODS not to use SSL at all.

If you do not want to use any SSL communication, before installing Metalnx we need to set the negotiation type on the grid to `CS_NEG_REFUSE`. If you want to use SSL, you can leave iRODS set to `CS_NEG_DONT_CARE` or `CS_NEG_REQUIRE`. Metalnx is always set to `CS_NEG_DONT_CARE`, so it will use SSL when required by iRODS.

You can change the negotiation paramater in iRODS by either 1) changing the core.re file directly or 2) creating a new file and then adding this file to the rule base set section in the server_config file.

1. Changing `core.re`

Open the `core.re` file under `/etc/irods/` and replace `acPreConnect(*OUT) { *OUT="CS_NEG_DONT_CARE"; }` with `acPreConnect(*OUT) { *OUT="CS_NEG_REFUSE"; }`.

2. Creating a new rule file

Go to `/etc/irods/` and create a new file named `ssl_negotiate.re`. Open the `ssl_negotiate.re` file, type `acPreConnect(*OUT) { *OUT="CS_NEG_REFUSE"; }` and save it. Now, open the `server_config.json` file and add a new entry to the `rule_base_set` section. It should look like:

```javascript
"re_rulebase_set": [
	{
		"filename": "ssl_negotiate"
	},
	{
		"filename": "core"
	}
]
```

**Just remember that once you modify this negotiation parameter to `CS_NEG_REFUSE` iRODS will never use SSL. If this is not the desired behaviour, check out the iRODS documentation to set up a grid with SSL.**