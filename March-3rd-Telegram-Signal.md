The bot tried to create orders from a stale signal that was received a half an hour
after the tip was originally posted because the [Junction bot][1] service used to 
forward the tip has the "standard" subscription for only USD$1.00 per month so it 
has up to one (1) hour delay.

The orders were all rejected. I have not checked the exchange history but I'm guessing
that the price moved past the entry price in the half hour that the tip took to arrive
in our signal group.

Solution: More expensive plans have instantaneous delivery.

## 2022-03-03 18:31:57+00:00

Dow Jones channel posts tip:

    US30 DOW JONES 🇺🇸
    US30 SELL 34000
     SL 34220
    TP 33970
    TP 33800
    TP 33500
    TP 33100
    USE PROPER RISK MANAGEMENT

## 2022-03-03 19:02:48+00:00

King Signals group didn't get the tip for over a half hour:

    US30 DOW JONES 🇺🇸
    US30 SELL 34000
     SL 34220
    TP 33970
    TP 33800
    TP 33500
    TP 33100
    USE PROPER RISK MANAGEMENT

## 2022-03-03 19:02:48+00:00

Kingbot gets signal in less than one second:

    {
      volume: 0.01,
      symbol: "US30",
      type: "SELL",
      entry: 34000,
      sl: 34220,
      tps: [ 33970, 33800, 33500, 33100 ]
    }

Kingbot to create four (4) SELL_STOP orders:

    {
      cmd: 5,
      customComment: "Kingbot Telegram Signal",
      expiration: 1677870169619,
      offset: 0,
      order: 0,
      price: 34000,
      sl: 34220,
      symbol: "US30",
      tp: 33970,
      type: 0,
      volume: 0.01
    }
    ...plus three (3) more orders

Order rejected:

    message: "Invalid prices(limit)"


[1]: https://github.com/stav/kingbot/wiki/Components#junction-bot