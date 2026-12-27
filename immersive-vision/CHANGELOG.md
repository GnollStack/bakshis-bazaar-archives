# Immersive Vision FX changelog

**Unreleased** lists changes that haven't shipped yet.

## Unreleased

## [14.8.2] - 2026-12-27

### Added

- **Doors redraw only nearby lights** is on by default under All Settings → Light → Foundry Fixes. Opening a door or editing a wall can now leave distant lights alone. This reduces pauses on maps with many lamps.

### Changed

- Moving a token on maps with many lamps takes less work. IVFX skips repeated checks on lights too far away to illuminate a creature or cast its silhouette.
- A moving magical torch stays fast when magical darkness is too far away to reach it or is switched off. Darkness in reach still gets the full lighting update.
- Verified the lighting integration with Perceptive 6.0.14. Other Perceptive 6.x versions still run with a warning.

### Fixed

- The Light tab now shows the full rendering choice. My View keeps controls and values in view when you narrow the window, and the selected tab stays readable when you hover over it in the light theme.

## [14.8.1] - 2026-12-24

### Added

- **Foundry Fixes**, in All Settings → Light, correct two problems in Foundry itself. Both start on and apply to everyone at the table. **Smoother token movement** skips sight checks that change nothing while a token walks. **Magical lights follow doors** redraws lights with a Priority above 0 when a door or wall changes. In scenes without magical darkness, they could stay behind an open door or shine through a closed one.

### Fixed

- A creature that walks out of magical darkness sees again right away. Before, it could stay blind until something else on the map changed. The same could happen to a creature you selected right after one using tremorsense.
- The first time you select a creature with darkvision, better light vision or another special sense, the game no longer stops for a few seconds in Foundry’s desktop app and Chrome.
- Creatures with better light vision no longer see others lit through walls past a lamp’s normal reach. Some creatures your players could see before will now be hidden.
- Creatures you aren’t looking through no longer slow your screen as they walk. A moving magical torch is also easier on your computer in scenes without magical darkness.

## [14.8.0] - 2026-12-14

### Compatibility

- **Limits is incompatible with Immersive Vision FX.** If both are active, what a player sees can disagree with what IVFX reports. GMs see a warning and Vision Authority stays off. Review your Limit Range Regions before switching. Enable only one module and reload.

### Added

- **Hatch blocked sight** marks ground hidden by walls, cliffs and roofs. By default, a token must see the obstacle before the pattern appears. GMs can choose exact boundaries for themselves or everyone. Giving players the exact view can reveal an unlit room’s layout.
- **Texture Library** offers eight built-in patterns. Choose separate looks for blocked sight and darkness across the world or per scene. Hatching starts off and darkness starts plain.
- Add your own PNG, WebP or JPEG tiles and adjust scale, opacity, tint and rotation. Duplicate a shared preset before editing it for one scene.
- **Darkness only** blends the hatch into unlit ground while keeping lit walls and narrow shadows distinct. Choose **None** or **All edges** to change where it fades.
- **Explored Areas** shows the pattern at 35% strength on remembered ground by default. Adjust the strength, remove the pattern or keep it at full strength.

### Fixed

- Quick Setup now checks that Undo still matches the changes you confirmed, even if another GM reapplied the same preset. It ignores incomplete or damaged Undo records.
- With Limits active, All Settings and Undo now stop before saving a change that would turn on Vision Authority. You can still turn it off.
- With a height module such as From on High, shared fog of war no longer remembers ground hidden below a raised edge, such as the ground under a cliff seen from its top. Silhouettes against light are also found past that hidden ground.
- Truesight through magical darkness keeps working alongside modules that change line of sight but keep Foundry's own wall rules, such as From on High.

## [14.7.0] - 2026-12-05

### Added

