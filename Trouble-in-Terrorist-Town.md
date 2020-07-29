# Trouble in Terrorist Town

![](https://user-images.githubusercontent.com/3729048/63304552-4ef7cd80-c2db-11e9-98ed-07f9ed112edb.png)

## What is it?

Well, to quote the official description:
>Trouble in Terrorist Town (TTT) is a gamemode included with Garry's Mod. The game is about a group of "terrorists" who have traitors among them, out to kill everyone who's not a traitor.
>
>A small number of players is selected as Traitors, who have to kill all the Innocent players (ie. the rest of the players). Those innocents know they are in the majority, but they do not know who is Traitor and who is not.
>
>The Traitors must use the element of surprise and their special equipment, if they are to succeed. The Innocent just have to survive, which means finding out who the Traitors are and killing them before they kill you. Of course everyone is holding a big gun, and everyone looks suspicious...
>
>For the Innocent, knowledge is power: who is acting strangely? Who can be linked to evidence found on corpses? Who is still alive, even?

## Setup

### Step 1: Get Garry's Mod

It may seem obvious, but the first step is to buy Garry's Mod! Outside of a sale, Garry's Mod normally costs £6.99, but has been seen as low as £1.49. Garry's Mod is only available through [Steam](https://store.steampowered.com/app/4000/Garrys_Mod/), and due to its reliance on Steamworks, pirated copies will not work.

### Step 2: Download Workshop

Now Garry's Mod on its own is a bit lacking in content, so that's where the Steam workshop comes in! We've collected up some of the best Workshop content into the pack below, and you're going to need to subscribe to them all to be able to play in the sessions.

[Download the pack here!](https://steamcommunity.com/workshop/filedetails/?id=1859798627)

Make sure to subscribe to everything:

![](https://i.imgur.com/Of378n7.png)

### Step 3.a: If you own Counter Strike: Source

Most of the TTT textures and maps are from Counter Strike: Source. If you do own Counter Strike: Source, make sure it's installed and activated by clicking the 🎮 in the bottom right and ensuring Counter Strike: Source is ticked.

### Step 3.b: If you don't own Counter Strike: Source

There is a way in which you can load the assets packaged with Counter Strike: Source without having to own the game, although it requires a bit more work than ticking a box, *unless you want to play like this*:

![An image of ALL THE ERRORS](https://i.imgur.com/bsn95.jpg)

Firstly, you'll need to download and run [SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD#Downloading_SteamCMD), a command line client for Steam.

We then need to login anonymously by running `login anonymous` - you don't need to use an account to download this.

Pick a directory to download to, and then run
`force_install_dir <path you chose>`
to set the download path.

Then, we can download the Counter Strike Source Dedicated Server by running
`app_update 232330`. 
The download is around 2GB, so if you have a limited data allowance you should keep it in mind.
Once the download is complete, the folder you chose should have a few folders, alongside an executable and text file.

We now need to go to the Garry's Mod game files. Head into Steam, right click on the Garry's Mod entry in the library, and go to Properties > Local Files > Browse Local Files. From there, navigate to `garrysmod/addons/` and create a folder. Call it whatever you prefer; I'll be referring to it as the Addon folder.

Now, go into the cstrike folder in the directory you chose, and find the `cstrike_pak_dir.vpk` file. In the Garry's Mod game files, under the `bin/` folder, there should be an executable called `vpk.exe`, which you should open the `cstrike_pak_dir.vpk` file with. The executable will then extract all the assets into a `cstrike_pak_dir` folder. This can take a while - wait until the executable is finished running, otherwise you might still be missing assets.

Finally, we can then copy over the contents of that file into the Addon folder we created earlier, and open up the game to make sure it worked! If it works, you can then cleanup the folder you downloaded to and SteamCMD if you so wish.

## Joining Games

To join the server, connect to ttt.cyberdiscoverycommunity.uk using password `JamesLyne` in game, via Steam, or use the link shared in Discord closer to the time!

You can join the server by pressing the backtick key `` ` `` (to the left of 1) to open the developer console, and typing `connect gmod.cyberdiscoverycommunity.uk; password JamesLyne`

The usual Discord server rules apply with the added note that you must stop talking if killed (even if mid-sentence).
