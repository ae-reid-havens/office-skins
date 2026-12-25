[Back to the README](../README.md)

# Reference

- [Settings](#settings)
- [Where your picks are kept](#where-your-picks-are-kept)
- [What it reads and keeps](#what-it-reads-and-keeps)
- [Privacy](#privacy)
- [When something looks wrong](#when-something-looks-wrong)

## Settings

In Windhawk, open the mod's **Settings** tab. The settings are the starting point: a change there
is copied to the Skins tab, and open apps with the tab switch at once, except an app set to **Just
this app**, which keeps its own skin. An app without the tab shows the change fully after a
restart. A pick on the Skins tab wins until that setting changes
again.

| Setting | What it does |
|-|-|
| Skin | The skin to start with (Analytic Endeavors by default). Open apps with the Skins tab switch at once, except one set to **Just this app**; otherwise restart the app |
| Gradient background | Fades the area around the document from the skin color into its accent (off by default) |
| Advanced > Hide the Analytic Endeavors group | Hides the two links at the end of the Skins tab (off by default); open apps follow at once |

## Where your picks are kept

Everything picked on the Skins tab is kept in a file in the mod's storage in Windhawk,
`choices-<your Windows account SID>.ini` in `C:\ProgramData\Windhawk\Engine\ModsWritable\mod-storage\office-skins` (`local@office-skins` for a copy
made with **Create a New Mod**), shared by Word, Excel and PowerPoint. After a pick, the app tells
the other open apps, so all of them switch together. Your picks come back when the mod is turned on
again, and Windhawk deletes the folder when the mod is removed. Delete your file to clear them: apps
started after that use the defaults and copy the Windhawk settings in again.

| Value | What it holds |
|-|-|
| `Skin` | The shared skin's id, or `none` |
| `<App>Skin` | One app's own skin while that app is set to **Just this app** |
| `<App>Own` | 1 while that app is set to **Just this app** |
| `SyncOutlook` | 1 while **Shared with** is set to **Office and Outlook**; the Outlook Refined mod writes it too |
| `Gradient` | 1 while **Gradient** is on, else 0 |
| `Paused` | 1 while **Pause skin** is on, else 0 |
| `AutoLightDark` | 1 while **Auto light/dark** is on, else 0 |
| `LightSkin`, `DarkSkin` | The skins **Auto light/dark** switches between |
| `Accent` | The accent, 0xRRGGBB written as a decimal number; missing for the skin's own |
| `<App>TabOff` | 1 while that app's tab is turned off in its COM Add-ins list |
| `[Outlook]` `Present`, `Skin` | Written by the Outlook Refined mod: 1 while it is turned on (it removes the section when turned off while Outlook is open), and Outlook's skin (empty for Outlook's own colors) |
| `[Office]` `Started` | Written by each Word, Excel and PowerPoint at start: the time as a decimal FILETIME. The Outlook Refined mod uses it to pick the newer of its two possible storage folders |
| `SettingSkin`, `SettingGradient` | The Windhawk **Skin** and **Gradient background** settings as last copied in, so a setting is copied again only when it changes |

`<App>` is `Word`, `Excel` or `PowerPoint`. The skin ids are `ae`, `blue`, `classic`, `orchid`,
`frost`, `paper`, `ink`, `vintageblue`, `vintagesilver`, `vintageblack`, `phosphor`, `neon`,
`starship`, `hazard`, `orc`, `terran`, `eggplant` and `noir`. An unknown or missing id reads as a default: `Skin` and
`DarkSkin` as Analytic Endeavors, `LightSkin` as Blue Hills, and `<App>Skin` as the shared skin.
Values out of range read as the defaults.

## What it reads and keeps

- **Office's own code:** the mod reads Office's user interface library through Microsoft's public
  symbols, which Windhawk downloads once per Office build. That can take a short while the first
  time after an Office update. The mod recolors what that library draws in memory; it changes no
  Office file.
- **Windows:** whether Windows' app mode is light or dark, for
  [Auto light/dark](auto-light-dark.md).
- **Your picks:** the `choices-<SID>.ini` file, above. When the Outlook Refined mod is installed,
  it reads this file too, writes its `[Outlook]` section, and with **Office and Outlook** on writes
  the shared skin and `SyncOutlook`.
- **What the mod found in Office's library:** `targets.ini` in the same folder, so later starts
  skip the search until the next Office update.
- **The Skins tab's add-in:** nothing is registered. While the mod runs, it answers Office's own
  registry and COM lookups for `OfficeSkins.Ribbon` (class
  `{02638278-BC51-4F83-BE76-A6F4766C0546}`), so Office lists and loads it like any other add-in;
  anything Office writes about the add-in's own entry is dropped. The notes Office keeps about
  every add-in it loads are handled the same way: its load count under
  `HKCU\Software\Microsoft\Office\<App>\AddinsData\OfficeSkins.Ribbon` is answered as empty,
  and the writes to it and to the add-in's value under
  `HKCU\Software\Microsoft\Office\16.0\<App>\AddInLoadTimes` are dropped. What 1.0.0 to 1.0.2
  left there is removed once, on the first start of 1.0.3. Removing the mod leaves nothing of the
  add-in in the registry.
- **Files:** only the two above, in the mod's storage folder.

## Privacy

Everything runs locally, inside Word, Excel and PowerPoint. The mod loads only into `winword.exe`,
`excel.exe` and `powerpnt.exe`. It makes no network requests, has no telemetry and sends nothing
anywhere.

**Our website** and **More free tools** on the Skins tab open analyticendeavors.com in your
browser, only when you click them. Each link carries tags that tell the site this mod (and, for
More free tools, the app) sent the visit.

The mod file is readable and not obfuscated, so you can see what it does before you install it.

## When something looks wrong

- **The Skins tab is missing.** Restart the app after turning the mod on or updating it. If it is
  still missing, look in the app's COM Add-ins list: a tab turned off there stays off in that app
  until you turn it on there again. On PCs where an IT policy blocks add-ins, the tab does not
  appear; the **Skin** setting in Windhawk still sets the skin, after a restart of the app.
- **Colors look stale right after an Office update.** Windhawk is downloading Microsoft's public
  symbols for the new Office build. Wait a moment, then restart the app.
- **Nothing changes with Windows high contrast on.** The mod leaves Office alone in high contrast.
- **The skin looks off.** Skins are made for Office's **Black** theme (File > Account > Office
  Theme). The other themes work but look less like the skin. In the Black theme, Word's
  **Switch Modes** button turns the page white or dark.
- **The title bar is not see-through.** The mod turns off the Mica effect so the skin color shows
  solid. **None** and **Pause skin** show Office's own colors, drawn solid.
- **Red stays red.** Error and warning colors are left alone.
- **Something else looks wrong after an Office update.** Pick **None** on the Skins tab, which puts
  Office's own colors back, or turn the mod off in Windhawk.

To take the mod out, turn it off or remove it in Windhawk. That puts Office's own colors back and
takes the Skins tab away in open apps at once. Turning it off keeps your picks for next time;
removing it deletes them with the rest of its storage.
