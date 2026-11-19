# Persistenza

## Cosa viene salvato

All'interno del gioco è possibile salvare una partita in un file di testo, `Salvataggio.txt`, nella cartella da cui si avvia il gioco. Il file contiene: 

- Lo stato dell'eroe (nome, punti vita massimi, punti vita attuali e danno dell'attacco); 
- Gli oggetti presenti nell'inventario; 
- La capienza dell'inventario. 

Alcuni dati che non vengono salvati: 
- Lo scontro in corso; 
- Il bonus del colpo speciale; 
- Elenco dei mostri (presente all'interno del codice). 

## Formato del file 

Ogni riga descrive un elemento, con i campi separati da `;`. La prima parola indica il tipo di riga.

```
EROE;Samu;100;17;10
CAPIENZA;5
POZIONE;Pozione piccola;20
ARMA;Spada di ferro;5
POZIONETOTALE;Elisir completo;0
ARMAMONOUSO;Spada di diamante;30
```
| Riga | Campi |
|---|---|
| `EROE` | nome; punti vita massimi; punti vita attuali; attacco |
| `CAPIENZA` | capienza dell'inventario |
| `POZIONE` | nome; punti vita ripristinati |
| `ARMA` | nome; bonus di attacco |
| `POZIONETOTALE` | nome; 0 |
| `ARMAMONOUSO` | nome; danno fisso |

Poiché `;` è il separatore, il nome dell'eroe non può contenerlo: il controllo è fatto alla creazione della partita.

## Organizzazione del codice

La persistenza è isolata nel package 'persistenza' e nascosta dietro un'interfaccia:
- `RepositoryPartita`: Definisce le due operazioni, 'salva(eroe, inventario)' e 'carica()', senza dire in che formato.
- `RepositoryFile`: implementazione che scrive e legge il file di testo.
- `StatoPartita`: record che trasporta eroe e inventario ricostruiti dal caricamento.

Il controller dipende solo dall'interfaccia `RepositoryPartita`, quindi il resto del gioco non sa dove né come i dati vengono salvati.

## Salvataggio indipendente dai tipi di oggetto

Ogni oggetto dichiara da solo il proprio tipo e valore (`getTipo()` e `getValore()` dell'interfaccia `Oggetto`). Per questo `RepositoryFile.salva` scrive tutti gli oggetti con la stessa riga di codice, senza conoscere le classi concrete.

## Gestione degli errori

- Se il file non esiste o è illeggibile, `carica()`, lancia `IOException` e la schermata iniziale trasmette un messaggio al giocatore. 
- Una riga sconosciuta o un salvataggio privo di eroe o inventario vengono rifiutati. 
- Non è possibile salvare una partita quando l'eroe è stato sconfitto. 

## Cambiare il sistema di salvataggio 

Per usare un altro supporto (database JSON, cloud....) bisognerebbe scrivere una nuova classe che implementa `RepositoryPartita` e passarla al controller al posto di `RepositoryFile`. Le classi Model, Controller e View non necessitano di modifiche.

## Limite in evidenza 

Il salvataggio è indipendente dai tipi di oggetto, ma il caricamento no: `RepositoryFile.carica` ha uno `switch` sui tipi, quindi un nuovo tipo richiede di aggiungere un `case`.












