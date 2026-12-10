---
name: "3d-2-projeto-imprimivel"
description: "Etapa 2 de projeto 3D: projeta peças paramétricas para FDM (CadQuery) a partir do brief, com física, montagem, impressão na orientação real, STL/STEP, lista de peças e visualizador 3D."
---

# Projeto 3D imprimível (paramétrico, FDM)

Vale para qualquer peça: suportes, organizadores, adaptadores, caixas, gabaritos.
Impressora padrão do Bruno: **Bambu Lab P1S**, bico 0,4 mm, mesa 256 × 256 × 256 mm,
PETG/ASA para estrutura e TPU 95A (fora do AMS) para contato. O material de cada peça vem do brief (seção 2c).

## 0. Brief e nível ANTES de começar (economia de tokens)

Esta é a etapa 2 de 4: `3d-1-briefing` → **3d-2-projeto-imprimivel** → `3d-3-monta-3mf` → `3d-4-compras-e-circuito`
(só com peças compradas ou eletrônica). Leia o `brief.md` do projeto: ele traz uso (pessoal ou produto), nível,
quantidade, custo alvo, medidas, uso real x teste, o material de cada peça e a decisão de fixação (encaixes x parafusos). Sem brief
aprovado, rode `3d-1-briefing` antes. Siga a fixação do brief; se a física pedir outra, volte ao usuário com os
prós e contras antes de mudar.

| Nível | Quando | Entrega |
|---|---|---|
| **P** | peça simples, 1–3 partes, sem carga relevante | código + STL/STEP + checagens + resposta curta |
| **M** | várias peças ou carga/segurança importam | P + renders PNG + relatório (interferência, massa, análise) |
| **G** | produto modular, vai ser revisado/mostrado | M + desenho técnico SVG + página com visualizador 3D (modelo reaproveitável) |

Na dúvida, comece em P/M e ofereça subir de nível. Nunca escreva a página do zero:
use o modelo (seção 7). Não refaça o que o kit já faz.

## 1. Requisitos e medidas

- **Nunca invente medidas** de objetos do usuário. Use parâmetro com valor provisório
  marcado `[MEDIR]` e liste no fim "medidas a coletar" (o quê, por que importa, valor provisório).
- Busque na web os dados públicos do equipamento (dimensões, massa, lado das portas/botões,
  pé/kickstand). Se a descrição do usuário conflitar com as fontes (ex.: "esquerda" vista
  de trás), assuma a interpretação coerente, diga qual foi e deixe um parâmetro `espelhar`.
- Defina o sistema de coordenadas por escrito (ex.: vista frontal; X→direita, Y→trás, Z↑) e
  modele o objeto de referência (`ref_*`, material "visual") e **zonas proibidas** (portas,
  botões, tela, pé, ventilação) como sólidos para checagem automática.
- Tudo em um `parametros.py` (dataclass) + `derivar()` para grandezas derivadas.

## 1b. Customização por parâmetros (obrigatório)

O usuário precisa conseguir trocar um aparelho (celular, power bank, monitor…) e regerar tudo sozinho.

- **Todo objeto do usuário é parâmetro**, com a medida real (com capinha). O código soma as folgas, e
  o comentário diz isso. Separe as marcações `[MEDIR]` (objeto), `[PROJETO]` (posição/escolha) e `[IMPRESSÃO]` (folgas).
- **Nenhum número solto** na geometria nem na análise. Posições, furos, distâncias entre parafusos e
  alturas saem de `parametros`/`derivar()`. Exemplo de erro: a análise de carga usava a distância entre dois parafusos digitada à mão (103 mm); quando o parafuso mudou de lugar, a conta ficou errada sem aviso.
- **Um comando regera tudo**, por exemplo `python gerar.py saida`: STL, STEP, relatório e checagens. Se
  uma regra falhar, o relatório diz qual e que parâmetro ajustar.
