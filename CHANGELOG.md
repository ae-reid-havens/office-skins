# Changelog

## 1.2.1

### Changed

- **Office and Outlook names the version it needs:** Outlook Refined 0.13.0 or later, in the readme and on the item's tooltip.
- **Sync with Outlook turns off with Outlook Refined.** When Outlook Refined is turned off while Outlook is open, **Office and Outlook** grays out again and picks change Word, Excel and PowerPoint only, until it is back.

### Fixed

- **One Outlook question at a time.** A click on **Office and Outlook** in a second window of the same app, while its question was open, opened a second question.

## 1.2.0

### Added

- **Share the skin with Outlook Refined.** With the [Outlook Refined](https://windhawk.net/mods/outlook-refined) mod installed, **Shared with > Office and Outlook** gives Word, Excel, PowerPoint and Outlook one skin: a pick in any of them shows in the others. When Outlook shows a different skin at the switch, a question asks which one both should use. The item stays grayed out until Outlook has been opened once with that mod on.

### Changed

- **Just this app moved into the Shared with menu,** in the Skin group, next to **Word, Excel and PowerPoint** and **Office and Outlook**. The item in use shows a check.
- **Eggplant redrawn** to match Outlook Refined: the frame and ribbon run from pale to deeper sage in order, where the ribbon used to be white between two sage steps.
- **Accent text stays readable** on skins whose accent is lighter than Office's blue at the same lightness. Links and accent labels on Eggplant, Midnight Orchid, Arctic Frost, Orc Hall and the light Vintage skins were as low as 1.5:1 against the ribbon. Each skin's accent shades now move together, away from the ribbon, until Office's own accent text reads there as well as it does in plain Office, up to 4.5:1; hover and pressed shades keep their order, and pale highlights stay pale. With Office's Colorful or White theme, Orc Hall's accent text stays near 3.5:1.
- **Hover shades on dark skins keep their tint:** a step lifted to keep hover and selected shades apart no longer turns more colorful than the skin's own surfaces, so Phosphor Terminal and Neon Grid's mid panes are a little calmer.

### Fixed

- **Scroll bars keep their thumb.** Turning off Office's see-through Mica frame also switched Word, Excel and PowerPoint to an older scroll bar that showed its arrows but no thumb, because Office builds both answers from one shared function. Scroll bars now keep Office's own modern look, thumb included.

## 1.1.0

### Added

- **Two Fun skins: Eggplant and Noir.** Eggplant has a sage-gray frame, a white ribbon and a purple accent, after a desktop color scheme from the 1990s. Noir is graphite black with a green accent, after the dark desktop themes of the early 2000s.

### Changed

- **Analytic Endeavors has navy panes.** The status bar and ribbon shades moved from violet-black to navy.
- **Hover and pressed shades stand out more on dark skins.** Office draws a button's hover and pressed shades a step or two from its resting shade, and some dark skins packed those steps close together (Arctic Frost, Phosphor Terminal, Neon Grid and Hazard Suit kept about half of Office's difference). Each dark skin now keeps at least three quarters of it. Analytic Endeavors and the light skins are unchanged.

## 1.0.6

### Removed

- **The one-time cleanup of what versions 1.0.0 to 1.0.2 left behind,** at the catalog reviewer's request, since 1.0.6 is the first release in the Windhawk catalog. If you ran 1.0.1 or 1.0.2 from GitHub, your earlier picks no longer move over; pick your skin again, and you can delete `HKCU\Software\office-skins` if it is still there.

## 1.0.5

### Fixed

- **A turn-off or an update always takes the Skins tab away before the mod's registry answers stop,** even when Office is slow to respond, so Office cannot write a real entry for the add-in that would hide the tab after the next start. A failed turn-off is now written to Windhawk's log.

## 1.0.4

### Changed

- **The mod is always unloaded at a turn-off or an update.** If an app still holds the Skins tab after 5 seconds, the turn-off now waits until it lets go, where earlier versions kept the old copy loaded in that app until it closed.

## 1.0.3

### Fixed

- **Office no longer keeps notes about the Skins tab's add-in after the mod is removed.** Its load count under `AddinsData` is answered as empty, and its load time under `AddInLoadTimes` is not written. What earlier versions left there is removed once.
- **Once the mod turns off, Office can no longer load it on its own** through the add-in's class.
- **Writes and deletes through the add-in's answered registry keys are dropped,** so they cannot reach other keys under `HKCU\Software`.

### Changed

- **The clean-up of what 1.0.0 to 1.0.2 left runs once for each Windows account,** not at every start.

## 1.0.2

### Changed

- **Nothing of the Skins tab's add-in is registered in Windows any more.** While the mod runs, it answers Office's own lookups for the add-in, so nothing is left behind when Office or the mod stops.
- **Your picks moved into the mod's storage in Windhawk,** one file for each Windows account, so removing the mod removes them too. The picks from 1.0.0 and 1.0.1 move over on the first start, and `HKCU\Software\office-skins` is deleted.
- **Turning the mod off or updating it takes the Skins tab away at once** and brings Office's own colors back in open apps. After turning it on or updating it, restart the app to get the tab.
- **64-bit Office on Intel and AMD PCs only;** Windows on ARM is not supported.

### Fixed

- **What the mod finds in Office's library is kept between starts again,** in a file in its storage, until the next Office update. Kept as one of Windhawk's stored values, it could fail to save from the Office apps, and the search then ran on every start.

## 1.0.1

### Fixed

- **An app that starts while another one closes no longer waits up to 2 seconds** for the other to finish removing its Skins tab registration.
- **Picks keep syncing between open apps after `HKCU\Software\office-skins` is deleted,** even when the key cannot be watched again at once: the app keeps trying.

## 1.0.0

The first public release: 16 skins for Word, Excel and PowerPoint, picked on a Skins tab.

### Added

- **16 skins for the window of Word, Excel and PowerPoint,** in three groups. Everyday: Analytic Endeavors, Blue Hills, Classic Gray, Midnight Orchid, Arctic Frost, Graph Paper and High Contrast Ink. Vintage: Vintage Blue, Vintage Silver and Vintage Black. Fun: Phosphor Terminal, Neon Grid, Starship Console, Hazard Suit, Orc Hall and Terran Console. A skin recolors the title bar, ribbon tabs, ribbon, panes, the area around the document, status bar, search box and scroll bars. Documents, workbooks and slides keep their own colors.
- **A Skins tab after View** in Word, Excel and PowerPoint, with the three skin galleries, **None** and **Surprise me**. A pick shows at once in every open app.
- **Just this app:** one app gets its own skin while the others keep the shared one.
- **Gradient:** the area around the page or slide fades from the skin color into its accent. Picking a Vintage skin turns it on.
- **Accent:** one of 16 colors in place of the skin's accent, or the skin's own.
- **Auto light/dark:** follows Windows' light or dark mode, with one skin for each.
- **Pause skin:** Office's own look in every open app for a screen share, and the skin back with one click.
- **An Analytic Endeavors group** with **Our website** and **More free tools**, which open analyticendeavors.com in your browser only when clicked.
- Two Windhawk settings, **Skin** and **Gradient background**, as the starting point, and **Advanced > Hide the Analytic Endeavors group**.
- Picks are kept in `HKCU\Software\office-skins`, so they come back when the mod is turned on again.
- Runs locally and makes no network requests. With Windows high contrast on, the mod leaves Office alone.
