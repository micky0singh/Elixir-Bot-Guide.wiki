 ## **Requirements**

There are some light requirements to using Elixir. These requirements are in place to help save resources. Your server must meet all of the requirements below, or Elixir will automatically leave your server.
  

   * **10 or more human members** - Elixir is a moderation bot and music, and if you have fewer than 10 people, you wont be able to add elixir
     
   * **Strong knowledge of Discord and Discord bots, and the ability to read documentation** - Elixir is easy-to-use for admins and moderators, but only if 
     they are willing to put in the time to read the documentation (this wiki). In general, asking for support for a question answered here will result in 
     being redirected back to this wiki.
    
   * **Follow Discord's Terms of Service** - While not automatically detected, if a server is reported for ToS violations, Elixir may be manually removed.
    
  > ⚠ Please read these requirements; Elixir may automatically leave your server if it does not meet them!

 ## **Adding Elixir to Your Server**
The first step is to make sure that Elixir is actually on your server! To add a bot to your server, you must have the Manage Server permission on the server. If you do, you can click this link to add Vortex to your server:
> ⚠ Please read the requirements above this section; Elixir may automatically leave your server if it does not meet the requirements

[**Click here**](https://discord.com/oauth2/authorize?client_id=732916004656513077&scope=bot&permissions=506850430) or https://discord.com/oauth2/authorize?client_id=732916004656513077&scope=bot&permissions=506850430

If your server isn't listed, make sure you are correctly logged in by visiting https://discordapp.com/login

## **Settings**

### Muted Role
The Muted role is a role that (usually) can be applied to a user to prevent them from sending messages, adding reactions, speaking, and connecting to voice channels. To create a Muted role with this default functionality, run `++muteset makerole` or settings a muted role by `++muteset role <@role>`. You can also customize the permissions after creation to your liking (such as also causing it to remove Read Messages perms in some channels, or allowing sending messages in a "time-out" channel).

### Logs
Elixir has various logs to keep track of different kinds of server activity. if you need message logs you can use `++help messagelogs `.If your server is utilizing the warn system, it is recommended to enable (at minimum) the ModLog by using `++warningset warnchannel<#channel>`.

### Moderator/Administrator Role

The Moderator/Administrator Role is a role that allows a user with said role to use all Moderation/Administration commands. The full list of Moderation commands via `++help mod` / `++help admin`. To set a role to be the Moderator/Administrator role, use `++set addmodrole <rolename or roleid>` / `++set addadminrole <rolename or roleid>` (for example, if your moderator role is called "Staff", you'd run `++set addmodrole Staff`). To disable the Moderator role, run `++set removemodrole <rolename or roleid>`.

> ⚠ Only the server owner can set mod or admin role for any help regarding setting the mod role contact @Ronish#3883

### Defender/Antiraid
Elixir features Denfender/Andtiraid and emergency mode for the protection of your server. You can set the default Defender settings using `++dset`