# LD2410 Tuner

Tune your LD2410 radar zone by zone. Full guide with pictures: https://bobnode.com.au/ld2410-tuner/

## Use it
1. Turn on **Show in sidebar** on the Info tab and press **Start**.
2. Click **LD2410 Tuner** in the sidebar and pick your sensor from the list.
3. Turn on engineering mode if the card asks. The noise bars start moving.
4. Leave the room and press **Record empty room** (60 s). Come back and press **Apply suggested**. **Undo** puts the old values back.
5. Fine-tune by dragging each zone's orange set point: down if it misses you, up if it triggers on its own.
6. Turn engineering mode off when you're done. You can stop this app too; the settings stay in the sensor.

## What your sensor needs
ESPHome `ld2410` with the g0–g8 move/still **threshold** numbers, the g0–g8 move/still **energy** sensors
(not `internal: true`) and the **engineering mode** switch. Every SenseNode is set up this way.

Tip: keep the energy sensors out of the database:
```yaml
recorder:
  exclude:
    entity_globs:
      - sensor.*_g?_move_energy
      - sensor.*_g?_still_energy
```

## Privacy
The app is a web page served inside your Home Assistant. It uses your own logged-in Home Assistant session and sends nothing anywhere else.
