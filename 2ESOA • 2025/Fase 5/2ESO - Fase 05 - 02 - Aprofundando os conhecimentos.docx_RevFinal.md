Aprofundando os conhecimentos em Data Science com R

## UTILIZANDO A PRÁTICA COM BASE NA TEORIA

# APROFUNDANDO OS CONHECIMENTOS EM DATA SCIENCE

# COM R

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Funções básicas para calcular medidas descritivas...................... 8
Código-fonte 2 – interpretação de intervalos de confiança e realização de testes de
hipóteses................................................................................................................... 10
Código-fonte 3 – Visualização dos dados................................................................. 11
Código-fonte 4 – Dados de tempo de execução....................................................... 13
Código-fonte 5 – Teste de Hipóteses........................................................................ 14

### SUMÁRIO

1 APROFUNDANDO OS CONHECIMENTOS EM DATA SCIENCE COM R........... 4

1.1 Definição e Fundamentos da Estatística............................................................. 5
1.2 Análise Descritiva de Dados com R.................................................................... 7
1.3 Análise Geral....................................................................................................... 7
1.4 Visualização dos Dados...................................................................................... 10
1.5 Estudo de Caso: Avaliação da Eficiência de um Novo Algoritmo em Engenharia
de Software............................................................................................................... 11

1.5.1 Parte 2: Teste de Hipóteses e Intervalo de Confiança..................................... 13
1.6 Tomada de Decisão............................................................................................ 14
REFERÊNCIAS......................................................................................................... 15

### 1 APROFUNDANDO OS CONHECIMENTOS EM DATA SCIENCE COM R

A estatística é uma disciplina que historicamente evoluiu do desejo de compreender e interpretar dados. Atualmente pode ser considerada uma pedra angular na era da tecnologia. Esta ciência, que se dedica à coleta, análise, interpretação e apresentação de dados, desempenha um papel crítico em praticamente todos os aspectos do mundo moderno, mais notavelmente no setor tecnológico. A relevância da estatística na tecnologia não se limita a um único domínio; permeia diversas áreas, desde a ciência de dados até a inteligência artificial, do desenvolvimento de software à análise de redes. No campo da tecnologia, a estatística é vital para a ciência de dados, uma disciplina que se concentra na extração de insights de grandes volumes de dados. Como Gelman e Hill (2006), a análise estatística é crucial para identificar padrões, fazer previsões e informar decisões em um mundo cada vez mais orientado por dados. Esta relevância é exemplificada na maneira como as empresas usam a análise estatística para entender o comportamento do consumidor, otimizar operações e prever tendências de mercado. Na inteligência artificial (IA) e no aprendizado de máquina (ML), a estatística manifesta-se de maneira ainda mais robusta. Algoritmos de ML, conforme explicado por Hastie et al. (2009), são essencialmente métodos estatísticos que aprendem padrões de dados e fazem previsões. Por exemplo, a estatística é utilizada no treinamento de modelos de IA para reconhecimento facial, onde grandes conjuntos de dados são analisados para identificar características faciais comuns e distintas. Já no desenvolvimento de software, a estatística ajuda a otimizar processos e a melhorar a eficiência dos sistemas. A análise estatística de bugs e falhas em softwares, por exemplo, pode levar a melhorias significativas na qualidade do produto final sendo fundamental um cenário onde softwares desempenham papéis críticos em quase todos os setores, desde saúde até finanças. Além disso, na análise de redes, especialmente em áreas como segurança cibernética e gerenciamento de tráfego de internet, a estatística é fundamental. Conforme descrito por Morettin e Singer (2022), a análise estatística de padrões de tráfego pode ajudar a identificar anomalias, prever falhas de rede e melhorar a segurança.

