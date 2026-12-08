# Changelog

## 2.2.2 (Fabric 1.21.1)

New mod icon.

## 2.2.1 (Fabric 1.21.1)

### Fixed

- Short client freezes on slow or busy disks: the check whether `config/glintsmith.json` changed on disk no longer runs on
  the render thread. A daemon thread ("Glintsmith config checker") looks at the file's modification time and size once a
  second, as before, and the client tick only reloads when that thread found a change. One reported case blocked the
  game for 2.3 s in that check on Windows. Our own saves still never trigger a reload; nothing runs on a dedicated
  server, and the thread stops when the client stops.

## 2.2.0 (Fabric 1.21.1) — 2026-10-31

### Added

- World outlines under Iris shader packs: third-person held items, worn armor, dropped items and item frames now get their
  outline while a pack is active. Blocks hide them using the depth of the pack itself (Iris's `depthtex1`), and they are
  drawn on top of the pack's final image. New switch "World with shader pack" on the Outline tab
  (`outline.worldWithShaderPack`, on by default; "Off with shader packs" still turns every outline off). Best effort: it
  reads Iris internals that have no public API; if they are not found, world outlines stay off under packs for the session
  and the log says so once at INFO. Limits: the outlines are drawn over translucent surfaces, clouds, rain and particles;
  packs that bend the world (curvature, refraction) misalign them; the outline may move by about one pixel at the edge of
  a hiding block; with portal mods that render the level twice per frame only the last view has them. Tested only with
  Complementary Unbound r5.9.3, in the Fabric shader smoke: worn armor (all four pieces), third-person held sword and
  shield, a dropped sword, a framed pickaxe, the first-person arm on top. Not checked: items behind blocks, glass or water,
  TAA motion, other packs, NeoForge with Iris.
- Custom glint under shader packs: the customised glint is now drawn on armor, held items, shields, dropped items and item
  frames in the world and in the first-person hand while a pack is active, through the pack's own glint program (so how tint
  and strength look depends on the pack). New switch "Custom glint with shader pack" on the Glint tab
  (`glint.customWithShaderPack`, on by default; off keeps the vanilla glint under packs). Config files from before this
  version get both switches on.

### Changed

- Fabric: the outline consumer implements Sodium's vertex writer, so Sodium keeps its fast paths for outlined items and no
  longer logs the warning about `TeeVertexConsumer`.
- The settings screen hint for shader packs no longer says that world outlines are off.
- The preview note about the glint under a shader pack only appears when a pack is active and "Custom glint with shader
  pack" is off.
- Internal: source split into common + per-loader builds for multi-loader support

## 2.1.0 (Fabric 1.21.1) — 2026-10-18

### Changed

