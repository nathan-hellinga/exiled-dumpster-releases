# Exiled Dumpster

A Path of Exile 2 price checker that goes through your whole dump tab while you play, and works properly with a controller.

Throw your loot in a stash tab and keep mapping. The app looks up every item on the trade site and sorts the tab into trash, decent, good and amazing. When you get back to it, you already know which few items to keep.

**[Download for Windows](https://github.com/nathan-hellinga/exiled-dumpster-releases/releases/latest)** (Windows 10 or 11, 64-bit, free)

![The dump list: 30 items sorted by price, with the most valuable one opened on the right](images/dump.png)

*A real dump tab. 30 items, 17 of them trash, and a tablet worth 1.9 divine.*

## Why

I made this for two reasons.

**The other overlays don't work with a controller.** If you play on a pad, checking a price means putting it down and reaching for the mouse and keyboard. Here the controller does all of it: open the price check, go through the mods, change the search, look at the listings, close it and carry on playing. Mouse and keyboard work too.

**Checking a dump tab by hand is a chore.** Hover, press the key, read the result, then the next one, forty times over, and nearly all of it is worth nothing. So the tab fills up and you end up vendoring the lot without looking. The app does that part for you, and you only look at what came out on top.

## Checking a single item

Hover an item and press **Alt+D**, or click in **both sticks** on a controller. It works on anything, not just what's in your dump tab.

![The price check: the item's mods on the left, matching listings on the right](images/price-check.png)

You get the price, the mods it searched for and the listings behind it. If you don't agree with the search, switch mods on or off, change the minimums and search again. The controller buttons are shown along the bottom.

With nothing under the cursor, the same hotkey opens your dump list.

## Installing

1. Download `Exiled-Dumpster-Setup-….exe` from the [latest release](https://github.com/nathan-hellinga/exiled-dumpster-releases/releases/latest) and run it.
2. Windows will probably say it "protected your PC". That's because the installer isn't signed. Click **More info**, then **Run anyway**. If you have Smart App Control turned on, Windows may refuse to run it at all.
3. Follow the setup: log in to pathofexile.com, pick your league, set up a dump tab.
4. Run the game in **windowed fullscreen**, or the price check can't show on top of it. The game has to be in English.

After that it sits in the tray and does nothing until you start the game. It updates itself: when the game starts it looks for a new version, installs it and restarts.

### The dump tab

You need a premium tab. Make it public and set the price for the whole tab to `~price 999 divine`.

It has to be public because there's no API for private stash items. The app can only see what's listed on the trade site, and the silly price is how it knows which items are yours to check. Someone may whisper you about one now and then. Ignore them.

If you don't want a dump tab, skip that step. The hotkey works without it.

<img src="images/setup.png" width="560" alt="The dump tab step of the setup">

## How it works

**Finding your items.** Every few minutes it asks the trade site what you have listed at 999 divine. New listings take a few minutes to show up there.

**Pricing them.** For each item it picks the mods people pay for, sets the minimums just under your rolls and searches for similar items. If too few come back, it loosens the search. Only instant buyout listings count, and the price is based on the cheapest one to three of them. Currency, gems, omens and the like use poe.ninja prices.

| | Worth |
|---|---|
| Trash | less than 0.15 divine |
| Decent | 0.15 to 0.5 divine |
| Good | 0.5 to 1 divine |
| Amazing | 1 divine or more |

If there isn't enough listed to compare with, it says "no price" instead of guessing.

**Staying under the limits.** The trade site limits how many searches you can do. The app sends one request at a time, stays under those limits and stops completely if the site tells it to. That makes it slow on purpose, so give a full tab some time.

Treat the prices as a hint about what deserves a second look. Check the expensive stuff yourself before you list it.

## Your account and your game

- You log in on pathofexile.com itself, in a window the app opens. It doesn't see your password, and the login stays on your PC.
- It doesn't read the game's memory or change any game files. When you press the hotkey it sends the game one Ctrl+C to copy the item, then puts your clipboard back. It sends the game nothing else.
- It has no server and collects nothing. It talks to the Path of Exile site, poe.ninja, and GitHub for updates.
- GGG doesn't officially support tools like this. Use it at your own risk.

## If something's wrong

- **The price check doesn't open.** Check that the game is in windowed fullscreen and not running as administrator, and that no other price checker is using Alt+D.
- **The dump list is empty.** Check that the tab is public and priced at exactly 999 divine, then wait a few minutes.
- **Something else.** [Open an issue](https://github.com/nathan-hellinga/exiled-dumpster-releases/issues) and say what you did and what happened. The log is under **Help > Open data and log folder** in the tray menu. It can contain your account name, so have a look before you post any of it.

To uninstall, remove it in Windows' settings like any other program. Your data stays in the `Exiled Dumpster` folder in your user folder. Delete that too if you want everything gone.

---

Not affiliated with or endorsed by Grinding Gear Games.
