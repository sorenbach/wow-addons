# Bag Ledger

A World of Warcraft (retail) add-on that tells you what to do with each item in your bags and banks, and why:
sell it, auction it, send it to an alt, store it, use it, keep it or destroy it. Then it helps you do it, one click at a time.

## [Download the newest version](https://github.com/sorenbach/wow-addons/releases/download/bag-ledger/BagLedger.zip)

This link always gives the newest version. [What's new, and all earlier changes](CHANGELOG.md)

## Install or update

1. Close World of Warcraft.
2. Unpack the zip into `World of Warcraft/_retail_/Interface/AddOns`, so that you get a folder called `BagLedger` there.
   When updating, replace the old files. Your settings and marks are kept.
3. Start the game. The first time, a short setup guide opens by itself.
4. Log in on each of your characters once **before you sell much**, so it knows who could use what.

Type `/bl` to open it.

## Good to know

- This is an early version. **Look twice before you destroy something.**
- Nothing is moved, sold or destroyed until you click. You send mails and post auctions yourself.
- In the window, Shift+click an item for its Wowhead address. Ctrl+click **Destroy** or **Disenchant** to skip "Sure?". Both can be turned off in the settings.
- It works better with [Baganator](https://www.curseforge.com/wow/addons/baganator),
  [Syndicator](https://www.curseforge.com/wow/addons/syndicator) and
  [Auctionator](https://www.curseforge.com/wow/addons/auctionator), but doesn't need them.
  In EllesmereUI Bags, it can add icons and a Sell and a Destroy category.
- Some checks may only work with the game in English.
- Something wrong? Open the settings page (`/bl config`), choose **Make a report** under Help, and send the text along with what happened. `/bl debug` does the same.

## Licence

All rights reserved: use it freely, but share the link and not the files. The full text is in the zip, along with the MIT licence of
[AllTheThings](https://github.com/ATTWoWAddon/AllTheThings), whose data it uses. Bag Ledger also uses game tables from
[wago.tools](https://wago.tools) and item research from [Warcraft Wiki](https://warcraft.wiki.gg) and Wowhead.

World of Warcraft belongs to Blizzard Entertainment. This project is not affiliated with or endorsed by Blizzard.
