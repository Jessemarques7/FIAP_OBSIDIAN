### Análise de complexidade

## A UM PASSO DO TÃO SONHADO FULL STACK

# ANÁLISE DE COMPLEXIDADE

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Comparativo de entre as funções f(n) e g(n) do exemplo ........................ 11

Figura 2 – Comparativo de entre as funções log n e C.............................................12

Figura 3 – Comparativo de entre as funções log n, n e n log n.................................13

Figura 4 – Comparativo de entre as funções n log n, n

2
e n² log n............................ 13

Figura 5 – Comparativo de entre as funções n² log n e n³........................................14

Figura 6 – Hierarquia de ordem de funções.............................................................. 15

### LISTA DE TABELA

Tabela 1 – Cálculo das parcelas e da função que descreve o número de operações

críticas do exemplo...................................................................................................9

### LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Código com trecho de programa para busca sequencial escrito em
JAVA......................................................................................................................... 8
Código-fonte 2 – Código com trecho de programa para busca binária escrito em
JAVA......................................................................................................................... 16

### SUMÁRIO

1 ANÁLISE DE COMPLEXIDADE.............................................................................6

1.1 Motivos para Analisar a Eficiência de Algoritmos................................................6
1.2 Como analisar a eficiência de algoritmos............................................................ 6
1.3 Notação Big O-O ( )........................................................................................... 10
1.4 Classes de Problemas e Funções de Complexidade..........................................16
1.5 Exercícios Propostos........................................................................................... 17
REFERÊNCIAS.........................................................................................................20

### 1 ANÁLISE DE COMPLEXIDADE

### 1.1 Motivos para Analisar a Eficiência de Algoritmos

Existe uma série de problemas reais que mesmo sendo processados computacionalmente são “críticos”, isto é, ou o tempo de execução é bastante elevado ou então requerem uma quantidade enorme de memória. Normalmente, essa classe de problemas é amplamente estudada e, quando possível, são apresentadas formas diferentes de solução. Assim, surgem alguns algoritmos diferentes cujo objetivo é resolver o mesmo problema. Quando nos deparamos com essa situação, surge a seguinte pergunta: qual, entre esses vários algoritmos, é o ideal para ser usado para resolver o meu específico problema? Como exemplo dessa situação, vamos citar os diferentes métodos que podem ser usados para efetuar a busca de informações contidas em um conjunto grande de registros. Como já visto, podemos usar os métodos de busca sequencial simples, busca binária ou busca indexada. Como as operações de acesso a um determinado registro dentro de um grande arquivo são comumente utilizadas em sistemas de informação, é claro que essa operação deve ser feita da forma mais rápida possível. Como escolher o melhor método? Para avaliarmos se um algoritmo é melhor do que outro, precisamos fazer uma comparação entre eles. Como realizar essa comparação? Quais parâmetros devem ser avaliados? Esse é o objetivo do que estudaremos agora, utilizando Java.

### 1.2 Como analisar a eficiência de algoritmos

Há dois aspectos de eficiência a serem considerados na medida de eficiência de programas: tempo requerido para o processamento e espaço de armazenamento em memória. Geralmente, a otimização de um aspecto é feita em detrimento do outro. Podemos pensar em mensurar o aspecto tempo em unidades reais de tempo, ou seja, fazendo a execução do programa e medindo o tempo requerido. Porém, essa avaliação pode ter grande variação em função de:

