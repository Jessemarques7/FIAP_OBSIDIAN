Listas Lineares Pilhas e Filas em Java

## A FANTÁSTICA FÁBRICA DE SOFTWARE

# LISTAS LINEARES PILHAS E FILAS EM JAVA

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Esquema de entrada de dados, processamento e saída de resultados...7

Figura 2 – Estrutura de uma lista linear do tipo PILHA............................................12

Figura 3 – Exemplo de PILHA de livros...................................................................13

Figura 4 – Estrutura de uma lista linear do tipo FILA...............................................13

Figura 5 – Exemplo de fila de pessoas em um banco.............................................14

Figura 6 – Estrutura de uma FILA usando vetor para implementação estática.......14

Figura 7 – Exemplo de ocupação da memória para alocar elementos de uma lista15

Figura 8 – Esquema de um nó que armazena um elemento de uma lista linear

encadeada................................................................................................................16

Figura 9 – Esquema de alocação de nós de uma lista linear encadeada................16

Figura 10 – Esquema de encadeamento de nós de uma lista linear encadeada....16

Figura 11 – Ponteiro lista indicando que lista linear está vazia................................18

Figura 12 – Esquema de alocação de novo nó e ponteiro lista indicando que lista

linear está vazia .......................................................................................................19

Figura 13 – Esquema inserção de valores no novo nó alocado e ponteiro lista

indicando que lista linear está vazia.........................................................................19

Figura 14 – Esquema da lista com um nó alocado..................................................20

Figura 15 – Esquema da lista com segundo nó alocado e inserido.........................21

Figura 16 – Esquema de tabuleiro para ensinar trajeto para um robô.....................32

Figura 17 – Algoritmo da operação INIT para pilha encadeada...............................35

Figura 18 – Estado da pilha executando a operação INIT.......................................35

Figura 19 – Algoritmo da operação IsEmpty pilha encadeada.................................35

Figura 20 – Algoritmo da operação PUSH pilha encadeada....................................36

Figura 21 – Esquema de alocação de novo nó na operação PUSH pilha encadeada

.................................................................................................................................36

Figura 22 – Algoritmo da operação TOP pilha encadeada......................................37

Figura 23 – Algoritmo da operação POP pilha encadeada......................................38

Figura 24 – Esquema de retirada do nó que está no topo com a operação POP()

pilha encadeada.......................................................................................................38

Figura 25 – Tela de saída da execução do programa que utiliza Pilha_INT............42

Figura 26 – Esquema do *loop* para inserção de dados pelo PUSH() na pilha

encadeada................................................................................................................43

Figura 27 – Esquema do *loop* para remoção de elemento pelo POP() na pilha

encadeada................................................................................................................44

Figura 28 – Exemplo de um esquema de Fila Encadeada......................................46

Figura 29 – Algoritmo da operação INIT para Fila Encadeada................................48

Figura 30 – Estado da fila executando a operação INIT..........................................48

Figura 31 – Algoritmo da operação IsEmpty para Fila Encadeada..........................48

Figura 32 – Algoritmo da operação ENQUEUE para Fila Encadeada.....................49

Figura 33 – Esquema de alocação de novo nó na operação ENQUEUE fila

encadeada................................................................................................................50

Figura 34 – Esquema de alocação de novo nó na operação ENQUEUE fila

encadeada................................................................................................................51

Figura 35 – Algoritmo da operação DEQUEUE para Fila Encadeada.....................52

Figura 36 – Esquema da operação DEQUEUE para Fila Encadeada.....................52

### LISTA DE QUADROS

Quadro 1 – Exemplo de sequência de operações sobre o tipo de dado PILHA e suas
ações........................................................................................................................31
Quadro 2 – Sequência de operações usando PILHA para armazenar pontos de
referência .................................................................................................................33

### LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Declaração do Nó de maneira estruturada...................................17
Código-fonte 2 – Classe No em Java.......................................................................17
Código-fonte 3 – Primeiro exemplo de construção de uma lista linear encadeada em
JAVA ........................................................................................................................18
Código-fonte 4 – Exemplo de construção de uma lista linear encadeada com 2 nós
em JAVA ..................................................................................................................20
Código-fonte 5 – Trecho de Programa para apresentação de todos os nós...........22
Código-fonte 6 – Declaração do Registro No de maneira estruturada....................34
Código-fonte 7 – Classe Pilha com classe NO aninhada.........................................34
Código-fonte 8 – Implementação de Pilha_INT com uso das operações em JAVA 41 Código-fonte 9 – Programa que converte valor da base 10 para binário escrito em
JAVA ........................................................................................................................45
Código-fonte 10 – Registro NO com a criação de duas referências........................47
Código-fonte 11 – Implementação de Fila_INT com uso das operações em JAVA 54 Código-fonte 12 – Programa que simula a fila de pacientes em consultório, escrito
em JAVA ..................................................................................................................57

### SUMÁRIO

1 LISTAS LINEARES PILHAS E FILAS EM JAVA................................................ 6

1.1 Representação de Informação em Sistemas Computacionais....................... 6
1.2 Tipos de Dados............................................................................................... 7
1.3 Tipos Abstratos de Dados versus Tipos “Concretos” de Dados..................... 8
2 ORGANIZANDO DADOS EM ESTRUTURAS DE LISTAS LINEARES............. 10

2.1 Entendendo o que são Listas Lineares........................................................... 10
2.2 Lista Linear Especial: Pilha............................................................................. 12
2.3 Lista Linear Especial: Fila............................................................................... 13
2.4 Como Construir Listas Lineares em Programas?........................................... 14
2.5 Lista Linear Encadeada................................................................................... 15
2.5.1 Lista Linear Encadeada em JAVA (Tipo Concreto de Dado)....................... 17
3 EXERCÍCIOS DE FIXAÇÃO 1 ........................................................................... 23

3.1 Laboratório de Estrutura de Dados................................................................. 30
3.2 Listas lineares especiais: pilhas encadeadas................................................. 30
3.3 Implementando o tipo de dado Pilha............................................................... 33
4 IMPLEMENTAÇÃO EM JAVA DA PILHA DE INTEIROS .................................. 39

4.1 Exemplo de uso do tipo de dado pilha............................................................ 44
4.2 Listas lineares especiais: filas encadeadas.................................................... 46
4.3 Implementando o tipo de dado Fila................................................................. 47
4.5 Implementação de FILA em JAVA.................................................................. 53
4.6 Exemplo de uso do FILA................................................................................. 55
4.7 Exercícios de Fixação 2.................................................................................. 57
REFERÊNCIAS..................................................................................................... 65

### 1 LISTAS LINEARES PILHAS E FILAS EM JAVA

Já começamos a estruturar os dados em Python. Que tal ver em Java agora? Antes, vamos rever alguns conceitos e explicitar a relevância das Listas lineares, Pilhas e Filas para que o código das variadas aplicações seja de alta performance. O objetivo aqui é criar novos tipos de dados. Para ilustrar, veja a situação: é muito comum termos uma impressora compartilhada com vários usuários, quando mandamos um arquivo para ser impresso, pode ser que tenha mais de um usuário fazendo a mesma coisa. Você já pensou em como elaborar um programa que controle o uso da impressora? Como garantir que caso tenha mandado seu arquivo primeiro, você seja o primeiro a ter seu arquivo impresso? Como guardar as informações dos usuários que enviaram arquivos para impressão enquanto o seu arquivo era impresso?

Neste capítulo, falaremos desse tipo de problema em relação ao qual teremos que criar novos tipos de dados a fim de armazenar uma coleção de elementos e que, além disso, se garanta algum tipo de ordenação, o que chamaremos de listas lineares. Antes, precisamos apresentar conceitos e formalidades necessários.

### 1.1 Representação de Informação em Sistemas Computacionais

Essencialmente, nesta fase será realizado o estudo sobre estruturas de dados, que consiste em aprender e desenvolver algoritmos que manipulam dados a fim processá-los e armazená-los em sistemas computacionais digitais (computadores).

É necessário, inicialmente, entender como as informações do mundo real podem ser processadas e armazenadas em computadores digitais. Para tanto, usaremos como exemplo de aplicação a previsão de tempo realizada computacionalmente. Em uma primeira etapa, deve-se partir dos cálculos que podem ser efetuados sem o uso de computadores e fazer a modelagem do problema para gerar algoritmo que possa ser implementado em alguma linguagem de programação (por exemplo, JAVA). Depois, devem ser obtidas medidas do mundo real, tais como, pressão, temperatura, umidade do ar, direção de vento predominante

etc., em vários locais, para que esses dados sejam usados no processamento a fim de obter informações sobre a probabilidade de chuva nas várias horas do dia. Assim, dizemos que dados são fornecidos para o processamento e os resultados obtidos do processamento são informações como mostra a Figura “Esquema de entrada de dados, processamento e saída de resultados”. Claro que informações geradas por um processamento podem se tornar dados para outro processamento.

Figura 1 – Esquema de entrada de dados, processamento e saída de resultados

