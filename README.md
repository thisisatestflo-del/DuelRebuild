# The Duel (Rebuild)

A fresh build of the duel fighter, done piece by piece. Open `project.godot` in Godot 4.7 and press F5.

## Carried over unchanged from DuelPrototype_DynamicCamera
- `scripts/duel_camera.gd`: the dynamic three-quarter battle camera
- `scripts/ground_follow.gd` + `shaders/infinite_grid.gdshader`: the stage (infinite grid floor)
- `scripts/lifebar.gd`, `scripts/hud.gd`: Tekken-style lifebars, timer, round pips, banners
- `scripts/match_manager.gd`: rounds, 60 s timer, KO and time-up
- The input map in Project Settings

## New
- `scripts/fighter.gd`: the fighter's state machine (a pill for now). Step 2 = movement. Its outside
  (signals, meters, `locked`, `reset_state`, `reset_position`) is what the camera, HUD and rounds
  rely on. Every rule runs on physics ticks. `CANCELS` at the top says what each state may cancel into.
- `scripts/dummy_controller.gd`: the opponent stands still; T makes it wander. Replaced by the AI later.
- `scripts/character_data.gd`: placeholder (name only). Characters are rebuilt later.
- No menus yet. The game boots straight into the duel.

## Controls right now
| Action | Gamepad | Keyboard |
|---|---|---|
| Move (you face where you run; standing still you face the opponent) | Left stick | WASD |
| Sprint: burst, then holds until you let go of the stick | L3 | Ctrl |
| Jump. Second press in the air: with a direction = air dash, neutral = double jump (one per jump) | A | Space |
| Dodge in the direction you flick (i-frames, faces the opponent) | Right stick | Arrow keys |
| Light attack | X | J |
| Medium attack | Y | K |
| Heavy attack | B | L |

The label over each pill shows its state and speed (m/s). The pill turns light blue while invulnerable.
R restarts the match, Backspace resets positions, T makes the opponent wander,
I / M / P toggle invincible, infinite mana and the timer pause.

## Movement tuning (Fighter in the Inspector)
Ground: run_speed 7. Sprint: burst 14 easing to 11 over 0.25 s. Jump: ~1.8 m, running and sprinting
jumps keep their speed, 0.08 s coyote time and a 0.1 s jump buffer. Air dash: 18 m/s for 0.28 s (~5 m)
on a fixed 20° dive, keeps going along the floor if it lands early, carries 14 m/s afterwards with
1.5x gravity, lands into a sprint if the stick is held. Dodge: 4 m in 0.30 s (ease-out, exact distance),
i-frames for the first 0.22 s, 0.08 s settle, 0.05 s cooldown (3 ticks), ground only.
The body snaps to face the way it rolls for the whole dodge, then turns back to the opponent.
`face_travel_direction` off = always face the opponent while walking.

## Tests
- `godot --headless --path . -s tests/test_step1_foundation.gd` (camera, rounds, lifebars)
- `godot --headless --path . -s tests/test_step2_movement.gd` (372 checks: every movement mode in 8 directions)
- `godot --headless --path . -s tests/test_step3_characters.gd` (2007 checks: every body, every movement mode, with the Katana and with the Zweihander)
- `godot --headless --path . -s tests/test_step4_combat.gd` (128 checks: strings, launcher, i-frames, weapons)
- `godot --headless --path . -s tests/test_step5_ken.gd` (127 checks: Ken clips on 4 bodies, combos, reach)

## Step 3 — Characters (from Duel Project)

The 22 roster bodies from Duel Project (Fantasy Pawn pack, toon style) are in, without weapons.
They have their LEGS back (`ALL_LEGLESS := false` in `scripts/fighter/character_looks.gd`; `true`
brings the old legless, floating-shoe bodies back).
Weapons come back later as their own system.

- `scripts/core/roster.gd` — who's who (id, name, colours). Its "weapon" fields are just notes for now.
- `scripts/fighter/character_model.gd` + `character_looks.gd` — builds a body from its look (height,
  skin/hair, gear; shoes and the shortened torso only in legless mode). Helpers: `body_lift`, `foot_plant`, `free_feet`, `hand_aim`,
  `leg_scale`. `scripts/rendering/toon_style.gd` + `assets/shaders/toon/` — cel shading and outline.
- `assets/characters/` — the .glb bodies, portrait PNGs, `gear/` and `shoes/` kits.
- Fighter: set `character_id` in the inspector (a roster id, e.g. `hero_m`, `ogre`). Empty = grey pill.
  Player defaults to Aldric (`hero_m`), opponent to Morthal (`skeleton_guard_heavy`).
- Clips follow the movement state: idle_a, walk_a, run_a (sped up for sprint), dash_a (dodge + air dash,
  fitted to their duration), jump_start_a / jump_idle_a / jump_end_a. Dodge i-frames tint the body blue.
- Training keys: **F5** = next body for the player, **F6** = next for the opponent (Shift = previous; the
  pill is in the cycle).
