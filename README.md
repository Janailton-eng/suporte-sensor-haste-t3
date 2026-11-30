# T3 — Suporte para fixação de sensor em haste de campo

Este é o meu desafio da trilha T3 (Modelagem 3D e fabricação digital). A ideia é simples: prender um sensor ultrassônico HC-SR04 numa haste de campo sem depender de braçadeira improvisada ou fita. Como cada lugar usa uma haste diferente, deixei o diâmetro como parâmetro. É só informar o valor e o script gera o STL certo (já deixei prontos os de 12, 16, 20, 25 e 32 mm).

![Vistas do modelo no Tinkercad](vistas_tinkercad.png)

## Sobre o uso de IA

Usei o Claude (Anthropic) neste desafio, e quero deixar claro onde:

- **Fixação:** a solução de prender na haste com um anel com fenda, apertado por parafuso M4 e porca embutida, veio de sugestão da IA.
- **Proteção:** a aba removível contra chuva e sol, com rampa a 45°, também veio de sugestão da IA.
- **Modelo e arquivos:** a IA também escreveu o script paramétrico em Python, gerou os STLs e as imagens de prévia e fez o primeiro rascunho das justificativas de impressão (orientação, material e preenchimento).
- **Tinkercad:** usei o Tinkercad para visualizar e esboçar o modelo, e as imagens das vistas acima vêm dele.

A peça ainda não foi impressa, então o que está aqui foi conferido só no computador.

## O que tem neste repositório

- `suporte_sensor_param.py`: o arquivo-fonte, que gera o STL a partir do diâmetro da haste.
- `suporte_haste_12mm.stl`, `16mm`, `20mm`, `25mm` e `32mm`: os suportes já gerados.
- `aba_protecao.stl`: a aba extra, impressa separada.
- `vistas_tinkercad.png`, `preview_montagem.png` e `preview_haste_20mm.png`: imagens da peça.

Para gerar outro diâmetro, por exemplo 18 mm:

```
pip install trimesh manifold3d numpy shapely mapbox-earcut
python3 suporte_sensor_param.py --haste 18
```

## Como a peça funciona

Um anel com uma fenda abraça a haste. A fenda fecha quando se aperta o parafuso, e a porca fica presa num encaixe hexagonal para não girar. O furo do anel tem 0,2 mm de folga em relação ao diâmetro da haste, só para ela entrar sem forçar.

Do anel sai um braço em U até a bandeja do sensor. Deixei uns 14 mm livres atrás da placa para os pinos e os fios. O HC-SR04 entra por cima: os dois transdutores (Ø16 mm) deslizam em ranhuras em U e a placa fica entre a parede da frente e duas nervuras traseiras.

A aba encaixa sobre a parede frontal depois que o sensor está montado e também ajuda a segurar a placa. Como tem rampa a 45°, imprime sem suporte e fica acima do cone do ultrassom.

## Por que imprimir assim

**Orientação.** Com o eixo da haste na vertical, o anel fica "em pé" e a base do braço apoia na mesa. Desse jeito as camadas acompanham o anel, e o esforço de apertar o parafuso age no sentido em que as camadas são mais fortes, em vez de tentar descolá-las. Também dispensa suporte, porque não há trecho com inclinação maior que 45°.

**Material.** PETG, ou ASA se tiver. O PLA amolece perto de 55–60 °C e um sensor no sol do sertão passa disso fácil, além de sofrer com umidade e UV. O PETG aguenta melhor o calor e a umidade, e é flexível o bastante para o anel não trincar ao apertar.

**Preenchimento.** Uns 30 a 40%, com 4 perímetros e camada de 0,2 mm. As paredes são finas (3,2 mm no anel), então quase tudo vira perímetro, e é isso que segura o aperto do parafuso. Mais preenchimento só gastaria material e tempo.

## O que já conferi

- As malhas de todos os STLs são fechadas, sem furos ou faces soltas.
- Simulei uma placa de 45 × 20 × 1,6 mm e dois transdutores de Ø16 mm na bandeja: não há interferência com a peça.
- A aba também não interfere com a peça nem com a placa.
- O suporte para haste de 20 mm mede cerca de 58 × 50 × 25 mm.

## O que ainda falta

- Medir o meu HC-SR04 com paquímetro. Usei medidas típicas do módulo (ficam no começo do script e são fáceis de mudar), mas variam uns 0,5 mm de um módulo para outro.
- Fazer uma impressão de teste só do anel e da bandeja para ajustar as folgas à minha impressora.
- Se a haste for bem mais rígida que o esperado, aumentar `PAREDE_ANEL` no script.
