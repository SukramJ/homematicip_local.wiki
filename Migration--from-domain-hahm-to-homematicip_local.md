# Introduction

The development of the new HomeMatic / IP / Wired integration has reached a stable state. Therefore we are preparing the code to eventually be merged into Home Assistant some day. This however comes with a breaking change for our existing testers. Until now the Home Assistant _domain_ that has been used was `hahm`, as there was no decision on what the final domain should be when development has started. We now have decided to stick to `homematicip_local`.

Starting with version `1.0.0` of the custom component, `homematicip_local` will be the new domain.

The breaking change is necessary because:
- all entities and devices need an update of their domain (`hahm` -> `homematicip_local`)
- SysVars and Heating Groups will get new unique IDs to match the requirements of Home Assistant

It is not planned to change this in the future. As a result there should not be any breaking change of this kind further down the road when the integration finally gets added to the Core.

We are now starting to promote this integration as the preferred solution to integrate HomeMatic / IP / Wired into Home Assistant. The old integration will be deprecated eventually.

We apologize for this inconvenience. But to minimize frustration among the users, it seems the most reasonable path to perform this change while the user base for the new integration is still rather small.

Of course we thank all our testers that have provided us with valuable feedback and bug reports. Without you this new integration could not have become what it is now.

# Performing the migration

## Option 1 (Simpler, but this is a fresh installation of the component)
* Create and download Home Assistant Backup
* Users of [unignore](https://github.com/danielperna84/hahomematic/blob/devel/docs/unignore.md) should make a copy of their file.
* Delete Integration
* Go to HACS and update Homematic(IP) Local
* Do the following in your config directory:

  * Delete old custom_homematic folder `custom_components/hahm`:

    or execute `rm -Rf custom_components/hahm`

  * Delete old cache folder `hahm`:

    or execute `rm -Rf hahm`
* Restart Home Assistant
* Add Integration
* Check and reconfigure your scripts, automations, ...
* If you use blueprints you need to [update](https://github.com/danielperna84/custom_homematic/tree/devel/blueprints/automation) them too.


## Option 2 (Advanced. Will migrate the component without reinstalling)
This option will migrate the component without reinstalling. That should preserve automations and scripts.


Read these steps carefully **before** you start. If you don't know what is meant by each bulletpoint use Option 1. 

* Create and download Home Assistant Backup
* Users of [unignore](https://github.com/danielperna84/hahomematic/blob/devel/docs/unignore.md) should make a copy of their file.
* Activate all Sysvars in Home Assistant (filter for sv_, will be deleted later)
* Go to HACS and update Homematic(IP) Local

### Please be aware that changing the registry files directly (even with the sed command) is not officially supported by HA. In busy HA installations the files may be rewritten quite often from cache, so the changes might be lost again. Please make sure to instantly restart HA after the sed commands (e.g. with ha core restart) and check that the files do not contain "hahm" any more after the migration. If they do, you were probably not fast enough. To avoid strange side effects you need to restore your backup and try again.

* Go to the command line and execute the following commands in your config directory. If you are using the Terminal Addon switch to folder `/config`.
  Don't edit files in .`storage` folder manually.
  * Delete old custom_homematic folder:

    `rm -Rf custom_components/hahm`

  * Delete old cache folder:

    `rm -Rf hahm`

  * Replace entries in config_entries from hahm --> homematicip_local:

    `sed -i "s/hahm/homematicip_local/g" .storage/core.config_entries`

  * Replace entries in device_registry from hahm --> homematicip_local:

    `sed -i "s/hahm/homematicip_local/g" .storage/core.device_registry` 

  * Replace entries in entity_registry from hahm --> homematicip_local:

    `sed -i "s/hahm/homematicip_local/g" .storage/core.entity_registry `

  * Replace entries in config files from hahm --> homematicip_local:

    `sed -i "s/hahm/homematicip_local/g" *.yaml `


* Restart Home Assistant
* Go to the integrations entities view and filter for sv_. Mark all entities and click on remove entities. This will remove the old (deletable) sysvars

* On the integrations view you might see an additional integration for your CCU. Do nothing with this entry for now.
Click configure on your already configured integration, go thrugh the pages and click on save.

* Restart Home Assistant. The additional integration should now be gone.

* Check and reconfigure your scripts, automations, ... . Only minor issue are expected here, because the used device_id has not changed.
* If you use blueprints you need to [update](https://github.com/danielperna84/custom_homematic/tree/devel/blueprints/automation) them too.
