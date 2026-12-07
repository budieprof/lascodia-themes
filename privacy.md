---
title: Lascodia Launcher privacy policy
permalink: /privacy/
---

# Lascodia Launcher privacy policy

*Last updated: 24 November 2026*

Lascodia Launcher is a home screen for Android. It works on your device, and keeps what it knows
about you on your device.

## What stays on your device

- **Your apps and how you use them.** The launcher lists your installed apps. With **Usage access**
  (which you turn on), it reads how long you've used each app, to show play time. This never leaves
  your device.
- **Notifications.** With **Notification access** (which you turn on), the launcher shows your
  notifications in its own notification center, lets you reply to them and keeps the last 24 hours
  of cleared notifications so you can find them again. They never leave your device.
- **Contacts.** If you allow it, search also looks through your contacts. Only on your device.
- **Settings, cover art and widgets** you choose are stored by the launcher on your device. A backup
  file is made only when you ask, and saved where you choose; it holds your settings and the cover
  pictures you picked yourself (not covers found online). **Send settings** puts the same file
  in Android's share sheet, to send with Quick Share, Bluetooth or a message of your choosing; the
  launcher sends nothing itself. A settings file opened with the launcher is only used if you say
  yes.
- **Play stats.** With Usage access, the launcher keeps its own count of each game's play time per
  day, sessions and longest session (Android keeps only about a week), so a game's stats last longer.
  It stays on your device, isn't in backups, and goes if the launcher is uninstalled.
- **Retro game folders.** If you add RetroArch's folder or a folder of games, the launcher reads
  the file names, RetroArch's playlists and box art in those folders only (Android asks you to allow
  each folder), to show the games in the Library. It reads nothing else on your storage, and a game
  opens in RetroArch or the app you chose for that folder.
- **Apps being installed.** The launcher reads Android's list of installs in progress (each app's
  name, icon and progress) to show them on Home while they download. On your device only.
- **Players.** If you add players, each one's theme, Home, favourites and kids-mode settings are
  kept with the launcher's other settings on your device, with a record of when each player was
  switched to, so each has their own play time. On your device only.

- **Calendar.** If you allow it, the Today card on Home shows your next events. Read on your device
  only.