Fonte: Elaborado pelo autor (2018)

Quando inserirmos dados em um computador para o processamento de alguma aplicação, devemos escolher um tipo de dado que seja mais adequado para representá-lo. Por exemplo, a temperatura na aplicação de previsão do tempo não poderia ser do tipo texto, mas, sim, do tipo número real para poderem ser realizados cálculos aritméticos sobre esses dados. Deste modo, um dos pontos principais na modelagem de uma aplicação para o processamento em um computador é definir como os dados vão ser representados no programa, sempre tendo como objetivo que o processamento seja realizado da melhor forma possível (o que depende dos interesses sobre a aplicação). O objetivo do estudo de estruturas de dados é fornecer novas formas de se tratar dados, visando ampliar a gama de tipos de aplicações que serão estudadas no decorrer do curso.

### 1.2 Tipos de Dados

Uma pergunta deve ser feita: como os dados e informações são representados dentro do computador? A resposta é: usando algum tipo de dado definido pela arquitetura do computador, ou melhor, do processador. Mas, o que é um tipo de dado?

São valores que podem ser assumidos. E operações que podem ser efetuadas.

### Por exemplo, tipo de dado inteiro:

- Valores que representam quantidades contáveis de objetos.
- Operações: soma, subtração, multiplicação, divisão e resto da divisão. Alguns tipos de dados são compreendidos diretamente pelo processador, ou
seja, na arquitetura interna do processador estão presentes unidades de aritmética que realizam as operações sobre esses tipos de dados. Esses tipos são ditos dados primitivos, normalmente, são números inteiros com ou sem sinal, reais e caracteres. Para poder facilitar o uso de dados por nossos programas, são definidos os tipos compostos de dados, também conhecidos como dados estruturados, que são compostos internamente por vários dados primitivos ou não. Exemplos desses tipos de dados já estudados: vetores, matrizes e registros (dados de tipos diferentes são agrupados em um dado do tipo registro).

### 1.3 Tipos Abstratos de Dados versus Tipos “Concretos” de Dados

No momento de modelar um problema (elaborar o algoritmo), é apenas necessário definir quais serão os tipos de dados que cada variável deverá ser declarada, mesmo sem saber com qual linguagem o algoritmo será implementado. Não se preocupar com qual tipo de dado será usado no momento da tradução para a linguagem de alto nível escolhida torna mais ampla a escolha, pois baseia-se na vida real e não nas limitações da vida digital.

Por exemplo: suponha que se queira armazenar em uma variável o número de veículos que passam por uma movimentada estrada durante o ano. No algoritmo, é escolhido o tipo de dado de número inteiro. Mas o tipo de dado inteiro quando definido pelo computador apresenta limitações em relação ao tipo de dado inteiro definido no mundo real, isso porque é necessário ter uma quantidade máxima de dígitos binários (bits) para representar valores. Tendo em vista que trabalhamos com computadores digitais, os valores devem todos ser representados na forma binária, assim, por exemplo, o número na base deve ser representado como 10100

(1x2 +0x2 +1x2 +0x2 +0x2) na base 2. Se um tipo de dado inteiro pudesse ter apenas 4 bits (dígitos binários), o número 20 não poderia ser representado.

Deve-se distinguir tipos abstratos de dados e tipos concretos de dados.

- **Tipos abstratos de dados (TAD)**: especificam as propriedades lógicas e matemáticas de um tipo de dados ou estrutura, tornando-se guias úteis para os programadores. Desta forma, um TAD não precisa levar em consideração como será o tipo de dado concreto que será usado no computador.
- **Tipos concretos de dados**: são aqueles escolhidos dentro das opções de tipos de dados oferecidos pela arquitetura do computador, ou seja, dentro das limitações inerentes do mundo digital. Na definição de um TAD, não é usual a preocupação com tempo, eficiência de
processamento ou limitações de espaço, que são problemas de implementação. Não vamos estudar todas as técnicas e notações de TADs, mas, sim, o uso de algumas delas em problemas de programação, com a finalidade de elaborarmos códigos que usem eficientemente os dados no processamento de aplicações.

### 2 ORGANIZANDO DADOS EM ESTRUTURAS DE LISTAS LINEARES

### 2.1 Entendendo o que são Listas Lineares

No dia a dia, temos a necessidade de agrupar dados que apresentem alguma relação e que precisamos lembrar. Normalmente, criamos listas como:

- Lista de compras para irmos ao supermercado.
- Lista de tarefas a serem realizadas no trabalho.
- Lista de convidados para uma festa etc. Em desenvolvimento de sistemas de computação, também precisamos de
listas. Exemplos:

- Lista de arquivos para serem impressos.
- Lista de solicitações de acesso para consulta de servidor de um banco de dados etc. Contudo, analisando as aplicações que usam listas em computação, podemos
observar que não basta criar um conjunto de elementos, precisamos, sim, definir uma ordem para que sejamos justos com os usuários que solicitaram algum serviço. Assim:

- Lista de arquivos para serem impressos: -Se vários usuários solicitam a impressão de arquivos, é justo que o primeiro que solicitou seja o primeiro a ser impresso.
- Lista de solicitações de acesso para a consulta de um banco de dados: -Se vários clientes de um banco solicitam o saldo, o atendimento deve atender ao primeiro a pedir. Portanto, fica claro que devemos criar listas nas quais possamos garantir algum
tipo de ordenação. Este tipo de lista é conhecido como lista linear.

Então, vamos primeiro defini-la formalmente e, em seguida, aprender como criar e utilizar esse tipo de lista.

**DEFINIÇÃO:** Uma lista linear é uma estrutura de dados que, além de armazenar vários valores de elementos, impõe que a posição de cada elemento deve respeitar algum tipo de ordem.

Por exemplo, em uma lista de arquivos que estão esperando para serem impressos por uma impressora compartilhada por vários usuários, deve ser respeitada a ordem cronológica de chegada de cada arquivo. Portanto, uma lista deve não apenas conter as informações de cada arquivo, mas também oferecer uma ordenação, de forma que sempre se saiba quem foi o primeiro a chegar, o segundo e assim por diante. Usando o formalismo adequado para o estudo de lista linear, define-se que é uma estrutura dinâmica caracterizada por uma sequência ordenada de elementos,
ordenada no sentido de sua posição relativa: E0, E1, E2 ,.... En-1, tal que:

- Existem n elementos na sequência.
- E0 é o primeiro elemento da sequência.
- En-1 é o último elemento da sequência.
- Para todo i e j entre 0 e n-1, se i < j, então Ei antecede Ej.
- Caso i = j -1, Ei é o antecessor de Ej e Ej é o sucessor de Ei. A característica principal de uma lista linear é o sentido de ordem unidirecional
dos elementos que a compõem. O critério usado para essa ordenação é bem genérico, podendo ser definido em função do problema que está sendo modelado. Dentre as diversas operações que podem ser realizadas com listas, temos:

- Ter acesso a um elemento qualquer da lista (acesso).
- Inserir um elemento em uma posição específica da lista (inserção).
- Remover um elemento em uma posição específica da lista (remoção).
- Combinar duas listas em apenas uma.
- Particionar (dividir) uma lista em duas listas.
- Determinar o total de elementos etc.

Considerando apenas as operações de acesso, inserção e remoção, podemos definir casos especiais que são, com muita frequência, encontrados na modelagem de problemas a serem resolvidos por computador. Esses casos especiais geram as seguintes listas lineares especiais: pilha e fila. A seguir, uma breve descrição de cada uma delas.

### 2.2 Lista Linear Especial: Pilha

Uma pilha (*stack*) é uma lista linear na qual as operações de inserção e de remoção são efetuadas apenas em uma extremidade, denominada topo da pilha. Estruturas deste tipo são conhecidas como LIFO (*last in first out* – último a entrar, primeiro a sair). A figura “Estrutura de uma lista linear do tipo PILHA" mostra uma representação de pilha.

Figura 2 – Estrutura de uma lista linear do tipo PILHA

Fonte: Elaborado pelo autor (2018)

Pilhas são usadas em aplicações em que é necessário que a ordem de saída dos elementos seja inversa à ordem de entrada.

Uma analogia, com um exemplo real, seria uma pilha de livros muito pesados. Cada livro deve ser empilhado (ser colocado sobre os outros), ou seja, colocado no

topo da pilha. E para desempilhar, como são muito pesados, deve ser retirado sempre o livro que estiver no topo da pilha de livros.

Figura 3 – Exemplo de PILHA de livros

Fonte: Elaborado pelo autor (2018)

### 2.3 Lista Linear Especial: Fila

Uma fila (*queue*) é uma lista linear na qual a operação de inserção é feita em uma extremidade denominada final da fila e a remoção é efetuada apenas na outra extremidade denominada início. Estruturas deste tipo são conhecidas como FIFO (*first* *in first out* – primeiro a entrar, primeiro a sair). A Figura “Estrutura de uma lista linear do tipo FILA” mostra uma representação de fila.

