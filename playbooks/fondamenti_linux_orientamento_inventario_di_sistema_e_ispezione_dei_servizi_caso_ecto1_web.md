# 🐧 Fondamenti Linux: Orientamento, Inventario di Sistema e Ispezione dei Servizi (Caso `ECTO1-WEB`)

* **Dominio:** Linux Fundamentals, System Administration, Incident Triage & Host Enumeration
* **Target di Riferimento:** Macchina `ECTO1-WEB` (Ubuntu 24.04.4 LTS)
* **Scopo:** Guida pratica e teorica ai comandi essenziali della shell Linux utilizzati per orientarsi nel file system, identificare l'utenza e l'host, verificare lo stato di salute delle risorse (*RAM*, *disco*, *uptime*) e ispezionare servizi web e script Bash durante un'attività di inventario o triage iniziale.

---

## 1. Orientamento nel File System e Identificazione (`pwd`, `ls`, `whoami`, `hostname`)

Quando si accede a un sistema Linux sconosciuto o dimenticato (tramite console locale o connessione SSH), il primo passo operativo consiste nel determinare la propria posizione nel file system, l'identità dell'utente corrente e il nome dell'host sulla rete.

| Comando | Significato / Funzione | Flag Utili | Output Rilevato su `ECTO1-WEB` |
| :--- | :--- | :--- | :--- |
| **`pwd`** | *Print Working Directory*: mostra il percorso assoluto della directory corrente. | Nessuno | `/home/mcskidy` |
| **`ls`** | *List*: elenca i file e le cartelle contenuti nella directory corrente. | `-l` (dettagli: permessi, dimensione, data)<br>`-a` (mostra anche file nascosti `.`) | `notes.txt` |
| **`whoami`** | Stampa il nome dell'utente con cui si è attualmente autenticati. | Nessuno | `mcskidy` |
| **`hostname`** | Mostra il nome assegnato alla macchina sulla rete (visibile anche nel prompt `[user@host dir]$`). | `-I` (mostra gli indirizzi IP) | `ECTO1-WEB` |

### Esempio Pratico dalla Sessione

```bash
mcskidy@ECTO1-WEB:~$ pwd
/home/mcskidy

mcskidy@ECTO1-WEB:~$ ls
notes.txt

mcskidy@ECTO1-WEB:~$ whoami
mcskidy

mcskidy@ECTO1-WEB:~$ hostname
ECTO1-WEB
```

---

## 2. Tempo di Attività e Lettura dei File (`uptime`, `cat`)

Una volta confermata l'identità della macchina, è utile verificare da quanto tempo il sistema è attivo senza riavvii ed esaminare eventuali note o file di configurazione presenti nella home directory.

### Analisi dei Comandi

* **`uptime`:** Indica da quanto tempo il sistema è in esecuzione dall'ultimo avvio (*boot*), il numero di utenti connessi e il carico medio (*load average*). L'aggiunta del flag **`-p`** (*pretty*) formatta la durata in linguaggio leggibile.
* **`cat` (*Concatenate*):** Stampa l'intero contenuto di un file direttamente nel terminale. Ideale per file brevi; per file lunghi si preferiscono paginatori come `less`.

### Evidenze Raccolte su `ECTO1-WEB`

```bash
mcskidy@ECTO1-WEB:~$ uptime -p
up 397 days, 16 hours, 51 minutes
```

La macchina risulta accesa ininterrottamente da **oltre un anno (397 giorni)**. Leggendo il file `notes.txt` tramite `cat`:

```bash
mcskidy@ECTO1-WEB:~$ cat notes.txt
2025-11-02 23:07
starting development
TODO: think of a name
[...]
2025-11-15 01:17
it does something, not sure what
answers are all over the place
named it ECTO1 in the end, it sounds nice
TODO: polish the interface
[...]
2025-11-30 11:56
leaving everything running before the holidays
hope nothing breaks
TODO: add guardrails
```

> **Riscontro Investigativo:** Il diario di sviluppo conferma che `ECTO1` è un vecchio progetto lasciato in esecuzione prima delle festività senza aver mai implementato i *guardrail* previsti.

