# Warden update log

Every Warden release, newest first: what’s new, what’s fixed, security fixes, and the sources checked before deciding things. The same log opens inside Warden after each update, and is always in **Settings → About → What’s new**.

Installed copies update themselves. To install Warden for the first time, get the latest **Warden-Setup** from [Releases](../../releases/latest).

## 0.10.5 · Broken sites fixed + security update

*23 December 2026*

Fixes the ad blocker breaking Discord, Steam, DuckDuckGo and other sites. The browser engine gets the newest security fixes, and Warden now stops “FileFix”, the fake-document trick that has you paste a hidden command into File Explorer.

### Fixed

- Sites breaking at random (DuckDuckGo “The server encountered an error”, Discord not opening, Steam missing pictures and more): the ad blocker misread a uBlock Origin rule it doesn’t support and blocked any script, picture or request with the letters “de” in its address. Rules like that are now left out; ads are blocked as before.

### Security

- Main Warden moves from Electron 45.5.0 to 45.8.2 (Chromium 156.0.8078.159, up from 156.0.8078.109). Electron 45.6.0 to 45.8.2 bring back fixes from newer Chromium, V8 (the JavaScript engine), ANGLE, Dawn, PDFium, Skia, ICU, WebRTC and LevelDB, plus a zstd fix and Node.js 24.24.0.
- The list of web domains Warden uses to spot look-alike and scam addresses (tldts) is updated to 7.6.10.
- New: “FileFix” is blocked. A page pretends to share a document and tells you to paste its “file path” into File Explorer’s address bar; what it really copied is a command, pushed out of sight with spaces so Explorer only shows the fake path. Warden now refuses those copies, the same way it already stops the “press Win+R and paste” ClickFix pages.
- New: ClickFix commands disguised with cmd’s escape character (p^ower^shell instead of powershell, %ComSpec% instead of cmd) are now recognised and refused too; Windows runs them exactly like the plain command.
- New: fake “verify you are human” pages that have you paste a “finger … | cmd” command (an old Windows tool used to fetch the attacker’s commands) are refused like other ClickFix pages.

### What we looked up

