
# Giro Pescheria – PWA (v3)

Novità richieste:
- **Nome giro con data obbligatoria** → le sessioni sono chiamate “Giro scadenze YYYY-MM-DD HH:mm” (visibile su Storico, Riepilogo, Export, nome file).
- **Pagina Assortimento** → abilita/disabilita i prodotti attivi, filtra per famiglia, cerca per nome/codice; aggiungi nuovi prodotti direttamente dal sito.
- **Prodotti pre-caricati** → elenco fornito (famiglia, codice, descrizione). UM default **kg**; puoi cambiarla a mano durante il giro.
- **Movimenti per prodotto** → storico dei movimenti del prodotto nella sessione corrente visibile sotto al form.
- **Riepilogo** → totali e per-prodotto (Normale/SAS, prima data SAS).
- **XLSX** → fogli `Inventario`, `Solo SAS`, `Riepilogo`. Condivisione e invio via EmailJS (opzionale).
- **Offline-first** → IndexedDB + Service Worker. Tutti i giri restano salvati e riapribili anche a distanza di giorni.

## Uso rapido
- **Home** → Nuovo giro / Riprendi ultimo, cerca prodotti attivi.
- **Giro** → registra NORMAL o SAS (con data), note, UM. Vedi i movimenti già salvati per quel prodotto.
- **Assortimento** → accendi/spegni cosa vuoi vedere nel giro; aggiungi articoli nuovi.
- **Storico** → lista giri (Apri / Chiudi / Riapri).
- **Export** → Excel .xlsx; Condividi; EmailJS.

## Dati prodotto
Ogni item ha: `id`, `name`, `um`, `barcode`, `tipo` (famiglia), `codice` (articolo), `active`.
