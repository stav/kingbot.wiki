## Kingbot Source

The Kingbot is written in _TypeScript_ and is comprised of the following components:

### Exchange Socket

The exchange sockets are `WebSocket` connections the bot opens with exchanges
giving us nearly instantaneous updates and order creation.

### Telegram

The job of the Telegram component is to:

1. listen to messages on certain Telegram chats,
2. parse these messages for signal data (e.g. entry price),
3. create an exchange position.

The Telegram machinery is split up into two separate components, a **client**
and a **server**, because we need to log in as a _user_, i.e. not a _bot_, so
that we can get updates from private channels in-which the Kingbot is not a
member.

> If we are using [Junction bot](#junction-bot) then we could conceivably use 
  a JavaScript library (e.g. Grammy) instead of the current Python/Telethon 
  client/server architecture.

#### Telegram Server

The Telegram server is a web server listening to client requests on `localhost`
port 8000.

#### Telegram Client

The Telegram client is written in Python and uses the excellent _**Telethon**_
library. The client receives an update from the specific channels it listens to
and sends an HTTP request to our [server](#telegram-server).

## Deno

[Deno](https://deno.land/) is the execution engine runtime.

## Velociraptor

[Velociraptor](https://velociraptor.run/) makes it easy to run scripts.

## Junction bot

[Junction bot](https://docs.junction.space/) is a Telegram aggregator & forwarder.

Because some channels are enabling the [Protected Content][1] feature enabled in
Telegram December 7, 2021; text content is not available to bots, unfortunately.
Therefore an external service is currently needed to forward these messages to
our Signal group where the bot will have access to the message which contains
the signal data.

### Fees for March 2022

- Standard account: 148₽ (€1)
- Pro feature: express delivery for @us30dowjonesking: 148₽ (€1)

You have enough funds to run Pro till 2022/04/03 21:00 UTC+01


[1]: https://telegram.org/blog/protected-content-delete-by-date-and-more