# MoliHost

[English](README.md)

Un pannello per ospitare a casa server di gioco, bot e siti. Si installa con un comando, si usa dal browser e parla sei lingue: inglese, italiano, spagnolo, francese, tedesco e portoghese.

[![I tuoi server, sul PC che hai in casa](docs/img/it/anteprima.png)](https://molinays.github.io/MoliHost/it/)

**[Guarda il sito](https://molinays.github.io/MoliHost/it/)**

## Installarlo

Serve un computer con Ubuntu 22.04, 24.04 o 26.04, oppure Debian 12 o 13. Va bene anche una macchina virtuale.

```bash
curl -fLO https://github.com/Molinays/MoliHost/releases/latest/download/MoliHost-installa.sh
sudo bash MoliHost-installa.sh
```

In qualche minuto mette tutto quello che serve, poi scrive l'indirizzo da aprire e il codice per creare il tuo account. Il pannello risponde solo alla rete di casa: a internet non apre niente.

## Cosa fa

- **Minecraft per intero:** Paper, Purpur, Folia, Fabric, Forge, NeoForge, Vanilla e Velocity, con la versione di Java giusta. Se un aggiornamento non parte, torna tutto com'era.
- **Plugin e mod** da Modrinth, Hangar, SpigotMC e CurseForge, senza doppioni né sovrascritture. Chat vocale, mappe web e Geyser ricevono la loro porta da soli.
- **Giocatori:** inventario, statistiche, progressi, whitelist e ban.
- **329 voci nel catalogo:** giochi, bot Discord e Telegram, database, siti e servizi.
- **Regge i blackout:** ripara mondi e file rovinati, poi riaccende i tuoi server da solo.
- **Backup automatici** sul disco che scegli, con una seconda copia su un altro.
- **File, automazioni, permessi per gli amici, avvisi su Discord** e manutenzione del computer.

![La pagina dei server](docs/img/it/server.webp)

![La scheda di un giocatore, con inventario e statistiche](docs/img/it/giocatore.webp)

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