- **Quick Setup**, the first entry in the module settings, for GMs. Pick how sight works at your table from four presets: Visuals Only, Classic, Realistic and Full Immersion. Each one lists every change and asks before saving, and Undo puts back what you had. Presets that need Vision Authority can't be picked where it can't run, such as with Vision 5e or in Pathfinder 2e, and the card says why.
- One settings window that groups every setting by what it does: Start Here, Sight Rules, Vision Profiles, My View, Light, Eyeshine, Fog of War, Module Integrations and Advanced. Each item says whether it changes the whole table or only your screen. Settings that can't do anything yet are locked with a line saying what turns them on, and token and light sheets say what they use right now and why. Players see Start Here, My View and Advanced.
- **Detection versus recognition**, on with Vision Authority. Sensitive eyes pay for their reach in sharpness: a creature is recognized only where it would be at half the viewer's Light Amplification. Past that, it's a glimpse: a blurred, gray, faint shape with no name, bars or status icons. Midi-QOL counts a glimpse as sensed, not seen.
- **Silhouettes against light**, a Vision Authority rule (off by default). A creature standing in the dark is sensed as a dark shape when something lit is behind it, such as a campfire, a cave mouth or a daylit field, with a rim in the light's color on the side facing it.
- **Dark adaptation**, a rule (off by default). A profile's Light Amplification is the fully dark-adapted eye. Bright light, a token's own torch included, drops it to 1× at once, and in the dark it comes back over game time: 95% after 20 game minutes by default, and only half in dim light. **Faint light needs dark-adapted eyes** (off by default) lets moonlight and starlight glimpses follow that adaptation too.
- A **Realistic** fade shape for lights. Light falls off the way real light does, out to **Fades Out At**: the rules distance, 1.5 times it, or a custom distance up to 4 times the dim radius. Past the dim radius is faint light: darkness for the rules, a glimpse for sensitive eyes. Bright light never moves, and the GM sees a dashed ring at the dim radius.
- **Obscurement**, a new Region behavior for fog, smoke and rain. Give a Region a visibility distance (D&D 5e lightly or heavily obscured, fog, thick fog, or your own) and a fog color. Creatures farther away than that through the fog can't be seen, and a token carrying a light in fog sees half as far.
- **Eyes Before the Body** (off by default). A creature you can't make out can show only its glinting eyes when your light catches them, out to twice the light's radius. Never for GM-hidden, invisible or hiding creatures.
- **Eyeshine Blinking** (off by default), with a Blinks switch for each art. While eyes are still adjusting to the dark, the glow's halo is smaller, and the Eyeshine Editor suggests a color from the vision profile of a token using the art.
- **Stealthy integration**. With Stealthy 14 in D&D 5e, IVFX decides Stealthy's sight checks with the light where the hiding creature stands and each viewer's senses. Stealthy keeps its rolls, banked values, effects and settings. Find it under Module Integrations.
- **Copy Vision Report**. One button copies everything that affects how a token sees, as plain text you can paste when asking for help. It's under Troubleshooting in a token's Vision tab, and under Advanced in the settings window.
- A **Foundry Basic Vision** profile preset, for tokens that should see in the dark out to their vision range the way Foundry does.
- **Tint Shows Through Darkvision**, a profile option (off by default) that turns the profile's Color Tint into the token's darkvision color.
- An interface for other modules: they can read the light at a point and what a viewer perceives, hide or reveal creatures by sense, and hear when perception may have changed. The module's perception API reference describes it.

### Changed

