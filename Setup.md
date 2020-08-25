👋 Welcome! These instructions include setup + hosting for invite-manager on repl.it.

### 🌵 Create a repl.it account.

The first step is to create an account at https://repl.it. To do this, head to https://repl.it/signup and sign up.

### ➕ Create the bot repl and download invite-manager on it.

Once you've created an account at repl.it and signed in to it, head to the home page at https://repl.it/~ and select "new repl" at the top right.

Then set the language to "Nodejs" and click on "Create Repl".

![Example](https://gyazo.com/11a382bb010e8d4907f98d08097894fe.gif)

Right-click in the editor and click on "Command Palette". Then search and select "Open Shell".

![Example](https://gyazo.com/f082b2a0e35b4de91e41a582ac308980.gif)

Next, download invite manager to your project in the shell (the bottom right of the screen) with `git clone https://github.com/theshadowgamer/invite-manager.git`.

![Example](https://gyazo.com/024f7366b9b3443aa0a0bbff290faf52.gif)

Move the bot files out of the bot folder and instead into the main app directory with `mv ./invite-manager/* ./`.

![Example](https://gyazo.com/51195efcff6421c0c6bd85096293fa29.gif)
Next, delete the unnecessary invite-manager folder by clicking the 3 dots to the right of the invite-manager folder under "Files" and selecting "Delete". When prompted, confirm deleting the folder by clicking "Yes, delete this folder".

![Example](https://gyazo.com/505daedf1b546eeff87150b77237f7f3.gif)

Finally, create a folder named `.data` and make a file named `db.sqlite` inside of it.

![Example](https://gyazo.com/00f58160f1c801b531cd7814542001a8.gif)

Congratulations! You have officially installed invite-manager onto your repl. Continue with the instructions below to set it up.

## 🚀 Start editing the config.

To do this, create the `.env` file by clicking the "Add file" icon to the right of "Files".

![Example](https://gyazo.com/8df1180fc643ee1da41b6aa78d1b9ec2.gif)\

Then paste the text below in:

```
token=
prefix=
welcomeChannel=
```

Then fill out the fields. There are instructions below for what to put for each field.

### 🔑 token
To find this, head to https://discordapp.com/developers and login with Discord (if prompted to). Then click New Application at the top right. 

![Example](https://gyazo.com/57c37475f1c12bc55a7bab3489d87bda.png)

Pick an application name. This can be anything, like "(server name) Invite-Manager"

![Example](https://gyazo.com/7bcf1c0b4a49fa4a2974184d20d3a5b9.png)

Click "Create" after you picked the name.

![Example](https://gyazo.com/7bcf1c0b4a49fa4a2974184d20d3a5b9.png)

Now you are on your application's setting page. Click Bot on the side. Then, in the top right click "Create Bot"

![Example](https://gyazo.com/956b57c76f71f78d8447936cd638cbd2.png)

Now click "Yes, do it!"

![Example](https://gyazo.com/ed9bb6f66b0b0e55fa796a014dfa40d3.png)

You now have a bot account! Now make sure you disable Public Bot so only you can add the bot to a server.

![Example](https://gyazo.com/fdc47658ddc5ea680979895b5558d726.png)

The next step you have to do is copy the token. To do this, click Copy under Click to Reveal Token.

Please note that by sharing this with invite-manager, you are giving the bot code full access to the bot account you just created. Never share your token with anyone! It gives them full access to your bot account.

![Example](https://gyazo.com/c47ffd684c711039c0ed310b4a53911b.png)

### 🏷️ prefix
What do you want to be the prefix for your commands? It can be anything.

### 📜 WelcomeChannel
If you don't want a welcome channel, type "false". Otherwise, follow the following instructions to set a welcome channel.  
To do this you will need to first enable Developer Mode if it isn't already by first going into User Settings.

![Example](https://gyazo.com/033fe2b6c0e2a0e743c3a18df26b4f4c.png)

Then go to Appearance on the left sidebar

![Example](https://gyazo.com/dee61c7787a5d5ee1012596d550e28a0.png)

Next, enable "Developer Mode" at the bottom.

![Example](https://gyazo.com/55a019d395a6052e6d3622baff6c0c9e.png)

Next, exit out of settings right click on the channel you'd like the bot to send welcome messages in and click Copy ID.

![Example](https://gyazo.com/6c1482dce7dae19d9da893c3a21768e2.png)

## 🚪 Invite your bot.
Inviting the bot is easy. Just head back to the application page on https://discordapp.com/developers and click OAuth2 on the side. 

![Example](https://gyazo.com/d416129709a15c38e25dcaf5e1417a9c.png)

Then, if you scroll down you will see Scopes and a ton of check boxes. Check the "bot" box so there is a check mark in the box.

![Example](https://i.gyazo.com/57c37475f1c12bc55a7bab3489d87bda.png)

Then scroll down to "Bot Permissions" and select the permissions you would like the bot to have. Note that if you don't give the bot the "Administrator" permission, you will need to make sure the bot has access to the channel that it has to respond to commands in and send welcome messages.

![Example](https://gyazo.com/5b793fc60839a0944fd548c3eb2a416f.png)

Next, you can look at the bottom of scopes and head to the link it shows to invite the bot. (Credit for these images: [yogurtsyum](https://github.com/yogurtsyum))

![Example](https://i.gyazo.com/f6b1136836d4c87005f802e65dda5e3e.png)

Once you head to that link, you will be prompted to choose what Discord server you would like to add your bot to.

![Example](https://i.gyazo.com/7b7e2551a01c01f950880ba23c37d809.png)

Click "Continue" once you choose the server:

![Example](https://i.gyazo.com/6c1ac2abd4fb13e02b644a887cab2bd0.png)

Confirm the permissions you are giving the bot and click "Authorize" to add the bot to your server.

![Example](https://i.gyazo.com/fe8a80f1a07c5b9b2fe1ee0e977fc26b.png)

The bot is now in your server!

## 🌅 Launch the bot
You can launch the bot by clicking "Run" at the top middle of the repl but it will go offline soon if you don't do the next step.

![Example](https://gyazo.com/10aec58e1db5160a94f308b6c5a7a51e.png)

## 🛏️ Setting up UptimeRobot
To set up UptimeRobot, head to [https://uptimerobot.com/](https://uptimerobot.com/) and create an account or sign in. Then head to the dashboard. Select "Add New Monitor" at the top left and set "Monitor Type" to "HTTP(s)". You can set the "Friendly Name" to anything, although to be more organized, we recommend setting it to your bot's name.

Set the "URL (or IP)" to this: `https://PROJECT_NAME--USERNAME.repl.co`. Replace the `PROJECT_NAME` in the URL with your repl's name (can be located at the near top left of the page). Replace the `USERNAME` in the URL with your repl.it username (chosen when you signed up).

On the right, under "Select Alert Contacts To Notify", you can optionally choose a way for UptimeRobot to notify you if the bot goes offline. Then, click "Create Monitor".

## 🎉 Congratulations! The bot has been setup!
Congratulations! You just set up invite manager for yourself. Now, go test it out! If you encounter any issues, please do not hesitate to join our support server and ask for support. We will be happy to help you resolve the issue.  
Support Server: https://discord.gg/H7dShvv

## 🎮 Optional: Change your bot's activity.
You can change your bot's activity by editing the `bot-status.json` file. First replace the `false` to `true` on the enabled line to enable the activity feature. Then you can put `online`, `idle`, `dnd`, `invisible` on the second line under the `status`. Then change the `activity_type` to `PLAYING`, `STREAMING`, `LISTENING`, or `WATCHING`. Set the `activity_text` option to the activity text (playing ...). Finally, (only if you set `activity_type` to `STREAMING`) set the `activity_url` option to the URL of the Twitch stream.

## 🔨 Discord API TOS
Please note that Discord has a TOS for its API: https://discord.com/developers/docs/legal

This TOS is being updated August 15th, 2020 and will require all bots to have a privacy policy (even if it just says you don't collect personal information and has a way to contact you with any privacy concerns). invite manager does not have this built in so you will need to add this yourself. 

More info can be found on the [Discord Developers](https://discord.gg/discord-developers) server in [this](https://discord.com/channels/613425648685547541/697489244649816084/728031320625905794) message.