Figura 4 – Estrutura de uma lista linear do tipo FILA

Fonte: Elaborado pelo autor (2018)

Uma analogia bastante óbvia é a de uma fila de clientes em um caixa de uma lanchonete – clientes entram no final de fila e o caixa sempre retira a pessoa que está no início.

Figura 5 – Exemplo de fila de pessoas em um banco

Fonte: Google Imagens (2018)

### 2.4 Como Construir Listas Lineares em Programas?

Há duas formas de se implementar listas lineares:

- **Implementação estática:** é usado vetor para armazenar os elementos da lista, por exemplo, armazenar como elementos do vetor os nomes das pessoas que entraram na fila do banco, como mostra a figura “Estrutura de uma FILA usando vetor para implementação estática”. Por usar vetor, a ordenação é garantida pela posição do elemento dentro do vetor.
Figura 6 – Estrutura de uma FILA usando vetor para implementação estática

Fonte: Elaborado pelo autor (2018)

- **Implementação dinâmica:** deve-se criar espaço na memória para armazenar cada elemento da lista conforme a aplicação requer mais um elemento, isso é chamado de alocação dinâmica, aloca (reserva local) espaço na memória para um dado enquanto o programa está sendo executado (dinamicamente). Nessa fase, faremos apenas a implementação dinâmica, pois com o uso do
vetor para criar listas deve-se restringir o número de elementos, uma vez que na declaração sempre temos que determinar o número máximo de elementos. Além

disso, quando se deseja inserir ou remover um elemento em uma posição no meio da lista, são necessárias muitas operações de deslocamento de elementos dentro do vetor, algo que tem custo alto no tempo de execução das aplicações. Então, vamos seguir para a próxima seção para aprendermos como criar e tratar listas lineares dinâmicas.

### 2.5 Lista Linear Encadeada

Usando o conceito de lista linear que diz ser uma estrutura dinâmica caracterizada por uma sequência ordenada de elementos, quando elementos são alocados na memória principal, o que se pode obter pode ser algo como mostra a

Figura “Exemplo de ocupação da memória para alocar elementos de uma lista”. Pode-

se observar que os elementos estão fora de ordem e distribuídos de forma esparsa (espalhada).

Figura 7 – Exemplo de ocupação da memória para alocar elementos de uma lista

Fonte: Elaborado pelo autor (2018)

Portanto, para que se transforme em uma lista linear dinâmica é necessário que, cada elemento tenha a indicação (ponteiro) de onde se encontra o elemento que

é o seu sucessor. A razão disso é a necessidade de manter a ordem em que os elementos foram inseridos e, claro, a localização de cada um deles. Para que isto possa acontecer, cada elemento deve se tornar:

Figura 8 – Esquema de um nó que armazena um elementode uma lista linear encadeada

Fonte: Elaborado pelo autor (2018)

Como agora cada elemento da lista, além do dado, sempre terá a informação de localização do elemento sucessor, esse elemento passa a ser chamado de **nó** (*node* em inglês).

Para o exemplo da sequência de alocação de elemento, tem-se:

Figura 9 – Esquema de alocação de nós de uma lista linear encadeada

Fonte: Elaborado pelo autor (2018)

Uma forma diferente de representar a lista linear encadeada, ela é feita sabendo que ponteiros são sempre representados como setas que mostram uma área de memória. Neste caso, o ponteiro para o próximo de cada nó indica a área de memória que armazena um nó. A forma mais comum de representar o encadeamento de nós é apresentada na Figura “Esquema de encadeamento de nós de uma lista linear encadeada”:

Figura 10 – Esquema de encadeamento de nós de uma lista linear encadeada

Fonte: Elaborado pelo autor (2018)

Observe que o nó que tem dado Dado3 tem como ponteiro prox a indicação que não há nó sucessor. Essa indicação em algoritmo representada como NULO tem representação gráfica como apresentada na Figura “Esquema de encadeamento de nós de uma lista linear encadeada”. Com esta nova forma de representar uma lista, como fica a declaração de cada nó?

NO Inicio dado: tipo_do_elemento da lista prox: ponteiro para NO Fim Código-fonte 1 – Declaração do Nó de maneira estruturada

Fonte: Elaborado pelo autor (2018)

Observe que o NO tem como campos:

- O dado que será do tipo de dado a ser armazenado na lista.
- O ponteiro prox que aponta para o nó sucessor. Assim, o campo prox é um ponteiro para outro nó, ou seja, para outro registro nó. Esse tipo de declaração é dita recursiva. Agora vamos aprender como programar listas lineares usando em JAVA.
### 2.5.1 Lista Linear Encadeada em JAVA (Tipo Concreto de Dado)

Para mostrar como é feita a declaração de um nó de uma lista encadeada em JAVA, supõe-se que os elementos a serem armazenados sejam do tipo inteiro. O nó em JAVA precisa ser do tipo classe NO, pois deve ser composto pelo atributo dado e também pelo atributo prox (ponteiro que aponta para o próximo nó).

private static class No { public int dado; public No prox; } Código-fonte 2 – Classe No em Java

Fonte: Elaborado pelo autor (2018)

Vamos iniciar o estudo de listas lineares com um exemplo muito pequeno, apresentado a seguir:

### public class Lista_Encadeada_Simples {

//declaração do nó e dos atributos private static class NO { **public int** dado; **public** NO prox; }

**public static void** main(String[] args) { //inicia lista vazia atribuindo null ao ponteiro lista NO lista = **null**; System.***out***.println("Valor ponteiro lista= " + lista);

// um nó é alocado e é inserido na lista NO novo = **new** NO(); novo.dado=5; novo.prox = lista; lista = novo;

System.***out***.println("Atributos do nó apontado por lista= " + lista.dado +" "+lista.prox); } } Código-fonte 3 – Primeiro exemplo de construção de uma lista linear encadeada em JAVA

Fonte: Elaborado pelo autor (2018)

A variável lista declarada do tipo classe NO, quando a instanciamos, a classe NO é retornada uma referência ao objeto NO, portanto, a lista é considerada um ponteiro para NO. Em seguida, é atribuído à variável lista o valor null (constante 0). Representaremos essa atribuição conforme mostra a figura “Ponteiro lista indicando que lista linear está vazia”:

Figura 11 – Ponteiro lista indicando que lista linear está vazia

Fonte: Elaborado pelo autor (2018)

Essa representação será usada quando tivermos uma lista vazia, ou seja, quando o ponteiro que deve indicar para a lista que não tem nenhum nó referenciado. Para inserir um nó na lista linear, o programa prossegue, fazendo a alocação do nó e usando o ponteiro novo que mostra o NO alocado.

Figura 12 – Esquema de alocação de novo nó e ponteiro listaindicando que lista linear está vazia

Fonte: Elaborado pelo autor (2018)

Realizando a execução do próximo comando, novo.dado = 5, é atribuído ao atributo dado do NO apontado pelo ponteiro novo o valor 5.

Finalmente, com o comando novo.prox = lista, o ponteiro prox recebe o ponteiro lista. Quando isso acontece, dizemos que prox aponta para o mesmo lugar que o ponteiro lista, que nesse caso, indica para null, representando, assim, que não há elemento sucessor.

A Figura “Esquema inserção de valores no novo nó alocado e ponteiro lista indicando que lista linear está vazia”. apresenta uma representação desta etapa:

Figura 13 – Esquema inserção de valores no novo nó alocadoe ponteiro lista indicando que lista

linear está vazia

Fonte: Elaborado pelo autor (2018)

O programa encerra com o ponteiro lista recebendo o ponteiro novo, e, como acabamos de ver, isso significa que o ponteiro lista deixa de apontar para null e passa a indicar o mesmo nó apontado por novo. Como mostra a Figura “Esquema da lista com um nó alocado”.

Figura 14 – Esquema da lista com um nó alocado

Fonte: Elaborado pelo autor (2018)

Um exemplo com alocação de 2 nós em uma lista é apresentado no código “Exemplo de construção de uma lista linear encadeada com 2 nós em JAVA”:

### public class Lista_Simples_2_nos {

private static class NO { **public int** dado; **public** NO prox; }

### public static void main(String[] args) {

NO lista = **null**; System.***out***.println("Valor ponteiro lista= " + lista); **for**(**int** i =1; i<=2;i++) { NO novo = **new** NO(); novo.dado= i+4; novo.prox = lista; lista = novo; }

System.***out***.println("Dado do NO apontado por lista= "+lista.dado); System.***out***.println("Dado do NO apontado por prox " +lista.prox.dado); } } Código-fonte 4 – Exemplo de construção de uma lista linear encadeada com 2 nós em JAVA

Fonte: Elaborado pelo autor (2018)

Com a primeira iteração, a lista idêntica estaria como representada na Figura “Esquema da lista com um nó alocado”. Na segunda iteração, após criar um novo nó apontado por novo, é atribuído valor 6 como dado do nó, o ponteiro prox do novo nó passa a apontar para o mesmo nó que lista aponta. E, finalmente, lista passa a indicar o mesmo nó apontado por novo.

