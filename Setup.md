# Setup
Setup for Discord Plays Pokemon is pretty simple. Follow the below steps and you'll be playing in no time!

## Instructions
1. Create and grab a bot token from Discord. Detailed instructions here: https://discordjs.guide/preparations/setting-up-a-bot-application.html
2. Add the bot to your server: https://discordjs.guide/preparations/adding-your-bot-to-servers.html
3. Create a config.json in the root directory (same as index.js) and put in your bot token like so: 
`{ "token": "your-bot-token" }`
4. Install dependencies by opening the code in something like Visual Studio Code and running `npm install` in the root directory.
5. At this point, make sure in whatever emulator you're using (DeSmuME, VisualBoy etc.) that you set the **main face buttons and the arrow keys** to the corresponding buttons on your keyboard. Ex: `A key for A button, Up key for Up button etc.`. (The bot only uses face buttons and arrow keys, so don't worry about start/select L/R etc.)
6. Run `node .` in the VS Code terminal, or run a batch file in the root directory that runs `node .` to start the bot. You should see a message stating that the bot is online in the console. Verify to make sure that the bot is alive on the right sidebar in your discord server.
7. Open your desired game in your emulator of choice and keep the game focused. Because of how the program works, the game has to remain focused to accept the inputs.
8. On a phone or other computer, type a command into a discord channel that your bot can see. You should see the game react!