# Processo di sviluppo con AI

Documentazione per le persone: quale skill si usa in ogni fase, come si avvia,
cosa produce. Le istruzioni per Claude stanno nei `SKILL.md` in `.claude/skills/`
(o nei plugin installati).

| Fase | Skill | Origine | Avvio | Produce |
| --- | --- | --- | --- | --- |
| 1-2. Requisiti e DDD strategico | grill-with-docs (grilling + domain-modeling) | plugin mattpocock-skills | `/grill-with-docs` | glossario, ADR |
| 6. Specifica e ticket | to-spec, to-tickets | plugin mattpocock-skills | `/to-spec`, `/to-tickets` | spec, ticket |
| 7. Implementazione | implement, tdd | plugin mattpocock-skills | `/implement` | codice e test |
| 8. Review | code-review | plugin mattpocock-skills | automatico o a richiesta | report di review |

Skill da scrivere: DDD strategico, linguaggio del BC, modello tattico, contratto,
release/deploy, `/nuovo-servizio`.
