Specifiche per il test Livenet



opzioni:
-- list :
mostra il contenuto di della cartella IMAGES

-- name:
parametro per la funzione do_chroot

--commit:
crea uno snapshot per confermare le modifiche all’immagine
[SE ESISTE UN BACKUP]
	creo anche il differenziale in increases/{IMAGE}]

--rollback:
esegue il restore all’ultimo snapshot eseguto

-- new-image [nome] - -create
crea una nuova immagine per i client

-- backup [nome]
partendo dall’ultimo snapshot deve creare un tar.gz dell’immagine

-- help
mostra la guida


## convenzioni:
       1. gli snapshot sono nominati con un timestamp in formato unix
       2. l’immagine di backup è sempre una, quando eseguo un backup viene cancellata la precedente
       3. l’immagine del client è sempre basata su bionic 64 bit
       4. quando creo un backup, i vecchi snapshot relativi a quell’immagine vengono eliminati

## funzionalità da aggiungere:
### non importanti
    1. mettere in un file a parte il template per la creazione dell’immagine così da poter creare client per architetture diverse
    2. creare un’immagine a partire da un’altra immagine (la vecchia funzione “from cache”) 

### importanti
    1. mantenere aggiornato il file etc/schroot/schroot.conf è complicato, si immagina un servizio denominato ln-image-service che, partendo dal contenuto della cartella IMAGES, costruisce il file schroot.conf facendo un backup del precedente file di default. Il servizio viene avviato dal comando ln-image oppure all’avvio della macchina. Le funzioni do-create e do-destroy devono creare un file temporaneo per avvertire il servizio della necessità di aggiornare l’elenco.
Il servizio deve aggiornare autoticamente il mount in bind, questo per evitare di dover toccare a meno il file etc/fstab  che potrebbe contenere altre opzioni per la configurazione locale del server

    2. Possibilità di eliminare un’immagine con l’opzione ln-image - - destroy [nome] deve eliminare la cartella LNPZFS/livenet/increases/{IMAGE}, LNPZFS/livenet/backups/{IMAGE}, LNPZFS/livenet/image, distruggere il volume zfs associato all’immagine.



Modific## he apportate

    1. la creazione dell’immagine è automatizzata, l’utente di default è livenet con password univr
    2. vene eliminata la possibilità di scegliere architettura e distribuzione (rimettere)

