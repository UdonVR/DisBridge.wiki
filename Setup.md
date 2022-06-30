## Pre Setup
### Join the UdonVR Discord.
Make sure you're in the UdonVR discord.
<br>http://Discord.gg/mGAk7nd
<br><u><b>If you're not in the Discord this will not work.</u></b>

### Sign up 
You only need to sign up for one service. KoFi is recommended due to it being more actively supported and lower platform fees than Patreon.

Tier Breakdown:

|                  | Supporter++                                                                | Supporter#                                                                           | Obj-Supporter                                                                           |
|------------------|----------------------------------------------------------------------------|--------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| Price (USD)      | $5/mo                                                                      | $10/mo                                                                               | $25/mo                                                                                  |
| Update Time      | Once a week                                                                | Once a Day                                                                           | Near Realtime*                                                                          |
| Data Limitations | Limited                                                                    | Limited                                                                              | Unlimited                                                                               |
|                  | Best suited for smaller creators not needing to update their worlds often. | Average creator looking to get quick updates but not needing anything time critical. | Best suited for event worlds potentially needing to swap out staff right before events. |

*Near Realtime is estimated to be a 5 - 15min delay as long as nothing breaks or hangs. Any users that are in an instance also need to reload/rejoin the instance to receive the changes. Needing to reload/rejoin to receive changes applies to all tiers.*

<br><B>Kofi:</b> http://kofi.udonvr.com <== Kofi is recommended
<br><B>Patreon:</b> http://patreon.udonvr.com

#### linking your account with Discord
go to the appropriate webpage below and link accounts.
<br><B>Kofi:</b> https://ko-fi.com/Discord/Settings
<br><B>Patreon:</b> https://www.patreon.com/settings/apps


## Discord
Invite the UdonVR bot to your server by going into the UdonVR server,
clicking on the bot in the Users list under `Admin`, and hitting `Add To Server`.
<br>To start using the bot, run the `/Setup` command.

<br>There's a whole command reference in the "Discord Commands" doc, and they should also be displayed in Discord too.

### Adding roles to the bot
<b>ADDING ROLES TO THE BOT WILL START DMING PEOPLE ASKING THEM TO LINK THEIR ACCOUNT.
<br>MAKE SURE YOU MAKE AN ANNOUNCEMENT BEFORE HAND TELLING YOUR USERS ABOUT THIS!!</b>
<br>*The bot will DM anyone new that has been added to our database.
<br>We don't collect any data off of these accounts other than already Public information.
<br>The only data we collect and store is the public VRChat Username of the user,
the public VRChat account ID and the public Discord Account ID.
<br>We do not store or collect anything other than already public information that is needed to check for VRChat Usernames and link them to Discord IDs.*


### Adding your VRChat account to our bot
*We don't collect any data off of your VRChat account other than already Public information.
<br>The only data we collect and store from VRChat is the public VRChat Username of the user, and the public VRChat account ID.
<br>We do not store or collect anything other than already public information that is needed to check for VRChat Usernames and link them to Discord IDs.*


### Getting your Key

Running `/Guild-status` will display a bunch of information about how your bot is setup.
It'll list the roles you have selected, what order their in, who the bots tied to, your upload queue and finally your key.

## Unity
Most of what you need has been made for you with prefabs and put into your Hierarchy's Context menu.
<br>This doc will be going over how to set the prefabs up. If you'd like to make your own plugins for the prefab,
please refer to "Making a Plugin".

### Adding the prefabs to your Scene
All of the prefabs you need are in your Hierarchy's Context menu.
<br>What that means is you add them into your Scene as you would any other object.
<br>When you right click to add a new object into your scene, you should see a new option at the bottom on your menu for UdonVR.
<br>Going into that option, you should see a section for DisBridge.

### Setting up your roles