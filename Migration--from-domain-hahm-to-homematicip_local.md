@danielperna84 Add some motivational words here why this step is necessary.



Why is that necessary:
- all entities and devices need an update of their domain (hahm --> homematicip_local)
- SysVars and HeatingGroups will get new unique_ids to match the demand of HA team.


## Option 1 (Simpler, but this is a fresh installation of thi component)
* Create and download HA Backup
* Delete Integration
* Goto HACS and update Homematic(IP) Local
* Do the following in your config directory:
  * Delete old custom_homematic folder `custom_components/hahm`:

    or execute `rm -Rf custom_components/hahm`

  * Delete old cache folder `hahm`:

    or execute `rm -Rf hahm`
* Restart HA
* Add Integration
* Check and reconfigure your scripts, automations, ...


## Option 2 (Advanced. Will migrate the component without reinstalling)
This option will migrate the component without reinstalling. That should preserve automations and scripts.


Read this steps carefully **before** starting. If you don't know what is meant by each bulletpoint use Option 1. 

* Create and download HA Backup
* Activate alle Sysvars in HA (filtern for sv_, will be deleted later)
* Goto HACS and update Homematic(IP) Local

* Goto to command line and execute the following  commands in your config directory. Don't edit files in .`storage` folder manyually.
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


* Restart HA
* Goto integration's entities view and filter for sv_. Mark all entities and click on remove entities. That will remove the old (deletable)  sysvars

* On integrations view you might see an additional integration for your CCU. Do nothing with this entry for now.
Clock configure on your already configured integration, go thru the pages and click on save.

* Restart HA. The additional integration should be gone now afterward.

* Check and reconfigure your scripts, automations, ... . Only minor issue are expected here, because the used device_id has not changed.