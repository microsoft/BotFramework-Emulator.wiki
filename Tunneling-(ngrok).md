Computers running behind firewalls and home routers are not able to accept ad-hoc incoming requests from outside computers.
Tunneling software provides a way around this limitation by creating a bridge from outside the firewall to your localhost machine.
[ngrok](https://ngrok.com), developed by [Alan Shreve](https://inconshreveable.com/), is an example of such tunneling software.

If you're running the Bot Framework Emulator behind a firewall or other network boundary, you will need to install and configure ngrok (or your tunneling solution of choice) in order to communcate with bots running remotely.

The Bot Framework Emulator integrates tightly with ngrok and can launch it for you when needed. This does require a bit of configuration on your part.

## Installing & Configuring ngrok

1. Download [ngrok](https://ngrok.com) to your local machine
2. Configure its path in the emulator's App Settings dialog

[screenshot]

3. Verify the emulator is able to successfully launch ngrok

[screenshot]

If you've configured the ngrok path but the emulator is not able to launch it, check to ensure you're running ngrok version `2.1.18` or later. Earlier versions of ngrok have been known to be incompatible with the emulator.

To check ngrok's version, from the command line:
```
ngrok -v
```

## Using Alternate Tunneling Software

From the emulator's App Settings screen you are able to set a custom Callback URL. This is the endpoint there the bot will send you reply messages.
When ngrok is configured, it controls this value. When ngrok is not configured, it defaults to `http://localhost:9002`, but you can change it if necessary to use an endpoint specified by your alternate tunneling software.