---

## 3. Controllo dello Stato di Salute del Sistema (*Health Check*)

Per valutare le condizioni operative dell'host (sistema operativo, memoria disponibile, spazio su disco e demoni attivi), si utilizzano quattro comandi diagnostici standard:

| Comando | Scopo Diagnostico | Flag Chiave | Risultati Rilevati su `ECTO1-WEB` |
| :--- | :--- | :--- | :--- |
| **`lsb_release -a`** | Mostra i dettagli della distribuzione Linux installata (ID, versione, codename). | `-a` (*all*: tutte le informazioni disponibili) | **Ubuntu 24.04.4 LTS** (Codename: `noble`) |
| **`free -h`** | Visualizza l'utilizzo della memoria RAM e dello Swap. | `-h` (*human-readable*: converte i byte in `MiB` / `GiB`) | RAM totale: `435Mi` (usata: `282Mi`, disponibile: `153Mi`); Swap: `0B` |
| **`df -h`** | *Disk Free*: mostra lo spazio occupato e disponibile sui file system montati. | `-h` (*human-readable*) | Partizione `/` (`/dev/root`): **`88%` occupato** (`17G` su `20G`, solo `2.5G` liberi — probabile assenza di *log rotation*) |
| **`systemctl status`** | Mostra lo stato generale dei servizi gestiti da `systemd` o di un servizio specifico (`systemctl status <servizio>`). | `<nome_servizio>` (es. `apache2`); premere **`q`** per uscire dalla vista scorrevole | Stato sistema: `degraded` (`1` unit fallita); **`apache2.service`** attivo e in esecuzione da 376 giorni |

---

## 4. Navigazione nelle Directory Web, Script Bash e Pipe (`cd`, `.sh`, `|`)

Individuato il web server **Apache2** attivo in background, l'indagine si sposta nella directory predefinita dei contenuti web (`/var/www/`) per esaminare i file serviti dall'applicazione.

```
┌────────────────────────────────────────────────────────────────────────┐
│           FLUSSO DI ISPEZIONE DELL'APPLICAZIONE WEB (/var/www)         │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [ cd /var/www/ecto1 ] ──► Individua: call-ecto1.sh, index.html,       │
│                            quotes.txt                                  │
│         │                                                              │
│         ▼                                                              │
│  [ cat call-ecto1.sh | less ] ──► Legge lo script Bash pagina per      │
│                                   pagina (usando la pipe '|')          │
│         │                                                              │
│         ▼                                                              │
│  [ Analisi Codice ] ──► Script CGI/CLI basato su keyword matching      │
│                         con segreti hardcoded al suo interno!          │
└────────────────────────────────────────────────────────────────────────┘
```

### Concetti Chiave Utilizzati

1. **Cambio di Directory (`cd` - *Change Directory*):**
   Consente di spostarsi all'interno dell'albero delle directory (es. `cd /var/www/` e successivamente `cd ecto1`).
2. **Script Bash (`.sh`):**
   File di testo contenenti una sequenza di comandi eseguibili dalla shell (identificati dall'estensione `.sh`, dal permesso di esecuzione `+x` e spesso evidenziati in verde nel terminale). Nell'ispezione emerge `call-ecto1.sh`, uno script duale CLI/CGI.
3. **Il Carattere Pipe (`|`):**
   Collega due o più comandi in cascata, inviando l'output standard (`stdout`) del primo comando come input standard (`stdin`) del secondo:
   ```bash
   mcskidy@ECTO1-WEB:/var/www/ecto1$ cat call-ecto1.sh | less
   ```
   In questo modo, l'output di `cat` viene passato a `less`, permettendo di scorrere il codice con le frecce direzionali e uscire premendo `q`.

> **Scoperta Finale nel Codice:** L'ispezione dello script `call-ecto1.sh` rivela che l'applicazione non utilizza un vero modello di intelligenza artificiale, bensì un semplice *pattern-matching* su parole chiave, e contiene **segreti hardcoded direttamente nello script** — una pratica insicura tipica dei prototipi lasciati incustoditi.