[Back to the README](../README.md)

# Shared with

<p align="center"><img src="../media/just-this-app-v1.webp" alt="Just this app" width="800"></p>

*One app picking its own skin while the others keep the shared one. (The clip shows the Just this
app box from before 1.2.0; it is now the first item of the Shared with menu.)*

**Shared with**, in the **Skin** group, says which apps a pick on the Skins tab changes:

- **Just this app**: only the app you are in, in every window of it. The other apps keep the
  shared skin.
- **Word, Excel and PowerPoint**: the three together. This is where every app starts.
- **Office and Outlook**: Word, Excel, PowerPoint and Outlook together. It needs the
  [Outlook Refined](https://windhawk.net/mods/outlook-refined) mod 0.13.0 or later in Windhawk, and
  stays grayed out until Outlook has been opened once with that mod on. When Outlook Refined is turned
  off while Outlook is open, the item grays out again; turned off or removed while Outlook is closed,
  the item stays available, and a pick with it changes Word, Excel and PowerPoint.

The item in use shows a check.

## How to use it

1. Open **Shared with** in the **Skin** group of the Skins tab.
2. Pick an item. With **Just this app**, the skin showing becomes this app's own, so nothing
   changes at the click; pick a skin after that and only this app changes.

Pick **Word, Excel and PowerPoint** to go back to the skin the other apps share.

## Sharing the skin with Outlook

When you pick **Office and Outlook** while Outlook shows a different skin, a question asks which
one both should use:

- **Use this app's skin**: Outlook switches to the skin Word, Excel and PowerPoint share, the
  next time you go to its window.
- **Use Outlook's skin**: Word, Excel and PowerPoint switch to Outlook's skin.
- **Cancel** changes nothing.

When the skins already match, sync turns on without a question. From then on, a skin picked in
Outlook shows in Word, Excel and PowerPoint, and one picked on the Skins tab shows in Outlook.
The setting is one switch shared by both mods: turning it off in Outlook turns it off here too.

## Limits

- Only the skin is per app. [Gradient](gradient.md), [Accent](accent.md) and
  [Pause skin](pause.md) stay shared by every open app.
- Picking a Vintage skin with **Just this app** leaves Gradient as it is.
- With **Just this app**, [Auto light/dark](auto-light-dark.md) does not switch this app's skin.
- With **Office and Outlook**, only the skin is shared with Outlook. Gradient, Accent, Pause skin
  and Auto light/dark stay Office's own, though Outlook follows Auto light/dark's skin for the
  current Windows mode.
- An app set to **Just this app** keeps its own skin, also when a skin is picked in Outlook.
