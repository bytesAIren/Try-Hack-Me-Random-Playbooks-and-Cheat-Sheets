# Cheatsheet: Array, Liste Concatenate e Tabelle Hash

Guida pratica di riferimento per la scelta delle strutture dati fondamentali nella gestione di elenchi, code, ricerca e memorizzazione, basata sui concetti di *Grokking Algorithms* (Capitoli 1–5) e sull'implementazione reale in Python (`list`, `collections.deque`, `dict`/`set`).

---

## 1. Confronto Rapido delle Prestazioni (Big O)

| Operazione | Array (non ordinato) | Array (ordinato) | Lista Concatenata (*Linked List*) | Tabella Hash (Caso Medio) | Tabella Hash (Caso Peggiore*) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Lettura per indice** (`arr[i]`) | $O(1)$ | $O(1)$ | $O(n)$ (Accesso sequenziale) | *N/A* (non indicizzato) | *N/A* |
| **Ricerca per valore / chiave** | $O(n)$ | $O(\log n)$ | $O(n)$ | **$O(1)$** | $O(n)$ |
| **Inserimento in testa / coda** | $O(n)$ testa / $O(1)$ coda | $O(n)$ | **$O(1)$** (con puntatori testa/coda) | **$O(1)$** | $O(n)$ |
| **Inserimento / Cancellazione in mezzo** | $O(n)$ | $O(n)$ | **$O(1)$** (se già sul nodo) / $O(n)$ (per arrivarci) | **$O(1)$** | $O(n)$ |
| **Ordinamento / Iterazione ordinata** | Nativo (ordine inserimento) | Nativo (ordinato) | Nativo (ordine inserimento) | Non garantito / $O(n \log n)$ | Non garantito |

*\*Il caso peggiore $O(n)$ nelle tabelle hash si verifica solo in presenza di pessime funzioni hash o fattore di carico troppo elevato che generano continue collisioni.*

---

## 2. Array (in Python: `list`)

Un array è una sequenza **contigua** di celle di memoria, ciascuna identificata da un **indice numerico** ($0, 1, 2, \dots$).

### Pro
* **Accesso casuale istantaneo ($O(1)$):** Conoscendo l'indice, il computer calcola l'indirizzo di memoria esatto con una singola operazione matematica.
* **Efficienza di memoria (Locality of Reference):** I dati sono salvati uno accanto all'altro nella RAM senza sovraccarico strutturale (niente puntatori extra). La CPU li legge molto velocemente grazie alla cache hardware L1/L2.
* **Supporta la Ricerca Binaria ($O(\log n)$):** Se tenuto ordinato, consente ricerche rapidissime senza consumare memoria aggiuntiva.

### Contro
* **Ricerca lenta per valore ($O(n)$):** Se non conosci l'indice e l'array non è ordinato, devi scorrere tutti gli elementi uno per uno.
* **Inserimenti e cancellazioni costosi ($O(n)$):** Inserire o eliminare un elemento all'inizio o al centro costringe a far slittare in memoria tutti gli elementi successivi.
* **Ridimensionamento:** Quando l'array riempie lo spazio contiguo allocato in RAM, il sistema deve allocare un nuovo blocco più grande e copiare tutti gli elementi.

### Casi d'uso ideali
1. **Elenchi ordinati o cronologici:** Log di eventi in sequenza temporale, classifiche, serie temporali.
2. **Accesso diretto tramite posizione:** Elaborazione di pixel in un'immagine, buffer audio/video.
3. **Dataset statici da interrogare spesso:** Dati che cambiano raramente su cui eseguire ricerche binarie in $O(\log n)$.
4. **Vincoli stretti di memoria RAM:** Sistemi embedded o grandi volumi di dati numerici puri (es. array NumPy).

---

## 3. Liste Concatenate / Linked Lists (in Python: `collections.deque`)

Una lista concatenata è una catena di **nodi sparsi in memoria**: ogni nodo contiene il dato vero e proprio più un **puntatore** (indirizzo di memoria) al nodo successivo (e, nelle *doubly linked lists*, anche al nodo precedente).

### Pro
* **Inserimenti e cancellazioni in $O(1)$:** Per aggiungere o rimuovere un nodo agli estremi (testa/coda) o in un punto già raggiunto, basta aggiornare i puntatori dei nodi adiacenti senza spostare alcun dato in memoria.
* **Nessun blocco contiguo richiesto:** I nodi possono risiedere in qualsiasi area libera della RAM, evitando problemi di frammentazione o riallocazioni massive dell'intera struttura.
* **Dimensione puramente dinamica:** Cresce e si riduce un nodo alla volta senza sprecare celle pre-allocate.

### Contro
* **Nessun accesso casuale ($O(n)$):** Per leggere il 50° elemento devi partire dal primo nodo e seguire 50 puntatori uno dopo l'altro.
* **Niente Ricerca Binaria:** Anche se i dati sono ordinati, non puoi saltare direttamente a metà lista in $O(1)$, quindi la ricerca resta sempre $O(n)$.
* **Overhead di memoria e minore cache locality:** Ogni elemento richiede spazio extra per memorizzare i puntatori e, essendo i nodi sparsi nella RAM, la CPU sfrutta meno efficacemente la propria cache interna.

