# Super Robot Wars K — English Fan Translation

An unofficial, free English fan translation of **Super Robot Wars K** for the Nintendo DS, presented by **Gyasuke**.

**AI-assisted project:** This project makes use of artificial intelligence (AI) in translation, editorial and terminology review, ROM hacking, and tool development. The use of AI is disclosed for transparency. The translation remains under review, and community testing and feedback help identify and correct errors.

The translation is distributed through an **offline HTML patcher**. No game ROM is included: you must supply your own clean Japanese game dump.

**IMPORTANT — Browser compatibility:** The HTML patcher may not work correctly in some browsers, such as **Brave**. To avoid patching issues, the latest version of **Microsoft Edge or Google Chrome** is strongly recommended.

**Version:** 0.9.2F (V99)  
**Release:** Public hotfix; ongoing maintenance  
**Supported edition:** Original Japanese Nintendo DS release  
**Translation language:** English  
**Patcher interface language:** English.

**Required file:** a clean, unmodified Japanese `.nds` ROM matching one of the verified sources below.

## What's included

- English story translation and editorial text reflow across scenario banks CH001–065.
- Native **one-byte ASCII text handling**, alongside the project's variable-width font (VWF), revised Latin glyphs and punctuation.
- Expanded story-text buffers, improved wrapping, and fixes for dialogue boxes, interface alignment and text rendering.
- Expanded names for weapons, mecha and pilots, replacing many unnecessarily abbreviated labels where their display fields allow it.
- Expanded English names and descriptions for **35 pilot skills** and **80 special mecha systems/abilities**.
- Expanded descriptions for **all 35 Spirit Commands**, while retaining their existing names, costs, icons and order.
- One-byte storage for compatible characters in all **210 battle-text banks**, reducing the space required by the battle-text data.
- Editorial review of 20,994 entries in all 210 combat banks, preserving the original line structure and dynamic controls.
- Repaired auxiliary speaker pointers for support attacks and restored 49 missing dynamic-name commands in V78; V95 restores a missing dynamic-name call in Chaser Combo.
- Earlier dialogue, character-name, shop, Pair Up, save-screen and chapter-title punctuation corrections.
- Earlier P19 safety adjustments for dynamic markers across **495 story dialogue boxes in 48 banks**.
- English labels for **87 terrain and location types across 227 records**, with compact forms where space remains limited.
- Earlier repairs to **18 battle-effect labels**, plus an adjusted Sortie Will heading.
- An ending graphic reading **“Thanks for playing”** on its first line.
- Corrected support-attack speaker selection, including King Gainer and Stargazer.
- An offline English patcher interface. Your ROM is processed locally; it does not need to be uploaded to a server.

**Note:** More compact names and some short interface labels remain where a full spelling would overflow the actual on-screen field. The one-byte encoding does not remove screen-width limits.

## What's new in 0.9.2F

- V96 corrects Gadved, Kizz Munt, Zonnet and related location labels, the Chaser Combo hyphen, the remaining Unit Bonus and Weapon Bonus options, and selected range and EN labels.
- V97 revises the Steel Jeeg activation graphic (Bronze Bell Power) and Angelica's attack reticle lettering.
- V98–V99 correct the drawing order of an arm in a battle pose that was also defective in the Japanese game. The reconstructed pose has passed static checks; the full animation still needs in-game verification.

### Earlier improvements retained from 0.9.2 (V95)

- V41–V54: repaired auxiliary combat-bank pointers responsible for incorrect support speakers and empty dialogue, including the Kira portrait regression.
- V55–V78: contextual editorial pass through the battle archive; preserved Japanese line structure and restored dynamic-name controls.
- V79–V86: revised pilot, unit and weapon labels, Favorite Series titles, keyboard buttons, Spirit menus, Groovine Buster, Suspage and story text; compacted labels that overflowed and corrected the Critical! graphic data.
- V87–V90: improved list margins, restored Unit Status and Pilot Status, and standardized terrain labels to A/L/W/S and Land/Water.
- V91–V93: deployment labels, Change BGM, Shop and Skill Parts layout, and original selectable-character spacing on the rename screen.
- V94–V95: Chapter 5–6 feedback, Gadved and Bachclone, Type/Terr/Save Data headings and the missing Mist response in Chaser Combo.

## Installation

1. **Back up** your original Japanese `.nds` file and any existing `.sav` file.
2. Download the **0.9.2F** offline HTML patcher.
3. Open the `.html` file in a compatible browser on your computer or Android device.
4. Select your **clean, unmodified Japanese Super Robot Wars K ROM** (`.nds`).
5. Use the patcher's **Verify ROM and apply patch** option.
6. Save the generated English-patched `.nds` file and open it in your compatible emulator or on your own hardware.
7. To continue an existing save, keep a backup. Where required by your emulator or flashcart, make sure the `.nds` and `.sav` files share the same base filename.

