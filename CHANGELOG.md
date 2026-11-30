# Note di Versione - QRZCB Mobile

## Versione 3.7.1 (Build 46) - Novembre 2026

### Novità e Miglioramenti
* **Nuova Mappa FT8 27 MHz Multilayer in Tempo Reale**:
  - **Cartografia Natural Earth a Puntini**: Nuovo stile console ad alto contrasto con oceani scuri, continenti puntinati, profili costieri definiti, reticolo geografico e selettore rapido modalità **DAY / NIGHT**.
  - **Pin Distintivi per Rete e Stato Operatore**:
    - Indicatore quadrato per le segnalazioni provenienti dalla rete **XZGroup Net** (o presenti su entrambi i flussi).
    - Indicatore circolare per le segnalazioni provenienti da **PSK-Reporter**.
    - Badge ciano dedicato con simbolo **`W`** per gli operatori registrati su **QRZCB.io**.
    - Modalità **`VIEW EVEN/ODD`** per visualizzare direttamente sulla mappa il ciclo di trasmissione FT8 (**`1°` / `2°`** periodo).
  - **Tracciamento Rotte Great-Circle per Fascia di Distanza**:
    - Archi geodetici curvati con colorazione automatica in base alla tratta (`< 1.000 km`, `1.000–3.499 km`, `≥ 3.500 km`) ed evidenziazione verde brillante per i QSO bidirezionali confermati.
    - Banner **`RECENT SPOT`** in tempo reale con animazione della tratta attiva e filtro crepuscolare **`DAYLIGHT`** (terminatore solare giorno/notte).
  - **Console Operativa, Plancia Live e Grafico Attività 60 Minuti**:
    - **Plancia Live Feed** con flusso continuo dei pacchetti ricevuti, filtro rapido e indicatore dei collegamenti bidirezionali.
    - **Grafico Attività Ultimi 60 Minuti** con curva morbida dell'andamento dei flussi minuto per minuto.
    - **Pannello Focus & Options** con filtri di direzione (`SEND` / `RCV` / `ALL`), conteggio rapporti, distanza massima raggiunta (`MAX LINK KM`), legenda interattiva e scheda dettaglio stazione con accesso rapido al profilo operatore.
  - **Sincronizzazione Incrementale Ultraleggera**:
    - Aggiornamento differenziale intelligente che scarica esclusivamente i nuovi spot ricevuti rispetto all'ultimo istante sincronizzato, riducendo al minimo il consumo dati e batteria.

---

## Versione 3.4.0 (Build 44) - Ottobre 2026

### Novità e Miglioramenti
* **Accesso Rapido, Google Sign-In e Registrazione Guidata**:
  - Supporto completo all'accesso tramite account Google con percorso guidato a 3 opzioni (registrazione nuovo nominativo, collegamento account esistente o richiesta nominativo DX), selettore lingua **ITA / ENG** e selezione geografica assistita.
* **Esperienza Mobile Rinnovata**:
  - **Barra di Stato Superiore**, **Profilo Operatore** in tema Dark Mode con anteprima dell'ultima eQSL inviata e ricevuta, galleria **My eQSLs** paginata, flusso verticale **REEL**, sezione attivazioni **GO LIVE !** e **QRZCB.IO Status**.
