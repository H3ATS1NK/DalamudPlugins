# H3ATS1NK's Dalamud plugins

A custom plugin repository for Dalamud (XIVLauncher), the plugin system for Final Fantasy XIV on PC.

> New and not yet tried in game: Sprout+'s own walkway maps, and everything new in Prime Chat 0.3.0.3 (listed under
> Prime Chat below). Tell us what you find (see [Feedback](#feedback)).

| Plugin | Version | What it does | More |
|---|---|---|---|
| **Sprout+** | 0.9.2.0 | A leveling guide from level 1 to 100: a small card shows your next step, and a line on screen leads you there. | [About Sprout+](#sprout) |
| **Prime Chat** | 0.4.0.1 | A bigger, clearer chat window with easy tabs, tell tabs, search, saved history and an optional desktop window. | [github.com/H3ATS1NK/PrimeChat](https://github.com/H3ATS1NK/PrimeChat) |

These are unofficial third-party tools. They are not made, checked or endorsed by Square Enix. Third-party tools may
be against the game's terms of service, so use them at your own risk.

Both plugins were built with AI assistance (Claude and Gemini), and their icons were made with an AI image tool.

---

## The plugins

### Sprout+

Sprout+ is a leveling guide for new players, for any starting class and city. A small card on your screen shows the
one thing to do next: the next story quest, a class quest, a dungeon or an unlock. A line and an arrow on screen show
the way. It also tracks your Hunting Log and gives short written notes for the
dungeons on the way.

- **The way there:** in the zones it has been tested in, Sprout+ builds its own map of the walkways from your game
  files, so the line goes around walls and buildings (you can switch this off in Settings). Elsewhere it uses the
  **vnavmesh** plugin's walking routes if you have it. No other plugin is needed.
- **In duties:** a duty card with written notes for each pull and each boss, for your role.
- **Hunting:** outside a fight, a pointer shows where the monster a quest or your Hunting Log needs is.
- **The card:** `/sprout` shows or hides it. Right-click it for **Done**, **Skip**, **Open guide** (the whole route,
  your jobs, duties, bags and Settings) and more. Its buttons open the Duty Finder or flag the spot on your map, and its
  messages in your chat log are seen only by you.
- Your progress and settings stay on your PC. Sprout+ sends nothing to the internet: everything it shows comes from
  your game and its own guide data.

New in 0.9.1 / 0.9.2:

- **Grey walking line (0.9.2.0)**: when the card suggests a teleport or Return, the way on foot is drawn too, so you
  can keep the gil and walk. Switch it under Settings > The path.
- **Steadier unlock quests (0.9.2.0)**: the blue unlock quests come in a steadier order and skip ones you cannot reach
  yet.
- **Better leads and travel advice (0.9.2.0)**: quests that send you to an area, a ride or an item trade lead to the
  right place; no teleport suggestions to where you already stand, and clearer advice when there is no walking route.
- **Looks (0.9.1.0)**: **Aether Glass**, **Chronicle**, **Tomestone HUD** or **Legacy**, with colour palettes and your
  own accent colour. `/sprout setup` walks you through it.
- **Walkway maps in far more zones (0.9.1.0)**, now including New Gridania and Middle La Noscea. The line goes around
  closed doors, and around obstacles when you fly or dive.
- **Aether currents (0.9.1.0)**: the line bends over to an aether current you have not attuned when one is near your
  way, with a **Skip** button on the card.

### Prime Chat

Prime Chat replaces the game's chat log with a window that is easier to read: bigger text, clear channel colours, tabs
that never run out of room, a tab for each person you send tells to, search across your saved history, and clickable
item, map and player links. It also has an optional desktop window you can move anywhere. It works with keyboard and
mouse, and with a controller. Type `/pchat` to open or close it.

New in 0.4.0.1

- With Prime Chat focused on Free Company and the game set to LS1, `/dice 20` rolls in FC. An explicit `/dice l1 20` still rolls in LS1. On a mixed tab, choose the group in the channel picker.
- A hidden FC tag during World Visit or a raid no longer blocks your FC messages.
- Settings follow the Dalamud theme by default. Type `/pchat accessible` to restore it without changing your chat colours.

Earlier updates

- **Channel keys as in the game (0.3.0.6)**: Alt+F is Free Company, the game's chat keys (also ones you rebound) switch Prime Chat's channel for one message, and Alt+L cycles through your linkshells. The tab filter moved to Ctrl+Shift+F.
- **Auto-translate fixed and extended (0.3.0.5)**: a phrase sends as the one you picked, the picker has the game's other categories (jobs, places, actions and the rest), and Backspace removes a whole phrase.
- **Prime Chat stays on screen during cutscenes (0.3.0.5)**: turn it off in Settings > Input & Pad if you prefer the old way.
- **Removed the optional after-duty message (0.3.0.4)**: the opt-in setting in Settings > Input & Pad is gone.
- **`/pchat` hides and shows all of Prime Chat (0.3.0.3)**: closing the main window also hides detached tab windows, and they come back where they were when you open it again.
- **Fixed a game crash (0.3.0.3)** that could happen a moment after closing the main window while a detached tab window stayed open.
- **Placing map flags works on the first click (0.3.0.3)**: Ctrl+right-clicking the map puts `<flag>` in your line without taking the keyboard.
- **"Link in chat" on a map link links that place (0.3.0.3)** instead of wherever your old flag was.
- **Prime Chat stays on screen in group pose (0.3.0.3)**; you can turn this off in Settings > Input & Pad.
- **Space before `/` sends as plain text (0.3.0.2)**: leaving a space before `/` (` /dance`, ` /p`, ` /me waves`) sends as plain text on your active channel instead of running a command, matching the game's chat.
- **Fixed clicking tabs in custom styles (0.3.0.1)** in **Aether Glass**, **Chronicle**, **Storybook**, and **Tomestone HUD**.

- **Five visual styles, Recolour Studio & Style Wizard** (`/pchat setup`): **Aether Glass**, **Chronicle**, **Tomestone HUD**, **Storybook** (RP), and **Legacy**, with a two-colour Accent/Surface picker, auto-contrast, and optional **style-matched custom icon packs** across tabs, channels, inline glyphs, and player badges.
- **Storybook Roleplay mode & three RP moods**: one-click **RP** button in the tab bar (`/pchat rp`) with **Casual**, **Formal**, and **Romantic** moods, `"quote"` highlighting, dimmed `(( OOC ))`, per-speaker tints, Privacy Veil, Scene Focus partner pinning, Scene Export, and RP quick composer with a 500-byte sentence splitter.
- **Detached secondary chat windows**, **drag text selection**, **achievement links**, **Direct Chat** first-letter transfer, inline `BitmapFontIcon` graphics, `Alt` channel shortcuts, per-tab font size, item/action tooltip scooting, and **2D HUD obstacle scooting**.

Earlier in this playtest:

- **The game's Link puts links into Prime Chat's input**, and channel commands sent alone (`/s`, `/p`, `/fc`, `/t Name`) switch Prime Chat's channel.
- **Colour after item links stays intact**, and hovering item links shows the game's own item tooltip by default (Settings > Appearance > Layout > Item link hover).
- **Alliance letters** `(A)`, `(B)`, `(C)` show on alliance lines when provided by the game's alliance list.
- **Auto-translate & slash-command Tab completion**, vanilla link and player actions (**Try on**, **Compare**, **Search for item**, **Search recipes**, Journal quest click, Status tooltips, **Examine**, **View Adventurer Plate**, **Target**), plus Local/Server/Eorzea clocks, player name formats, real Linkshell names, `Ctrl+R` cycling, `/clearlog`, per-channel sounds, source filters, and window lock/click-through.

Earlier in this playtest:

- **The / key starts a command, every time**, and the game's own chat box stays empty.
- **Battle lines are not errors.** Defeats, revives and "calls for help" show under Combat in the game's colour.
- **Compact channel picker.** The channel shows as its short tag; a click opens every channel in a tray.
- **Tab row at the top or the bottom**, **no border** around the window, and a **controller button** that shows once
  you use a controller.
- **Same-sender grouping.** The name shows once, and the next lines start under the first line's text.
- **Gil and item loot apart**, each with its own tab filter and colour.
- **Party tags.** Party and alliance names in their role colour with the job, and an "Entering <duty>." line.

- **Tell tabs tidy themselves.** Close one with its ×, Ctrl+W or R2 on a controller, and it comes back with its lines
  at your next tell with that person. Right-click a tab to pin it; at logout, every unpinned tell tab hides.
- **Typing on the controller.** In controller mode, A on the input box opens an on-screen keyboard.
- **Discord's text marks and `/me`.** `*bold*`, `_italic_`, `__underline__` and `~~strikethrough~~` show as styling
  (switch it off in Settings > Appearance), and `/me waves` works in say, tells, party, FC and linkshells.
- **Links and icons.** Party Finder links open the listing, and other plugins' links work, as in the game's chat.
  Role, job and Novice Network icons in a message show as words, such as `[Tank]`.
- **Your colours.** Pick a colour for your own say and tell lines, and one for each tell partner. Seen on this PC only.
- **Party, Alliance and Raid tabs.** Party shows party chat and dice rolls, Alliance shows alliance chat, and Raid shows
  both together, marked `[P]` and `[A]`. Add them from the **+** menu or in Settings.
- **The typing channel follows where you are.** It switches to Party in a duty with your party and to Alliance in an
  alliance raid. Back outside, tabs that show Free Company chat go to Free Company if you have one, and a Raid tab goes
  back to what it had before. It waits while you are typing. You can change this or turn it off in Settings >
  Input & controller > Channel by place.

Right-click a name in chat to invite the player or open the player menu for actions available in the game. Your
chat history is saved on your PC, and nothing is uploaded. Its full description and privacy notes are on
[its page](https://github.com/H3ATS1NK/PrimeChat).

---

## Installation guide

### Before you start

You need **XIVLauncher** with **Dalamud** turned on. If you already use plugins (you can type `/xlplugins` in game and a
plugin window opens), skip to step 1.

- Get XIVLauncher from [goatcorp.github.io](https://goatcorp.github.io/), start the game through it, and make sure
  **Enable Dalamud** is ticked in XIVLauncher's settings (it is by default).
- Log in to a character. Plugins are added from inside the game.

### Step 1: add this repository (one time only)

1. In game, type **`/xlsettings`** in the chat box and press Enter. The Dalamud Settings window opens.
2. Click the **Experimental** tab.
3. Scroll down to **Custom Plugin Repositories**.
4. Copy this address and paste it into the empty box at the bottom of the list:

   ```
   https://raw.githubusercontent.com/H3ATS1NK/DalamudPlugins/main/repo.json
   ```

5. Click the **+** button next to the box. The address is added to the list.
6. Make sure the **Enabled** box on that row is ticked.
7. Click **Save and Close** at the bottom of the window.

Dalamud may show a note that custom repositories are not checked by the Dalamud team. That is expected for any plugin
that is not on the official list.

### Step 2: install a plugin

1. Type **`/xlplugins`** and press Enter. The Plugin Installer opens.
2. Click **All Plugins** on the left, then type **Sprout** or **Prime Chat** into the search box.
3. Click **Install** on the plugin you want. You can install one or both.
4. When it says it is installed:
   - **Sprout+:** its card appears on your screen. Type **`/sprout`** to show or hide it.
   - **Prime Chat:** type **`/pchat`** to open it.

### Updating

Nothing to do: Dalamud updates installed plugins when you start the game. To update straight away, open
`/xlplugins`, go to **Installed Plugins** and click **Update** if one is offered.

### Removing a plugin

Open `/xlplugins`, go to **Installed Plugins**, click the plugin and click **Uninstall**. To also stop seeing this
repository, go back to `/xlsettings` > **Experimental** and remove or untick its row.

A plugin's settings stay on your PC after you uninstall it, so they are still there if you install it again.
- Prime Chat also keeps your saved chat history. Its page explains where it is and how to delete it (see
  **Privacy** there).

---

## Troubleshooting

**A plugin doesn't show up in the search.**
- Check that the repository address is pasted exactly, the row is ticked **Enabled**, and you clicked **Save and
  Close**.
- In `/xlplugins`, make sure you are searching in **All Plugins**, not only **Installed Plugins**.
- Restart the game once. Dalamud reloads repository lists at startup.

**It says the plugin is outdated or won't load after a game patch.**
After a big game patch, Dalamud and its plugins need updating before they work again. This usually takes a few days.
Wait for the update and keep the plugin installed, and it will update itself.

**Sprout+: the line on screen goes straight through walls.**
In a zone without Sprout+'s own walkway map, and without vnavmesh, the line points straight at the goal. Follow the
arrow, or install vnavmesh for walking routes.

**Sprout+: a step doesn't tick itself off.**
Most steps tick themselves off. If one stays, right-click the card and choose **Done**, or type `/sprout done`. To
leave a step out, choose **Skip** or type `/sprout skip`.

**Prime Chat: I use another chat plugin (for example Chat 2).**
Use one chat replacement at a time. Turn the other one off in `/xlplugins` (**Installed Plugins** > that plugin >
**Disable**) before you use Prime Chat, or the two will fight over the chat window.

**Prime Chat: my chat window disappeared.**
Type `/pchat` to bring Prime Chat back. If you uninstalled Prime Chat, the game's own chat log comes back by itself.

---

## Feedback

Bugs, ideas and anything that felt confusing are all welcome.

1. Open [the issues page](https://github.com/H3ATS1NK/DalamudPlugins/issues) and click **New issue**.
2. Choose **Playtest feedback** and fill in the form. You need a free GitHub account.
3. Say which plugin and version it is, what you were doing, what you expected and what happened. For Sprout+, also say
   your starting class and city. Say whether you play with a controller or keyboard and mouse.

Please:
- **Don't paste other players' names or their chat lines.** Write "a player" instead, and blur names in screenshots.
- Before you paste lines from the Dalamud log (`/xllog`), check them for your own character name or folder paths on
  your PC, and remove those.
- Don't ask about plugins in the game's chat channels.