A figura “Esquema da lista com segundo nó alocado e inserido” mostra passo a passo o que acontece para a inserção do segundo nó da lista linear encadeada.

Figura 15 – Esquema da lista com segundo nó alocado e inserido

Fonte: Elaborado pelo autor (2018)

O programa termina apresentando os dados armazenados em cada um dos nós. Primeiro é exibido na tela de saída lista.dado, ou seja, o valor do dado do nó apontado por lista (valor 6). Em seguida, é exibido lista.prox.dado, observe que lista.prox é o ponteiro que aponta para nó sucessor, isto é, é selecionado o nó que tem como dado o valor 5. Para finalizar nosso primeiro contato com listas lineares encadeadas, vamos pensar em como apresentar os nós de uma lista quando ela possui mais do que 2 elementos. Para fazer isso, devemos entender que o ponteiro que estamos chamando de lista deve sempre apontar para o nó que, a partir dele, temos acesso a todo o encadeamento de nós. Portanto, o ponteiro lista não pode ser movido.

Então, como percorrer uma lista inteira, com muitos nós, para apresentar cada um dos seus dados? Simples! Basta que usemos um ponteiro auxiliar, que chamaremos aqui de aux. O ponteiro aux deve iniciar indicando o nó apontado por lista e, depois de exibir na tela de saída o dado, o ponteiro aux deve passar a apontar o nó sucessor (aux.prox). O trecho de programa a seguir apresenta a solução com o uso do ponteiro aux.

...

|aux|=lista;|
|---|---|
|while|(aux!=null) { System.out.println("Dado do NO apontado por prox "|
||aux|

+aux.dado); = aux.prox; } Código-fonte 5 – Trecho de Programa para apresentação de todos os nós de uma lista linear encadeada em JAVA

Fonte: Elaborado pelo autor (2018)

Com esse conhecimento básico sobre listas lineares encadeadas, vamos praticar a implementação e a manipulação de listas, construindo, também, listas encadeadas especiais: Pilha e Fila. Então, vamos seguir para essa nova etapa, pois exercitar é sempre muito bom e necessário.

### 3 EXERCÍCIOS DE FIXAÇÃO 1

1. Suponha a entrada da seguinte sequência de elementos 1,2,3,4,5 em uma lista linear especial. Qual será a ordem de retirada se a lista especial for uma:
(a) Fila 1,2,3,4,5
(b) Pilha 5,4,3,2,1
2. Suponha um vetor organizado como lista linear com ordenação crescente de seus elementos e um novo valor a ser inserido, como mostra a figura a seguir. Explique o que deve acontecer para a inserção do valor 18 e elabore um pequeno algoritmo para realizar essa inserção.
Resposta: int valor = 18; int i, j, n=9; //procura posição para inserir i=0; while ((valor > vetor[i]) && (i<n)) i++; //trecho identifica valor 18 deve ser inserido posição 2 //conta mais um elemento que será inserido n= n+1; /*desloca cada elemento do vetor para uma posição à frente até posição 2*/ for (j=n; j>i; j--) vetor[j] = vetor[j-1]; //insere o valor 18 na posição vetor[i] = valor;

3. Modifique o programa para que seja armazenado como dado de cada nó da lista um valor real (double).
### public class Lista_Simples_2_nos {

private static class NO { **public int** dado; **public** NO prox; }

### public static void main(String[] args) {

NO lista = **null**; System.***out***.println("Valor ponteiro lista= " + lista); **for**(**int** i =1; i<=2;i++) { NO novo = **new** NO(); novo.dado= i+4; novo.prox = lista; lista = novo; }

System.***out***.println("Dado do NO apontado por lista= "+lista.dado); System.***out***.println("Dado do NO apontado por prox " +lista.prox.dado); } }

Resposta:

### public class Lista_Simples_2_nos {

private static class NO { public double dado; **public** NO prox; }

### public static void main(String[] args) {

NO lista = **null**; System.***out***.println("Valor ponteiro lista= " + lista); **for**(**int** i =1; i<=2;i++) { NO novo = **new** NO(); novo.dado= i+4.5; novo.prox = lista; lista = novo; }

System.***out***.println("Dado do NO apontado por lista= "+lista.dado); System.***out***.println("Dado do NO apontado por prox " +lista.prox.dado); } }

4. Desenhe o esquema gráfico da lista gerada pelo programa:
### public class Lista_Simples_exercicio7 {

privatestaticclass NO { public int dado; **public** NO prox; }

### public static void main(String[] args) {

NO lista = **null**; System.***out***.println("Valor ponteiro lista= " + lista);

NO novo1 = **new** NO(); novo1.dado= 2; novo1.prox = lista; lista = novo1;

NO novo2 = **new** NO(); novo2.dado= 5; novo2.prox = null; lista.prox = novo2; } } }

Resposta:

NO lista = **null**;

NO novo1 = **new** NO(); novo1.dado= 2; novo1.prox = lista; lista = novo1;

NO novo2 = **new** NO(); novo2.dado= 5; novo2.prox = null; lista.prox = novo2;

5. Desenhe o esquema gráfico da lista gerada pelo programa: **public class** Lista_Simples_exercicio8 { **private static class** NO {
**public double** dado; **public** NO prox; } **public static void** main(String[] args) { NO aux,aux2; NO lista = **null**; System.***out***.println("Valor ponteiro lista= " + lista); NO novo1 = **new** NO(); novo1.dado= 2; novo1.prox = lista; lista = novo1; NO novo2 = **new** NO(); novo2.dado= 7; novo2.prox = **null**; lista.prox = novo2; NO novo3 = **new** NO(); novo3.dado= 5; novo3.prox = lista; lista= novo3; aux = lista; lista = aux.prox; } }

Resposta:

6. Suponha uma lista linear encadeada apresentada abaixo. Declare a classe NO. Sabendo que lista, aux e aux2 são declaradas como NO, represente como ficaria a lista realizando as seguintes operações (os itens devem ocorrer na sequência em que são especificados).
aux = lista.prox; aux2 = aux.prox; lista.prox = aux2;

NO novo = new NO(); novo.dado = 4.5; novo.prox = null; aux2.prox = novo;

Resposta:

### 3.1 Laboratório de Estrutura de Dados

Já foi definido que uma lista linear é um conjunto de elementos ordenados. A ordem que deve ser seguida depende da aplicação. Por exemplo:

- A lista de presença de alunos em uma aula tem como critério de ordenação a ordem alfabética dos nomes dos alunos.
- A lista de clientes a serem atendidos em um banco deve ser ordenado pela ordem de chegada dos clientes. O estudo dos aspectos conceituais sobre listas lineares feito anteriormente,
apenas introduziu a base para que possamos agora criar listas lineares para serem usadas em aplicações reais.

Vamos começar por listas lineares especiais pilha e fila por elas serem de implementação mais simples. A estrutura fila, apesar de nos ser mais familiar, é um pouco mais trabalhosa de ser implementada, assim, vamos iniciar nossos estudos com a implementação e uso de pilha.

### 3.2 Listas lineares especiais: pilhas encadeadas

Já aprendemos que quando definimos um tipo de dado, estamos definindo, além dos valores que podem ser armazenados por esse tipo, também as operações que esses valores poderão sofrer. Desta forma, em relação aos valores que podem ser armazenados no tipo de dado PILHA: depende do tipo de dado que se deseja armazenar como elemento da pilha, o que depende da aplicação para qual estamos usando o tipo de dado pilha. Quanto às operações do tipo de dado PILHA, são definidas as seguintes operações:

- Básicas: -PUSH(P,v): armazena (empurra) na extremidade conhecida como topo da pilha P o elemento com valor v, aumentando o tamanho da pilha.

-POP(P,v): retira do topo da pilha P o elemento e armazena o valor do elemento em v, diminuindo a pilha.

-TOP(P,v) : lê o elemento que está no topo da pilha P e armazena o valor do elemento em v.

- Auxiliares:
### -INIT(P): inicia a pilha deixando-a vazia.

-IsEmpty (P): (traduzindo para o português: “está vazia?”) verifica se a pilha está vazia, retornando verdade se a pilha estiver vazia e falso, caso contrário.

-IsFull(P): (traduzindo para o português: “está cheia?”) verifica se a pilha está cheia, retornando verdade se estiver a pilha cheia e falso, caso contrário.

No quadro a seguir, são apresentados exemplos de realização de operações sobre uma pilha P, em que cada elemento armazena um valor inteiro.

Quadro 1 – Exemplo de sequência de operações sobre o tipo de dado PILHA e suas ações

Fonte: Elaborado pelo autor (2018)

Descrevendo, de forma resumida, a aplicação da execução das operações apresentadas no quadro:

- A operação INIT(P) faz com que a estrutura de dados pilha seja iniciada como vazia.

