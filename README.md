# SVRaidBot

[![Latest version](https://img.shields.io/github/v/release/hexbyt3/SVRaidBot?label=latest%20version)](https://github.com/hexbyt3/SVRaidBot/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/hexbyt3/SVRaidBot/total?color=violet)](https://github.com/hexbyt3/SVRaidBot/releases)

SVRaidBot hosts Tera Raids in Pokémon Scarlet and Violet for you, all day long. It runs on your PC, controls your Switch over Wi-Fi, and posts each raid in your Discord server so people can join.

**[Download the latest version](https://github.com/hexbyt3/SVRaidBot/releases/latest)** (get the file called `SVRaidBot.exe`)

![SVRaidBot with a bot running](https://github.com/user-attachments/assets/9d9b5244-9403-420d-8099-c6579b503073)

## Watch how to set it up

Three short videos. Watch them in order and follow along.

| 1. Make your Discord bot | 2. Set up the program | 3. Commands and raids |
|:---:|:---:|:---:|
| [![Watch video 1](docs/images/video-1.jpg)](https://genpkm.com/assets/images/tutorials/raidbot-1-discord-bot.mp4) | [![Watch video 2](docs/images/video-2.jpg)](https://genpkm.com/assets/images/tutorials/raidbot-2-program.mp4) | [![Watch video 3](docs/images/video-3.jpg)](https://genpkm.com/assets/images/tutorials/raidbot-3-commands.mp4) |

Would you rather read? Every step is written out below.

## Contents

- [What you need](#what-you-need)
- [Step 1: Get your Switch ready](#step-1-get-your-switch-ready)
- [Step 2: Make your Discord bot](#step-2-make-your-discord-bot)
- [Step 3: Set up the program](#step-3-set-up-the-program)
- [Step 4: Make yourself the boss](#step-4-make-yourself-the-boss)
- [Something isn't working](#something-isnt-working)
- [Choosing your raids](#choosing-your-raids)
- [All the commands](#all-the-commands)
- [Settings worth knowing](#settings-worth-knowing)
- [Control it from your phone](#control-it-from-your-phone)

---

## What you need

- **A Switch with custom firmware (Atmosphere).** The bot can't work on a regular Switch.
- **Pokémon Scarlet or Violet, version 4.0.0,** played far enough that you can do Tera Raids.
- **Nintendo Switch Online,** because the raids are hosted online.
- **A Windows PC** on the same home network as your Switch.
- **A Discord server** that you own or manage.

> [!WARNING]
> Going online with custom firmware can get a Switch banned by Nintendo. Use a console and an account you can afford to lose. The bot also changes your save (raids, story progress, where you're standing), so don't use a save you care about.

---

## Step 1: Get your Switch ready

**Install sys-botbase.** This is the small add-on that lets your PC control your Switch.

1. Download the `.zip` from the [sys-botbase page](https://github.com/olliz0r/sys-botbase/releases/latest). You need version 2.4 or newer.
2. Unzip it. You'll see a folder named `atmosphere`.
3. Copy that folder to the main level of your Switch's SD card. If it asks to merge folders, say yes.
4. Restart your Switch into Atmosphere. The HOME button on a docked Joy-Con glows during startup when it's installed right.

**Get the game ready.** In Scarlet or Violet, open Options and set these:

| Option | Set it to |
|---|---|
| Text Speed | **Fast** (the bot won't start without this) |
| Give Nicknames | **Off** |
| Send to Boxes | **Automatic** |
| Autosave | **Off** |

Then stand right in front of a Tera Raid crystal, **save your game**, and leave it running.

**Get the Switch ready.**

- Turn off Auto-Sleep: System Settings > Sleep Mode.
- Write down your Switch's IP address: System Settings > Internet. It looks like `192.168.1.50`. If you can't find it there, look for the Switch in your router's list of devices.

---

## Step 2: Make your Discord bot

▶️ [Watch this step](https://genpkm.com/assets/images/tutorials/raidbot-1-discord-bot.mp4)

This makes the bot account that will sit in your server.

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications) and sign in with **your own Discord account**. The bot only takes owner commands from the account that made it.
2. Click **New Application**, give it a name, and click **Create**.
3. Click **Bot** on the left. Click **Reset Token**, then copy the token. You only get to see it once, so paste it somewhere safe.
4. Stay on the Bot page and scroll down to **Privileged Gateway Intents**. Turn on **Message Content Intent**, then save.

> [!IMPORTANT]
> **Don't skip Message Content Intent.** Without it, your bot shows as online but ignores every command you type. This is the most common reason commands don't work.

5. Click **Installation** on the left. Under **Guild Install**, add the `bot` scope. Then add these permissions and save:
   - View Channels
   - Send Messages
   - Embed Links
   - Attach Files
   - Read Message History
   - Add Reactions
   - Manage Messages
6. Copy the **Install Link** on that same page, open it in your browser, choose **Add to server**, and pick your server.

Your bot is now in your server. It'll show as offline until you finish Step 3.

> [!CAUTION]
> Your token is your bot's password. Never share it or show it in a screenshot. If it gets out, click **Reset Token** to get a new one.

---

## Step 3: Set up the program

▶️ [Watch this step](https://genpkm.com/assets/images/tutorials/raidbot-2-program.mp4)

1. Make a new folder on your PC, put [`SVRaidBot.exe`](https://github.com/hexbyt3/SVRaidBot/releases/latest) in it, and open it. If Windows warns you about it, click **More info**, then **Run anyway**.

2. On the **BOTS** page, type your Switch's IP address in the first box. Leave the other boxes alone and click **ADD BOT**.

   ![Type the IP address, then click ADD BOT](docs/images/add-bot.png)

3. Click **CONFIGURATION**, click the little arrow next to **Discord**, and paste your token into **Token**.

   ![Where the token and command prefix go](docs/images/token.png)

4. Look at **CommandPrefix**, right under Token. This is the symbol you type before every command. It starts out as **`$`**. You can change it to something else, like `!`, but whatever is in that box is what you have to type.

5. Click **START ALL** at the top.

   ![Click START ALL](docs/images/start.png)

Now two things should happen:

- Your bot turns **online** in Discord.
- Your Switch starts moving on its own. The bot will close and reopen the game. That's normal.

You don't have to add any raids to get going. If your list is empty, the bot adds two shiny raids for you.

> [!NOTE]
> The **X** in the corner only hides the program down by the clock. It keeps running. To really close it, click **EXIT** on the left.

---

## Step 4: Make yourself the boss

▶️ [Watch this step](https://genpkm.com/assets/images/tutorials/raidbot-3-commands.mp4)

Your bot has to be **online** in Discord before you do this.

Go to your Discord server and type these one at a time. If you changed your prefix, use yours in place of `$`.

| Type this | Where | What it does |
|---|---|---|
| `$ping` | Any channel | Checks that the bot can hear you. It should answer. |
| `$addSudo @YourName` | Any channel | Puts you in charge. Tag **yourself**, not the bot. |
| `$aec` | The channel where you want raids | Posts every raid in this channel. |

The bot answers each one. Your next raid will show up in the channel you picked. **You're done!**

To get into a raid, people click the ✅ under the post and the bot sends them the raid code in a private message.

**Want commands to work in only one channel?** Type `$addChannel` there. Once you've added one channel, the bot stops taking commands in every other channel, except from you.

---

## Something isn't working

### The bot doesn't answer my commands

Go down this list in order. It's nearly always one of the first three.

1. **Is the bot online in Discord?** If not, click **START ALL**. The bot only comes online after you do.
2. **Are you using the right symbol?** It starts out as `$`, so it's `$addSudo`, not `!addSudo`. Check **CommandPrefix** under CONFIGURATION > Discord.
3. **Is Message Content Intent on?** Check [Step 2](#step-2-make-your-discord-bot), number 4. After you turn it on, click **EXIT** and open the program again. To test it, tag the bot instead of using the symbol: `@YourBot ping`. If that works and `$ping` doesn't, this is your problem. [You can also just keep tagging the bot](#tag-the-bot-instead-of-using-a-symbol).
4. **Can the bot see the channel?** Make sure it's allowed to view the channel and send messages there.

### Tag the bot instead of using a symbol

Every command also works if you tag the bot first and leave off the `$`. This works even when Message Content Intent is off:

- `@YourBot ping`
- `@YourBot addSudo @YourName`
- `@YourBot aec`

**Is your bot in big servers?** Once 10,000 or more people can see your bot, Discord makes you apply for Message Content Intent, and you can lose it until they approve you. The bot switches over by itself and keeps running, but everyone has to tag it to use commands in a server. The `$` still works in private messages to the bot. You can apply in the Developer Portal.

### The bot answers with an error

| The bot says | What to do |
|---|---|
| Command can only be run by the owner of the bot | Use the Discord account that made the bot in the Developer Portal. The bot must belong to you, not to a Developer Portal team. |
| You are not permitted to run this command | Run `$addSudo @YourName` first. |
| You can't use that command here | Commands are limited to certain channels. The bot's owner can type `$addChannel` in this one. |

### The bot is offline

Click **SYSTEM LOGS** and look for a line about Discord. If it says the token was rejected, get a new one with **Reset Token** and paste it in.

**After you change the token, click EXIT and open the program again.** STOP ALL and START ALL aren't enough.

### The Switch doesn't do anything

Click **SYSTEM LOGS** and read the last few lines.

| The log says | What to do |
|---|---|
| It can't connect, or keeps trying to reconnect | Check the IP address. It can change when the Switch or router restarts. Make sure the Switch is awake, on the same network, and has sys-botbase. |
| Text speed should be set to FAST | Change Text Speed to Fast in the game's Options, then save. |
| Game version is not supported | Update the game to 4.0.0. If you're on a newer version, check for a new SVRaidBot. |
| sys-botbase version is not supported | Install the [latest sys-botbase](https://github.com/olliz0r/sys-botbase/releases/latest). |
| Failed to connect online | Check your Switch's internet and Nintendo Switch Online. |

**To change the IP address:** on the BOTS page, stop the bot, click **ACTIONS**, then **Remove**. Then add it again with the new address.

### Raids run, but nothing shows up in Discord

Type `$aec` in the channel where you want them. If you already did, make sure the bot has the **Embed Links** and **Attach Files** permissions there.

### Still stuck?

Open a ticket in [our Discord](https://notpaldea.net). Send a screenshot of **SYSTEM LOGS** and tell us which step you're on. Cover up your token first.

---

## Choosing your raids

Every raid has a **seed**, an 8-character code that decides which Pokémon it is, whether it's shiny, its stats, and its rewards.

### Find a raid

1. Go to the [GenPKM Raid Seed Finder](https://genpkm.com/seeds).
2. Pick **the bot's game** (Scarlet or Violet) and **the map where the bot is standing**. The same seed gives a different Pokémon in the other game or on another map.
3. Search, then copy the command from the raid you like. You'll get something like `7A3F09C2 5 6`.

Those three parts are always in the same order:

| Part | Example | What it means |
|---|---|---|
| Seed | `7A3F09C2` | Which raid it is |
| Stars | `5` | How hard it is, 1 to 7 |
| Story progress | `6` | How far along the game's story is, 3 to 6 |

Story progress has to match the stars:

| Story progress | Stars you can use |
|---|---|
| 3 | 1 to 3 |
| 4 | 1 to 4 |
| 5 | 3 to 5 |
| 6 | 3 to 7 |

### Put it in the bot

- **To keep it in your list,** so it comes around again and again: `$arp 7A3F09C2 5 6`
- **To play it once, soon:** `$ra 7A3F09C2 5 6`

### Let the bot pick

Turn on **Mystery Raids** and the bot comes up with random shiny raids by itself. Go to CONFIGURATION > RotatingRaidSV > Raid Settings and set **Turn Mystery Raids On?** to `True`. While it's on, the bot plays those and the raids people ask for, and skips your own list.

### Event raids

Stand in Paldea, then add the event Pokémon's name to the end: `$ra <seed> <stars> <story progress> Pikachu`. Type `$le` to see which events the bot found.

<details>
<summary><b>Add a lot of raids at once from a file</b></summary>

1. Start the bot once. It makes a folder called `raidfilessv` next to the program, with a file called `raidsv.txt` in it.
2. Open `raidsv.txt` and list your raids as `seed-name-stars-story progress`, with a comma between each one:

   ```
   000091EC-Kricketune-3-6,0000717F-Seviper-3-6
   ```

3. Save the file. In CONFIGURATION > RotatingRaidSV > Raid Settings, set **Generate Active Raids from file?** to `True`.
4. Stop and start the bot.

This **replaces** your current list. The setting turns itself back off after it loads the file. When the bot stops, it saves your list to `savedSeeds.txt` in the same folder, so you have a backup.

</details>

<details>
<summary><b>Choose which Pokémon the bot battles with</b></summary>

The bot uses the first Pokémon in your party. To use a different one for a certain raid, open CONFIGURATION > RotatingRaidSV > **Active Raid List**, click the raid, and paste a Showdown set into **Raid Battler (Showdown Format)**. After that raid, it goes back to your usual one.

</details>

---

## All the commands

These all use `$`. If you changed your prefix, use yours.

### For everyone

| Command | What it does |
|---|---|
| `$ra <seed> <stars> <story progress>` | Ask for a raid |
| `$ra <seed> <stars> <story progress> @friend` | Ask for a private raid with up to 3 friends |
| `$rv <seed> <stars> <story progress>` | Look at a raid before you ask for it. Click ✅ to add it. |
| `$rqs` | See your place in line |
| `$rqc` | Cancel your request |
| `$vrl` | See the raid list |
| `$help` | See every command you're allowed to use |

### For you and your helpers

You need `$addSudo` for these.

| Command | What it does |
|---|---|
| `$aec` | Post raids in this channel |
| `$rec` | Stop posting raids in this channel |
| `$arp <seed> <stars> <story progress>` | Add a raid to your list |
| `$rrp <number>` | Remove a raid. Get the number from `$vrl`. The first raid is number 0. |
| `$trp <number>` | Turn a raid on or off |
| `$tcrp <number>` | Turn the raid code on or off |
| `$ban <player name>` | Ban a player from your raids |
| `$ubrr <NID>` | Unban a player |
| `$lr <number>` and `$lrt <minutes>` | Limit how many raids each person can ask for, and how long they wait after that |
| `$alb @someone` | Let a person or role skip that limit |
| `$botStart`, `$botStop`, `$botRestart` | Start, stop, or restart the bot |
| `$screenOff`, `$screenOn` | Turn the Switch's screen off or on |
| `$logHere` | Post the bot's log in this channel |

### Only for the bot's owner

This is the Discord account that made the bot.

| Command | What it does |
|---|---|
| `$addSudo @someone` and `$removeSudo @someone` | Add or remove a helper |
| `$addChannel` and `$removeChannel` | Choose which channels take commands |
| `$announce <message>` | Send a message to every channel that gets your raids |
| `$repeek` | Send a picture of the Switch's screen |

---

## Settings worth knowing

You can leave almost everything the way it is. These are the ones people ask about. They're all under CONFIGURATION > **RotatingRaidSV**. Click any setting to see what it does at the bottom of the window.

| Setting | Where | What it does |
|---|---|---|
| Turn Mystery Raids On? | Raid Settings | Hosts random shiny raids |
| Rotate Raid List in Random Order? | Raid Settings | Mixes up your list. You can't use it with Mystery Raids. |
| Disable User Raid Requests? | Raid Settings | Stops people from asking for raids |
| Join Shared Raids Program | Raid Settings | Sends your raids to GenPKM, and shows them on our public raids page if you're an approved host. It starts out **on**. Set it to `False` to keep your raids to yourself. |
| Host GenPKM Raid Requests? | Raid Settings | Hosts raids people ask for on [genpkm.com](https://genpkm.com/raid-request), one at a time between yours. Only works for hosts we've approved. |
| Prevent Day Changes? | Raid Settings | Turns the Switch's clock back so the raids don't reset. Start the bot between 12:01 AM and 7:00 PM on the Switch's clock. |
| Hide Raid Code from Embed? | Discord Embed Settings | On: people click ✅ to get the code. Off: the code shows in the post. |
| Use Screenshots? | Discord Embed Settings | Adds a picture from the game to each post |
| Lobby Method | Raid Lobby Settings | What to do when nobody joins: skip the raid, open it to everyone, or keep trying |
| DateTimeFormat | Random Settings | Must match how your Switch shows the date. If yours isn't month/day/year, change this. |

<details>
<summary><b>The bot opens the wrong menu when it changes the clock</b></summary>

The bot holds the stick down to reach the Date and Time setting, and some Switches scroll faster than others.

1. Close the game and stay on the HOME screen.
2. Under **Random Settings**, set **ConfigureRolloverCorrection** to `True` and start the bot. It'll only practice this one step.
3. Change **HoldTimeForRollover** until it lands in the right place. Try about 800 for a Switch Lite, 920 for the original Switch, and 950 for an OLED.
4. Set **ConfigureRolloverCorrection** back to `False`.

</details>

<details>
<summary><b>Run more than one Switch</b></summary>

Each copy of the program runs one Switch. For a second one, make another folder, put a copy of `SVRaidBot.exe` in it, and set it up the same way.

</details>

---

## Control it from your phone

On the PC that runs the bot, open `http://localhost:9090` in your browser to start, stop, and check on all your bots.

![The control page](https://github.com/user-attachments/assets/cc4eb0f2-f3f7-4ee7-82f2-b771f6fbbd56)

To use that page on your phone:

1. On your PC, right-click the Start button and open **Terminal (Admin)**. Paste in these two lines, one at a time:

   ```
   netsh http add urlacl url=http://+:9090/ user=Everyone
   netsh advfirewall firewall add rule name="SVRaidBot Web" dir=in action=allow protocol=TCP localport=9090
   ```

2. Click **EXIT** in SVRaidBot, then open it again.
3. Type `ipconfig` in Terminal and find your PC's **IPv4 Address**.
4. With your phone on the same Wi-Fi, go to `http://YOUR-PC-ADDRESS:9090`. For example, `http://192.168.1.100:9090`.

> [!WARNING]
> This page has no password. Anyone on your Wi-Fi can use it, so only turn this on at home, and never open port 9090 on your router.

---

## Updates

The program tells you when there's a new version. You can also click **CHECK FOR UPDATES** in the bottom corner. Now and then an update is required, and the bot installs it by itself after the raid it's on.

## Help

Join [our Discord](https://notpaldea.net) and open a ticket. We're happy to help.
