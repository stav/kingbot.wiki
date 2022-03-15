In order to make sure the bot is working correctly we need to follow money.

The data flow is:

`DowJones` => `SignalBot` => `K1NG Signals` => `Telethon` => `Server` => `Parser` => `XTB`

Here is a list of the log files:

	logs
	├──  kingbot.log
	├──  kingmsg.log
	├──  telegram-parser.log
	├──  telegram-server.log
	└──  telethonx.log

The basic log flow is:

	telethonx => telegram-parser => telegram-server

## Telethon

The _Telethon_ client is the first line of defense.  It is the thing that listens
to the _Telegram_ chats for messages and sends them to the Kingbot server for
processing.

### Preamble

Each log line contains a _preamble_ at the beginning:

	2022-03-15 10:34:30,658 ¦ DEBUG ¦ __main__ ¦ Got event message Message(...)

The preamble if broken down as:

- date - ` 2022-03-15`
- time - `10:34:30`
- milliseconds - `658`
- separator - `¦`
- type - `DEBUG`
- separator - `¦`
- program - `__main__`
- separator - `¦`

After the preamble is the actual event message

### Telethon log event

The Telethon log file is called `telethonx.log`.

When the  client hears a message it makes three (3) log entries:

	2022-03-15 10:34:30,658 ¦ DEBUG ¦ __main__ ¦ Got event message Message(...)
	2022-03-15 10:34:30,659 ¦ DEBUG ¦ __main__ ¦ Sending request to http://localhost:8000
	2022-03-15 10:34:33,495 ¦ DEBUG ¦ __main__ ¦ Got response: b'...'

In the above three lines we can see that three (3) things are logged:

1. the client got the chat message,
2. the client sent a data request is sent to the server,
3. the client received a response from the server.

> NOTE: The server response took almost three (3) seconds.

A typical server response log entry might look something like:

	b'2022-03-15 10:34:33,495 ¦ DEBUG ¦ __main__ ¦ Got response: b'[\n  {\n    order: 363444381,\n    requestStatus: 4,\n    message: "Invalid prices(limit)",\n    customComment: "Kingbot Telegram Signal",\n    ask: 0,\n    bid: 0\n  },\n  {\n    order: 363444390,\n    requestStatus: 4,\n    message: "Invalid prices(limit)",\n    customComment: "Kingbot Telegram Signal",\n    ask: 0,\n    bid: 0\n  },\n  {\n    order: 363444394,\n    requestStatus: 4,\n    message: "Invalid prices(limit)",\n    customComment: "Kingbot Telegram Signal",\n    ask: 0,\n    bid: 0\n  }\n]'

Let's format the above server response in the log entry:

	[
	  {
	    order: 363444381,
	    requestStatus: 4,
	    message: "Invalid prices(limit)",
	    customComment: "Kingbot Telegram Signal",
	    ask: 0,
	    bid: 0
	  },
	  {
	    order: 363444390,
	    requestStatus: 4,
	    message: "Invalid prices(limit)",
	    customComment: "Kingbot Telegram Signal",
	    ask: 0,
	    bid: 0
	  },
	  {
	    order: 363444394,
	    requestStatus: 4,
	    message: "Invalid prices(limit)",
	    customComment: "Kingbot Telegram Signal",
	    ask: 0,
	    bid: 0
	  }
	]

We can see that three (3) orders were attempted on the exchange but that all came
back with the same error message: `"Invalid prices(limit"`. This error is usually
caused by the signal coming in after the price has moved past the order entry.

Let's look at the line at `2022-03-15 10:34:30,658`:

	2022-03-15 10:34:30,658 ¦ DEBUG ¦ __main__ ¦ Got event message Message(
		...
		peer_id=PeerChannel(
			channel_id=1699473616
		),
		message='US30 DOW JONES 🇺🇸\nGOLD BUY 1908\nSL  1896\nTP  1912\nTP  1923\nTP  1940\n\n#USE #PROPER #RISK',
		...
	)

We can see that the message came in on our _K1NG Signals_ group (`1699473616`)
with the message:

	US30 DOW JONES 🇺🇸
	GOLD BUY 1908
	SL  1896
	TP  1912
	TP  1923
	TP  1940

	#USE #PROPER #RISK

So now we could go to the exchange history chart and look at what the price was
at 10:34 the morning of Tuesday, March 15th.