- Qual compilador foi utilizado para gerar o programa executável, pois cada compilador tem escolhas de como implementar cada tipo de construção de linguagem de alto nível e isso interfere de forma direta no tempo de processamento.
- Qual hardware (máquina) está sendo executado, há uma grande diferença de desempenho em função de configurações como quantidade de memória RAM, geração do processador, *clock* etc.
- O sistema operacional (SO) utilizado, pois ele também tem influência no tempo de execução, uma vez que é ele que gerencia o uso do processador pelos programas e também a ocupação e a troca de páginas (com dados e instruções do nosso programa) da memória RAM, sendo que cada SO utiliza algoritmos diferentes para realizar tais tarefas. Assim, a eficiência em relação ao tempo não deve ser feita baseada no tempo
de execução em uma determinada máquina. Inclusive, pode ocorrer de um método, pelo fato de o computador ter mais memória cache (interna do processador), ser mais rápido em uma máquina, mas não ser o melhor em outra. A forma mais usualmente utilizada é fazer a avaliação pelo número de operações significativas (também conhecidas por operações críticas) efetuadas em toda a execução do algoritmo. De forma mais objetiva possível as operações críticas são aquelas que são essenciais para realização da tarefa a que se propõe o algoritmo. Para melhor compreender o que se entende por operações significativas ou críticas, vamos usar como exemplo nos algoritmos de busca de um elemento com determinado valor em um vetor, as operações críticas seriam as operações de comparações entre a chave (valor procurado) e cada elemento do vetor. Já em algoritmos de ordenação dos elementos de um vetor, as operações significativas seriam além das comparações as movimentações de elementos. Normalmente, o que é interessante conhecer, supondo algoritmos de busca e ordenação de vetores, é a mudança na quantidade de tempo necessária para realizar o objetivo do algoritmo em função do tamanho do arquivo ou vetor. O tamanho do arquivo (ou vetor) sempre é referenciado em relação à quantidade **n** de registros que o compõem.

Devem ser analisados três tipos de casos: o pior, o melhor e o caso médio. O resultado dessa análise é, com frequência, uma equação dando o tempo médio ou o número de operações significativas, necessários para efetuar a ordenação ou busca em função do tamanho **n** do arquivo. Para melhor entendimento, considere o trecho de programa a seguir em que é feita a busca de uma chave em uma base de dados (em que a chave é chave primária, ou seja, não há valores de chaves repetidos).

int i = 0; int n = basededados.length; while (i < n && basededados[i] != chave) i++; Código-fonte 1 – Código com trecho de programa para busca sequencial escrito em JAVA

Fonte: Elaborado pelo autor (2019)

Esse trecho de programa utiliza o método de busca sequencial da chave no vetor. Para esse algoritmo, a operação significativa é a comparação entre a chave e o elemento do vetor. Observe que nessa abordagem não são levadas em consideração as operações ditas secundárias, como por exemplo, a manipulação do índice do vetor. Com relação à quantidade de vezes que a operação de comparação será realizada por esse programa, há três possíveis situações: Melhor caso: 1, quando a chave for encontrada como primeiro elemento. Pior caso: n, quando a chave for encontrada no último elemento. Caso médio: (n+1)/2, usando distribuição de probabilidades em que todos os elementos têm probabilidade igual de ter o valor da chave procurada, cálculo apresentado por Ziviani (1999). Um método para determinar as exigências de tempo de uma ordenação (classificação), em que as operações significativas são as comparações e as trocas de posição entre os elementos, é fazer uma análise matemática dos vários casos. Ocasionalmente essa análise torna-se complexa. Em um exemplo apresentado em Tenembaum (1995, p. 414) é feita a suposição de que tal análise matemática tenha sido aplicada sobre um determinado programa de ordenação e dela resulte a conclusão que o programa precisa de 0,01n + 10n unidades de tempo (operações críticas) para executar. É interessante observar

como cada parcela dessa soma influencia o resultado, o que é apresentado no quadro a seguir.

Tabela 1 – Cálculo das parcelas e da função que descreve o número de operações críticas do

exemplo

Fonte: Tenembaum (1995)

