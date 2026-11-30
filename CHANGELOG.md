# Note di Versione - QRZCB Mobile

## Versione 3.7.1 (Build 46) - Novembre 2026

### Novità e Miglioramenti
* **Allineamento Payload JSON Live & Curva Bezier PSK per Service Pack 58 (v1.4.35)**:
  - Allineamento completo del parser dei layer mappa FT8 (`/wp-json/fsp47/v1/layer/ft8_da_retevash` e `ft8_cb_26995_27404_da_pskreporter`) con l'array `spots` restituito dal server.
  - Allineamento del parser della Plancia Feed (`/wp-json/fsp58/v1/feed-dashboard`) con formattazione oraria locale, `[PSK]`/`[XZ]`, `TX → RX`, frequenza MHz, modo, SNR, distanza in km e highlight QSO bidirezionale (`#79ff70`).
  - Allineamento del parser del Grafico 60 Minuti (`/wp-json/fsp58/v1/feed-graph`) con l'array `series` (`{time, psk, xz}`) e curva Bezier PSK (`#b7ff00`) calcolata sui minuti con arrivi PSK attivi (`psk > 0`).
* **Mappa FT8 Multilayer Service Pack 58**:
  - **Mappa Natural Earth con Puntini (`world-land.json`)**: Sfondo oceano `#07121e`, continenti `#11283b` con pattern puntini `#2d6484` a passo 6px, bordi costieri `#285471`, griglia meridiana/parallela `#395873` e switch rapido **DAY / NIGHT**.
  - **Pin Ufficiali SP58 & Modalità `VIEW EVEN/ODD`**: Quadrato/Cerchio `10x10` bianco (`#ffffff`) per stazioni non registrate XZGroup/PSK, Quadrato/Cerchio `10x10` ciano (`#29d9d5`) con **`W`** nera bold per utenti registrati QRZCB.io, e vista **`1°` / `2°`**.
  - **Rotte Great-Circle per Fascia di Distanza** (`< 1.000 km` `#42e8cd`, `1.000–3.499 km` `#ffc36a`, `≥ 3.500 km` `#ff739d`), banner **`RECENT SPOT`**, terminatore solare **`DAYLIGHT`** e richieste API incrementali leggere (`since` / `after_psk` & `after_xz`).

---

## Versione 3.4.0 (Build 44) - Ottobre 2026

### Novità e Miglioramenti
* **Login, Google Auth (3 Scelte), Pre-Register & Registrazione**.
* **Barra Superiore, Menu Laterale, Profilo Operatore, My eQSLs, REEL, GO LIVE ! & QRZCB.IO Status**.