- Ground lit only by the moon, stars or a Region's sky light is now drawn, not just the creatures standing on it.
- With Global Illumination on, a scene's sky brightens through twilight instead of dropping straight to night, so creatures no longer vanish the moment Global Illumination switches off.
- Light Amplification now goes up to 6×.
- A token's Basic Vision range no longer sees in the dark, with Vision Authority on or off: Basic Vision is ordinary eyes that need light. For Foundry's way, give those tokens a profile made from the Foundry Basic Vision preset.
- Three Sight Rules, **Only vision profiles grant darkvision**, **IVFX sets vision range** and **Gradual fade**, are now On or Off instead of Auto. The first time a GM loads the world after updating, each rule is saved as Auto had it, so nothing plays differently.
- Eyeshine now lights up from the viewer's own light, or one beside them, by default. Worlds that saved a mode keep it.
- For Stealthy and Perceptive, **Amplification that sees dim light as bright** is now off by default. Worlds that saved a value keep it.
- Renamed, with saved values kept: Vision Rules is now **Sight Rules**, Perceptive Integration moved under **Module Integrations**, the client default look is **My Default Look**, Dark Adaptation Time is **Screen Recovery Time**, and Sight Edge is **Darkvision Edge**.
- My Default Look no longer has a Darkvision setting, because a look never changed what a token can see. Darkvision stays in Profile Studio and in a token's Custom values.
- A token switched to Custom starts from the world's values, not from your own look.
- Darkvision's blur and color loss apply only to what darkvision alone shows. Lit ground past darkvision range looks the way it does to eyes without darkvision.
- Every setting and button stays reachable in small windows.
- Verified compatibility with Foundry VTT 14.371. Tested on D&D 5e 6.1.2 and Pathfinder 2e 8.7.2.

### Fixed

- A token's Custom values now preview when its Token Config was opened without the token selected.
- When a GM turned off a Sight Rule that had taken a token's darkvision away, the darkvision came back in color until the token was selected again. It's gray again at once.
- A cave mouth drawn across several Region edges is now one opening with full daylight reach, short edges no longer leave dark notches, and a thin wall in the middle of an opening no longer removes its daylight.
- Escape closes Profile Studio and the Eyeshine Editor again after you click one of their header buttons.

## [14.6.0] - 2026-11-27

### Added

- A creature with sensitive eyes now sees the ground past a light's edge. Above 1× Perceived Light Reach it sees faint, mostly gray ground that fades to black at its reach (about 56 ft from a 40 ft light at 2×), and the creatures it could already make out there now stand on visible ground. It stops at walls and at the token's line of sight. Two new sliders in each vision profile shape it: **Perceived-Light Brightening** sets how visible that ground is, and **Perceived-Light Fade** sets how gradually it fades. Both start at 100% for every profile, including the ones you already have: the ground dims steadily from the light's edge to the reach, the way real eyes lose light. Fog of war never saves fading ground, so it always ends in black; a lower Perceived-Light Fade keeps the ground fully visible for longer, and fog of war then remembers that part. At 0% Perceived-Light Brightening the ground stays dark as before. A 1× eye sees no change.
- **Low-Light Vision**, a game-rule option in each vision profile: Off (Realistic Eyes), On (Dim Light Counts as Bright), or From Character Sheet (PF2e). With it on, the dim part of a light looks like bright light to the creature, in full color. It doesn't brighten a scene that is dim overall. From Character Sheet follows Pathfinder 2e's low-light vision, which darkvision also grants, and switches off while the creature is blinded; in other game systems it can't be chosen. It's off by default and changes only what you see; your game system still decides who notices whom.
- **Keep Color in Dim Light**, a checkbox in each vision profile that turns off color loss in dim light.
- **How Immersive Vision FX Sees**, a guide window. Open it from the **?** in Profile Studio, or with **Open Guide** in the module settings; players can open it too. It explains what 1× means, how bright and dim light, color, and darkvision work in IVFX, how D&D 5e and Pathfinder 2e senses map onto vision profiles, and how to change the defaults.
- **Shade Lit Ground** and **Shade Extended Reach**, two GM-only switches under Diagnostics And Extras in Settings & Vision Profiles. Select a token and they tint the map: one color for the lit ground the token really sees, another for the zone past each light's edge where its sensitive eyes still make out creatures. Both stop at walls and at the token's line of sight. Creatures the token makes out only because of its sensitive eyes get a ring. A legend names every color, including the circles of the existing Debug Sight Radius Overlay.

### Changed

