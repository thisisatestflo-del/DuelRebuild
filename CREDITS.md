# Credits and licences

Licence files that came with a pack stay next to the pack's files. This list says where each
asset came from and what still needs checking before a public release.

## Models and animation

- **Characters**: "Fantasy Pawn Shape Character Pack v2" by TheRulerMeasure
  (https://therulermeasure.itch.io/fantasy-pawn-shape-character-pack), CC0. Twelve rigged
  characters with 58 animations each, in `assets/characters/`. The elves, Zuri, Kofi and Imani
  are built from these models in code (`scripts/fighter/character_looks.gd`).
- **Weapons and shields**: "KayKit: Fantasy Weapons Bits" by Kay Lousberg (kaylousberg.com), in
  `assets/weapons/models/` (see its `LICENSE.txt`). The scythe, pitchfork, shovel and crossbow
  scenes are from the Fantasy Pawn pack.

## Visual effects and shaders

- **Soft Toon shader**: by Francisco Cidade (fcidade.com), `assets/shaders/toon/`. The authorship
  is in the shader headers; the original zip had no licence file, so confirm the terms on the
  itch.io page before sharing a build widely. The shader was changed to use nearest-neighbour
  sampling with anisotropy, be two-sided, and convert vertex colours from sRGB to linear.
- **Retro pass shader**: `assets/shaders/retro_pass.gdshader`, from the author's earlier Rush Riot
  project.
- **Sky shader** (day / sunset / night sky with parallax clouds): `assets/shaders/sky_clouds.gdshader`
  and the noise textures in `assets/sky/`, from the author's VFX folder. No licence file came with
  it; confirm before sharing a build.

## Interface

- **Cursor icons** for the skill diamond: Kenney "Cursor Pack" (kenney.nl), CC0, in
  `assets/ui/icons/`.
- **Panel borders**: Kenney "Fantasy UI Borders" (kenney.nl), CC0, in `assets/ui/kenney/`.
- **Parchment menu background**: `assets/ui/parchment_frame.jpg` is a resized copy of a
  "grunge certificate with vintage ornamental frame" stock image. Its source and licence are not
  verified (the file name suggests a free-stock site that may require attribution). Replace or
  confirm it before a public build.
- **Fonts**: EB Garamond (SIL Open Font Licence, `assets/fonts/ebgaramond/OFL.txt`) for menus
  and names; Morris Roman Black (1001Fonts Free For Commercial Use licence,
  `assets/fonts/1001fonts-morris-roman-eula.txt`) for the round banners. Read the licence's
  clause on embedding fonts in a distributed game before shipping.

## Audio (prototype)

All audio is prototype material with unconfirmed licences: check before sharing a build outside
a closed demo.

- **Sound effects** (`assets/audio/sfx/`): from an RPG Maker sound kit, plus converted clips by
  Yodguard, Ejah Music, Floraphonic and freesound_community (the fireball and whoosh sounds).
- **Music** (`assets/audio/music/`): Fantasy RPG, Medieval and Pirate music packs
  (`fight_*`, `pirate_*`, `menu`, `select`) and the character theme tracks (MP3).
- **Hit, block, parry and weapon-draw sounds** (ssets/audio/sfx/hit, guard, parry, swap): from
  the Free Fantasy SFX Pack by TomMusic (tommusic.itch.io). Check the pack's licence on its page
  before shipping.
- **Sword whooshes** (ssets/audio/sfx/whoosh): two clips from the Sword Combat Sound Effects Pack (Hove Audio,
  free version). Check its licence before shipping.
- **Damage grunts** (`assets/audio/sfx/male/grunt`, `male/knockdown`): four clips from the Sword Combat Sound Effects Pack (Hove Audio,
  free version); see the licence note above.
- **Action grunts** (`assets/audio/sfx/male/effort`, `male/effort_heavy`): three clips from the same pack.
- **Female voice** (`assets/audio/sfx/female`): six clips from the Combat Female Voice Pack (FREE). Its licence
  is not confirmed; check before shipping.
