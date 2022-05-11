## Goal
This wiki will walk you through how to set up and run CSC's discord bot locally.

## Prerequisites
- Git CLI
- Basic command line knowledge

## Steps
1. Install nodejs and npm on your machine, this link should help: https://docs.npmjs.com/downloading-and-installing-node-js-and-npm.
1. Install yarn by running `npm install --global yarn`.
1. Clone this repo on your computer by running `git clone git@github.com:uwcsc/codeybot.git`.
1. Create a discord application through Discord Developer Portal https://discord.com/developers/applications, you can name your app anything.
1. Inside your new discord app on the developer portal, go to the Bot section and create a new bot.
1. Turn on `Server members intent` in the gateway intents on the Bot tab.
1. Invite your bot to a test discord server (you could use this https://discord.gg/AqBd5utb or your own).
    1. Go to the OAuth2 section in your discord app page on the developer portal.
    1. Check off "bot" to generate the appropriate link, then go to that link and add your bot to the server.
    1. If you can't find the test server above, ask dankat#2959 to give you admin permissions.
1. Configure environment variables. 
    1. Add a `.env` file in the root directory of the project.
    1. Add `DISCORD_TOKEN=<your_bot_token>` to `.env`, the token can be found on the developer portal under the bot section of your app.
1. Configure config variables.
    1. Add a `vars.json` file under `/config/dev`
    1. Add the following to `vars.json`:
    1. TARGET_GUILD_ID: the guild (server) in which coffee chats are being held.
    1. COFFEE_ROLE_ID: the ID of the role the bot will use to decide who is enrolled into coffeechats.
    1. NOTIF_CHANNEL_ID: the ID of the channel the bot will send system notifications to.
    1. ANNOUNCEMENTS_CHANNEL_ID: the ID of the main server announcements channel, in which everyone pings are allowed.
    1. HONEYPOT_CHANNEL_ID: the ID of the "honeypot" channel, for which people get kicked for sending messages there.
1. Install docker on your machine: https://docs.docker.com/get-docker/.
1. Run `yarn image:build` to build the docker image for the bot.
1. Run `yarn start` to start the docker container for the bot.
1. Go to your test server and wait for the system notification "Codey is up!"
1. Type in `.ping` and see if your bot replies `pong`.
1. Next steps (optional):
    1. Take a look at the discord.js docs https://discord.js.org/#/docs/main/stable/general/welcome.
    1. Learn more about modern javascript (ECMA script), nodejs, and typescript.
    1. Take a look at Charles' personal bot https://github.com/gzcharleszhang/discord-bot for some (might not be good) examples.