- Natural Clarity now starts from the light that is really there. A creature's Perceived Light Reach multiplies that light and lets it see a light as if from closer, so at 3× a torch's bright core looks larger and its dim light brighter, fading smoothly toward the light's edge. Brightness only ever falls with distance from a light. At 1×, Natural Clarity leaves a light's brightness alone, except inside darkvision.
- **Dim-Light Brightening** (formerly Dim-Light Detail, also shown as Low-Light Sensitivity) sets how strong that brightening is.
- A sensitive eye also sees more of the ground in a light's outer dim band, where the light used to fade out of view before its edge. This comes with Perceived-Light Brightening and follows that slider.
- Color loss and blur in dim light follow the light that is really there, whatever the creature's sensitivity. A sensitive eye sees dim light brighter but still loses color in it, as real eyes do. Bright light keeps full color. This applies to the species color models; Full Color never loses color.
- Plainer labels and shorter hints in Profile Studio. Scotopic Color Loss is now **Color Loss in Dim Light**, Scotopic Acuity Loss is **Blur in Dim Light**, Directional Acuity is **Focus Strength**, Bright-Light Sensitivity is **Bright-Light Glare**, Peripheral Desaturation is **Peripheral Color Loss**, and Generic Dichromat is **Red-Green Blind**. Focus & Clarity Fine Tuning is now **Sharpness**, Edge Presentation Fine Tuning is **Sight Edge**, and Special Effects is **Stylized Effects**, which now also holds Night-Vision Look. Saved profiles and settings are unchanged.
- Settings that do nothing in the current setup are now locked, with a short line saying what turns them on. For example, Tint Strength locks while Color Tint is off, Focus Strength while Focus Pattern is Same in All Directions, Perceived-Light Fade while Perceived-Light Brightening is at 0%, and the Adaptive Eyes timing settings while Adaptive Eyes is off. Locked settings keep their saved values. Settings that usually do nothing but can still matter, such as Perceived-Light Brightening at 1× Perceived Light Reach, show a short note and stay editable.
- Immersive Vision FX settings are a little roomier and easier to scan: hints use Foundry's softer hint color with taller lines, and a faint line separates each setting. In Token Config the vision parameters panel now starts closed, so Foundry's own vision options stay in view; choosing Custom opens it.
- More settings show their effect live while you edit, and closing without saving puts everything back. Darkvision now previews in Profile Studio and in a token's Custom mode, and creatures that a higher Perceived Light Reach would reveal appear as you drag. In Settings & Profiles, the Client Default tab previews on the selected token when it uses the client default, and Light Fade Shape, Light Fade Strength, Edge Smoothing, Peripheral Vision and Effects Activation Darkness preview from the Behavior tab. Previews only change your own screen.
- Customize Light Falloff sits below Attenuation. Fade Shape and Fade Strength change how the light dims with distance. Existing light overrides and saved wall-edge feather values carry forward.
- IVFX is built to work with any game system, and the README now says that D&D 5e and Pathfinder 2e are supported first. Tested with dnd5e 6.1.1 and PF2e 8.6.1.

### Fixed

- Foundry Attenuation now controls the transition between bright and dim light on ambient and token lights. At zero, a torch can show a distinct dim band and still fade into darkness.
- Lights no longer show a dark band with a brighter ring around them when Perceived Light Reach is above 1×.
- When a token's Blinded condition ends, its view no longer stays dark, then gray, until you select the token again. Seen in Pathfinder 2e.
- Token Config's tab bar no longer gets squeezed to a thin strip when a long Vision or Light tab is open.
- The Immersive Vision FX section in Token Config now works for a token on a scene you aren't viewing. It used to appear without its status line and ignore your changes. Live preview stays off there, since the token isn't on screen.

## [14.5.1] - 2026-11-17

### Fixed

- 14.5.0 shipped without 25 of its files, so the module failed to load: none of its effects ran and its settings were missing from the module settings. This release contains every file. Your settings and vision profiles were never changed and come back as you left them.

### Changed

