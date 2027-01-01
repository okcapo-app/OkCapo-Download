# What's new in OkCapo

## 7.4

"While you play" is short now, and your key is checked in a different way.

- **What you really touch is in view.** Whether I get the PC ready on my own, whether I measure your matches, and what's open right now. The rest is under "All settings": nothing was removed, and your choices stay as they were.
- **One program, one row.** The same program could show up three times. Now it's there once, and you choose right there: Close, Leave or Never.
- **Two new names.** "Start on its own" is now "Get the PC ready on its own". "Measure FPS" is now "Measure my matches", and it asks Windows for permission just once.
- **Search finds them too.** Type "services" and I take you there.

Your key is checked in a different way too.

- **One more check, without getting in your way.** OkCapo asks the key service if your key is still good when you use a paid feature, and on its own once a day. On its own, never while you play. It sends the same things as before: the key and a fingerprint of the PC.
- **Without internet it's good for 7 days.** Then you just need to connect for a moment. There was no time limit before. If our service is down, you get the same 7 days.
- **Undoing always works,** even without internet and without a key.

One fix too: the speed test button on the Network & Wi-Fi page used to open an Italian website. Now it opens Cloudflare's.

If you install OkCapo now, two more things are different.

- **A shorter first start.** What I never touch, what I change and what I look at: three lines, plus "Read it all" if you want the details. If you play, I ask what you play even without a key.
- **A menu with 12 items instead of 17.** Related pages sit together, with two tabs at the top: "Cleanup" and "Startup", for example. Nothing is missing.

Already have OkCapo? Your menu stays as it is. If you like the short one, turn it on in Customize, under "How many items".

## 7.2

A new reminder, for when you can still do something about it before you play.

- **What's using up your processor.** If a program I know worked hard in at least two of your last matches, and it's still at it the next day, I remind you while you're not playing, so you have time to close it. Not interested? Press "Don't tell me again".

## 7.1

Three new checks for things an old guide, or an old BIOS, may have left on your PC.

- **Short stutters on Ryzen.** If your BIOS is from before April 2022, the security chip can make the PC pause for a moment. I tell you in "Your BIOS", with the steps to update it. Don't turn the chip off: some games require it.
- **A protection left off that stops VALORANT.** It's called CFG, and some guides turn it off for the whole PC. I show you how to turn it back on, one step at a time.
- **Dangerous drivers no longer blocked.** Since 2022, Windows 11 blocks them by default: if someone turned that off, you'll see it. It's for security, it doesn't give FPS.

OkCapo only reads these three things and tells you: it doesn't change them itself.

## 7.0

You can test whether one graphics setting really gives you FPS. And I look for things left on your PC that slow games down without you knowing.

- **Test a game setting.** Not sure if lowering shadows helps? Stand still in one spot and switch them back and forth three times, 2 minutes each time. Then close the game: the report card tells you if you gained FPS, if it stutters less, if there's no visible difference or if I can't tell. You'll find it in "While you play". I only read the settings file, I don't go into the game. It doesn't work with some games: it depends on when they save their settings, and display settings and those that need a game restart can't be tested this way.
- **A game that starts as if on an old Windows.** It's called compatibility: usually it was left by an old guide, or Windows suggested it after a launch that went wrong. I tell you, and almost always I remove it with one click. If the game won't start any more, you put it back from "History".
- **Developer tools left on.** They check every piece of memory and slow down the game, or the whole PC.
- **The game draws more pixels than your screen has.** That's extra work for the graphics card: I tell you how much and where to change it.
- **Texture memory in FiveM.** If you raised "Extended Texture Budget" too far for your card's memory, you'll see it. On a light server, in my test, it changed nothing.
- **More tricks on the Windows clock.** I recognise two more, with the steps to go back.
- **Fixed:** you only read "PC ready" if I have really checked the PC. And I no longer tell you to turn off a leftover that carries the name of a protection.

