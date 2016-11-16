If you're running the Bot Framework Emulator behind a firewall or other network boundary and want to connect to a bot hosted remotely, you will need to install and configure tunneling software.

Computers running behind firewalls and home routers are not able to accept ad-hoc incoming requests from the outside world.
Tunneling software provides a way around this by creating a bridge from outside the firewall to your local machine.
[ngrok](https://ngrok.com), developed by [Alan Shreve](https://inconshreveable.com/), is an example of such tunneling software.

The Bot Framework Emulator integrates tightly with ngrok and can launch it for you when it is needed.

## Installing & Configuring ngrok

1. Download the [ngrok](https://ngrok.com) executable to your local machine
2. Configure the path to ngrok in the emulator's App Settings dialog

[screenshot]

3. Verify the emulator is able to successfully launch ngrok

[screenshot]

If you've followed these steps but the emulator is not able to launch ngrok, ensure you have ngrok version `2.1.18` or later. Earlier versions of ngrok have been known to be incompatible.

To check ngrok's version, from the command line:
```
ngrok -v
```

## Using Alternate Tunneling Software

On the emulator's App Settings dialog you are able to set a custom Callback URL. The Callback URL is the endpoint there the bot sends you reply messages.
When ngrok is configured, it controls this value. When ngrok is not configured, the Callback URL defaults to `http://localhost:9002`, but you can change it if necessary to use an endpoint specified by your alternate tunneling software.

