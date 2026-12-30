# MoliHost guide

[Italiano](LEGGIMI.md)

A panel for hosting anything at home: games, bots, websites, databases and your own programs. It uses Wings as its engine and can replace Pterodactyl.

## Languages

English, Italian, Spanish, French, German and Portuguese. Everyone picks their own from the login page or from Account. The login page and Discord alerts start in the language of the first administrator.

## Installing it

You need a computer with Ubuntu 22.04, 24.04 or 26.04, or Debian 12 or 13, at least 1 GB of memory and 6 GB free. On a Windows PC, put it in a virtual machine.

    curl -fLO https://github.com/Molinays/MoliHost/releases/latest/download/MoliHost-installa.sh
    sudo bash MoliHost-installa.sh

It installs Docker, Wings, the panel and access from your home network, then shows the address and the code to create your account. If it stops halfway, run the same command again.

## Finding your way around

- **Left sidebar:** always the same. Your servers, by group, and Administration.
- **A server's page:** its own menu sits next to the content.
- **Groups:** use **Organize** on the home page. Everyone sees them, administrators set them.
- **Plugin ports:** voice chats, Geyser, web maps, Votifier and Plan get their port by themselves when you install them from the catalog. The Network page of each server shows which port each one uses.
- **Administration:** things that need attention, servers, users, ports, templates, backups, files, system, Java, nodes, activity log, alerts, settings.

## Versions, plugins and mods

- **Updating a server:** the panel warns players, stops the server, makes a backup, updates and checks that it starts. If it doesn't, everything goes back to how it was. It can try on a copy first.
- **Automatic updates:** at the hour you choose, only when nobody is online.
- **Catalog:** Modrinth, Hangar and SpigotMC together, plus CurseForge if you add its free key in Administration, Settings.
- **No overwriting:** a plugin is recognized by the name inside its jar, not by the file name. Whatever is replaced goes to **Removed** (last three versions) and comes back with one click.
- **From Paper to Fabric or Vanilla and back:** since 26.1 they keep world settings in different places. The panel moves them when you switch from the Version page.

## Backups, files and maintenance

- **Backups:** one page for all servers, with times, how many to keep, which disk, and a second copy on another disk.
- **Files:** the data disks and your personal folder, with a trash (30 days), copies between disks, zips and search. What's shown is set in `/etc/molihost/file`.
- **System:** updates, restart (it stops the servers properly and starts them again), services and folders servers can use.
- For these the panel asks for your password again, and the code if you use two-step login. It lasts 15 minutes from the last action.

To let servers use a folder of the computer: `sudo molihost-folders allow /path/to/folder`.

## More computers: nodes

A node is another computer that runs servers, controlled from this same panel.

- Wings is the engine: it's on every computer and starts the servers there.
- A server lives on one computer only: two computers don't add up.
- Files and backups stay on the server's computer. If a node is off, its servers are off and the others aren't.

To add one: Administration, Nodes, Add a computer. You get a command to paste on the other computer, valid for one hour. Both must be on the same network, with an address that doesn't change: set it in your router. If a node's address changes, use Reconnect. If the panel's address changes, nodes can't find it anymore.

Nodes talk to the panel on port 8445, encrypted and open to the home network only.

## Away from home

The panel only answers on your home network until you open it. You need a name that points to your home (for example with No-IP or DuckDNS), a certificate for that name and a port forwarded on the router to this computer. Then:

    sudo molihost-remote open home.example.net 25571

From outside, the password is never enough: it also takes a code, from a phone app or by email. API keys don't work, and the computer's files, disks, restart and updates can only be controlled from home (you can change this in Administration, Settings). To close it again: `sudo molihost-remote close`.

### Giving someone access

*Administration, Users, New user* gives you a link. Whoever opens it, from anywhere, chooses their own password and second step, and is in. It works once and lasts three days. If someone is locked out or lost their phone, the same menu makes a new one: *Send an access link*. People who tried from outside without a second step show up in the list.

### Codes and invites by email

In *Settings, Mail* connect a mailbox (Gmail, iCloud, Brevo or any other): the panel tries it before saving. From then on it can send invites, and an email can be the second step, even as a spare when the phone isn't at hand. With Gmail you need an [app password](https://myaccount.google.com/apppasswords), not your usual one.

### If your home address changes

Home connections often get a new internet address after a power cut, and then your name points nowhere. The panel notices and says so in *Administration, Overview*. In *Settings, Home address name* you can let it update the name by itself, with No-IP, DuckDNS or Dynu.

## After a power cut

**Nothing breaks.** Every ten minutes the panel sets aside worlds, players and settings, copying only what changed. If the computer goes off suddenly, it checks the files before the servers start and puts the damaged ones back. In a world it repairs only the damaged pieces, so everything newer stays. The *Backup* page shows what it did. At most you lose the last few minutes. The copies go on the backup disk, if it isn't the one the servers are on. To turn this off: `sudo systemctl disable --now molihost-salva.timer`.

Everything starts again on its own when the computer turns back on: engine, panel, and the servers that were running. Servers wait up to two minutes for the internet, because routers take longer to start. If the computer itself stays off, look in its BIOS for *Restore on AC power loss* and set it to *Power on*.

## Android app

Download it from Account, Android app. At home it uses the local network, elsewhere the public address. The first time at home it asks whether you trust this computer's certificate, then accepts only that one. It needs Android 10 or newer.

## Updating the panel

Administration, System. **Update** downloads the new version from GitHub, checks its signature, saves the database and installs it. Servers keep running. If the new version doesn't start, the previous one comes back. You can also download `MoliHost-installa.sh` again and run it.

## Terminal

`sudo molihost` lists the commands: `list`, `start`, `stop`, `restart`, `send <server> <command>` and others.

Locked out, or lost the phone with your codes? Ask for a new access link. If you're the one running the panel, `sudo molihost recover <user>` creates a new password and turns off two-step login.

| On the server | What it holds |
| --- | --- |
| `/var/lib/molihost` | Database, images, encryption key. This is the folder to save. |
| `/etc/molihost/molihost.env` | Port and paths |
| `/var/backups/molihost` | Copies of the database, one per update |
| `/opt/molihost/app` | Program |
| `journalctl -u molihost` | Log |

## Moving from Pterodactyl

Each step is separate and can be undone. After the first one, Pterodactyl is still in charge.

1. Download `MoliHost.tar.gz` from the latest release and extract it on the server.
2. `sudo ./deploy/installa.sh` installs it next to Pterodactyl. It only listens locally and doesn't touch Wings.
3. `sudo ./deploy/apri-in-casa.sh` opens it to your home network on port 8444, with the certificate you already use.
4. `sudo /opt/molihost/app/deploy/passa-a-molihost.sh` imports everything and connects Wings. It restarts Wings, not the servers. If something is wrong, or you interrupt it, it undoes itself.

To go back: `sudo /opt/molihost/app/deploy/torna-a-pterodactyl.sh`. To remove Pterodactyl: `sudo /opt/molihost/app/deploy/togli-pterodactyl.sh`. Wings stays, so **don't delete** `/etc/pterodactyl` and `/var/lib/pterodactyl`. The messages of these three scripts are in Italian.
