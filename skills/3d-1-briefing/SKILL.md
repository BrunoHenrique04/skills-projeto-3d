---
name: "3d-1-briefing"
description: "Etapa 1 de projeto 3D imprimível: perguntas antes de modelar (uso pessoal ou produto, medidas, uso real, material, encaixes x parafusos, nível) e um brief aprovado."
---

# Briefing de projeto 3D (etapa 1 de 4)

Sequência: **3d-1-briefing** → `3d-2-projeto-imprimivel` (modelagem) → `3d-3-monta-3mf` (impressão) →
`3d-4-compras-e-circuito` (só com peças compradas ou eletrônica). Cada etapa começa com a aprovação do usuário.
Esta etapa não modela nada: ela entrega um `brief.md` aprovado, que as outras skills leem.

## Como perguntar

- Faça uma rodada só, agrupada e numerada. Cada pergunta vem com uma **resposta padrão recomendada**, para o
  usuário poder responder só "ok" ou corrigir o que quiser.
- Escolha fechada com 2 a 4 opções vai num cartão de decisão, quando houver um.
- Não pergunte o que já está no pedido, na memória do projeto ou num brief anterior.
- Pedido simples de uso pessoal: no máximo 3 perguntas (uso, medidas e fixação). O resto vai no padrão.

## 1. Primeira pergunta, sempre: uso pessoal ou produto?

É só um suporte para uso próprio ou é o plano de um produto (vender, fabricar em lote)? A resposta muda quase
tudo, até o nível do projeto. Se for produto, pergunte também a quantidade (ex.: 10 a 15 unidades), se a demanda
é certa e como vai ser vendido.

| Fator | Uso pessoal (1 peça) | Produto (lote ou venda) |
|---|---|---|
| Nível | P ou M | M ou G |
| Peças compradas | o que tiver em casa, avulsas | só novas e padrão, com 2 ou mais vendedores, estocáveis para o lote |
| Custo | quase só filamento | custo por unidade no lote e do protótipo, separados, com frete; meta de custo |
| Aparência | funcional | acabamento, cor, etiqueta, parafusos escondidos |
| Montagem | uma vez, por quem desenhou | repetível e rápida, poucas ferramentas, instruções |
| Folgas | ajusta na mão | funcionam em toda impressão: peça de teste e teste de faixa |
| Segurança | bom senso | eletricidade, UV, calor, peças pequenas, fonte fechada |
| Documentação | resposta curta | página 3D, lista de peças, roteiro de teste, plano por etapas |
| Tempo de impressão | não importa | horas por unidade × lote, peças por mesa |

## 2. Demais perguntas (com padrão)

1. O que é e que problema resolve. Peça foto ou link do objeto e do lugar de uso.
2. Medidas reais do objeto do usuário (com capinha). Se variar, a faixa (menor e maior). O que faltar vira
   `[MEDIR]` com valor provisório. Nunca invente medida.
3. **Uso real x teste:** em que posição a peça trabalha e em que posição o usuário vai testar (na mesa, na mão).
   Se forem diferentes, a peça precisa funcionar nas duas. Exemplo: um cesto que trabalha inclinado a 45° foi testado
   em pé na mesa, e o objeto dentro dele tombou para fora.
4. Cargas e movimento: peso, se gira ou balança, transporte, esbarrões.
5. Quem monta, quantas vezes desmonta, se o cliente final mexe.
6. Ambiente: sol, carro, calor de LED ou motor, umidade. Decide o material (seção 3b).
7. Tem eletrônica? Se tiver, a etapa 4 entra no plano.
8. Impressora, bico e filamentos que o usuário já tem. Padrão: Bambu Lab P1S, mesa 256 mm, bico 0,4; TPU fora do AMS.
   O material é decidido na seção 3b.
9. Custo alvo e prazo.
10. Entregáveis. Padrão: 3MF para imprimir, STEP e STL guardados, página 3D só no nível G. Sem vídeo nem render
    demorado.

## 3. Fixação: encaixes x parafusos e peças compradas

Pergunte **sempre**, também no nível G. Mostre esta tabela, recomende uma opção para o caso e anote a decisão.