- A execução da operação PUSH(P,2) insere na pilha P que estava vazia o valor 2, que passa a ser o elemento que está no topo da pilha.
- A execução da operação PUSH(P,4) insere na pilha P que estava com elemento 2 o valor 4 que passa ser o elemento que está no topo da pilha.
- A operação TOP(P, v) faz a leitura do valor do elemento que está no topo da pilha P, porém a pilha não é alterada.
- A operação POP(P, v) faz retirada do elemento que está no topo da pilha P, neste caso o valor 4, a pilha diminui de tamanho. Como mencionado na seção em que descrevemos pilha, uma lista linear PILHA
é usada quando precisamos inverter a ordem de entrada dos elementos. Então vamos a um exemplo prático: suponha o seguinte tabuleiro com coordenadas [linha;coluna] conforme figura “Esquema de tabuleiro para ensinar trajeto para um robô”. O caminho destacado deve ser o trajeto a ser programado em um robô para que ele caminhe no tabuleiro até chegar a um determinado ponto dele; e depois, deve voltar ao ponto de onde partiu refazendo exatamente o mesmo trajeto. Assim:

- o caminho de ida deve ser: [1;1], [1;2],[2;2], [3;2],[3;3] e [3;4]
- o caminho de volta será: [3;4], [3;3], [3;2], [2;2], [1;2] e [1;1]
Figura 16 – Esquema de tabuleiro para ensinar trajeto para um robô

Fonte: Elaborado pelo autor (2018)

Para essa aplicação, teríamos que usar uma pilha, uma vez que o caminho de volta deve ser exatamente o inverso da ida. Assim, devemos executar as operações descritas no quadro a seguir no programa a ser instalado no robô.

Quadro 2 – Sequência de operações usando PILHA para armazenar pontos de referência

Fonte: FIAP (2018)

Agora que já conhecemos o que é pilha e suas operações, vamos então implementá-la em JAVA.

### 3.3 Implementando o tipo de dado Pilha

Para construirmos o tipo de dado pilha encadeada deve-se definir o nó, que armazena a informação a ser organizada como pilha e que agora precisa ter incluída a indicação do próximo elemento da pilha.

Apresentando primeiro na forma de um tipo abstrato de dado (TAD), ou seja, em algoritmo, a definição do nó seria:

Registro NO Inicio dado: do tipo_dos_elementos prox: ponteiro para registro NO Fim Código-fonte 6 – Declaração do Registro No de maneira estruturada

Fonte: Elaborado pelo autor 2018

Para implementar uma pilha, é preciso não apenas definir o nó que armazena cada elemento, mas também indicar a extremidade que representa o topo da pilha. Assim, já apresentando implementação do nó e do topo da pilha encadeada, da classe Pilha_INT temos o seguinte trecho de programa JAVA:

### public class Pilha_INT {

private static class NO{ **public int** dado; **public** NO prox; }

private static NO *topo*; ... Código-fonte 7 – Classe Pilha com classe NO aninhada.

Fonte: Elaborado pelo autor (2018)

Nessa declaração, o atributo dado do NO é do tipo inteiro (int), mas nos exemplos e exercícios em que usaremos Pilha vamos ter que adequar para o atributo dado poder armazenar, por exemplo, o nome de um aluno (string), um valor de preço (número real) ou mesmo um registro com atributos de um cliente. Definido o nó, agora vamos implementar cada operação lembrando que nosso objetivo é sempre definir como as operações serão implementadas de forma independente da linguagem de programação.

- **INIT** Lembrando que a pilha deve estar vazia no momento de sua criação. A função
INIT deve deixar a indicação que o topo da pilha não aponta para um nó, essa indicação depende da linguagem de programação utilizada. Em linguagem algorítmica, será definida uma constante denominada “NULO”, que indica que o topo

está apontando para nenhum nó. Desta forma, o algoritmo que representa a operação INIT é apresentado na figura “Algoritmo da operação INIT para pilha encadeada”.

Figura 17 – Algoritmo da operação INIT para pilha encadeada

Fonte: Elaborado pelo autor (2018)

Nesse momento, é importante já apresentar como é a representação esquemática do efeito da execução desse método que implementa a operação INIT.

Figura 18 – Estado da pilha executando a operação INIT

Fonte: Elaborado pelo autor (2018)

- **IsEmpty** Verifica se a pilha está vazia. Retornando verdade se estiver vazia, caso
contrário retorna falso. A figura a seguir apresenta o algoritmo dessa operação.

Figura 19 – Algoritmo da operação IsEmpty pilha encadeada

Fonte: Elaborado pelo autor (2018)

- **PUSH** Esta operação deve primeiro alocar mais um nó e em seguida “encaixar” esse
novo nó como o nó que fica no topo da pilha. A figura a seguir apresenta o algoritmo da operação PUSH.

Figura 20 – Algoritmo da operação PUSH pilha encadeada

Fonte: Elaborado pelo autor (2018)

A figura a seguir apresenta o esquema da execução dos comandos executados pela operação PUSH, supondo como estado inicial da pilha é que esteja vazia, e com a inserção de um novo nó. Suponha a operação PUSH (topo, 3).

Figura 21 – Esquema de alocação de novo nó na operação PUSH pilha encadeada

Fonte: Elaborado pelo autor (2018)

a) Supondo que a pilha está vazia, depois do ALOCA() o	nó está alocado e é
apontado por novo:

b) Como o novo nó passa a ser o topo da pilha este novo nó deve indicar que
seu sucessor é o local que era o topo da pilha antes da inserção do novo nó (apontado por novo). Assim, o campo prox passa a apontar para o mesmo local que o ponteiro topo aponta, como a pilha estava vazia o campo prox recebe NULO. Em seguida o campo dado do novo nó recebe o valor 3 passado como parâmetro para o módulo PUSH.

c) Posicionando o topo para apontar a pilha em sua nova configuração,
lembre-se que na pilha o topo sempre deve apontar para o último elemento que foi inserido.

- **TOP** Esta operação retorna o valor do dado do nó que está no topo da pilha caso a
pilha não estiver vazia. O algoritmo a seguir apresenta o módulo TOP.

Figura 22 – Algoritmo da operação TOP pilha encadeada

Fonte: Elaborado pelo autor (2018)

- **POP** Esta operação deve considerar que só poderá retirar um nó se a pilha não
estiver vazia. No algoritmo a seguir, o módulo POP verifica se a pilha não está vazia utilizando a operação IsEmpty() que retorna verdade se a pilha estiver vazia.

Figura 23 – Algoritmo da operação POP pilha encadeada

Fonte: Elaborado pelo autor (2018)

Supondo a pilha que foi gerada na explicação da operação PUSH (que terminou com apenas um elemento com dado 3) e, em seguida, executando a operação POP(topo, elem) para exemplificar. A figura a seguir apresenta o esquema do nó e das alterações de ponteiros realizadas na operação POP.

a) Inicialmente a pilha está com apenas 1 nó e topo aponta para este.
b) Com a atribuição elem = topo.dado o valor 3 é atribuído parâmetro elem
e, em seguida, topo = topo.prox fazendo com que o ponteiro topo passe a apontar para o mesmo local onde o campo prox aponta, ou seja, para NULO.

c) Com a liberação da área do nó com dado 3 a configuração final da pilha é
que topo aponta para NULO.

Figura 24 – Esquema de retirada do nó que está no topo com a operação POP() pilha encadeada

Fonte: Elaborado pelo autor (2018)

### 4 IMPLEMENTAÇÃO EM JAVA DA PILHA DE INTEIROS

A partir da especificação do Tipo Abstrato de Dado (TAD) da pilha agora é hora de implementarmos. Usando JAVA para implementar nossa TAD Pilha_INT (como chamaremos a partir desse momento), a tipo de dado pilha torna-se então uma classe chamada de Pilha_INT, nessa temos a classe NO, o atributo topo e métodos para todas as operações necessárias para manipular a pilha. Observe código a seguir, que apresenta essa implementação, e em seguida, vamos fazer comentários sobre as adaptações necessárias para a construção do tipo concreto de dado na linguagem JAVA.

**import** java.util.*;

### public class Pilha_INT {

//definição do NO private static class NO{ **public int** dado; **public** NO prox; }

//definição do retornos dos métodos POP e TOP private static class Retorno{ **public int** item; public boolean ok; } //definição do ponteiro topo da pilha private static NO *topo*;

**public void** INIT() { *topo* = **null**; }

**public boolean** IsEmpty() { **return** *topo* == **null**; }

**public void** PUSH(**int** item) { NO novo = **new** NO(); novo.dado = item; novo.prox = *topo*; *topo* = novo; }

### public Retorno POP() {

Retorno saida = **new** Retorno(); **if**(!IsEmpty()) { saida.item = *topo*.dado; *topo* = *topo*.prox; saida.ok = **true**; } else saida.ok = **false**; **return** saida; }

**public** Retorno TOP() { Retorno saida = **new** Retorno(); **if**(!IsEmpty()) { saida.item = *topo*.dado; saida.ok = **true**; } else saida.ok = **false**; **return** saida; }

