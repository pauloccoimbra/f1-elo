# F1 Elo — Contraponto

**Uma reconstrução aberta e auditável do ranking Elo de pilotos de Fórmula 1 que
elegeu Max Verstappen "o melhor piloto da história" — com código, parâmetros e
dados 100% públicos, recalculada após cada corrida.**

Página publicada (GitHub Pages): **https://pauloccoimbra.github.io/f1-elo-contraponto/**

---

## Por que este repositório existe

Em 22/12/2026, o [PlanetF1.com](https://www.planetf1.com/) publicou uma matéria
(Mat Coch) afirmando que um ranking Elo adaptado do xadrez colocava **Max
Verstappen** à frente de Juan Manuel Fangio, Jim Clark, Michael Schumacher e
Lewis Hamilton como o melhor piloto da história da F1 — e que nem Ayrton Senna
nem Alain Prost entraram no top 10. A matéria descreve os princípios gerais do
método (comparação entre companheiros de equipe, Elo com placar contínuo,
desconto para abandonos antigos, ranking por rating de pico), mas **não publica
o código, os dados, os parâmetros exatos (K-factor, pesos, escalas de margem)
nem o próprio ranking completo**.

Este repositório é um **contraponto direto a esse fechamento**: reimplementa os
princípios que *foram* confirmados pela reportagem, com parâmetros próprios e
inteiramente documentados (ver [METHODOLOGY.md](METHODOLOGY.md)), usando a base
de dados pública [f1db](https://github.com/f1db/f1db) (1950–2026, CC BY 4.0).
Diferente do modelo do PlanetF1:

- **todo o código está aqui**, nesta pasta `scripts/`;
- **todos os parâmetros estão documentados**, em METHODOLOGY.md;
- **todos os dados de saída estão aqui**, em `data/output/` (CSV e JSON);
- **o ranking é recalculado e republicado após cada corrida** (ver abaixo).

Com esses parâmetros — diferentes dos do PlanetF1, porque os deles não foram
publicados —, **Ayrton Senna e Max Verstappen terminam estatisticamente
empatados no topo**, com Senna ligeiramente à frente. A página também testa um
cenário de sensibilidade (ignorando o classificatório por completo), no qual
Verstappen assume o 1º lugar com folga — o que sugere que a diferença entre os
resultados vem de **quanto peso se dá à corrida vs. ao classificatório**, e não
de uma diferença na qualidade dos dados. Essa mesma conclusão aparece,
independentemente, em outros dois projetos Elo de F1 ([FiveThirtyEight
2018](https://fivethirtyeight.com/features/formula-one-racing/) e
[matthewperron/f1-elo](https://github.com/matthewperron/f1-elo)) — ver a seção
4 da página e `METHODOLOGY.md` para os detalhes.

## Estrutura do repositório

```
f1-elo-contraponto/
├── index.html                    # a página publicada (GitHub Pages serve isto na raiz)
├── README.md                     # este arquivo
├── METHODOLOGY.md                # metodologia completa: o que foi confirmado, o que assumimos, e por quê
├── CHANGELOG.md                  # histórico de atualizações (uma entrada por corrida/revisão)
├── LICENSE                       # licença do código e do texto deste repositório (MIT)
├── .gitignore
├── scripts/
│   ├── fetch_f1db.py              # baixa a release mais recente do f1db -> data/sqlite/f1db.db
│   ├── elo_f1.py                  # motor de cálculo: le o f1db.db, grava data/output/*
│   └── build_page.py              # monta index.html a partir de data/output/*
└── data/
    ├── sqlite/                    # f1db.db (NÃO versionado — ver .gitignore; baixe com fetch_f1db.py)
    └── output/                    # saídas computadas (versionadas, para transparência total)
        ├── ranking_full.csv              # ranking completo (todos os pilotos), por rating de pico
        ├── ranking_filtered.json         # mesmo ranking, filtrado a pilotos com >=40 comparações
        ├── rating_history.csv            # rating de cada piloto após cada classificatório/corrida (granularidade total, ~3.4 MB)
        ├── ranking_race_only_top15.json  # cenário de sensibilidade: top 15 ignorando o classificatório
        └── trajectories.json             # rating ao final de cada temporada, pilotos de destaque (gráfico da seção 5)
```

## Fonte dos dados

[f1db](https://github.com/f1db/f1db) — base de dados pública e estruturada de
resultados de Fórmula 1, 1950–presente, licença **CC BY 4.0**. Usamos a release
SQLite (`f1db-sqlite.zip`), que o projeto publica geralmente em até 1–2 dias
após cada corrida.

## Como rodar localmente

Requer apenas Python 3 (biblioteca padrão — sem dependências externas).

```bash
git clone https://github.com/pauloccoimbra/f1-elo-contraponto.git
cd f1-elo-contraponto

python3 scripts/fetch_f1db.py      # baixa a release mais recente do f1db
python3 scripts/elo_f1.py          # recalcula o ranking (leva menos de 1 segundo)
python3 scripts/build_page.py      # remonta index.html a partir dos dados recalculados

# abra index.html no navegador para conferir
```

Cada passo é independente e idempotente: `fetch_f1db.py` só precisa ser rodado
de novo quando uma nova release do f1db sair (ou seja, após cada corrida);
`elo_f1.py` e `build_page.py` podem ser rodados quantas vezes forem necessárias
sem efeitos colaterais — eles sempre recomputam tudo do zero a partir de
`data/sqlite/f1db.db`.

## Atualizando após cada corrida

1. Rode `python3 scripts/fetch_f1db.py` assim que o f1db publicar a release da
   corrida mais recente (confira em https://github.com/f1db/f1db/releases).
2. Rode `python3 scripts/elo_f1.py` para recalcular todo o histórico com os
   dados atualizados.
3. Rode `python3 scripts/build_page.py` para remontar `index.html`.
4. Confira o resultado localmente, depois faça commit e push de
   `index.html`, `data/output/*` e uma nova entrada em `CHANGELOG.md`
   (`data/sqlite/f1db.db` não é versionado — ver `.gitignore`).
5. O GitHub Pages republica automaticamente a partir do `main` em alguns
   minutos.

Nenhum desses passos precisa de credenciais: o download do f1db usa a URL
pública da release (`github.com/f1db/f1db/releases/download/...`), sem
GitHub API e sem token.

## Publicando no GitHub Pages (primeira vez)

1. Crie o repositório `f1-elo-contraponto` no GitHub e envie estes arquivos
   (branch `main`).
2. Em **Settings → Pages**, selecione **Deploy from a branch**, branch `main`,
   pasta `/ (root)`.
3. A página ficará disponível em
   `https://pauloccoimbra.github.io/f1-elo-contraponto/` em alguns minutos.

## Licença

- **Código e texto deste repositório**: MIT — ver [LICENSE](LICENSE).
- **Dados**: derivados do [f1db](https://github.com/f1db/f1db), licença
  **CC BY 4.0**. Ao reutilizar os arquivos em `data/output/`, credite o f1db
  como fonte original dos dados brutos.

## Ver também

- Reportagem original: PlanetF1.com, "Max Verstappen named best driver in F1
  history as Lewis Hamilton defeated" (Mat Coch, 22/12/2026).
- [matthewperron/f1-elo](https://github.com/matthewperron/f1-elo) — outro
  projeto Elo de F1 independente e de código aberto, usado como referência
  cruzada em `METHODOLOGY.md`.
- [FiveThirtyEight — "Formula One Racing"](https://fivethirtyeight.com/features/formula-one-racing/) (2018).