Para n pequeno, a parcela B domina a parcela A, pois a pequena diferença entre os valores de n não compensa a diferença entre fatores 0,01 e 10 que multiplicam n² e n, respectivamente. À medida que n aumenta, a diferença de n 2 e n aumenta com tanta rapidez que mais que compensa a diferença entre os fatores 0,01 e 10. Dessa forma, quando n é grande o termo n² domina a função tornando insignificante a contribuição da parcela B (10n) no resultado. Portanto, para n grande o tempo de ordenação do arquivo torna-se proporcional a n². Evidentemente, para valores pequenos de n, a ordenação pode apresentar um comportamento completamente diferente, uma situação que pode ser levada em consideração ao analisar sua eficiência. Contudo, devemos lembrar que a análise de eficiência é realmente necessária quando a execução do programa (algoritmo) é levada ao seu limite crítico. No nosso exemplo de ordenação de vetores, esse limite seria quando n torna-se muito grande.

No exemplo anterior, diz-se que de 0,01n² + 10n é “da ordem” da função n², pois com o aumento de n a ordem se torna proporcional a n². Utiliza-se a seguinte notação para representar essa proporcionalidade: O(n²). Diz-se da ordem de n². Essa notação é muito utilizada para analisar com que proporção varia o tempo ou número de operações críticas efetuadas, e dessa forma, ter alguma ideia da eficiência do algoritmo utilizado. Então, vamos estudar como utilizar essa notação.

### 1.3 Notação Big O-O ( )

Antes de iniciar a definição da notação big O, é necessário entendermos um termo utilizado por ela “comportamento assintótico”. **Definição:** Uma função f(n) **domina assintoticamente** outra função g(n), se existirem inteiros positivos **a** e **b** tais que: |g(n)| ≤ a * | f(n)|, para todo n ≥ b Para entender melhor vamos a um exemplo. Supondo que g(n)= n² + 100n e f(n)= n 2, tem-se que n² + 100n ≤ 2 n², para a=2. Analisando o gráfico apresentado na figura a seguir, é possível observar que para b =100 tem-se satisfeita a condição que nos permite afirmar que f(n) domina g(n), ou seja, f(n) passa ser sempre maior do que g(n).

Figura 1 – Comparativo de entre as funções f(n) e g(n) do exemplo

Fonte: Elaborado pelo autor (2019)

Agora podemos passar para a definição da notação O(), conhecida com ***big O***. Diz-se que f(n) é O(g(n)), lido como f(n) é da ordem de g(n), se f(n) **domina** **assintoticamente** a função g(n). Assim voltando ao exemplo que f(n)= n² + 100n e g(n)= n², para a=2 e b=100 tem-se satisfeita a condição para afirmar que f(n) é O(2n²), ou seja: f(n) é O(n²). Se f(n) for O(g(n)) ocasionalmente (n ≥ b) tornar-se-á permanentemente menor ou igual a algum múltiplo de g(n). Isso significa que f(n) está limitada por g(n) de cima para baixo, ou que f(n) é uma função menor que g(n). Outro modo, mais formal, é dizer que f(n) é assintoticamente limitada por g(n). Pela propriedade transitiva:

- se f(n) é O( g(n) ) e g(n) é O( h(n) ) então, f(n) é O(h(n)). Existem funções matemáticas que são referência na análise de eficiência de
algoritmos, com n, n², entre outras. Uma importante função de estudo de eficiência de algoritmo é a função logarítmica.

Lembrando que: se x=logm n então m x = n.

Exemplo: x=log 100 => 10 x = 100 => x=2 Como cada função logarítmica é da ordem de qualquer outra função logarítmica, normalmente, omite-se a base. Simplesmente diz-se que é da ordem de uma função logarítmica, ou O(log(n)). Segundo Ziviani (1999), algumas classes de problemas possuem as funções de complexidade (funções que descrevem o comportamento dos algoritmos), sendo elas: O(1), O(log n), O(n), O(n log n), O(n²), O(n³) e O(2 n ). Para entender a hierarquia das funções em termos de serem maiores que outras, vamos analisar o gráfico apresentado na Figura Comparativo de entre as funções log n e C. É possível verificar que a função constante 1 é assintoticamente limitada pelas funções log n, já que a partir de n=10 (foi usada função log₁₀ n para gerar o gráfico) a função constante é sempre limitada de cima para baixo pela função log n.

