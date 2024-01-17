# Introduction

The migration from the [Core Integration](https://www.home-assistant.io/integrations/homematic/) to the [Custom Component](https://github.com/danielperna84/custom_homematic/) will require some manual steps. The biggest challenge is, that the entities for your devices will have different names. The exact steps might be dependent on your current setup. You can find a discussion on this topic here: https://github.com/danielperna84/hahomematic/discussions/881:

# Migration

Taken from the topic mentioned above, a possible solution for a clean migration requires the following steps:

1. Delete the legacy integration and all orphaned entities left over in HA (restart HA multiple times to find all)
1. Take the time now to go into your Homematic UI and tune the naming of all devices here. Find a systematic naming so all devices follow the same pattern. Mine are generally names from big to small: `Bedroom ceiling light` or `Livingroom lightswitch entrance`. Avoid special characters (like the German `äöüß`)
1. Set up the new HA integration and check that all devices/entities are named to your satisfaction
1. Go through your automations and dashboards to see what needs to be updated to match the new devices. Not only because of names, but also to address changed behavior, e.g. of thermostats.

The process will take about 1-2 hours. But this depends on the amount of devices you have, and can therefore also take more or less time to complete.