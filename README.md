# Projeto 3 — Identificação de Perfis de Cursos de Graduação por Clusterização

## 1. Apresentação

Este projeto tem como objetivo identificar e interpretar perfis de cursos de graduação a partir de suas características acadêmicas, institucionais e da composição de seus estudantes, utilizando técnicas de aprendizado de máquina não supervisionado.

A análise utiliza os microdados do **Censo da Educação Superior**, disponibilizados pelo Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira (INEP), e aplica o algoritmo **K-Means** para identificar agrupamentos de cursos com características semelhantes.

A proposta é investigar se os cursos de graduação podem ser organizados em grupos que apresentem padrões distintos de porte, ocupação de vagas, composição discente, modalidade de ensino e características institucionais.

## 2. Pergunta de negócio

> **Quais perfis de cursos de graduação podem ser identificados a partir de suas características acadêmicas, da modalidade de ensino, do financiamento e da composição dos estudantes?**

O problema é abordado por meio de aprendizado não supervisionado. Assim, não existem categorias previamente definidas: os agrupamentos são identificados pelo algoritmo a partir das semelhanças entre as observações.

## 3. Objetivos

### Objetivo geral

Identificar e interpretar perfis de cursos de graduação a partir de suas características acadêmicas e institucionais, utilizando técnicas de clusterização.

### Objetivos específicos

- Selecionar variáveis que representem o porte, a modalidade de ensino, o financiamento e a composição dos estudantes;
- Construir indicadores proporcionais que permitam comparar cursos de diferentes tamanhos;
- Investigar a distribuição, a correlação, os valores extremos e os valores ausentes das variáveis selecionadas;
- Aplicar o algoritmo K-Means para identificar agrupamentos de cursos semelhantes;
- Avaliar diferentes números de clusters utilizando métricas quantitativas;
- Interpretar os agrupamentos com base nas características de cada grupo;
- Visualizar os resultados utilizando técnicas de análise e representação dos dados;
- Como extensão, investigar a evolução dos perfis em diferentes anos do Censo da Educação Superior.

## 4. Fonte dos dados

Foram utilizados os microdados do Censo da Educação Superior, disponibilizados pelo INEP.

