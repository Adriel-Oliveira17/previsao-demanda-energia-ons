# Previsão de demanda de energia elétrica no Brasil

Previsão da carga diária de energia elétrica dos quatro subsistemas do Sistema Interligado Nacional (SIN), com temperatura como variável externa, e projeção de cenários de aquecimento e resfriamento para 2027.

O projeto responde a duas perguntas com horizontes diferentes:

1. **Amanhã, dentro do clima conhecido:** qual modelo prevê a carga diária com menor erro?
2. **Um ano mais quente ou mais frio que qualquer já visto:** o que acontece com a carga se a temperatura subir ou cair 2°C?

A segunda pergunta muda o desenho do modelo. Árvores de decisão preveem muito bem dentro do território visto no treino, mas não extrapolam: num cenário fora do clima histórico, elas achatam e podem até inverter o sinal. Modelos lineares extrapolam, mas erram mais dentro. A solução adotada foi combinar os dois em **stacking por resíduo**.

## Dados

- **Carga de energia:** Operador Nacional do Sistema Elétrico (ONS), dados abertos de carga diária por subsistema, em MWmed, de 2022 a 2026.
- **Temperatura:** Open-Meteo (arquivo histórico, reanálise), temperatura média diária de 2022 a 2026. A temperatura de cada subsistema é a **média simples das capitais dos estados que o compõem** (27 capitais no total), para não depender de uma única cidade representativa. Os dados ficam salvos em CSV para o notebook rodar sem depender da API a cada execução.

Subsistemas: Norte, Nordeste, Sul e Sudeste/Centro-Oeste.

## Método

Corte temporal, sem embaralhar o tempo:

- **Treino:** até 2024
- **Validação:** 2025
- **Teste out of time:** 2026, intocado até o fim

Features: temperatura média regional, variação de temperatura contra o dia anterior, carga de ontem, de 7 e de 14 dias atrás, média móvel de 7 dias (sem incluir o dia atual, para não vazar o alvo), feriado nacional, mês, dia da semana e subsistema. Variações de carga usam defasagem para evitar vazamento de dados.

### Limiar de temperatura por região

A relação entre temperatura e carga tem forma de U: o consumo dispara acima de certo ponto, e esse ponto muda por região. Os limiares foram estimados numericamente por busca em grade com duas retas (dias úteis), escolhendo a temperatura que minimiza o erro dos dois lados:

| Região | Limiar (°C) |
|---|---:|
| Nordeste | 27,0 |
| Norte | 25,8 |
| Sudeste/Centro-Oeste | 21,4 |
| Sul | 18,2 |

A partir deles foram criadas as features **graus acima** e **graus abaixo** do limiar, que permitem ao modelo linear dobrar no ponto certo e ainda extrapolar.

## Resultados

MAPE na validação (2025) e no teste out of time (2026), contra a baseline ingênua de repetir a carga de sete dias atrás:

| Modelo | Validação | Teste |
|---|---:|---:|
| Baseline (7 dias atrás) | 4,21% | — |
| ARIMAX (por região) | 4,10% a 6,88% | — |
| Árvore de decisão | 3,81% | 4,73% |
| Ridge | 3,82% | 3,75% |
| **LightGBM** | **2,36%** | **2,86%** |
| Stacking por resíduo | 2,43% | 2,86% |

O **ARIMAX** clássico, prevendo o ano inteiro de uma vez sem usar a carga recente, não ficou abaixo do benchmark na maioria das regiões (Sul com o maior erro, 6,88%; Nordeste empatou tecnicamente, 4,10%). O sinal do problema mora no lag curto e no calendário, não na estrutura clássica da série.

O **LightGBM** é o vencedor individual: a carga não responde à temperatura de forma linear e isolada, e as árvores capturam limiares e interações entre temperatura, dia da semana, mês e região. A limitação dele é não extrapolar num cenário de aquecimento fora do clima já visto.

### Stacking por resíduo

Dois estágios:

1. **Ridge com features de limiar** (graus acima/abaixo), que captura o efeito da temperatura de forma que extrapola.
2. **LightGBM treinado no resíduo do Ridge**, sem ver a temperatura, corrigindo calendário fino, interações e nível recente da série sem anular a extrapolação do estágio linear.

