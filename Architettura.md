# Architettura 
Samsonite è organizzato secondo il pattern **MVC** (Model, View, Controller), con un livello aggiuntivo utilizzato per la persistenza. Tutte le classi sono nel package `it.unicam.cs.mpgc.rpg130662`.

## Panoramica

```
view  -->  controller  -->  model
                │
                └-------->  persistenza
```

|Package|Ruolo|
|---|---|
|model| Concetti e regole del gioco: eroe, oggetti, inventario, mostri, combattimento.|
| controller| Collegamento tra la view, model e persistenza. |
| view| Interfaccia grafica JavaFX e stile CSS. |
| persistenza| Salvataggio e caricamento della partita. |


## Regole delle dipendenze 

Ogni livello conosce solo quello alla sua destra dello schema: 

- il **model** non conosce né view, né controller e nemmeno la persistenza: contiene solo regole di gioco e può essere usato con qualsiasi interfaccia; 
- la **view** non accede mai direttamente a `Eroe` o `Inventario` : chiede tutto al controller, che restituisce testi e valori già pronti (per esempio `getTestoVita()` o `getFrazioneVita()`);
- il **controller** conosce il model e dipende dalla persistenza solo tramite l'interfaccia `RepositoryPartita`; 
- la partita iniziale (eroe, oggetti di partenza, mostri) è definita in un solo punto, la classe `PartitaIniziale`: né la view né il controller hanno valori di partenza scritti nel codice.

## Perchè questa struttura 

- **Responsabilità separate**: le regole del gioco si trovano in `Combattimento`, il testo da mostrare nel controller, il disegno della schermata nella view.  
- **Interfaccia Sostitutibile**: poichè il model non dipende dalla grafica, la schermata JavaFX può essere sostituita (mobile, web)riutilizzando model e controller. 
- **Salvataggio Sostituibile**: il controller usa l'interfaccia `RepositoryPartita`, quindi il formato di salvataggio si cambia scrivendo una nuova implementazione. 
- **Oggetti estendibili**: ogni oggetto implementa l'interfaccia `Oggetto`; `Inventario` e `Gioco` lavorano con `Oggetto`, senza sapere di che tipo sia. 


## Scelte di progetto

- **Validazione nei costruttori**: `Eroe`, `Mostro`, `Pozione`, `Arma` e le altre classi rifiutano dati non validi (nomi vuoti, vita non positiva), così non esistono oggetti in stato incoerente.
- **Incapsulamento**: i campi sono privati e si modificano solo con metodi dal significato preciso (`cura`, `subisciDanno`, `aumentaAttacco`); `Inventario` espone una vista non modificabile, quindi la capienza non può essere aggirata.
- **Record per i dati**: `SchedaMostro`, `RisultatoTurno` e `StatoPartita` sono `record`, perché contengono solo dati.
- **Mostro creato a ogni scontro**: `SchedaMostro` descrive il mostro e ne crea un'istanza nuova a ogni combattimento, quindi un mostro sconfitto non resta "morto".
- **Risultato del turno come dato**: `Combattimento.turno()` restituisce un `RisultatoTurno` con i danni; il controller lo trasforma in testo e la view lo mostra.
## Flusso di esempio: pulsante "Attacca"

1. La view esegue l'azione del pulsante e chiama `controller.attacca()`.
2. Il controller chiama `combattimento.turno()`.
3. `Combattimento` fa subire danno al mostro e, se è vivo, all'eroe, poi restituisce un `RisultatoTurno`.
4. Il controller costruisce la riga di testo ("Colpisci Goblin per 10...").
5. La view mostra il testo nel registro e aggiorna barre e statistiche.

## Limiti noti

- Il caricamento (`RepositoryFile.carica`) richiede un `case` per ogni nuovo tipo di oggetto.
- L'icona di ogni oggetto è scelta nella view in base al tipo.



