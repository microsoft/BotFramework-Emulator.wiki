Computers running behind firewalls and home routers are not able to accept ad-hoc incoming requests from the outside world.
Tunneling software provides a way around this by creating a bridge from outside the firewall to your local machine.
[ngrok](https://ngrok.com), developed by [Alan Shreve](https://inconshreveable.com/), is an example of such tunneling software.

If you're running the Bot Framework Emulator behind a firewall or other network boundary and want to connect to a bot hosted remotely, you will need to install and configure ngrok or your alternate tunneling software of choice.

The Bot Framework Emulator integrates tightly with ngrok and can launch it for you when needed. This does require a bit of setup on your part.

## Installing & Configuring ngrok

1. Download [ngrok](https://ngrok.com) to your local machine
2. Configure its path in the emulator's App Settings dialog

[screenshot]

3. Verify the emulator is able to successfully launch ngrok

[screenshot]

If you've followed these steps, but the emulator is unable to launch ngrok, ensure have ngrok version `2.1.18` or later. Earlier versions of ngrok have been known to be incompatible.

To check ngrok's version, from the command line:
```
ngrok -v
```

## Using Alternate Tunneling Software

From the emulator's App Settings screen you are able to set a custom Callback URL. This is the endpoint there the bot will send you reply messages.
When ngrok is configured, it controls this value. When ngrok is not configured, it defaults to `http://localhost:9002`, but you can change it if necessary to use an endpoint specified by your alternate tunneling software.