- **Teste de faixa:** regere com o menor e o maior tamanho plausível de cada objeto (ex.: celular de
  140 a 180 mm) e confirme que as regras passam. Quando não passam, publique o limite
  (ex.: "aparelho de até 130 mm de comprimento cabe no berço; acima disso, aumente `berco_comp` e reimprima o berço").
- **Entregue um "como customizar"** curto: o bloco de parâmetros para editar, o comando, quais peças
  reimprimir quando cada parâmetro muda e os limites conhecidos.

## 2. Projeto mecânico (checklist)

- **Caminho de carga por modo de uso** (mesa, transporte, braço/parede…). Escreva quem carrega
  o peso em cada modo. A peça que só posiciona não deve carregar peso.
- **Captura positiva em todos os eixos.** Atrito nunca segura peso sozinho. Exemplo: num suporte de monitor portátil, um
  gancho raso só por baixo (3 mm) segurava na vertical, mas a borda do monitor podia girar para frente e escapar
  com um esbarrão. Prefira **berço em U com lábio frontal** sobre a moldura, ou trava. Calcule quanto
  a ponta pode girar antes de soltar.
- **TPU de contato nunca maciço sob pré-carga.** TPU 95A maciço comprimido 0,3 mm aperta centenas de N.
  Use **aletas finas a 45°** (0,8 mm) em trechos curtos e calcule a rigidez (viga em balanço):
  alvo de 15–30 N de aperto. Batentes encostam com folga 0,1 mm, sem pré-carga.
- Contato com tela só na moldura (aba ≤ moldura − 1 mm). Nada na frente da área ativa.
- Fator dinâmico 2,5 para transporte. Os limites de tensão e temperatura vêm do material da peça (tabela da seção 2c),
  nunca de um PETG fixo no código. Inserto M3 ~300 N; M4 ~400 N (conservador).
- **Estabilidade:** calcule o deslocamento do CG que os módulos causam. Massa alta e de um lado só
  tomba o objeto. Com carga em alça/braço, calcule a inclinação ao pendurar.
- **Modularidade:** use trilho rabo-de-andorinha (pescoço 10, cabeça 16, altura 6, flanco 45°,
  folga 0,30) com módulos deslizantes e trava (inserto + borboleta). Separe as peças para
  reimprimir só o que quebra.
- **Estrutura real:** nada pendurado de um lado só; apoio nos 2 lados, triangulação e peças
  compradas nas medidas de catálogo. O que gira ou balança tem retenção positiva calculada (ex.: numa roda-gigante de cestos, um anel excêntrico ligado a cada cesto por uma manivela mantém todos na mesma inclinação),
  nunca "a gravidade segura".
- **Uso real x teste:** cheque a peça na posição de uso e na posição em que o usuário vai testar (na mesa, na mão).
  Exemplo: um cesto que trabalha inclinado a 45° foi testado em pé na mesa, e o objeto dentro dele tombou para fora; a correção foi um degrau de 3 mm na borda.
- **Toda troca para baratear muda a física:** bucha impressa no lugar de rolamento aumenta o atrito e tira torque
  do motor. Recalcule o fator de segurança depois de cada troca de custo.

## 2b. Montagem, encaixe e gravidade (antes de modelar)

Exemplo de erro: num suporte de monitor com um berço removível para a bateria externa, as peças estavam certas na posição final, mas o berço não entrava
nem saía: o trilho contínuo pedia 100 mm de curso para deslizar, e a haste central do suporte deixava só 15 mm livres. Também
não foi pensado de que lado a gravidade empurra. Para cada peça removível e cada aparelho, escreva
a **história de montagem** antes de desenhar:

1. **Em que estado está o objeto-base** quando a peça entra (em pé na mesa, no braço, na mão)? Na mesa,
   não dá para entrar por baixo.
2. **Direção e curso:** por onde a peça entra, quanto ela anda e **o que há no caminho**. Alça,
   pescoço, cabos, pé e a própria mesa contam.
