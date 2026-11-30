# T3 — Suporte para fixação de sensor em haste de campo

Este é o meu desafio da trilha T3 (Modelagem 3D e fabricação digital). A ideia é prender um sensor ultrassônico HC-SR04 numa haste de campo sem depender de braçadeira improvisada ou fita.

Como cada lugar usa uma haste diferente, deixei o diâmetro como parâmetro: é só informar o valor e o script gera o STL certo. Já deixei prontos os de 12, 16, 20, 25 e 32 mm.

<img width="1330" height="1262" alt="02_vistas_tinkercad" src="https://github.com/user-attachments/assets/3504a808-b4b3-4f5a-abbd-772e8567cdd0" />

## Ficha rápida

| Item | Especificação |
|---|---|
| Sensor | HC-SR04 (45,7 × 18,8 mm, medido por mim) |
| Fixação | Anel com fenda + parafuso M4 e porca embutida |
| Proteção | Aba removível contra chuva e sol |
| Impressora | Creality K1C, bico de 0,4 mm |
| Material | PETG (Elegoo) |
| Camada / preenchimento | 0,20 mm / 15% giroide |
| Estimativa do fatiador | ~1 h 15 min, 6,1 m de filamento (18,5 g) |

## Sobre o uso de IA

Utilizei o Claude, da Anthropic, como ferramenta de apoio em duas decisões do projeto:

- **Fixação:** a IA sugeriu o uso de um anel com fenda, apertado por parafuso M4 e porca embutida, para prender o suporte à haste.
- **Proteção:** a IA sugeriu uma aba removível com rampa a 45°, posicionada sobre o sensor para reduzir a exposição direta à chuva e ao sol.

O croqui à mão, as medições do sensor, a modelagem, a visualização no Tinkercad, o fatiamento, a impressão e a conferência das dimensões com o paquímetro foram realizados por mim.

Para representar a montagem completa em campo, também utilizei IA generativa na criação de uma imagem ilustrativa, pois não estava em posse do sensor físico no momento de preparar a apresentação. Essa imagem não representa uma montagem real testada.

## Do croqui à impressão

### 1. Croqui e medidas do sensor

Comecei no papel: medi o módulo com paquímetro (45,7 mm × 18,8 mm), desenhei a vista frontal do sensor com os dois transdutores, a vista da bandeja com as ranhuras em U, uma isométrica e a zona de fixação na haste.

![Croqui à mão com as medidas do HC-SR04](imagens/01_croqui_e_medidas.jpg)

<img width="1133" height="1600" alt="image" src="https://github.com/user-attachments/assets/4a8a2459-691b-495e-8893-bec7262bd523" />

### 2. Conceito

A peça tem três partes:

- **Anel com fenda:** abraça a haste. A fenda fecha quando se aperta o parafuso M4, e a porca fica presa num encaixe hexagonal para não girar. O furo do anel tem 0,2 mm de folga em relação ao diâmetro da haste.
- **Braço em U:** liga o anel à bandeja, deixando cerca de 14 mm livres atrás da placa para pinos e fios.
- **Bandeja do sensor:** o HC-SR04 entra por cima, os dois transdutores (Ø16 mm) deslizam em ranhuras em U e a placa fica entre a parede da frente e duas nervuras traseiras.

Como proteção, uma aba separada encaixa sobre a parede frontal depois que o sensor está montado e também ajuda a segurar a placa. Tem rampa a 45° e fica acima do cone do ultrassom.

### 3. Representação da montagem em campo

A imagem abaixo foi criada com auxílio de inteligência artificial para ilustrar a montagem pretendida, com o sensor HC-SR04 instalado no suporte, a aba de proteção e a fixação na haste.

Como não estava em posse do sensor no momento de preparar esta apresentação, não foi possível fotografar o conjunto completo montado. A imagem é ilustrativa e não substitui a validação física dos encaixes.

<img width="1448" height="1086" alt="Sensor ultrassônico com proteção em campo" src="https://github.com/user-attachments/assets/eb149362-fa39-448c-acb6-af5fecaaf213" />

Representação ilustrativa gerada por IA do suporte com sensor HC-SR04, aba de proteção e fixação na haste
### 4. Modelagem

O modelo é paramétrico, feito em Python (`suporte_sensor_param.py`). O diâmetro da haste (`--haste`) e as medidas do sensor (`PCB_L`, `PCB_A`, `TRANSDUTOR_D`, `TRANSDUTOR_ESP` e as folgas) ficam no começo do script.

