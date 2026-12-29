# Symphony guide

Symphony saves a safety copy of your Logitech Harmony hubs (devices, activities, buttons) to this PC, without Logitech's servers. New in 0.2 and off unless you turn it on: Lights and plugs (Experimental), see below.

READ ONLY: Symphony only reads from the hubs. It never starts an activity, presses a button, changes a setting or installs anything on a hub.

PORTABLE: nothing is installed. Everything stays in this folder: `data\` (settings), `backups\` (safety copies) and `logs\`. Deleting the folder removes Symphony completely. The one exception is your choice: an optional copy of your settings and safety copies in a folder outside (suggested: `OneDrive\Apps\Settings\Symphony`), so they survive deleting this folder.

Nothing runs in the background. Symphony talks only to devices on your own home network, and only when you click Find hubs, Add by address or Save safety copy (or, with Lights and plugs on, open that view or click a button in it). The one thing that goes online is GitHub, when you click Check for updates.

## First start

1. Extract the zip where Symphony should live, for example `%USERPROFILE%\OneDrive\Apps\Symphony`.
2. Double-click Symphony.exe. The first time, Windows may show "Windows protected your PC": More info > Run anyway (the exe is not signed).
3. It asks two things:
   - Settings from an earlier copy: Start fresh, import one it found, or import from a folder.
   - Settings copy: none, the suggested OneDrive folder, or another folder.

## Saving a safety copy

1. The hubs must be plugged in, and this PC on the same home network.
2. Click Find hubs. Each hub that answers is listed with its name and address. Windows Firewall does not need to allow anything.
3. If a hub is missing, click Add by address and type the address your router shows for it (in UniFi: Client Devices > the hub > IP Address).
4. Click Save safety copy. It takes a few seconds per hub.
5. The copy is in `backups\` as one zip, `Symphony-safety-copy-<date>.zip`, with a folder of the same name next to it. Each hub's folder holds:
   - report.txt: a readable list of devices and activities
   - config.json: the complete setup as the hub gave it
   - other .json: state, hub details, home control data (when given)
   - manifest.json: what was saved, with a checksum per file

Personal and sign-in details are taken out before saving: email addresses, user names, passwords, tokens, the Logitech account number and account links, the phone app's id, and Bluetooth/MAC addresses. The log never holds your Windows user folder or an email address either.

## What the copy does not hold

The infrared codes themselves and the remotes' own button maps. A hub keeps those inside and does not hand them out on the network.

## Find hubs

Find hubs tries port 8088 on the addresses of the network this PC is on (at most 1022), then asks whatever answers whether it is a Harmony hub. It only looks at private home-network addresses and runs only when clicked.

## Lights and plugs (Experimental, off by default)

Turns TP-Link Kasa plugs and lights and Tapo plugs on your home network on and off, straight from this PC, without TP-Link's servers. Written from the published protocol and checked against stand-in devices; your devices are its first real test.

1. Settings tab > Experimental > Lights and plugs: On. A Lights and plugs tab appears next to Hubs (Ctrl+Tab goes to the next tab).
2. Open the Lights and plugs tab, then Find devices. If one is missing, click Add by address and type the address your router shows for it.
3. Click a row to select it (its box is ticked). The box in the heading, or Ctrl+A, selects every row. Turn on, Turn off and Adjust work on all selected rows at once, and are off while nothing is selected.
4. Adjust offers Brightness and white tone when every selected device has them, and Remove from the list. Check again reads all states again.

Only plugs, switches and lights are listed. Cameras, doorbells, hubs and any other kind of device are never listed and never connected to, whatever their name; a camera that an earlier version listed is dropped at start. (They still hear the search question, because it goes to every device on the network at once; Symphony ignores their answer.)

A device keeps working when your router gives it a new address: when a listed device doesn't answer, Symphony searches once and follows it. Fixed addresses in the router are not needed.

Tapo plugs only obey the account they were set up with. Settings tab > Tapo sign-in asks for that email and password once. Symphony sends nothing to TP-Link and keeps neither of them: it keeps a key made from them, encrypted for your Windows account, in `data\lights-signin.dat`. The email and password are not written to any file, log or settings copy, the two boxes are emptied as soon as the key is made, and the key cannot be turned back into the email. The key is never part of the settings copy. Forget sign-in deletes it.

If a Tapo plug shows "TP-Link apps only" or "Refused": its firmware only answers TP-Link's own apps, and Symphony leaves it alone. TP-Link has a setting that lets other apps in (Tapo app: Me > Third-Party Services > Third-Party Compatibility). Symphony does not ask you to use it: it applies to every device on your TP-Link account, cameras included, and brings back an older, weaker sign-in on all of them. TP-Link ships it turned off. A plug in this state keeps working in the Tapo app. `logs\symphony.log` names the sign-in method the plug reported and the step that failed.

Setting it back to Off hides everything again. The device list stays in your settings; nothing was changed on the devices.

Not in this version: colors, schedules, groups, other brands.

## Updates

About tab > Check for updates. It checks only when you click it, and needs no account: builds come from the public repository EeK9X/Symphony-builds (the source code stays private). Install update backs up your settings, checks the download's SHA-256, swaps the files and restarts.

## Settings

Settings is a tab at the top of the window. Changes apply at once and Settings stays open, so you can see the result and change your mind. Theme (Dark, Light, Match Windows); Text size (slider with five stops, 70% to 150%, 100% in the middle and by default; text and buttons grow or shrink, the window keeps its size); Lights and plugs (Experimental); safety copies folder, clear the hub list, settings copy, import earlier settings, log, app folder and Remove Symphony. Drag the window wider or narrower and everything scales with it.

## Settings copy and import

Settings that get replaced are kept: in a `data-before-<date>` folder inside the settings copy folder, or inside `data\` after an import. To bring them back: Settings tab > Import, and pick that folder. If the settings file is damaged, Symphony says so at start and offers your settings copy. If you pick a folder that holds another program's settings, the copy goes into a Symphony Settings folder inside it.

## Removing

Settings tab > Remove Symphony (or `Symphony.exe --uninstall`):

- Remove, keep my settings: copies the settings and safety copies to the settings copy folder (or one you pick) first. If that fails, nothing is removed.
- Remove, delete everything: also deletes the safety copies and the settings copy.

It deletes only files Symphony made. Anything else stays, also in the data, backups and logs folders (a safety copy you renamed, for example), and the last message lists it. Symphony changes nothing on the hubs or in Windows, so there is nothing else to put back.
