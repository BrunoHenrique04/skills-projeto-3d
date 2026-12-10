# Skills de projeto 3D imprimível

Quatro skills do Claude que levam uma ideia até a peça impressa, uma etapa por vez. Cada etapa termina com a sua
aprovação antes da próxima.

| Ordem | Skill | Quando usar | O que entrega |
|---|---|---|---|
| 1 | `3d-1-briefing` | antes de qualquer modelagem | perguntas (uso pessoal ou produto, medidas, uso real, material, encaixes x parafusos, nível) e um `brief.md` |
| 2 | `3d-2-projeto-imprimivel` | com o brief aprovado | modelo paramétrico em CadQuery, checagens de física, montagem e impressão, STEP/STL e lista de peças |
| 3 | `3d-3-monta-3mf` | quando aprovar o modelo ou quiser uma peça de teste | 3MF com as peças já orientadas nas mesas da impressora e a tabela de configurações |
| 4 | `3d-4-compras-e-circuito` | se o projeto tiver peças compradas ou eletrônica | lista de compras por etapa de teste e verificação do circuito com roteiro de bancada |

As skills assumem uma **Bambu Lab P1S** (mesa 256 × 256 mm). O material é recomendado no briefing (PLA, PETG, ASA,
PETG-CF ou TPU), mas quem decide é o usuário, e o modelo se adapta à escolha dele. Para outra impressora, troque as medidas da
mesa nas skills 2 e 3.

## Como instalar

**No claude.ai:** envie os 4 arquivos da pasta `zips/` em Configurações > Capabilities > Skills e ative as 4. Se
mudar alguma skill, gere o .zip de novo compactando a pasta dela inteira.

**No Claude Code:** copie as pastas de `skills/` para `~/.claude/skills/`.

## Como usar

Comece pedindo algo como: *"Quero projetar um suporte de parede para meu controle de videogame. Use a
3d-1-briefing."* Depois de aprovar o brief, peça a etapa 2, e assim por diante.

## Observação sobre a página 3D (nível G)

A seção 7 da `3d-2-projeto-imprimivel` reaproveita um artefato-modelo de página 3D que está na conta do autor. Quem
não tiver acesso a esse artefato pode pular a página 3D ou pedir ao Claude para montar uma com three.js embutido.
