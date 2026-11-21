# 🤖 Uso dell'AI

Questa sezione descrive in modo dettagliato quali strumenti di intelligenza artificiale ho usato nel progetto Samsonite e per quali scopi.

## Strumenti utilizzati
Ho usato Claude (Anthropic) tramite chat.

## In cosa sono stato aiutato

| Ambito | Uso dell'AI |
|---|---|
| Progettazione | Discussione dell'architettura (MVC con livello di persistenza), della separazione tra model, controller e view e della struttura dei package. |
| Codice del model | Aiuto nella revisione delle classi `Eroe`, `Oggetto`, `Pozione`, `PozioneTotale`, `Arma`, `ArmaMonouso`, `Inventario`, `Mostro`, `SchedaMostro`, `Combattimento`, `RisultatoTurno`, `Gioco`. |
| Persistenza | Aiuto nella revisione e controllo di bug trovati durante la stesura e problemi alla quale non riuscivo a trovare una soluzione di `RepositoryPartita`, `RepositoryFile` e `StatoPartita`. |
| Controller e view | Aiuto nella revisione e controllo di bug trovati durante la stesura e problemi alla quale non riuscivo a trovare una soluzione di `ControllerPrincipale`, `PartitaIniziale` e `FinestraPrincipale`, comprese schermate, carte dell'inventario e dei mostri, barre della vita. |
| Stile | Aiuto nella creazione del file `stile.css`. |
| Configurazione | Supporto per Gradle, JDK 25 e JavaFX, e risoluzione di errori di build. |

## Cosa ho fatto io

Tutte le funzionalità del gioco sono state pensate da me e integrate tramite la mia conoscenza e quella dell'intelligenza artificiale (quando necessario). L'AI è stata usata sicuramente più per controllare bug e cercare una soluzione in fase di errore, qualsiasi aggiunta doveva però rimanere coerente al mio modo di visione del gioco .

