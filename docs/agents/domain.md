# Documenti di dominio

Layout multi-context.

## Prima di esplorare, leggi

- `docs/context-map.md`: la mappa dei bounded context. Fa le veci di `GLOSSARY-MAP.md`, che non va creato.
- `services/<bc>/GLOSSARY.md`: il linguaggio di ogni bounded context pertinente.
- `docs/adr/` (decisioni di sistema) e `services/<bc>/docs/adr/` (decisioni del contesto).

Se un file non esiste, procedi senza segnalarlo: viene creato nella fase del processo che lo produce.

## Usa il vocabolario del glossario

Nomina i concetti di dominio come nel `GLOSSARY.md` del loro contesto, senza sinonimi. Se un termine sembra avere due significati, segnalalo come problema di confine.

## Segnala i conflitti con gli ADR

Se una proposta contraddice un ADR, dillo esplicitamente invece di ignorarlo.