3. **Gravidade:** o peso deve **assentar** a peça contra um batente. Em trilho vertical, ela entra por
   cima e desce até o batente. A trava só impede de subir e **nunca carrega peso**: se a trava
   afrouxar ou for esquecida, a peça continua no lugar.
4. **Quem segura o quê durante o encaixe:** uma mão segura o aparelho e a outra aperta a trava. A
   trava fica acessível pelo lado livre e, de preferência, sem ferramenta (borboleta ou manípulo).
5. **Uso diário vs. montagem única:** o que sai sempre não depende de parafuso autoatarraxante (gasta a
   rosca), e sim de inserto com borboleta. Parafuso de estrutura não pode ficar escondido sob um
   módulo que precisa ser tirado antes.
6. **Folga para dedos e cabos:** ~20 mm para pegar a peça, e o conector plugado (reto ou 90°) não bate.
7. **Desmontagem:** a ordem inversa precisa funcionar com tudo montado.

Se falta espaço livre para o curso de um canal contínuo, use o padrão **"encaixa e desce"**: dentes de
14 mm com janelas de 18 mm. A peça encosta pelas janelas e desce só 14,5 mm. Módulos que penduram
levam **tampa em cima** de cada lábio. Peças que recebem o aparelho (placa VESA, parede) levam
**piso embaixo**. Um único padrão de barra serve para os dois tipos e para módulos futuros. Funções prontas
no `cad_util`: `segmentos`, `zonas_encaixe`, `corte_encaixe` e `janelas_barra`.

## 2c. Material: limites no código e escolha do usuário

Cada peça tem `material` nos parâmetros (padrão do brief), e a análise lê os limites de uma tabela `MATERIAIS`
no código. Valores conservadores para cálculo, tirados das fichas técnicas da Bambu Lab; com outra marca, confira a
ficha dela (TDS) e ajuste:

| Material | HDT 0,45 MPa | Uso contínuo até | Limite no plano das camadas | Entre camadas e carga contínua | Cuidados na P1S |
|---|---|---|---|---|---|
| PLA | 57 °C | 45 °C | 20 MPa | 6 MPa (flui sob carga) | tampa aberta ou levantada; fácil |
| PETG | 69 °C | 60 °C | 20 MPa | 10 MPa | filamento seco; fios em ponte longa |
| ASA | 100 °C | 90 °C | 20 MPa | 9 MPa | câmara fechada, ambiente ventilado, chanfro e brim em peça acima de 150 mm |
| PETG-CF | 74 °C | 64 °C | 30 MPa | 11 MPa | bico de aço endurecido, nunca bico 0,2; o P1S costuma vir de fábrica com bico de aço inox |
| TPU 95A | — | — | não é estrutura | — | bobina externa, seco, até ~3,5 mm³/s |

- **Uso contínuo = HDT − 10 °C.** A análise compara, peça por peça, a temperatura local estimada (perto de LED ou
  motor, carro ao sol: 70 °C ou mais) com esse limite.
- Pode haver materiais diferentes no mesmo projeto: ASA perto da fonte de calor, PETG no resto e TPU no contato.
- **Quando o usuário escolhe um material diferente do recomendado, o modelo é feito nesse material.** Não recuse,
  não troque por conta própria e não reabra a discussão. Adapte o projeto para o material escolhido e diga o que mudou:
  paredes mais grossas ou mais paredes, nervuras, barreira de ar ou escudo entre a peça e a fonte de calor, ventilação,
  menos carga ou ciclo mais curto no calor, chanfro e brim contra empeno, encaixe com mais folga.
- Se mesmo adaptado alguma regra falhar, entregue o modelo assim mesmo: no relatório a regra aparece como
  **"RISCO ACEITO PELO USUÁRIO"**, com o que deve acontecer (ex.: "a peça amolece perto de 55 °C") e a menor mudança que
  resolveria.

## 3. Regras de impressão FDM (P1S)

