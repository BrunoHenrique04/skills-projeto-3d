# TODO: melhorias nas skills de projeto 3D

Lista do que foi discutido em 09–10/12 e ficou para depois. Bruno vai analisar com calma antes de aplicar.
Regra geral dele: **skill enxuta**, sem gastar tokens à toa e **sem questionário a cada conversa**.

## Feito
- [x] Ponderação de materiais (PLA, PETG, ASA, PETG-CF, TPU): recomendação no briefing, limites por material na skill 2,
  o usuário pode escolher outro e o modelo se adapta ("RISCO ACEITO PELO USUÁRIO"). Salvo nas skills 1, 2 e 3 e no GitHub (commit 5d76bf3).

## Arquivos 3MF (skill 3)
- [ ] **3MF com várias mesas a partir de um MODELO do usuário** (resolvido na prática em 10/12, falta levar para a skill 3).
  O 3MF comum cai tudo numa mesa só. O projeto com mesas é o formato Bambu/Orca:
  `Metadata/model_settings.config` com `<plate>` (`plater_id`, `plater_name`, `model_instance` com `object_id` = id do objeto raiz,
  `instance_id` 0, `identify_id`), objetos em `3D/Objects/*.model` via `p:path`, mesa *i* na origem (col·L·1,2; −linha·P·1,2),
  colunas ≈ √n arredondado para cima.
  **Causa do erro no Orca:** sem `Metadata/project_settings.config` ele mostra "gerado por uma versão antiga, carregando apenas
  dados de geometria" e descarta as mesas (`load_from_3mf_structure` só roda com a configuração do projeto). Não inventar essa configuração.
  - **Template:** o usuário abre o slicer dele com impressora + filamento + processo, salva um projeto VAZIO e envia o .3mf
    (exemplo do Bruno: `skills/modelo_slicer/modelo_vazio_orca_P1S_PETG.3mf`, Orca 2.5.3, P1S 0.4, Generic PETG no slot 1).
    Guardar o modelo para os próximos projetos.
  - **Script:** `projeto_orca.py modelo_vazio.3mf saida.3mf config_pecas.json mesa01.3mf …` copia o projeto do usuário como está
    (configurações, miniaturas, rels), troca só a geometria, as mesas e o `filament_sequence.json`, lê o tamanho da mesa do
    `printable_area`, para com erro se uma peça sai da mesa, e aplica configuração por peça
    (`config_pecas.json`: regex do nome → chaves do slicer, ex. `wall_loops`, `sparse_infill_density`).
    Está em `conceito-uv/v7-roda/impressao_etapa1/codigo/`.
  - **Se o modelo não bastar** para configurar bem (outro bico, outro filamento, placa diferente, material que não está nos slots,
    chave de configuração que não aparece no `project_settings.config`): pedir ao usuário para salvar de novo um projeto vazio
    já com aquilo escolhido, em vez de adivinhar a configuração.
  - Sem modelo: entregar um 3MF por mesa e dizer para abrir um de cada vez.
- [ ] Perguntar uma vez qual slicer o usuário usa (Bruno: **Orca Slicer**; o irmão: a confirmar) e guardar.
- [ ] **STL pode sair do modelo na posição de montagem** (os setores da roda vieram em pé). A skill 3 diz "use a orientação do código":
  mudar para "confira cada peça; se estiver na posição de montagem, escolha a rotação sem balanço".
- [ ] Levar os scripts que funcionaram: `orient.py` (testa 6 rotações e escolhe a de menor balanço), `montar.py` (empacota as peças nas
  mesas pela silhueta real, first-fit, encaixando peças pequenas nos vãos), `projeto_bambu.py` (mesas). Estão em
  `conceito-uv/v7-roda/impressao_etapa1/codigo/`.
- [ ] Peça exatamente em 45° está no limite: avisar para secar o filamento e pôr o ventilador no máximo nos balanços.
- [ ] Descontar das quantidades o que já foi impresso no teste (ex.: 1 gôndola de teste → imprimir 7).
- [ ] Restaurar a descrição original da 3d-3 (o cartão de 10/12 encurtou por engano; o GitHub tem a certa).

## Limites de impressão por material (skills 2 e 3)
- [ ] Trocar os 45° e 20 mm fixos (valem para PETG) por tabela por material, conservadora:

| Material | Balanço máx. | Ponte máx. | Cuidado |
|---|---|---|---|
| PLA | 50° | 30 mm | ventilador alto |
| PETG | 45° | 20 mm | secar, ventilador alto nos balanços |
| PETG-CF | 45° | 15 mm | ponte cede mais |
| ASA | 40° | 10 mm | pouco ventilador, câmara fechada |
| TPU 95A | 35° | 5 mm | lento, evitar ponte |

  Valores práticos (fabricante não publica). Material ou marca nova: imprimir um teste de balanço antes da peça grande.

## Projeto (skill 2)
- [ ] Peso medido da peça impressa substitui a estimativa (ex.: parâmetro `*_massa_real`), e as contas são refeitas.
- [ ] Tirar a dependência do artefato-modelo da página 3D (só abre na conta do Bruno): levar o kit (`cad_util`, `pecas_kit`,
  `imprimibilidade`, `render_kit`, `desenhos_kit`) e a página (`index.html` + three.js) para dentro da skill, para o irmão usar.
- [ ] Tabela de impressoras (mesa) mantendo a P1S como padrão.
- [ ] **Roteiro de teste físico de carga** gerado da análise (hoje só a skill 4 tem roteiro de bancada, e só do circuito): para cada
  item da tabela de análise, um teste real com peso conhecido. Ex.: pendurar 2,5 × a carga na alça/gôndola (moedas ou saco de areia),
  girar com todas as cargas de um lado só, empurrar o topo para ver quando tomba, deixar 24 h carregado e medir se cedeu (fluência).
- [ ] Simulação (FEA) opcional nas peças críticas: hoje a análise é cálculo de viga e pressão com fator de segurança. Dá para rodar
  elementos finitos aqui (gmsh + CalculiX a partir do STEP), mas a peça impressa é mais fraca entre camadas, então a FEA é aproximada:
  serve para achar onde concentra tensão, e o teste físico continua sendo a prova.
- [ ] Alça de transporte: se o objeto for carregado, prever pega e calcular com o peso total × 2,5 (hoje só há alças internas, como a da gôndola).

## Formas artísticas (adiado)
- [ ] Fluxo híbrido: orgânico simples em código (SDF/manifold3d); escultura por malha externa (esculpida ou IA imagem→3D, ex.: Tripo,
  Hunyuan3D); encaixes sempre do CadQuery recortados na malha; saída só STL/3MF.

## Boas práticas de skills (pesquisa de 10/12, docs da Anthropic "Skill authoring best practices")
- [ ] Descrição em 3ª pessoa com o quê + quando (termos que o usuário usa), um pouco "insistente" para a skill ser chamada.
- [ ] SKILL.md curto (< 500 linhas); detalhes em `references/` (1 nível), scripts prontos em `scripts/`, modelos em `assets/`.
  Só o SKILL.md entra no contexto; o resto só quando precisa → menos tokens.
- [ ] Explicar o porquê em vez de "SEMPRE/NUNCA"; dar um padrão em vez de muitas opções.
- [ ] Ciclo validar → corrigir → repetir com scripts que dão mensagens claras.
- [ ] 3 cenários de teste por skill antes de mudar muito.
- [ ] Briefing não pode virar questionário: perguntar só o que falta, com padrão, e pular se o pedido for simples.
- [ ] Os cartões de skill só salvam o SKILL.md; scripts e referências exigem reenviar o zip.
