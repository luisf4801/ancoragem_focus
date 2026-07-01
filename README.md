# Índice de Ancoragem das Expectativas de Inflação — Brasil

Construção de um índice de ancoragem das expectativas de inflação de longo prazo no Brasil, a partir das expectativas de IPCA do Boletim Focus (Banco Central do Brasil).

O índice resume, em uma única série, três dimensões distintas de ancoragem que costumam ser tratadas separadamente na literatura: distância da meta, estabilidade ao longo do tempo e concordância entre analistas.

Trabalho desenvolvido como parte da minha dissertação de mestrado (EESP-FGV), sobre política monetária, curva de juros e ancoragem da inflação.

## Motivação

"Ancoragem" não é um conceito único. Expectativas podem estar desancoradas porque estão longe da meta, porque oscilam muito a cada revisão, ou porque os agentes discordam fortemente entre si — e essas dimensões não necessariamente se movem juntas. Em vez de escolher uma, o projeto mede as três e as combina.

A motivação teórica segue Bems, Caselli, Grigoli e Gruss, *Expectations' anchoring and inflation persistence*: quanto menos ancoradas as expectativas, mais persistente é a inflação e mais custoso é trazê-la de volta à meta.

## Metodologia

**Horizonte fixo de 4 anos.** O Focus reporta expectativas por ano-calendário, não por horizonte fixo. Para manter a distância temporal constante, as expectativas de IPCA para `t+3` e `t+4` são interpoladas linearmente, produzindo uma série de expectativa a 4 anos à frente em cada data. Esse horizonte é longo o suficiente para que, em tese, predomine a credibilidade do regime e não o ciclo corrente.

**Três métricas** (calculadas em janela móvel de 730 dias):

1. **Desvio da meta** — RMSE do desvio da expectativa longa em relação à meta de inflação. Versão assimétrica: penaliza apenas desvios *acima* da meta, refletindo que no Brasil o risco relevante quase sempre foi de inflação alta. No codigo expectativas_4anos_meta_esperada inclui a comparação com a meta esperada dado o conjunto de informação disponivel em cada dia em contraste com o codigo original que usa a meta vigente no momento da previsão.
2. **Variabilidade temporal** — RMSE das revisões da expectativa, capturando o quanto os agentes mudam de opinião ao longo do tempo.
3. **Dispersão cross-section** — RMSE do desvio padrão entre analistas em cada ponto, medindo o grau de discordância. 

**Índice consolidado (PCA).** As três métricas são padronizadas e combinadas via análise de componentes principais. O primeiro componente (PC1) é usado como índice de ancoragem. Valores acima de zero indicam expectativas mais desancoradas.

## Ressalvas

- O índice é **descritivo, não um sinal em tempo real**. Como o PC1 é estimado sobre toda a amostra, a série se redesenha quando entram dados novos.
- A métrica de desvio é **assimétrica por construção** — captura desancoragem altista. É uma escolha justificável para o caso brasileiro, mas é uma escolha.

## Dados

- **Expectativas de IPCA** — Boletim Focus, endpoint `ExpectativasMercadoAnuais` (base de cálculo 0), via [`python-bcb`](https://github.com/wilsonfreitas/python-bcb).
- **Meta de inflação** — série SGS 13521 do Banco Central.

Os dados são baixados em tempo de execução pela API do BCB; não há arquivos estáticos no repositório.

## Estrutura

```
expectativas_4anos.ipynb   # notebook único: download, construção, métricas, PCA e gráficos
```

O notebook segue a ordem: setup → download → diagnóstico de cobertura → construção da série interpolada → três métricas → comparação entre métricas → PCA → gráfico do índice com eventos históricos.

## Dependências

```bash
pip install python-bcb pandas numpy matplotlib seaborn scikit-learn
```

## Como rodar

```bash
jupyter notebook expectativas_4anos.ipynb
```

Execute as células em ordem. O download via API do BCB requer conexão com a internet.

## Autor

Luis — mestrado em Economia, EESP-FGV.

Dúvidas, críticas metodológicas e sugestões são bem-vindas.
