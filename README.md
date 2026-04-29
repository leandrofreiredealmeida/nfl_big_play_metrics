# NFL Big Play Metrics

Análise exploratória de jogadas explosivas na NFL através de 8 métricas originais, cobrindo as temporadas 2022 e 2023.

---

## Fonte dos Dados

Os dados foram obtidos via [`nfl_data_py`](https://github.com/nflverse/nfl_data_py), biblioteca Python que expõe o acervo do [nflverse](https://nflverse.com/) — o principal repositório público de estatísticas da NFL. Foram utilizados os dados de **play-by-play** (PBP) das temporadas **2022 e 2023**, totalizando ~99 mil registros. Após filtrar apenas corridas e passes com jardas registradas, restaram **71.030 jogadas**, das quais **4.139 (5,8%)** foram classificadas como big plays.

---

## Por Que Big Plays?

Uma big play — definida aqui como qualquer jogada com ganho igual ou superior a **20 jardas** — exerce uma influência desproporcional no resultado das partidas. Em um único down, ela pode:

- Reposicionar o campo de ataque (field position) de forma dramática;
- Aumentar significativamente a probabilidade de vitória (WPA);
- Interromper drives defensivos e transferir o momentum do jogo;
- Pressionar o adversário a ajustar seu esquema imediatamente.

Por serem eventos relativamente raros (~6% das jogadas), as big plays criam uma janela analítica clara: atletas que as produzem consistentemente — seja pela velocidade após a recepção, pela leitura situacional ou pela capacidade de romper tackles no espaço aberto — representam ativos estratégicos que estatísticas tradicionais como jardas totais e touchdowns não capturam completamente.

Além disso, existe uma preferência pessoal do autor deste repositório à respeito das big plays. Esse foi o principal motivo desse tipo de jogada ser estudada aqui.

---

## Métricas

Foram desenvolvidas 8 métricas para mensurar diferentes dimensões da contribuição explosiva dos atletas:

| # | Métrica | O que mede | Filtro de qualidade |
|---|---------|-----------|---------------------|
| 1 | **High Leverage Success Rate** | Taxa de sucesso de série em situações de alta alavancagem (`wp < 0.2` ou `wp > 0.8`) | ≥ 20 jogadas em alta alavancagem |
| 2 | **Explosiveness Quotient (EQ)** | Número de big plays a cada 100 jardas produzidas | ≥ 300 jardas produzidas |
| 3 | **Big Play Rate per Touch** | Frequência bruta de big plays por toque (carregadas + alvos) | ≥ 50 toques |
| 4 | **Big Play EPA Dependency** | Proporção do EPA total do jogador que vem exclusivamente de big plays | EPA total > 5 |
| 5 | **YAC per Big Play** | Média de jardas após a recepção (YAC) nas recepções explosivas | ≥ 5 recepções explosivas |
| 6 | **BPROE** (Big Play Rate Over Expected) | Diferença entre a taxa real de big plays e a taxa esperada pelo contexto situacional (down, distância, posição de campo) | ≥ 50 jogadas |
| 7 | **Game-to-Game Big Play Reliability** | Proporção de jogos em que o atleta produziu ao menos uma big play | ≥ 8 jogos |
| 8 | **WPA per Explosive Play** | WPA médio por big play, capturando o *timing* e o impacto no placar | ≥ 5 big plays |

---

## Conclusão

As métricas revelam que explosividade e consistência raramente caminham juntas. Atletas como **Justin Jefferson**, **Brandon Aiyuk** e **George Kittle** aparecem de forma recorrente nos rankings, indicando um perfil verdadeiramente multidimensional: alta frequência de big plays, desempenho acima do esperado pelo contexto (BPROE positivo) e presença consistente jogo a jogo. Em contrapartida, jogadores com alto **Explosiveness Quotient** ou **WPA per Explosive Play** muitas vezes dependem de um número pequeno de jogadas de impacto, tornando sua contribuição mais volátil.

A métrica **Big Play EPA Dependency** expõe os atletas cujo valor ofensivo está concentrado quase exclusivamente em explosões pontuais — uma informação relevante para times que constroem ataques balanceados. Já o **BPROE** contextualiza a taxa de big plays descontando o quanto a situação de campo já favorecia a jogada, separando o mérito do atleta do acaso posicional.

Em conjunto, as 8 métricas oferecem uma visão mais granular do impacto explosivo do que estatísticas brutas tradicionais, abrindo caminho para análises de escalação, avaliação de draft e construção de elenco orientadas a dados.

Meu objetivo é atualizar o código em um futuro próximo para utilizar temporadas anteriores, bem como temporadas mais recentes. Este foi um primeiro teste para treinar a captação de dados de API e visualização.

---

## Como Executar

### Pré-requisitos

- Python ≥ 3.10
- `venv` para isolamento de ambiente

### Instalação

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Notebook exploratório

```bash
jupyter lab notebooks/01_exploratory_metrics.ipynb
```

Os dados são baixados automaticamente pelo `nfl_data_py` na primeira execução do notebook (~30 MB por temporada).

---

## Dependências Principais

| Pacote | Finalidade |
|--------|-----------|
| `nfl-data-py` | Acesso aos dados play-by-play do nflverse |
| `pandas` | Manipulação e agregação de dados |
| `numpy` | Cálculos numéricos |
| `matplotlib` / `seaborn` | Visualizações estáticas |
| `plotly` | Visualizações interativas |