- **The console overlay.** If you turn it on (it's an Android accessibility service, off until you
  agree to it in the launcher and switch it on in Android's settings), it sees which app is open, to
  apply app lock, kids mode, bedtime and daily limits; and it reacts to a game controller's guide,
  Select, Start, B and stick buttons and the volume keys, to open the guide menu and the volume
  pop-up. Other controller buttons still reach the game and are only noticed (to show your
  controller's button names and keep the floating button out of the way); anything you type passes
  straight through unread. When you close an app and
  Shizuku isn't on, it opens that app's App info page and presses Force stop and OK for you, reading
  that page only to find those buttons; apart from that, it doesn't read what's on the screen. It takes a screenshot when you choose Screenshot in the guide menu, saved to
  Pictures › Lascodia on your device and marked with the app that was open, so that game's page in
  the launcher can show it; and, while a game is open, a picture of it every few minutes
  and when you press the menu button, to show on the game's card on Home ("Where you left off"). Those pictures stay in the launcher's
  own storage on your device, aren't included in backups, and are deleted if you turn the feature
  off. It also shows break reminders over a game if you turn them on, and the battery's temperature
  and how fast it's going down while a game is open (read from Android, not kept). For apps you choose to leave
  their own controls to (such as a PC-game app), it stops listening to keys while they're open; for
  apps sharing the controls, the guide button goes to the app.
  Nothing it sees leaves your device.
- **Game clips.** Off until you choose Record clips in the guide menu and agree to Android's own
  screen-recording prompt (asked each time). While it's on, a notification says so, and the last
  30 seconds of the screen are kept in the launcher's memory only, and dropped as they get older.
  Nothing is saved until you choose Save last 30 seconds: then that clip is saved to
  Movies › Lascodia on your device, marked with the app that was open, so that game's page in the
  launcher can show it. No sound or microphone is recorded. Recording stops when you go back to the
  launcher, when the screen turns off, or when you tap Stop, and what was in memory is dropped.
  Clips stay on your device unless you share them yourself.
- **Shizuku or root.** If you set either up, the launcher can close apps completely and check which
  apps are running, to offer Close in an app's options and to confirm an app really closed. That
  list is read on your device only and isn't kept.
- **Wi-Fi and Bluetooth.** If you allow it, the launcher lists Wi-Fi networks and Bluetooth devices
  nearby so you can connect controllers and headphones without leaving it. On Android 13 and newer
  this uses "Nearby devices" permissions that don't give location; on older versions Android
  requires the location permission to list them. The launcher never uses or keeps your location.
- **Family features.** Parental PIN (stored only as a salted hash), kids mode, bedtime, daily limits,
  guest mode and the weekly report all stay on your device.
- **Crash log.** Off until you turn it on. Then, if the launcher crashes or freezes, it keeps a note
  of what happened on your device: the error, the launcher and Android versions and the phone's
  model, and for freezes and native crashes what Android itself recorded about the launcher's exit.
  You can read it, clear it or share it from Settings; it's never sent anywhere by the launcher, and
  never included in backups.

## What goes over the internet

- **Weather.** If you choose a town for the Today card, the launcher asks Open-Meteo
  (open-meteo.com) for its weather every half hour, sending only that town's coordinates. Searching
  for a town sends what you typed to Open-Meteo's place search. Your location is never used.
- **Theme fonts.** Each theme uses its own typeface. If your device doesn't have it, the launcher
  downloads it once from Google Fonts (fonts.googleapis.com and fonts.gstatic.com), sending only the
  font's name, and keeps it on the device. Google receives what any web request carries (such as your
  IP address); see Google's privacy policy.
- **The theme gallery.** Opening it downloads the list of themes from GitHub
  (raw.githubusercontent.com). No information about you is sent, beyond what any web request
  carries (such as your IP address). On copies not installed from Google Play, **Check now** in
  Settings downloads the same list to read the newest version number, only when you tap it, and
  **Get it** opens the download page on GitHub in your browser.
- **Box art for retro games.** Off until you turn on **Find box art online** (Settings › Retro
  games). Then, for retro games without box art, the launcher looks for it in libretro's public
  picture collection on GitHub (raw.githubusercontent.com and api.github.com), sending the games'
  names and systems. The pictures are kept on your device and deleted if you turn it off.
- **Cover art from SteamGridDB.** Off until you paste your own SteamGridDB API key and turn on
  **Cover art from SteamGridDB** (Settings › Games and libraries). Then, for games without cover art you picked
  (and PC games you put on Home from GameHub or Winlator), the launcher sends the games' names to SteamGridDB (steamgriddb.com) with your key, and downloads
  the pictures from SteamGridDB's servers. **Test key** sends one search to check the key. The key
  stays on your device: it isn't put in backup files or sent settings, and isn't kept when the
  launcher's settings are restored on another device. The pictures are kept on your device until you
  choose **Forget online covers**. See SteamGridDB's privacy policy.
- **PlayStation games.** Off unless you sign in (Settings › Games and libraries › PlayStation games) by pasting
  the sign-in code ("npsso") from your own browser session at playstation.com. The launcher sends
  that code to Sony's sign-in service (ca.account.sony.com) for the tokens Sony's PlayStation app
  uses, then asks Sony (m.np.playstation.com) for your PS5 and PS4 game list, and the PlayStation
  library page's list of the games you've bought or claimed with PlayStation Plus
  (web.np.playstation.com, at most every 6 hours, for My collection), and downloads the games'
  pictures from Sony's servers. It sends this to Sony only. The tokens, the list and the
  pictures stay on your device in the launcher's private storage: never in backups, backup files or
  sent settings. **Sign out** deletes them. This uses the PlayStation app's own sign-in, not an
  official service for other apps; see Sony's privacy policy. When you start one of these games
  from Home, the console overlay (if it's on) presses your console's button on Remote Play's first
  screen for you; it reads that screen only to find the button.
- **Epic Games library.** Off unless you sign in (Settings › Games and libraries › Epic Games
  library). You sign in on Epic's own page (epicgames.com), in a window of the launcher or in your
  browser; Epic then gives a one-time code, which the launcher reads (or you paste) and sends to
  Epic's sign-in service (account-public-service-prod03.ol.epicgames.com) for the tokens the Epic
  Games Launcher uses. The launcher reads only that code: it doesn't read or keep your password. Once you're
  signed in, the window's cookies are deleted. With the tokens it asks Epic for your library, your
  games' play time (library-service.live.use1a.on.epicgames.com) and the games' names and pictures
  (catalog-public-service-prod06.ol.epicgames.com), at most every 6 hours, and loads the pictures
  from Epic's servers. It sends this to Epic only. The tokens and the list stay in the launcher's
  private storage on your device: never in backups, backup files or sent settings. **Sign out**
  deletes them. This uses the Epic Games Launcher's own sign-in, not an official service for other
  apps; see Epic's privacy policy. My collection may also look up an Epic game's name in Steam's
  store for its description on the game's page.
- **Friends playing now.** Off until you turn on **Show friends playing** (Settings › Games and
  libraries). Then, while Home is in front, at most every 2 minutes, the launcher reads which of
  your friends are in a game: on Steam with your own key and Steam id (your friend list and their
  public profiles), and on PlayStation with your sign-in (your friend list, each friend's online
  status and profile). What it reads stays in memory only. Not in kids or guest mode.
- **Your PlayStation's status.** While the PlayStation games shelf shows on Wi-Fi, the launcher asks
  your home network whether a PS5 or PS4 is there (the same local search Remote Play uses), to say
  whether it's on or resting. That search stays on your home network.
- **Weekly checks and the privacy log.** Once a week the launcher checks that each online
  connection you use still works (one small request each, to the services above), and tells you if
  one stopped (**Tell me when a connection stops working**, Settings › Connections). **Privacy log**
  (Settings › Connections, or Backup and privacy) shows every online service the launcher used in
  the last 30 days, how often and what each is sent; that record stays on your device, never sent
  or backed up. The **Weekly play summary** (off until you turn it on) is made from play counted on
  your device and isn't sent anywhere.
- **Game details.** Off until you turn on **Game details** (Settings › Games and libraries, or the
  card on a game's page). Then, for a game's page, the launcher looks the game up in Steam's store
  (store.steampowered.com): PC, Android, Epic Games and PlayStation games by their name, Steam
  games by their Steam number. PlayStation games Steam doesn't have are looked up in the
  PlayStation Store's public data (web.np.playstation.com, no sign-in: only the game's store
  number is sent). For a game Steam has, the page also reads its latest Steam announcements
  (api.steampowered.com) and its add-ons (store.steampowered.com), sending only its Steam number,
  and asks HowLongToBeat (howlongtobeat.com, an unofficial search) how long it takes to finish,
  sending the game's name. With Game details on, My collection also looks up games' details ahead
  of time in the background, only on Wi-Fi while charging. No account or key is used. Pictures,
  the store's banners and trailers come from Steam's and PlayStation's picture and video servers
  (steamstatic.com, image.api.playstation.com) when they're shown: a trailer only when you play
  it, and the store's short looping banners only with Video previews on and on Wi-Fi. "Add to
  wishlist" on a game's page sends its Steam number to CheapShark, only when you press it. Retro
  games' pictures come from libretro's collection on GitHub. What's found stays on your device;
  turning Game details off deletes it. See Valve's, Sony's and HowLongToBeat's privacy policies.
- **Epic's free games.** Off until you turn on **Epic's free games** (Settings › Games and
  libraries). Then the launcher reads the Epic Games Store's public list of free games
  (store-site-backend-static.ak.epicgames.com) at most every 6 hours, and loads its pictures from
  Epic's servers; nothing about you or your games is sent. With its reminder on, it checks that
  list in the background to tell you a day before a free game leaves. Turning it off deletes the
  list kept. Not in kids or guest mode.
- **GeForce NOW's games.** With the GeForce NOW app installed, My collection reads GeForce NOW's
  public game list (static.nvidiagrid.net, kept a week) to show which of your games it can stream;
  the matching happens on your device.
- **Touch controls.** Only for games you give them (guide menu › More › Touch controls): the console
  overlay touches the spots you placed on that game's screen when you press their controller
  buttons, and while a slingshot spot is held it reads the controller's stick to aim. It doesn't
  read the game's screen. The spots are kept with your settings on your device (and in backups you
  make).
- **Cover art from Steam.** On unless you turn off **Cover art from Steam** (Settings › Games and libraries). For
  PC games you put on Home from GameHub or Winlator, the launcher sends each game's name to Steam's
  store search (store.steampowered.com) and downloads the matching game's store picture from
  Steam's picture servers (steamstatic.com). Nothing else is sent: no account, key or other
  information about you. The pictures are kept on your device, and deleted when you turn this off
  or choose **Forget online covers**. See Valve's privacy policy.
- **Downloaded pictures** (covers, banners and PlayStation art) are kept on your device under
  300 MB: the ones not shown for longest are deleted first, and downloaded again if they're
  needed. **Clear** (Settings › Games and libraries › Downloaded pictures) deletes them all. Covers
  you picked yourself, retro box art and games' last pictures aren't counted or deleted.
- **Connections** (Settings › Connections) shows whether each service above worked the last time it
  was used: when, and the reason if it didn't (such as "Couldn't reach Steam's store"). That record
  is kept on your device only; it isn't sent anywhere or put in backups.
- **Paid themes.** Purchases are made through Google Play. When you buy a paid theme, the launcher
  sends the purchase receipt (a token from Google Play, the product's name and the app's name) to
  the Lascodia theme server, which checks it with Google and sends back the theme. The server does
  not keep the receipt or anything else about you.

Lascodia Launcher has no ads, no analytics and no account.

## Your choices

Usage access, Notification access, the console overlay, contacts, calendar, nearby devices and
"Modify system settings" are all optional and can be turned off in Android's settings at any time;
the launcher keeps working without them.

## Contact

Questions about this policy: see the contact details on the app's Google Play page.
