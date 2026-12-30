# MoliHost

[English](README.md)

Ospita quello che vuoi su un PC che hai in casa: server di gioco, bot Discord e Telegram, siti, database e i programmi che scrivi tu. Si installa con un comando, si usa dal browser e parla sei lingue: inglese, italiano, spagnolo, francese, tedesco e portoghese.

[![Ospita quello che vuoi, sul PC che hai in casa](docs/img/it/anteprima.png)](https://molinays.github.io/MoliHost/it/)

**[Guarda il sito](https://molinays.github.io/MoliHost/it/)**

## Installarlo

Serve un computer con Ubuntu 22.04, 24.04 o 26.04, oppure Debian 12 o 13. Va bene anche una macchina virtuale.

```bash
curl -fLO https://github.com/Molinays/MoliHost/releases/latest/download/MoliHost-installa.sh
sudo bash MoliHost-installa.sh
```

In qualche minuto mette tutto quello che serve, poi scrive l'indirizzo da aprire e il codice per creare il tuo account. Il pannello risponde solo alla rete di casa: a internet non apre niente.

## Cosa fa

- **329 voci nel catalogo:** 200 giochi, più bot, siti, database, servizi e chat vocale. Ne scegli una, e il pannello la scarica e la prepara.
- **I tuoi programmi** in Node.js, Python, Go, Rust, PHP, Java e altri sette linguaggi, caricati a mano o presi da Git.
- **Una cosa che nel catalogo non c'è?** *Comando libero* avvia qualsiasi programma per Linux.
- **Regge i blackout:** ripara i file rovinati, poi riaccende da solo quello che era acceso.
- **Backup automatici** sul disco che scegli, con una seconda copia su un altro.
- **File, automazioni, permessi per gli amici, avvisi su Discord** e manutenzione del computer.
- **Qualcosa in più per Minecraft:** ogni tipo di server con la versione di Java giusta, plugin e mod da Modrinth, Hangar, SpigotMC e CurseForge, inventari e statistiche dei giocatori, e aggiornamenti che tornano indietro da soli se il server non parte.

![La pagina dei server](docs/img/it/server.webp)

![La console di un bot Discord](docs/img/it/console.webp)

## Un computer solo o tanti

- **Pannello:** la pagina che apri nel browser. Ne basta uno.
- **Nodo:** un altro computer su cui girano dei server, comandato dallo stesso pannello.

Quando crei un server scegli su quale computer metterlo. Un server sta su uno solo: due computer non si sommano. Per aggiungere un nodo vai in *Amministrazione, Nodi, Aggiungi un computer* e incolla sull'altro il comando che ti dà. Devono stare nella stessa rete.

## Dal telefono e da fuori casa

C'è un'app per Android di 2 MB: [scaricala qui](https://github.com/Molinays/MoliHost/releases/latest/download/MoliHost.apk). Il pannello si può aprire anche a internet, e da lì entra solo chi ha i due passaggi. Come si fa è nella [guida](LEGGIMI.md).

## Aggiornarlo

Quando esce una versione nuova il pannello lo dice in *Amministrazione, Sistema*. Un clic la installa, con i server accesi. Accetta solo pacchetti firmati, e se la versione nuova non parte rimette quella di prima.

Il resto è nella [guida](LEGGIMI.md).

## Con cosa è fatto

Il motore che fa girare i server è [Wings](https://github.com/pterodactyl/wings), del progetto Pterodactyl (licenza MIT), scaricato dal suo GitHub durante l'installazione. MoliHost non è un prodotto di Pterodactyl, Mojang o Microsoft. I modelli del catalogo vengono in parte da [Pelican Eggs](https://github.com/pelican-eggs); i loghi appartengono ai rispettivi proprietari e servono solo a riconoscere i programmi (raccolte [Dashboard Icons](https://github.com/homarr-labs/dashboard-icons), [Devicon](https://devicon.dev) e [Simple Icons](https://simpleicons.org)).

## Licenza

Gratuito, ma non open source: puoi installarlo e usarlo dove vuoi, non rivenderlo né ripubblicarlo. I dettagli sono in [LICENZA.txt](LICENZA.txt).
