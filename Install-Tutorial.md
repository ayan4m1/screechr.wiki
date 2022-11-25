This application has the following prerequisites:

- [Node.js](https://nodejs.org/en/download/) 8+
- A Discord [developer account](https://discordapp.com/developers)
- A working [Pterodactyl](https://pterodactyl.io) panel

You will need to use the [Discord Applications](https://discordapp.com/developers/applications/) page to create an application, which gives you a client ID to use during setup. Click "New Application" in the upper right and give it a name.

![step-one](https://user-images.githubusercontent.com/266545/204059655-f9e9208e-1efe-4c55-93e0-a0b622aed069.png)

Then, click on the newly created application in the app list.

![step-two](https://user-images.githubusercontent.com/266545/204059659-e6216ade-2068-4631-99de-a84a6f8db204.png)

Then, find the "Client ID" number below the app name and save it for later.

![step-three](https://user-images.githubusercontent.com/266545/204059666-0f73b4a3-f7b1-47bc-bb79-5373b6c46845.png)

Click on the Bot link in the left-hand navbar and create a bot user for your application. Reveal the "Bot Token" and save this for later as well.

![step-four](https://user-images.githubusercontent.com/266545/204059673-18094b0c-6f30-40bb-9945-844956d5689d.png)

First, run the following in the source directory

> npm install

This will install the project dependencies and run the build script that compiles `src/` to `lib/`.

> cp .screechrrc.default.yml .screechrrc.yml

This copies the default config file into place. Edit `.screechrrc.yml` using your favorite text editor. Set the `discord.clientId` to your Discord Client ID. Set the `discord.botToken` to your Discord Bot Token.

Set `pterodactyl.baseUrl` to the URL to your Pterodactyl panel and generate an Account API token at

> https://your.pterodactyl.panel/account/api

Replacing the base URL with your own. Set `pterodactyl.token` to the generated token.

Then, run

> npm start

The application will print a URL to the console. Hit Ctrl+C to stop the bot and open the URL in your web browser. This allows you to select which server you want the bot to join. You can perform this action multiple times to join the bot to multiple servers.

The final step before startup is to set up the `mapping` property in the config file. The mapping is an "array of objects" in JSON parlance. Each object can be thought of as a `mapping`, which ties specific Pterodactyl servers to specific Discord channels. Each item in the array should be an object with two properties: `servers` and `channels`. Each of these is an array of strings specifying which servers or which channels the mapping applies to.

```yaml
mappings:
  - servers:
      - serverA
      - serverB
    channels:
      - "12345"
      - "678910"
  - servers: null
    channels:
      - "5555"
```

In this configuration example, we have instructed the software to tell us about changes to `serverA` and `serverB` on channels `12345` and `678910`. All servers associated to your Pterodactyl account will be have their status changes broadcase to channel `5555`. See the [tutorial-complete.md](Complete Tutorial) for more information on setting up the mappings property of the configuration.

Finally, run

> npm start

Now, any time one of your Pterodactyl servers changes state, the configured channel(s) will get a message. Hitting Ctrl+C will stop the bot.

Use a tool like [PM2](https://www.npmjs.com/package/pm2) or [Forever](https://www.npmjs.com/package/forever) to run Screechr in the background. `lib/index.js` is the application entry point.
