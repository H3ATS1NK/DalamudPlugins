# H3ATS1NK's Dalamud plugins

A custom plugin repository for Dalamud (XIVLauncher), the plugin system for Final Fantasy XIV on PC.

| Plugin | What it does | Page |
|---|---|---|
| **Prime Chat** | A bigger, clearer chat window with easy tabs, tell tabs, search, saved history and an optional desktop window. | [github.com/H3ATS1NK/PrimeChat](https://github.com/H3ATS1NK/PrimeChat) |

Unofficial; not affiliated with or endorsed by Square Enix. Third-party tools may be against the game's terms of
service, so use them at your own risk.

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

### Step 2: install the plugin

1. Type **`/xlplugins`** and press Enter. The Plugin Installer opens.
2. Click **All Plugins** on the left, then type **Prime Chat** into the search box.
3. Click **Install** on Prime Chat.
4. When it says it is installed, type **`/pchat`** to open it.

### Updating

Nothing to do: Dalamud updates installed plugins when you start the game. To update straight away, open
`/xlplugins`, go to **Installed Plugins** and click **Update** if one is offered.

### Removing a plugin

Open `/xlplugins`, go to **Installed Plugins**, click the plugin and click **Uninstall**. To also stop seeing this
repository, go back to `/xlsettings` > **Experimental** and remove or untick its row.

Prime Chat keeps your saved chat history on your PC after you uninstall it. Its page explains where it is and how to
delete it (see **Privacy** there).

---

## Troubleshooting

**Prime Chat doesn't show up in the search.**
- Check that the repository address is pasted exactly, the row is ticked **Enabled**, and you clicked **Save and
  Close**.
- In `/xlplugins`, make sure you are searching in **All Plugins**, not only **Installed Plugins**.
- Restart the game once. Dalamud reloads repository lists at startup.

**It says the plugin is outdated or won't load after a game patch.**
After a big game patch, Dalamud and its plugins need updating before they work again. This usually takes a few days.
Wait for the update and keep the plugin installed, and it will update itself.

**I use another chat plugin (for example Chat 2).**
Use one chat replacement at a time. Turn the other one off in `/xlplugins` (**Installed Plugins** > that plugin >
**Disable**) before you use Prime Chat, or the two will fight over the chat window.

**My chat window disappeared.**
Type `/pchat` to bring Prime Chat back. If you uninstalled Prime Chat, the game's own chat log comes back by itself.

**Something else is wrong.**
Open an issue on the plugin's GitHub page (linked in the table at the top) and say what you did, what you expected,
and what happened. Please don't ask about plugins in the game's chat channels.