**Fonte oficial:** [INEP — Censo da Educação Superior](https://www.gov.br/inep/pt-br/areas-de-atuacao/pesquisas-estatisticas-e-indicadores/censo-da-educacao-superior).

A análise desenvolvida utiliza os dados referentes ao ano de **2024**, considerando cada curso de graduação como unidade de observação.

Após as etapas de seleção e preparação, a base utilizada na análise de clusterização apresentou aproximadamente **554 mil registros**.

## 5. Metodologia

O desenvolvimento foi organizado em três grandes etapas: preparação dos dados, construção e avaliação dos modelos e interpretação dos agrupamentos.

### 5.1. Preparação e análise exploratória dos dados

Inicialmente, foram realizadas atividades de inspeção, seleção e preparação dos microdados, incluindo:

- Seleção das variáveis relevantes para o problema;
- Verificação dos tipos de dados e da consistência das informações;
- Investigação de valores ausentes;
- Análise das distribuições e dos valores extremos;
- Construção de indicadores proporcionais;
- Análise de correlação entre as variáveis;
- Tratamento dos valores ausentes;
- Transformações e padronização das variáveis numéricas.

A engenharia de atributos teve papel importante na construção de indicadores que permitissem comparar cursos de diferentes portes.

### 5.2. Variáveis utilizadas na clusterização

O modelo K-Means foi construído utilizando 12 variáveis numéricas:

| Variável | Descrição |
|---|---|
| `PORTE_CURSO` | Indicador transformado do porte do curso |
| `PERC_INGRESSANTES` | Participação dos ingressantes |
| `PERC_CONCLUINTES` | Participação dos concluintes |
| `RAZAO_ING_CONC` | Razão entre ingressantes e concluintes |
| `OCUPACAO_VAGAS` | Indicador de ocupação das vagas |
| `PERC_MAT_25_MAIS` | Participação de estudantes com 25 anos ou mais |
| `PERC_MAT_40_MAIS` | Participação de estudantes com 40 anos ou mais |
| `PERC_MAT_DEFICIENTE` | Participação de estudantes com deficiência |
| `PERC_MAT_RESERVA` | Participação de matrículas em reserva de vagas |
| `PERC_MAT_ESCOLA_PUBLICA` | Participação de estudantes oriundos de escola pública |
| `PERC_MAT_APOIO_SOCIAL` | Participação de estudantes com apoio social |
| `PERC_MAT_NOTURNO` | Participação de matrículas no turno noturno |

As variáveis categóricas foram mantidas separadamente para caracterizar os agrupamentos após a execução do algoritmo.

Entre elas estão região, localização em capital, organização acadêmica, rede de ensino, categoria administrativa, área de formação, grau acadêmico e modalidade de ensino.

### 5.3. Construção dos modelos

Foi utilizado o algoritmo K-Means, que busca minimizar a soma dos quadrados das distâncias entre as observações e os centroides dos agrupamentos.

Foram avaliadas diferentes configurações, considerando valores de \(k\) entre 3 e 6.

A escolha do número de clusters considerou diferentes critérios quantitativos, evitando depender exclusivamente de uma única métrica.

### 5.4. Avaliação dos agrupamentos

Foram utilizadas as seguintes métricas:

- **Inércia:** avalia a compactação dos agrupamentos;
- **Silhouette Score:** avalia a coesão interna e a separação entre os grupos;
- **Davies-Bouldin:** avalia a similaridade entre os clusters, sendo preferíveis valores menores;
- **Calinski-Harabasz:** avalia a relação entre a dispersão entre grupos e a dispersão interna;
- **Distribuição dos elementos:** permite verificar a concentração de observações nos agrupamentos;
- **Análise de estabilidade:** investiga a sensibilidade dos resultados às diferentes inicializações do algoritmo.

Para reduzir o custo computacional, o Silhouette Score foi calculado utilizando uma amostra fixa de 10.000 observações.

## 6. Resultados da avaliação dos modelos

A comparação entre as configurações avaliadas produziu os seguintes resultados:

| k | Silhouette | Davies-Bouldin | Calinski-Harabasz |
|---:|---:|---:|---:|
| 3 | 0,3262 | 1,5374 | 90.174,75 |
| 4 | 0,3314 | 1,2719 | 86.308,16 |
| 5 | 0,2166 | 1,4390 | 85.001,70 |
| 6 | 0,2228 | 1,2268 | 87.570,33 |

Os resultados não indicaram uma configuração superior em todas as métricas.

O modelo com três clusters apresentou o melhor resultado no índice Calinski-Harabasz. Por outro lado, a configuração com quatro clusters apresentou o maior Silhouette Score e um resultado competitivo no índice Davies-Bouldin.

Considerando conjuntamente as métricas, a distribuição dos elementos e a possibilidade de interpretação dos grupos, foi adotada a configuração com **quatro clusters (\(k=4\))** como solução de análise.

A escolha deve ser compreendida como uma decisão exploratória fundamentada nos critérios avaliados, e não como a identificação de uma quantidade universal ou definitiva de perfis.

## 7. Caracterização dos clusters

Após a atribuição dos cursos aos quatro agrupamentos, foram investigadas suas características acadêmicas, discentes, institucionais e áreas de formação.

De maneira geral, os resultados indicaram os seguintes padrões:

- **Cluster 0:** maior participação de estudantes com 25 anos ou mais, incluindo uma participação expressiva de estudantes com 40 anos ou mais. Apresenta predominância de cursos privados e na modalidade a distância.
- **Cluster 1:** destaca-se pela maior participação de concluintes e por uma ocupação de vagas relativamente menor. Também apresenta predominância de cursos privados e na modalidade a distância.
- **Cluster 2:** apresenta maior porte médio, maior participação de cursos presenciais, maior presença de instituições públicas e maior proporção de cursos localizados em capitais. Também apresenta maior participação de matrículas no turno noturno.
- **Cluster 3:** apresenta maior participação de ingressantes e de estudantes oriundos de escolas públicas, além de baixa participação de estudantes com 40 anos ou mais. Predominam cursos privados e na modalidade a distância.

Essas caracterizações representam tendências predominantes observadas nos agrupamentos. Não devem ser interpretadas como propriedades obrigatórias de todos os cursos pertencentes a cada cluster.

A análise das áreas de formação também indicou a presença expressiva de cursos das áreas de Negócios, Administração e Direito e de Educação nos quatro agrupamentos, com diferenças na participação de outras áreas, como Saúde, Engenharia e Computação e Tecnologias da Informação e Comunicação.

## 8. Análise estatística

Para complementar a caracterização dos agrupamentos, foram utilizados testes estatísticos de associação e comparação.

- **Kruskal-Wallis:** aplicado às variáveis numéricas para investigar diferenças entre os agrupamentos;
- **Qui-quadrado de independência:** aplicado às variáveis categóricas para investigar associações entre suas distribuições e os clusters.

Os resultados indicaram diferenças estatisticamente significativas entre os agrupamentos nas variáveis analisadas, considerando o nível de significância adotado.

Entretanto, a interpretação dos testes exige cautela. As variáveis numéricas utilizadas no Kruskal-Wallis também participaram da construção dos clusters, de modo que esses testes não representam uma validação independente da qualidade da clusterização.

Além disso, a significância estatística não deve ser confundida com a intensidade ou a relevância prática das diferenças observadas.

## 9. Tecnologias utilizadas

As principais ferramentas e bibliotecas utilizadas foram:

- **Python:** linguagem de programação;
- **Pandas:** manipulação e análise de dados;
- **NumPy:** operações numéricas;
- **Matplotlib:** construção de gráficos;
- **Seaborn:** visualização estatística;
- **Scikit-learn:** pré-processamento, K-Means e métricas de avaliação;
- **SciPy:** testes estatísticos;
- **Jupyter Notebook:** desenvolvimento e documentação das análises;
- **Git e GitHub:** versionamento e publicação do projeto.

## 10. Estrutura dos notebooks

O desenvolvimento está documentado em dois notebooks principais:

| Notebook | Conteúdo |
|---|---|
| `Projeto_3_Parte_1.ipynb` | Preparação dos dados, análise exploratória, engenharia de atributos, tratamento de valores ausentes, análise de correlação e padronização |
| `Projeto_3_Parte_2.ipynb` | Construção dos modelos K-Means, comparação de métricas, análise de estabilidade, seleção de \(k=4\) e caracterização dos agrupamentos |

## 11. Limitações

Algumas limitações devem ser consideradas na interpretação dos resultados:

- A análise foi realizada com dados referentes a um único ano, 2024;
- A solução depende das variáveis selecionadas e das transformações aplicadas;
- O K-Means é sensível à inicialização dos centroides e à estrutura das variáveis utilizadas;
- Os agrupamentos apresentam diferentes concentrações de observações;
- As variáveis categóricas foram utilizadas na caracterização posterior, não participando diretamente da formação dos clusters;
- A análise de estabilidade realizada considera diferentes inicializações, não constituindo uma avaliação completa da estabilidade por reamostragem;
- Os agrupamentos são exploratórios e não representam categorias oficiais de cursos.

Os resultados não permitem estabelecer relações causais nem concluir diretamente sobre qualidade, eficiência acadêmica ou evasão dos cursos.

## 12. Possibilidades de continuidade

Como extensões futuras, destacam-se:

- Investigar a evolução dos perfis em diferentes anos do Censo da Educação Superior;
- Incorporar indicadores adicionais de financiamento estudantil, quando disponíveis e adequados;
- Avaliar outras técnicas de clusterização;
- Investigar estratégias adicionais de estabilidade dos agrupamentos;
- Explorar técnicas de redução de dimensionalidade para representação dos resultados.

## 13. Considerações finais

O projeto permitiu aplicar técnicas de aprendizado não supervisionado a uma base de grande dimensão, desenvolvendo um processo que envolveu preparação de dados, engenharia de atributos, avaliação de modelos e interpretação estatística.

A utilização do K-Means possibilitou identificar quatro agrupamentos de cursos de graduação com características distintas, evidenciando diferenças relacionadas ao porte, à composição discente, à modalidade de ensino e ao contexto institucional.

Mais do que atribuir rótulos aos cursos, o estudo buscou compreender os padrões presentes nos dados e avaliar criticamente as possibilidades e limitações da clusterização como instrumento de análise exploratória da educação superior.