Usei o Tinkercad para visualizar e esboçar o modelo (imagem do topo).

Antes de exportar, verifiquei no computador: malhas fechadas, sem interferência entre a peça e uma placa de 45 × 20 × 1,6 mm com dois transdutores de Ø16 mm, e sem interferência da aba com a peça ou com a placa.

### 5. Exportação

Saída em STL, um arquivo por diâmetro de haste, mais o `aba_protecao.stl`, que é igual para todos.

### 6. Fatiamento

![Parâmetros e pré-visualização no fatiador](<img width="1364" height="653" alt="03_parametros_fatiador" src="https://github.com/user-attachments/assets/f54eda69-f96c-453c-b1af-ec67466428fc" />)

<img width="1364" height="653" alt="03_parametros_fatiador" src="https://github.com/user-attachments/assets/37c6434b-47cb-4f70-a234-5f90849029b9" />

## T3 — Suporte para fixação de sensor em haste de campo

| Parâmetro | Valor |
|---|---|
| Impressora | Creality K1C |
| Bico | 0,4 mm (latão) |
| Filamento | Elegoo PETG |
| Perfil | 0.20mm Standard @Creality K1C |
| Densidade de preenchimento | 15% |
| Padrão de preenchimento | Giroide (direção 45°) |
| Sobreposição preenchimento sólido/parede | 25% |
| Aderência | Brim |
| Suporte | Habilitado (pouco material: ~0,15 g) |

Estimativa do fatiador: cerca de 1 h 15 min de impressão e 6,13 m de filamento (18,45 g).

Na mesma placa imprimi o suporte (Ø20 mm) e a aba de proteção, que no fatiador aparece em pé ao lado, chegando a 50,3 mm de altura na pré-visualização.

### 7. Impressão

O suporte foi impresso com o eixo da haste na vertical, ou seja, o anel em pé.


<img width="787" height="1400" alt="04_impressao_em_andamento" src="https://github.com/user-attachments/assets/255214c8-60aa-4856-ae74-c389f9e4cf89" />

Impressão em finalizada.

**Timelapse da impressão:**

https://github.com/user-attachments/assets/efb8b04c-c516-4cca-891f-07671c2cf53c

### 8. Conferência das dimensões

Com a peça pronta, conferi as medidas com o paquímetro. A foto mostra uma dessas medições: **44,42 mm**.

Medição com paquímetro

<img width="1536" height="1024" alt="Diagrama e Medição do Sensor HC-SR04" src="https://github.com/user-attachments/assets/6d4b80d7-c96e-493e-a96b-05a595a8e1c7" />

## Por que imprimir assim

**Orientação:** com o eixo da haste na vertical, as camadas acompanham o anel, e o esforço de apertar o parafuso age no sentido em que as camadas são mais fortes, em vez de tentar descolá-las. Os furos e as ranhuras ficam com eixo vertical ou abertos em cima, então quase nada precisa de suporte.

**Material:** PETG. O PLA amolece perto de 55–60 °C e um sensor no sol do sertão passa disso fácil, além de sofrer com umidade e UV. O PETG aguenta melhor calor e umidade e é flexível o bastante para o anel não trincar ao apertar. Se a peça ficar muito tempo exposta ao sol, o ASA seria ainda melhor contra UV.

**Preenchimento:** 15% giroide. As paredes são finas (3,2 mm no anel), então quase todo o material vira perímetro, e são os perímetros que seguram o aperto do parafuso. O preenchimento interno pouco contribui para a resistência, então não faz sentido gastar mais material e tempo com ele. O giroide ajuda por ser isotrópico, sem uma direção fraca.

## Resultado

- Impressão concluída sem falhas visíveis: peça impressa e conferida visualmente.
- Encaixe do HC-SR04 na bandeja e nas ranhuras: ainda não testado com o sensor físico.
- Fixação do anel na haste com parafuso M4: ainda não testada em campo.

Para gerar outro diâmetro, por exemplo 18 mm:

```bash
pip install trimesh manifold3d numpy shapely mapbox-earcut
python3 suporte_sensor_param.py --haste 18
```

## Próximos passos

- Testar o encaixe do sensor e da aba de proteção.
- Testar em campo, com sol e chuva, para ver se o PETG e a aba seguram bem.
- Ajustar as folgas do script conforme o que as medições da peça impressa mostraram.
