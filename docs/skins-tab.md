[Back to the README](../README.md)

# Skins tab

<p align="center"><img src="../media/skins-tab-v1.webp" alt="The Skins tab" width="800"></p>

*The Skins tab, after View, with every pick on it.*

Word, Excel and PowerPoint get a **Skins** tab after **View**. Every pick is on it, and a pick
shows at once in every open Word, Excel and PowerPoint window.

| Group | What is in it |
|-|-|
| Skin | The **Everyday**, **Vintage** and **Fun** galleries, **None**, **Surprise me** and [Just this app](just-this-app.md) |
| Look | [Gradient](gradient.md), [Accent](accent.md) and [Auto light/dark](auto-light-dark.md) |
| Meetings | [Pause skin](pause.md) |
| Analytic Endeavors | **Our website** and **More free tools** |

Each gallery shows a preview of every skin in it; see [Skins](skins.md) for all 16. **None** puts
Office's own colors back, until you pick a skin again. **Surprise me** picks a random skin other
than the one showing. **Our website** and **More free tools** open analyticendeavors.com in your
browser. Nothing is sent before you click.

The Windhawk settings are the starting point: a change there is copied to the tab. A pick on the
tab wins until that setting changes again. See [Reference](reference.md#settings).

## How the tab gets there

The tab is a small COM add-in served by the mod itself. Nothing is registered in Windows: while
the mod runs, it answers Office's own lookups for the add-in, so Office lists and loads it like any
other, and the notes Office keeps about every add-in it loads are answered or dropped the same
way. Turning the mod off or updating it takes the tab away at once in open apps; after turning it
on or updating it, restart the app to get the tab. If an app has not let go of the tab within 5
seconds, it keeps the old copy of the mod until it closes: the skin is gone from it, and the mod
comes back in that app after a restart.

## Limits

- Turned off in one app's COM Add-ins list, the tab stays off in that app until you turn it on
  there again. The other apps keep theirs.
- **Remove** in the COM Add-ins list does not take the tab away. Untick it there, or turn off the
  mod.
- On PCs where an IT policy blocks add-ins, the tab does not appear. The **Skin** setting in
  Windhawk still sets the skin, after a restart of the app.