Dessa forma, a capacidade de interpretar corretamente dados estatísticos é uma habilidade inestimável no mundo tecnológico. Sem uma compreensão adequada da estatística, os profissionais podem facilmente interpretar erroneamente os dados, levando a conclusões errôneas. Esta compreensão é ainda mais crítica quando se considera o volume e a complexidade dos dados gerados no mundo digital atual. Exemplos práticos da aplicação da estatística na tecnologia são abundantes. No marketing digital, por exemplo, as empresas utilizam a análise estatística para segmentar clientes, personalizar campanhas e medir a eficácia de diferentes estratégias de marketing. No setor de saúde, a estatística é usada para analisar resultados de ensaios clínicos, melhorar diagnósticos e desenvolver tratamentos mais eficazes. Além disso, na área de redes sociais, a análise estatística de padrões de interação e compartilhamento de conteúdo pode fornecer insights valiosos sobre o comportamento do usuário, permitindo que as plataformas otimizem suas funcionalidades e interfaces.

### 1.1 Definição e Fundamentos da Estatística

A estatística é a ciência que se ocupa da coleta, análise, interpretação e apresentação de dados. Surgiu dos esforços humanos primitivos para contar e medir, evoluindo ao longo dos séculos para se tornar uma disciplina central em diversas áreas, notavelmente na tecnologia (Favero et al., 2023). Esta ciência tem suas raízes na antiga civilização, com registros dos egípcios e babilônios utilizando métodos básicos de contagem para organizar populações e recursos (Morettin & Singer, 2022). A formalização como uma disciplina científica começou no século XVII com o desenvolvimento da teoria de probabilidade por matemáticos como Blaise Pascal e Pierre de Fermat. Eles introduziram conceitos fundamentais para quantificar incerteza e variabilidade, elementos fundamentais na moderna análise de dados (Favero et al., 2023; Morettin & Singer, 2022). O século XIX viu avanços significativos com figuras como Francis Galton e Karl Pearson, que desenvolveram métodos gráficos e conceitos como correlação e regressão, essenciais para a análise de dados complexos (Wickham et al., 2023). Atualmente, a estatística é uma ferramenta indispensável na tecnologia, fornecendo métodos para transformar grandes quantidades de dados brutos em informações úteis. A estatística descritiva, com

medidas como média, mediana, moda, variância e desvio padrão, ajuda a resumir características de conjuntos de dados (Wickham et al., 2023). Estas ferramentas são vitais para entender as propriedades centrais e a dispersão dos dados. Na Engenharia de Software, conceitos de estatística descritiva como média, mediana, moda, variância e desvio padrão são fundamentais para analisar e entender dados relacionados ao desenvolvimento de software. A média, que representa o valor central de um conjunto de dados, pode ser usada para determinar o tempo médio de desenvolvimento de um novo recurso. A mediana, o valor do meio em um conjunto ordenado de números, pode indicar o tempo mediano de resposta a bugs, útil em distribuições com outliers. A moda é o valor mais frequente em um conjunto de dados, pode revelar o erro mais comum encontrado em testes de software. A variância e o desvio padrão, que medem a dispersão dos dados em torno da média, são úteis para entender a consistência no tempo de resposta do software ou na variabilidade dos esforços de codificação entre diferentes projetos. Essas medidas ajudam os engenheiros de software a identificar padrões, avaliar a eficiência dos processos e garantir a qualidade do produto final. Dessa forma, a estatística inferencial vai além, permitindo previsões e inferências sobre populações a partir de amostras. Conceitos como intervalos de confiança e testes de hipóteses são fundamentais para generalizar os resultados e tirar conclusões baseadas em dados amostrais (Casella & Berger, 2021). Em tecnologia, a estatística inferencial é usada em aplicações como previsão de tendências de mercado e avaliação de algoritmos. Logo, o papel da estatística é ainda mais evidente na ciência de dados e inteligência artificial. Na ciência de dados, é essencial para extrair padrões e insights de grandes volumes de dados, enquanto na IA, métodos estatísticos são usados para desenvolver algoritmos de aprendizado de máquina (Trevor et al., 2009). Os conceitos estatísticos de intervalos de confiança, testes de hipóteses, população e amostra são essenciais para fazer inferências e tomar decisões baseadas em dados. Intervalos de confiança fornecem uma faixa estimada na qual um parâmetro da população (como o tempo médio necessário para corrigir um bug) é provável que esteja considerando um determinado nível de confiança permitindo que engenheiros façam melhores previsões. Testes de hipóteses são usados para verificar a validade de uma suposição, como testar se uma nova ferramenta de

