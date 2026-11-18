# ⚔️ Funzionalità

## Schermata iniziale
Il giocatore inserisce il nome del proprio eroe e avvia una **nuova partita**, oppure **carica** l'ultima partita salvata. Il nome non può essere vuoto né contenere il carattere `;`.

## Eroe 

L'eroe ha un nome, un valore di attacco e punti vita (attuali e massimi). I punti vita non possono scendere sotto `0` e superare il massimo, il quale è stato impostato a `100`. 

## Inventario 

L'eroe dispone di un inventario con capienza massima di 5 oggetti. Ogni oggetto è mostrato come una carta con icona, nome, descrizione e bottone **Usa**. Gli oggetti disponibili sono: 

| Oggetto | Effetto |
| ---  | --- |
|Spada di ferro | Aumenta in modo permanente l'attacco di 5 unità |
|Pozione piccola | Ripristina 20 punti vita|
|Spada di diamante | Il prossimo attacco infligge 30 danni fissi (monouso) |
|Elisir completo | Ripristina tutti i punti vita dell'eroe|

Ogni oggetto che viene usato verrà tolto dall'inventario. 

## Combattimento 
Il giocatore sceglie il mostro che vorrà affrontare, tra le carte disponibili (Orco o Goblin), ciascuna con le proprie caratteristiche (vita e attacco). Lo scontro si svolge a turni : ad ogni pressione del pulsante **Attacca** l'eroe colpisce; se il mostro è ancora vivo, risponde altrimenti si decreta la vittoria del giocatore. Il registro dello scontro mostra i danni inflitti e subiti, e due barre indicano la vita dell'eroe e del mostro. 

Durante lo scontro, e tra uno scontro e l'altro, l'eroe può usare i potenziamenti che ha nell'inventario. 

## Vittoria e Sconfitta 
In base all'esito della partita si hanno due diversi finali, con due diverse schermate: 
- Se il mostro viene sconfitto compare una schermata di **Vittoria**, da cui si continua l'avventura. 
- Se l'eroe muore compare una schermata di **Sconfitta**, da cui si torna al menu. 

## Salvataggio e caricamento 
La partita (eroe e inventario) si salva con il pulsante **Salva** e si carica dalla schermata iniziale. Non è possibile salvare con l'eroe morto. Lo scontro e il bonus del colpo speciale non vengono salvati. 


