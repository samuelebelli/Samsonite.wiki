# 📚 Classi e responsabilità

Tutte le classi sono nel package `it.unicam.cs.mpgc.rpg130662`.

## Model 
|Classe|Responsabilità|
|---|---|
|Eroe|Il personaggio del giocatore: nome, attacco, punti vita (attuali e massimi) e bonus del prossimo colpo. Permette di garantire che la vita resti tra 0 e il massimo (100)|
|Oggetto (Interface)|Condizioni generali che deve avere ogni oggetto che la implementa: nome, descrizione, tipo e valore (usati dal salvataggio) e usa(Eroe)|
|Pozione|Oggetto che permette di ripristinare una quantità fissa di vita, pari a 20 unità. |
|PozioneTotale|Oggetto che permette di ripristinare tutti i punti vita dell'eroe.|
|Arma|Oggetto che permette di aumentare in modo permanente i punti inflitti al mostro durante il combattimento. |
|ArmaMonouso|Oggetto che permette di potenziare un solo attacco, dopo il suo utilizzo la spada permette di infliggere punti danno aggiuntivi, 30 punti danno (invece dei 10 dell'arma classica), ma può essere usata solamente una volta in partita. |
|Inventario|Elenco degli oggetti con capienza massima (5), espone una vista non modificabile. |
|Mostro|Nemico con nome, vita e attacco.|
|SchedaMostro (record)| Descrizione di un mostro del menù. Crea un "mostro" nuovo ad ogni scontro.|
|Combattimento|Scontro a turni tra l'eroe e il mostro: esegue i turni e stabilisce l'esito|
|RisultatoTurno (record)|Danni inflitti durante un turno di combattimento|
|Gioco|Tiene insieme eroe, inventario e mostri disponibili; usa gli oggetti e avvia i combattimenti.|
|PartitaIniziale| Definisce in un solo punto come inizia una partita: eroe, oggetti di partenza e mostri disponibili. |

## Persistenza 

|Classe|Responsabilità|
|---|---|
|RepositoryPartita (Interface) |Condizioni per salvare e caricare una partita, senza definire il formato.|
|RepositoryFile|Implementazione su file di testo: Salvataggio.txt|
|StatoPartita (Record) |Permette di riprendere i dati salvati durante un salvataggio. |

## Controller
|Classe|Responsabilità|
|---|---|
|ControllerPrincipale|Collega la view al model: la view non ha mai accesso a 'Eroe' o 'Inventario'. Permette di avere testi e valori da mostrare e inoltra le azioni dell'utente.|

## View
|Classe|Responsabilità|
|---|---|
|FinestraPrincipale|Interfaccia JavaFX: Schermata iniziale, di gioco (eroe,  inventario e mostri come carte, scontro con barre della vita e registro), di vittoria e di sconfitta. Lo stile è in 'Stile.css'. Non costruisce oggetti del model, ma riceve i dati da  mostrare dal Controller. |

## Avvio

| Classe | Responsabilità |
|---|---|
| `Main` | Punto di ingresso: lancia l'applicazione JavaFX. |


## Test

| Classe | Cosa verifica |
|---|---|
| `EroeTest` | Limiti della vita, validazione, attacco permanente e colpo speciale. |
| `InventarioTest` | Capienza massima, rimozione, lista non modificabile. |
| `CombattimentoTest` | Ordine dei colpi, vittoria e sconfitta. |