- **F3** = the hitbox view, as in Smash's debug view: white capsules = where a fighter can be hit (a
  capsule per bone on the Smash fighters, fitted to the mesh), blue = intangible right now, red = a strike
  while it's active.
- Test: `godot --headless --path . -s tests/test_step3_characters.gd` (every body builds, stands on the
  floor, has its clips; every movement mode in 8 directions on 5 different bodies).

Licences: see CREDITS.md (copied from Duel Project) — check the flagged assets before any public build.

Heights: humans 1.65–1.85 m, ogres 2.4–2.6 m. The collision capsule is 1.8 m for everyone for now;
per-body hurtboxes come with the combat step.

## Step 4 — Combat core and the Katana

**Weapons.** Katana, Short Sword and Zweihander are in (models, grips, their procedural clips).
Fighters hold the Katana by default (`weapon_id` in the Inspector). **F7** = the player's next weapon,
**Shift+F7** = the opponent's. Standing still plays the weapon's guard stance. Only the Katana has a
moveset so far: the other two can be held but not swung yet.

**How an attack works** (`scripts/fighter.gd`, ATTACK state):
- Frame data rules. Each move is startup / active / recovery in ticks (60 a second). The clip is
  retimed to fit it: startup plays the wind-up, active plays the measured strike window, recovery
  plays the rest. Changing a number in the moveset changes the timing; the animation follows.
- The hitbox is the blade itself: a line from hilt to tip taken from the hand bone each tick, swept
  between ticks so a fast swing can't skip through someone. One hit per move.
- Aim: the stick if held, otherwise the opponent; then the move tracks toward the opponent during
  startup and steps in (`advance`), stopping short of them.
- Hitstop freezes both fighters on contact (heavier hits freeze longer). Presses during it still buffer.
- Presses are buffered for 8 ticks. A chain goes off as soon as the swing has finished its active frames.
- Dodge can cancel a move only from halfway through its recovery.
- Combo scaling: each hit already in the combo takes 10% off the next (down to 50%).

**Reactions.** Light = flinch. Heavy = stagger and knockback. **Launch** (Dragon's Dogma style): the
opponent is lifted, can't be hit while in the air (no air combos), and hitting the ground is a SLAM
for extra damage, then a knockdown (can't be hit), then a get-up that starts invulnerable.

**Katana moveset** (`scripts/moves/katana.gd`):

| Route | Moves | Notes |
|---|---|---|
| X X X X | Kesa Cut, Rising Return, Level Cut, Finishing Kesa | fast; ender knocks back |
| X X B | Kesa Cut, Rising Return, **Rising Cut** | launcher: lift + slam |
| Y Y Y | Thrust, Reverse Level Cut, Descending Kesa | reach; ender knocks back |
| Y X | Thrust, **Quick Return** | fast follow-up, ends the string |
| B B | Overhead Cut, Lunging Thrust | slow, big damage, big knockback |

Every route truly combos: the test runs each one against an opponent who tries to roll out on the
first tick he can, on four bodies (human, villager, skeleton, ogre) and on the pill.

**Still to come:** Short Sword and Zweihander movesets; grips refitted for the legged bodies (the
Zweihander's ready stance holds the blade low); per-body hurtboxes (the ogres are taller than the
capsule); guard / parry / guard break, mana, RB specials and the homing dash from duel_prototype; AI.

## Zweihander walk and run (from the Buster Sword reference reel)
Holding the Zweihander now changes how a fighter walks, runs and sprints (`scripts/weapons/carry_data.gd`).
The legs, hips and timing are the body's own walk and run, so speeds and footing are unchanged. Only the
upper body is re-keyed:
- **Walk:** the sword hangs from the right hand at the hip and trails behind, its tip skimming the
  ground (5-8 cm up). The body leans forward a little and dips toward the sword side, the free arm
  swings wide, and the sword hand sways with each step.
- **Run / sprint:** the body pitches about 40° forward, the sword arm is thrown back and out at
  shoulder height with the blade angled out and down behind, and the free arm pumps hard.

All numbers (hand position, blade direction, lean, head, arm swing) are in the `CARRY` table at the top
of that file. Another weapon gets its own walk and run by adding an entry there.
The Katana and Short Sword still use the plain walk and run.

## Unarmed, Ken style (from Ken's MUGEN files)

F7 now cycles to **Unarmed (Ken)**. X = Jab > Straight > Fierce (B after the Straight = Spinning
Back Kick), Y = Snap Kick > High Kick, B = Spinning Back Kick.

- `scripts/weapons/fist_data.gd` builds the clips per body: one key per sprite frame of Ken's
  Anim.air actions 0 (stance), 200, 210, 220, 230, 240, 250, timed from the .air ticks. Hips,
  chest, head and fists are keyed directly; the legs use two-bone IK so kicks work on any body.
- `scripts/moves/ken.gd` is the moveset. Ken's timing is multiplied by `SLOW` (2.0) to fit our
  weight; the strike window is exactly when his attack box is out. Chains are true combos.
- No weapon model: the striking fist or shin is the hitbox (`Fighter._limb_world`).
- Ken's sprites and MUGEN files are private reference only and are not in this project.
