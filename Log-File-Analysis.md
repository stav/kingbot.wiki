In order to make sure the bot is working correctly we need to follow money.

The data flow is:

`Telegram` -> `SignalBot` -> `K1NG Signals` -> `Telethon` -> `Sserver` -> `Parser` -> `XTB`

Here is a list of the log files:

	logs
	├──  kingbot.log
	├──  kingmsg.log
	├──  telegram-parser.log
	├──  telegram-server.log
	└──  telethonx.log

The basic flow is:

	telethonx -> parser -> server

## Telethon

The _Telethon_ client is the first line of defense.  It is the thing that listens
to the _Telegram_ chats for messages and sends them to the Kingbot server for
processing.

The Telethon log file is called `telethonx.log` and contains lines like:

	2022-03-15 10:44:26,187 ¦ DEBUG ¦ __main__ ¦ Got event message Message(...)
	2022-03-15 10:44:26,179 ¦ DEBUG ¦ __main__ ¦ Sending request to http://localhost:8000
	2022-03-15 10:44:26,187 ¦ DEBUG ¦ __main__ ¦ Got response: b'...'

In the above three lines we can see that three (3) things are logged:

1. the client got the chat message,
2. a data request is sent to the server,
3. the client received a response from the server.

A typical server response might look something like:

	b'Error: No parsers available for data 1699473616 {"cid":1699473616,"fid":"PeerUser(user_id=374139448)","date":"2022-03-15 14:44:26+00:00","eindex":1,"msg":"US30 DOW JONES \\nGOLD TP 1 HIT 40 PIPS"}'

This response can be broken down into:

- Message - `Error: No parsers available for data`
- Chat Id number - `1699473616` (K1NG Signals)
- Data sent to server - `{"cid":1699473616,"fid":"PeerUser(user_id=374139448)"...`

The data above sent to the server is easier to read formatted:

	{
	    "cid": 1699473616,
	    "fid": "PeerUser(user_id=374139448)",
	    "date": "2022-03-15 14:44:26+00:00",
	    "eindex": 1,
	    "msg": "US30 DOW JONES \\nGOLD TP 1 HIT 40 PIPS"
	}

So what we need is take the signals from the K1NG Signals group and go to the telethonx.log file and look up the event based on the time and make sure that the message was sent to the server