Things I can now spot (I haven't tried them on a PC like that yet):

- **NVIDIA card with less power than factory.** Usually a program lowered it: I tell you where to put it back.
- **11th generation Intel.** I tell you if the memory may run in half gear, and what to try in the BIOS.
- **Core Ultra 200 on an old Windows.** A piece the processor needs in games is missing.
- **An M.2 drive that takes lanes from the graphics card.** If the card runs at half width, I now mention this too.
- **Old GIGABYTE Control Center.** With animated lights, versions from before late November 2026 can make games stutter on NVIDIA cards.

I don't know yet how many FPS you gain by removing these: it depends on the game and the PC.

## 6.9

I start with your PC and get the game ready however you open it. And I spot problems I used to miss.

- **I start with the PC, no window.** Only the icon near the clock stays. If you don't want that, turn me off in "Settings". If you'd already turned me off, I stay off.
- **Open the game however you like.** From Steam, the desktop, wherever: with a key I get the PC ready all the same. So if "Start on its own" is on, you won't see the "Play" button any more. Turn it off and the button comes back. Did you press "Play" to close programs or measure FPS? In "While you play" turn on "Close them even if I open the game on my own" and "Measure every match on its own", just once. "Pause services" still needs the Windows prompt: it starts if you first press "Prepare the PC without starting the game".
- **"Don't tell me again".** If a warning keeps showing up and you don't care about it, turn it off right there with one click. Turn it back on in "Settings".
- **Stutters at a steady pace.** If the game stops for a moment at regular intervals, I tell you after two matches. If a program that reads the sensors is open and works at that same pace, I tell you what to turn off in it.
- **Windows and other games.** If Windows was doing its maintenance during the match, or you'd left another game open, you'll read it at the end.
- **Memory during a match.** If it was filling up, you see which programs were holding the most.
- **Resizable BAR, only if you need it.** With an NVIDIA card I look at the games you have: if none of them uses it, I tell you to leave the BIOS alone. NVIDIA keeps it off in FiveM.
- **NVIDIA settings left on.** High quality forced on every game, DLSS at full resolution, RTX HDR: I tell you where to turn them off. I only look there, the choice is yours.
- **New logo.** The same one in the icon and in the window.

Problems I can now spot (I haven't tried them on a real fault yet):

- **A screen connected over USB.** It can cost a lot of FPS, even if you play on another screen.
- **A USB device that disconnects while you play.** I tell you which one and how many times.
- **Windows 10 and Xbox-type controllers.** For some people FPS collapse after a while. If you have that kind of controller you'll find what to try.

Things I got wrong:

- **"Processor always ready".** On PCs without a separate graphics card it now stays off: it could take power away from the graphics.
- **Ryzen 9 9900X and 9950X.** I was taking points off over advice that tests don't agree on. Now I just mention it.
- **Very fast memory on Ryzen 3000 and 5000.** Above 3800 you usually gain little or nothing: now I tell you where it makes sense to stop.

When you activate your key, the key service records that PC, as it always has. Now I also use that to see how many PCs have OkCapo. No names and no files.

## 6.8

Now I explain warnings one step at a time, and your own matches show whether I helped.

- **Press "How to do it" on a warning.** You'll see what it means, why it matters, what you need and the steps to follow.
- **Did I help?** I measure your matches, fix the PC and measure again: you see the before and the after, even if nothing changes. In a hurry? Press "Fix now". So far I've only tried it on fake matches.
- **"Graphics card ready" for FiveM: now it goes in the right place.** Before, it ended up in a profile FiveM doesn't use: it looked on, but the game never saw it. If you had it on, with a key I fix it by myself once FiveM is closed, and while you play the card may run hotter and use more power. I've only tried it with a fake FiveM and a fake driver: if you use it, tell me how it went. "Only one frame queued" is now a separate choice, because it can lower your FPS.
- **FPS cap, even on odd numbers.** Does the game sit at 131 or 222 most of the time? That's a cap, and I no longer blame the processor. If I'm in doubt, I say so.
- **What was using the graphics card.** If it was at its limit and another program was taking a piece of it, your last match shows which one.
- **Graphics errors in GTA V, FiveM and Red Dead 2.** In "Help" type the code or give me the photo: if I know it, you'll see what to try.

Faults I now recognize (not tried on a real fault yet):

- **Graphics card that freezes.** If it happens on different days, or many times in one day, you get the steps in order.
- **A drive that's failing.** If an NVMe SSD gives new errors I warn you, so you can copy what matters. If it gets much hotter than before, it's in "PC health". I see much less of other drives, SATA and USB: always keep a copy.
- **Graphics card fan not spinning.** If the card is very hot and the fan has stopped, I warn you after the match. Not every card lets me see it, though.

BIOS and PC parts:

- **Memory or graphics card in the wrong place.** You get the steps to move them, without buying anything. With recent Radeon and Intel Arc cards Windows doesn't say how the card is fitted: you'll see how to check it yourself.
- **Did the BIOS help?** If you turn on Resizable BAR or the memory speed, after a few matches you see the FPS from before and now, even if they're the same.
- **Secure Boot and the security chip: ask a technician.** If a game needs them I still tell you, but the BIOS page no longer has the steps to turn them on yourself: if something goes wrong there isn't always a way back. It says what to tell the technician.
- **Laptops and Ryzen 9.** You'll see if the laptop holds the graphics card back, or if a Ryzen 9 is missing something for games. On laptops you can turn on "More power for the graphics card", in "While you play": I try it every other match, and where it does worse I turn it off. I haven't tried any of this on real PCs like these yet: if you have one, tell me how it went.

New repairs, with a key (tested on Windows machines broken on purpose, not yet on someone's own PC):

- **Programs that open blank.** If WebView2, a Microsoft part, is missing, I download the original and put it back.
- **Missing drivers.** I get Windows to put them back. If it doesn't have them, you'll see where to look.
- **Temporary files folder.** If it's gone, some programs won't install or start: I put it back, empty, where it was.
- **Windows recovery turned off.** You need it the day Windows won't start, so I turn it back on. Did you turn it off on purpose? Press "Leave it off".
- **Hosts file blocking Steam, Discord or Microsoft.** You read the lines and, if you want, I turn off only those.
- **PC that wakes up by itself.** You see what wakes it, and I take that permission away. You can undo it from "History". I haven't tried actually taking it away yet.

Other things:

- If NVIDIA Broadcast is open, I point it out: it uses the same card as the game. With an RTX 20 or 30 and DLSS set to "Recommended", you'll see how to pick the lighter one.
- If a guide told Windows to use only part of the processor, you get the command to use all of it again. Microsoft's commands to turn its defenses back on are there too.
- Two kinds of Windows faults I don't fix, but you'll see what to do: errors Microsoft has already admitted, and Windows giving an error when a program asks what parts the PC has.
- Next to the FPS I note the memory once a minute, to see if that's what slows the game down. It stays on your PC, only times and numbers.
- I no longer say the memory is full just because little of it is free.
- Warzone 2100 no longer gets the tips for Warzone, and the same goes for other games with similar names.
- In THE FINALS you can put back the settings an old version had changed.
- For EA anticheat errors I no longer make you uninstall anything. For graphics drivers you'll see which versions to skip.
- I write "everything as it was" only after checking again, also when you put back network, updates, audio and time. If something didn't come back, you can try again.
- If your choices get damaged, I tell you. Before, I started from scratch without saying anything.
- If you remove me from the PC, I also take away what Repair had noted in the Registry.
- The lines that promised too much are gone. And if I find nothing to fix, you'll see it before you put in a key.
- I've only tried NVIDIA Broadcast, THE FINALS and the Registry clean-up on fake ones: if you use them, tell me how it went.

## 6.7

More honest numbers with FiveM, and I only call a repair done if it holds.

- **FiveM: every server has its own numbers.** Next to the FPS you read the server's name, and I only compare the match with others on that server. Earlier matches don't say where you were: you can see them, but I don't compare them.
- **FiveM: loading no longer counts.** The loading screen pushed the average up: now it stays out. If it was in your last match, I correct it by myself and tell you the old number too.
- **FiveM: your first time in a city.** If FiveM is still downloading the server's files, I tell you. You can see that match, but I don't compare it with the others.
- **Game left open: it no longer counts.** If nobody touches the mouse, keyboard or controller for a quarter of an hour, that time stays out of the match, the comparisons and the tips. I only look at how long you've been still, never at which keys you press. If you were playing, press "I was there: always count" in the report card.
- **Spotify stays open with FiveM.** With FiveM and RedM I no longer close it. And in "While you play", next to "Always keep open", you choose the programs I must never close.
- **If you record clips, the NVIDIA overlay stays.** If you play FiveM or you're recording, I no longer tell you to turn it off.
- **Repaired, but only if it holds.** After fixing a USB port, a controller or the Wi-Fi I watch it for a minute, and only then do I say it's fine. If the same fault comes back twice in a month I don't try again: I tell you what to do by hand.
- **Clearer alerts.** If I find a problem the alert says its name, and if you press it you go right there. I only say "everything's fine" when it's true.
- **Hot graphics card: no alarm for a single match.** I warn you if it slows down from the heat on several days. In "PC health" you can read how the month went.
- **Memory: clearer BIOS steps.** I tell you to pick the line that shows your speed, not "profile 1". With DDR5 memory the screen can stay black for up to 15 minutes: now I tell you first, so you don't switch off halfway.
- **Stutters are counted the same way at high and low FPS.** Before, slower PCs had some missed.
- **Your last five matches also keep one line per second.** It's in the data folder: only times and numbers, never names.
- **Test what really helps.** A new switch in "While you play": I turn one change off and on at a time and see if it gives FPS in that game. The one that makes it run worse stays off only there. It's off until you turn it on.
- **Alerts: "Don't tell me again".** If you don't need a minor alert, turn off just that one: right-click the icon next to the clock, or go to Settings. Urgent ones can't be turned off.
- **BIOS with 13th and 14th gen Intel: fixed a mistake.** On newer versions of Windows I told you to update the BIOS even if you were already fine. Now I read the right number, and if I'm not sure I tell you, instead of sending you into the BIOS.
- **In games where you risk a ban I don't write to the settings.** PUBG, Valorant and Apex, for example: I tell you what's worth changing, and you do it from the game menu.
- **Asking for help is easier.** In "Help" you read the request before copying it, and it fits in a single Discord message. I remove your account name, nickname, folders and the servers I know by myself.
- **How it went, ready to paste in chat.** In "Last match" press "Copy how it went": you get a short text with your FPS.

## 6.6

Just one fix: I no longer stop after a match.

- **Checks and updates no longer stop after a match.** In 6.5, after the first match or a full-screen video, I stopped checking your PC's health and looking for new versions until the next time you turned it on. That was my mistake. Now I start again by myself as soon as you finish. Preparing the PC and measuring your matches always worked.

## 6.5

FiveM measured right, and an honest comparison between a prepared PC and an unprepared one.

- **FiveM measured right.** When you join a server FiveM can close and reopen by itself: now I count the match, not the menu before it.
- **Repair: I fix Windows problems for you.** The check recognizes twelve kinds: updates that won't install, sound that stopped, a disk with errors, a stuck printer, a Microsoft part a game is missing and more. You choose which ones to fix and press "Repair". First you read what I do, how long it takes and whether it can be undone.
- **What's holding your PC back.** In "While you play", on desktop PCs, you can run a 2 to 7 minute test with the game open. I slow down the graphics card and the processor for a few seconds at a time, never by more than 12%, and see which one makes FPS drop. It gives you an idea of which of the two is holding you back, before you spend money. If the numbers aren't clear, I tell you. At the end everything goes back the way it was.
- **I no longer slow down other programs.** Until now I kept them quiet while you played. I was never able to prove that it helps, so I stopped. Only heavy tasks, like Blender or OneDrive, move to the background.
- **With and without preparing the PC: a fairer comparison.** I only count matches with the same graphics and the same resolution. If you lowered them yourself, I don't take credit for those extra FPS. I also tell you how many matches I left out and why. Matches prepared before this version no longer count, because back then I also slowed down other programs: the count starts over.
- **Services turned off: I tell you which one and what to press.** If a FiveM server won't let you in because a part of Windows is off, you read its exact name, where it is and what to press, one step at a time. Some of them I can turn back on, if you say yes.
- **No more password.** OkCapo only asks your name. If you had a password you still get in, right away, and you lose nothing. You can change your name in Settings.
- **After a match I tell you what I did.** The report card shows how many programs I closed and reopened, and whether everything is back the way it was. Only numbers, never names.
- **Help: three more answers.** Whether OkCapo gets you banned, how much it costs and how to change the language.
- **Your key is found for you.** On the "Your key" page you can paste the whole message you received. If there is more than one key in it I don't choose for you: I tell you.
- **BIOS: the video for your motherboard.** If you have an ASUS, MSI, Gigabyte or ASRock desktop PC, the code you scan with your phone opens the right video straight away. Otherwise you choose the brand.
- **If I start again from another day's copy, I tell you.** It's rare: it happens when both a file and its freshest copy get damaged. History shows the day of the one I'm using and what may be missing.
- **Graphics card: no false alarms.** Some NVIDIA driver messages are not freezes: I no longer count them and they don't lower the score.
- **Internet from your phone.** When I can see that internet comes from a phone, I tell you what to do with the phone and the cable, not the router.
- **Mini PCs.** The BIOS page no longer suggests steps that mini PCs usually don't have.
- **Changed processor.** From when you change it, the report card, tips and comparisons no longer mix in matches played with the old one.
- **Tidier pages.** Aligned rows, and with very large text the game page is no longer cut off.
- **Programs recognized better.** I no longer mistake one program for another when Windows reuses the same number.
- **A disk about to fail.** I tell you in Play even if you have no games in the list yet.
- **Safer cleanup.** From old temporary files I only remove leftovers I recognize, like logs and installer files. Photos, documents and voice messages stay where they are, even if you left them there.
- **Your choices are safer.** If the file with your choices disappears or gets emptied, I restart even from the last one you made.
- **More Minecraft and more Roblox.** I recognize Minecraft when it's opened with Modrinth, MultiMC or ATLauncher too, or with a modpack that changes its name, and Roblox opened with Bloxstrap. If you have more than one Minecraft, the match goes to the right one.
- **Held at an FPS limit.** If a limit is what stops your FPS I tell you, even when it's in the NVIDIA panel or in Minecraft. Those matches stay out of the comparison with and without preparing the PC.
- **Memory read correctly.** With some motherboards I was reading half the speed: now it's the real one. And if the memory is soldered I no longer suggest adding more.
- **You can close the window while I prepare the PC.** The game still starts and I stay next to the clock.
- **More than 100 fixes.** I had the whole app read again piece by piece. The ones you notice most: on first start the buttons always stay visible, even on a small laptop; the advice is more accurate for laptops, mini PCs and two screens; heavy checks wait until the match is over.

## 6.2

OkCapo follows the health of your PC day by day, and warns you before a problem gets serious.

- **PC health.** A new page in the menu: disk space, disk wear and temperature, laptop battery and graphics card heat during matches, with a chart for each one.
- **Early warnings.** I tell you if the disk is filling up and in how many days, if the graphics card runs hotter than before, if a disk wears out fast or if the battery is dropping. The first comparisons need at least a week of diary.
- **What to buy.** A page that looks at the parts in your PC and at your measured matches: it tells you the free things first, then which purchase is worth starting with, and the ones that would waste your money. No prices and no shops.
- **A spare copy every day.** The previous values and your choices have a copy for the last 14 days: if a file gets damaged, OkCapo starts again from the good one and you can still undo everything.
- **It all stays here.** The diary is a file on your PC and is not sent to anyone.
- **More than 150 fixes.** We went through the whole app piece by piece, with new tests for every mistake we found. Here are the ones you'll notice most.
- **When you close the game, your PC always goes back to normal,** even if a hidden piece of the game stays open. And if the game doesn't start, OkCapo no longer waits forever.
- **It leaves alone what you need.** It recognizes Rockstar, anti-cheats, antivirus, TeamSpeak, Mumble and mouse, keyboard and controller tools better. Discord, Telegram, WhatsApp and Signal are no longer force-closed on their own.
- **Games are found everywhere.** FiveM and Epic games on another drive or in another folder too, and a game you just installed shows up right away.
- **More careful with graphics.** For the graphics of Fortnite and Rocket League, which have an anti-cheat, OkCapo asks before writing. With "Take care of everything", the yes you already gave counts. If you said "I'll do it myself", it leaves that game's options alone.
- **More useful notices.** If there's a problem I tell you which one, and the same notice doesn't come back every day. Fewer needless alarms with laptops, fake screens and drives you already replaced.
- **A fairer score.** The same problem counts only once, and what you fix stays when you reopen OkCapo. It may go up a little even if your PC hasn't changed.
- **More precise BIOS advice.** With Ryzen 7000 and an old BIOS, you update first and only then turn on EXPO. If your memory won't start at its speed, I suggest one step lower.
- **Better measured matches.** On FiveM, menus and loading stay out of the stutter count, long freezes are reported separately, and different drivers are compared only with the same graphics.
- **A more honest network test.** If signals get lost I tell you, and I better understand whether the problem is the Wi-Fi or the line.
- **Removing OkCapo is easier.** It can put everything back first, and tells you if something doesn't go back. The data folder also has a sheet for doing it by hand.
- **Safer updates.** I check that the new window opens on your PC: if it doesn't, you keep or get back the one you had.
- **Your key.** You can copy it whenever you like, and if you change your motherboard you reactivate it without typing it again, once it has been freed.
- **Graphics driver advice for your card.** I look at your card and tell you the right safe version for it. If a new driver raises your average FPS but makes the worst moments worse, I tell you both, with numbers.
- **Freezes during a match.** If the game stops for more than two seconds, the recording tells you. And if getting ready for a match is cut short, the next time you open OkCapo I turn the paused services back on.
- **Updates asked for while you play.** I ask you again by myself as soon as you're done.
- **Laptops, mouse and microphone.** On laptops, memory advice only suggests things you can actually do. If you change mouse it gets measured again, and a microphone turned up can be put back from History too.
- **Fixed.** When you try a new screen speed and do not answer, it always goes back after 15 seconds. Before, with a very busy PC, it could take longer.

## 6.1

Easier to read, and you can show your FPS.

- **Larger text.** In Customize you choose between normal, large and extra large. Every page changes, and the menu on the left grows with it, unless you already picked its size.
- **Your results card.** On the Play page, under the last match, you find a picture with your FPS with and without preparing the PC, to save or send to friends. Until it is ready it tells you how many matches are missing.

## 6.0

Keys are here. And OkCapo speaks English too, walks you through the BIOS and makes the same improvements on every PC.

- **The key.** The PC check, the score, the explanations, the network test and the BIOS advice are free. Fixing what can be fixed from Windows, getting games ready and measuring FPS needs a key, which works on one PC. It goes on the "Your key" page.
- **New menu.** Every page is on the left, in three groups: For gaming, PC care, If you need it. Next to them you see your PC's numbers, like the score and the programs that start by themselves. Type what you want at the top and go straight there.
- **Settings that are still heavy.** In "Your PC" you see, game by game, which ones are worth changing. Press "Do it for me" and OkCapo changes the game's settings by itself; "Do it all for me" does every game at once. With the game closed, a copy of what was there, and undo. If a game doesn't allow it, it tells you what to change. If you pick the good-looking graphics, it stops reminding you.
- **A check every day.** If you say "Take care of everything", OkCapo checks the PC again every day, when you're not using it. If an update wipes a game's settings it puts them back, and it tells you if OkCapo itself has a problem.
- **A color for everything.** Every section has its own color, the same in the menu, the title and the notices: purple for FPS, blue for updates, red for security.
- **Maximum boost.** While you play the processor stays ready, and USB, graphics card and Wi-Fi don't go to sleep: it can help with stutters, but there's no guarantee. When you quit, your previous plan comes back. It stays off on laptops and on processors it would hurt.
- **Your own menu.** Move, enlarge or hide the menu items and the tiles in "Your PC". The menu reacts to the mouse in three ways: glass drop, lens or tech. Choose from the pencil at the top.
- **Processes, live.** In "Your PC" you see how many there are, whose they are and what they use. You can close the ones from programs right there; not the ones games and security need.
- **It tells you when to restart.** Almost everything works right away. If a change only starts after a restart, you read it at the bottom, with a button to do it when you like.
- **Network card always awake.** For those on a cable: the card no longer naps between packets. It doesn't raise speed.
- **Controller and audio.** A new page: it recognises your controller, tests whether the sticks are worn, warns you if the battery is low or the game sees two of them. It also checks microphone and headphones: muted, too quiet, blocked by Windows. Your voice is not recorded.
- **Keyboard and mouse.** A new page: one click fixes what can be fixed. If a key types the letter more than once, test it there and OkCapo corrects the part that depends on Windows. What you type is never read or saved.
- **What causes the stutters.** On the Last match page turn on "Record the next match" and start the game from OkCapo: Windows asks you to confirm. When the match ends you read what made the game wait, how many times and how much time you lost, with the fix next to it when there is one. If it isn't sure, it says it doesn't know. It only reads and sends nothing. Never with Riot games, and on FiveM ask the server first.
- **Easier.** On the Improve page explanations are short: press "More" to read the rest. At the top there is a single button, "Do it for me", and OkCapo does everything.
- **Fewer processes, always.** In "While you play" you find what stays on all day and can start only when needed: programs that look for updates and widgets (where Windows allows it). If you want, it also groups the Windows services. You choose, it applies after a restart, then it counts again and tells you if it helped. Lowering the number alone gives no FPS.
- **More changes that succeed.** If Windows refuses one, the others stay done and OkCapo tells you which one failed and why.
- **Help.** Write what's happening or let OkCapo read a picture of the error: if it knows it, you get the steps to fix it. The picture stays on your PC. If that's not enough, it prepares a request to bring to our Discord.
- **EA app games, like FIFA.** OkCapo now lets the EA app open them. Before, it opened the game's file, and EA's anti-cheat could stop with "Security Violation".
- **EA and Ubisoft games bought on Steam or Epic.** Their maker's program now stays open: closing it could make them start badly.
- **More space.** Cleanup now also covers Spotify's memory, Chrome's AI model and old installers in Downloads.
- **Memory back to factory.** If some guide turned memory compression off, OkCapo notices and turns it back on with one click. If the disk is encrypted it tells you, and reminds you to keep the recovery key.
- **You see what needs the key first.** The buttons that need it carry a padlock, so you don't find out after pressing them.
- **Undo always works.** History, going back and uninstalling never ask for the key.
- **What it sends.** Only the key and a fingerprint of the PC, a number with no names in it. After that it works offline too: it checks again once a week, never while you play.

- **Italian or English.** It asks as soon as you open OkCapo for the first time, before the nickname. If you already use it, it stays in Italian: to switch, go to Settings, Language. It changes right away, without reopening.
- **Your BIOS.** A new page. It looks at the motherboard, BIOS and processor you have and says what's worth changing on that PC, what's already fine and what to leave alone. If a step is needed first, it puts it first. Inside the BIOS it doesn't change anything on its own: you decide.
- **Laptops.** With NVIDIA cards, if the laptop gives the graphics card much less power than its maximum, it now tells you and explains where to change it.
- **The same improvements, on its own.** With "Take care of everything" OkCapo also turns off Windows ads and animations, updates shared with other PCs, Edge in the background and Xbox recording, if you don't use it. On their own they don't add FPS: they remove annoyances. You can undo them in History.
- **Fewer processes while you play.** Now it also closes Chrome, WhatsApp, Telegram, Signal and Teams on its own. Whatever is playing sound, in a call or downloading stays open, and so does Discord. At the end it reopens Chrome with the same pages, except incognito ones.
- **It asks first.** If you had already said yes to 5.2, OkCapo shows you only what's new on top of that. If you say no, everything stays as before.
- **A correction.** 5.2 said it sets the graphics in FiveM and Minecraft. It also sets them in Fortnite, Rocket League and other games it knows how to set. Now the question says so.

## 5.2

Just one yes, and OkCapo takes care of the rest.

- **Take care of everything.** You say yes once and OkCapo checks the PC, fixes what can be undone, prepares the PC when you open a game and measures your matches. Before asking, it tells you what it will do. You can turn it off in Settings.
- **Only one question at first launch.** Before, there were three questions, three check boxes and a list to confirm. If you'd rather choose, click "I'll choose" and you'll find everything as before.
- **It checks again every week.** When nobody is using the PC, OkCapo runs the check again and fixes things on its own. It only tells you if it did something, if it needs a yes from you or if there's a problem.
- **One Windows prompt, not two.** The changes that apply to the whole PC and the permission to measure matches go through together. If more show up during the week, you'll find them ready with one button.
- **It sets the graphics itself.** You choose once between more FPS, balanced, better looking or keep mine. OkCapo applies it in FiveM and Minecraft, with the game closed, once per game. It also applies to games you install later. It doesn't touch the resolution.
- **If you undo a change, it stays undone.** OkCapo doesn't put back what you changed yourself. It only puts back what disappeared after a new driver or a major Windows version. In History you can see what it did on its own and undo it.
- **What it never does on its own.** It doesn't delete files, doesn't remove games and doesn't touch an open FiveM, anti-cheats or antivirus.

## 5.1

It tells you where to start, finds the right graphics for FiveM and notices if a new driver took away FPS.

- **Start here.** After the check, if there are a lot of things to look at, at the top you'll find the three that matter most on your PC. Next to each item it says what it's for: FPS, consistency, input lag, network, security, PC health or convenience. That way something convenient doesn't pass for something that gives FPS.
- **Find the right graphics for me (FiveM).** Over six matches OkCapo tries "More FPS" and "Balanced" in random order, changing the graphics with the game closed. At the end it keeps "More FPS" only if it's really worth it on your PC, otherwise "Balanced", which looks better. If the matches are too different to tell, it puts back the graphics you had. You can stop it whenever you like. It doesn't touch the resolution.
- **FPS after a new driver.** When you change the graphics card driver or Windows updates, OkCapo compares the matches of the same game from before and after. If there's a real drop it tells you, with the numbers. It needs three measured matches before and three after, and counting starts from this version.
- **One check a month.** If thirty days go by, OkCapo runs the check again on its own when nobody is using the PC and tells you the score. It only looks. You can turn it off in Settings.
- **Tricky words.** BIOS, XMP, overlay, V-Sync: under the instructions you'll find what they mean. In Help there's the page with all of them.
- **It only deletes files if you say yes.** Before, without FiveM and with "fix things on its own" on, it could also delete unneeded files by itself. Now it always asks everyone, because they don't come back.
- **VPNs and ExitLag left alone.** While you played, OkCapo was also slowing down some programs your connection goes through. Now ExitLag, NoPing, GearUP and the most used VPNs stay as they are, and so do programs that record with ffmpeg.

## 5.0

FPS counted only during matches, and a page that tells you what changes.

- **It only counts when you're playing.** Going from the menu into a match, FPS change suddenly, and it looked like a PC problem. Now the average, worst moments, chart, stutters and reasons for drops only look at the match. Under the chart you can read how many minutes were left out, and a dashed line shows where.
- **Which games.** Rocket League, Fortnite, Fall Guys, Roblox, FiveM (inside the server) and several games made with Unreal. In the others there's no way to know from outside: OkCapo counts everything as before, and tells you so. A menu you open during a match counts as part of the match.
- **How it does it.** These games write a text file on their own with what's happening: OkCapo reads the times in it and whether the map is a menu. It doesn't get inside the game, and it doesn't keep or send the names and addresses written there.
- **Honest comparisons.** Matches measured before included the menus too: for these games the "with and without the PC prepared" comparison starts again from zero.
- **The What's new page.** In the menu on the left you'll find the version you have and, for each update, everything that was added or fixed. After an update it opens on its own, once. If several versions have come out, you'll find them all open.
- **"Copy for a friend".** At the bottom of What's new, a button copies the text with the link to download OkCapo: paste it into a chat. Nothing from your PC.
- **"Check now".** In What's new and in Settings you can check right away if a new version is out, without waiting for the next day's check. The number of the one you have is also under your name, in the menu.

## 4.9

From now on OkCapo keeps itself up to date, and asking for help is easier.

- **It updates on its own.** If you say yes, when a new version comes out OkCapo downloads it, checks its signature and puts it in place of the old one: only with the window closed, never while you play and when nobody is using the PC. If the new version doesn't start, the previous one comes back. The first time you open it, it tells you. If you say no, the usual "Update" button is still there.
- **One-click report.** The "Report" button now copies it and puts it on the desktop: open the chat and press Ctrl+V. It also says whether the PC is a desktop or a laptop, whether you use a cable or Wi-Fi, how your last matches went and OkCapo's errors. No names, folders or addresses, and you're always the one who sends it.
- **Fixed:** after a one-click update, the next one could stop with "I'm still finishing the previous update" until you restarted the PC. If it happens to you while moving to this one, restart the PC and try again.

## 4.8

The biggest one so far: it measures on its own what helps you, cuts down processes with one click and has the right tips for each game.

- **Cut down processes.** A single button, in "While you play" and on the Play page: it closes the programs you don't need and reopens them at the end. It tells you how many processes it really closed, how much memory it freed, who stayed open and why. It asks you only once, then from the next match it does it on its own. It doesn't touch FiveM, calls, music that's playing or the antivirus. You reopen game stores and WhatsApp yourself.
- **It closes without making you lose anything.** First it looks at who is playing sound, who is in a call, who is downloading and who is asking you something: those stay open and it tells you why. Chrome is closed with its own Exit command and after the match it comes back with the same pages, except incognito ones.
- **Wi-Fi gets checked on its own.** OkCapo can tell if the antennas are missing, if the card freezes often, if you're stuck on the slow network or if the neighbors use your same channel, and tells you which one to set in the router. It doesn't show or send network names.
- **Mouse, keyboard and screens in the check.** OkCapo recognizes the models, tells you if the mouse talks to the PC often enough, if something is on Bluetooth when it shouldn't be and who handles their updates. On its own it keeps USB ports awake when plugged in, makes the keyboard more responsive and removes the window that opens when you press Shift five times. For screens it tells you which settings to look at in their menu.
- **After the check it fixes things on its own.** The first time you see the list and choose. If you want, from then on OkCapo right away does what it would suggest with a check mark. What you undo, it doesn't put back, and the graphics level you chose for FiveM stays yours. Everything can be undone in History, except deleted files: if you have FiveM it always asks you about those.
- **Games you haven't opened in a long time.** The check finds Steam games untouched for more than three months and how much space they take. You choose which to remove, and Steam asks you to confirm. It doesn't suggest GTA V if you have FiveM, because FiveM needs it.
- **Lighter startup with one click.** It stops all at once the programs that start with Windows and aren't needed. If you have FiveM it leaves Discord and Steam alone.
- **Better settings for all games.** OkCapo recognizes which engine a game is made with and tells you which settings to lower first, starting from the heaviest. It only looks at file names: it doesn't open or change anything. It doesn't look at Riot games.
- **Three choices for every game.** More FPS, Balanced or Better looking, with the names of the settings in its menu for more than 30 games. "Better looking" never lowers the graphics you already have, and "More FPS" never raises what's already lower. If OkCapo doesn't know a game it tells you, and only gives you tips that work almost everywhere.
- **OkCapo sets up Minecraft and FiveM.** Choose the level and click Apply, even with the game open: it writes everything as soon as you close it. You see what it changed setting by setting, it tells you if something changes afterwards, and you can put everything back the way it was.
- **Rocket League, Fortnite, Sons Of The Forest, Fall Guys, Roblox and Dead by Daylight.** OkCapo reads the settings you have now and tells you what to set: you change them from the game menu. If the NVIDIA app might put its own back, it warns you.
- **Game pictures.** Epic covers are taken from the ones you already have on the PC. If one is missing, OkCapo can ask the official store for it (Steam, Epic, Microsoft or GOG): you choose, and you can turn it off in Settings. For Riot games it doesn't ask for anything. Right-click the cover to use a picture of your own.
- **A game it doesn't know?** "Copy for OkCapo" prepares a line with its name and the names of its graphics settings, to send to whoever makes OkCapo. It doesn't include your name, your PC or your folders.
- **Rocket League.** Two settings removed, fog and distortions: they're in the game file but you can't find them in the menu.
- **Tips checked again.** FiveM, GTA V, Fortnite, Marvel Rivals, Rainbow Six Siege, Battlefield 6, ARC Raiders and others: you now start from what usually weighs the most. GTA V Enhanced has its own.
- **FiveM.** You see how many mods you've added, and a warning if you use the Enhanced version, which is still being tested.
- **DLSS, FSR and XeSS for your card.** If it finds them in the game files, it tells you which one suits the graphics card you have.
- **It checks itself.** Once a month, while you play, OkCapo tries with and without slowing down the other programs, in stretches of a few seconds, and measures. If it makes your game worse twice, it doesn't do it for a month. If it can't work it out, it tells you. If the match ends first, it picks up from there next time. You don't have to press anything. "Measure FPS" needs to be on.
- **What's holding the game back, while you play.** One line tells you if the bottleneck is the graphics card, the processor or an FPS limit. If the graphics card slows down because of an order coming from outside, usually from the power supply, it explains what to check.
- **With and without preparing the PC, in one image.** After three matches with and three without, you'll find a sheet to save or send to your friends. If the difference is too small, it says so. It doesn't include your name or your folders.
- **Memory.** The blame goes to the right part when a component gives errors. The test is tougher, leaves room for other programs and stops if you open a game. After XMP or EXPO, OkCapo keeps an eye on the PC for 30 days.
- **Line.** The test also looks at what happens when someone sends files, with at most 20 MB of random data, never yours. If the delay goes up you'll find the steps for the router.
- **Tweaks left by others.** If a program or an old guide changed certain hidden Windows values, it tells you. It puts four of them back to factory settings with one click, and you can go back. It doesn't touch what it doesn't understand.
- **Tweaker tricks: what's true.** A new page inside More.
- **Games with BattlEye.** This anti-cheat recommends keeping NVIDIA low latency off: I no longer set it there and, if I had set it, I suggest removing it.
- **It stays on.** If OkCapo next to the clock closes because of an error, it starts again on its own and writes down why.
- **Fixed, thanks to the people who tried it.** Cards like the RTX 3050 use 8 lanes from the factory: OkCapo no longer says they're running at half. If Windows has been stuck for months but says everything is fine, now you'll notice and see since when. It warns you if the NVIDIA driver is missing security fixes. With two graphics cards it says which one the temperature belongs to.
- **The page stays put.** After "Check again" you stay where you were looking.

## 4.7

Steam is found even when the PC isn't in order.

- **Steam games that didn't show up.** If a single piece of information about where Steam is was missing, all of Steam used to disappear. Now OkCapo asks several places, including the Windows list of programs, and one answer is enough.
- **It says so.** If it can't find Steam, or finds it with no games, "Check again" says so clearly.

## 4.6

It finds all your installed games, and from now on it updates with one click.

- **All your games.** Besides Steam, Epic, Riot, Roblox, Minecraft and FiveM, it now finds those from Xbox and Game Pass, EA, Ubisoft, Battle.net, GOG and Rockstar. With Steam it also looks at folders on other drives, and a game with a damaged entry no longer hides the others.
- **Only the ones really installed.** If a store still lists a game you removed, it doesn't show up here.
- **The list updates on its own.** Install or remove a game and the page changes within a few seconds. If one is missing there's "Check again", which also tells you what it discarded.
- **Just click "Update".** When a new version comes out OkCapo tells you. With one click it downloads it, checks it, puts it in place of the old one and reopens. Profile, changes and matches stay. It works from the next version: this one still has to be downloaded by hand.
- **Signed versions only.** Before installing, it checks the signature of whoever makes OkCapo and the file's fingerprint. If something doesn't match it stops, and yours stays as it is.
- **You decide when.** It never starts on its own and never while you play. You can turn the notice off in Settings.
- **If the new one won't open, you go back.** OkCapo keeps the previous version aside and puts it back on its own.

## 4.5

It does more on its own, and when it finds trouble it gives you the fix.

- **"Do it all for me" is complete.** It now also prepares FiveM, the NVIDIA graphics card for your games and, on PCs with two cards, the right one. At the end you see the numbers before and after. Game graphics are still your choice.
- **A stretched screen isn't touched.** OkCapo never changes the resolution, neither the Windows one nor the FiveM one. If FiveM in full screen is stuck at a low Hz it tells you, with the resolution you use.
- **A fix for every problem.** After the match, where possible, there's a button next to the problem: which programs to close, removing a limit on the processor, lowering FiveM textures by just one step.
- **Hidden brakes.** It finds and removes processor limits in the power plan. It recognizes wrong launch options added by certain guides, a powerful graphics card left turned off and drivers with faults written up by their makers.
- **The PC log.** If after an update the memory goes back to being slow or Resizable BAR turns off, you'll notice: OkCapo checks twice and then tells you. It all stays on your PC.
- **Who was using the line.** If the network had problems during a match, you see which programs on your PC had used the internet in that hour. In "Network & Wi-Fi" you can test how much the delay goes up when someone is downloading.
- **Laptops.** It warns you if the charger wasn't enough, if the monitor goes through the weaker card and, when plugged in, it can raise the screen's Hz.

Also fixed:

- Corrected tips about V-Sync with G-SYNC, very fast mice in FiveM and Resizable BAR: if you only play FiveM with NVIDIA, I no longer send you into the BIOS for that.
- The space check also looks at the drive where GTA V is.
- You can turn off the "Sticky Keys" window that pops up when you press Shift many times.
- OkCapo recognizes more programs for streaming, the microphone and your friends' voices, and doesn't slow them down.

## 4.4

When something goes wrong, it tells you what it was.

- **Why a game closed.** If a game closes or freezes on its own, OkCapo reads what Windows wrote (and, with FiveM, the file FiveM leaves) and explains it to you: graphics card, drive, memory, a program on top of the game, the game itself. You also see the times in the last two months. Windows says where it stopped, not always why: where it isn't known, it says so.
- **The network while you play.** If you turn it on, at the end of the match it tells you whether the trouble came from the PC, your home or the line. It starts off: to do this it sends a tiny signal every two seconds, explained in [PRIVACY.md](https://github.com/okcapo-app/OkCapo/blob/main/PRIVACY.md). It doesn't measure the game server, which may have problems of its own.
- **If the PC turns off suddenly while you play**, when you turn it back on OkCapo checks that it didn't leave anything unfinished, tells you whether it was a shutdown or a blue screen and how hot the graphics card was running.
- **The end-of-match report card.** A few lines: what was wrong, first, and what to do. If everything went well, it says so.
- With Riot games it doesn't look at any of this, not even if you add them by hand.

Also fixed:

- "Play without preparing" now really is without: before, the PC was prepared anyway, and the "How much does OkCapo help" comparison wasn't fair. Old "without" matches no longer count.
- If you close the window right after the match ends, OkCapo first finishes putting everything back to normal.
- FiveM: OkCapo no longer turns off "In-game screens". FiveM keeps it on on purpose. If it had turned it off for you, it suggests turning it back on in "Game settings".
- If you play with a stretched screen, or with your own resolution, OkCapo doesn't change it: when it raises the Hz it touches only those.
- "Input lag" always opens from the Play page, and old AMD and Intel drivers are recognized.

## 4.3

Components, laptops and real reasons.

- **Why FPS dropped.** After a measured match, under the chart there's the likely reason for the worst moment: memory almost full, slow drive, processor slowed down, a program that was working. If there was nothing strange on the PC, it says so.
- **Just one thing to do.** At the top of Play you see the most important thing, with its button. What's already fine takes one line.
- **NVIDIA graphics card ready for the game.** Two NVIDIA Control Panel settings, just for that game: they ask the card not to slow down and, in DirectX 11 games, to queue only one frame. Your inputs may respond sooner, but FPS may stay the same or drop a little. It starts off, you turn it on and it can be undone.
- **PCs with two graphics cards.** If the game uses the slower integrated one, it tells you and fixes it with a button.
- **Laptops.** It warns you if you're playing on battery or with power saving on, and tells you where to find your brand's Performance mode.
- **New checks:** the real processor speed, measured with real work, and Resizable BAR, recommended only where the manufacturers support it.
- **If the graphics card is the bottleneck** it takes you to the official automatic tuning from NVIDIA or AMD. OkCapo doesn't force anything on its own.
- **What I touch and what I don't.** A clear page before the first check. You can read it again in Settings.
- It still has to be tested on real laptops, PCs with two cards and AMD or Intel cards: if something doesn't add up, write it on the Issues page.

## 4.2

It tells you when a new version comes out.

- **It tells you when a new version comes out.** Once a day it looks at this page and, if needed, tells you with a button to download it. It doesn't send anything from your PC and you can turn it off in Settings.
- **Updating is easier.** Open the new version and it asks you itself whether to take the old one's place. Profile, changes and matches stay.
- **AMD and Intel graphics cards.** Now, when you measure a match, it also says with these cards if video memory is full or if the card slows down because of heat. For heat, the driver needs to report it to Windows. It still has to be tested on real AMD and Intel cards: if something doesn't add up, write it on the Issues page.
- **Lighter while you play** on PCs without NVIDIA: reading the graphics card cost about a quarter of a second of work each time, now less than a thousandth.

## 4.1

First version to download from here.

- New icon and logo.
- If a match is too short to measure FPS (under two minutes), the Play page says so.