desenvolvimento melhora a eficiência do código em comparação com ferramentas existentes. O conceito de população refere-se ao conjunto completo de dados de interesse (por exemplo, todas as instâncias de falhas em um software), enquanto uma amostra é um subconjunto dessa população, usada para fazer inferências sobre a população total. Na Engenharia de Software, frequentemente trabalha-se com amostras devido à impraticabilidade de examinar cada instância ou elemento da população, como testar cada possível interação do usuário em um software. Estes conceitos são cruciais para tomar decisões fundamentadas e melhorar práticas e produtos na Engenharia de Software.

### 1.2 Análise Descritiva de Dados com R

A análise descritiva de dados é um passo fundamental na compreensão de qualquer conjunto de dados pois fornece uma visão geral dos dados, destacando tendências centrais, dispersão e a distribuição geral. A seguir será apresentada uma visão prática da análise descritiva de dados utilizando a linguagem R, começando com exemplos gerais e, em seguida, uma aplicação prática detalhada.

### 1.3 Análise Geral

Suponhamos que temos um conjunto de dados representando, por exemplo, as pontuações em um teste.

1. Cálculo da Média: a média é uma medida de tendência central, indicando o ponto médio dos dados.
2. Cálculo da Mediana: a mediana divide o conjunto de dados em duas metades iguais e é útil em distribuições assimétricas.
3. Cálculo do Desvio Padrão: o desvio padrão mede a quantidade de variação ou dispersão dos dados.

Agora, aplicamos esses conceitos a um conjunto de dados prático, e então, vamos supor que temos dados de vendas mensais de uma loja.

```R # Dados de vendas mensais vendas <-c(120, 150, 130, 170, 200, 180, 160, 190) # Calculando a média media_vendas <-mean(vendas) print(paste("Média de vendas:", media_vendas)) # Mostra a média das vendas # Calculando a mediana mediana_vendas <-median(vendas) print(paste("Mediana de vendas:", mediana_vendas)) # Mostra a mediana das vendas # Calculando o desvio padrão desvio_padrao_vendas <-sd(vendas) print(paste("Desvio padrão das vendas:", desvio_padrao_vendas)) # Mostra o desvio padrão das vendas ```

Código-fonte 1 – Funções básicas para calcular medidas descritivas

Fonte: Elaborado pelo autor (2023)

Neste exemplo em R, foram utilizadas as funções básicas para calcular medidas descritivas do conjunto de dados de vendas. A função `mean` calcula a média, `median` para a mediana, e `sd` para o desvio padrão. Estas funções são fundamentais na análise descritiva e oferecem uma visão rápida do comportamento dos dados. A análise descritiva de dados é um componente fundamental da análise de dados, fornecendo um entendimento do conjunto de dados em análise. Utilizando a linguagem R, podemos efetivamente resumir e visualizar dados, o que é essencial

para qualquer análise posterior, seja ela preditiva, inferencial ou para tomada de decisões baseadas em dados. Agora vamos criar um exemplo prático na área de engenharia de software para interpretar intervalos de confiança e realizar testes de hipóteses, utilizando a linguagem R. Suponha que uma empresa de software queira avaliar se a introdução de uma nova ferramenta de desenvolvimento aumenta a produtividade dos programadores. Para isso mede-se o número de linhas de código produzidas por hora por uma amostra de programadores antes e depois da introdução da ferramenta. Para essa análise usaremos o teste de hipóteses para determinar se há uma diferença significativa na produtividade antes e depois da introdução da ferramenta e calcular um intervalo de confiança para a diferença média no número de linhas de código produzidas.