//Função main que exemplifica a utilização das operações sobre pilha **public static void** main(String[] args) {

Pilha_INT s = **new** Pilha_INT(); Scanner entrada = **new** Scanner(System.***in***);

//Declaração de variáveis necessárias para usar métodos da Pilha_INT **int** item; **int** opcao; Retorno res = **new** Retorno();

//inicia a pilha fazendo topo = null

s.INIT();
//invoca metodo TOP para obter dado do nó do topo da pilha res = s.TOP(); **if** (res.ok) System.***out***.println("Execução do TOP: "+ res.item); **else** System.***out***.println("Execução do TOP: pilha VAZIA");

//repetição para inserir elementos na pilha **do** { System.***out***.println("Digite valor inteiro para dado ");

item= entrada.nextInt();

s.PUSH(item); System.***out***.println("Digite 0 para encerrar empilhamento de
dados "); opcao=entrada.nextInt(); } **while** (opcao!= 0);

//invoca metodo TOP para obter dado do nó do topo da pilha

res = s.TOP(); **if** (res.ok) System.***out***.println("Execução do TOP: " + res.item);

//repetição para retirar e apresentar todos elementos da pilha

**do** { res = s.POP(); **if** (res.ok) System.***out***.println("Dado retirado: " + res.item); } **while** (res.ok); entrada.close(); } } Código-fonte 8 – Implementação de Pilha_INT com uso das operações em JAVA

Fonte: Elaborado pelo autor (2018)

Na main() é possível notar que foi necessário declarar algumas variáveis que são necessárias para utilização dos métodos. A única que merece comentário é a res, como os métodos TOP() e POP() podem ser invocados quando a pilha está vazia e se isso acontecer não há dado para ser retornado, torna-se preciso que, não apenas o valor do dado retorne, mas também se a operação efetuada foi um sucesso ou não. Assim, se a pilha não está vazia o dado pode ser retornado e está ok (*true*- é verdade que a operação foi um sucesso). Portanto, o tipo de retorno dos métodos TOP() e POP() foi alterado para o tipo Retorno, pois assim o dado e a situação ok ou não são retornados juntos.

A tela de saída da execução do programa é apresentada na figura Tela de saída da execução do programa que utiliza Pilha_INT e será usada para explicação do que ocorre com a execução do programa.

Figura 25 – Tela de saída da execução do programa que utiliza Pilha_INT

Fonte: Elaborado pelo autor (2018)

A pilha inicia sendo colocada no estado “vazia” usando o método **INIT().**

Logo após, foi feita a invocação do método **TOP(res)** e como a pilha está vazia é retornado o valor de ok é *false*, uma vez que não há nó inserido na pilha é apresentada na tela de saída a mensagem de “Execução do TOP: pilha VAZIA”. No programa os dados são inseridos na pilha fazendo uso de uma repetição que lê do teclado o valor da variável item e depois invoca o método **PUSH(item)** para inserir novo nó tendo o valor de item como campo dado. Supondo a execução apresentada na tela de saída seriam inseridos, nessa ordem, os valores de item 1, 2 e 3. A sequência de operações realizadas é apresentada na figura “Esquema do *loop* para inserção de dados pelo PUSH() na pilha encadeada, assim como na real execução do programa a pilha se encontra vazia antes de iniciar a construção *do..* *while*. Lembre-se de que os comandos que são efetuados dentro do método PUSH já foram descritos e esquematizados na figura “Esquema de alocação de novo nó na operação PUSH pilha encadeada”:

Figura 26 – Esquema do *loop* para inserção de dados pelo PUSH() na pilha encadeada

Fonte: Elaborado pelo autor (2018)

Continuando a execução do programa, mais uma vez foi feita a invocação do método **TOP(res)**, só que desta vez a pilha não está vazia. Desta forma, o atributo ok de res recebe do método o valor *true* e assim o valor do dado que está no topo da pilha é apresentado na tela de saída (res.item).

Finalmente, o programa termina com a retirada de todos os nós da pilha e apresentação dos dados contidos em cada nó. Para realizar essa etapa, mais uma vez foi utilizado res que recebe do método **POP(res)**os valores para os atributos ok (*true* no caso da pilha não vazia e nó removido e *false* caso contrário) e item que terá apenas valor válido (valor do dado que está no topo da pilha) no caso de ok = true**.** Sendo assim, a repetição *do.. while* fará com que POP seja executado até o momento em que a pilha estiver vazia. Observe na figura “Tela de saída da execução do programa que utiliza Pilha_INT” que os valores são retirados na ordem inversa em que foram inseridos, conforme o correto funcionamento de uma pilha (LIFO- último a entrar/ primeiro a sair).

O esquema da pilha em cada execução da operação POP é apresentado na figura a seguir:

Figura 27 – Esquema do *loop* para remoção de elemento pelo POP() na pilha encadeada

Fonte: Elaborado pelo autor (2018)

### 4.1 Exemplo de uso do tipo de dado pilha

Agora elaboramos as operações que manipulam pilha, temos que utilizá-las em uma possível aplicação, a fim de mostrar como as funções são utilizadas. Suponha o seguinte problema: a conversão de um número representado em decimal em binário. Apenas para recordar como essa conversão é feita suponha o valor 9 em decimal: 13 / 2 = 6 resto 1 6 / 2 = 3 resto 0

3 / 2 = 1 resto 1 1 / 2 = 0 resto 1 O valor na base 2 é obtido escrevendo o resto na ordem inversa em que foram obtidos, assim, na base em binário é que representa (1x2 +1x2 +0x2 +1x2).

Para construir o programa, é importante entender como a pilha nos auxiliará.

Lembre-se: pilha é usada para inverter a ordem em que os elementos foram inseridos. Desta forma, cada resto obtido é inserido na pilha e quando a divisão obtiver resultado da parte inteira 0 basta desempilhar todos os elementos da pilha. O programa para realizar a conversão de decimal para binário é apresentado a seguir. No código a seguir foram omitidos toda a especificação da classe Pilha_INT, pois é rigorosamente a mesma implementação apresentada no programa anterior.

### public static void main(String[] args) {

Pilha_INT s = **new** Pilha_INT(); Retorno res = **new** Retorno(); Scanner entrada = **new** Scanner(System.***in***); **int** resto, num;

//inicia a pilha fazendo topo = null

s.INIT(); System.***out***.print("Digite valor número na base 10: "); num = entrada.nextInt();
// fazendo divisões sucessivas e empilhando os valores do // resto até que num seja zero **while** (num > 0) { resto = num % 2;

s.PUSH(resto); num = num/2;
}

/* escrevendo o resto na ordem inversa que foram obtidos usando a propriedade LIFO da pilha*/ System.***out***.println("Numero em binario: "); **do** { res = s.POP(); **if** (res.ok) System.***out***.print(" "+ res.item); } **while** (res.ok); entrada.close(); } Código-fonte 9 – Programa que converte valor da base 10 para binário escrito em JAVA

Fonte: Elaborado pelo autor (2018)

### 4.2 Listas lineares especiais: filas encadeadas

Como vamos estudar apenas a implementação dinâmica, ou seja, os elementos da fila serão alocados dinamicamente, deve-se inicialmente definir o nó que será o elemento da fila. A declaração do nó é exatamente a mesma da pilha e da lista já estudadas, ou seja, cada nó é composto de 2 campos: dado (do tipo da informação que se deseja armazenar na fila) e ponteiro para próximo. A figura “Exemplo de um esquema de Fila Encadeada” apresenta um exemplo de esquema de uma fila encadeada com apenas 2 nós. Note que para manter as extremidades de início e final da fila é preciso agora ter 2 ponteiros auxiliares: ini (início da fila) e fim (final da fila). Assim, pela figura também podemos inferir que o nó com dado v1 foi o primeiro elemento que entrou na fila, uma vez que o ponteiro ini aponta para ele. Além disso, podemos ver que pelo ponteiro prox do nó com dado v1 que o nó com dado v2 foi o segundo inserido. Como a fila tem apenas 2 elementos, o nó com dado v2 é também o último elemento a entrar na fila por isso o ponteiro final está apontando para esse nó.

Figura 28 – Exemplo de um esquema de Fila Encadeada

Fonte: Elaborado pelo autor (2018)

Com a descrição feita até aqui podemos concluir que uma fila precisa dos seguintes componentes:

- O armazenamento de elementos.
- Ponteiro para início da fila (ini).
- Ponteiro para final da fila (fim). Portanto, definindo como TAD esses componentes, temos:

Registro NO Inicio dado: do tipo_dos_elementos prox: ponteiro para registro NO Fim ini,fim : ponteiro para registro NO Código-fonte 10 – Registro NO com a criação de duas referências

Fonte: Elaborado pelo autor (2018)

Agora vamos para fazer especificação de tipo de dado FILA:

