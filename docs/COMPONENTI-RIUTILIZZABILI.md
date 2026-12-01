# Inventario dei componenti riutilizzabili — Template 1 — gioco di classe

Analisi 2026-12-01 del ramo main (istantanea di origine del ramo della PR). Richiesta del docente: inventario di riuso trasversale. Solo documentazione, nessuna modifica a runtime, deploy o dati.

Prima modularizzazione di Mappa del Feudo. I file sono separati ma condividono globali e ordine di caricamento: non è ancora una libreria disaccoppiata. È una fonte più comoda del monolite per identificare funzioni originali.

## Legenda

P = portabile dopo verifica; E = estrarre/adattare; D = riferimento progettuale o dati; X = non riutilizzare l'implementazione. A = prioritario, B = utile, C = solo se necessario. I riferimenti sono ai sorgenti presenti o, quando dichiarato, alla documentazione; non equivalgono a test eseguiti.

## Componenti

| ID | Sorgente | API/elementi | Funzione | Applicazione | Valutazione e vincoli |
|---|---|---|---|---|---|
| T01 | [motore.js](../motore.js) | newState, beginTurn, ORDERS | Stato, due ordini, catalogo dinamico | Gestionali territoriali | E/A: dipende da config, contenuti e indicatori feudali; preferire turns.js di Laika se compatibile |
| T02 | [motore.js](../motore.js) | tick, applyD, checkCrisis, doChoice | Consumi, resa, crisi recuperabili, decisioni | Simulazione con pressione endogena | E/A: mutazioni dirette, saturazione, regole storiche hardcoded |
| T03 | [motore.js](../motore.js) | feudoScore, ending, nextEv, advice | Punteggio, profili finali, avviso e consigli | Obiettivi, segnali anticipatori | D/A: pesi e condizioni da ribilanciare |
| T04 | [contenuti.js](../contenuti.js) | TURNS, LABEL, CH, EVENTS | Capitoli, quiz e funzioni evento | Schema di contenuti storici | D/A: eventi ancora funzioni con dipendenze da motore, non dati JSON |
| T05 | [interfaccia.js](../interfaccia.js) | vEvent, vResult, vMap, vTick, confirmOrder | Evento → ordini → evoluzione, preview e HUD | Ritmo di gestione e UX | E/A: globali, DOM, mappa e dati; isolare azione e renderer |
| T06 | [mappa.js](../mappa.js) | walker, stepEnt, playAnim, drawTargets, update | Movimento canvas, arrivi/partenze, hotspot, danni | Mappa viva e feedback | E/B: dipende da comune e regole Feudo; usare motore motion Laika ove possibile |
| T07 | [prologo.js](../prologo.js) | pFig, pTree, pStripes, pWheel, pS1…pS8 | Primitivi SVG, prologo animato | Onboarding e asset medievali | E/B: verifica epoca, licenza, reduced motion; bottega come destinazione |
| T08 | [i18n.js](../i18n.js) | AR, PAT, tr, MISS | Dizionario e pattern, lista frasi mancanti | Localizzazione parametrica e audit | E/A: globali; passare a chiavi stabili e lingua persistente |
| T09 | [comune.js](../comune.js) | save, load, wipe, POS, st, ui | Stato globale e mappa, persistenza browser | Adattatore applicativo | E/B: namespace e replay validato; non ereditare globali |
| T10 | [stile.css](../stile.css) | Layout, HUD e pannelli | Tema red/ink, responsività e componenti visivi | Brand coerente fra giochi | P/B con adattamento: separare token, verificare accessibilità |
| T11 | [config.js](../config.js) | Configurazione progetto | Chiavi, password e servizi remoti | Requisiti di configurazione | X: non copiare credenziali/endpoint; hash client non autenticazione |
| T12 | [motore.js](../motore.js) | fnv, makeToken, parseToken | Token risultati e controllo non crittografico | Solo requisito di trasporto risultati | X: usare autorizzazione server e minimizzazione dati; non fidarsi di score client |

## Adozione

Riferimenti: [Mappa del Feudo](https://github.com/halmob01/sito-feudo), [Laika](https://github.com/halmob01/laika). Non fare un'altra copia del template per costruire un gioco più semplice; se il kit moderno non soddisfa il ciclo originale, documentare la lacuna ed estenderlo con test.

## Limiti e manutenzione

Analisi statica di sorgenti e documentazione selezionati; non eseguiti test, browser, partite, verifiche di licenza, sicurezza o servizi remoti. Prima di importare fissare commit, licenze, dipendenze, schema, API e test; preferire moduli canonici condivisi a fork divergenti. Registrare adattamenti ed evidenze nel progetto ricevente. Aggiornare questo inventario quando cambiano le componenti.
