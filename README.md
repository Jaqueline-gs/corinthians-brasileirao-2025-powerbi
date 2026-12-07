# Dashboard de Desempenho do Corinthians — Brasileirão 2025

Projeto de Business Intelligence que une duas coisas de que gosto: futebol e dados. Desenvolvi um dashboard no **Power BI** para analisar o desempenho do Sport Club Corinthians Paulista no Campeonato Brasileiro de 2025, transformando os dados da temporada em informações que ajudam a identificar padrões ao longo do campeonato.

> Inspirado em um dashboard do São Paulo FC publicado no LinkedIn, que serviu de referência de layout. Os dados, o tratamento, o modelo e as medidas foram feitos por mim para o Corinthians.

![Dashboard Corinthians - Brasileirão 2025](Dashboard.png)

## O que o dashboard mostra

- **Indicadores de desempenho:** jogos, vitórias, empates, derrotas, gols marcados, gols sofridos e aproveitamento
- **Evolução de gols** marcados e sofridos ao longo dos meses
- **Distribuição de resultados** (vitórias, empates e derrotas)
- **Comparativo casa x fora**
- **Artilheiros do time** (top 5)
- **Últimos 5 jogos**, com adversário, placar e resultado
- **Cartões amarelos** e **saldo de gols**
- **Filtros interativos** por mês, mando de campo (casa/fora) e adversário

## Principais números da temporada

| Indicador | Valor |
|---|---|
| Jogos | 38 |
| Vitórias / Empates / Derrotas | 12 / 11 / 15 |
| Gols marcados / sofridos | 42 / 47 |
| Saldo de gols | -5 |
| Aproveitamento | 41% |
| Cartões amarelos | 106 |
| Artilheiro | Yuri Alberto (10 gols) |

## Principais insights

- **Casa x fora:** em casa, o Corinthians somou 8 vitórias, 6 empates e 5 derrotas; fora, foram 4 vitórias, 5 empates e 10 derrotas. A diferença de rendimento entre os dois cenários é um dos pontos mais claros da temporada.
- **Saldo de gols negativo:** foram 42 gols marcados contra 47 sofridos, saldo de -5.
- **Artilharia:** Yuri Alberto lidera com 10 gols, seguido por Memphis Depay com 6.

## Ferramentas

- **Power BI Desktop** — modelagem e visualização
- **Power Query** — tratamento e transformação dos dados
- **DAX** — medidas e colunas calculadas

## Fonte dos dados

