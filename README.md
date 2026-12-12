# Godzilla Bedrock Add-on

Gojira Bedrock is a Minecraft Bedrock Edition add-on that introduces Godzilla, a massive boss monster built as a behavior pack. The giant kaiju spawns rarely on the overworld surface, hunts players and villagers, crushes nearby mobs with a stomp area attack, and unleashes an atomic-breath style ranged fireball burst, making it a challenging endgame boss encounter for survival worlds, adventure maps, and monster-themed servers.

## Install

1. The project is packaged as a `.mcaddon` file (the two folders are combined into one importable archive).
2. Open or double-click the `.mcaddon` file on any device running Minecraft Bedrock Edition (Windows, mobile, console where add-ons are supported). Minecraft will import the pack automatically.
3. Create or edit a world and enable the behavior pack under the Add-Ons / Behavior Packs section.
4. No experimental toggles are required — the add-on works without experimental features.

## Use

1. Natural spawning: set your world difficulty to **Hard**. Godzilla spawns rarely (weight 1) on the surface in any overworld biome, one at a time.
2. Direct summon: run `/summon enderdev:godzilla` to place Godzilla at your location at any difficulty.
3. Fight or flee: Godzilla targets players within 48 blocks and villagers within 32 blocks. Its melee attack deals 15 damage, its area attack damages and knocks back everything within 5 blocks every 2 seconds, and it fires bursts of 3 fireballs up to 40 blocks away.
4. Watch out: Godzilla has 500 HP, full knockback resistance, and is immune to fire, lava, drowning and fall damage. Ranged weapons and terrain advantages are strongly recommended.
5. Loot: on death it drops 2–5 netherite scrap, 4–10 diamonds and 3–6 fire charges, plus 100 experience points.
6. Godzilla is persistent and will not despawn on its own.

### Notes

- This add-on is **behavior-only**. No model, texture or sounds are included; Godzilla will appear with a default placeholder look unless you pair it with your own resource pack (geometry, texture and a client entity file referencing `enderdev:godzilla`).
- Requires Minecraft Bedrock Edition engine version 1.26.40 or newer.
- Balance values (damage, health, spawn frequency) may be tuned by editing the entity JSON in the behavior pack.

---

More Minecraft Bedrock add-on projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/f55bb0d4-79e8-49ac-899f-f59562d88d69?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=f55bb0d4-79e8-49ac-899f-f59562d88d69
