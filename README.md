🏁 Clash GP

Gioco manageriale di corse automobilistiche: guidi una scuderia contro il computer per tutta la stagione, potenzi l'auto e i piloti, scegli le strategie e porti a casa il titolo.

Scritto in Python con pygame e portato nel browser con pygbag: si gioca da iPhone, Android, Windows e Mac senza installare nulla.

▶️ Gioca

https://agaflip88.github.io/clash-GP/

Il primo avvio richiede qualche secondo, perché il browser scarica il motore del gioco.
Su iPhone: apri il link in Safari, poi Condividi → Aggiungi alla schermata Home. Il gioco si apre a schermo intero come un'app.
Si gioca in orizzontale.
🏎️ Cosa c'è nel gioco

In pista

Campionato di 10 Gran Premi con 6 scuderie e 12 piloti. Il calendario cambia ogni stagione, scelto tra 20 circuiti.
Qualifica in tre sessioni (Q1, Q2, Q3), con traffico e gomme da gestire.
Gara con mescole, usura delle gomme, batteria ERS, modi di guida (Risparmio, Neutro, Attacco) e ordini di scuderia.
Meteo variabile, Safety Car, Virtual Safety Car, bandiere e penalità.
DRS nelle zone di rettilineo, se sei entro 1 secondo da chi ti precede.
Pit stop come minigioco: tocca al momento giusto per una sosta perfetta, oppure lascia fare alla squadra.
Vista dall'alto della pista e telecamere 2.5D.

Ai box

Garage: potenzia velocità, curve, power unit, qualifica, pit stop, affidabilità e piloti. C'è un budget cap uguale per tutti.
Power unit: motore, turbo e batteria si consumano. Puoi tenerli in magazzino e rimontarli; dal 4° pezzo nuovo prendi penalità in griglia.
Quartier generale: edifici da migliorare e capi reparto da assumere.
Mercato piloti e ingegneri, sponsor con obiettivi e bonus.
Conferenze stampa dopo ogni GP: le risposte cambiano morale, sponsor e rivalità.
Terzo pilota e campionato Formula Giovani.
Livrea e numeri: colori, motivo, logo dello sponsor e numero di gara di ogni pilota.
💾 Salvataggio

La partita si salva da sola nel browser del dispositivo.

Nel box, il pulsante SALVATAGGIO permette di:

Esportare la partita in un file salvataggio.json, utile come copia di sicurezza o per cambiare dispositivo;
Importare un salvataggio. Attenzione: sostituisce la partita in corso.

Se cancelli i dati del browser perdi la partita, quindi esporta ogni tanto.

🖥️ Giocare con Python (Windows, Mac, Linux)

Serve Python 3 con pygame:

pip install pygame
python main.py
Su PC si apre la versione con la grafica per schermo grande.
Per avere i pulsanti grandi da telefono usa python main.py --telefono.
Su Android funziona anche con l'app Pydroid 3.

I dati di partenza delle scuderie (nomi, colori, statistiche) sono in squadre.json e si possono modificare.

ℹ️ Note

Progetto personale, fatto per divertimento. Scuderie, piloti, sponsor e circuiti sono inventati. Il gioco non è collegato ad alcun campionato, scuderia o videogioco reale.
