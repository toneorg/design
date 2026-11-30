# Como trabalhar neste repositório

Este repositório é uma referência histórica. O design atual mora em cada produto; os caminhos estão no README. Para mudar uma interface, altere o projeto correspondente, sem criar versões deste pacote. As regras abaixo valem apenas para manutenção desta referência.

- **Só `tokens/*.json` define valor.** `dist/` é gerado: nunca edite à mão. Depois de mexer em token, rode `node scripts/build.mjs` e commite `dist/` no mesmo commit.
- **Regra e valor andam juntos.** Mudou um token, atualize `DESIGN.md` e a ficha em `components/` no mesmo commit. Toda promessa de contraste do `DESIGN.md` tem teste em `tests/contrast.test.mjs`.
- **Sem dependências.** `scripts/` e `bin/` usam só o Node.
- Preserve os contratos históricos dos tokens e do tema (`tests/build.test.mjs`).
- **Antes de commitar:** `node scripts/build.mjs --check` e `node --test`.
- **Língua:** documentação em português do Brasil; identificadores em inglês.
- **O repositório é público.** Nada de estratégia de produto, dado pessoal ou segredo aqui: só o sistema visual.
- Não lance novas versões para sincronizar produtos. Conventional commits (`feat:`, `fix:`, `docs:`, `chore:`).