- Os valores que poderão ser armazenados na fila depende do tipo de dado que a aplicação precisa armazenar.
- As operações necessárias para a manipulação da fila são: -ENQUEUE (fila,v): insere um elemento em apenas uma extremidade da fila, conhecida como final da fila. -DEQUEUE(fila,v): remove um elemento em apenas uma extremidade da fila, conhecida como início da fila. -FIRST(fila,v): lê o elemento que está no início da fila e armazena em v.
### -INIT(fila): inicia a fila deixando-a vazia.

-IsEmpty (fila): verifica se a fila está vazia, retornando verdade se estiver vazia e falso, caso contrário. Agora mãos à obra para elaborar as operações sobre fila encadeada. Sempre primeiro apresentando o tipo abstrato (TAD) e depois a implementação em linguagem JAVA.

### 4.3 Implementando o tipo de dado Fila

- **INIT** Lembrando que a fila deve estar vazia no momento de sua criação. A função
INIT deve deixar a indicação que os ponteiros de início e fim da fila não apontam para um nó. Para tanto, em linguagem algorítmica, os dois ponteiros devem receber (ou apontar) para NULO.

Assim, iniciar uma fila deixando-a na condição de fila vazia implica em fazer ini = fim = NULO.

Desta forma, o algoritmo que representa a operação INIT será como apresentado como na figura a seguir.

Figura 29 – Algoritmo da operação INIT para Fila Encadeada

Fonte: Elaborado pelo autor (2018)

A representação do efeito da execução da função INIT é apresentada na figura.

Figura 30 – Estado da fila executando a operação INIT

Fonte: Elaborado pelo autor (2018)

- **IsEmpty** Verifica se a fila está vazia. Retornando verdade se estiver vazia, caso contrário
retorna falso. Em algoritmo da operação IsEmpty é como apresentado na figura Algoritmo da operação IsEmpty para Fila Encadeada.

Figura 31 – Algoritmo da operação IsEmpty para Fila Encadeada

Fonte: Elaborado pelo autor (2018)

Observe que a fila é considerada vazia se estiver no estado em que é iniciada pela função INIT.

- **ENQUEUE (Insere na Fila)** Esta operação deve iniciar alocando um novo nó para ser inserido na fila,
depois armazenar um valor no campo dado do novo nó e, finalmente, “encaixar” o novo nó na posição correta e alterar os ponteiros necessários. Para o “encaixe”, devemos primeiro entender que quando inserimos um elemento na fila, esse sempre se torna o último, sendo assim, não tem elemento que o sucede e, portanto, o ponteiro prox desse nó deve apontar para NULO.

Além disso, perceba que existem duas situações distintas que devem ser analisadas para a inserção de um novo elemento:

- Se a fila estiver vazia, ambos os ponteiros de início e final da fila devem apontar para o mesmo nó.
- Caso contrário, apenas deve-se movimentar o ponteiro que aponta para o nó que está no final da fila.
Figura 32 – Algoritmo da operação ENQUEUE para Fila Encadeada

Fonte: Elaborado pelo autor (2018)
 A figura “Esquema de alocação de novo nó na operação ENQUEUE fila
encadeada” apresenta esquemas gráficos das etapas realizadas operação ENQUEUE. Supondo que o estado inicial da fila seja a que está vazia e, em seguida é efetuada a chamada da função ENQUEUE (ini, fim, 8).

Figura 33 – Esquema de alocação de novo nó na operação ENQUEUE fila encadeada

Fonte: Elaborado pelo autor (2018)

A descrição do passo a passo da inserção do novo nó:

a) A indicação de que a fila está vazia ocorre pelo estado em que se encontram
os ponteiros ini e fim. Depois de alocar o nó este é apontado por novo.

b) O campo dado recebe 8 e o campo prox do novo nó alocado recebe o
ponteiro NULO (uma vez que sempre o nó inserido será o último da fila, ou seja, sem sucessor).

c) Posiciona o ponteiro ini (uma vez que a fila está vazia) e o ponteiro fim
para apontar o novo nó alocado. Para entender bem todas as etapas realizadas na inserção de um novo nó, vamos supor que a operação ENQUEUE(ini, fim, 5) seja executada em seguida. Assim, a figura a seguir ilustra as operações realizadas.

Figura 34 – Esquema de alocação de novo nó na operação ENQUEUE fila encadeada

Fonte: Elaborado pelo autor (2018)

a) Iniciando com a alocação de um novo nó e a fila com estado deixado pelo
ENQUEUE anterior.

b) No novo nó campo dado recebe 5 e prox sempre recebe NULO. Verificando
que a fila não está mais vazia, o nó que estava no final da fila passa ter seu campo prox apontando para o mesmo local que o ponteiro novo aponta (ou seja, para o novo nó alocado), e depois fim passa apontar para o novo nó.

- **DEQUEUE (Retira Elemento da Fila)** Esta operação retira um elemento do início da fila se esta não estiver vazia.
Para tanto, outras condições devem ser verificadas. Quais? Vamos analisar agora.

- Verifica se fila está vazia, e se não estiver: -Se fila for composta por apenas 1 elemento: os ponteiros ini e fim devem ser alterados para NULO quando o elemento for retirado. -Caso tenha mais do que 1 elemento: o ponteiro ini é o único a ser alterado e deve apontar para o nó que se torna o primeiro da fila, ou seja, o nó sucessor do que está sendo retirado. Em linguagem algorítmica é apresentada na Figura 35“Algoritmo da operação
DEQUEUE para Fila Encadeada”.

Figura 35 – Algoritmo da operação DEQUEUE para Fila Encadeada

Fonte: Elaborado pelo autor (2018)

A figura “Esquema da operação DEQUEUE para Fila Encadeada” apresenta como a operação DEQUEUE atua sobre uma fila que inicialmente tem 3 elementos e que tem o nó apontado por ini retirado da fila alterando o parâmetro v recebendo o valor 8 e o módulo termina retornando verdade.

Figura 36 – Esquema da operação DEQUEUE para Fila Encadeada

Fonte: Elaborado pelo autor (2018)

- **FIRST** Essa operação lê o valor do dado do elemento que está no início da fila e
retorna pelo parâmetro v. Essa função é equivalente da função TOP de uma pilha, ou seja, apenas retorna o valor do dado do elemento que está no início da fila sem alterar a fila. Como exercício implemente essa função. Lembre-se de verificar se a fila não está vazia.

### 4.5 Implementação de FILA em JAVA

A implementação do tipo de dado FILA segue praticamente todas as considerações já descritas na implementação de pilha. Assim, poucas observações serão necessárias. O código a seguir apresenta a implementação do tipo concreto de dado Fila_INT com seus atributos e os métodos que implementam todas as operações do tipo abstrato de dado FILA.

### public class Fila_INT {

//definição nó da FILA private static class NO{ **public int** dado; **public** NO prox; }

//definição dos ponteiros ini e fim private static NO *ini*; private static NO *fim*;

private static class Retorno{ **public int** item; public boolean ok; }

**public void** INIT() { *ini* = **null**; *fim* = **null**; }

**public boolean** IsEmpty() { **return** (*ini* == **null** && *fim* == **null**); }

**public void** ENQUEUE(**int** item) { NO novo = **new** NO(); novo.dado = item; novo.prox = **null**; **if** (IsEmpty()) *ini* = novo; else *fim*.prox = novo; *fim* = novo; }

**public** Retorno DEQUEUE() { Retorno saida = **new** Retorno(); **if**(!IsEmpty()) { saida.item = *ini*.dado; *ini* = *ini*.prox; **if** (*ini* == **null**) *fim* = **null**; saida.ok = **true**; } else saida.ok = **false**; **return** saida; }

### public static void main(String[] args) {

//Instanciando o objeto fila Fila_INT fila = **new** Fila_INT();

Retorno resultado = **new** Retorno(); Scanner entrada = **new** Scanner(System.***in***); **int** item, opcao;

fila.INIT();

//repetição para inserir elementos na FILA **do** { System.***out***.print("Digite dado inteiro: "); item= entrada.nextInt(); fila.ENQUEUE(item); System.***out***.print("Digite 0 para encerrar inserção de dados "); opcao=entrada.nextInt(); }**while** (opcao!= 0);

// repetira elemento da FILA até que esta fique vazia **do** { resultado = fila.DEQUEUE(); **if** (resultado.ok) System.***out***.println("Dado retirado: " + resultado.item); } **while** (resultado.ok);

entrada.close(); }

} Código-fonte 11 – Implementação de Fila_INT com uso das operações em JAVA

Fonte: Elaborado pelo autor (2018)

### 4.6 Exemplo de uso do FILA

A aplicação mais óbvia do tipo de dado fila é sua utilização em situações cotidianas. O programa a seguir simula o atendimento de pacientes em um consultório que não trabalha com agenda de horário colocando os pacientes em uma fila por ordem de chegada. A simulação ocorre através de um menu no qual cada ação possível pode ser escolhida. Cada paciente para entrar na fila deve fornecer o seu nome. A fila terá como campo dado o nome (String) de cada paciente que entra no consultório e que será atendido.

