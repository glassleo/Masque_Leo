# Masque: Leo
Previously known as "Masque: Newsom".

A simple and sleek skin for [Masque](https://github.com/SFX-WoW/Masque).

![Preview image](https://cdn-wow.mmoui.com/preview/pvw56604.png)

Recommended Gloss setting: ``#ffffff`` (white) with 70% alpha

Contains two Masque skins:
- **Leo**, recommended for Action Bar Buttons
- **Leo Outline**, recommended for Buffs, Debuffs and Bag Buttons

Also contains a matching skin for [XLoot](https://github.com/Xuerian/XLoot)

Releases can be downloaded from:

- [CurseForge](https://www.curseforge.com/wow/addons/masque-leo)
- [GitHub](https://github.com/glassleo/Masque_Leo/releases)

## Releasing

Use **Actions → Release → Run workflow** to build a preview without publishing.
Download the preview artifact and extract the inner `Masque_Leo.zip` into `Interface/AddOns`.

To publish, push a new numeric tag such as `12.1.7` (no leading `v`).
The workflow stamps the tag into the packaged TOC and both Lua skins, then creates
a GitHub release with generated notes and an installable ZIP. Preview builds use
`0.0.0`. Update the supported Interface numbers in the source TOC separately.

To also publish to CurseForge project 431247, add a CurseForge upload token
as the repository Actions secret `CURSEFORGE_API_TOKEN` before pushing the tag.
Without the secret, only GitHub receives the release.
