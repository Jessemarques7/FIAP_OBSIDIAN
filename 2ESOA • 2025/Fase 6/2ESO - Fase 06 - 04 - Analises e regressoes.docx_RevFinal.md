### Análises e Regressões

## AGORA É HORA DE CONSOLIDAR OS CONHECIMENTOS

# ANÁLISES E REGRESSÕES

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Resultado da Regressão.......................................................................... 9

Figura 2 – Tabela de resultado................................................................................. 10

### LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Regressão Linear Simples em R................................................... 8
Código-fonte 2 – Regressão Linear Múltipla em R................................................... 12
Código-fonte 3 – Regressões linear simples e múltipla em R................................... 22

### SUMÁRIO

1 ANÁLISES E REGRESSÕES................................................................................ 5

1.1 Fundamentos Teóricos da Regressão Linear..................................................... 6
1.2 Pressupostos da Regressão Linear.................................................................... 13
1.3 Testando Independência dos Erros.................................................................... 16
1.4 Interpretação para a Regressão Linear............................................................... 17
1.5 Testando Homoscedasticidade........................................................................... 17
1.6 Testando Normalidade dos Erros........................................................................ 19
1.7 Exemplo Completo.............................................................................................. 20
REFERÊNCIAS......................................................................................................... 23

### 1 ANÁLISES E REGRESSÕES

A regressão linear, um método estatístico desenvolvido para modelar a relação entre uma variável dependente e uma ou mais variáveis independentes, tem um papel relevante na engenharia de software (Favero et al., 2023). Essencial para prever tendências, otimizar processos e tomar decisões baseadas em dados, a regressão linear serve como uma ferramenta para os engenheiros de software. Este capítulo introduz os conceitos fundamentais da regressão linear, enfatizando sua relevância e aplicabilidade em projetos de software.

Remontando ao início do século XIX, a regressão linear originou-se nos trabalhos de matemáticos como Legendre e Gauss. A técnica remonta ao início do século XIX. Embora Gauss tenha feito trabalho preliminar na metodologia em 1809, é Legendre quem é geralmente creditado com a publicação do primeiro tratado sobre o método dos mínimos quadrados em 1805, um conceito central na regressão linear (Gelman & Hill, 2006). Originalmente desenvolvida no contexto da astronomia e da física para modelar as órbitas dos corpos celestes e reduzir erros de medição, a regressão linear evoluiu ao longo do tempo. O termo "regressão" foi cunhado mais tarde, no final do século XIX, por Francis Galton, ao estudar a relação entre as alturas dos pais e seus filhos. Desde então, a regressão linear expandiu-se para além de suas raízes em ciências naturais, encontrando aplicações em campos tão diversos quanto economia, biologia, engenharia, ciências sociais e, mais recentemente, na ciência de dados. Nos princípios básicos da regressão linear, a relação entre as variáveis é representada por uma linha reta (em casos de regressão linear simples) ou um plano (em regressão linear múltipla). A equação geral, Y = a + bX, descreve essa relação, onde Y é a variável dependente que estamos tentando prever, X é a variável independente que influencia Y, 'a' é o ponto de interseção da linha com o eixo Y (o valor de Y quando X é zero), e 'b' é o coeficiente da variável independente (Casella & Berger, 2021). Este coeficiente reflete o grau e a direção da relação entre X e Y.

Um aspecto importante na análise da regressão linear é a avaliação do erro, que é a diferença entre os valores observados dos dados e os valores previstos pelo modelo. Em termos didáticos, se imaginarmos cada ponto de dados como uma casa

e a linha de regressão como o nível da rua, o erro seria a distância vertical de cada casa até essa rua. O objetivo da regressão linear é ajustar essa 'rua' de modo que a soma dos quadrados dessas 'distâncias verticais' seja a menor possível. Este processo é conhecido como método dos mínimos quadrados. Ao minimizar esses erros, o modelo de regressão linear se torna uma representação mais precisa e confiável da relação entre as variáveis estudadas. O processo da técnica começa com a coleta de dados, seguida por sua análise e modelagem por meio da regressão linear, logo, interpretar os resultados é o passo final, para embasar decisões informadas. Este capítulo, portanto, destaca a aplicabilidade prática e serve como ponto de partida para entender a regressão linear e sua aplicação na engenharia de software. As seções aprofundarão nos aspectos teóricos e práticos, abordando os tipos de regressão, pressupostos, diagnóstico, validação de modelos, e aplicações práticas em estudos de caso.