Figura 2 – Comparativo de entre as funções log n e C

Fonte: Elaborado pelo autor (2019)

Já pelo gráfico da Figura Comparativo de entre as funções log n, n e n log n é possível verificar que log n é assintoticamente limitada pelas funções n log n e n. E também que a função n é limitada pela função n log n.

Figura 3 – Comparativo de entre as funções log n, n e n log n

Fonte: Elaborado pelo autor (2019)

Também analisando mais outras funções no gráfico da Figura Comparativo de entre as funções n log n, n 2 e n² log n, concluímos que: a função n log n é assintoticamente limitada pelas funções n 2 log n e n², já a função n² é assintoticamente limitada pela n² log n.

Figura 4 – Comparativo de entre as funções n log n, n

2 e n² log n

Fonte: Elaborado pelo autor (2019)

Também podem ser feitas mais comparações com o gráfico da Figura Comparativo de entre as funções n² log n e n³. Nele é possível concluir que n² log n é

assintoticamente limitada por n k, para qualquer k maior que 2 (no gráfico foi usada a função n³).

Figura 5 – Comparativo de entre as funções n² log n e n³

Fonte: Elaborado pelo autor (2019)

Por meio dos gráficos apresentados nas figuras, pode-se concluir que é estabelecida uma hierarquia em que cada função é mais baixa (ou assintoticamente limitada) que a função seguinte: C, log n, n, n log n, n k, n k (log n), n k+1, d n

As funções que são O(n k ) são de ordem polinomial. Já as funções que são O(d n ) para d>1, mas não O(n k ) para qualquer k, são funções de ordem exponencial. As funções exponenciais são sempre muito maiores que as polinomiais. Segundo Tenembaum (1995), os seguintes fatos estabelecem uma hierarquia de ordem de funções de complexidade de algoritmos:

Figura 6 – Hierarquia de ordem de funções

Fonte: Tenembaum (1995)

Como nosso objetivo é saber se um método é mais eficiente do que outro ou outros, o uso dessas funções ajuda a criar uma classificação. Podemos comparar, à grosso modo, ao selo de consumo de energia de um equipamento elétrico, o selo com classificação A são mais econômicos dos que receberam selo com categoria B. Perceba um detalhe importante, nós não temos que testar cada aparelho. Assim, na computação quando estudamos a respeito de um algoritmo ou de um problema específico, em geral, é oferecida a sua classificação por exemplo, O(n²). Se tivermos um outro método da O(n log n) saberemos, sem testar que o segundo é mais eficiente do que o primeiro. Assim, sem testar podemos optar por alguns algoritmos que tem por esta classificação eficiência melhor do que outros.

### 1.4 Classes de Problemas e Funções de Complexidade

Agora que já conhecemos a hierarquia das funções que descrevem a complexidade de algoritmos, podemos analisar o significado em termos de comportamento dos algoritmos e suas eficiências.

- f(n) = O(1). O tempo de execução independe do tamanho n, são conhecidos como complexidade constante.
- f(n) = O(log n). Algoritmos da ordem de log n normalmente são aqueles em que o problema é resolvido transformando-os em problemas menores. Para citar um exemplo em que a complexidade é da ordem de log n, vamos analisar o código com o trecho de programa que realiza a busca de uma chave em um vetor usando o método de busca binária. Cada vez que a chave não é encontrada, o vetor analisado é dividido ao meio. Sendo assim, o número máximo de comparações realizadas deve ser log₂n. **int** i_baixo = 0; **int** i_medio = 0; **int** i_alto = n-1; **int** achou = 0; **int** posicao = -1; **while**( achou!= 1 && i_baixo <= i_alto) {
i_medio = (i_baixo + i_alto)/2; **if** (chaveproc== basededados[i_medio]) { posicao = i_medio; achou = 1; } **else** { **if** (chaveproc < basededados[i_medio]) i_alto = i_medio-1; **else** i_baixo = i_medio + 1; } } Código-fonte 2 – Código com trecho de programa para busca binária escrito em JAVA