```R # Dados simulados: linhas de código por hora antes e depois da introdução da ferramenta linhas_antes <-c(100, 105, 95, 110, 100, 90, 105, 95) linhas_depois <- c(120, 115, 110, 125, 130, 115, 120, 110) # Teste de hipóteses para verificar se há diferença significativa # H0: não há diferença (diferença média = 0) # H1: há uma diferença (diferença média ≠ 0) resultado_teste <-t.test(linhas_antes, linhas_depois, paired = TRUE) # Imprimindo o resultado do teste de hipóteses print(resultado_teste) # Calculando e imprimindo o intervalo de confiança # Intervalo de confiança para a diferença média intervalo_confianca <-resultado_teste$conf.int

print(paste("Intervalo de confiança para a diferença média:", intervalo_confianca[1], "a", intervalo_confianca[2])) ```

Código-fonte 2 – interpretação de intervalos de confiança e realização de testes de hipóteses

Fonte: Elaborado pelo autor (2024)

Interpretação:

- O teste `t.test` é aplicado aos dados, considerando um teste pareado, pois as medidas são feitas no mesmo grupo de programadores antes e depois da mudança.
- Se o valor-p (p-value) do teste for menor que o nível de significância (geralmente 0.05), rejeitamos a hipótese nula (H0), indicando que há uma diferença significativa de produtividade.
- O intervalo de confiança nos dá uma faixa estimada na qual a verdadeira diferença média no número de linhas de código produzidas por hora está, com um certo grau de confiança (geralmente 95%). Este exemplo ilustra como a linguagem R pode ser usada para realizar testes
de hipóteses e calcular intervalos de confiança, fornecendo *insights* valiosos na análise de dados em Engenharia de Software.

### 1.4 Visualização dos Dados

Além de cálculos numéricos, a visualização é uma parte importante da análise descritiva. Vamos criar um gráfico de barras para visualizar as vendas mensais.

```R # Carregando o pacote ggplot2 para visualização install.packages("ggplot2") library(ggplot2) # Criando um data frame para os dados de vendas dados_vendas <-data.frame(Mês = 1:8, Vendas = vendas) # Criando um gráfico de barras ggplot(dados_vendas, aes(x=Mês, y=Vendas)) + geom_bar(stat="identity", fill="blue") + ggtitle("Vendas Mensais") + xlab("Mês") + ylab("Vendas") ```

Código-fonte 3 – Visualização dos dados

Fonte: Elaborado pelo autor (2024)

Neste script, foi usado o `ggplot2`, um pacote para criar gráficos em R. O gráfico de barras criado oferece uma visualização clara das vendas mensais, facilitando a identificação de padrões ou tendências, como meses com desempenho de vendas acima ou abaixo da média.

### 1.5 Estudo de Caso: Avaliação da Eficiência de um Novo Algoritmo em Engenharia de Software

Uma empresa de desenvolvimento de software introduziu um novo algoritmo com o objetivo de otimizar o desempenho de um de seus produtos principais. Para avaliar a eficácia do algoritmo, são coletados dados sobre o tempo de execução do software (em milissegundos) antes e depois da implementação do algoritmo. O objetivo é usar a análise descritiva para entender a distribuição dos tempos de

execução e, em seguida, aplicar um teste de hipóteses para determinar se o novo algoritmo melhorou significativamente o desempenho. Parte 1: Análise Descritiva Vamos primeiro realizar uma análise descritiva dos tempos de execução do software antes e depois da implementação do algoritmo. Dados Simulados:

- Tempos de execução antes da implementação: 220, 210, 215, 210, 225, 220,
230, 215

- Tempos de execução após a implementação: 200, 195, 190, 198, 205, 200,
195, 190

