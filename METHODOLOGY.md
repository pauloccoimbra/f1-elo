# Metodologia

Este documento detalha, com precisão total, como o ranking deste repositório é
calculado — o que reproduz o que foi confirmado pela reportagem original do
PlanetF1.com, o que tivemos de assumir por conta própria (porque não foi
publicado), e as limitações conhecidas da reconstrução. Ver `scripts/elo_f1.py`
para a implementação exata; este documento é a explicação em prosa do mesmo
código.

## 1. O que a reportagem original confirmou

Duas matérias do PlanetF1.com (a que anuncia o ranking e uma matéria-irmã de
resumo do dia, ambas de 22/12/2026) descrevem o modelo em termos gerais.
Confirmado explicitamente no texto:

- Elo adaptado do xadrez; cada piloto começa com 1500 pontos.
- A "força do carro" é calculada *antes* da do piloto, para separar os dois
  efeitos.
- Comparação direta com o companheiro de equipe, tanto no classificatório
  quanto na corrida.
- Todo abandono (DNF) conta como derrota, mas a penalidade é suavizada nas
  décadas mais antigas.
- Vitórias dominantes valem mais que vitórias apertadas (placar contínuo, não
  binário).
- Carros divididos entre 2 pilotos (prática rara, quase só década de 1950) são
  avaliados individualmente; as 500 Milhas de Indianápolis (1950–1960) foram
  excluídas do cálculo.
- O ranking usa o **pico** de rating na carreira, não o rating final.
- (Matéria-irmã) Nem Ayrton Senna nem Alain Prost entraram no top 10 divulgado.

Não publicado, apesar de busca extensa (ver seção 4):

- O K-factor exato (quanto cada corrida move o rating).
- A fórmula exata de "performance do carro calculada antes".
- O peso relativo entre classificatório e corrida.
- A escala exata de "margem de dominância" (gap de tempo → pontos de rating).
- O ano exato em que a suavização de DNF deixa de valer.
- Código-fonte, planilha, dataset ou página de metodologia.
- Quem construiu o modelo, além do autor da matéria (Mat Coch) e da marca
  PlanetF1.

## 2. O que implementamos

**Rating inicial**: 1500 para todos os pilotos.

**Escopo de corridas**: todas as corridas de Fórmula 1 em `f1db` entre 1950 e
2026, **exceto** as 500 Milhas de Indianápolis de 1950–1960 (`grand_prix_id =
'indianapolis'`, 11 corridas no total) — excluídas porque, apesar de pontuarem
para o campeonato de F1 naqueles anos, eram corridas da IndyCar disputadas por
um grid quase inteiramente diferente, sem relação com o restante da temporada
de F1.

**Unidade de comparação**: a cada Grande Prêmio, cada piloto é comparado
**apenas com seus companheiros de equipe** naquela mesma corrida (mesmo
`constructor_id`), tanto no classificatório quanto na corrida. Isso elimina a
necessidade de estimar a força do carro separadamente — ela é controlada por
construção, já que os dois pilotos guiam (presumivelmente) o mesmo equipamento.
Para equipes com mais de 2 carros na mesma prova (comum em 1950–60), cada par
de companheiros gera uma "partida", com o peso de cada uma escalado por
`1 / (n_companheiros - 1)` para não inflar o total de comparações de pilotos em
equipes grandes.

**Atualização Elo**: cada confronto piloto-a-piloto é uma partida de Elo
padrão, com probabilidade esperada

```
E_a = 1 / (1 + 10^((R_b - R_a) / 400))
```

e atualização `R_a += K · peso · (score_a - E_a)`, onde `score_a` é o placar
real de `a` contra `b`, em `[0, 1]`:

- **Ambos classificados** (corrida): `score_a = 0.5 ± 0.5 · mf`, onde `mf` é um
  fator de margem (ver abaixo) aplicado à diferença de tempo entre os dois —
  uma vitória apertada vale pouco mais que 0.5, uma vitória folgada se aproxima
  de 1.0 (ou de 0.0, para o perdedor).
- **Um abandonou, o outro não**: o classificado recebe `score_a = 0.5 + 0.5 ·
  disc`, onde `disc` é o fator de desconto de era (ver abaixo) — um abandono em
  1990+ conta como derrota quase máxima; um abandono em 1950 conta como derrota
  bem mais branda.
- **Ambos abandonaram**: sem partida (não há informação de comparação).
- **Classificatório**, mesma lógica, mas com margem calculada sobre o gap de
  classificação (`qualifying_gap_millis`) quando disponível; quando não
  disponível (comum fora do Q3, nas corridas modernas), usamos apenas a posição
  relativa com uma margem fixa moderada (`mf = 0.3`).

