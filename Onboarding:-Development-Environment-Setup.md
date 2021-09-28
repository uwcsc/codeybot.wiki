## Goal
This wiki will walk you through how to set up and run CSC's discord bot locally.

## Prerequisites
- Git CLI
- Basic command line knowledge

## Steps
1. Install nodejs and npm on your machine, this link should help: https://docs.npmjs.com/downloading-and-installing-node-js-and-npm.
2. Install yarn by running `npm install --global yarn`.
3. Clone this repo on your computer by running `git clone git@github.com:uwcsc/codeybot.git`.
4. Create a discord application through Discord Developer Portal https://discord.com/developers/applications, you can name your app anything.
5. Inside your new discord app on the developer portal, go to the Bot section and create a new bot.
6. Invite your bot to a test discord server (you could use this https://discord.gg/AqBd5utb or your own).
6.1 Go to the OAuth2 section in your discord app page on the developer portal.
6.2 Check off "bot" to generate the appropriate link, then go to that link and add your bot to the server.
6.3 If you can't find the test server above, ask dankat#2959 to give you admin permissions.
7. Configure environment variables.
7.1 Add a `.env` file in the root directory of the project.
7.2 Add `BOT_TOKEN=<your_bot_token>` to `.env`, the token can be found on the developer portal under the bot section of your app.
7.3 Add `NOTIF_CHANNEL_ID=<your_channel_id>` and `MOD_CHANNEL_ID=<your_channel_id>` to `.env`, this is the channel the bot will send system and mod notifications to.
8. Install docker on your machine: https://docs.docker.com/get-docker/.
9. Run `yarn image:build` to build the docker image for the bot.
10. Run `yarn start` to start the docker container for the bot.
11. Go to your test server and wait for the system notification "Codey is up!"
12. Type in `.ping` and see if your bot replies `pong`.
13. Next steps (optional):
13.1 Take a look at the discord.js docs https://discord.js.org/#/docs/main/stable/general/welcome.
13.2 Learn more about modern javascript (ECMA script), nodejs, and typescript.
13.3 Take a look at Charles' personal bot https://github.com/gzcharleszhang/discord-bot for some (might not be good) examples.