- Escolha a orientação de cada peça junto com a geometria. A tensão principal deve ficar no plano
  das camadas, a face da mesa plana, com chanfro (não filete) nas bordas da mesa.
- Balanço até 45°; pontes até ~20 mm são ok.
- **Rabo-de-andorinha MACHO saindo de parede vertical deixa uma ilha flutuante:** precisa de
  suporte. Soluções: barra-trilho separada impressa deitada (rabo para cima) e parafusada; ou
  perfil extrudado na vertical (peça impressa de lado). Canal **fêmea** aberto para a mesa ou
  numa peça impressa de lado imprime bem.
- Ressalto em parede vertical: a face que fica para baixo na impressão precisa de 45°.
- Abas e lábios de berço em cunha a 45°.
- **Orientação de impressão é decisão de projeto, no código:** cada peça impressa tem sua rotação até a mesa
  definida e justificada. Nunca "a face de maior área vai na mesa" automático. Exemplo de erro: o script pôs na mesa a face de maior área de um cesto aberto,
  e a borda do lado oposto ficou como uma ponte de 16 cm no ar, que desfiou.
- Na orientação escolhida: nenhuma face plana virada para baixo fora da mesa com mais de 2 mm de balanço e nenhuma
  ponte acima de 20 mm. Degrau ou ressalto em parede vertical leva **rampa de 45° por baixo**: um degrau com 3 mm de
  face plana no ar desfiou.
- Insertos M3: furo Ø4,0 × 6,5. M4: Ø5,6 × 8,3. Passante M3: Ø3,4. Rebaixo de cabeça M3: Ø6,2–6,5.
- TPU: 100% de preenchimento, bobina externa, ~3,5 mm³/s, aletas ≥ 2 linhas.
- Filete maior que o raio de um canto convexo do perfil gera malha aberta: deixe o raio do canto ≥ filete.

## 4. CadQuery: armadilhas

- Plano `"XZ"` tem normal −Y: extrude e translade (`extr()` do kit já faz isso). `"YZ"` extruda +X.
- Arredonde no perfil 2D (`extr(..., raios)`). Filetes 3D vão em `tentar()` com fallback.
- Arredondamento em planta: `intersect` com um prisma de cantos arredondados (é robusto).
- Use `from __future__ import annotations` se tipar com a dataclass.
- Malha para web: `tessellate(0,12, 0,25)`. STL: tolerância 0,02.

## 5. Verificação obrigatória (antes de entregar)

1. `verificar()`: zero interferência com zonas e peça × peça (encaixe por pressão de TPU é o único
   permitido), contato com a referência só do TPU, cabe na mesa, massa estimada.
2. STL com **malha fechada** (trimesh `is_watertight`).
3. `imprimibilidade.py`: nenhuma ilha. "VER" só pode ser ponte conhecida, e você explica.
4. Regras geométricas do projeto como asserções (ex.: "garra termina antes da zona do pé").
5. Análise conceitual em tabela: caso, item, material, valor, limite, FS e status. Inclui a temperatura de cada peça
   contra o uso contínuo do material dela.
6. **Caminho de montagem (varredura)**, como regra no relatório: mova cada peça removível pelo
   trajeto de entrada e saída (fim do curso e recuo) e cheque a colisão com tudo que já está montado.
   Teste também o assentamento: puxar 3 mm colide (prende), subir o curso e recuar não colide
   (solta) e passar 1 mm do batente colide (o batente apoia).
7. **Teste de faixa dos parâmetros** (seção 1b): o tamanho mínimo e o máximo de cada aparelho passam.
8. Regenere tudo a partir do código limpo numa pasta nova (teste de reprodutibilidade).
9. Olhe os renders. Não confie só nos números.
10. **Imprimibilidade na orientação final de cada peça** (trimesh): área de faces com normal z < −0,71 fora da
    mesa, por altura, e pontes. Qualquer balanço acima de 2 mm ou ponte acima de 20 mm: mude a geometria antes
    de recorrer a suporte.