**Fator de margem** (saturação por `tanh`):

```
mf(delta_ms, escala_ms) = tanh(delta_ms / escala_ms)
```

- Corrida: `escala_ms = 25 000` (25s) — gaps acima disso já contam quase como
  margem máxima.
- Classificatório: `escala_ms = 1 200` (1.2s) — gaps de classificação são bem
  menores que os de corrida.
- Quando o gap exato de corrida não está disponível (um piloto foi dobrado por
  outro classificado), aproximamos pelo número de voltas de atraso multiplicado
  pelo tempo médio de volta do vencedor daquela prova (ou um valor-padrão de
  95s, se nem isso estiver disponível).

**Desconto de era para DNF**:

```
disc(ano) = 0.45 + 0.55 · clamp((ano - 1950) / (1990 - 1950), 0, 1)
```

Cresce linearmente de 0.45 (45% do peso normal) em 1950 até 1.0 (peso pleno) em
1990 e depois — refletindo que, antes de 1990, falhas mecânicas (motor,
câmbio, suspensão) dominavam as causas de abandono e diziam relativamente pouco
sobre o piloto, enquanto depois dessa época abandonos relacionados ao piloto
(acidentes, erros) são proporcionalmente mais comuns.

**K-factors**: `K_corrida = 24`, `K_classificatório = 12` — a corrida pesa o
dobro do classificatório. **Isso não foi divulgado pela reportagem original**;
é uma escolha nossa, documentada aqui precisamente para que qualquer leitor
possa contestá-la ou testar alternativas (ver seção 3, teste de sensibilidade).

**Filtro de ruído**: um piloto só entra no ranking filtrado
(`ranking_filtered.json`) se tiver pelo menos 40 comparações ponderadas na
carreira — picos de pilotos com 1–2 corridas são estatisticamente ruidosos e
não representativos.

**Ranking final**: ordenado pelo **rating de pico** (o maior valor que o rating
do piloto já atingiu, em qualquer momento da carreira), não pelo rating atual —
um piloto em declínio no fim da carreira não perde posição por isso. A primeira
aparição de cada piloto já conta como um "pico" de 1500, para que todo piloto
tenha uma prova de referência associada ao seu pico, mesmo que nunca tenha
superado o rating inicial.

## 3. Cenário de sensibilidade: só corrida

