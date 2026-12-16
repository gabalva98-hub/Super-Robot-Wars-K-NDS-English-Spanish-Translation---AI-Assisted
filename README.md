# Super Robot Wars K — English & Latin American Spanish Fan Translation

[Release 0.9.3](https://github.com/gabalva98-hub/Super-Robot-Wars-K-NDS-English-Spanish-Translation---AI-Assisted/releases/tag/0.9.3) · [All project updates](https://github.com/gabalva98-hub/My-projects-status)

**0.9.3** includes the story and battle dialogue in English and Latin American Spanish. In-game menus are in English. Custom music and faster battle animations are optional.

**English** | [Español (Latinoamérica)](README_ES.md)

An unofficial, free fan translation of **Super Robot Wars K** for the Nintendo DS, presented by **Gyasuke** (Gyasuke & Wakabayashy Workshop). Choose between the English and Latin American Spanish editions using a single offline patcher.

**AI-assisted project:** This project makes use of artificial intelligence (AI) in translation, editorial and terminology review, ROM hacking, and tool development. The use of AI is disclosed for transparency. The translation remains under review, and community testing and feedback help identify and correct errors.

The translation is distributed as a **ZIP package in the Releases section**, containing the offline patcher and the music converter. No game ROM is included: you must supply your own clean Japanese game dump.

**Important — Browser compatibility:** Use an up-to-date **Google Chrome or Microsoft Edge** on PC or Android. Some browsers, including Brave, may fail during patching or MP3 decoding. Extract the release ZIP first and open the tools in the browser, not in an archive or file preview. Keep the tab open; for large music packs or low-memory devices, use the separate converter or a computer.

**Version:** 0.9.3  
**Supported edition:** Original Japanese Nintendo DS release  
**Game translation:** English or Latin American Spanish (story and combat dialogue)  
**In-game interface:** English in both editions  
**Patcher interface:** English or Spanish (independent of the game language).

**Required file:** a clean, unmodified Japanese `.nds` ROM matching one of the verified sources below.

**Optional features (experimental):** Custom vocal or instrumental battle music (direct MP3/WAV import or prepared KBGM ZIP) and battle animation acceleration by holding A. Both are independent, disabled by default and available in either translation.

## Screenshots

Actual melonDS 1.1 screenshots of version 0.9.3, captured at the native Nintendo DS resolution (256 × 192 per screen). Both game builds match the documented SHA-256 checksums. The in-game menus are in English in both editions.

| Title screen | English story dialogue | Latin American Spanish story dialogue |
| --- | --- | --- |
| ![Title screen](screenshots/title.png) | ![English dialogue](screenshots/story-en.png) | ![Spanish dialogue](screenshots/story-es.png) |

## What's included

- Complete story and combat dialogue translation in English and Latin American Spanish. Both editions retain the English in-game interface, including menus and gameplay labels.
- Improved dialogue wrapping across all story chapters and support for Spanish accented letters, ñ, ü and inverted punctuation.
- Native **one-byte ASCII text handling**, alongside the project's variable-width font (VWF), revised Latin glyphs and punctuation.
- Expanded story-text buffers, improved wrapping, and fixes for dialogue boxes, interface alignment and text rendering.
- Expanded names for weapons, mecha and pilots, replacing many unnecessarily abbreviated labels where their display fields allow it.
- Expanded English names and descriptions for **35 pilot skills** and **80 special mecha systems/abilities**.
- Expanded descriptions for **all 35 Spirit Commands**, while retaining their existing names, costs, icons and order.
- One-byte storage for compatible characters in all **210 battle-text banks**, reducing the space required by the battle-text data.
- Revised English story and combat dialogue, with more faithful meanings, natural phrasing, consistent terminology and character voices, while preserving dynamic controls.
- Repaired auxiliary speaker pointers for support attacks, restored 49 missing dynamic-name commands, and restored a missing dynamic-name call in Chaser Combo.
- Earlier dialogue, character-name, shop, Pair Up, save-screen and chapter-title punctuation corrections.
- Improved handling of dynamic markers across story dialogue boxes.
- English labels for **87 terrain and location types across 227 records**, with compact forms where space remains limited.
- Earlier repairs to **18 battle-effect labels**, plus an adjusted Sortie Will heading.
- An ending graphic reading **“Thanks for playing”** on its first line.
- Corrected support-attack speaker selection, including King Gainer and Stargazer.
- A single offline patcher with independent English/Spanish interface and game-language selectors. Your ROM is processed locally; it does not need to be uploaded to a server. Vocal music files are not included.

**Note:** More compact names and some short interface labels remain where a full spelling would overflow the actual on-screen field. The one-byte encoding does not remove screen-width limits.

## What's new in 0.9.3


- Optional custom battle music: up to 20 themes, native mono/stereo ADPCM streaming, direct MP3/WAV import, ZIP import and automatic ROM capacity up to 256 MiB.
- Optional battle animation acceleration: hold A to speed up combat animations and release it to resume normal speed, with music unaffected. Leave it unchecked for the original experience.
- Additional terminology and dialogue fixes, including Garis and Gil Berg.
- Added the complete Latin American Spanish translation of the story and combat dialogue. The Spanish edition shares the English menus and gameplay interface.
- Substantially improved the existing English translation, including corrections to meaning, omitted nuances, character voices, terminology, grammar, punctuation and dialogue flow.
- Preserved character-specific speech patterns, insults, jokes, attack cries and dynamic dialogue names in both editions.
- Corrected additional story dialogue formatting and speaker names, including Neo and Menage Zero; translated the remaining Japanese weapon names Fatal Fate and Krishna Ascension.
- Improved compact interface labels, including SP Up and Pair Up, to fit the available space.
- Combined both translations into one self-contained patcher with English and Spanish interface options, independent game-language selection, and a restored Workshop logo.

### Support-attack regression fix

Recalculated auxiliary battle-dialogue pointers after the bilingual script revisions (189 English, 192 Spanish). Confirmed the Dominator / King Gainer support attack with the supplied save in melonDS in both languages, and in Spanish with custom music installed. No dialogue text was changed. 

### English translation improvements

Compared with the previous English development base, **12,258 distinct English dialogue entries were modified** in the final bilingual translation:

| Dialogue category | Modified entries | Total entries | Share modified |
| --- | ---: | ---: | ---: |
| Story | 7,887 | 39,002 | 20.22% |
| Combat | 4,371 | 20,994 | 20.82% |
| **Total** | **12,258** | **59,996** | **20.43%** |

Each modified entry is counted once, even if it received several changes. These figures include textual corrections and dialogue formatting improvements; they do not count individual errors, interface changes or graphics. The new Spanish translation is not included in these figures.

### Improvements retained from 0.9.2F

- Corrected Gadved, Kizz Munt, Zonnet and related location labels, the Chaser Combo hyphen, Unit Bonus and Weapon Bonus options, and selected range and EN labels.
- Revised the Steel Jeeg activation graphic (Bronze Bell Power) and Angelica's attack reticle lettering.
- Corrected the drawing order of an arm in a battle pose that was also defective in the original Japanese game. The full animation still needs in-game verification.

### Improvements retained from 0.9.2

- Corrected support-attack speakers and missing dialogue, including the incorrect Kira portrait in some support combinations.
- Restored missing dynamic-name controls in combat dialogue.
- Revised pilot, unit and weapon labels, Favorite Series titles, keyboard buttons, Spirit menus, Groovine Buster, Suspage and story text; compacted overflowing labels and corrected the Critical! graphic data.
- Improved list margins, restored Unit Status and Pilot Status, and standardized terrain labels to A/L/W/S and Land/Water.
- Improved deployment commands, Change BGM, Shop and Skill Parts layouts; restored the original selectable-character spacing on the rename screen.
- Corrected Chapter 5–6 dialogue, Gadved and Bachclone, Type/Terr/Save Data headings and the missing Mist response in Chaser Combo.

## Installation

1. **Back up** your original Japanese `.nds` file and any existing `.sav` file.
2. Download the ZIP package from the **Releases** section and extract all its contents into the same folder.
3. Open the included patcher in a compatible browser on your computer or Android device.
4. Select your **clean, unmodified Japanese Super Robot Wars K ROM** (`.nds`).
5. Choose **English** or **Latin American Spanish** under **Game translation language**. The interface language selector only changes the patcher's own language.
6. In the patcher, leave **Original music** selected or configure your songs using the tutorial below. **Enable battle acceleration (hold A)** is optional and unchecked by default. Select **Verify ROM and apply patch** (or **Verificar ROM y aplicar parche**).
7. Save the generated `.nds` file and open it in your compatible emulator or on your own hardware.
8. To continue an existing save, keep a backup. Where required by your emulator or flashcart, make sure the `.nds` and `.sav` files share the same base filename.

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

### Expected 0.9.3 results (original music, acceleration disabled)

| Property | English edition | Latin American Spanish edition |
| --- | --- | --- |
| Suggested filename | `Super_Robot_Wars_K_EN_0.9.3.nds` | `Super_Robot_Wars_K_ES_0.9.3.nds` |
| Size | `64,934,381` bytes | `65,088,503` bytes |
| CRC32 | `F359DCBE` | `431E07E6` |
| SHA-256 | `7159f504f0b39c3bbf2ed33e9a7b132420c077407c1150c6258ca907cfde85d2` | `7f1591363c79776e3dcdacfa4152144a0ffa9e4e58f43c6b5d1064fee28fc8eb` |

These checksums apply only to **Original music** with battle acceleration disabled. Enabling acceleration changes the checksums but does not change the ROM size. Custom music changes the ROM size and checksums depending on the selected files. The filename is only a label; the SHA-256 identifies the expected patched ROM. Both outputs have been verified against the expected checksums. No original ROM, BIOS, save or vocal music files are distributed with the patcher.

## Optional battle animation acceleration

- **Enable battle acceleration (hold A)** is unchecked by default. Leave it unchecked for the original animation speed.
- If enabled before patching, hold **A** during battle animations to accelerate and release it to return to normal speed. The generated filename ends in `_Speed.nds`.
- This option is independent of custom music and works with both translations. Music retains its normal speed; acceleration varies by attack (approximately 1.7–1.8 times in the measured melonDS sequences, not a constant double speed).
- This is experimental. Previous melonDS tests covered support attacks, counterattacks, saving and loading, and mono/stereo music. Not every combination or real hardware has been tested. Back up your save and rebuild from your clean Japanese ROM with the option unchecked if you encounter problems.

## Optional vocal and custom music

The included patcher lets you replace up to **20 battle themes**: 13 from the featured series and 7 for Mist, Angelica and Sheldia. It works with both translations and leaves title, map and unselected themes unchanged. No commercial music pack is included or required.

### Files you need

- **EN/ES patcher with custom music option** — keep the original soundtrack or add your own songs.
- **Music Converter** — prepares individual files or a ZIP with the correct names; no ROM required.

Both tools are included in the same release ZIP. Extract the package and keep the tools in the same folder. Open them in a compatible browser rather than a file preview. They work offline.

### Method 1: add MP3 files directly in the patcher

1. Open the patcher, select your clean Japanese ROM and choose the translation language.
2. Under **Optional custom battle music**, select **Select music by series**.
3. Find the series or pilot whose theme you want to replace and use its file picker to select your MP3 (WAV and KBGM are also accepted). No special filename is required when assigning a song manually.
4. Repeat for any of the 20 available themes. Check the displayed filenames and selection count; use **Remove** to restore an individual original theme. You do not need to fill every slot.
5. Optionally enable **Enable battle acceleration (hold A)**. Press **Verify ROM and apply patch**. The patcher converts MP3/WAV automatically and integrates the tracks before downloading the new ROM. Keep the tab open until the download is ready.

The separate converter is not required. It uses the same audio format; preparing KBGM in advance is useful for large packs, reusing songs, or reducing conversion work during patching. Unselected themes remain original. To play without any custom music, choose **Original music**.

### Alternative: prepare a reusable music ZIP

1. Open **SRWK Music Converter** and select your original MP3 or WAV files.
2. Keep **KBGM — Recommended (preserve stereo)**. A mono source stays mono.
3. Review automatic assignments and choose the corresponding series or pilot for each song. Do not assign two files to the same theme. You do not need all 20 songs.
4. Press **Convert songs**. When done, press **Download ZIP ready for the patcher**. This creates `SRWK_Custom_Music.zip` with the correct filenames; do not extract it or rename the files inside.
5. Open the patcher, select your clean Japanese ROM and game language. Under **Optional custom battle music**, choose **Import music ZIP** and select the ZIP.
6. Review how many songs were imported. Remove or replace any selection if needed. Press **Verify ROM and apply patch**, save the generated `.nds`, and open it in your emulator.

### Stereo, size and compatibility

- KBGM is the compact player format, using 22,050 Hz ADPCM. It takes about 1.32 MB per minute in stereo or 0.66 MB in mono.
- The converter preserves source channels by default. To recover stereo from previously converted mono files, convert your original MP3 or WAV again. Older mono KBGM files remain compatible.
- On Android, if the browser runs out of memory, convert smaller batches and load the KBGM files individually. Keep the tab open while processing. ROM capacity is selected automatically (64, 128 or 256 MiB), without padding the file to that capacity. If the ROM exceeds the 256 MiB limit, use fewer songs, shorter tracks or mono KBGM.
- The cartridge-access safeguard prevents a save-time cartridge access deadlock; custom music may briefly become silent while saving, then resume. A diagnostic map save with mono and stereo and a subsequent Continue were verified in melonDS. Back up your save before testing.
- The player includes automatic recovery from transient streaming errors and missed deadlines. Recovery was tested with deliberately injected errors in a diagnostic map; intermittent battle loops still require natural gameplay testing. No need to reconvert existing music.
- **Occasional audio interruptions:** Custom music may occasionally cut out for about one second during gameplay. This is an intentional recovery safeguard: the player may skip audio it cannot safely refill and then resume automatically, instead of getting stuck repeating the last roughly two seconds indefinitely. The duration can vary; this is not a problem with your converted music files. If playback does not recover, please report it.
- Custom music is experimental. Booting, loading a save and stereo separation in a diagnostic test have been checked in melonDS; extended battles, sound effects and real hardware still require testing. If you encounter problems, rebuild the ROM with **Original music** and keep a backup of your save.

## Compatibility and testing

**Full-playthrough tester: Ziegfried.** An earlier English build was completed via Berlin, Build Base, Archangel and Tatsumiya Island. This does not certify every route or later change.

- Repeated support attacks with King Gainer and Stargazer were reported successful after the speaker fix.
- Targeted melonDS 1.1 checks of earlier builds covered menus, lists, deployment, terrain and rename-screen spacing.
- The affected Chaser Combo sequence was reproduced in melonDS 1.1: Mist's restored response appeared with the correct portrait and the attack continued.
- The 0.9.3 patcher reproduces the expected English and Spanish ROMs. A complete playthrough of the new bilingual release has not yet been verified; further gameplay testing and feedback are welcome.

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

Thank you for playing **Super Robot Wars K** in English or Spanish!