| | Parafusos e peças compradas (perfil, eixo, rolamento) | Só encaixes e peças impressas |
|---|---|---|
| A favor | mais rígido e resistente; desmonta muitas vezes sem gastar; folgas previsíveis; menos filamento em peça grande; conserto fácil | tudo sai da impressora; mais barato e sem esperar entrega; monta rápido, sem ferramenta; visual limpo |
| Contra | custo, frete e prazo; mais itens na lista; montagem mais lenta; cabeças aparentes; porca embutida pede furo preciso | encaixe de PETG perde força depois de muitas montagens; depende da calibração; menos rígido e deforma sob carga contínua; se quebra, reimprime a peça inteira |

**Meio-termo** (costuma ser o melhor): peças compradas só no caminho da carga e nos eixos, e encaixes no resto.

Recomendação padrão:
- Pessoal, peça pequena, pouca carga: encaixes (rabo-de-andorinha, encaixa e desce, pino impresso).
- Carga contínua, eixo, giro, estrutura acima de uns 25 cm ou desmontagem frequente: peças compradas onde passa
  a carga.
- Produto: meio-termo, com peças compradas padronizadas e fáceis de repor.
- Snap-fit de PETG aguenta poucas montagens. Para o que sai sempre, prefira trilho com trava ou 1 parafuso
  com porca embutida.

## 3b. Material: recomende, e o usuário decide

Pergunte o que decide o material, com padrão: temperatura máxima perto da peça (sol, carro, LED, motor), se fica
ao ar livre, se carrega peso o tempo todo, se precisa ser flexível ou ter pegada, se encosta em alimento ou produto
químico, a aparência desejada e quais filamentos o usuário tem. Depois recomende **um material por peça**, com o motivo
e o risco das alternativas.

| Situação | Recomendado | Por quê |
|---|---|---|
| Interno, até uns 45 °C, pouca carga, menor custo | PLA | fácil e rígido, mas amolece perto de 55 °C e deforma com carga contínua |
| Uso geral, até uns 60 °C, carga moderada | PETG | padrão; mais tenaz que PLA, solta fios se o filamento estiver úmido |
| Sol, ar livre, ou 60 a 90 °C (perto de LED, motor, dentro de carro) | ASA | aguenta calor e UV; precisa de impressora fechada e ventilação do ambiente; encolhe em peça grande |
| Peça longa que não pode fletir, até uns 64 °C | PETG-CF | mais rígido; exige bico de aço endurecido |
| Contato, amortecimento, pegada, peça que dobra | TPU 95A | flexível; não serve como estrutura; imprime devagar |

- Contato com alimento: nenhuma peça FDM é segura de verdade (sobram frestas entre as camadas). Avise e evite, ou
  limite a contato rápido e seco.
- **O usuário sempre pode ir contra a recomendação.** Diga o risco em uma frase e siga a escolha dele, sem insistir
  nem perguntar de novo. No brief, anote "escolhido pelo usuário: X (recomendado: Y, motivo)". A etapa 2 adapta o
  modelo ao material escolhido.

## 4. Nível do projeto

| Nível | Quando | Entrega |
|---|---|---|
| P | uso pessoal, 1 a 3 partes, sem carga relevante | código, 3MF, checagens, resposta curta |
| M | várias peças, ou carga e segurança importam | P + renders e relatório (interferência, massa, análise) |
| G | produto, ou vai ser revisado e mostrado | M + página 3D, lista de peças, plano por etapas |

Produto quase sempre é M ou G. Na dúvida, comece um nível abaixo e ofereça subir.

## 5. Saída: `brief.md`

Salve na pasta do projeto (em `/mnt/project-files/<projeto>/` quando existir) e anote na memória do projeto
o que for decisão do usuário. Mostre ao usuário e peça a aprovação antes da etapa 2.

```
# Brief: <nome>
Uso: pessoal | produto (quantidade, venda, demanda)
Nível: P | M | G
Objetivo:
Objetos e medidas reais (folgas somadas no código):
[MEDIR] pendentes:
Uso real: posição, cargas, movimento
Teste do usuário: em que posição vai testar
Fixação: encaixes | meio-termo | compradas (motivo)
Peças compradas permitidas:
Eletrônica: não | sim (etapa 4)
Impressora e bico:
Material por peça: X (recomendado: Y; escolha do usuário: sim | não)
Temperatura máxima perto da peça:
Custo alvo: protótipo R$ ... / unidade no lote R$ ...
Prazo:
Entregáveis:
Aprovado em:
```

**Ao terminar:** depois que o usuário aprovar o brief, diga em uma linha que o próximo passo é chamar
`/3d-2-projeto-imprimivel` (na mesma conversa ou com o `brief.md` anexado), que lê este brief.