**import** java.util.*; **import** java.io.BufferedReader; **import** java.io.IOException; **import** java.io.InputStreamReader;

### public class Fila_Paciente {

private static class NO{ **public** String dado; **public** NO prox; }

private static NO *ini*; private static NO *fim*;

private static class RetornoP{ **public** String item; public boolean ok; }

**public void** INIT() { *ini* = **null**; *fim* = **null**; }

**public boolean** IsEmpty() { **return** (*ini* == **null** && *fim* == **null**); }

**public void** ENQUEUE(String item) { NO novo = **new** NO(); novo.dado = item; novo.prox = **null**;

**if** (IsEmpty()) *ini* = novo; else *fim*.prox = novo; *fim* = novo; }

**public** RetornoP DEQUEUE() { RetornoP saida = **new** RetornoP(); **if**(!IsEmpty()) { saida.item = *ini*.dado; *ini* = *ini*.prox; **if** (*ini* == **null**) *fim* = **null**; saida.ok = **true**; } else saida.ok = **false**; **return** saida; }

**public static void** main(String[] args) **throws** IOException {

// Instacia a fila de pacientes Fila_Paciente fila = **new** Fila_Paciente(); RetornoP resultado = **new** RetornoP(); BufferedReader in = **new** BufferedReader(**new** InputStreamReader(System.***in***)); Scanner entrada = **new** Scanner(System.***in***);

**int** opcao;

// Fila inicia vazia fila.INIT();

// Menu para similar entrada e saída de pacientes em uma // fila em um consultório médico **do** { System.***out***.println("1 -Insere paciente na fila de espera "); System.***out***.println("2 -Chama cliente para atendimento "); System.***out***.println("3 -Sair -apenas se não houver mais cliente na fila "); opcao=entrada.nextInt(); **switch** (opcao) { **case** 1: System.***out***.println("Digite nome do paciente "); String item= in.readLine();

fila.ENQUEUE(item); **break**; **case** 2: resultado = fila.DEQUEUE(); **if** (resultado.ok) System.***out***.println("Cliente Chamado: "+ resultado.item); **break**; **case** 3: **if** (!fila.IsEmpty()) { opcao = 4; System.***out***.println("Não pode encerrar, pois há clientes na fila "); } **break**; default: System.***out***.println("Opção inválida "); } }**while** (opcao!=3); entrada.close(); } } Código-fonte 12 – Programa que simula a fila de pacientes em consultório, escrito em JAVA

Fonte: Elaborado pelo autor (2018)

### 4.7 Exercícios de Fixação 2

1. Sabendo que a pilha encontra-se como na figura a seguir:
(a) Faça o esquema gráfico da execução do POP(res).
(b) Faça o esquema gráfico da execução do PUSH(2).
Resposta:

2. Baseada na especificação da TAD pilha, faça o esquema gráfico do estado da pilha com a execução de cada operação e também apresente o que será apresentado na tela de saída pelo comando escreva(). INIT() PUSH(topo, 3); PUSH(topo, 6); POP(topo, x); PUSH(topo, 2); POP(topo, y); s = x + y; POP(topo, x); m = s * x; escreva(s, m, x, y); Resposta:

3. Crie uma pilha para armazenar dados do tipo caractere criando uma classe Pilha_CHAR. Resposta: Parte escrita em verde na resposta do exercício 4.

4. Utilizando a classe PILHA_CHAR do exercício anterior elabore um programa que use a pilha de caracteres para verificar se uma palavra. Exemplos de palíndromos: asa, arara, 1001, etc. Resposta: **import java.io.IOException;** **import java.util.*;** **public class PILHA_CHAR {** **private static class NO{ public char dado;**
**public NO prox;** **}** **private static NO topo;** **public boolean IsEmpty() { return topo == null;** **}** **public void PUSH(char item) {** **NO novo = new NO();** **novo.dado = item;** **novo.prox = topo;** **topo = novo;** **}** **public char POP() { char item = topo.dado;** **topo = topo.prox;** **return item;** **}** **private void mostra() {** **// TODO Auto-generated method stub** **NO aux = topo;** **while(aux!=null) {** **System.out.println(aux.dado);** **aux = aux.prox;** **}** **} public static void main(String[] args) throws IOException {** **// TODO Auto-generated method stub** **PILHA_CHAR s = new PILHA_CHAR();**

**Scanner entrada = new Scanner(System.in);** **char item ;** **int j=0;** **char comp[] = new char[10];** **System.out.println("Digite paralavra ");** **String nome = entrada.nextLine();**

**for(int i = 0; i < nome.length(); i++) { item= nome.charAt(i);** **comp[j] = item;** **j++;**

**s.PUSH(item);**
**}**

**s.mostra();** **boolean ok = true;** **j=0;** **while(!s.IsEmpty() && ok) { item = s.POP();** **if (comp[j]!= item) ok=false;** **j++;**
**} if (ok)** **System.out.println("é palindromo");** **else** **System.out.println("NAO é palindromo");** **entrada.close();** **}**

5. Implemente o método da operação FIRST da classe Fila_INT. Resposta: **public** Retorno FIRST() { Retorno saida = **new** Retorno(); **if**(!IsEmpty()) {
saida.item = *ini*.dado; saida.ok = **true**; } **else** saida.ok = **false**; **return** saida; }

6. Implemente um programa que simule a inserção e remoção de processos na fila de uso do processador, para tanto o programa deve ter um menu com as seguintes opções:
1. Submete processo: lê do teclado a identificação do processo (pid - valor inteiro) e insere na fila de processos;

2. Processa: retira da fila 1 processo (apresente o pid) e depois lê do teclado se este foi concluído.
- Se sim escreve na tela de saída mensagem de conclusão do processo (pid).
- Se não processo deve retornar ao final da fila.
3. Encerrar programa, permitido apenas se a fila estiver vazia. Resposta:
**import** java.util.*; **public class** FILA_PROCESSOS { **private static class** NO{ **public int** dado; **public** NO prox; } **private static** NO *ini*; **private static** NO *fim*; **private static class** Retorno{ **public int** item; **public boolean** ok; } **public void** INIT() { *ini* = **null**; *fim* = **null**; }

|public|boolean|IsEmpty() {||
|---|---|---|---|
|}|return|(ini == null|&& fim|
|public|void|ENQUEUE(int|item) {|
||NO novo novo.dado novo.prox if (IsEmpty())|= new = item; = null; ini = novo;|NO();|
||else fim = novo;|fim.prox|= novo;|
||}|||
|public|Retorno DEQUEUE() { Retorno saida if(!IsEmpty()) {|saida.item ini = ini.prox;|= new Retorno(); = ini.dado;|

== **null**);

**if** (*ini* == **null**) *fim* = **null**; saida.ok = **true**; } **else** saida.ok = **false**; **return** saida; } **public** Retorno FIRST() { Retorno saida = **new** Retorno(); **if**(!IsEmpty()) { saida.item = *ini*.dado; saida.ok = **true**; } **else** saida.ok = **false**; **return** saida; }

**public static void** main(String[] args) { // **TODO** Auto-generated method stub FILA_PROCESSOS fila = **new** FILA_PROCESSOS(); Retorno resultado = **new** Retorno(); Scanner entrada = **new** Scanner(System.***in***); **int** pid, op, resp; fila.INIT(); **do**{ System.***out***.println("1-inserir processo\n"); System.***out***.println("2-executar processo\n"); System.***out***.println("3-sair\n"); op = entrada.nextInt(); **switch**(op) { **case** 1: System.***out***.println("pid: "); pid = entrada.nextInt();; fila.ENQUEUE(pid); **break**; **case** 2: resultado = fila.DEQUEUE(); **if** (resultado.ok) { System.***out***.println("processo em execucao: "+ resultado.item); System.***out***.println("processo foi concluido? (1-sim/2-não):"); resp = entrada.nextInt(); **if** (resp==2) fila.ENQUEUE(resultado.item); **else** System.***out***.println("processo foi concluido\n" + resultado.item); } **break**; **case** 3: System.***out***.println("fim da execucao"); /*esvaziar a fila*/ resultado = fila.DEQUEUE();

**while** (resultado.ok) { System.***out***.println("processo finalizado: "+ resultado.item); resultado = fila.DEQUEUE(); } **break**; **default**: System.***out***.println("opcao invalida\n"); } }**while**(op!=3); entrada.close(); } }

### REFERÊNCIAS

ASCÊNCIO, A. F. G; ARAUJO, G. S. **Estruturas de Dados:** Algoritmos, Análise de Complexidade e Implementações em JAVA e C/C++. São Paulo: Pearson Prentice Hall, 2011. DEITEL, P. J.; DEITEL, H. M. **Java:** como programar. 8. ed. São Paulo: Pearson Prentice Hall, 2011. PEREIRA, S. L. **Estruturas de Dados Fundamentais**: Conceitos e Aplicações. São Paulo: Érica, 1996. TENEMBAUM, A. M. et al. **Estruturas de Dados usando C**. São Paulo: Makron Books, 1995.