- Dragging tokens costs less. IVFX now reads your vision profiles once and keeps them until you change them, instead of working them out again for every token each time a token moves. In my 20-token test, IVFX's own work during a drag dropped by about a quarter.
- On Foundry 14.370 and later, IVFX no longer adds its fog of war workaround, which made the graphics card send the fog image back an extra time on every fog of war save. Foundry 14.370 fixed that problem itself. Earlier V14 builds still get the workaround.

## [14.5.0] - 2026-11-13

### Added

- Perceptive integration. With Perceptive active, IVFX decides how bright it is where a token stands for Perceptive's stealth and perception checks. Daylight through openings, moonlight, magical darkness, and darkness Regions now count the way you see them on the canvas. Each viewer's senses decide what they perceive: by default darkvision sees darkness and dim light as bright within its range, truesight, blindsight, and tremorsense see clearly within theirs, and a vision profile with strong light amplification sees dim light as bright. Perceptive keeps its rolls, DCs, spotting, and peeking. GMs find the options under **Perceptive Integration** in the module settings, including a D&D 5e vision rules option and an off switch. Verified with Perceptive 6.0.9; other Perceptive 6 versions run with a warning, and other versions are left alone.
- Vision Rules, a new window in the module settings. Turn on **Vision Authority** (then reload every client) and IVFX decides what each token sees: the light that reaches a target, the viewer's light sensitivity, and its darkvision. This works in both directions. A creature with sensitive eyes can now spot a target in faint light that Foundry's rules would hide, and a target in the dark stays hidden from eyes that can't see it. Midi-QOL, Stealthy, Limits, and Perceptive keep working on top. Off by default.
- Darkvision as a magical sense. Each vision profile has a **Darkvision** setting: None, From Character Sheet, Within Token Vision Range, or Unlimited. With Vision Authority on, only tokens with a vision profile get darkvision, and a token's vision range follows its darkvision, so natural eyes see only by light. Unlimited darkvision reaches past the sheet's range, including inside Limits Regions. Both rules can be set on or off separately.
- A **Dwarf** preset, with darkvision from the character sheet.
- **GM Tokens Don't Save Fog of War**, off by default. When on, tokens no player owns still see when you select them, but what they see isn't added to your fog of war, which saves frame rate while they move. Turn on **Remember Fog of War** in a token's Vision tab for the ones that should remember. Players' fog of war isn't affected. **Clear My GM Fog of War** in the module settings clears only your own fog of war in the current scene.
- Gradual fade. With Vision Authority on, creatures that are only just visible in faint light are drawn faint and become clearer as the light or the viewer's eyes improve. Their eyeshine stays bright. You can set the faintest opacity, or turn the fade off.

### Changed

- **Total-Darkness Sight** is replaced by the **Darkvision** setting. Profiles and tokens that had it on now use Within Token Vision Range, so they see the same as before; the others follow the character sheet, as before. The old night-vision glow is now called **Night-Vision Look** and no longer grants sight in the dark. The Human, Canid, Felid, Owl, and Ungulate presets have no darkvision.
- Vision 5e is no longer supported. It replaces Foundry's visibility checks, so while it is active Vision Authority stays off and IVFX only draws. GMs see a warning when both are active.
- The vision mechanics observer now reports each token's darkvision from its vision profile and the world's profiles, never the GM's own default settings.
- Token moves cost less. IVFX now remembers how lit each spot is until the lighting changes, instead of working it out again every frame. In my 120-token test scene the slowest frame of an animated move is now about the same as without IVFX, where it used to be about 14 ms slower. With Vision Authority on, turns and single moves cost the same as Foundry's own vision, and an animated move about a fifth more.
- Verified on Foundry 14.370, and tested with dnd5e 6.1.0.

### Fixed

- Players now see eyeshine on a hidden creature that Perceptive shows them after they spot it, faded like the creature itself.
- Outdoor light through a cave opening now updates when walls change the shape of a wall-restricted Region, or when its wall restriction is turned on or off. Before, the light kept the old shape until the scene was redrawn.