### 1.1 Fundamentos Teóricos da Regressão Linear

Começamos com a regressão linear simples, que envolve uma variável dependente e uma independente. Por exemplo, em um projeto de software, a variável dependente poderia ser o tempo de resposta do sistema (Y), enquanto a variável independente poderia ser o número de usuários simultâneos (X). A relação é descrita pela equação Y = a + bX, onde 'Y' representa o tempo de resposta, 'X' é o número de usuários, 'a' é o tempo de resposta quando não há usuários, e 'b' mostra como o tempo aumenta com cada usuário adicional.

Na regressão linear múltipla, incluímos mais variáveis independentes. Tomando o mesmo sistema como exemplo, podemos adicionar 'Z' para representar a quantidade de dados processados. A equação então se torna Y = a + b1X + b2Z, onde 'X' e 'Z' são variáveis independentes (número de usuários e quantidade de dados, respectivamente), e b1 e b2 são coeficientes que indicam o impacto de cada variável no tempo de resposta (Y). Na regressão linear, o estimador é uma fórmula matemática usada para calcular os coeficientes (como 'a' e 'b' na equação Y = a + bX) que definem a linha de

melhor ajuste entre as variáveis. Podemos pensar no estimador como o algoritmo que nos ajuda a encontrar a linha que melhor "descreve" a relação entre a variável independente (X) e a variável dependente (Y). Esse processo de estimativa é feito por meio do método dos mínimos quadrados, que busca minimizar a soma dos quadrados das diferenças (erros) entre os valores observados e os valores previstos pelo modelo. Imagine que cada ponto no gráfico é uma pessoa em um balão, flutuando acima ou abaixo de uma linha. O objetivo do estimador é ajustar a linha de tal forma que a soma das distâncias verticais (para cima ou para baixo) de cada pessoa até a linha seja a menor possível. Esse ajuste resulta nos valores de 'a' (intercepto, ou onde a linha cruza o eixo Y) e 'b' (inclinação da linha), proporcionando a melhor representação linear possível da relação entre X e Y. Vamos considerar um exemplo para um sistema de software: Tempo de Resposta (Y): 2, 3, 4, 5 segundos; Número de Usuários (X): 1, 2, 3, 4; e Quantidade de Dados (Z): 100, 200, 300, 400 MB. Após analisar esses dados, suponhamos que chegamos à equação Y = 1 + 0.5X + 0.01Z. A interpretação dessa equação é a seguinte:

1. O termo '1' (o valor de 'a') indica que o tempo de resposta base do sistema, sem usuários e sem processamento de dados, é de 1 segundo.
2. O coeficiente '0.5' (o valor de 'b1') sugere que para cada usuário adicional, o tempo de resposta aumenta em meio segundo.
3. O coeficiente '0.01' (o valor de 'b2') indica que para cada 100 MB adicionais de dados processados, o tempo de resposta aumenta em 0.01 segundo. Este exemplo demonstra como a regressão linear pode ser usada para modelar
e prever o comportamento de um sistema de software em diferentes condições de uso. Compreender essa relação entre variáveis é fundamental para otimizar o desempenho do software e melhorar a experiência do usuário.

A seguir vamos aplicar a discussão com a linguagem R:

### ### Regressão Linear Simples em R

Nosso objetivo será analisar a relação entre o número de horas dedicadas ao desenvolvimento de software (variável independente) e a quantidade de bugs identificados no software (variável dependente).

```R *# Instalando e carregando o pacote necessário* *if (!require(ggplot2)) install.packages("ggplot2")* *library(ggplot2)*

*# Dados* *horas <- c(10, 20, 30, 40, 50, 60, 70, 80)* *bugs <- c(7, 13, 20, 28, 35, 45, 55, 65)*

*# Criando um dataframe* *dados <- data.frame(horas, bugs)*

*# Plotando os dados* *ggplot(dados, aes(x = horas, y = bugs)) +* *geom_point() +* *geom_smooth(method = "lm", se = FALSE) +* *theme_minimal() +* *xlab("Horas de Desenvolvimento") +* *ylab("Quantidade de Bugs")*

*# Realizando a regressão linear simples* *modelo_simples <- lm(bugs ~ horas, data = dados)* *summary(modelo_simples)* ```

