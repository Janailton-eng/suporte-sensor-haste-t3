
# T3 — Suporte para Fixação de Sensor em Haste de Campo

Desenvolvimento de um suporte paramétrico para fixação do sensor ultrassônico **HC-SR04** em hastes de campo, como parte do desafio da trilha **T3 — Modelagem 3D e Fabricação Digital**.

A proposta é desenvolver uma solução de fixação que dispense o uso de braçadeiras improvisadas ou fita adesiva, permitindo instalar o sensor de maneira organizada e reproduzível.

Como diferentes aplicações podem utilizar hastes com diâmetros distintos, o projeto foi desenvolvido de forma **paramétrica**: basta informar o diâmetro desejado para gerar o modelo STL correspondente.

Já estão disponíveis versões para hastes de **12, 16, 20, 25 e 32 mm**.

<p align="center">
  <img width="850" alt="Vistas do modelo desenvolvido no Tinkercad" src="https://github.com/user-attachments/assets/3504a808-b4b3-4f5a-abbd-772e8567cdd0" />
</p>

---

## 1. Ficha técnica

| Item | Especificação |
|:---|:---|
| Sensor | HC-SR04 (45,7 × 18,8 mm) |
| Sistema de fixação | Anel com fenda, parafuso M4 e porca embutida |
| Proteção | Aba removível contra chuva e sol |
| Impressora | Creality K1C |
| Bico | 0,4 mm |
| Material | PETG (Elegoo) |
| Altura de camada | 0,20 mm |
| Preenchimento | 15% — Giroide |
| Tempo estimado | Aproximadamente 1 h 15 min |
| Consumo estimado | 6,1 m de filamento (18,5 g) |

## 2. Desenvolvimento do projeto

### 2.1. Croqui e levantamento dimensional

O desenvolvimento começou com a elaboração de um croqui à mão, utilizando como referência as dimensões físicas do sensor HC-SR04.

Com o auxílio de um paquímetro, foram realizadas as medições do módulo, obtendo-se aproximadamente **45,7 mm de comprimento e 18,8 mm de largura**.

A partir dessas dimensões, foram representadas as principais vistas do componente:

- Vista frontal do sensor, incluindo os dois transdutores ultrassônicos;
- Vista superior da bandeja de encaixe, com as ranhuras em formato de U;
- Vista isométrica do conjunto;
- Região destinada à fixação na haste.

<p align="center">
  <img width="650" alt="Croqui manual com as dimensões do sensor HC-SR04" src="https://github.com/user-attachments/assets/4a8a2459-691b-495e-8893-bec7262bd523" />
</p>

### 2.2. Concepção mecânica

O suporte foi desenvolvido em três partes principais:

**1. Anel de fixação**

Responsável por envolver a haste e garantir a fixação do conjunto. Possui uma fenda que permite seu fechamento por meio de um parafuso M4. A porca fica alojada em um encaixe hexagonal, evitando sua rotação durante o aperto.

O diâmetro interno do anel considera uma folga de 0,2 mm em relação ao diâmetro nominal da haste.

**2. Braço de sustentação em U**

Conecta o anel de fixação à bandeja do sensor. Sua geometria mantém aproximadamente 14 mm de espaço livre atrás da placa, permitindo acomodar os pinos de conexão e a fiação.

**3. Bandeja de acomodação do sensor**

Projetada para receber o HC-SR04 pela parte superior. Os dois transdutores, com aproximadamente 16 mm de diâmetro, são acomodados em ranhuras em formato de U.

A placa fica posicionada entre a parede frontal e duas nervuras traseiras, que auxiliam no posicionamento do componente.

**Aba de proteção**

Além das três partes principais, o projeto possui uma aba removível que se encaixa sobre a parede frontal após a instalação do sensor.

Sua função é reduzir a exposição direta à chuva e à radiação solar, além de auxiliar na retenção da placa. A peça possui uma rampa inclinada a 45° e foi posicionada acima da região dos transdutores.

### 2.3. Representação da montagem em campo

A imagem a seguir apresenta uma representação ilustrativa da aplicação pretendida, mostrando o sensor HC-SR04 instalado no suporte, a aba de proteção e o sistema de fixação na haste.

<p align="center">
  <img width="750" alt="Representação ilustrativa do suporte instalado em uma haste de campo" src="https://github.com/user-attachments/assets/eb149362-fa39-448c-acb6-af5fecaaf213" />
</p>

> **Observação:** A imagem foi produzida com auxílio de inteligência artificial generativa. Como o sensor físico não estava disponível durante a preparação da apresentação, não foi possível fotografar o conjunto completo montado. Portanto, trata-se de uma representação conceitual, e não de uma montagem real validada.

### 2.4. Modelagem 3D

A modelagem foi desenvolvida por meio de um script paramétrico em Python, denominado `suporte_sensor_param.py`.

