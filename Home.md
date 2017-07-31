Hi there!
Welcome to the DiceRoll wiki!

In order to set this up, here's what you're going to need to do:

1)
Go register a new bot
Use this link (or google) if you're stuck
https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token

2)
Download the project and open it in your IDE. I recommend visual studio Community 2017 (free):
https://www.visualstudio.com/downloads/

3)
In the file "MyBot.cs" where it says string botToken = "[Your Token Here]"; replace everything in the "" with your token. 
So if your token was "abc123def456hij789k0" the line should read: string botToken = "abc123def456hij789k0";

4)
Add the bot to your discord server. Use the link below for help (Find the "Adding Bots to Guilds" section)
https://discordapp.com/developers/docs/topics/oauth2#bots

5)
Run the program by pressing F5

6)
You should see "Connected" appear on the console window if you've done it all correctly.
It will also list the discord servers it can connect to 

7)
Read the readme for the command to roll the dice. Don't forget to use the pipe (|) key as a prefix