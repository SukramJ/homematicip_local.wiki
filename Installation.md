# Installation

The new Homematic integration currently is available as a custom integration. It can either be installed manually, or using the [HACS](https://hacs.xyz/) integration. The latter method is preferred and what these instructions are based upon. Using HACS will also allow you to upgrade the integration later on. More detailed instructions can be found here: https://github.com/OpenCCU/OpenCCU/wiki/HomeAssistant-Integration

## Installing HACS

In case you don't have HACS installed already, follow [their instructions](https://hacs.xyz/docs/setup/prerequisites). Please be aware, that because of the way HACS works, it might take a while for the installation to complete / be useful due to the API-rate-limit of GitHub. It might take up to one hour for all the default repositories to be loaded.

## Installing Homematic(IP) Local for OpenCCU

Once HACS is operational, you can follow [these instructions](https://hacs.xyz/docs/faq/custom_repositories) to add the repository for this custom integration. The Repository URL to add is: `https://github.com/sukramj/homematicip_local`  
With the repositoy added, you can then download a specific version of the custom integration. Choose the latest version available. You'll be notified, that a restart is necessary to complete the process. Perform the restart (of Home Assistant) to finish the installation.

## Configuring Homematic(IP) Local for OpenCCU

After you have added the repository and installed the custom integration, you should be able to activate the integration just like any other integration via the Integrations-UI of Home Assistant. The name of the integration is `Homematic(IP) Local for OpenCCU`.

