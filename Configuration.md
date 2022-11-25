This page provides a complete reference for the application configuration file. By default it is called `.screechrrc.yml`. It can be written YAML, JSON, or CommonJS with the `.yml`, `.json`, or `,config.js` extension respectively.

The cosmiconfig "module name" is `screechr`, so the base filename will be `.screechrrc` for YAML/JSON and `screechr.config.js` for CommonJS. See the [cosmiconfig docs](https://github.com/davidtheclark/cosmiconfig#explorersearch) for a detailed explanation of how these files are searched out.

- logging
  - level - one of [ 'error', 'warn', 'info', 'verbose', 'debug' ]
  - timestamp - false to disable, otherwise see [fecha docs](https://github.com/taylorhakes/fecha#formatting-tokens) for tokens
- discord
  - clientId - string obtained from [Discord Developer Portal](https://discordapp.com/developers/applications/)
  - botToken - string obtained from Discord Developer Portal
  - channelId - string version of the unique ID of the channel you want to broadcast to, obtained by right clicking a text channel and selecting "Copy ID"
  - dateFormat - see [date-fns docs](https://date-fns.org/v1.30.1/docs/format#description) for tokens
- pterodactyl
  - baseUrl: you should see a Pterodactyl login page if you open this URL in a browser
  - token: string obtained from the Account API page in the Pterodactyl panel specified above
  - pollingIntervalMs: integer number of milliseconds in between server status checks - see below
  - servers: null to check all of your servers, array of string server identifiers to limit the checks to those servers

## Polling Intervals

It is worth noting that the Pterodactyl API is rate-limited to sixty requests per minute, or an average of one per second. Unfortunately, at the account level the API requires one request per server plus one request to get the list of servers, which means that you can't just set your pollingIntervalMs to 1000 and call it a day.

You can use the formula `T = 60000 / (S + 1)` where `S` is the number of servers to check and `T` is the fastest viable polling interval in milliseconds.

If you set the pollingIntervalMs too low, Screechr will still respect the Pterodactyl rate limit and should avoid returning [HTTP 429](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429). Again, this does not mean that you should set your polling interval arbitrarily low, because your effective performance will be worse if you starve the request pool with overly-frequent checks.
