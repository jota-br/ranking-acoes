# Histórico de versões (pontos de retorno)

Cada mudança relevante vira uma versão numerada. Para desfazer, volte ao arquivo da versão anterior.

## v011 — menu de navegação, Dados estatísticos em abas, Metodologia e histórico B3 v4
- Menu em abas no topo das três páginas: Ranking fundamentalista, Dados estatísticos e Metodologia (o link antigo no cabeçalho foi removido).
- Dados estatísticos agora tem sub-abas: Universo, Gráfico por ativo (com seletor de ticker e comparação com BOVA11 e SMAL11), Proventos (próximas datas-com, pagos recentes e maiores DY) e Qualidade dos dados.
- Nova página Metodologia: leitura das colunas, política de valuation (lida do politica.json), ajuste de preços, fontes, limitações e este histórico de versões.
- Histórico B3 v4: quedas coletivas de mercado (8 ou mais ativos com salto de 40% ou mais no mesmo dia, como 26/10/2026) são mantidas como variação real e não viram desdobramento; proventos com segunda tentativa, composição de units (ON + PN), tickers antigos usam a empresa sucessora e Yahoo Finance como reserva para ETFs (SMAL11, BOVA11) e lacunas; novos arquivos historico/proventos-agenda.json e historico/qualidade.json.
- Arquivos: index.html, estatisticas.html, metodologia.html, historico.md e o conteúdo novo de .github/workflows/historico-b3.yml.

## v010 — página de estatísticas, universo movido e preço ajustado por proventos
- Nova página estatisticas.html: tabela do universo (movida da página principal) com retornos, volatilidade e DY; gráfico por ativo com períodos escolhidos (1M a Máx e datas livres), comparação com o BOVA11, retorno por ano, últimos proventos e saltos de preço.
- A página principal perde a tabela do universo, ganha o link para as estatísticas e deixa de mostrar a data fixa de 30/10 (a data vem do prices.json).
- Rotina "Historico B3" v3: baixa as cotações da B3, busca dividendos e JCP na B3, ajusta os preços (dividendos, JCP e desdobramentos/grupamentos detectados) e recalcula as estatísticas; roda toda semana (sábado) e sob demanda. Sazonalidade descartada.
- Arquivos: index.html, estatisticas.html, analises.json (inclui o P/VP histórico do BBAS3), politica.json (ROE por banco), historico.md, e o conteúdo novo de .github/workflows/historico-b3.yml.

## v009 — processamento automático de lotes
- Novo fluxo: o CSV do ChatGPT é colado em um arquivo na pasta entrada/ do GitHub e uma rotina (processar-lote.yml) valida, aplica a política, grava no analises.json e escreve o relatorio-ultimo-lote.md. A página atualiza sozinha, sem novo envio de arquivos.
- A rotina não aplica desvios sugeridos pelo ChatGPT: só os aprovados em desvios_aprovados.json (formato: {"TICKER": {"pontos": 1, "justificativa": "..."}}).
- Política dos bancos corrigida: o ROE sustentável é o de cada banco (pessimista -3 pontos, otimista +1 ponto).
- Entra também o histórico de P/VP do BBAS3 e o gráfico com duas casas decimais (v008).
- Arquivos: index.html, analises.json, politica.json, historico.md, processar-lote.yml (colado em .github/workflows/).

## v008 — histórico de P/VP do BBAS3
- Entra o P/VP anual de 2021 a 2025 do BBAS3 (Investidor10, colado por Jota em 05/11/2026): mediana 0,66x, atual 0,51x. O valor justo original (22,50) equivale a cerca de 0,69x o patrimônio por ação, 5% acima da mediana, sem disparar o alerta.
- O gráfico passa a mostrar duas casas decimais quando os múltiplos são pequenos (P/VP).
- Arquivos: index.html, analises.json, historico.md.