### Casi d'uso ideali
1. **Code (FIFO — *First In, First Out*):** Gestione di richieste in arrivo su un server, code di stampa, buffer di messaggi.
2. **Pile (LIFO — *Last In, First Out*) e navigazione:** Cronologia *Avanti / Indietro* di un browser, funzionalità *Annulla / Ripeti* (Undo/Redo) negli editor.
3. **Playlist e flussi continui:** Scorrimento sequenziale di brani o task dove si aggiungono/rimuovono elementi in testa o in coda continuamente.
4. **Struttura interna delle Tabelle Hash:** Usate per gestire le collisioni (*chaining*) quando due chiavi producono lo stesso indice hash.

---

## 4. Tabelle Hash (in Python: `dict` e `set`)

Una tabella hash abbina una **funzione hash** a un array sottostante per mappare direttamente una **chiave** (es. una stringa) a un **valore** (es. un prezzo o un record).

### Pro
* **Ricerca, inserimento e cancellazione in $O(1)$:** La velocità media non degrada al crescere dei dati (10 record o 10 miliardi di record richiedono lo stesso tempo medio).
* **Chiavi semantiche (espressive):** Puoi cercare direttamente tramite username, URL, indirizzo IP, codice fiscale o nome prodotto anziché usare indici numerici.
* **Prevenzione automatica dei duplicati:** Verificare se un elemento esiste già prima di inserirlo costa $O(1)$ (fondamentale nei `set` Python).

### Contro
* **Maggiore consumo di memoria (Overhead):** Per evitare collisioni, una tabella hash deve mantenere circa il **30% di celle vuote** (fattore di carico $< 0.7$). Inoltre memorizza sia le chiavi che gli hash, occupando più RAM di un array.
* **Nessun ordinamento intrinseco:** Gli elementi sono distribuiti in memoria secondo il risultato della funzione hash, non secondo criteri logici o alfabetici (ordinarli richiede $O(n \log n)$).
* **Costo della funzione hash e collisioni:** Ogni operazione richiede il calcolo dell'hash; al superamento del fattore di carico critico avviene il *resizing* (ricalcolo di tutti gli hash).

### Casi d'uso ideali
1. **Lookup / Rubriche / Indici:** Associare identificativi univoci a dati (`user_id -> profilo`, `dominio -> indirizzo IP` nei DNS, `prodotto -> prezzo`).
2. **Caching (es. Redis, Memcached, cache web):** Salvare il risultato di calcoli pesanti o pagine web usando l'URL o l'ID utente come chiave per restituirli istantaneamente in $O(1)$.
3. **Deduplicazione e controllo appartenenza:** Verificare in tempo reale se un utente ha già votato, se un URL è già stato visitato da un web crawler, o filtrare IP malevoli in una blacklist.
4. **Conteggio frequenze e aggregazioni:** Contare le occorrenze di parole in un testo o codici di errore nei log di sistema.

---

## 5. Matrice Decisionale: Quale scegliere?

| Esigenza principale | Struttura consigliata | Perché |
| :--- | :---: | :--- |
| Devi cercare continuamente elementi tramite nome, ID o chiave | **Tabella Hash** | Ricerca in $O(1)$ contro $O(n)$ o $O(\log n)$. |
| Devi accedere rapidamente a elementi tramite posizione (`arr[i]`) | **Array** | Accesso diretto tramite indice in $O(1)$ (la lista concatenata impiega $O(n)$). |
| Devi aggiungere e rimuovere elementi di continuo in testa e in coda (es. una coda di lavori) | **Lista Concatenata** | Inserimento/rimozione agli estremi in $O(1)$ senza slittamenti in memoria. |
| Devi mantenere un elenco ordinato o fare ricerche per intervallo (*"valori tra 10 e 50"*) | **Array ordinato** | Supporta ricerca binaria $O(\log n)$ e scansione contigua di intervalli. |
| Hai pochissima RAM disponibile e milioni di elementi semplici | **Array** | Zero spazio sprecato per puntatori, celle vuote o chiavi hash. |
| Devi eliminare i duplicati da una lista enorme | **Tabella Hash (`set`)** | Controllo esistenza e inserimento in $O(1)$ per ciascun elemento ($O(n)$ totale). |

---

## 6. Esempi Pratici in Python

```python
from collections import deque

# 1. ARRAY (list): ottimo per accesso tramite indice, lento a inserire in testa
array_log = ["evento_1", "evento_2", "evento_3"]
primo = array_log[0]           # O(1) - istantaneo
array_log.insert(0, "evento_0")  # O(n) - deve spostare a destra tutti gli elementi

# 2. LISTA CONCATENATA DOPPIA (deque): ottima per code FIFO e operazioni agli estremi
coda_task = deque(["task_1", "task_2", "task_3"])
coda_task.append("task_4")     # O(1) - aggiunge in coda
coda_task.appendleft("task_0") # O(1) - aggiunge in testa senza spostare nulla
prossimo = coda_task.popleft() # O(1) - rimuove e restituisce il primo elemento

# 3. TABELLA HASH (set / dict): ottima per ricerche di appartenenza e lookup
blacklist_ip = {"192.168.1.10", "10.0.0.5", "203.0.113.42"}
if "203.0.113.42" in blacklist_ip:  # O(1) - calcola l'hash e controlla 1 sola cella
    print("IP bloccato")
```