Código-fonte 1 – Regressão Linear Simples em R

Fonte: Elaborado pelo autor (2024)

A Figura a seguir apresenta visualmente o resultado da regressão:

Figura 1 – Resultado da Regressão

Fonte: Elaborado pelo autor (2023)

A reta lilás é chamada de reta da regressão e cada ponto representa a observação quando cruzamos as variáveis que criamos, no caso, bugs e horas. A Figura a seguir apresenta a tabela de resultado da nossa regressão:

Figura 2 – Tabela de resultado

Fonte: Elaborado pelo autor (2023)

### Interpretação da Tabela de Resultados:

1. **Estimativas (*Estimate*):** você verá o intercepto ('(*Intercept*)') e o coeficiente da variável independente ('horas'). O intercepto indica o valor previsto de 'bugs' quando 'horas' é zero. O coeficiente de 'horas' mostra como a quantidade de 'bugs' é esperada para mudar com cada hora adicional de desenvolvimento.
2. **Valor-p (Pr(>|t|)):** este valor indica a probabilidade de observar um efeito tão extremo quanto o que o modelo encontrou, assumindo que não há efeito (hipótese nula). Um valor-p baixo (geralmente < 0.05) sugere que a relação observada entre as variáveis é estatisticamente significativa, logo, a relação prevista no modelo acontece.
3. **R-squared**: representa o coeficiente de determinação e mede a proporção da variação na variável dependente que é explicada pela variável independente no modelo de regressão (Wickham et al., 2023). Um R- squared de 1 indica que o modelo explica toda a variação na variável dependente, enquanto um valor mais baixo sugere uma menor proporção de variação explicada. No entanto, o R-squared tem uma limitação

importante: tende a aumentar à medida que mais variáveis independentes são adicionadas ao modelo, independentemente se essas variáveis realmente melhorarem o modelo podendo levar a uma interpretação equivocada de que o modelo está se tornando melhor com a adição de mais variáveis, mesmo quando não são úteis. Dessa forma, entender o conceito de Adjusted R-squared, que ajusta o R-squared para o número de variáveis no modelo é importante pois incorpora um termo de penalidade que diminui o valor quando variáveis irrelevantes são adicionadas ao modelo (Favero et al., 2023; Morettin & Singer, 2022). Dessa forma, o Adjusted R-squared pode diminuir se uma variável que não contribui significativamente para a explicação da variável dependente for incluída. Em suma, o Adjusted R- squared é uma medida mais robusta para modelos com múltiplas variáveis, pois considera tanto o número de variáveis quanto o ajuste do modelo aos dados. Portanto, ao avaliar a qualidade de um modelo de regressão, especialmente um com várias variáveis, é preferível olhar para o Adjusted R-squared em vez do R-squared simples. Cabe destacar que dificilmente encontraremos o valor 1, afinal, não conseguiremos captar todas as variáveis necessários para o modelo.

4. **F-statistic e seu valor-p correspondente:** a estatística F e o valor-p associado testam se há uma relação estatisticamente significativa entre a variável dependente e a variável independente no modelo. Um valor-p baixo aqui (geralmente < 0.05) indica que o modelo é estatisticamente significativo, ou seja, é improvável que os resultados sejam devido ao acaso. É importante lembrar que enquanto a tabela de regressão fornece informações
sobre a relação entre as variáveis, a interpretação deve considerar o contexto dos dados e outras possíveis variáveis que não estão incluídas no modelo. A regressão linear é uma ferramenta poderosa, mas também tem suas limitações e pressupostos que precisam ser considerados na análise dos resultados.

### Regressão Linear Múltipla em R

Agora, vamos expandir o exemplo anterior adicionando uma nova variável independente: a complexidade do código (medida em algum índice de complexidade).

*```R* *# Dados* *complexidade <- c(5, 7, 6, 9, 8, 7, 8, 10)*

*# Adicionando a nova variável ao dataframe* *dados$complexidade <- complexidade*

*# Realizando a regressão linear múltipla* *modelo_multiplo <- lm(bugs ~ horas + complexidade, data = dados)* *summary(modelo_multiplo)* ```

Código-fonte 2 – Regressão Linear Múltipla em R

Fonte: Elaborado pelo autor (2024)

### Interpretação dos Resultados:

- Como na regressão simples, observamos os coeficientes para cada variável independente que mostram como a quantidade de bugs é influenciada pelas horas de desenvolvimento e pela complexidade do código.
- O `R-squared` aumentou em comparação com a regressão simples, o que pode indicar que adicionar a complexidade do código fornece uma melhor explicação para a variação na quantidade de bugs.
- Os valores p para cada coeficiente ajudam a entender a significância estatística de cada variável no modelo.

### 1.2 Pressupostos da Regressão Linear

Vamos discutir os pressupostos da regressão linear e as técnicas de diagnóstico para validar esses pressupostos. A compreensão e verificação desses pressupostos são fundamentais para garantir a validade e confiabilidade dos modelos de regressão linear, especialmente em aplicações relacionadas à Engenharia de Software. A regressão linear baseia-se em vários pressupostos que precisam ser satisfeitos para que as conclusões do modelo sejam válidas incluindo:

1. **Linearidade:** a relação entre as variáveis independentes e a variável dependente deve ser linear. Isto significa que uma mudança em uma variável independente deve resultar em uma mudança proporcional na variável dependente.
2. **Independência dos Erros:** os erros (diferenças entre os valores observados e os valores previstos) devem ser independentes uns dos outros. A correlação entre erros pode levar a inferências incorretas.
3. **Homoscedasticidade:** a variância dos erros deve ser constante para todas as observações. Isso implica que a precisão do modelo é consistente em todos os níveis da variável independente.
4. **Normalidade dos Erros:** os erros devem ser distribuídos normalmente, especialmente importante para fazer inferências e calcular intervalos de confiança. A verificação desses pressupostos é realizada por meio de técnicas de
diagnóstico, incluindo:

- **Gráficos de Resíduos**: são usados para visualizar a distribuição dos erros e verificar a homoscedasticidade. Um padrão aleatório dos pontos sugere que os pressupostos de linearidade e homoscedasticidade estão sendo atendidos.
- **Testes de Normalidade:** testes como o de Shapiro-Wilk são utilizados para verificar a normalidade dos erros. A distribuição normal dos erros é uma indicação de que as inferências e previsões do modelo são válidas.

- **Gráficos Q-Q (Quantil-Quantil):** estes gráficos são uma ferramenta visual para avaliar se os erros seguem uma distribuição normal. Os dados são plotados em relação a uma distribuição normal teórica de tal forma que, se os dados forem distribuídos normalmente, formarão aproximadamente uma linha reta. Especialmente em projetos de Engenharia de Software, a verificação dos
pressupostos da regressão linear é essencial para garantir a precisão e confiabilidade das previsões e inferências feitas com base no modelo. Por exemplo, em um modelo que prediz a performance do software, a violação desses pressupostos pode levar a estimativas imprecisas, afetando a tomada de decisões e a otimização de recursos. Vamos ilustrar com um exemplo didático relacionado à engenharia de software os pressupostos discutidos. Suponha que estamos desenvolvendo um modelo de regressão linear para prever o tempo de carregamento de uma página web (variável dependente) com base no tamanho do conteúdo da página em megabytes (variável independente). Primeiro, coletamos dados que incluem o tamanho das páginas e os respectivos tempos de carregamento.

1. **Linearidade:** verificamos se o aumento no tamanho do conteúdo está associado a um aumento proporcional no tempo de carregamento. Isso pode ser visualizado com um gráfico de dispersão; esperamos ver uma relação linear aproximada entre as variáveis.
2. **Independência dos Erros:** investigamos se os erros (as diferenças entre os tempos de carregamento observados e os previstos pelo modelo) são independentes. Utilizamos testes estatísticos, como o teste de Durbin- Watson, para avaliar a independência dos erros.
3. **Homoscedasticidade:** procuramos uma variância constante nos erros. Isso é verificado por meio de um gráfico de resíduos, onde esperamos ver os pontos distribuídos aleatoriamente e sem formar padrões específicos ao longo do eixo horizontal (tamanho do conteúdo).
4. **Normalidade dos Erros:** realizamos testes, como o Shapiro-Wilk, e construímos um gráfico Q-Q para verificar se os erros seguem uma