## v007 — histórico de múltiplos, selos conferidos e gráfico nos detalhes
- Entra o P/L anual de 2021 a 2025 (Investidor10, lido pelo ChatGPT em 05/11/2026) para VIVA3, DIRR3, CURY3 e TEND3. Nos detalhes: mediana, média, mínimo, máximo, atual e um gráfico de barras com a linha do múltiplo de referência.
- Alerta (⚠) quando o múltiplo de referência fica mais de 30% longe da mediana de 5 anos. Nenhum ativo disparou o alerta nesta versão.
- Selo ✓ (LPA conferido em dois sites, 05/11/2026) em VIVA3, DIRR3 e CURY3. TEND3 e ITUB4 seguem com o selo IA, com nota sobre as diferenças.
- RIAA3 fora: os dois sites divergem 2x no LPA e no VPA, e o P/L histórico é distorcido.
- A partir daqui não enviamos mais cópias de segurança dos arquivos: cada commit no GitHub é o ponto de retorno.
- Arquivos: index.html, analises.json, historico.md.

## v006 — política de valuation, critério nos balões/detalhes e nível automático
- Nova política de múltiplos por setor (politica-valuation.md e politica.json). Múltiplos e faixas são propostas de Jota para teste.
- A página mostra o critério de cada valor justo (balão ⓘ na coluna FV base e conta completa ao clicar na linha), o marcador ⚑ para desvios aprovados e o selo IA nos ativos com insumos não auditados.
- O nível (N1 a N3) passou a ser calculado pela página a partir do upside e do risco, com a regra no balão.
- Entram CURY3, TEND3 e ITUB4, avaliados pela política (insumos do ChatGPT, não auditados). Os 20 originais mantêm o valor original; VIVA3 e DIRR3 mostram o comparativo pela política.
- Arquivos: index.html, analises.json, politica.json, politica-valuation.md. Para voltar: index-v005.html e o histórico do analises.json no GitHub.

## v005 — cotações dos 151 e página lendo analises.json
- A rotina das 19h passa a ler os tickers do universo.json e atualiza os 151 (brapi, 1 por vez, com tentativa dupla).
- A página passa a montar o ranking a partir do analises.json (os 20 iniciais) e a mostrar o preço atual de todos os ativos do universo. Se o analises.json faltar, usa os 20 embutidos no código.
- Arquivos: index.html (v005), analises.json (v005), update-prices.yml (v005). Para voltar: index-v004.html (página) e o histórico do arquivo update-prices.yml no GitHub (rotina com 20 ativos).
- Setores na página agora seguem o universo.json (por exemplo, VIVA3 passa a aparecer como "Varejo").

## v004 — seção "Universo monitorado" na página
- Nova tabela com os 151 ativos (ticker, setor, preço de referência de 30/10, preço atual e variação para os 20 da carteira), com busca, filtro de setor e opção "só os 20".
- Arquivos: index.html (v004) e universo.json (v003). Para voltar: index-v003.html (página sem a seção).

## v003 — setores aprovados para os 151 ativos
- Cada ativo ganhou um setor (35 setores, de Siderurgia e metalurgia a ETF). Setores aprovados por Jota; agrupamentos podem ser revistos depois.
- Arquivo: universo.json (igual a universo-v003.json). Para voltar ao estado anterior (sem setores): universo-v002.json.
- A página ainda não lê esse arquivo.

## v002 — universo com 151 ativos
- Retirados: ODPV3 e NEOE3 (sem preço na planilha de 30/10).
- Mantidos: ativos abaixo de R$ 1 (BHIA3, CVCB3, LJQQ3, ONCO3, RAIZ4).
- Fora do universo (não são ações): META11, MATB11 e LTBX11 (fundos), além de BDRs, ETFs, futuros, índices e FII.
- Arquivo: universo.json (igual a universo-v002.json). Para voltar: universo-v001.json.

## v001 — universo inicial com 153 ativos
- 152 ações + SMAL11, extraídas da planilha de 30/10/2026.
- Arquivo: universo-v001.json.

## Antes do universo (já publicados no GitHub)
- index.html e prices.json: página com 20 ativos e preços atualizados pela brapi (rotina às 19h, dias úteis).
