If you're running the Bot Framework Emulator behind a firewall or other network boundary and want to connect to a bot hosted remotely, you will need to install and configure tunneling software.

Computers running behind firewalls and home routers are not able to accept ad-hoc incoming requests from the outside world.
Tunneling software provides a way around this by creating a bridge from outside the firewall to your local machine.
[Dev Tunnels](https://aka.ms/devtunnels) is an example of such tunneling software.


## Installing & Configuring Dev Tunnels

1. Download the [Dev Tunnels](https://aka.ms/devtunnels) in your OS
3. Create a tunnel pointing to your local port, eg: `devtunnel host -a -p 3978`
2. Configure the dev tunnel URL in Settings

![image](https://github.com/user-attachments/assets/cd2a81c5-262b-4f81-b329-88bf25ef32c9)