O modelo permite modificar o diâmetro da haste por meio do parâmetro `--haste`. As dimensões do sensor e as respectivas folgas também podem ser ajustadas diretamente no início do script.

Entre os parâmetros configuráveis estão:

- `PCB_L`: comprimento da placa;
- `PCB_A`: largura da placa;
- `TRANSDUTOR_D`: diâmetro dos transdutores;
- `TRANSDUTOR_ESP`: espessura dos transdutores;
- Folgas dimensionais para os encaixes.

O Tinkercad foi utilizado como ferramenta de visualização e desenvolvimento conceitual da geometria.

Antes da exportação, foram realizadas verificações computacionais para avaliar:

- Integridade das malhas e fechamento dos sólidos;
- Interferências entre o suporte e uma placa de referência de 45 × 20 × 1,6 mm;
- Compatibilidade geométrica com dois transdutores de Ø16 mm;
- Ausência de interferência entre a aba de proteção, o suporte e a placa.

### 2.5. Exportação dos arquivos

Após a modelagem e as verificações, os componentes foram exportados no formato STL.

Foram gerados arquivos individuais para cada diâmetro de haste:

| Diâmetro da haste | Arquivo STL |
|:---:|:---|
| 12 mm | Suporte correspondente |
| 16 mm | Suporte correspondente |
| 20 mm | Suporte correspondente |
| 25 mm | Suporte correspondente |
| 32 mm | Suporte correspondente |

A aba de proteção foi exportada separadamente como `aba_protecao.stl`, sendo utilizada em todas as versões do suporte.

---

## 3. Preparação para impressão

A preparação dos arquivos foi realizada no fatiador, utilizando a Creality K1C e o perfil de impressão correspondente.

### 3.1. Parâmetros de impressão

| Parâmetro | Configuração |
|:---|:---|
| Impressora | Creality K1C |
| Bico | 0,4 mm (latão) |
| Filamento | Elegoo PETG |
| Perfil | 0.20mm Standard @Creality K1C |
| Altura de camada | 0,20 mm |
| Densidade de preenchimento | 15% |
| Padrão de preenchimento | Giroide |
| Direção do preenchimento | 45° |
| Sobreposição entre preenchimento sólido e parede | 25% |
| Aderência à mesa | Brim |
| Suportes | Habilitados |

O suporte foi configurado para impressão com uma pequena quantidade de material de suporte, estimada em aproximadamente 0,15 g.

### 3.2. Estimativa do fatiador

| Item | Estimativa |
|:---|---:|
| Tempo de impressão | 1 h 15 min |
| Comprimento de filamento | 6,13 m |
| Massa de filamento | 18,45 g |

Na mesma placa foram posicionados o suporte para haste de 20 mm e a aba de proteção.

Na pré-visualização do fatiador, a aba aparece posicionada verticalmente ao lado do suporte, atingindo aproximadamente 50,3 mm de altura.

<p align="center">
  <img width="900" alt="Parâmetros e pré-visualização do fatiamento" src="https://github.com/user-attachments/assets/37c6434b-47cb-4f70-a234-5f90849029b9" />
</p>

---

## 4. Fabricação e impressão 3D

### 4.1. Orientação de impressão

O suporte foi impresso com o eixo de fixação da haste orientado verticalmente, mantendo o anel em pé sobre a mesa de impressão.

Essa orientação foi escolhida considerando a disposição das camadas e a direção dos esforços mecânicos durante o aperto do anel.

<p align="center">
  <img width="550" alt="Impressão do suporte e da aba de proteção em andamento" src="https://github.com/user-attachments/assets/255214c8-60aa-4856-ae74-c389f9e4cf89" />
</p>

### 4.2. Registro da impressão

A impressão foi concluída, permitindo a obtenção das peças físicas para inspeção visual e conferência dimensional.

**Timelapse da impressão:**