distribuição normal. No gráfico Q-Q, os pontos devem alinhar-se aproximadamente com a linha diagonal. Ao aplicar esses pressupostos ao nosso exemplo, podemos garantir que o modelo de regressão linear desenvolvido é confiável e válido para prever o tempo de carregamento de páginas web com base no tamanho do conteúdo. Essa abordagem assegura que as inferências feitas a partir do modelo são sólidas e que as previsões são precisas, fundamentais para a otimização de websites e a melhoria da experiência do usuário. Para ilustrar os pressupostos da regressão linear em R, vamos criar um exemplo no contexto da engenharia de software. Suponhamos que estamos analisando a relação entre a complexidade do código (medida, por exemplo, pelo Índice de Complexidade Ciclomática) e o número de bugs encontrados em um software. Vamos gerar dados e aplicar as técnicas para verificar os pressupostos da regressão linear. Para uma melhor compreensão dos códigos vamos as interpretações:

1. **Preparação de Dados:** criamos dados representando a complexidade do código e o número de bugs associados.
2. **Modelagem de Regressão:** realizamos uma regressão linear simples com esses dados.
3. **Testando Linearidade**: usamos um gráfico de dispersão com a linha de regressão para avaliar visualmente se a relação parece linear. O gráfico de dispersão com a linha de regressão é uma ferramenta para avaliar
a relação entre duas variáveis em análise de regressão linear. No contexto de complexidade do código e número de bugs em software, este gráfico fornece insights específicos.

1. **Pontos no Gráfico:** cada ponto representa uma observação do conjunto de dados. Um ponto pode mostrar que, para um certo nível de complexidade do código, um número específico de bugs foi observado.
2. **Linha de Regressão:** a linha através dos pontos é a linha de regressão linear, representando a estimativa da relação linear entre complexidade do

código e número de bugs. Esta linha é determinada minimizando a soma dos quadrados das distâncias verticais dos pontos até a linha.

3. **Inclinação da Linha**: a inclinação da linha indica a relação entre as variáveis. Uma linha ascendente sugere uma relação positiva, indicando que o aumento da complexidade do código resulta em um aumento no número de bugs. Uma linha descendente indicaria uma relação negativa.
4. **Ajuste da Linha aos Dados:** a proximidade dos pontos à linha e sua distribuição indicam o quão bem o modelo de regressão linear se ajusta aos dados. Pontos próximos e uniformemente distribuídos sugerem um bom ajuste, enquanto uma dispersão ampla indica um ajuste menos preciso.
5. **Previsão:** a linha de regressão pode ser utilizada para prever o número esperado de bugs para um nível de complexidade não presente nos dados, encontrando o valor correspondente na linha de regressão para aquele nível de complexidade. O gráfico de dispersão com a linha de regressão, portanto, é uma
representação visual da relação entre as variáveis e ajuda na avaliação da adequação do modelo de regressão linear, além de elucidar a natureza da relação entre as variáveis no desenvolvimento de software.

### 1.3 Testando Independência dos Erros

O teste de Durbin-Watson avalia a independência dos erros. Valores próximos de 2 indicam independência. A independência dos erros é um pressuposto chave na regressão linear, implicando que os resíduos (erros) do modelo não devem ser correlacionados. O Teste de Durbin-Watson é uma ferramenta estatística usada para avaliar esse pressuposto. Aqui está como interpretar os resultados do Teste de Durbin-Watson:

1. **Objetivo do Teste:** é projetado para detectar a presença de autocorrelação (uma relação entre valores sequenciais) nos resíduos de uma análise de regressão.
2. **Valores do Teste:** o teste gera um valor que varia de 0 a 4.

- Um valor próximo de 2 sugere que não há autocorrelação nos resíduos.
- Valores significativamente menores que 2 indicam autocorrelação positiva. Isso significa que um valor de erro positivo provavelmente será seguido por outro valor de erro positivo.
- Valores significativamente maiores que 2 sugerem autocorrelação negativa, onde um valor de erro positivo provavelmente será seguido por um valor de erro negativo.
### 1.4 Interpretação para a Regressão Linear

- **Sem Autocorrelação (Valor ~2):** indica que os resíduos são independentes entre si, satisfazendo um dos pressupostos da regressão linear. Isso significa que o modelo é adequado e que as previsões feitas são confiáveis.
- **Autocorrelação Positiva (Valor <2):** pode indicar que o modelo está deixando de capturar alguma informação importante. Por exemplo, em um contexto de engenharia de software, isso pode acontecer se o modelo não levar em conta algum fator que influencia consistentemente o número de bugs de forma crescente ao longo do tempo.
- **Autocorrelação Negativa (Valor >2):** embora menos comum, uma autocorrelação negativa também pode indicar problemas no modelo, como uma variável independente que afeta os resíduos de maneira oscilante. Em resumo, o Teste de Durbin-Watson é um instrumento importante para
verificar a independência dos erros em um modelo de regressão linear, garantindo que o modelo seja confiável e suas previsões sejam válidas. A detecção de qualquer forma de autocorrelação pode exigir uma revisão no modelo ou uma investigação mais profunda das variáveis envolvidas.