**Important:** The patcher is cumulative. Always start from the original Japanese ROM; **do not apply it over any previously patched ROM, including earlier releases**. Do not combine different patch versions.

### Required ROM

The reference Japanese dump is:

| Property | Value |
| --- | --- |
| Filename/reference | `3535 - Super Robot Taisen K (JP)(XenoPhobia).nds` |
| Size | `67,108,864` bytes |
| CRC32 | `D16DB8AF` |
| SHA-256 | `f26e30b8b6c2f0b3f898d094a806ffaa2571f44b485760f88fd7949852e2f707` |

A second clean Japanese dump from an original cartridge has also been verified as compatible:

| Property | Value |
| --- | --- |
| Reference | `Super Robot Taisen K (Japan)` — cartridge dump |
| Size | `67,108,864` bytes |
| **CRC32** | **`5510236D`** |
| SHA-256 | `337f901f5d0efccdd3837f7b241a65c244f18a632327c2d60ff5f213107f11a6` |

These two verified Japanese dumps differ only in reserved header areas (`0x378–0x39F` and `0xF80–0xFFF`). After normalizing those areas, their game data match exactly. The patcher recognizes both verified sources. The filename itself may vary; use the patcher's verification function to confirm that your clean Japanese dump is compatible.

### Expected 0.9.2F (V99) result

| Property | Value |
| --- | --- |
| Suggested filename | `Super_Robot_Wars_K_EN_V99_TEST.nds` |
| Size | `64,871,340` bytes |
| CRC32 | `7A9C3F5C` |
| SHA-256 | `5dcd72c1a59e10f608d1e15c99a1af5575331707b1fb896ee967eba8955cca93` |

The suggested filename is only a label; the SHA-256 identifies the expected patched ROM. The patcher was independently checked to reproduce this output byte for byte from the verified Japanese source.

## Compatibility and testing

**Full-playthrough tester: Ziegfried.** An earlier build was completed via Berlin, Build Base, Archangel and Tatsumiya Island. This does not certify every route or later change.

- V54: repeated support attacks with King Gainer and Stargazer were reported successful after the speaker-pointer fix.
- V78: structural audit of 210 banks and 20,994 entries.
- V80–V93: targeted melonDS 1.1 checks of menus, lists, deployment, terrain and rename-screen spacing.
- V95: the affected Chaser Combo sequence was reproduced in melonDS 1.1; Mist's response appeared with the correct portrait and the attack continued. Python and JavaScript reconstructions matched.
- V96–V99: reconstruction and graphical checks passed; the revised bonus menus and affected animations still need targeted gameplay verification.

Development and tester feedback continue beyond V99; these builds are not presented here as new public releases.

## Known limitations and bug reports

- Some names and interface labels remain abbreviated to fit the game's pixel-width limits.
- The small Spirit indicators retain single-letter labels; a two-letter layout has not been validated.
- Some graphical fixes and nameplates still need targeted in-game checks, including the earlier wedding-title report and Critical! in live combat.
- Alternate routes, hidden events, battle combinations and hardware configurations have not all been exhaustively tested. Save states may not be compatible across builds.

When reporting an issue, include the patch version, emulator or console, chapter, route, affected unit or action, and steps to reproduce it. A screenshot, video or relevant battery save is useful. Back up your save before reproducing the issue. **Do not include ROM or BIOS files in bug reports.**

## Credits

**Project presentation and coordination:** Gyasuke.

### Testers

- **Theoldnile**
- **Maxcore**
- **Rowlet3196**
- **FeatheredFaye**
- **FieryBlitz** — Detailed interface feedback, consistency checks and bug reports.
- **Ziegfried** — Completed a full playthrough covering the Berlin, Build Base, Archangel and Tatsumiya Island routes.

A huge thank you to all testers for their time, dedication, feedback and bug reports. Your help locating graphical issues, dialogue problems, crashes and hardware-specific behavior has been essential to improving this translation.

## Distribution

This is an **unofficial, non-commercial fan translation**. It is not affiliated with, sponsored by or endorsed by Bandai Namco or the original rights holders. All original game content, trademarks and characters remain the property of their respective owners.

**The patch is free. It must not be sold or placed behind a paywall.** If you paid someone for this patch, that payment was not authorized by this project.

No game ROM or BIOS is distributed here. You are responsible for obtaining and using your own game files in accordance with applicable laws.

---

Thank you for playing **Super Robot Wars K** in English!
