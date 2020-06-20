# Feature principali

- aggiungere all’invio di messaggi gli altri parametri che per ora non sono stati considerati
- separazione della interfaccia di editing da quella di “esecuzione”
- supporto connettori multipli
- supporto esecuzione schedulata
- importatore "proxy", con connessione ad un url specificato

# Riga di Comando:

- `iosdk start` avvia solamente il server e non l’editor e deploya automaticamente tutti i connettori configurati
- `iosdk install <url>` installa un nuovo connettore prendendolo da github e lo aggiunge alla configurazione
- `iosdk edit <directory>` avvia l’editor su uno dei connettori presenti per editarlo

# Interfaccia utente

- eliminare la voce “developement” dal menu
- mostrare connettori multipli che possono essere selezionati con un tab
- mostrare una interfaccia per l’esecuzione schedulata di un connettore