Para testar o quanto o resultado depende do peso dado ao classificatório
(decisão que a reportagem não divulgou), recalculamos o ranking inteiro com
`K_classificatório = 0` — ou seja, o classificatório é inteiramente ignorado e
só os resultados de corrida contam. Isso está em
`ranking_race_only_top15.json`, usado na seção 4 da página ("Teste de
sensibilidade").

Note que, nesse cenário, o campo `comparisons` conta apenas as comparações de
corrida (o classificatório não roda, então não gera comparações) — é
deliberadamente diferente do `comparisons` do ranking principal, que soma
classificatório + corrida.

Resultado: **Max Verstappen assume o 1º lugar com folga** (1788.1 vs. 1753.0 de
Senna no cenário principal), e Senna cai para fora do top 4. Isso é uma forte
evidência de que o resultado "Verstappen 1º lugar" do PlanetF1 vem de um modelo
que pondera a corrida muito mais que o classificatório (onde Senna foi
historicamente mais dominante sobre seus companheiros) — hipótese reforçada,
de forma independente, por outros dois projetos Elo de F1 com dados e código
próprios (ver seção 4).

## 4. Triangulação com outros projetos Elo de F1

Nenhuma das duas matérias do PlanetF1, nem uma busca extensa no próprio site e
na web (incluindo uma tentativa de localizar uma página de metodologia, uma
planilha ou um repositório), revelou o código, os dados ou os parâmetros
exatos do modelo do PlanetF1. Levantamos os seguintes projetos públicos de
ranking Elo de F1, para comparação:

| Projeto | 1º colocado | Trata DNF como | Código/dados abertos? |
|---|---|---|---|
| PlanetF1.com (divulgado) | Max Verstappen (2088) | derrota, suavizada em décadas antigas | não |
| Esta reconstrução | Ayrton Senna (1753) — empate estatístico com Verstappen (1749) | derrota, suavizada em décadas antigas | **sim** — este repositório |
| [FiveThirtyEight](https://fivethirtyeight.com/features/formula-one-racing/) (2018) | Ayrton Senna (2178, média 5 anos) | corrida ignorada (nem vitória, nem derrota) | parcialmente (artigo detalha a fórmula, sem repo) |
| [matthewperron/f1-elo](https://github.com/matthewperron/f1-elo) (global, 30% quali + 70% corrida) | Max Verstappen (2021, pico 2025) | excluso do cálculo (neutro) | **sim** — código-fonte completo no GitHub |
| matthewperron/f1-elo (só classificatório) | Ayrton Senna (2287, pico 1991) | n/a (categoria separada) | **sim** |
| matthewperron/f1-elo (só corrida) | Max Verstappen (2045, pico 2025) | excluso do cálculo (neutro) | **sim** |
| [benchmarklap.com](https://benchmarklap.com/best-f1-drivers-of-all-time) | Max Verstappen (1883.3) | sem perda no rating do piloto | parcialmente (K-factors documentados, sem repo) |
| f1-fansite.com (análise por fórmula, não-Elo) | Juan Manuel Fangio | n/a (não é um modelo Elo) | não |

**matthewperron/f1-elo** é o único projeto de terceiros, entre os que
levantamos, que publica código-fonte completo (Node.js, licença aberta no
GitHub) junto com os dados que usa. Lendo seu código, confirmamos que ele usa
K = 64 fixo, placar binário (sem margem de tempo), carrega o rating de uma
temporada para a seguinte (sem resetar a 1500 a cada ano) e **não exclui** as
500 Milhas de Indianápolis de 1950–60 — diferente do nosso modelo e do
descrito pelo PlanetF1. Apesar dessas diferenças de implementação (dados da
API Ergast/Jolpica, DNF neutro em vez de penalizado, placar binário em vez de
contínuo), ele reproduz exatamente o mesmo padrão qualitativo encontrado aqui:
pesar mais a corrida favorece Verstappen, pesar mais o classificatório favorece
Senna. Três implementações independentes concordando nesse padrão — com dados,
código e tratamento de DNF diferentes entre si — torna muito mais provável que
o resultado do PlanetF1 venha de uma ponderação específica (corrida > 
classificatório), e não de alguma diferença na qualidade dos dados.

Para os demais projetos da tabela, nenhuma página de metodologia, planilha ou
repositório que examinamos correspondeu exatamente aos números divulgados pelo
PlanetF1 (Verstappen 2088, Fangio 2067, Clark 2034 etc.), o que é consistente
com o modelo do PlanetF1 ser proprietário e fechado.

## 5. Limitações conhecidas

- **Parâmetros não verificáveis**: K-factor, escala de margem e o peso
  corrida×classificatório são nossos, não os do modelo original do PlanetF1.
  Os valores absolutos (1753 vs. 2088) não são comparáveis entre si; a *ordem*
  relativa entre pilotos é o que importa para a comparação.
- **"Força do carro calculada antes"**: não replicamos essa etapa específica
  mencionada pela reportagem — usamos comparação direta entre companheiros de
  equipe, que cumpre papel semelhante (controla o efeito do carro) mas não é
  necessariamente idêntica em seus resultados numéricos.
- **Classificatório moderno (Q1/Q2/Q3)**: o gap de tempo exato só fica
  registrado em `f1db` para quem chega à Q3 (top 10 do classificatório); para
  os demais, usamos apenas a posição relativa entre companheiros, com uma
  margem padrão fixa (`mf = 0.3`).
- **Equipe como proxy de "mesmo carro"**: tratamos `constructor_id` como proxy
  de "mesmo carro". Nas décadas de 1950–60, isso às vezes agrupa carros de
  clientes privados (mesmo chassi, equipes diferentes) como se fossem
  companheiros de equipe de fábrica — por exemplo, até 16 "companheiros" Cooper
  no GP da Grã-Bretanha de 1959.
- **Corridas sprint**: não incluídas (consideramos apenas o GP principal e o
  classificatório principal), por simplicidade. O efeito é pequeno, dado o
  número reduzido de sprints desde a introdução do formato em 2021.
- **Pilotos com poucas provas**: exigimos ≥40 comparações ponderadas para um
  piloto entrar no ranking filtrado; picos baseados em 1–2 corridas são
  estatisticamente ruidosos.
- **Linhas duplicadas (carro dividido)**: uma dúzia de pilotos, quase só em
  1950–58, têm duas linhas de resultado na mesma prova (abandonaram o próprio
  carro e assumiram o de um companheiro, prática comum na época). Mantemos
  apenas a classificação final de cada um (a linha classificada, se houver;
  senão, a primeira), para não contar o mesmo piloto duas vezes nem usar o
  resultado errado.

## 6. Reprodutibilidade

Todo o pipeline é determinístico e re-executável a partir do zero:
`fetch_f1db.py` → `elo_f1.py` → `build_page.py` (ver README.md). Rodar
`elo_f1.py` sobre a mesma versão do `f1db.db` sempre produz exatamente os
mesmos números — não há aleatoriedade em nenhuma etapa do cálculo.