Dataset público do Kaggle: [Campeonato Brasileiro de Futebol](https://www.kaggle.com/datasets/adaoduque/campeonato-brasileiro-de-futebol), de adaoduque. Foram usados três arquivos:

| Arquivo | Uso |
|---|---|
| `campeonato-brasileiro-full.csv` | Uma linha por partida (data, rodada, mandante, visitante, placar, vencedor) |
| `campeonato-brasileiro-gols.csv` | Um registro por gol, com o atleta que marcou (artilheiros) |
| `campeonato-brasileiro-estatisticas-full.csv` | Estatísticas por clube em cada partida (cartões amarelos) |

Os créditos dos dados são do autor do dataset. Os arquivos originais não estão neste repositório; para refazer o projeto, baixe-os pelo link acima.

## Tratamento dos dados (Power Query)

Os arquivos trazem o histórico de várias temporadas, então o primeiro passo foi recortar só o Corinthians em 2025.

**Tabela de partidas (`full`)**
1. Conferência dos tipos de dados (data, números inteiros, texto)
2. Filtro da temporada 2025 pela coluna de data
3. Coluna auxiliar que identifica se o Corinthians jogou (como mandante ou visitante), usada para filtrar as 38 partidas do clube
4. Remoção de colunas fora do escopo (formações, técnicos, arena, estados, arrecadação, horário e dia da semana)
5. Correção de nomes de times sem acento (Atlético-MG, Ceará, Grêmio, São Paulo e Vitória)

**Tabela de gols**
1. Filtro do clube (Corinthians) e remoção de colunas desnecessárias
2. Mesclagem interna com a tabela de partidas para manter apenas gols de jogos da temporada 2025

**Tabela de estatísticas**
1. Filtro do clube (Corinthians) e manutenção das colunas `partida_id`, `clube` e `cartao_amarelo`
2. Mesclagem interna com a tabela de partidas, resultando em 38 linhas

## Modelo de dados

Modelo simples, com a tabela de partidas no centro e relacionamentos pelo identificador da partida:

```
campeonato-brasileiro-full (ID)  1 ──► *  campeonato-brasileiro-gols (partida_id)
campeonato-brasileiro-full (ID)  1 ──► 1  campeonato-brasileiro-estatisticas-full (partida_id)
```

## Colunas e medidas DAX

### Colunas calculadas (tabela de partidas)

```DAX
Mando de Campo = IF([mandante] = "Corinthians", "Casa", "Fora")

Resultado =
IF(
    [vencedor] = "-", "Empate",
    IF([vencedor] = "Corinthians", "Vitória", "Derrota")
)

Adversário = IF([Mando de Campo] = "Casa", [visitante], [mandante])

Gols Corinthians = IF([Mando de Campo] = "Casa", [mandante_Placar], [visitante_Placar])

Gols Adversário = IF([Mando de Campo] = "Casa", [visitante_Placar], [mandante_Placar])

Placar = [Gols Corinthians] & " x " & [Gols Adversário]
```

### Medidas

```DAX
Total de Jogos = COUNTROWS('campeonato-brasileiro-full')

Vitórias =
CALCULATE(COUNTROWS('campeonato-brasileiro-full'), 'campeonato-brasileiro-full'[Resultado] = "Vitória")

Empates =
CALCULATE(COUNTROWS('campeonato-brasileiro-full'), 'campeonato-brasileiro-full'[Resultado] = "Empate")

Derrotas =
CALCULATE(COUNTROWS('campeonato-brasileiro-full'), 'campeonato-brasileiro-full'[Resultado] = "Derrota")

Aproveitamento =
DIVIDE(([Vitórias] * 3) + ([Empates] * 1), [Total de Jogos] * 3, 0)

Gols Marcados =
SUMX(
    'campeonato-brasileiro-full',
    IF('campeonato-brasileiro-full'[Mando de Campo] = "Casa",
       'campeonato-brasileiro-full'[mandante_Placar],
       'campeonato-brasileiro-full'[visitante_Placar])
)

Gols Sofridos =
SUMX(
    'campeonato-brasileiro-full',
    IF('campeonato-brasileiro-full'[Mando de Campo] = "Casa",
       'campeonato-brasileiro-full'[visitante_Placar],
       'campeonato-brasileiro-full'[mandante_Placar])
)

Saldo de Gols = [Gols Marcados] - [Gols Sofridos]

Total de Gols (Atleta) =
COUNTROWS(
    FILTER('campeonato-brasileiro-gols',
           NOT(ISBLANK(RELATED('campeonato-brasileiro-full'[ID]))))
)

Total Cartões Amarelos =
SUM('campeonato-brasileiro-estatisticas-full'[cartao_amarelo])
```

O aproveitamento segue o cálculo oficial: pontos conquistados (3 por vitória e 1 por empate) divididos pelos pontos possíveis (jogos × 3).

## Como ver o projeto

**Opção 1 — Arquivo interativo (.pbix)**, com filtros e visuais clicáveis:
1. Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito, apenas Windows)
2. Baixe o arquivo `Corinthians_Brasileirao_2025.pbix` deste repositório
3. Abra no Power BI Desktop

**Opção 2 — PDF**, para ver sem instalar nada: [Corinthians_Brasileirao_2025.pdf](Corinthians_Brasileirao_2025.pdf). É uma versão estática do dashboard, sem filtros.

## Estrutura do repositório

```
├── README.md
├── Corinthians_Brasileirao_2025.pbix
├── Corinthians_Brasileirao_2025.pdf
└── Dashboard.png
```

## Próximos passos

- Criar uma tabela Calendário dedicada ao modelo
- Versão da temporada 2026, com o mesmo layout
- Comparativo entre as duas temporadas

## Autora

**Jaqueline Gomes**
[GitHub](https://github.com/Jaqueline-gs) · [LinkedIn](https://www.linkedin.com/in/jaqueline-sgs)

---

*Projeto independente, feito para estudo e portfólio, sem qualquer vínculo oficial com o Sport Club Corinthians Paulista. O nome e o escudo pertencem ao clube.*
