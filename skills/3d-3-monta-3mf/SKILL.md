---
name: "3d-3-monta-3mf"
description: "Etapa 3 de projeto 3D: quando o usuário aprova o modelo ou pede uma peça de teste, orienta cada peça sem balanços, monta as mesas da P1S e entrega o 3MF com configurações."
---

# Monta 3MF para imprimir (etapa 3 de 4)

Sequência: `3d-1-briefing` → `3d-2-projeto-imprimivel` → **3d-3-monta-3mf** → `3d-4-compras-e-circuito`.
Use quando o usuário aprovar a versão final do modelo ou pedir para imprimir um pedaço de teste. Antes da
aprovação, só a peça de teste. Entrega 3MF; STL solto só se o usuário pedir.

## 1. O que imprimir

- Liste as peças impressas do modelo (tipo "imp"), a quantidade de cada (peças iguais repetem), o material e a cor.
- **Teste primeiro:** o menor pedaço que testa a medida crítica (o encaixe do objeto do usuário, furos de bucha
  e de eixo, folgas). Ex.: num aparelho com 8 cestos iguais, imprima 1 cesto, 2 buchas e uma plaquinha com os furos antes dos outros 7.

## 2. Orientação de cada peça

Use a orientação definida no código do modelo. Se não houver, decida agora e explique:
- a carga principal no plano das camadas;
- a maior face **plana e inteira** na mesa (uma face cheia de janelas também serve);
- nenhuma face plana virada para baixo fora da mesa com mais de 2 mm de balanço;
- nenhuma ponte acima de 20 mm;
- furo horizontal até uns 8 mm sem suporte.

Nunca escolha só por "maior área na mesa". Exemplo de erro: um cesto aberto deitado pela face de maior área ficou com a borda do lado oposto como
uma ponte de 16 cm no ar, que desfiou.

Cheque cada peça já rotacionada:

```python
import trimesh, numpy as np
m = trimesh.load("peca.stl")                     # já orientada, com z mínimo = 0
n, a, c = m.face_normals, m.area_faces, m.triangles_center
mesa = (c[:, 2] < 0.05) & (n[:, 2] < -0.99)
balanco = (n[:, 2] < -0.71) & ~mesa              # mais de 45° virado para baixo, fora da mesa
for z in sorted(set(np.round(c[balanco, 2]))):
    j = balanco & (np.round(c[:, 2]) == z)
    print(z, round(a[j].sum()), "mm²", c[j, 0].min(), c[j, 0].max(), c[j, 1].min(), c[j, 1].max())
```

Com balanço acima de 2 mm, a correção vem antes do suporte: volte ao modelo e troque a face plana por rampa
de 45°, chanfro ou furo em gota. Se o suporte for inevitável, diga onde ele fica e por quê.

## 3. Montar as mesas

- Mesa da P1S: 256 × 256 mm. Deixe 5 mm de margem na borda e pelo menos 5 mm entre as peças.
- Separe as mesas por material e por cor. Peça de ASA vai em mesa própria, com a câmara fechada. Na mesma mesa, coloque peças de altura parecida.
- Dê nome a cada objeto com a peça e o número (`gondola_3`, `bucha_1`).
- Um arquivo por mesa (`mesa1_estrutura.3mf`), porque a importação coloca tudo numa mesa só.

```python
# pip install --break-system-packages trimesh networkx lxml
sc = trimesh.Scene()
T = np.eye(4); T[:3, 3] = [x, y, 0]              # posição na mesa (mm)
sc.add_geometry(malha, node_name="gondola_1", geom_name="gondola_1", transform=T)
sc.export("mesa1.3mf")
```

- Reabra cada arquivo e confira: malhas fechadas, tudo dentro da mesa e nomes certos.

## 4. Configurações

O 3MF leva só a geometria e os nomes. Configuração por peça dentro do arquivo só depois de testada no Bambu
Studio. Entregue uma tabela:

| Peça | Material | Camada | Paredes | Preenchimento | Suporte | Orientação | Massa |
|---|---|---|---|---|---|---|---|

Padrões do projeto: o material de cada peça vem do brief (PETG se não houver), camada 0,2, paredes conforme a espessura desenhada (2,4 mm = 6 paredes),
preenchimento de 15% (100% em cantoneira e peça de carga), sem suporte. O tempo exato vem do Bambu Studio.

## 5. Entrega

- Salve em `impressao/` ou `teste_<nome>/` dentro da pasta do projeto. Cada nova versão ganha nome novo
  (`gondola_v3_...`) e nada é sobrescrito sem aviso.
- Anexe os 3MF. Diga em poucas linhas o que imprimir primeiro, as configurações e **o que conferir na peça
  impressa** (encaixe, folga, se a peça fica em pé na posição de teste), e peça uma foto.
- Quando a foto mostrar um defeito, diga se é do modelo, da orientação ou da calibração antes de propor a
  correção. Fio solto embaixo de uma face plana é do modelo, não da calibração.

**Ao terminar:** diga em uma linha o próximo passo. Se a peça impressa mostrar defeito do modelo, é voltar à
`/3d-2-projeto-imprimivel` para corrigir e depois gerar o 3MF de novo aqui. Se o projeto tiver peças compradas ou
eletrônica e a `/3d-4-compras-e-circuito` ainda não rodou, ofereça-a.