O stacking empata tecnicamente com o LightGBM sozinho dentro do clima conhecido (2,43%/2,86% contra 2,36%/2,86%). A pequena perda é o preço de tirar a temperatura do estágio da árvore. Em troca, ele mantém a direção correta nos cenários fora do clima histórico. Precisão dentro, direção certa fora.

## Cenários para 2027

Projeção sobre a base dia a dia de 2026, deslocando apenas a temperatura: continuidade (delta 0), aquecimento de +2°C e resfriamento de −2°C. Não é previsão de tempo, é cenário: o que a carga faria se cada dia de 2027 fosse igual ao de 2026, só que mais quente ou mais frio.

| Região | Temp. média 2026 (°C) | Carga média 2026 (MW) | Continuidade (MW) | +2°C (MW) | −2°C (MW) | Var. +2°C | Var. −2°C |
|---|---:|---:|---:|---:|---:|---:|---:|
| Nordeste | 26,98 | 14.022 | 14.005 | 14.273 | 13.825 | +1,91% | −1,29% |
| Norte | 27,29 | 8.878 | 9.245 | 9.115 | 9.303 | −1,41% | +0,62% |
| Sudeste/Centro-Oeste | 23,66 | 44.919 | 42.531 | 43.552 | 41.515 | +2,40% | −2,39% |
| Sul | 19,27 | 14.245 | 14.450 | 14.638 | 14.309 | +1,30% | −0,98% |
| **SIN (total)** | 24,30 | 82.064 | 80.232 | 81.578 | 78.952 | **+1,68%** | **−1,60%** |

Carga anual total projetada: continuidade 29,25 milhões, aquecimento +2°C 29,72 milhões, resfriamento −2°C 28,80 milhões (soma das cargas médias diárias dos quatro subsistemas ao longo do ano).

![Cenários de carga 2027 sobre a base de 2026](Imagens/projecao_carga_2027.png)

![Perfil de temperatura por região, faixa histórica e cenários de ±2°C](Imagens/projecao_temperatura_2027.png)

Leituras:

- No total do SIN, +2°C eleva a carga em cerca de 1,7% e −2°C reduz em cerca de 1,6%.
- O Sudeste/Centro-Oeste é o mais sensível nos dois sentidos, seguido do Nordeste no aquecimento.
- O Norte é a exceção: no modelo, aquecer reduz levemente a carga e resfriar eleva um pouco. É uma leitura do modelo, não um fato físico estabelecido, e pode refletir outras características da região e o limiar estimado. Fica declarado como ponto a investigar, não como conclusão.

## Limitações

- **Delta igual, choque diferente:** +2°C no Nordeste, onde a temperatura varia pouco ao longo do ano, sai da faixa histórica inteira; no Sul e no Sudeste, ainda cabe dentro da variação já vista. Cenários com faixas individualizadas por região são trabalho futuro.
- **Temperatura média das capitais** é média simples, sem peso por população ou por carga. Ponderar é melhoria possível.
- **Cenário sobre a base de 2026:** calendário, feriados e nível da série são os de 2026; crescimento vegetativo da demanda não está modelado.
- **Resíduo do stacking** foi calculado no treino; uma versão com resíduo out-of-fold daria estimativa mais conservadora do estágio dois.

## Estrutura do repositório

```
├── main.ipynb          # notebook completo: coleta, exploração, modelos e cenários
├── Dados_carga/        # CSVs de carga diária do ONS, um por ano (2022 a 2026)
├── Dados_temperatura/  # CSVs de temperatura das capitais e médias por subsistema
├── imagens/            # gráficos de cenários usados neste README
└── README.md
```

## Como rodar

Notebook principal em Python (pandas, scikit-learn, LightGBM, statsmodels), executado no VS Code. Os dados já vêm no repositório, nas pastas `Dados_carga/` e `Dados_temperatura/`, então o notebook roda sem depender das APIs. A coleta original fica comentada no notebook: carga via dados abertos do ONS e temperatura das 27 capitais via API do Open-Meteo, salva em CSV porque a API gratuita tem humor variável.

## Fontes

- ONS, dados abertos: carga de energia diária por subsistema.
- Open-Meteo, arquivo histórico de temperatura (reanálise de modelos meteorológicos públicos).
