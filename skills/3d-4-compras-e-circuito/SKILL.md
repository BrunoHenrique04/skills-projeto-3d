---
name: "3d-4-compras-e-circuito"
description: "Etapa 4 de projeto 3D com peças compradas ou eletrônica: lista de compras gerada do modelo e dividida em etapas de teste, preços e verificação do circuito com roteiro de bancada."
---

# Compras e circuito (etapa 4 de 4)

Sequência: `3d-1-briefing` → `3d-2-projeto-imprimivel` → `3d-3-monta-3mf` → **3d-4-compras-e-circuito**.
Use quando o projeto tem peças compradas (parafusos, perfis, eixos, rolamentos) ou eletrônica. Leia o `brief.md`
(uso pessoal ou produto, quantidade, custo alvo) e a lista de peças do modelo. Pode rodar antes da versão final
para estimar custo, mas a lista de compra vale só para o modelo aprovado.

## 1. Lista de peças gerada do modelo

- A fonte é a lista de peças da etapa 2 (`bom.json`: peças compradas e fixadores tirados das peças e notas do
  código). Nunca escreva a lista à mão. Exemplo de erro: a lista escrita à mão pedia porca-T M4 para um perfil
  20 × 20, enquanto o modelo usava M5, o padrão desse perfil.
- Para cada fixador: tipo, medida, comprimento, quantidade e onde vai. Comprimento = o que ele aperta + porca ou
  porca-T + 1 a 2 mm de sobra.
- Uso pessoal: o que o usuário já tem em casa conta. Produto: só peças novas e padrão, com 2 ou mais vendedores
  ou estocáveis para o lote inteiro.
- Para 1 protótipo, prefira o kit ou pacote quando sai mais barato por peça e a sobra serve às próximas unidades.

## 2. Preços e lojas

- Preço muda: pesquise na web e abra cada link para confirmar o preço e o estoque. Use a moeda e as lojas do país
  do usuário, e escreva a data da pesquisa.
- Inclua frete e imposto de importação pela regra atual (pesquise; ela muda). Estimativa sem pesquisa leva a
  palavra "estimativa".
- Itens importados ou com prazo longo vêm primeiro, mesmo que só entrem numa etapa posterior.
- Produto: custo por unidade no lote e custo do protótipo, separados. Sem mão de obra, a menos que o usuário peça.

## 3. Compras por etapa de montagem e teste

Divida a compra em etapas que se testam sozinhas, para o usuário montar e testar aos poucos. Padrão:

1. **Mecânica à mão:** estrutura, eixos e fixadores. Testa folgas, giro, nivelamento e desgaste sem gastar com
   eletrônica.
2. **Movimento e controle:** motor, driver, microcontrolador, fonte, sensores e botões.
3. **Função principal:** a carga que o aparelho existe para acionar (luz, aquecedor, bomba...).

Cada etapa tem uma tabela (item, loja, preço), o objetivo e o que testar antes de seguir. Avise quando juntar
etapas numa compra só economiza frete.

## 4. Verificação do circuito (por cálculo)

Pegue a ficha técnica de cada componente na web e cite a fonte. Quando vendedores diferentes publicam valores
diferentes, use o pior caso. Escreva um script `verificar_circuito.py` com os valores no topo, que imprime OK,
ATENÇÃO ou FALHA em cada item. Confira:

- **Balanço de energia por ramo**, no pior caso que o firmware permite (tudo ligado ao mesmo tempo): a fonte até
  70% e o fusível até 75% da corrente nominal. Fusível lento, por causa do pico ao ligar.
- **Tensões:** cada placa dentro da faixa dela. Driver de corrente constante precisa de sobra: tensão de entrada
  ≥ soma das tensões dos LEDs em série + uns 1,5 V.
- **Corrente com tolerância:** driver com resistor de medição tem ±10%. Exemplo: um módulo de driver de LED com
  resistor de 0,15 Ω entrega até 733 mA, acima dos 700 mA máximos do LED; o resistor de 0,20 Ω (500 mA) resolve.
- **Calor:** dissipador de LED ou driver. Rθ ≈ 1/(h · área), com h de 5 a 10 W/m²K numa caixa fechada. Calcule a
  temperatura contínua e a subida por ciclo, e compare com o uso contínuo do material em volta (tabela de materiais da etapa 2; PETG: uns 60 °C).
  Exemplo: uma barra de alumínio de 136 × 24 × 3 mm recebendo 5,5 W de calor passaria de 100 °C ligada direto;
  a solução foi limitar o tempo ligado, pôr um sensor de temperatura e prever uma ventoinha.
- **Estado ao ligar e ao gravar o programa:** os pinos do microcontrolador ficam soltos. Toda saída perigosa (luz
  UV, aquecedor, motor) precisa de um resistor que a mantenha desligada. Exemplo: a entrada de liga/desliga de um
  driver de LED tinha pull-up interno, então o LED acendia sozinho no boot; um resistor de 4,7 kΩ para o GND
  resolveu.
- **Proteções:** contra fonte invertida (diodo Schottky ou MOSFET), fusível lento, capacitor de 100 µF na
  alimentação do driver de motor de passo (sem ele, picos queimam o driver) e todos os terras num ponto só.
- **Sinais:** sensor de saída em coletor aberto precisa de pull-up. Fio longo perto do motor leva 10 kΩ + 100 nF
  perto do microcontrolador. Botões usam pull-up interno e debounce no firmware.
- **Motor:** corrente ajustada (Vref), torque com folga de pelo menos 1,5×, temperatura, micropasso e passos por
  segundo que o microcontrolador consegue gerar.
- **Fios e conectores:** corrente e queda de tensão por bitola e comprimento. O plugue da fonte encaixa no jack
  (5,5 × 2,1 e 5,5 × 2,5 mm parecem iguais e não são).
- **Conversor ajustável:** ajuste a tensão sem nada ligado na saída, antes de conectar qualquer placa.
- **Segurança:** luz UV pede óculos de proteção no teste. Tensão de tomada só dentro de fonte externa fechada.

O que faltar na lista (capacitor, resistor, diodo, sensor) entra nas etapas de compra.

## 5. Entrega

- **Lista de compras por etapa:** um documento (Claude Doc, se houver), com resumo do total, tabelas por etapa,
  seções por loja e a data dos preços.
- **Verificação do circuito:** outro documento com:
  - resumo: o veredito e as correções antes de ligar;
  - diagrama do fluxo de energia, da fonte até cada carga, com a corrente de cada ramo;
  - tabela de verificação;
  - mapa de pinos do microcontrolador, com o resistor de cada pino e o motivo;
  - peças a acrescentar;
  - roteiro de bancada por etapa: o que fazer e o valor que o multímetro deve mostrar;
  - limites da verificação e fontes.
- Diga claramente que é uma verificação por cálculo. Ela pega erro de projeto, mas não pega solda fria, peça com
  defeito nem anúncio que entregou outra coisa: isso é o roteiro de bancada que mostra.
- Guarde o script e os documentos na pasta do projeto e anote na memória do projeto as decisões do usuário
  (resistor escolhido, corrente do motor, pinos).

**Ao terminar:** se a verificação pedir mudança física no modelo (espaço para ventoinha ou dissipador, furo para
conector, caixa maior, passagem de fio), diga em uma linha que o próximo passo é voltar à
`/3d-2-projeto-imprimivel` com a lista dessas mudanças e depois gerar o 3MF de novo pela `/3d-3-monta-3mf`.