## [14.4.0] - 2026-11-05

### Changed

- IVFX no longer turns itself off. Unfamiliar vision modes such as Tremorsense, vision modes or shaders replaced by another module, and graphics-budget checks used to switch the view back to Foundry's standard vision. The effects now stay on, and the per-client master toggle still turns them off.
- On graphics hardware that can't run one of the vision effects, IVFX skips only that effect and keeps Foundry's normal rendering for it. The other effects stay on, and you see one message about it.
- Turns, token moves, and token selection cost less with IVFX enabled. In my 60-token test scene IVFX no longer adds measurable frame time. With 120 tokens, the slowest frame of a token move takes about 2 ms longer than without IVFX.
- Removed the fallback warnings and the search for the module behind a fallback, since IVFX no longer falls back.

### Fixed

- IVFX no longer pauses its effects when another module changes how Foundry decides what a token can see. This affected Midi-QOL, Limits, Vision 5e, and Stealthy. Effects now stay on, and creatures those modules hide stay hidden. In those worlds light amplification won't reveal extra tokens.
- In those same worlds, IVFX no longer switches to Foundry's standard vision and back each time a token is selected or released. Each switch rebuilt the scene's vision, several times every combat turn.
- If turning IVFX on or off runs into an error, it now tries again a few times instead of staying off until you toggle it. If it still can't, you get one message saying what to do.
- If another module replaces the canvas filters IVFX draws with, IVFX puts its effects back within about a second. Before, they stayed gone until the next scene change.
- A module that changes token detection is now recognized even when it loads before IVFX, so creatures it hides stay hidden.
- Color Tint now keeps its color when a profile also uses a species spectrum or always-on Dichromacy. A green tint on a Canid profile used to turn a dim yellow. Profiles combining those settings will look different after updating, and can be adjusted with Color Tint Strength.

## [14.3.3] - 2026-11-01

### Fixed

- The Outdoor Light settings in Scene Configuration appeared on every tab. They now sit at the bottom of the Visibility tab and scroll with it.

## [14.3.2] - 2026-10-30

### Added

- IVFX now tells you when it falls back to Foundry's standard vision. GMs see a short on-screen warning once per session when other code or the device is the cause, and every client's browser console names the reason, the token and scene, any code that replaced Foundry's vision behavior, and the active modules and world scripts. For GMs it also names the module or file responsible when it can find one. Vision modes that are simply unsupported, such as Tremorsense, stay in the console. Players see the on-screen warning only when their own graphics hardware is the reason.

## [14.3.0] - 2026-10-25

### Added

- Patreon and Discord badges on the README and the Foundry listing.
- Clients whose graphics hardware cannot hold the vision shaders now see Foundry's native vision for the whole view instead of a broken image. The status diagnostics report the device limit.
- The README now explains how lights, tokens, and Regions behave on scenes with Levels: each follows Foundry's level assignment, and a light with no level restriction is present on every level.

### Changed

- Documentation links now point to Bakshi's Bazaar Archives and the permanent Discord invite.
- The viewer effects now handle up to 96 visible light sources at once, up from 48, while using less graphics memory for shader data than before. Rendering is unchanged.
- Lights past that limit keep Foundry's normal appearance without IVFX fading or peripheral relief, and the browser console notes it once per session.
- The module loads less code at startup. The GM diagnostics tools load only when they are used.
- Debug logging no longer costs anything while it is turned off.
- Leaving a scene cleans up every effect in a fixed order, and one failed step no longer skips the rest.
- Verified on Foundry 14.369.

### Fixed

- The profile editor's section revert, layer removal, and trait reorder controls work again.

## [14.2.2] - 2026-10-14

### Added

- This changelog, linked from the Foundry package page and the README.

### Changed

- Supports Foundry V14 only for now. I'll add newer Foundry versions after testing them.
- Updated the package description and author information.
- The module's website link now goes to its Foundry package page.
