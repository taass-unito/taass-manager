# taass-manager

Software di supporto alla filiera di progetti ed esami del corso TAASS (UniTo).
È anche il progetto pilota per sperimentare un processo di sviluppo con AI,
replicabile e insegnabile. Lingua dei documenti: italiano.

## Processo

Ogni fase produce un artefatto scritto e versionato, che è l'input della fase
successiva. Al confine fra due fasi decide una persona: proponi, non procedere
da solo alla fase dopo. Le skill che supportano ogni fase sono descritte in
`docs/processo/README.md`.

1. Requisiti → `docs/requisiti.md`
2. DDD strategico: sottodomini, bounded context, context map → `docs/context-map.md`, ADR di sistema in `docs/adr/`
3. Linguaggio del bounded context → `services/<bc>/GLOSSARY.md`
4. DDD tattico: aggregati, invarianti, eventi di dominio → `services/<bc>/docs/`
5. Contratto pubblicato (OpenAPI / proto, eventi) → `services/<bc>/contract/`
6. Specifica e ticket
7. Implementazione test-first, contro il contratto
8. Review
9. Deploy → `platform/`

## Struttura

Questo repository (`taass-manager`) contiene tutto ciò che riguarda il progetto
nel suo insieme. Ogni microservizio è un repository separato dentro `services/`,
che questo repository ignora.

- `docs/`: requisiti, context map, ADR di sistema
- `docs/processo/`: descrizione del processo e delle skill, registro delle osservazioni
- `.claude/skills/`: skill del processo (di progetto; quelle stabili potranno essere promosse a plugin)
- `platform/`: deploy, template CI, infrastruttura comune
- `services/<bc>/`: un repository per bounded context, con il proprio `CLAUDE.md`,
  `GLOSSARY.md`, `docs/adr/`, `contract/` e codice

Claude Code va aperto dalla radice di `taass-manager`: da dentro un servizio le
skill di progetto non si vedono (le skill si cercano solo fino alla radice del
repository corrente).

## Regole

- Il glossario contiene solo linguaggio del dominio, niente dettagli implementativi.
- ADR solo per decisioni difficili da rovesciare, sorprendenti senza contesto,
  frutto di un vero trade-off. Numerazione `0001-titolo.md`.
- I confini fra bounded context non si spostano senza decisione esplicita: se un
  termine sembra avere due significati, segnalalo come problema di confine.
- Il contratto pubblicato è una traduzione del modello interno: non esporre gli
  aggregati così come sono.
- Un servizio che ne consuma un altro legge solo il contratto pubblicato, non il codice.

## Agent skills

### Issue tracker

GitHub Issues: quelle di sistema in `taass-unito/taass-manager`, quelle di un solo bounded context nel repository del servizio. Vedi `docs/agents/issue-tracker.md`.

### Triage labels

Le cinque etichette predefinite. Vedi `docs/agents/triage-labels.md`.

### Domain docs

Multi-context: la mappa è `docs/context-map.md`, un `GLOSSARY.md` per servizio. Vedi `docs/agents/domain.md`.
