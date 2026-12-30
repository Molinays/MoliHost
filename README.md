# MoliHost

[Italiano](README.it.md)

Host anything on a PC you have at home: game servers, Discord and Telegram bots, websites, databases, and the programs you write yourself. One command to install it, a browser to use it. It speaks English, Italian, Spanish, French, German and Portuguese.

[![Host anything, on the PC you have at home](docs/img/anteprima.png)](https://molinays.github.io/MoliHost/)

**[See the website](https://molinays.github.io/MoliHost/)**

## Install it

You need a computer with Ubuntu 22.04, 24.04 or 26.04, or Debian 12 or 13. A virtual machine works too.

```bash
curl -fLO https://github.com/Molinays/MoliHost/releases/latest/download/MoliHost-installa.sh
sudo bash MoliHost-installa.sh
```

In a few minutes it sets up everything it needs, then shows the address to open and the code to create your account. The panel only answers on your home network: it opens nothing to the internet.

## What it does

- **329 entries in the catalog:** 200 games, plus bots, websites, databases, services and voice chat. Pick one, and the panel downloads it and sets it up.
- **Your own programs** in Node.js, Python, Go, Rust, PHP, Java and seven more languages, uploaded or taken from Git.
- **Something not in the catalog?** *Custom command* starts any Linux program.
- **Survives power cuts:** it repairs damaged files, then turns back on whatever was running.
- **Automatic backups** on the disk you choose, with a second copy on another one.
- **Files, schedules, permissions for friends, Discord alerts** and computer maintenance.
- **Something extra for Minecraft:** every kind of server with the right Java version, plugins and mods from Modrinth, Hangar, SpigotMC and CurseForge, players' inventories and stats, and updates that undo themselves if the server doesn't start.

![The servers page](docs/img/server.webp)

![The console of a Discord bot](docs/img/console.webp)

## One computer or many

- **Panel:** the page you open in the browser. One is enough.
- **Node:** another computer that runs servers, controlled from the same panel.

When you create a server you choose which computer it goes on. A server lives on one computer only: two computers don't add up. To add a node, go to *Administration, Nodes, Add a computer* and paste the command it gives you on the other one. They must be on the same network.

## From your phone and away from home

There's a 2 MB Android app: [download it here](https://github.com/Molinays/MoliHost/releases/latest/download/MoliHost.apk). The panel can also be opened to the internet, and from there only people with two-step login can get in. The [guide](GUIDE.md) explains how.

## Update it

When a new version is out, the panel says so in *Administration, System*. One click installs it while your servers keep running. It only accepts signed packages, and if the new version doesn't start it puts the previous one back.

Everything else is in the [guide](GUIDE.md).

## What it's made with

The engine that runs the servers is [Wings](https://github.com/pterodactyl/wings), from the Pterodactyl project (MIT license), downloaded from its GitHub during installation. MoliHost is not a product of Pterodactyl, Mojang or Microsoft. Some of the catalog templates come from [Pelican Eggs](https://github.com/pelican-eggs). Logos belong to their owners and are only used to identify the programs (from [Dashboard Icons](https://github.com/homarr-labs/dashboard-icons), [Devicon](https://devicon.dev) and [Simple Icons](https://simpleicons.org)).

## License

Free, but not open source: you can install and use it wherever you like, but not resell or republish it. Details in [LICENSE.txt](LICENSE.txt).
