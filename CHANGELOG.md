# Changelog

Formato: uma entrada por atualização de dados (geralmente após uma corrida) ou
revisão relevante da metodologia/página. Datas em UTC, formato ISO (AAAA-MM-DD).

## 2026-12-22 — Criação do repositório

- Primeira publicação: metodologia, código (`fetch_f1db.py`, `elo_f1.py`,
  `build_page.py`) e página (`index.html`), com dados do f1db release
  `v2026.23.0`.
- Investigação da fonte original do ranking divulgado: identificada como
  PlanetF1.com (matéria de Mat Coch, 22/12/2026) — não o "site britânico"
  anônimo citado por uma reescrita secundária (blog.f1livepulse.com).
- Reconstrução do ranking com parâmetros próprios e documentados: Ayrton Senna
  e Max Verstappen terminam estatisticamente empatados no topo (1753.0 vs.
  1748.9), ao contrário do 1º lugar isolado de Verstappen divulgado pelo
  PlanetF1 (2088).
- Teste de sensibilidade (classificatório desligado): Verstappen assume o 1º
  lugar com folga (1788.1), confirmando que o resultado depende fortemente do
  peso dado à corrida vs. ao classificatório.
- Triangulação com projetos Elo de F1 de terceiros (FiveThirtyEight 2018,
  matthewperron/f1-elo, benchmarklap.com, f1-fansite.com) — mesmo padrão
  qualitativo encontrado de forma independente em matthewperron/f1-elo, o único
  projeto de terceiros com código-fonte completo publicado.

<!--
Modelo para a próxima entrada (ao atualizar após uma corrida):

## AAAA-MM-DD — <Nome do GP> <ano>

- Dados: f1db release `vAAAA.BB.C`.
- Ranking recalculado; posição de Senna: #N (pico NNNN.N); posição de
  Verstappen: #N (pico NNNN.N).
- (qualquer mudança notável na ordem do top 10, ou nenhuma)
-->