- New built-in defaults for fresh and reset configs: outlines are also on for worn armor and items in the GUI, in a
  static light purple (#E6B2FF) at thickness 7.5 px (opacity stays 25 %), and all four glint layers, armor included,
  use the neutral texture with a light purple rainbow tint (#D088FC) at strength 90 %; the item glint now moves at
  speed 1.0 (was 0.5). Existing config files keep their values (a setting or a whole glint layer missing from a file
  gets the new default). The Reset tab button in the config screen puts a tab back to the new look.

## 2.0.2 (Fabric 1.21.1) — 2026-10-18

### Fixed

- Live preview: an enchanted trident in the main hand is now drawn whole and centred in the panel over the full turn.
  Before, it sat partly below the panel, because the preview could not measure the size of any enchanted item and used
  a one-block cube instead (close enough for flat items and the bow, far off for the long held trident model). Other
  enchanted items are now sized to their real shape too, so some fill the panel a little better.

## 2.0.1 (Fabric 1.21.1) — 2026-10-18

### Fixed

- Outlines no longer show a stray dot (a ring around an empty pixel) next to flat items that are turned away from the
  camera, for example in the live preview of the settings screen. The GUI and preview outline mask now culls back faces
  like the item itself.
- Model gap fix: a single pixel at the outer edge of a flat item no longer takes the colour of the neighbouring texture
  on the block atlas (it then also got its own outline ring). With the gap fix on, the item's front and back faces now
  stop 1/64 of a texture pixel short of the texture's border, and its side faces sample the middle of their pixel across
  the item's thickness. The texture stays exactly aligned with the side faces, so no hairline crack comes back. Measured
  in the studio: stray pixels in 0 of 120 lineup frames (before: 20 with a 2048 px atlas, 47 with 8192 px, 94 with
  16384 px), cracks unchanged. Works on atlases of any size; even the game's own UV shrink still bled on the 8192 and
  16384 px atlases.

## 2.0.0 (Fabric 1.21.1) — 2026-10-18

### Added

- Live preview in the settings screen: a framed panel right of the options shows the item in your main hand, drawn as it
  looks in first person with the settings on screen, before you save. It follows every change at once, including
  unsaved edits in the rule editor, the colour style screen and the colour picker, and it turns slowly on its own. Drag
  to turn the item, right click resets the view, and a strip under the panel switches between the held item and an
  enchanted netherite sword (a plain glinting sword when no world is loaded). Short notes under the item say why
  something is not shown: outlines off, no outline for this item, a map, a shader pack, an empty hand, or a rule that
  does not match. In narrow windows the panel moves next to the footer buttons of the main screen, and it is hidden
  when there is no room. The model gap fix is not part of the preview, because it only changes after a resource reload.
- Glint option "Atlas-independent scale" (on by default, also for existing configs): customised item glints keep the
  vanilla pattern density when mods or resource packs make the block texture atlas larger. Before, in big modpacks
  (for example an 8192 x 4096 atlas) a preset at Scale 1.00 looked like a flat colour wash on items and Scale had to be
  lowered to about 0.13 by hand. The correction is read from the block atlas after every resource reload and applies to
  items in hand, on the ground, in item frames and in the GUI; armor and entity models use their own textures and are
  not changed. High-resolution resource packs are not affected. Glints you did not customise stay exactly vanilla. If
  you lowered Scale for a large atlas in 1.0.0, set it back to 1.00.
- Outline thickness per place: Outline tab > "Thickness per place" gives first person, third person, armor, dropped
  items, item frames, GUI and other places an optional own thickness. Places without one use the global thickness, and
  rules that set a thickness still win. Config: `outline.targetThickness`.
- Proportional outlines (Outline tab, on by default): the thickness is measured on the item held in first person at a
  window height of 1080 pixels; every other item (inventory icons, third-person and dropped items, item frames, armor,
  the settings preview) gets an outline proportional to its size on screen, so far items get thinner bands and
  inventory icons a thin line instead of a thick glow. "Minimum width" (`outline.minThickness`, default 1 px at 1080p,
  scales with the window height, never wider than the look's own width) keeps small and far items outlined. Off gives
  the same pixel width everywhere.
- Five new detailed glint presets: inferno (rising flame tongues), nebula (swirling clouds with stars), starlight
  (four-pointed sparkles), opal (iridescent flashes), storm (branching lightning).

### Changed

- New built-in defaults for fresh and reset configs: slow rainbow outline (white, speed 0.5), thickness 8.5 px, opacity
  25 %, frost item glint with a light purple rainbow tint (speed 0.5, strength 90 %), fire glint on entities and in the
  GUI, armor glint off. Existing config files keep their values (keys missing from a file get the new defaults).
- The seven glint presets (rainbow, aurora, fire, frost, sparkle, gold, void) are redrawn: soft diagonal streaks like
  the vanilla glint over an even glow in each preset's colours, so the whole item shimmers instead of patches of glint on
  black.
- "Scale with window size" only applies while Proportional is off; proportional widths follow the window size by
  themselves.
- With more than 255 outline styles on screen, a new width of a colour already on screen reuses its nearest style
  instead of losing the outline.

### Fixed

- GUI outlines (inventory, hotbar, settings preview) were scaled by the GUI scale instead of the window height, so they
  came out wider or thinner than the same outline in first person and in the world.
- With ImmediatelyFast installed, items in inventories, menus and the hotbar kept the vanilla glint whatever the GUI
  layer said: ImmediatelyFast draws the GUI and the batched HUD into its own buffer sources, which bypassed
  Glintsmith's glint swap. Both are hooked now; the HUD batch is still drawn only by ImmediatelyFast, so the hotbar is
  not affected. Without ImmediatelyFast nothing changes.

## 1.0.0 (Fabric 1.21.1)

First release. Client-side only. The jar is `glintsmith-1.0.0.jar`.

### Added

- Item outlines for every item of every mod, computed from the geometry the game really draws (screen-space mask and exact
  distance transform, depth aware). Places: first-person hand, third-person held items, dropped items and item
  frames (on by default), and optionally worn armor and elytra, the GUI and other places (off by default). Each place has a
  switch.
- Outline look: thickness 0.5 to 16 screen pixels, softness, opacity, distance fade (0 to 256 blocks), scaling with the window
  height, "only my items", and a low-durability alert.
- Colour styles for outlines and tints: static, rainbow, pulse, gradient (up to 16 colours) and enchantment colours, with a
  built-in colour for every vanilla enchantment, a stable generated colour for other enchantments, and your own overrides.
- Enchantment glint with four independent layers (items, armor, entities, GUI), each can be turned off. Textures:
  vanilla, seven generated presets (rainbow, aurora, fire, frost, sparkle, gold, void), `neutral` for tinting, your own
  PNG files from `config/glintsmith/glints/` (up to 1024 x 1024 px) and resource-pack textures. A resource-pack texture
  is given as `namespace:folder/path.png` with at least one folder, for example `mymod:textures/glint/x.png`;
  `config:foo.png` and `mymod:glint` are rejected. Tint, speed, scale, strength and rotation. Vanilla Glint Speed and
  Glint Strength still apply.
- Rules by item id, tag, mod, wildcard, negation, enchantment, enchanted state and place, with an exception list. A rule
  overrides the outline and the glint; later rules override earlier ones.
- Model gap fix for flat generated item models: scaling of the UV shrink, side face expansion and indent, optional precise
  spans. Modes off, automatic and custom. Automatic mode slightly widens the side faces and closes the 1 px step-corner cracks of generated item models. Next to the mod `modelfix`, automatic mode stays off, custom mode stacks on top of it, and only precise
  spans are inactive.
- Compatibility with first-person animation mods such as Punchy: the held item keeps its first-person outline and glint rules.
- Compatibility with ImmediatelyFast HUD batching: an outlined GUI item flushes the batch before its outline is drawn.
- Compatibility with Sodium: works; the log has one expected Sodium warning about optimized vertex writing.
- Iris support: world outlines are turned off while a shader pack is active, hand outlines stay on and have a switch
  (the arm hides them), GUI outlines work, and there is an option to turn all outlines off under shaders.
- Iris support for the glint: with Iris installed and shaders off, custom glints also work in the world (armor, held items
  of other entities, item frames, dropped items). With a shader pack active the world and hand glint stay vanilla and the
  GUI glint is customised.
- Settings screen on vanilla widgets with tabs Outline, Glint, Model fix, Rules and Enchantments, colour picker and tooltips.
  English and German.
- Mod Menu entry (Mod Menu optional), `/glintsmith` with `reload` and `toggle`, and two key bindings, both unbound.
- `config/glintsmith.json` with live reload (checked about once a second), atomic saving, clamping of out-of-range values and
  repair of invalid ones with a log entry.
- Failsafes: an error in the outline, glint or gap fix code turns that feature off for the session and logs it once.
- Unit tests for the config, rules, colours, glint presets and slot pool, and the gap fix math.

### Fixed

- With ImmediatelyFast installed, custom glints were never applied to the first-person hand (and, without Iris, to the
  world): ImmediatelyFast replaces the game's main buffer source with its own, which bypassed Glintsmith's glint swap, so
  the held item kept the vanilla glint whatever the Glint tab said. The swap now also hooks ImmediatelyFast's buffer
  source.

### Notes

- Written from scratch under the MIT licence. No code, texture or data of Custom Glow Enchantment Outline, Model Gap Fix or
  the Rainbow Enchantment Glint and Enchantment Outlines resource packs is used.
- Minecraft 1.21.1 and Fabric only.
- Tested in game with Sodium 0.8.13, Iris 1.8.14-beta.1, Punchy 2.8f and ImmediatelyFast 1.6.15, and with the shader
  pack Complementary Unbound with Euphoria Patches. Fabulous graphics was tested in game without a shader pack. Not
  tested in game for 1.0.0: `modelfix` present, and the held items of other players.
- Performance: on one test scene and one machine the outline cost was within run-to-run noise (without the mod 656, 470
  and 531 fps, with the mod 496, 643 and 587 fps). No claim beyond that scene.
