# Mudança no uso da terra e a incidência de febre maculosa brasileira em Minas Gerais (2010–2024)

Projeto acadêmico desenvolvido no curso de **Ciência de Dados e Inteligência Artificial** da **Universidade Federal de Viçosa (UFV — Campus Rio Paranaíba)**, no âmbito da disciplina *SIN 100 — Tratamento e Análise de Dados*.

## Resumo do estudo
A pesquisa investiga a relação entre transformações na cobertura e no uso da terra e os casos confirmados de febre maculosa brasileira em **Minas Gerais**, no período de **2010 a 2024** (15 anos), integrando duas bases públicas:
- **MapBiomas (Coleção 11):** áreas anuais de agropecuária e vegetação nativa (somando os biomas presentes no estado).
- **SINAN / DATASUS:** registros anuais de casos confirmados da doença.

## Principais resultados e limitações
- Entre 2010 e 2024, a área de agropecuária em MG variou cerca de **+5,0%** (de 31,21 Mha para 32,76 Mha), a vegetação nativa variou cerca de **-6,5%** (de 26,22 Mha para 24,52 Mha) e os casos confirmados somaram **624 no período** (indo de 11 casos em 2010 a 114 em 2024).
- As análises de correlação apontaram associação estatística forte no recorte analisado ($\rho = +0,87$ para agropecuária e $\rho = -0,87$ para vegetação nativa; $p < 0,001$), mas testes de sensibilidade controlando o ano mostraram que a associação decorre em grande parte da tendência temporal comum — ou seja, **correlação temporal não implica causalidade**.

## Visualizações

### Evolução temporal: Uso da terra (Agropecuária) vs. Casos confirmados (2010–2024)
![Evolução do Uso da Terra e Casos de Febre Maculosa em MG](fig1.png)

### Diagramas de dispersão e regressão linear (IC 95%)
![Dispersão Agropecuária e Vegetação Nativa vs. Casos](fig2.png)

## Ferramentas e métodos
- **Linguagens e bibliotecas:** Python (`pandas` e demais bibliotecas de análise/visualização) e **R**.
- **Análises:** estatística descritiva, teste de normalidade de Shapiro-Wilk, correlações de Spearman e Pearson, análises de sensibilidade e gráficos de séries temporais e dispersão.

## Autoria
- **Rávila Brandão Barbosa** — Graduanda em Ciência de Dados e Inteligência Artificial (UFV — Campus Rio Paranaíba)
- **Paula Rezende Guimarães** — Graduanda em Ciência de Dados e Inteligência Artificial (UFV — Campus Rio Paranaíba)