```R # Dados de tempos de execução

|tempos_antes <-|c(220, 210, 215, 210, 225, 220, 230, 215)||
|---|---|---|
|tempos_depois <- c(200, 195, 190, 198, 205, 200, 195, 190)|||
|# Calculando medidas descritivas para "antes"|||
|media_antes <-|mean(tempos_antes)||
|mediana_antes <-|median(tempos_antes)||
|moda_antes <-|as.numeric(names(sort(table(tempos_antes),||
|variancia_antes <- desvio_padrao_antes <- # Calculando medidas descritivas para "depois"||var(tempos_antes)|
|media_depois <-|mean(tempos_depois)||
|mediana_depois <-||median(tempos_depois)|

### decreasing=TRUE)[1])) # Moda

sd(tempos_antes)

moda_depois <- as.numeric(names(sort(table(tempos_depois), decreasing=TRUE)[1])) # Moda variancia_depois <-var(tempos_depois) desvio_padrao_depois <-sd(tempos_depois) # Imprimindo os resultados print(paste("Antes -Média:", media_antes, "Mediana:", mediana_antes, "Moda:", moda_antes, "Variância:", variancia_antes, "Desvio Padrão:", desvio_padrao_antes)) print(paste("Depois -Média:", media_depois, "Mediana:", mediana_depois, "Moda:", moda_depois, "Variância:", variancia_depois, "Desvio Padrão:", desvio_padrao_depois))

```

Código-fonte 4 – Dados de tempo de execução

Fonte: Elaborado pelo autor (2024)

### 1.5.1 Parte 2: Teste de Hipóteses e Intervalo de Confiança

Agora realizaremos um teste de hipóteses para determinar se há uma diferença estatisticamente significativa nos tempos de execução antes e depois da implementação do algoritmo. Hipóteses:

- H0: Não há diferença nos tempos de execução (média dos tempos antes =
média dos tempos depois)

- H1: Há uma diferença (média dos tempos antes ≠ média dos tempos depois)

```R # Realizando o teste de hipóteses teste_hipotese <-t.test(tempos_antes, tempos_depois, alternative = "two.sided") # Imprimindo o resultado do teste de hipóteses print(teste_hipotese) # Calculando o intervalo de confiança para a diferença de médias intervalo_confianca <-teste_hipotese$conf.int print(paste("Intervalo de confiança para a diferença de médias:", intervalo_confianca[1], "a", intervalo_confianca[2])) ```

Código-fonte 5 – Teste de Hipóteses

Fonte: Elaborado pelo autor (2024)

### 1.6 Tomada de Decisão

- Se o valor-p (p-value) do teste de hipóteses for menor que o nível de significância (usualmente 0.05), rejeitamos a hipótese nula, indicando que o novo algoritmo teve um impacto significativo nos tempos de execução.
- O intervalo de confiança nos dá uma faixa estimada na qual a verdadeira diferença média nos tempos de execução está considerando um determinado nível de confiança. Este exemplo prático ilustra como combinar análise descritiva com testes
inferenciais para tomar decisões informadas em engenharia de software, demonstrando o impacto de mudanças como a introdução de um novo algoritmo no desempenho do produto.

### REFERÊNCIAS

CASELLA, G., & Berger, R. L. (2021). **Statistical inference**. Cengage Learning. FAVERO, L. P., Belfiore, P., & de Freitas Souza, R. (2023). **Data science, analytics** **and machine learning with R.** Academic Press. GELMAN, A., & Hill, J. (2006). **Data analysis using regression and** **multilevel/hierarchical models.** Cambridge university press. MORETTIN, P. A., & Singer, J. da M. (2022). **Estatística e ciência de dados.** TREVOR, H., Robert, T., & Jerome, F. (2009). **The elements of statistical learning:** **Data mining, inference, and prediction.** Spinger. WICKHAM, H., Çetinkaya-Rundel, M., & Grolemund, G. (2023). **R for data science**. O’Reilly Media, Inc.