11. **Lista de peças gerada do modelo** (`bom.json`): parafusos, porcas, porcas-T e peças compradas saem das peças e
    notas do código, nunca escritos à mão. Exemplo de erro: a lista escrita à mão pedia porca-T M4, enquanto o modelo usava M5.

## 6. Ambiente

```bash
pip install --break-system-packages cadquery trimesh shapely cairosvg playwright
python -m playwright install --with-deps chromium     # só para testar a página
npm install three@0.160.0                              # só se precisar recriar js/
```

- VTK offscreen funciona via EGL. **Não ligue FXAA** (a imagem sai preta). Multisample ok.
- Desenho técnico: HLR do OpenCascade (`desenhos_kit.hlr`) + `Folha` com `cota()`. Use vírgula decimal
  (`br()`). Confira o PNG (cairosvg) para ver sobreposição de textos.

## 7. Página com visualizador 3D (nível G): REAPROVEITE o modelo

Artefato-modelo: **"Modelo de página — projeto 3D"**, slug `9b35cf83-e28e-47c3-972e-1be0c939f560`.
Contém `index.html` genérico, `js/` (three.js 0.160 embutido), `kit/*.py.txt` e `exemplo/*.py.txt`
(um projeto completo de exemplo: suporte de monitor portátil com berços modulares para bateria e acessórios). O `cad_util` já traz o trilho "encaixa e desce".

1. Baixe o kit: `read_file(slug, paths=["index.html","kit/cad_util.py.txt","kit/pecas_kit.py.txt",
   "kit/imprimibilidade.py.txt", ...])` (vem salvo em arquivo; copie para `.py`). Leia o `exemplo/`
   só se precisar de referência.
2. Gere os dados com `pecas_kit.exportar()`: `modelo_gltf.json` e `modelo.json` (peças, explosão,
   `modos` = {modo: [variantes]}).
3. Escreva só o `projeto.json`:
   `titulo, lead, kpis[{v,t,destaque}], modos[{id,rotulo,vista}], modo_inicial, prefixo_ref, rotulo_ref,
   img_estatica, dist, nota_modelo, secoes[{id,titulo,menu,fundo,blocos[]}], fontes[{t,url}]`.
   Blocos: `{p}`, `{lista}`, `{passos,inicio}`, `{nota}`, `{cards:[{t,p|lista}]}`,
   `{tabela:{cab,num,linhas}}`, `{img,alt}`, `{folha,alt}`, `{galeria:[{src,t}]}`, `{codigo}`,
   `{pecas:true}` (a tabela de peças é gerada do modelo). Texto aceita `**negrito**`, `` `código` `` e `[link](url)`.
4. Publique um artefato NOVO com `publish_files`: o `index.html` salvo localmente, mais os dados e as
   imagens. Os `js/*` podem vir com `copy_file` do modelo, até 6 por chamada.
5. Teste localmente com Playwright **com CSP restrita**: `connect-src 'self'` e nada de CDN.

Armadilhas já resolvidas no modelo, para não repetir:
- `.glb` não é servido: use glTF em JSON.
- CDN pode ser bloqueado: three.js vai embutido.
- `fetch` de `data:` é bloqueado: o JS monta um GLB em memória.
- Cor do glTF é linear: converta de sRGB.
- CAD Z↑ vira three.js Y↑ como `(x, z, -y)`.

## 8. Resposta final ao usuário

Curta. Diga o que foi entregue (arquivos, página), 2–4 decisões de projeto que importam, os riscos reais
(estabilidade, folgas, medidas provisórias), **como colocar e tirar cada peça** (direção, curso e trava),
**como customizar** (parâmetros, comando e o que reimprimir) e o próximo passo: medir os itens `[MEDIR]` e
imprimir primeiro a peça de teste de folga, gerada pela `3d-3-monta-3mf` (3MF, não STL solto). Sem repetir o
conteúdo da página. Se houver eletrônica ou peças compradas, ofereça a `3d-4-compras-e-circuito`.