### 1.5 Testando Homoscedasticidade

Um gráfico de resíduos vs valores ajustados ajudam a verificar se a variância dos erros é constante (homoscedasticidade).

A homoscedasticidade é um pressuposto importante na regressão linear, que afirma que os erros (ou resíduos) do modelo devem ter variância constante em relação às variáveis independentes. O gráfico de resíduos versus valores ajustados é uma ferramenta visual utilizada para verificar esse pressuposto. Aqui está como interpretá- lo:

1. **Criação do Gráfico:** este gráfico plota os resíduos (a diferença entre os valores observados e os valores previstos pelo modelo) no eixo vertical contra os valores ajustados (valores previstos) no eixo horizontal.
2. **Padrão dos Pontos:**
- **Homoscedasticidade (Variação Constante):** em um modelo ideal, os pontos no gráfico devem formar um padrão aleatório e sem forma específica ao redor da linha horizontal zero. Isso indicaria que a variância dos erros é constante em todos os níveis das variáveis independentes, satisfazendo o pressuposto de homoscedasticidade.
- **Heteroscedasticidade (Variação Não Constante):** se os resíduos exibirem padrões (como forma de funil ou forma em U), isso sugere que a variância dos erros varia com os valores ajustados, violando o pressuposto de homoscedasticidade. Por exemplo, se os resíduos se expandirem ou contraírem em um dos lados do gráfico, isso indica que os erros são maiores para determinados valores das variáveis independentes.
3. **Interpretação para Regressão Linear:**
- **Homoscedasticidade Confirmada:** isso indica que o modelo é bem especificado e os resultados da regressão são confiáveis. Significa que o modelo está tratando de forma igualmente precisa os dados em todo o espectro das variáveis independentes.
- **Heteroscedasticidade Detectada:** se houver evidência de heteroscedasticidade, isso pode afetar a confiabilidade das estimativas dos parâmetros e dos testes de hipóteses, pois os erros padrões podem estar incorretos. Em contextos como a engenharia de software, isso pode significar que o modelo de regressão pode não ser adequado para todos os níveis de, por exemplo, complexidade do código.

Em resumo, o gráfico de resíduos versus valores ajustados é uma ferramenta diagnóstica essencial para avaliar se um modelo de regressão linear satisfaz o pressuposto de homoscedasticidade. A identificação de padrões neste gráfico pode sinalizar a necessidade de modificar o modelo ou considerar transformações nas variáveis para melhorar a precisão e confiabilidade do modelo.

### 1.6 Testando Normalidade dos Erros

O gráfico Q-Q compara a distribuição dos resíduos com uma distribuição normal. Os pontos devem alinhar-se aproximadamente com a linha. O gráfico Q-Q (Quantil-Quantil) é uma ferramenta visual utilizada para avaliar se os erros (ou resíduos) de um modelo de regressão linear seguem uma distribuição normal, um pressuposto importante para muitas análises estatísticas, incluindo a regressão linear. Interpretação do Gráfico Q-Q:

1. **Criação do Gráfico:** no gráfico Q-Q, os quantis (ou pontos percentuais) dos resíduos do modelo são plotados em relação aos quantis de uma distribuição normal teórica. Se os resíduos seguem uma distribuição normal, os pontos no gráfico devem alinhar-se aproximadamente com a linha diagonal.
2. **Análise dos Pontos:**
- **Distribuição Normal:** se os resíduos estão distribuídos normalmente, os pontos no gráfico Q-Q devem cair ao longo de uma linha reta. Pequenos desvios podem ser normais, mas em geral, um alinhamento próximo à linha sugere que a normalidade dos erros foi atingida.
- **Desvios da Normalidade:** se os pontos desviam significativamente da linha diagonal, isso indica uma violação da normalidade. Por exemplo:
- **Pontos em um padrão em "S" ou curvado:** indicam uma distribuição dos resíduos que é mais pesada ou mais leve nas caudas do que a distribuição normal.

