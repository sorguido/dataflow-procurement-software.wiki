# 09 – Lavoro multiutente

## Come funziona la condivisione del database

DataFlow supporta il lavoro multiutente aggregando i database dei buyer presenti nella stessa posizione condivisa. Ogni utente mantiene la propria cartella `DataFlow_nomeutente`, con il proprio database, e l'applicazione legge i dati degli altri utenti in sola lettura quando serve una vista di insieme.

**Non è necessario un server applicativo.** Ogni utente ha la propria installazione di DataFlow sul proprio computer; tutti puntano alla stessa cartella di rete usata come radice comune.

---

## Configurare la cartella condivisa

### Passo 1 – Preparare la cartella sul server

Su un percorso di rete accessibile a tutti gli utenti (es. `\\server\DataFlow\`), DataFlow usa una struttura di questo tipo:

```
\\server\DataFlow\
├── DataFlow_mario.rossi\
│   ├── Database\
│   │   └── dataflow_db_mario.rossi.db
│   └── Attachments\
└── DataFlow_luisa.bianchi\
    ├── Database\
    │   └── dataflow_db_luisa.bianchi.db
    └── Attachments\
```

Se esiste già una cartella DataFlow di un utente, copiarla nella radice condivisa mantenendo la struttura `DataFlow_nomeutente\Database\dataflow_db_nomeutente.db`.

### Passo 2 – Configurare ogni workstation

Su ogni computer:

1. Aprire DataFlow.
2. Andare in **⚙️ Impostazioni**.
3. Fare clic su **📁 Cambia Posizione DataFlow...** e selezionare la cartella di rete radice (es. `\\server\DataFlow\`).
4. Riavviare DataFlow.

### Passo 3 – Verificare l'identità utente

Ogni utente deve avere un'identità unica (nome utente generato al primo avvio). DataFlow usa il nome utente per distinguere i dati di ciascun buyer. Se due utenti hanno lo stesso nome (es. due "Marco Rossi"), potrebbero avere nomi utente identici; in tal caso è necessario che uno dei due venga rinominato prima della condivisione (operazione che richiede assistenza tecnica).

---

## Come DataFlow gestisce il database condiviso

- Il database usa la modalità **WAL (Write-Ahead Log)** di SQLite, che consente **più lettori simultanei** e **un solo scrittore alla volta**.
- Le scritture hanno un timeout di **10 secondi**: se il database è occupato da un'altra scrittura, DataFlow attende fino a 10 secondi prima di segnalare un errore.
- Le operazioni di lettura (visualizzazione, ricerca) usano l'accesso **sola lettura** per non interferire mai con le scritture in corso.

In condizioni normali, con 5–10 utenti, non si verificano conflitti visibili.

---

## Visibilità dei dati

Ogni utente vede **tutti i dati di tutti gli utenti**, ma con le seguenti restrizioni:

| Dato | Proprietario | Altro utente |
|------|-------------|--------------|
| RdO | Apre e modifica liberamente | Apre in sola lettura |
| Evento VSM (Saving/CA) | Modifica e cancella | Solo lettura |
| Fornitore Derisking | Modifica e cancella | Solo lettura |

La **modalità sola lettura** viene segnalata da:
- Banner rosso in fondo alla finestra RdO: *"⚠️ MODALITÀ SOLA LETTURA: Stai visualizzando una RdO di un altro utente."*
- Tutti i campi e pulsanti di modifica disabilitati.
- Solo apertura e download degli allegati rimangono attivi.

---

## Filtro per utente

Nella barra dei filtri avanzati, il campo **Utente** permette di filtrare per vedere solo le RdO di uno specifico buyer o di tutti contemporaneamente.

- Selezionare il proprio nome per vedere solo le proprie RdO (ricerca solo nel database locale).
- Selezionare **"(Tutti gli Utenti)"** per vedere le RdO di tutti i buyer (ricerca aggregata sui database nelle cartelle `DataFlow_nomeutente/Database/` presenti nella stessa radice condivisa).
- Selezionare il nome di un collega per vedere solo le sue RdO.

---

## Database multipli nella stessa cartella

DataFlow supporta la condivisione tramite **database separati per utente** nelle rispettive cartelle `DataFlow_nomeutente/Database/`. In questo caso, la funzione di **ricerca aggregata** legge i database presenti nelle cartelle utente standard e li presenta come una vista unica (in sola lettura per i dati degli altri).

Questa modalità si attiva automaticamente quando ogni utente punta alla stessa cartella di rete radice. Database copiati in posizioni diverse dalla struttura standard non vengono considerati nella vista aggregata.

---

## Backup e database condiviso

Quando il database è condiviso su rete, il backup automatico giornaliero deve essere configurato **su una sola workstation** (es. il computer del responsabile acquisti o un server). Configurarlo su più workstation crea backup ridondanti, il che è accettabile ma non necessario.

Prima di eseguire un backup manuale di un database condiviso, verificare che nessun altro utente stia compiendo operazioni di scrittura.

---

## Comportamento in caso di rete non disponibile

Se la cartella di rete non è raggiungibile all'avvio, DataFlow non trova il database e mostra un errore all'apertura. In questo caso:

1. Verificare la connessione di rete.
2. Assicurarsi di avere i permessi di lettura/scrittura sulla cartella condivisa.
3. Se necessario, lavorare temporaneamente con una copia locale del database e riallinearla manualmente in seguito.

DataFlow non gestisce in automatico i conflitti di merge tra due database che hanno evoluto indipendentemente.

---
[← Pagina precedente](IT-08-Impostazioni-e-manutenzione) | [Pagina successiva →](IT-10-Problemi-comuni-e-soluzioni)
