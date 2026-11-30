# T3 — Suporte para fixação de sensor em haste de campo

Suporte paramétrico para o sensor ultrassônico **HC-SR04** (serve também como base para sensor de umidade com pequenas adaptações) fixado em haste de **diâmetro variável**.

> **Declaração de uso de IA (item 4.3 da Chamada):** a modelagem foi feita com auxílio do Claude (Anthropic), que escreveu o script paramétrico em Python (trimesh + manifold3d), gerou os STLs e as imagens de prévia. As verificações descritas abaixo foram feitas no computador; **a peça não foi impressa/testada fisicamente**. Substitua esta nota pela sua própria descrição do que você revisou, mediu e alterou.

## Arquivos

| Arquivo | O que é |
|---|---|
| `suporte_sensor_param.py` | **Arquivo-fonte paramétrico.** Parâmetro principal: `--haste` (diâmetro em mm) |
| `suporte_haste_12mm.stl` … `32mm.stl` | Suportes prontos para hastes de 12, 16, 20, 25 e 32 mm |
| `aba_protecao.stl` | Aba removível contra chuva/sol (extra) — igual para todos os diâmetros |
| `preview_*.png` | Imagens de prévia |

Gerar outro diâmetro: `python3 suporte_sensor_param.py --haste 18` (requer `pip install trimesh manifold3d numpy shapely mapbox-earcut`).

## Como a peça funciona

1. **Anel com fenda** abraça a haste. O furo vale `D_haste + 0,2 mm` de folga; a fenda de 2 mm fecha ao apertar um **parafuso M4 + porca** (porca embutida em alojamento hexagonal, não gira). Ao apertar, o anel se fecha ~0,6 mm no diâmetro, travando a peça. Para uma haste fora dos tamanhos prontos, é só mudar `--haste`.
2. **Braço em U** (laje inferior de 3 mm + duas barras laterais) leva à **bandeja do sensor**, deixando 14 mm livres atrás da placa para chips, pinos e fios Dupont.
3. **Bandeja do HC-SR04**: o sensor entra **por cima**; os dois transdutores (Ø16 mm, 26 mm entre centros) deslizam em ranhuras em U, e a PCB (45 × 20 × 1,6 mm) fica entre a parede frontal e duas nervuras traseiras.
4. **Aba de proteção removível** (extra): encaixa sobre a parede frontal *depois* de montar o sensor. Seus ressaltos também impedem a PCB de subir. Rampa a 45°, imprime sem suporte, e fica acima do cone do ultrassom.

## Justificativas de fabricação

**Orientação de impressão.** Eixo da haste na vertical (anel “em pé”), com a laje inferior na mesa.
- As camadas ficam paralelas ao anel, então o esforço de abertura do anel ao apertar o parafuso atua *ao longo* das camadas (a direção forte), e não entre elas (a fraca, onde ocorre delaminação).
- Todo furo e ranhura tem eixo vertical ou é pequeno: furo do parafuso (Ø4,4) é uma ponte curta; ranhuras dos transdutores são abertas em cima.
- Não precisa de suporte: não há balanços acima de ~45°. A aba imprime separada, com a placa de topo voltada para cima e rampa a 45°.

**Material.** **PETG** (ou ASA, se houver). Uso em campo expõe a peça a sol, calor e umidade: o PLA amolece perto de 55–60 °C (um sensor ao sol em Petrolina/Juazeiro passa disso) e degrada com UV/umidade. PETG tem boa resistência a umidade e flexibilidade suficiente para o anel não trincar ao apertar. ASA é melhor ainda contra UV.

**Preenchimento.** **~30–40 %**, padrão giroide ou grade, com **4 perímetros** e camada de 0,2 mm. A peça é de paredes finas (3,2 mm no anel): quase tudo vira perímetro, então o preenchimento pouco muda a resistência; os perímetros é que suportam o aperto do parafuso. Preenchimento acima de 40 % só aumenta tempo e material.

## Verificações feitas (digitais)

- Todas as malhas são **estanques (watertight)**, sem faces soltas.
- Interferência calculada entre a peça e uma PCB 45 × 20 × 1,6 mm + dois cilindros de Ø16 mm: **0 mm³**.
- Interferência da aba com a peça e com a PCB: **0 mm³**.
- Dimensões do suporte Ø20: ~58 × 50 × 25 mm.

## Pontos a conferir antes de imprimir

- Meça seu HC-SR04 com paquímetro. Os valores no topo do script (`PCB_L`, `PCB_A`, `TRANSDUTOR_D`, `TRANSDUTOR_ESP`, `FOLGA_*`) são típicos; módulos variam ~0,5 mm.
- Faça primeiro uma impressão de teste (anel + bandeja) para ajustar a folga da impressora.
- Se sua haste for muito mais rígida/grossa que o previsto, aumente `PAREDE_ANEL`.

## Como reproduzir/esboçar no Tinkercad

O Tinkercad importa STL (botão **Importar**), mas não edita o parâmetro; para reproduzir à mão (Ø da haste = D, R = D/2 + 0,1 + 3,2):

1. **Anel:** cilindro Ø(2R) × 25 mm + cilindro furo Ø(D+0,2) × 25 mm (*Hole*), agrupar.
2. **Fenda e orelhas:** duas caixas 12 × 5 × 25 mm no lado −X, com 2 mm de vão entre elas; furo horizontal Ø4,4 mm no centro de altura (12,5 mm); hexágono (*Polygon*, 6 lados, ~8,4 mm entre vértices) de 3,4 mm de profundidade como alojamento da porca.
3. **Braço:** laje 3 mm de espessura e duas barras laterais de ~6,4 mm de largura (em Y), ligando o anel à bandeja (14 mm de distância).
4. **Bandeja:** caixa 7,0 × 50,2 × 25 mm; furo de 45,4 × 2,0 mm (vão da PCB) aberto em cima; duas ranhuras em U de 16,6 mm de largura, centros a ±13 mm, abertas em cima.
5. **Aba:** placa 1,8 mm com rampa a 45° (use a forma *Wedge*/cunha).

## Créditos e referências

Dimensões do HC-SR04: valores típicos de folhas de dados do módulo. Todas as cotas do projeto estão em milímetros.