- **Pontos agrupados em uma extremidade do gráfico:** podem indicar uma distribuição de resíduos assimétrica.
3. **Implicações para a Regressão Linear:**
- **Normalidade Confirmada:** indica que os métodos estatísticos baseados na suposição de normalidade, como testes de hipóteses e intervalos de confiança, são apropriados e confiáveis.
- **Violação da Normalidade:** Se os resíduos não seguem uma distribuição normal, isso pode afetar a validade de alguns testes estatísticos aplicados aos coeficientes da regressão (Trevor et al., 2009). Isso é particularmente relevante para tamanhos de amostra pequenos, pois a regressão linear é menos sensível à violação da normalidade em amostras grandes. Em resumo, o gráfico Q-Q é uma ferramenta diagnóstica fundamental para
verificar a normalidade dos resíduos em um modelo de regressão linear. Avaliar corretamente a distribuição dos resíduos é essencial para garantir a precisão e confiabilidade das inferências estatísticas feitas a partir do modelo. Se a normalidade for violada, pode ser necessário considerar transformações de dados ou modelos estatísticos alternativos.

Resumo do Modelo: Oferece uma visão geral, incluindo estatísticas como R- squared e os p-values dos coeficientes.

### 1.7 Exemplo Completo

Suponhamos que estamos avaliando o impacto de horas de desenvolvimento (simples) e de complexidade do código (múltipla) sobre o número de bugs encontrados em um software.

*```R* *# Instalando e carregando pacotes necessários* *if (!require(ggplot2)) install.packages("ggplot2")* *if (!require(car)) install.packages("car")* *library(ggplot2)* *library(car)*

*# Dados fictícios* *horas <- c(10, 20, 30, 40, 50, 60, 70, 80) # Horas de desenvolvimento* *complexidade <- c(5, 3, 6, 7, 2, 8, 7, 4) # Complexidade do código* *bugs <- c(2, 5, 7, 9, 5, 11, 14, 15) # Número de bugs*

*# Criando um dataframe* *dados <- data.frame(horas, complexidade, bugs)*

*# Regressão Linear Simples* *modelo_simples <- lm(bugs ~ horas, data = dados)*

*# Regressão Linear Múltipla* *modelo_multiplo <- lm(bugs ~ horas + complexidade, data = dados)*

*# Resumo dos modelos* *summary(modelo_simples)* *summary(modelo_multiplo)*

### # Diagnóstico dos modelos

*# Verificação de Linearidade* *plot(dados$horas, dados$bugs)* *abline(modelo_simples, col = "red")*

*# Verificação de Homoscedasticidade* *par(mfrow=c(1,2))* *plot(modelo_simples$fitted.values, resid(modelo_simples))* *plot(modelo_multiplo$fitted.values, resid(modelo_multiplo))*

*# Verificação de Normalidade (Gráfico Q-Q)* *par(mfrow=c(1,2))* *qqPlot(modelo_simples, main = "Modelo Simples")* *qqPlot(modelo_multiplo, main = "Modelo Múltiplo")*

*# Teste de Independência (Durbin-Watson)* *dwtest(modelo_simples)* *dwtest(modelo_multiplo)* *```*

Código-fonte 3 – Regressões linear simples e múltipla em R

Fonte: Elaborado pelo autor (2024)

Este exemplo ilustra como realizar regressões linear simples e múltipla em R e como diagnosticar os pressupostos críticos para a validade desses modelos. A interpretação destes testes e gráficos ajuda a confirmar se o modelo de regressão é adequado e confiável para a análise pretendida.

### REFERÊNCIAS

CASELLA, G., & Berger, R. L. (2021). **Statistical inference.** Cengage Learning. FAVERO, L. P., Belfiore, P., & de Freitas Souza, R. (2023). **Data science, analytics** **and machine learning with R.** Academic Press. GELMAN, A., & Hill, J. (2006). **Data analysis using regression and** **multilevel/hierarchical models**. Cambridge university press. MORETTIN, P. A., & Singer, J. da M. (2022). **Estatística e ciência de dados**. TREVOR, H., Robert, T., & Jerome, F. (2009). **The elements of statistical learning:** **Data mining, inference, and prediction.** Spinger. WICKHAM, H., Çetinkaya-Rundel, M., & Grolemund, G. (2023). **R for data science.** O’Reilly Media, Inc.