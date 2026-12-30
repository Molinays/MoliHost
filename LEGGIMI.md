# MoliHost

[English](GUIDE.md)

Un pannello per ospitare a casa quello che vuoi: giochi, bot, siti, database e i programmi che scrivi tu. Usa Wings come motore e prende il posto di Pterodactyl. Parla inglese, italiano, spagnolo, francese, tedesco e portoghese: ognuno sceglie la sua nella pagina di accesso o da Account. Pagina di accesso e avvisi Discord partono nella lingua del primo amministratore.

## Cosa fa

- **Server:** console, andamento, file con editor, giocatori, regole di gioco, backup, automazioni, copie, limiti.
- **Versioni:** Paper, Purpur, Folia, Vanilla, Fabric, Velocity, Forge, NeoForge. Sceglie Java da solo (8, 11, 16, 17, 21, 25). Avvisa chi gioca, spegne, fa il backup, aggiorna e controlla che il server parta. Se non parte, rimette tutto com'era al momento dello spegnimento. Può provare prima su una copia.
- **Plugin e mod:** riconosce i jar dall'impronta e cerca aggiornamenti su Modrinth e Hangar. Il jar di prima resta in `.molihost/plugin-precedenti`.
- **Aggiornamenti automatici:** all'ora che scegli, solo se non c'è nessuno online.
- **Rete Velocity:** collega un server al proxy in un colpo solo, chiave segreta e firewall compresi.
- **Catalogo:** 329 voci in ordine, con logo o copertina. 200 giochi, linguaggi (Node.js, Python, Java, Bun, Deno, PHP, Go, Rust, C++, C#, Lua, Elixir, Dart), bot Discord e Telegram già funzionanti, database (PostgreSQL, MySQL, MariaDB, MongoDB, Redis), siti e servizi (WordPress, n8n, Uptime Kuma, Gitea, Grafana e altri), chat vocale. In più importa gli egg di Pterodactyl e Pelican.
- **Database:** la pagina Rete dà indirizzo, utente e password pronti da copiare.
- **Mondi:** crei un mondo nuovo, torni a uno vecchio, lo scarichi o lo elimini.
- **Avvisi su Discord:** un messaggio quando un server cade, un aggiornamento finisce, un backup non riesce o il disco si riempie.
- **Aspetto:** copertine e icone disegnate in otto stili oppure tue, loghi veri, tema chiaro e scuro, sette colori, server accesi in evidenza o solo elenco, icona del pannello a scelta. Il vetro si può spegnere sui computer lenti. Le animazioni si vedono anche con gli effetti di Windows spenti.
- **Accessi:** permessi per ogni server, due passaggi, chiavi API, registro. Con i due passaggi attivi, SFTP vuole una chiave API al posto della password.
- **Porte dei plugin:** chat vocali, Geyser, mappe web, Votifier e Plan ricevono la loro porta da soli quando li installi dal catalogo. La pagina Rete di ogni server dice quale usa ognuno.
- **Database e servizi:** i database nascono raggiungibili solo dagli altri server. I servizi nascono con l'amministratore già creato, così non se li prende il primo che apre la pagina.

## Backup, file e manutenzione dal pannello
- **Backup**: una pagina per tutti i server, con orari, quanti tenerne, su quale disco e una seconda copia su un altro disco. Cambiando disco gli archivi si copiano, si ricontrollano e solo dopo si tolgono da quello vecchio.
- **File**: i dischi dei dati e la cartella personale, con cestino (30 giorni), copie fra dischi, zip e ricerca. Gira come programma a parte (`molihost-file`) con l'utente normale. Cosa si vede lo decide `/etc/molihost/file`.
- **Computer**: aggiornamenti, riavvio (spegne i server con calma e poi li riaccende), servizi e cartelle collegabili.
- Per File, cambio disco e manutenzione il pannello richiede la password, e il codice se ci sono i due passaggi. Vale 15 minuti dall'ultima azione.
- Le azioni di root sono solo quelle elencate in `deploy/op.sh`; l'esito resta in `/var/lib/molihost-op`, i dettagli in `journalctl -u 'molihost-op@*'`.

## Come è diviso
- **Barra a sinistra**: sempre la stessa. Server, divisi per gruppo, e Amministrazione.
- **Pagina di un server**: ha il suo menu accanto al contenuto.
- **Gruppi**: dalla Home, **Organizza**. Li vede tutta la gente del pannello, li decide chi amministra.
- **Amministrazione**: panoramica con le cose da sistemare, server, utenti, porte, modelli, backup, file, sistema, Java, nodi, registro, avvisi, impostazioni (compreso l'obbligo dei due passaggi).

## Plugin, mod e giocatori
- **Catalogo**: Modrinth, Hangar e SpigotMC insieme, più CurseForge se metti la sua chiave gratuita in Amministrazione, Impostazioni. Filtri per categoria e ordine, più elementi in una volta.
- **Niente sovrascritture**: conta il nome scritto dentro il jar, non quello del file. Lo stesso plugin preso altrove prende il posto di quello vecchio; due diversi con lo stesso nome di file restano tutti e due. Quello che esce va in **Tolti** (le ultime tre versioni) e si rimette con un clic.
- **Giocatori**: di ognuno inventario, baule dell'End, salute, posizione, statistiche e progressi, letti dai file del mondo. Il gioco li salva ogni qualche minuto; Aggiorna glielo chiede subito.
- **Da Paper a Fabric, Vanilla e ritorno**: dalla 26.1 tengono le impostazioni del mondo in posti diversi. Il pannello le sposta da solo a ogni cambio, regole di gioco comprese. Vale con il cambio dalla pagina Versione; con Forge e NeoForge compare il pulsante "Sistema il mondo e avvia".
- **Mod che non vanno d'accordo**: se manca una mod o la versione è sbagliata, la pagina Mod lo segna e all'avvio il pannello dice quale.
- Le icone degli oggetti si preparano da sole la prima volta, dai file ufficiali di Mojang, in `oggetti` nella cartella dei dati.

## Installarlo
Serve un computer con Ubuntu 22.04, 24.04 o 26.04, oppure Debian 12 o 13, almeno 1 GB di memoria e 6 GB liberi. Su un PC con Windows va messo in una macchina virtuale.

    curl -fLO https://github.com/Molinays/MoliHost/releases/latest/download/MoliHost-installa.sh
    sudo bash MoliHost-installa.sh

Installa Docker, Wings, il pannello e l'accesso dalla rete di casa, poi scrive l'indirizzo e il codice per creare l'account. Se si interrompe, rilancia lo stesso comando. Il pannello non si apre a internet: risponde solo alla rete di casa.

## Usare più computer: i nodi
Un nodo è un altro computer su cui girano dei server, comandato da questo stesso pannello.

- **Il pannello** è la pagina che apri nel browser. Ne basta uno.
- **Wings** è il motore: sta su ogni computer e accende i server lì.
- Quando crei un server scegli su quale computer metterlo. Un server sta su uno solo: due computer non si sommano.
- File e backup restano sul computer del server. Se un nodo è spento, i suoi server sono spenti e gli altri no.

Per aggiungerne uno: Amministrazione, Nodi, Aggiungi un computer, *Comandarlo da qui*. Dà un comando da incollare sull'altro computer, valido un'ora. Tutti e due devono stare nella stessa rete, con un indirizzo che non cambia: fissalo dal router. Se cambia quello di un nodo, usa Ricollega. Se cambia quello del pannello, i nodi non lo trovano più.

*Installare un MoliHost a parte*, nella stessa finestra, crea invece un pannello indipendente, con i suoi utenti.

I nodi parlano con il pannello sulla porta 8445, cifrata e aperta solo alla rete di casa.

## Entrarci da fuori casa
Il pannello risponde solo alla rete di casa finché non lo apri. Servono un nome che punta a casa tua (per esempio con No-IP o DuckDNS), un certificato per quel nome e una porta inoltrata sul router verso questo computer. Poi:

    sudo molihost-fuori apri casa.example.net 25571

Da fuori la password non basta mai: serve anche un codice, dall'app sul telefono o per email. Le chiavi API non valgono, e i file del computer, i dischi, il riavvio e gli aggiornamenti restano comandabili solo da casa (si cambia in Amministrazione, Impostazioni). Per richiudere: `sudo molihost-fuori chiudi`.

### Dare accesso a qualcuno

*Amministrazione, Utenti, Nuovo utente* ti dà un link. Chi lo apre, da qualunque posto, sceglie la sua password e il secondo passaggio, ed è dentro. Vale una volta e dura tre giorni. Se qualcuno resta fuori o perde il telefono, dallo stesso menu ne prepari un altro: *Manda un link d'accesso*. Chi ha provato a entrare da fuori senza secondo passaggio si vede nell'elenco.

### Codici e inviti per email

In *Impostazioni, Posta* colleghi una casella (Gmail, iCloud, Brevo o un'altra): il pannello la prova prima di salvarla. Da lì in poi manda gli inviti, e l'email può fare da secondo passaggio, anche di riserva quando non hai il telefono. Con Gmail serve una [password per le app](https://myaccount.google.com/apppasswords), non quella solita.

### Se cambia l'indirizzo di casa

Dopo un blackout la linea di casa riceve spesso un indirizzo internet nuovo, e il tuo nome punta al vuoto. Il pannello se ne accorge e lo dice in *Amministrazione, Panoramica*. In *Impostazioni, Nome di casa* puoi lasciargli aggiornare il nome da solo, con No-IP, DuckDNS o Dynu.

## Dopo un blackout

**Non si rompe niente.** Ogni dieci minuti il pannello mette da parte mondi, giocatori e configurazioni, copiando solo quello che è cambiato. Se il computer si spegne di colpo, controlla i file prima che i server si accendano e rimette a posto quelli rovinati. In un mondo ripara solo i pezzi rotti, così tutto quello che è più nuovo resta. La pagina *Backup* dice cosa ha fatto. Al massimo si perdono gli ultimi minuti. Le copie vanno sul disco dei backup, se non è lo stesso dei server. Per spegnerla: `sudo systemctl disable --now molihost-salva.timer`.

Quando il computer si riaccende riparte tutto da solo: motore, pannello e i server che erano accesi. I server aspettano internet fino a due minuti, perché il router ci mette di più. Se il computer resta spento, cerca nel BIOS *Restore on AC power loss* e mettilo su *Power on*.

## App per Android
Si scarica da Account, App per Android. In casa usa la rete locale, fuori l'indirizzo pubblico. La prima volta in casa chiede se ti fidi del certificato di questo computer: poi accetta solo quello. Serve Android 10 o più recente.

## Aggiornarlo
Amministrazione, Sistema: quando esce una versione nuova lo dice lì e nella Panoramica. **Aggiorna** la scarica da GitHub, controlla la firma, salva il database e la installa. I server restano accesi. Se la versione nuova non parte, torna quella di prima.

Senza passare dal pannello: scarica di nuovo `MoliHost-installa.sh` e rilancialo.

Si installa solo un pacchetto firmato con la chiave di chi pubblica: quella pubblica è in `deploy/firma.pub`. Chi fa una sua versione mette la propria chiave lì, l'indirizzo da cui scaricare in `/etc/molihost/rilasci` e quello da controllare in `MOLI_RELEASES`, dentro `/etc/molihost/molihost.env`.

## Passare da Pterodactyl

Ogni passo è separato e si può annullare. Dopo il primo, Pterodactyl continua a comandare.

1. Scarica `MoliHost.tar.gz` dall'ultima versione su GitHub ed estrailo sul server.
2. `sudo ./deploy/installa.sh` lo installa accanto a Pterodactyl. Ascolta solo in locale e non tocca Wings.
3. `sudo ./deploy/apri-in-casa.sh` lo apre alla rete di casa sulla porta 8444, con il certificato che usi già.
4. `sudo /opt/molihost/app/deploy/passa-a-molihost.sh` importa tutto e collega Wings. Riavvia Wings, non i server. Se qualcosa non torna, o se lo interrompi, annulla da solo. Solo a cose fatte ferma le automazioni di Pterodactyl e accende quelle importate.

Per tornare indietro: `sudo /opt/molihost/app/deploy/torna-a-pterodactyl.sh`. Prima controlla che Pterodactyl funzioni ancora ed elenca le modifiche che non passano.

Per togliere del tutto Pterodactyl: `sudo /opt/molihost/app/deploy/togli-pterodactyl.sh`. Controlla che non lo usi più nessuno, archivia database e file in `/root/pterodactyl-archivio-…`, poi spegne il suo sito, la coda, PHP, MariaDB e Redis (solo se non servono ad altri). Wings resta: è il motore, quindi **non cancellare** `/etc/pterodactyl` e `/var/lib/pterodactyl`. Per rimetterlo: lo stesso comando con `annulla`.

Da uno script si manda un comando a un server con `sudo molihost comando <server> <testo>`. I comandi del terminale hanno anche un nome inglese: `molihost` da solo li elenca.

## Dove stanno le cose

| Sul server | Cosa contiene |
| --- | --- |
| `/var/lib/molihost` | Database, immagini, chiave di cifratura. È la cartella da salvare. |
| `/etc/molihost/molihost.env` | Porta e percorsi |
| `/var/backups/molihost` | Copie del database, una a ogni aggiornamento |
| `/opt/molihost/app` | Programma |
| `journalctl -u molihost` | Registro |

## Se resti chiuso fuori

Se perdi la password, o il telefono dei due passaggi, fatti mandare un link d'accesso nuovo. Se amministri tu: `sudo molihost rientra <utente>` crea una password nuova e toglie i due passaggi.
