This is a guide for how to moderate a server using Elixir.

## **🔨 Introduction**
Elixir has all the tools that you need to moderate effectively and efficiently. The first thing you'll want to do is check out what prefix Elixir is using on your server. You can always mention elixir and check the prefix set, and use `++prefix` to see if the server has an additional prefix set (If you can't use the ++prefix command, ask your admin or server owner if the server has an additional prefix enabled). 

## **🔨 Moderation Commands**
### **Kicking, Banning, Softbanning, Muting**

All of these commands are very straightforward. The syntax for each is `++command <@users> [time] [reason]`. All of these supports user IDs instead of mentions if you prefer. Banning and muting support time aspects, and users will automatically be unbanned or unmuted after the amount of time has passed (kicking and softbanning do not support times). The reason is optional but highly recommended as it will be used in both Discord's Audit Log as well as Elixir's Moderation Log.

Examples:
```
 ++kick @Ronish#3883 doxing

 ++mute @Ronish#3883 30min posting links

 ++softban 728183506953437185 

 ++ban 728183506953437185
```
### **Cleaning Messages**

Elixir's `++cleanup` command supports many options and filters.

### **Managing Warns**

Some servers may heavily utilize the warn system, and others may not. Check with an admin or the server owner on the preference for using or not using the warn system. 

## **🔨 Reasons**
When banning or kicking someone with the Discord client, you're given a box in which to type a reason. Additionally, Elixir's commands support reasons for the actions that you may perform with them. However, sometimes you might not have time to write out a reason, and when the action gets put in the moderation log, it says [no reason specified]. Don't worry! You can update this reason retroactively with the +reason command!

Usage:

```
 ++reason [case] <reason> 
```
You can find the case number using `++casefor <@user>`.

Examples:

```
++reason 70 spammer
```