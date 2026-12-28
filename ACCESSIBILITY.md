# Accessibility Statement — 2026 Southern Ohio Forest Rally (Assetto Corsa Rally)

## Commitment

**2026 Southern Ohio Forest Rally** aims to provide clear, legible documentation and comfortable, readable in-game visual and audio cues across all 10 stages (20 Forward and Reverse drives) within the capabilities of **Assetto Corsa Rally**.

---

## Supported Environments

- **In-Game Stage Mod:** Assetto Corsa Rally (PC / Steam, Unreal Engine 5.6 IoStore `.pak` / `.ucas` / `.utoc` stage containers installed under `~mods`).
- **Repository & Documentation:** GitHub web interface, screen readers, keyboard navigation, and plain-text Markdown viewers (`README.md`, `CREDITS.md`, `ss*/CREDITS.md`, and issue templates use descriptive alt text, semantic headings, and plain-text fallback instructions).

---

## Stage & Pacenote Accessibility Measures

Within the custom stage assets and configurations produced by this project:

- **Audio & HUD Co-Driver Pacenote Clarity:**
  - All 20 Forward and Reverse drives are tuned to prevent overlapping or rushed co-driver speech (`<= 6` spoken tokens per compiled utterance, including linked distance calls) so audio and on-screen HUD pacenote icons remain distinct and readable before braking zones.
  - Fast setup corners leading `<= 22 m` into tight braking corners link forward (`Into` / `And`), and tight-corner triggers advance into straight braking zones to give extra reaction time.
- **Visual Contrast & Shadow Legibility:**
  - Stage sky, fog, and skylight settings are normalized across all 10 courses to eliminate harsh blue shadow tinting and preserve road-edge contrast under dense Shawnee and Zaleski State Forest canopy.
  - High-contrast menu maps, elevation profiles, 10-Year Anniversary location emblems (`logo.png`), and rally plates (`plate.png`) are included for stage selection legibility.
- **Descriptive Documentation:**
  - Repository images include descriptive `alt` attributes, installation steps avoid image-only instructions, and all stage tables provide text equivalents for surface types, distances, elevations, and landmarks.

---

## Known Limitations (Base Game Engine Boundaries)

Because this project is an additive stage mod rather than a standalone game executable, certain accessibility features are controlled by **Assetto Corsa Rally** itself rather than by stage files:

- **HUD Scaling, Colourblind Filters & Subtitle/Icon Styling:** Controlled by Assetto Corsa Rally's built-in UI, graphics, and co-driver HUD settings.
- **Controller Remapping, Force Feedback & Assist Options:** Configured through Assetto Corsa Rally's input and driving-assist menus.
- **Co-Driver Voice Synthesis & Language Packs:** Spoken voice clips and HUD symbols come from Assetto Corsa Rally's native co-driver audio/token system.

---

## Reporting Accessibility Barriers

If you encounter an accessibility barrier in our stages or documentation, please open an issue on GitHub using the **`accessibility`** label:

- <https://github.com/Morashi/ACR-Southern-Ohio-Forest-Rally-2026/issues/new?labels=accessibility&template=stage_improvement.md&title=%5BAccessibility%5D+>