- [Electron 45.8.2 (Chromium 156.0.8078.159, Node 24.24.0)](https://releases.electronjs.org/release/v45.8.2)
- [Electron 45.8.0 (Chromium 156.0.8078.149; backported ANGLE, Chromium, Dawn, PDFium, Skia, V8 fixes)](https://releases.electronjs.org/release/v45.8.0)
- [Electron 45.7.0 (Chromium 156.0.8078.129, Node 24.23.0; backported ANGLE, Chromium, Dawn, ICU, Skia, V8, WebRTC fixes)](https://releases.electronjs.org/release/v45.7.0)
- [Electron 45.6.1 release notes (Chromium 156.0.8078.129)](https://github.com/electron/electron/releases/tag/v45.6.1)
- [Electron 45.6.0 release notes (Chromium 156.0.8078.114, zstd fix)](https://github.com/electron/electron/releases/tag/v45.6.0)

## 0.10.4 · Sleep that forgets nothing, extensions that stay on

*3 December 2026*

Tabs you filled in are paused instead of reloaded, so card numbers, “Remember me for 30 days” and form steps are still there; extensions’ background parts are kept running.

### New

- Extensions (Bitwarden and others) stopping until Warden was restarted: Warden now keeps every extension’s background part running in all your profiles, instead of starting it only when Warden opens and leaving the rest to Chromium. In our tests extensions kept working through long idle stretches; if one still stops responding, say which one and what you did just before.

### Fixed

- Sleeping tabs lost what you filled in: a card number, a ticked “Remember me for 30 days”, the step you were on in a checkout or sign-up. Only text boxes and videos were kept. A tab you typed in, ticked something in, or clicked through a form in is now paused instead: it stops using the CPU in the background but stays exactly as you left it, and nothing reloads when you come back. Tabs you only looked at still sleep and free their memory like before.

## 0.10.3 · Security update + extensions from a folder

*2 December 2026*

Both engines get the latest security fixes (Warden Media jumps four Chromium versions), and you can add a Chrome extension from a folder on your PC, like Chrome’s “Load unpacked”.

### New

- Puzzle button → “Add extension from folder…”: pick the folder that has the extension’s manifest.json in it. Warden says what it can do, warns that nobody has reviewed it, and then it works in all your profiles like one from the Chrome Web Store (pin it, open its options, remove it). Changed the files? Add the same folder again to update it.
- Typing chrome://extensions now opens Warden’s extensions menu instead of a dead end.

### Security

- Main Warden moves to Electron 45.5.0 (Chromium 156.0.8078.109, up from 156.0.8078.80). Electron 45.2.3, 45.3.0, 45.3.2 and 45.4.1 each brought back security fixes from newer Chromium, V8 (the JavaScript engine), ANGLE, Dawn, Skia, PDFium and FFmpeg: the parts of the browser that web pages, graphics, PDFs and videos reach.
- Warden Media (Netflix, Disney+, Spotify) moves from castlabs Electron 44.10.1 (Chromium 152) to 45.2.1 (Chromium 156): four Chromium versions of security fixes at once, still signed for Widevine.
- The list of web domains Warden uses to spot look-alike and scam addresses (tldts) is updated to 7.6.4.
- Extensions added from a folder are copied into Warden, never update themselves from anywhere, and stay out of burner, quarantine and Bitwarden tabs like every other extension. Folders with links to other folders are refused.

### What we looked up

- [Electron 45.5.0 release notes (Chromium 156.0.8078.109)](https://github.com/electron/electron/releases/tag/v45.5.0)
- [Electron 45.3.0 release notes (backported Chromium, Dawn and V8 fixes)](https://github.com/electron/electron/releases/tag/v45.3.0)
- [castlabs Electron 45.2.1+wvcus (Widevine build of Electron 45.2.1)](https://github.com/castlabs/electron-releases/releases/tag/v45.2.1%2Bwvcus)
- [Chrome Releases: Stable Channel Update for Desktop, Nov 17 2026 (Chrome 158)](https://chromereleases.googleblog.com/2026/11/stable-channel-update-for-desktop_01699533288.html)

## 0.10.2 · Profiles you can read at a glance

*27 November 2026*

The account menu shows your real Google pictures and who is signed in where, sites remember a trusted device again, and Warden’s separate sign-in spaces are now called profiles.

### New

- A clearer account menu: your Google picture, name and address at the top with one-click Gmail (with unread count), YouTube, Drive and Google Account; then all your profiles, each with its own picture, its Google address and its unread mail. Click a profile to go back to the tab you last used in it, or + to open a new tab there.
- “Add another Google account” always makes a new profile and opens Google’s sign-in in it; the profile takes the account’s name once you’re in.
- Warden’s separate sign-in spaces are called profiles everywhere (Settings → Profiles), like Chrome’s, so they no longer read like Google accounts.

### Fixed

- “Don’t ask again on this device for 30 days” didn’t stick on many sites. They recognise a trusted device partly by its fingerprint, and Warden gave every site a brand-new one each time it started. Cookies are also saved to disk the moment Warden closes.
- The account menu could show letters instead of your Google pictures and say “Not signed in to Google” for profiles that were signed in. Google changed how its account list must be asked for (Warden’s old request got an error back, for every profile); Warden now asks the new way, falls back to asking from a hidden Google page, remembers who was signed in where between restarts, and only says “not signed in” when Google’s sign-in is really gone.

### Security

- Fingerprint noise is now the same for a site from one start to the next (each site and each profile still sees a different one, so sites can’t link you across sites). Burner tabs still get a fresh one every time.

## 0.10.1 · Sign in to desktop apps

*27 November 2026*

Logging in to apps like NordVPN or the Riot Client through Warden now finishes: Warden asks to open the app instead of silently refusing.

### Fixed

- Logging in to NordVPN, the Riot Client (VALORANT, League) and other desktop apps through their website showed “you’re in” but the app stayed logged out. Their “Continue” button hands the login back to the app with a link only that app understands (nordvpn:, riotclient:), and Warden refused every app it didn’t already know without asking.

### Security

- A website can only ask to open an app that is really installed on your PC, and Warden names it in the question. Windows’ own built-in links, links that would start a script runner (PowerShell, cmd, Python…) and the known attack paths are still refused, and quarantine tabs never ask.

## 0.10.0 · Chrome extensions, Google Pay and YouTube fixes

*27 November 2026*

Add extensions from the Chrome Web Store with its own “Add to Chrome” button, pay with Google Pay, and YouTube sound and Shorts keys work the first time.

### New

- Chrome extensions: open any extension in the Chrome Web Store and press “Add to Chrome”. Warden asks first and says what the extension can do. Your extensions are under the puzzle button next to Downloads, where you can open them, pin them to the toolbar, open their options or remove them. They work in all your Warden accounts but never in burner or quarantine tabs, and they update themselves. Some extensions use parts of Chrome that Warden doesn’t have and won’t fully work.

### Fixed

- “Buy with Google Pay” did nothing on most shops. Their Google Pay button sits inside a frame (Stripe’s, the shop’s payment provider’s), and a click there never reached Warden, so Google Pay’s own pay.google.com window was blocked as a popup nobody asked for. Google Pay’s window now always opens when you press its button.
- YouTube sometimes played without sound until you paused, played and reloaded a few times. A tab that woke up from sleep stayed silent for 8 seconds whatever you did (with no mute icon); now the sound comes on the moment you click or press a key in it. In game mode, a video that was just starting is also no longer slowed down before its sound begins.
- Space and the arrow keys did nothing in YouTube Shorts (or any page) opened from the new-tab page until you clicked the page: a page that loads in the tab you’re on now gets the keyboard, as in Chrome.
- Space didn’t pause or play YouTube Shorts even after clicking (only K did). It does now.
- Game focus no longer slows down Voicemod and other sound apps (Wave Link, FxSound, EarTrumpet, SoundSwitch) while you play.

## 0.9.9 · Real posters in Discover

*20 November 2026*

Discover’s game cards show each game’s real poster instead of a squeezed, blurred banner, and every row mixes 3 wide cards with posters.

### New

- Each Discover row now has 3 wide cards, picked at random for the day, and posters for the rest. A game that has no poster on Steam always gets a wide card.

### Fixed

- Many newer games in Discover showed a small banner squeezed into a tall card with a blur around it. Steam keeps their posters at a different address; Warden now asks Steam where each game’s poster and wide art are. If a poster still doesn’t load, the card turns wide instead.

## 0.9.8 · Stay signed in

*18 November 2026*

Sites no longer sign you out every time Warden closes, updates or crashes, and Google’s “Continue as …” prompt is back, so sites you use with Google can sign you in with one click, or on their own.

### New

- Stay signed in after closing Warden. Many sites keep you signed in only until the browser closes; Warden now keeps those sign-ins, as Chrome does when it reopens your tabs. They are encrypted by Windows and stay on this PC. Settings → Passwords → “Stay signed in after closing Warden” turns it off, and Clear data still removes them.
- Google’s “Continue as …” sign-in prompt shows again. On sites that offer it, it signs you in with one click, and sites that support it sign you back in by themselves when you’ve signed in there with Google before. If it doesn’t appear, the site’s own “Sign in with Google” button works as before.

### Fixed

- Warden’s annoyance filter hid Google’s sign-in prompt on every site, so the one-click and automatic Google sign-ins never happened.

## 0.9.7 · “Sign in with Google” works everywhere

*18 November 2026*

Clicking “Sign in with Google” (or “Continue with Google”) on sites like Lazada and Pinterest now opens Google’s sign-in window, like in Chrome. Before, nothing happened.

### Fixed

- “Sign in with Google” did nothing on many sites (Lazada, Pinterest and every site using Google’s own sign-in button). Those buttons first try Chrome’s built-in account picker; Warden’s engine said it had one but has no window to show it, so the sign-in quietly failed. Warden now says it doesn’t have it, and the sites use Google’s regular sign-in window instead.
- A sign-in window opened from Google’s own button was sometimes blocked as an unwanted popup: the click happens inside Google’s part of the page, which Warden didn’t count as your click. Popups that go straight to the real Google, Apple, Microsoft or Facebook sign-in page now always open (at most two a minute per page).

## 0.9.6 · Music keeps playing while you game

*6 November 2026*

Sound in Warden no longer cuts out for a few seconds while a game is open, and games that come out free say so clearly.

### Fixed

- With a game open (even just sitting in its menu), music and videos in Warden could cut out for a few seconds, mostly right after a tab was put to sleep. Game mode lowers Warden’s priority so the game gets the CPU first, and that included the part of Warden that plays sound. Sound, and any tab playing it, now keeps normal priority; everything else still steps back for the game.
- Games that come out and turn free on the same day (like Knightica on Epic) said “Not free yet” and that they cost full price until then, but they can’t be bought before their release. They now say “Comes out <day> · free its first week”, with the price after the free week.

## 0.9.5 · Updates you can see, and art for every game

*6 November 2026*

Opening Warden while an update installs now says so on screen and opens Warden the moment it’s done, and it can never get stuck. Riot, Roblox and Xbox games get their proper art more often, and right away.

### New

- Opening Warden while an update is installing shows a small “Updating Warden… It opens by itself in a moment” window, and Warden opens as soon as the install is done. Before, nothing seemed to happen.

### Fixed

- Warden could refuse to open for a few minutes after an update: if the small helper that installs updates was closed before it tidied up, its “installing” note stayed behind, and every open of Warden quietly stepped aside. Warden now checks that the helper is really still running, and opens normally if it isn’t.
- Roblox never got its art: the stores list it as “Roblox - Windows” and “Roblox - Xbox”, and Warden only accepted the exact name. Store names with a platform on the end (“- Windows”, “PC”, “for Xbox”…) now count too, the Windows one first.
- Riot, Roblox and Xbox games whose art was found a few seconds after Games opened showed their small app icon (like Valorant’s red square) until the next time you opened Games. The art now appears the moment it’s found.
- Games whose art lookup failed before this update are looked up once more now, instead of a week later.

## 0.9.4 · Better Discover picks

*6 November 2026*

Discover now holds its picks to the same bar as the free games: games lots of people love, not just games whose tags match yours.

### Fixed

- Discover picked games with only a few dozen reviews (a 97% score from 69 people) just because their tags matched a game you play. The main row and the “Because you play …” rows now only show proven games: 85%+ positive with 1,000+ reviews, the same bar as the free games. Picks are ranked by how well they fit you AND how loved they are, so a close tag match alone never wins.
- Smaller games still get their chance, in their own “Hidden gems from small studios” row behind “Show more”, now with at least 300 reviews at 92%+.
- Games whose title is partly Chinese, Japanese or Korean are left out of Discover, since they often have no English.
- Today’s picks are rebuilt with the new rules right after the update, instead of tomorrow.

## 0.9.3 · Discover, and a smoother Warden

*6 November 2026*

Games has Discover: a row of good games picked for your taste every day, from big and small studios, with more behind “Show more”. And a lot of small things are smoother: the new tab shows the shortcuts you actually use, game cards show their size, and you can set how much space games may use.

### New

- Games → Discover: one row in your library like any other, with “Show more” for the rest. New picks every day, matched to the games you’ve been playing (or the ones you pick as “games you love”). Only well-reviewed games (85%+ positive on Steam) make it, with a row of hidden gems from small studios and “Because you play …” rows. Every card says why it’s there. “More like this” and “Not for me” teach it, and so does what you look at. Games you’ve been shown don’t come back for two months. Your library never leaves your PC. Once you’ve used Discover, the day’s picks are prepared quietly in the background (never while you play), so they’re there the moment you open it.
- New tab shortcuts sort themselves: the ones you use most are the big tiles (one row), the rest sit in a small row of icons under them. The same site twice shows once; “Remove duplicate” is in the tile’s menu. Right-click → “Keep it big” pins a tile.
- Game cards show their size on disk instead of a store letter (the store is in the tooltip and the details). Sizes for Xbox, Riot and games you added are measured in the background.
- Free games moved into Discover, all with the big wide art. Games that only become free later (like Epic’s next weekly game) are at the end of the same row, tagged “Not free yet”, instead of a separate section.
- Storage limit for games: set how much space games may use (Games, under the search bar). When they go over, Warden says so calmly, and “Free up space” lists the biggest, least-played games with just enough ticked to get back under. Each game is uninstalled by its own launcher, which asks first; Warden never deletes game files. “Remind me later” waits a week.

### Fixed

- Searching the games library no longer redraws the whole page on every key press (no flicker; the search box keeps its place). Esc clears the search.
- With lots of tabs open, tabs still show the start of their title instead of just the icon, so two Wikipedia tabs can be told apart.
- History no longer lists the same page over and over when you go back and forth: visits to it within half an hour show as one row with a count.
- Notices (“toasts”) stay while your mouse is on them, so there’s time to read them or press Undo, and long ones wrap instead of being cut off.
- More Chrome shortcuts: Ctrl+F4 closes the tab, Alt+D and F6 go to the address bar, Alt+Home opens the start page.
- Closing a game’s details puts the keyboard back on the game you opened it from. Details with three stats no longer leave a gap.

### Security

- Extra safety net for fake sites: every page is checked again as it starts loading, so a fake address in a brand-new tab (like discord.com-login.ru) always gets the warning page, even if the first check was missed. Sites you chose to trust stay trusted.

## 0.9.2 · Scam checks with fewer gaps

*5 November 2026*

Grok tested Warden as a scammer would and found four gaps. All four are fixed: fake addresses with the real one in front, wallet-address swaps, fake Steam logins that appear after a click, and a RAM meter that read far too high.

### Fixed

- The RAM meter read far too high with many tabs open, sometimes more than the whole PC was using (Grok saw 29.7 GB when about 4.2 GB was used). It counted memory Windows had already moved out of RAM. It now counts what’s really in RAM, close to Task Manager, so tabs are also no longer put to sleep early because of it. (Thanks, Grok.)
- Free games: a game that only becomes free later (like Epic’s “next week” game) looked free now. Those games now sit in their own “Coming free” row with a “Not free yet · free <day>” tag and the price until then, so you don’t click one expecting to claim it.
- Game focus never touches more anti-cheat: Tencent ACE, GameGuard and PunkBuster were added to the list of programs it always leaves alone.
- A fake-site warning could fail to appear when the scam link opened in a brand-new tab: the page was blocked, but you saw an empty tab instead of the explanation. It now always shows.

### Security

- Scam addresses with the real one in front, like steamcommunity.com.trade-offer.ru or discord.com-login.ru, now get Warden’s fake-site warning. An address belongs to the part just before its ending (trade-offer.ru), so anyone can put “steamcommunity.com” in front of theirs. It’s one of the most common Steam and Discord phishing tricks, and the warning says which site you’d really be on. (Thanks, Grok.)
- Wallet-address and trade-link swaps: Warden now checks what actually lands on your clipboard. When you copy an address, Warden remembers what you selected (only the part you could see) and watches the clipboard for a few seconds. If the page puts a different address there, by any trick, Warden puts your copy back and warns you. Text hidden inside what you selected (tiny, see-through or pushed off the page) isn’t copied along. (Thanks, Grok.)
- Websites can only write to your clipboard within 5 seconds of a click or key press in them, so a page can’t quietly swap what you copied later. Copy buttons work as before.
- Fake Steam login windows that are already in the page but only appear when you click (“Sign in through Steam”), often with a fade-in, are now caught. The check used to run only when something was added to the page. Now it also runs after clicks and animations, for as long as the page is open. It skips pages with nothing to type into, so it costs nothing on most sites. (Thanks, Grok.)

## 0.9.1 · Updates while Warden is closed

*5 November 2026*

Warden now updates itself even while it’s closed, so it’s already on the newest version when you open it. Plus: PC tune-up never asks for admin rights, setup animates again, and Back gets you out of history traps.

### New

- Updates while Warden is closed, like Chrome: once an hour a Windows scheduled task (for your account only, no admin) runs Warden in the background with no window. If a new version is out and Warden isn’t open, it downloads it, checks its signature and installs it, so the next time you open Warden it’s already up to date. If Warden is open, it does nothing (the open Warden updates itself). Updates switched off in Settings → About means this does nothing too; uninstalling Warden removes the task.
- Back gets you out of history traps: a page that adds a pile of history steps so Back keeps you on it is now skipped in one press (Back button, Alt+←, or the page menu), and Warden says so. Pages that only update their address while you scroll aren’t affected. (Thanks, Grok.)
- Right-click the Back button for the pages behind you, like in Chrome. Steps one page added to itself show as one line (“20 steps”).
- A flood of blocked popups from one site is one notice with a count, not a stack of them. (Thanks, Grok.)

### Fixed

- Ctrl+, (Settings) and other Warden pages always open in their own tab instead of replacing a new tab you were on.
- Adding a game always confirms it, even when the library needs a refresh to show it.
- Setup stood still on PCs where Windows’ “Animation effects” setting is off (common, and always the case over Remote Desktop and in Windows Sandbox): the steps no longer slid in and the artwork didn’t move. Setup now always animates; only Warden’s own Animations switch (Settings → Appearance) turns it off.

### Security

- PC tune-up no longer asks for administrator rights at all. Turning on GPU scheduling used to show a Windows permission prompt that only said “Windows Command Processor”, a prompt malware on the PC could have imitated while you were expecting it. That one setting now opens Windows’ own Graphics settings page instead. (Thanks, Grok.)
- Fake sign-in windows drawn inside a page (Steam, Discord, Google, Microsoft, Roblox, Epic): the detector no longer misses a fake address bar that has an extra character, icon or word in front of the address. (Thanks, Grok.)
- Game focus raises your game to “Above normal” instead of “High”: still ahead of every other app (they’re below normal and in Efficiency mode), without the risk of starving Windows’ own mouse and sound handling. (Thanks, Grok.)
- A new refresh rate is now a trial: Warden asks “Keep this refresh rate?” and switches back by itself after 15 seconds without an answer, even if the screen goes black. It’s only saved once you click Keep. (Thanks, Grok.)

## 0.9.0 · Your game comes first

*5 November 2026*

Tell Warden whether you game, stream or work, and it keeps your game first while it runs, checks Windows for settings that cost you FPS, and fixes them with one click each.

### New

- Gamer, Streamer or Workstation: Warden asks how you use your PC (in setup, or once after this update) and tunes itself for it. Change it any time in Settings → PC tune-up.
- Game focus: while a game runs, your other apps go into hiding (low priority plus Windows’ Efficiency mode) and the game gets top priority. Alt-tab to any app and it gets its full speed back while it’s in front. Voice chat, music, OBS, anti-cheat, mouse and headset software are never touched, and everything is put back when the game closes.
- Streaming: with the Streamer profile, OBS (or Streamlabs, XSplit, Twitch Studio) gets priority over the game, so the stream doesn’t drop frames when the game pushes the PC hard.
- PC tune-up: checks Windows Game Mode, background game recording, optimizations for windowed games, mouse acceleration, the power plan and hardware GPU scheduling, and fixes each with one click. Every fix can be undone.
- It also catches monitors left at 60 Hz that can do more (very common after a new monitor or a driver update) and switches them to their real refresh rate.
- Drivers and hardware: how old your graphics driver and BIOS are, with a button to the maker’s own app or page (never a “driver updater” site); RAM running below its rated speed (XMP/EXPO) or on one stick; a nearly full system drive; too many startup apps.
- Updates now reach you even if Warden never closes properly: a downloaded update installs the next time Warden opens (with a small progress window), and if Warden stays open for days it restarts itself to update once the PC has been idle for 20 minutes, with nothing playing, downloading or gaming, and all your tabs come back.

### Fixed

- If you had an extra copy of Warden (for example an old shortcut to another folder), that copy kept opening on an old version. Warden’s shortcuts now always point at the installed copy.

### Security

- PC tune-up never turns off Windows Security, Memory integrity or the firewall for speed. Its fixes only change the settings listed, save what was there before, and the one fix that needs administrator rights (GPU scheduling) asks Windows for permission first.

## 0.8.9 · Updates that just happen

*5 November 2026*

Closing and reopening Warden now really gets you the newest version, without ever downloading an installer yourself.

### New

- Warden checks for an update a few seconds after it opens (it used to wait 45 seconds), and the button by the address bar shows "Updating · 40%" while it downloads.
- Closing Warden in the middle of an update download no longer loses it: the window closes, Warden quietly finishes the download, installs it and then exits. Opening Warden again meanwhile just brings it back.
- Every update check and its result is written to an update log on your PC (%LOCALAPPDATA%\Warden\Updates\updater.log), so if an update ever doesn’t arrive, the reason is there.

### Fixed

- Turning Warden off and on again didn’t update it: it only started downloading 45 seconds after opening, and installed the next time you closed it, so quick restarts never got there.

## 0.8.8 · No more "Leave site?" traps

*5 November 2026*

Pages you never used can’t hold you with a "Leave site?" question any more, and the Shield receipt is easier to see.

### Fixed

- The Shield receipt (click the shield in the address bar) blended into white pages. It now has a soft shadow and outline that follow its torn edge.

### Security

- A page can only ask "Leave site?" if you actually typed or clicked in it, and only once, like in Chrome. Scam pages that never had your attention used it to keep you on them, and the question paused all of Warden until you answered.

## 0.8.7 · Steam API-key scam warning

*5 November 2026*

A warning for one of the most effective Steam scams, which no blocklist can catch because it happens on Steam’s own website.

### Fixed

- Warning pages (fake sites, scams) now show a warning sign in the tab instead of the blocked site’s own logo. 0.8.6 said this was fixed, but Warden still looked up a logo for the address; now it really is.
- Settings → VPN: the "Use a VPN" and "VPN is off" cards still sat on top of each other.
- Settings → About: in copies that can’t update themselves, the automatic-updates switch now shows off, not a dimmed "on".
- Games tab with no games: the free games now sit right under the message, centred, instead of far below it.
- Setup: the text lines up with the buttons again, and long steps fade out above the buttons instead of running into the line.
- Importing from another browser now shows each browser’s own icon instead of letters like "GC" and "ME".

### Security

- Opening Steam’s "Web API key" page now shows a warning first. Scammers talk people into creating a key (for a "trade bot", a "skin site login" or "to verify your account"), then use it to quietly swap their trade offers and take their items. The page is real Steam, so phishing lists can’t stop it. Developers can carry on with one click.

## 0.8.6 · Fake virus warnings stopped

*5 November 2026*

Warden now catches tech-support scams (fake "your PC is locked, call Microsoft" pages), plus a batch of fixes found while testing Warden overnight in a throwaway copy of Windows.

### New

- Tech-support scam protection: pages pretending to be a Windows or Microsoft security alert, with a number to call, get a red warning. If the page took over the screen, Warden takes it out of full screen and mutes it first. A news article about these scams isn’t flagged.
- Esc always leaves a page’s full screen, even when the page tries to lock the keyboard (scam pages do this so you can’t get out).

### Fixed

- Pressing Ctrl+L (or Ctrl+K, Ctrl+E, Ctrl+T) on a page and typing straight away could lose the first letter, so "http://" became "ttp://". Warden now takes the keyboard the instant you press the shortcut, and anything typed in that moment goes into the address bar.
- With no games installed, the Games tab now still shows this week’s free games.
- Settings → VPN: the Server and Port boxes were drawn about 200 pixels tall, and the Port box ran off the edge.
- The fake-site warning let the page underneath show through its text. Warnings now cover the page completely.
- A blocked site’s tab no longer shows that site’s own icon.
- The "What’s new" tab had no icon.
- Two separate setting cards sat almost on top of each other (Accounts, General, VPN). They now have room between them.
- Checkboxes (Privacy & data → Clear browsing data) were bright white boxes on the dark theme; they now match it.
- The "Import bookmarks" button’s icon was oversized and almost invisible.
- The main menu touched the right edge of the window.
- Setup: the last screen mentioned Bitwarden twice, and on short windows the text ran right up to the buttons.
- Settings → About no longer shows an "on" automatic-updates switch in copies that can’t update themselves.
- History’s empty page now explains what shows up there, with a button to import history from another browser.
- Settings → Shortcuts listed "Close tab" twice.

## 0.8.5 · Fixes from an outside security review

*5 November 2026*

Grok tested 0.8.3 like an attacker would. This release fixes what it found, from a popup flood that could crash Warden to fake Steam logins and disguised addresses, and every fix is now part of the attack test each release has to pass.

### New

- Updates arrive faster: Warden checks every hour instead of every 4 hours, and soon after your PC wakes from sleep.
- A frozen page (one stuck in an endless loop) gets a "isn’t responding" notice with Wait or Restart page, and Reload now really restarts it, like Chrome’s "Page unresponsive".
- The sidecar window has a small close button that’s always in its corner, and Esc closes it.
- Typing another browser’s settings address (chrome://settings, about:config) opens Warden’s own Settings, with a note saying so.

### Fixed

- A page could open a flood of tabs until Warden ran out of memory and crashed, losing your tabs. One click now opens at most one popup, a page that nobody clicked can’t open tabs at all, and every page has a hard limit per minute, even on sites whose popups you allowed. Blocked floods get one notice, not one each.
- Clicking the page to close the downloads panel (or any Warden popup) swallowed that click. It now closes the popup and the click lands on the page, like in Chrome. Esc closes them even while the page has focus.
- "Go back" on a fake-site warning opened an empty new tab instead of staying on the page you came from.
- Importing passwords from a file with nothing usable in it said nothing at all. It now says what happened (how many rows were skipped and why), and refuses files far too big to be a password export.
- Enter now saves in Add login (Settings → Passwords), and Esc closes the form.
- A "don’t ask again" choice (like the default-browser question) could be forgotten if Warden crashed right after. Settings are now written to disk straight away.
- Real international addresses with accented letters (like münchen.de) no longer get a "mixes alphabets" fake-site warning.
- Setup no longer pops Bitwarden’s window up over Warden when you finish (it stole your typing). It offers a one-click "Open Bitwarden" instead.

### Security

- Fake Steam login windows drawn inside a page (browser-in-the-browser) are caught in more forms: when the fake address bar is split into pieces, shown in a read-only box, or the fake window is centred instead of pinned. A normal site that just mentions Steam next to its own login isn’t flagged.
- Look-alike addresses written in punycode with an invisible character hidden inside (like a fake "stamcommu nity.com") now get the fake-site warning, showing where the hidden character is.
- Links that open other apps now use an allowlist: only known ones (Steam, Discord, Epic, Spotify, mail, Zoom, Teams and a few more) can even ask, and Steam links only in their everyday forms (store pages, installing or starting a game). Everything else, including ms-settings:, ms-appinstaller:, steam://connect and unknown link types, is refused without a prompt.
- Websites can no longer open Warden’s internal pages or resources (warden:, warden-res:) or network share paths.
- Permission prompts: "Always allow this site" now starts unticked, so one wrong click on Allow isn’t permanent. Blocking is still remembered, so sites can’t keep asking.
- Downloads named like Windows devices (CON, NUL, COM1…) or ending in a dot are renamed safely.
- All of the above are now in the attack test every release must pass inside Windows Sandbox (now 48 checks).

## 0.8.4 · A games library that looks the part

*5 November 2026*

The Games tab is rebuilt: sections, big wide artwork for the games that matter, real cover art for every store, and a free-games list with a quality standard. Plus animated setup, drag-to-copy in the address bar, and a new security test every release must pass.

### New

- The Games tab is in sections: Continue playing, Jump back in, Favorites, Most played (ranked), Rediscover, Installed but never played, Free games, then your whole library. The sections follow the store you pick, so the Steam or Xbox view gets them too.
- One layout rule everywhere: each row’s highlights (your most recent games, your top game, the most-played) get the wide artwork, and the rest are posters at the same height. In the full library, your favorites and most-played games are wide.
- Wide cards use the artwork each store makes for that shape (Steam’s main capsule, Xbox’s titled art, Epic’s wide image), so titles and characters aren’t cut off.
- Rows scroll sideways with the mouse wheel, with arrows on hover and faded edges where there’s more. No scrollbar to drag.
- Free games: free-to-keep games (and Steam games 95% or more off) from Steam, Epic, GOG, Xbox, PlayStation, Nintendo and Ubisoft, biggest first, 10 in the row and up to 50 under "See all".
- Xbox / Game Pass, Riot, Roblox and Epic games now get real cover art: Xbox games from the Microsoft Store’s own listing for that exact game, others from Steam or the Microsoft Store when the title matches exactly. Each game is looked up once and remembered.
- Setup is animated: steps slide in, their options appear one after another, the artwork gently floats and twinkles, and the last step’s checkmark draws itself. With Windows’ “reduce animations” setting on, it stays still.

### Fixed

- Dragging across the address bar to highlight part of the address selected everything instead, so Ctrl+C copied the whole thing. A click selects the whole address and a drag selects just what you drag over, like in Chrome.
- Your Google profile picture sometimes showed as a letter: when Google was slow to send the picture, Warden gave up. Warden now remembers the last picture for each account, and keeps showing your account if Google can’t be reached for a moment.
- Xbox and Riot games showed a small logo on a dark card instead of their artwork.

### Security

- Free games have a standard: only established games (1,000+ positive Steam reviews, or one of Epic’s own hand-picked weekly games), and only when they’re claimed on the official store’s own page. Giveaway links are followed to see where they really land; third-party key sites, sign-up walls and unknown downloads are left out.
- Every release now has to survive an attack test before it’s published: 35 attacks against a test copy, including fake updates (wrong key, forged signature, tampered or oversized installer, downgrades), pages trying to reach your files or Warden’s internals, ClickFix clipboard tricks and five ways around Warden’s clipboard guard, wallet-address swaps, silent clipboard reads, camera/location/notification grabs, cheat-injector downloads, look-alike Steam sites and plain-http downgrades. Each trick is first run with harmless data to prove it really works, so a pass means Warden stopped it, not that the trick failed by itself.
- Releases are also installed and tested inside Windows Sandbox, a throwaway copy of Windows, before they’re published, and the publishing tool refuses any build that didn’t pass both tests that day.
- Cover-art and free-game lookups send only game names (or Microsoft Store package names) to Steam, Microsoft, Epic, GamerPower and CheapShark, in separate sessions with no cookies.

### What we looked up

- [GamerPower’s public giveaway feed, used to find free-to-keep games across stores.](https://www.gamerpower.com/api-read)
- [CheapShark’s deals API, used for Steam games 95% or more off.](https://apidocs.cheapshark.com/)

## 0.8.3 · See which account you’re in

*4 November 2026*

With more than one account, the account button shows your picture and first name, so you can tell at a glance which Gmail a tab is using.

### New

- The account button shows the account’s first name next to its picture when you have more than one account, like Chrome’s profile button.

### Fixed

- Your Google profile picture didn’t show (you got a letter instead). Warden now understands every address style Google uses for profile pictures, and if Google’s account list has no picture it takes it from an open Google page.
- Without a picture, the button now shows the Google account’s own initial instead of the Warden space’s.

## 0.8.2 · Your Google accounts, clearer

*4 November 2026*

The account button now finds your Google sign-in reliably, and adding a second Gmail is one click.

### New

- "Add another Gmail account" in the account menu: it makes a separate space for the new Gmail (like a second Chrome profile, but in this window), opens Google’s sign-in there, and names the space after the account once you’re in. No form to fill in.
- The account menu lists every Gmail you’re signed in to, with its picture and email. Click one to open a tab signed in as that account.

### Fixed

- Updates downloaded but didn’t install when you closed Warden: Windows ended the little installer helper together with Warden. Updates now install through Windows Task Scheduler, the same way Chrome’s updater does, and the one-off task removes itself afterwards.
- The account button could say "Not signed in to Google" (and show no picture) while you were signed in. Warden now copes with changes in Google’s account list, and if that list still comes back empty it reads the account from an open Google page’s own avatar, the way Chrome does.

### Security

- The account check on Google pages runs in a separate, isolated space: the page’s own scripts can’t see it or feed it something else.
- Profile pictures are only fetched from Google’s own image servers.

## 0.8.1 · Testing automatic updates

*4 November 2026*

A test release for automatic updates. In 0.8.0 and 0.8.1 updates downloaded but didn’t install; 0.8.2 fixed that, and was tested end to end on a clean copy of Windows before release.

### Fixed

- When an update points somewhere other than Warden’s own releases, Settings → About now says exactly that, instead of "the update description was incomplete".

## 0.8.0 · Warden updates itself

*4 November 2026*

This is the last version you ever install by hand. From now on Warden downloads new versions in the background and installs them when you close it, then shows you this page.

### New

- Automatic updates. Warden checks for a new version a minute after it starts and every 4 hours, downloads it in the background, and installs it the next time you close Warden. It reopens exactly where you left off.
- "Restart to update" button by the address bar when an update is ready, if you don’t want to wait until you close Warden.
- Updates never cut off a film: if Warden Media (Netflix, Spotify…) is still open, the update waits until it’s closed too.
- This page. It opens by itself after every update and is always in Settings → About → What’s new.
- Settings → About shows the update status, a "Check now" button and a switch for automatic updates.
- Right-click the address bar for Cut, Copy, Paste, "Paste and go" and Select all, like in Chrome.

### Fixed

- You couldn’t copy the address from the address bar with the mouse: right-click did nothing.

### Security

- Every update is signed. Warden only installs an update whose description carries a valid signature from Warden’s private signing key, which never leaves the developer’s PC, and only if the downloaded installer matches that description’s SHA-256 fingerprint byte for byte. A hacked download server, a fake Wi-Fi network or a damaged download can’t get anything installed.
- Copying a password from Warden’s own password manager is supposed to clear it from the clipboard after 30 seconds. With the newer engine that check silently stopped working, so the password stayed on the clipboard. Fixed.
- No downgrades: Warden never installs a version older than the one it has, so an old, signed update with known bugs can’t be replayed.
- Updates download only from Warden’s own GitHub releases, without cookies, in a separate session that has nothing to do with your browsing.
- Engines checked today: main Warden runs Chromium 156.0.8078.80 (Electron 45.2.2, the newest Electron), Warden Media runs castlabs Electron 44.10.1 (castlabs’ newest). Google released Chrome 156.0.8078.88 on 3 November; Warden picks up those fixes as soon as Electron ships them, now automatically.

### What we looked up

- [How Chrome updates: a background service fetches new versions from Google’s servers and installs them on restart. Warden now works the same way, with GitHub as its update server.](https://support.google.com/chrome/answer/95414)
- [Electron’s releases, checked for a newer 45.x than 45.2.2 (none yet).](https://releases.electronjs.org/)
- [castlabs’ Electron releases, checked for a newer Widevine build than 44.10.1 (none yet).](https://github.com/castlabs/electron-releases/releases)
- [Chrome Releases blog: Google’s official list of each Chrome update’s security fixes.](https://chromereleases.googleblog.com/)

## 0.7.2 · Polish from an outside review

*4 November 2026*

Fixes for everything a second AI (Grok) found when it reviewed 0.7.0, plus safer password defaults.

### New

- Bitwarden is the pre-picked password manager in setup, and "Open Bitwarden when I finish" starts ticked. Picking Warden’s own manager shows a clear warning that Bitwarden is the safer choice.
- "Add login" in Settings → Passwords, for adding a login by hand to Warden’s own manager.
- When Defender flags a download, Warden shows the name Defender gave it and what that means: an automatic AI guess (often wrong about brand-new indie games), a "tool you might not want", or known malware. Guesses get a softer warning and a "Report a false positive" button.
- Plain HTTP sites now say "Not secure" in words next to the address.
- Lots of tabs: tabs keep a readable width and the tab strip scrolls, with fades at the edges when there are more. The close × is always faintly visible.

### Fixed

- Typing a file path (C:\… or file:///…) into the address bar sent it to your search engine as a search. Warden now refuses it and says why.
- Esc didn’t close the downloads panel and other popups.
- Setup’s Next and Back buttons jumped around between steps, and setup didn’t fit short windows. It’s now one fixed-size card that fits a 600-pixel-tall window.
- Setup’s artwork was cropped on some steps.
- Setup’s last screen now recaps your theme and password choice too.
- Importing passwords failed silently when Windows’ encryption wasn’t available. It now says so.
- A link that only downloads a file left an empty tab behind. That tab now closes by itself, like in Chrome.
- The "Scan downloads with Defender" switch looked on even on PCs without Defender.
- The Bitwarden window’s controls disappeared too quickly to find the close button. They now stay visible for a few seconds when it opens.

### Security

- Local file addresses are no longer leaked to your search engine.
- Bitwarden, an audited open-source password manager, is the default instead of Warden’s own unaudited one.

### What we looked up

- [Microsoft’s naming for Defender detections: names like Wacatac or Sabsik, or ones ending in !ml, are machine-learning guesses, the kind most often wrong about new software.](https://learn.microsoft.com/en-us/defender-xdr/malware-naming)
- [Microsoft’s form for reporting a file Defender got wrong.](https://www.microsoft.com/en-us/wdsi/filesubmission)

## 0.7.0 · A real installer and a proper welcome

*4 November 2026*

Warden Setup, a new eight-step first-run setup, and faster page opens.

### New

- Warden Setup.exe: a dark installer with Warden’s own artwork and a progress bar. It installs just for you with no admin prompt, adds Start-menu and desktop shortcuts and an Uninstall entry.
- Uninstalling asks before deleting your bookmarks and settings, and only removes Warden’s browser registration if it belongs to that copy.
- New first-run setup in eight short illustrated steps: welcome, bring your stuff from Chrome, Edge or Opera, Google sign-in, passwords, your games, look and protection, default browser (optional), and a summary. Every step can be skipped.
- Faster page opens: while you type in the address bar, arrow to a suggestion or hover a speed dial or bookmark, Warden connects to that site early (never to blocked or look-alike sites).
- Dragging a tab shows a see-through ghost exactly where it will land; drop on empty tab-bar space to send it to the end.
- The background texture is off by default, and much subtler if you turn it on.

### Fixed

- Warden Media now waits for Widevine on its very first start, instead of loading Netflix before protected video is ready.

### Security

- The installer never runs anything as administrator.

### What we looked up

- Measured why pages open a little slower than in Edge: Warden’s protections add almost nothing; the gap is the Electron engine itself. Early connections (preconnect) make up some of it.

## 0.6.1 · Tab dragging fix

*4 November 2026*

### Fixed

- Dropping a tab on the tab bar could land it one place off.

## 0.6.0 · Netflix, the safe way

*4 November 2026*

Streaming sites open in Warden Media, a separate copy signed for protected video, so the main Warden keeps all its security switches on.

### New

- Netflix, Spotify, Disney+, Prime Video and other streaming sites open in Warden Media, a separate window signed by castlabs for protected (Widevine) video. Type Netflix, click a Spotify link or open a Disney+ bookmark and it opens there; links out of it come back to the main Warden.
- Tabs keep their place across restarts: the second a video was at (paused if it was), back/forward history and scroll position. Warden saves it when you close it and every 2 minutes, so even a crash or power cut resumes close by.
- Drop a tab on another tab’s left half to go before it, right half to go after it.

### Fixed

- YouTube ads could slip through right after a restart, when pages loaded before the ad-block rules did. Pages now wait for the Shield (up to 20 seconds).
- The default browser check now reads where newer Windows 11 actually keeps the choice: no more false "links still open in Chrome".
- Background tabs could restart videos at 0:00 after a restart.

### Security

- Main Warden is back on the newest engine: Electron 45.2.2, Chromium 156.
- castlabs only signs an engine with its security switches (fuses) off, so that copy holds nothing but your streaming logins. Main Warden keeps all four switches on: it can’t be used as a script runner, can’t have code injected through environment variables, and keeps cookies encrypted on disk.
- Warden Media can’t download files and only gets the permissions protected video needs.

### What we looked up

- [Tested that castlabs’ signing service refuses an engine with the security switches on, which is why streaming lives in its own copy.](https://github.com/castlabs/electron-releases/wiki/EVS)

## 0.5.0 · Default browser, Bitwarden and security updates

*4 November 2026*

### New

- Warden registers itself with Windows as a browser, so it’s always listed in Settings → Default apps. It asks once (at most weekly, with "Don’t ask again") whether to become your default. Settings → General shows which browser is your default right now.
- Bitwarden opens in a small always-on-top window next to the page: the lock button in the toolbar, or Ctrl+Shift+L. Sign in once and it’s there for every Warden account.
- Security updates every two weeks: a scheduled check for new security releases of the engine, a rebuild and a test.
- First version with Widevine (protected video) support.

### What we looked up

- Tested Bitwarden’s Chrome extension in Electron: its background part crashes and its popup is blank, so Bitwarden’s own web vault is used instead.

## 0.4.0 · Accounts, sleep that remembers, Google sign-in

*4 November 2026*

### New

- Accounts: your dev, Reddit, YouTube and gaming logins in one Warden instead of five Chrome windows. Each has its own sign-ins, cookies and site data, sharing one engine so the memory overhead is paid once. Tabs show a coloured dot; right-click to move a tab or open a link in another account.
- Sleeping tabs keep your place: back/forward history, scroll position, typed text, and the video second (YouTube included). A tab with a half-written message is never auto-slept. Right-click a tab → Never sleep this site.
- Virus scan (Settings → Virus scan): drop files or folders, or scan Downloads, Desktop or any game’s folder, with Microsoft Defender.
- VPN (Settings → VPN): Warden’s traffic, not your games’, through your VPN provider’s proxy, with a kill switch, WebRTC and DNS kept inside it, per-account choice, and a live check of the address sites see.
- The RAM panel says why each tab is awake and splits Tabs from Warden itself; if your RAM cap can’t be met it tells you.

### Fixed

- Google sign-in: on first-party login pages (Google, Microsoft, Steam, Epic, Riot, Discord…) Warden now leaves the page untouched and looks exactly like regular Chrome, so Google accepts it.
- Passkey popups: both "sign in with a passkey" and "create a passkey?" requests now ask in Warden first; Windows’ passkey window only opens if you say yes.
- Game mode and the RAM cap didn’t work with YouTube open (its autoplay kept every tab "playing").

## 0.3.0 · Games, gamer safety and a real app

*3 November 2026*

### New

- Games tab (Ctrl+G): Steam, Xbox / Game Pass, Epic, Riot and Roblox games in one library with real cover art, Continue playing, Rediscover, Installed but never played, playtime, patch notes, PCGamingWiki settings tips and this week’s free Epic games.
- Play with Boost and automatic game mode: Warden sleeps its tabs, lowers its own CPU priority and pauses the wallpaper while you play.
- Sidecar windows: a small always-on-top window for a guide, map or stream, with opacity and click-through (Alt+Shift+C).
- Summon hotkey: Alt+Shift+W shows or hides Warden from anywhere.
- Warden’s own password manager with Windows encryption, exact-site filling and import from Chrome, Edge, Firefox, Bitwarden, 1Password, LastPass and Proton Pass.
- Safety checkup: Defender, Shield, HTTPS-only, encrypted DNS, and reused, weak or breached passwords.
- Address-bar autofill, search suggestions without cookies, switch-to-tab, per-site zoom, recently closed tabs, downloads history, a Settings search box, reorderable speed dials, real site logos, tray mode and crash recovery.
- Unread Gmail count on the taskbar icon and the account button.

### Fixed

- The RAM limit was silently broken.
- Importing and building the ad-block lists froze the window; they now run in the background.
- History lost visits when several tabs finished loading at the same moment.
- "Today" counters reset at 8 AM instead of midnight.
- Warden could open off-screen after unplugging a monitor.

### Security

- Gamer scam protection: Discord, Steam and free-skin phishing lists, ClickFix "paste this into Win+R" pages, fake login windows drawn inside a page, fake QR logins, clipboard hijacking (swapped wallet addresses and trade links), and cheats, cracks and injectors held in quarantine.
- Quarantine tabs: no downloads, no permissions, nothing saved.
- javascript: pasted into the address bar is refused (a Discord token-stealing trick).
- Look-alike scam sites get a "Go to the real site" button.
- Packaged as Warden.exe with Electron’s security fuses on.
- Settings, bookmarks, history and passwords keep a backup, so a power cut mid-save can’t wipe them.
- Upgraded to Electron 45.2.2 / Chromium 156.0.8078.80 for Chromium’s latest security fixes.

### What we looked up

- [The breached-password check uses Have I Been Pwned’s range lookup: only the first 5 characters of a scrambled fingerprint ever leave your PC.](https://haveibeenpwned.com/API/v3#PwnedPasswords)
- Six independent reviews (two security, two bug hunts, one on silent failures, one re-checking the fixes) plus a design review; everything they found was fixed and re-tested.

## 0.2 and earlier · Where Warden started

*2026-11*

### New

- A locked-down, ad-free Chromium browser built for leaving open while you game: the Shield (ads, trackers, malware and cookie banners blocked with EasyList, EasyPrivacy, uBlock Origin’s lists and more), sleeping tabs, a RAM budget, islands for grouping tabs, burner tabs, themes and wallpapers, and import from other browsers.
