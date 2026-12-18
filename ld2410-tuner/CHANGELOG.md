## 1.1.3
- Tuner v2.3.0: colour key under the radar picture (quiet / close to triggering / triggering / no signal / someone detected), and a "Questions or ideas?" link to bobnode.com.au.
- The tuner and app versions are now stamped into the start page when the app is built, so an update can never show an old tuner.

## 1.1.2
- Tuner v2.2.0: a ? help button that explains every part and how to use it, an (i) next to Load, and in simple mode a note when the radar sees nobody.

## 1.1.1
- Fix: the app could keep serving the old tuner (v2.0.0) from the Docker or browser cache. Each release now fetches its own tuner version.

## 1.1.0
- Simple mode: works with any ESPHome LD2410, no code changes. Without the g0-g8 energy sensors the tuner builds the zone bars from the overall moving/still energy + distance, and Auto-tune raises the zones that trigger in an empty room (card v2.1.0).

## 1.0.0
- First release: the LD2410 Tuner (card v2.0.0) as a Home Assistant app with its own sidebar page.
