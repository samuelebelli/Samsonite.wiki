# Estendibilità 

Il progetto è pensato per crescere. Questa sezione spiega come aggiungere nuove funzionalità e quali parti del codice andranno toccate. 

## Aggiungere un nuovo tipo di oggetto

Ogni oggetto implementa l'interfaccia `Oggetto` (`getNome()`, `getDescrizione()`, `usa(Eroe)`). `Inventario`, `Gioco` e `Combattimento` lavorano solo con `Oggetto`, quindi non conoscono i tipi concreti. 

Esempi già presenti: `Pozione`, `PozioneTotale`, `Arma`, `ArmaMonouso`.

Per aggiungere, ad esempio, un' `Armatura`:

1. creare la classe `Armatura` nel package `model` che implementa `Oggetto`;
2. aggiungere l'armatura in un metodo di `Eroe`, se serve un nuovo stato;
3. aggiungere il tipo in `RepositoryFile` (riga in `salva` e `case` in `carica`);
4. aggiungere l'oggetto agli oggetti iniziali in `ControllerPrincipale`;
5. facoltativo: scegliere un'icona in `FinestraPrincipale.creaCarta`.

Le classi: `Inventario`, `Gioco` e `Combattimento` non vanno modificate.

## Aggiungere un nuovo mostro
I mostri sono descritti da `SchedaMostro` (nome, vita, attacco). Basta aggiungere una nuova scheda all'elenco passato a `Gioco` in `creaController()`: la view crea da sola la nuova carta. Il salvataggio non cambia, perchè i mostri non vengono salvati. 

## Cambiare il sistema di salvataggio 
Il controller dipende solo dall'interfaccia `RepositoryPartita`. Per salvare su JSON, database o cloud:
1. scrivere una nuova classe che implementa `RepositoryPartita`; 
2. passarla al `ControllerPrincipale` al posto di `RepositoryFile`. 

Model, view e controller non dovranno essere cambiati. 

## Cambiare l'interfaccia grafica

Il model non conosce la grafica e la view parla solo con `ControllerPrincipale`. Per una nuova interfaccia (altra schermata JavaFX, applicazione mobile, ecc.) si scrive una nuova view che usa lo stesso model e lo stesso controller.

## Modificare le regole di combattimento

Le regole stanno in `Combattimento.turno()`, separate da testo e grafica. Per introdurre qualcosa di nuovo basta intervenire lì e, se servono nuovi dati, estendere `RisultatoTurno`.

## Idee di evoluzione

- più stanze o livelli;
- ricompense: il mostro sconfitto lascia un oggetto;
- salvataggio in formato JSON;
- un obiettivo finale della partita.

## Limiti attuali

- Il salvataggio riconosce i tipi di oggetto con `instanceof`: un nuovo tipo richiede di aggiornare `RepositoryFile`. Un'evoluzione possibile è far dichiarare a ogni oggetto il proprio tipo e valore.
- Gli oggetti e i mostri iniziali sono definiti nel codice; potrebbero essere letti da un file di configurazione.