Fonte: Elaborado pelo autor (2019)

- f(n) = O(n). São chamados de algoritmos de ordem linear. Esses problemas são aqueles em que o número de operações críticas executadas é dado pelo tamanho da entrada n. Se n dobrar, o tempo de execução do problema também dobra.

- f(n) = O(n log n). Assim como os algoritmos de O(log n), os algoritmos dessa classe têm como solução dividir o problema em problema menor até a solução. Esse tipo de complexidade é encontrado em algoritmos de ordenação.
- f(n) = O(n²). São chamados de algoritmos de ordem quadrática. Normalmente, esses problemas usam duas construções de repetição (loop) aninhadas. f(n) = O(2
n ). Os algoritmos dessa classe são chamados de complexidade exponencial. Pelo fato de funções exponenciais terem taxa de crescimento muito elevadas, essa classe de problema é considerada como “intratável”. Para exemplificar, supondo n = 10 o tempo de execução seria aproximadamente 1000, para n=100 o tempo seria

1.267.650.600.228.229.401.496.703.205.376.
Agora que você já sabe a importância de uma boa análise algorítmica, já dá para construir os melhores projetos de algoritmos daqui para frente. Ou seja, não basta apenas fazer com que os códigos funcionem, e sim que sejam também eficientes. Vamos em frente com alguns exercícios que vão ajudá-lo a deixar seus algoritmos mais eficientes.

### 1.5 Exercícios Propostos

Analise os códigos em relação à eficiência e, em seguida, responda:

a. Qual é a operação significativa ou crítica?
b. Qual o melhor caso?
c. Qual o pior caso?
d. Qual função da notação big O representa a função de complexidade?
1. Soma dos elementos de um vetor:

**int i;** **int soma = 0;** **for(i=0; i<n; i++) { soma = soma + vetor[i];** **}**

RESULTADO Operação significativa: **soma + vetor[i]**

Melhor caso e pior caso: são efetuadas **n** somas. Função de complexidade: O(n)

2. Procure um valor negativo entre os elementos de um vetor, parando assim que encontrar o primeiro: **int i=0;** **boolean achou = false;** **while(achou != true && i<n) { if (vetor[i]<0)**
**achou = true;** **i++;** **}**

RESULTADO Operação significativa: **vetor[i]<0**

Melhor caso: 1, encontra o valor negativo no primeiro elemento. Pior caso: são efetuadas **n** comparações (atinge fim do vetor). Função de complexidade: O(n)

3. Altera o valor de cada elemento de um valor somando os elementos do vetor que estão em posições posteriores (posições com índices maiores):

**int** i, j; **double novo_valor;** **for**(i=0; i<n; i++) { **novo_valor = vetor[i];** **for (j=i+1; j<n; j++)** **novo_valor =** vetor[j] + novo_valor; **vetor[i] = novo_valor;** }

RESULTADO Operação significativa: **vetor[j] + novo_valor**

Melhor caso e pior caso: 1° elemento: (n-1) operações 2° elemento: (n-2) operações 3° elemento: (n-3) operações ... (n-1)° elemento: 1 operação

### Função de complexidade: O(n²)

### REFERÊNCIAS

DEITEL, P. J.; DEITEL, H. M., **Java**: como programar. 8. ed. São Paulo: Pearson Prentice Hall, 2010. TENEMBAUM, A. M. et al. **Estruturas de Dados usando C.** São Paulo: Makron Books Ltda, 1995. ZIVIANI, N. **Projetos de Algoritmos**: com implmentações em Pascal e C. São Paulo: Pioneira, 1999.