[Assistir ao timelapse da impressão](https://github.com/user-attachments/assets/efb8b04c-c516-4cca-891f-07671c2cf53c)

---

## 5. Inspeção e conferência dimensional

Após a fabricação, foi realizada a inspeção visual das peças e a conferência de dimensões utilizando um paquímetro digital.

Uma das medições registradas apresentou o valor de **44,42 mm** para a peça impressa.

<p align="center">
  <img width="900" alt="Desenho técnico do HC-SR04 e registro da medição com paquímetro" src="https://github.com/user-attachments/assets/6d4b80d7-c96e-493e-a96b-05a595a8e1c7" />
</p>

Essa etapa permite comparar as dimensões projetadas com as dimensões efetivamente obtidas após a impressão, fornecendo referências para eventuais ajustes nas folgas e nos encaixes do modelo paramétrico.

---

## 6. Justificativas técnicas das escolhas

### 6.1. Orientação de impressão

A impressão com o eixo da haste na vertical foi escolhida para favorecer a disposição das camadas em relação aos esforços de aperto do anel.

Dessa maneira, busca-se reduzir a tendência de separação entre camadas durante a aplicação do esforço de fixação.

Além disso, os furos e as ranhuras possuem orientação vertical ou aberturas superiores, reduzindo a necessidade de estruturas de suporte.

### 6.2. Escolha do material: PETG

O PETG foi escolhido considerando as condições de utilização previstas para o suporte, especialmente a exposição ao ambiente externo.

Em comparação ao PLA, o PETG apresenta maior resistência térmica e melhor comportamento diante da umidade, além de possuir certa flexibilidade, característica interessante para o anel de fixação.

Como o equipamento poderá ficar exposto ao sol, especialmente em condições de temperatura elevadas, o ASA também seria uma alternativa interessante para futuras versões, principalmente pela sua maior resistência à radiação UV.

### 6.3. Densidade e padrão de preenchimento

Foi utilizada uma densidade de preenchimento de 15%, com padrão giroide.

A escolha considera que as paredes do anel possuem aproximadamente 3,2 mm de espessura, fazendo com que uma parcela significativa da resistência estrutural seja fornecida pelos próprios perímetros.

Assim, não houve necessidade inicial de utilizar uma densidade de preenchimento elevada.

O padrão giroide foi selecionado por apresentar uma distribuição tridimensional do material, contribuindo para uma distribuição mais uniforme dos esforços internos.

---

## 7. Uso de inteligência artificial

Durante o desenvolvimento, foi utilizado o **Claude, da Anthropic**, como ferramenta de apoio em algumas decisões de concepção mecânica.

As principais contribuições foram:

- **Sistema de fixação:** sugestão de utilização de um anel com fenda, parafuso M4 e porca embutida, permitindo ajustar o aperto do suporte à haste.
- **Proteção do sensor:** sugestão de uma aba removível com inclinação de 45°, posicionada sobre o sensor para reduzir sua exposição direta à chuva e ao sol.

A utilização da ferramenta teve caráter consultivo. O croqui à mão, as medições do sensor, a modelagem, a visualização no Tinkercad, o fatiamento, a impressão e a conferência dimensional foram realizados por mim.

Também foi utilizada inteligência artificial generativa para produzir uma imagem ilustrativa da montagem completa em campo, uma vez que o sensor físico não estava disponível durante a preparação da apresentação. Essa imagem foi identificada como representação conceitual e não como registro de um teste real.

---

## 8. Resultado e estado atual do projeto

A fabricação do suporte foi concluída, permitindo avaliar visualmente a geometria e a qualidade geral da impressão.

| Etapa | Situação |
|:---|:---|
| Desenvolvimento do croqui | Concluído |
| Levantamento dimensional do sensor | Concluído |
| Modelagem paramétrica | Concluída |
| Geração dos arquivos STL | Concluída |
| Preparação do fatiamento | Concluída |
| Impressão 3D | Concluída |
| Inspeção visual | Concluída |
| Conferência dimensional | Realizada |
| Teste de encaixe com o HC-SR04 físico | Pendente |
| Teste de fixação na haste | Pendente |
| Validação em campo | Pendente |

**Resultado:** foi obtido um protótipo físico, mas a validação dos encaixes, da fixação mecânica e do comportamento em campo ainda precisa ser realizada.

---

## 9. Como gerar um suporte para outro diâmetro

O modelo permite gerar suportes para diâmetros diferentes daqueles já disponibilizados.

Por exemplo, para gerar um suporte destinado a uma haste de 18 mm, basta executar:

```bash
pip install trimesh manifold3d numpy shapely mapbox-earcut

python3 suporte_sensor_param.py --haste 18
```

O script utilizará o diâmetro informado para gerar o arquivo STL correspondente.

---

## 10. Próximos passos

As próximas etapas do projeto estão concentradas na validação física e nos ajustes necessários para melhorar a confiabilidade do suporte.

- [ ] Testar o encaixe do HC-SR04 na bandeja e nas ranhuras.
- [ ] Verificar o encaixe e a retenção da aba de proteção.
- [ ] Testar a fixação do anel na haste utilizando o parafuso M4.
- [ ] Realizar testes em campo, avaliando a exposição ao sol e à chuva.
- [ ] Avaliar o comportamento mecânico do PETG durante o aperto e a utilização.
- [ ] Ajustar as folgas do script conforme os resultados das medições e dos testes físicos.

---

**Trilha:** T3 — Modelagem 3D e Fabricação Digital  
**Projeto:** Suporte para Fixação de Sensor em Haste de Campo  
**Tecnologias:** Python, Tinkercad, modelagem paramétrica e impressão 3D.
