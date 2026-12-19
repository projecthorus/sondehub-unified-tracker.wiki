This page describes recent changes made to the SondeHub ('professional') Tracker.

The [commit history](https://github.com/projecthorus/sondehub-tracker/commits/main) for this repository is the 'source of truth' of what has changed in the code, though the sections below attempt to describe the changes in easier to understand terms!

If you encounter issues with the tracker, please either [raise an issue](https://github.com/projecthorus/sondehub-tracker/issues) on this repository (preferred), or contact us at support@sondehub.org.

### 2026-12-19 - Migration to SondeHub-Unified-Tracker
We have merged the code bases for SondeHub Pro and SondeHub Amateur. This means that if we fix a bug or introduce a feature we often need to update both. Over time they've drifted apart making changes harder to make across both. 

For the most part things should act and feel the same, however there will be a few differences:

* **PRO** Skew-T tab has been removed and replaced with our dedicated skew-t page via the Skew-T button in the sonde list
* **PRO** Recovery tab has been removed. Recoveries are now done via clicking the "Found" button on the balloon information panel (near plots, share and skew-t buttons). This will take you to the [dedicated found page](https://sondehub.org/found/).
* **PRO** Show Horizon Rings option returns. Horizon rings are now shown on all radiosondes.
* **AMATEUR** Additional North American weather overlays.
* **PRO** Recovery leader board has been removed. This caused some antisocial behavior that was not representative of the community. See also [Radiosonde Recovery Etiquette](https://github.com/projecthorus/sondehub-unified-tracker/wiki/Radiosonde-Hunting-Etiquette)
* Handle wrapping over the anti-meridian better (important for floating balloons).
* Smoother scrolling (note that if you used a pinching gesture, this might result in a slow zooming feeling, try instead using two finger scrolling gesture instead)

### 2026-03-25 - 'Live' Recovery Updates
* Radiosonde recovery reports now update on the map as soon as they are submitted. Note that reports from radiosondy.info will take longer to appear, as these are only periodically requested.
* Updates to the recovery reporting tab, including a link to the new sondehub.org/found recovery reporting page, and a link to some guidance on the use of the 'Planned recovery' option.

### 2026-02-07 - Horizon Rings Changes
* Horizon Rings are now only displayed for the currently selected radiosonde (last clicked, either on the map, or on the list).
* The "Show Horizon Rings" option has been removed from the settings tab.

We made these changes because the map was getting far too cluttered with horizon rings enabled and we figured that having the one sonde's horizon rings show up would probably be fine... let us know what you think!

### 2023-08-23 - Major Behavioural Change - Frustum Culling 
This is a fairly major change which helps reduce the cost of operating SondeHub, and also helps improve client performance.

The Patreon post (publicly accessible) [available here](https://www.patreon.com/posts/frustum-culling-87370094) describes the changes in detail, but the major behavioural differences you will note are:
* At higher (wider) zoom levels you will only see the rough location of radiosondes, as well as newly seen radiosondes. You will also see a message saying to zoom in to get live data.
* After zooming in, you will start to get live position data for the sondes within the field of view.
* Radiosonde tracks will no longer by shown by default, but can be enabled by selecting a radiosonde on the map. Multiple radiosondes can be selected.

In addition to the frustum culling changes, we have also:
* Made the launch site and receiver markers become smaller as you zoom out, reducing clutter on the map (remember you can also disable these markers in settings!).
* A popup will appear if there is a newer version of the SondeHub-Tracker website available, prompting you to reload the page.