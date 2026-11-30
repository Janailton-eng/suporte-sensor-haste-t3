# T3 — Suporte para fixação de sensor em haste de campo

Este é o meu desafio da trilha T3 (Modelagem 3D e fabricação digital): um suporte para prender um sensor ultrassônico HC-SR04 numa haste de campo. Como cada lugar usa uma haste diferente, o diâmetro é um parâmetro do modelo, então dá para gerar a peça certa para 12, 16, 20, 25 ou 32 mm (ou qualquer outro valor) sem redesenhar nada.

**Uso de IA:** usei o Claude (Anthropic) como apoio na modelagem e para escrever o script que gera os STLs e as imagens. A peça ainda não foi impressa, então tudo o que está aqui foi conferido só no computador.

## O que tem aqui

- `suporte_sensor_param.py`: o arquivo-fonte. Gera o STL a partir do diâmetro da haste.
- `suporte_haste_12mm.stl`, `16mm`, `20mm`, `25mm` e `32mm`: suportes já gerados.
- `aba_protecao.stl`: uma aba extra, impressa separada, que protege o sensor de chuva e sol.
- `preview_montagem.png` e `preview_haste_20mm.png`: imagens da peça.

Para gerar outro diâmetro, por exemplo 18 mm:

```
pip install trimesh manifold3d numpy shapely mapbox-earcut
python3 suporte_sensor_param.py --haste 18
```

## Como a peça funciona

Um anel com uma fenda abraça a haste. A fenda fecha quando se aperta um parafuso M4 com porca, e a porca fica presa num encaixe hexagonal para não girar. O furo do anel tem 0,2 mm de folga em relação ao diâmetro da haste, só para ela entrar sem forçar.

Do anel sai um braço em formato de U que leva até a bandeja do sensor. Deixei cerca de 14 mm livres atrás da placa para sobrar espaço para os pinos e os fios. O HC-SR04 entra por cima: os dois transdutores (Ø16 mm) deslizam em ranhuras em U e a placa fica entre a parede da frente e duas nervuras traseiras.

A aba de proteção encaixa sobre a parede frontal depois que o sensor está montado e também ajuda a segurar a placa no lugar. Ela tem uma rampa a 45°, então imprime sem suporte e fica acima do cone do ultrassom.

## Por que imprimir assim

**Orientação.** Imprimo com o eixo da haste na vertical, ou seja, o anel "em pé" e a base do braço apoiada na mesa. Assim as camadas acompanham o anel, e o esforço de apertar o parafuso puxa as camadas no sentido em que elas são mais fortes, em vez de tentar descolá-las. Também não precisa de suporte, porque não há nenhum trecho com inclinação maior que 45°.

**Material.** PETG, ou ASA se estiver disponível. O PLA amolece em torno de 55–60 °C e um sensor no sol do sertão passa disso fácil, além de sofrer com umidade e UV. O PETG aguenta melhor o calor e a umidade e tem flexibilidade suficiente para o anel não trincar ao apertar.

**Preenchimento.** Uns 30 a 40%, com 4 perímetros e camada de 0,2 mm. As paredes são finas (3,2 mm no anel), então quase tudo acaba virando perímetro, e é isso que segura o aperto do parafuso. Mais preenchimento só gastaria material e tempo sem deixar a peça mais resistente.

## O que verifiquei

- As malhas de todos os STLs são fechadas (sem furos ou faces soltas).
- Simulei uma placa de 45 × 20 × 1,6 mm e dois transdutores de Ø16 mm dentro da bandeja: não há interferência com a peça.
- A aba também não interfere com a peça nem com a placa.
- O suporte para haste de 20 mm mede cerca de 58 × 50 × 25 mm.

## O que ainda falta

- Medir o meu HC-SR04 com paquímetro. Usei medidas típicas do módulo (que ficam no começo do script e são fáceis de mudar), mas elas variam uns 0,5 mm de um módulo para outro.
- Fazer uma impressão de teste só do anel e da bandeja para ajustar as folgas à minha impressora.
- Se a haste for bem mais rígida que o esperado, aumentar `PAREDE_ANEL` no script.
