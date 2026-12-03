# Flusso operativo della preventivazione multibrand

Il diagramma mostra come convergono la selezione da un listino PDF e la ricerca in un catalogo HTML. Le righe di entrambe le fonti confluiscono nello stesso preventivo.

```mermaid
flowchart TD
    Start["Prepara il preventivo per il cliente"]
    Start --> Pdf["Apri il listino PDF del fornitore"]
    Pdf --> Code["Clicca sul codice prodotto riconosciuto"]
    Code --> Insert["Inserisci il prodotto nel preventivo"]
    Insert --> Options["Seleziona accessori, optional e varianti disponibili"]
    Start --> Html["Apri il catalogo HTML di un altro fornitore"]
    Html --> Search["Cerca per categorie, caratteristiche tecniche e filtri"]
    Search --> Select["Seleziona e aggiungi il prodotto"]
    Options --> Quote["Unico preventivo multibrand"]
    Select --> Quote
    Quote --> Zones["Organizza i prodotti per zone"]
    Zones --> Review["Verifica quantità, prezzi, sconti e condizioni commerciali"]
    Review --> Print["Usa modello di stampa e carta intestata"]
    Print --> Output["Genera il preventivo PDF personalizzato"]
```

Per ripercorrere il flusso, consulta la [guida operativa](come-funziona.md) e l'[esempio di preventivo per due bagni](../examples/esempio-preventivo-multibrand.md).

[Torna alla presentazione del Portale Preventivi](../README.md)
