### Toda regra tem exceção

## AGORA UM POUCO DE CIÊNCIA DE DADOS E MUITO CÓDIGO

# TODA REGRA TEM EXCEÇÃO

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – O sistema está sem conexão com o banco de dados, e agora?....... 7

Figura 2 – Exceção gerada durante a execução de um programa..................... 9

Figura 3 – Hierarquia de classes das Exceptions............................................. 10

Figura 4 – Resultado da execução do programa quando há uma exceção...... 13

### LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Classe em Java para ler um valor numérico........................... 8
Código-fonte 2 – Sintaxe do bloco try...catch.................................................... 12
Código-fonte 3 – Programa alterado para ter a exceção tratada...................... 13
Código-fonte 4 – Programa com diversas exceções em potencial................... 15
Código-fonte 5 – Programa com blocos catch para diferentes tipos de exceção18
Código-fonte 6 – Programa com uso do bloco finally........................................ 20
Código-fonte 7 – Exemplo de lançamento de exceção..................................... 21
Código-fonte 8 – Assinatura do método definindo o tipo da exceção que pode ser
lançada.............................................................................................................. 21
Código-fonte 9 – A classe Funcionario lança uma exceção do tipo Exception caso
o parâmetro passado para o método aumentarSalario seja negativo............... 23
Código-fonte 10 – Classe para testar o método aumentarSalario do funcionário.
.......................................................................................................................... 24
Código-fonte 11 – Exceção personalizada criada através da classe MinhaExcecao
.......................................................................................................................... 25
Código-fonte 12 – Lançamento de exceção do tipo MinhaExcecao................. 25
Código-fonte 13 – Detecção de exceção do tipo MinhaExcecao...................... 25
Código-fonte 14 – Implementando uma exceção específica............................ 26
Código-fonte 15 – Classe funcionário ajustado para utilizar a nova exceção... 28 Código-fonte 16 – Classe FuncionarioView ajustada para tratar os possíveis
problemas.......................................................................................................... 29
Código-fonte 17 – Exceção customizada para Estoque Insuficiente................ 31
Código-fonte 18 – Classe Produto implementada............................................. 34
Código-fonte 19 – Classe View implementada................................................. 36

### SUMÁRIO

1 TODA REGRA TEM EXCEÇÃO.............................................................................,5

1.1 Um programa bom é livre de erros?.....................................................................5
1.2 O que é uma exceção?....................................................................................... 7
1.3 Visualizando uma exceção na prática!................................................................ 8
1.4 Tipos de Exceções.............................................................................................. 9
1.5 O bloco try...catch! .............................................................................................. 11
1.5 Um mundo cheio de exceções!........................................................................... 14
1.6 O bloco finally!..................................................................................................... 19
1.7 Lançando exceções............................................................................................ 20
1.8 Criando Exceções personalizadas...................................................................... 24 DESAFIOS PARA FIXAÇÃO DO CONTEÚDO (NÃO
AVALIATIVOS............................................................................................................30
REFERÊNCIAS.........................................................................................................37

### 1 TODA REGRA TEM EXCEÇÃO

Exceções são utilizadas para construir softwares robustos e confiáveis. Elas fornecem aos desenvolvedores o mecanismo para definir, sinalizar e manipular condições excepcionais que podem ocorrer durante a execução de um programa. Ao capturar e lidar com exceções de forma apropriada, os programas podem responder de maneira controlada a situações imprevistas, melhorando a experiência do usuário e evitando falhas catastróficas. Por exemplo, ao desenvolver um sistema de gerenciamento de arquivos, é essencial lidar com exceções, como arquivos não encontrados ou permissões de acesso negadas, garantindo que o programa possa se recuperar dessas situações e continuar funcionando corretamente. Além disso, ao lançar exceções personalizadas, os desenvolvedores podem fornecer informações específicas sobre o problema encontrado, facilitando a depuração e manutenção do código. Outro exemplo comum é ao implementar um formulário de cadastro em um sistema, onde exceções podem ser usadas para lidar com inserções de dados errados pelo usuário, como tentativas de inserir letras em campos numéricos ou dados incompletos, garantindo que o programa forneça feedback adequado e guie o usuário na correção dos erros. Dessa forma, o uso adequado de exceções não só melhora a qualidade e confiabilidade do software, mas também contribui para uma melhor experiência do usuário e facilita o desenvolvimento e manutenção do código.

### 1.1 Um programa bom é livre de erros?

Uma pergunta comum entre desenvolvedores iniciantes e até mesmo experientes é se um programa bom é, por definição, livre de erros. A resposta curta é não. Mas como assim? Essa resposta requer uma explicação mais detalhada para ser totalmente compreendida. Erros em programação podem ser classificados em três tipos principais: erros de sintaxe, erros em tempo de execução (exceções), e erros lógicos. Um programa pode (e deve) ser livre de erros de sintaxe e, através de um tratamento de exceções

eficiente, pode gerenciar adequadamente erros em tempo de execução. No entanto, os erros lógicos podem ser mais difíceis de prever e eliminar completamente. Um programa de alta qualidade é caracterizado pela sua robustez e capacidade de lidar com situações inesperadas, um programa robusto é capaz de:

- Tratar exceções de maneira eficaz, garantindo que o programa possa se recuperar de falhas inesperadas sem interromper completamente sua execução.
- Validar entradas de usuário para evitar condições que possam causar falhas.
- “Logar” erros de forma que eles possam ser analisados e corrigidos. Imagine um cenário em que seu sistema está executando uma operação crítica
de inserção de dados em uma tabela do banco de dados, mas, devido a uma manutenção não programada ou uma falha inesperada no servidor do banco, a conexão é subitamente interrompida. Nessa situação, se o programa não estiver adequadamente preparado para lidar com tais interrupções, pode resultar em perda de dados críticos, comprometimento da integridade do banco de dados ou até mesmo falhas no sistema que afetam a experiência do usuário e a confiabilidade do software.

Figura 1 – O sistema está sem conexão com o banco de dados, e agora?

Fonte: Gerado por IA (2024)

Seria ótimo contar com um “if superpoderoso”, capaz de nos ajudar nessas situações, não é mesmo? Ainda bem que esse recurso existe e é o que vamos explorar neste capítulo: o poderoso mecanismo das exceções.

### 1.2 O que é uma exceção?

Você desenvolveu um programa com muito cuidado, mas durante sua execução, surge um problema e o programa é interrompido. Chamamos esse problema de exceção. Esse nome não é à toa: a exceção é um problema que *pode* *ocorrer*, mas não esperamos que ocorra com frequência. Exceções são eventos que interrompem o fluxo normal ou até mesmo a execução de um programa devido a ocorrências de erros durante sua execução. Uma exceção não tratada pode resultar no encerramento da execução do programa. O objetivo de implementar o tratamento de exceções é assegurar que nosso programa não pare ou finalize abruptamente diante de um problema, mas sim que

prossiga operando da maneira mais eficiente possível. Desenvolver programas que resistem a falhas é uma etapa crucial na criação de sistemas robustos e confiáveis.

### 1.3 Visualizando uma exceção na prática!

Vamos observar a classe abaixo, criada em Java:

import java.util.Scanner; public class ViewTratamentoExcecoes { public static void main(String[] args) { double valorDigitado; Scanner leitor = new Scanner(System.in);

System.out.println("Digite um valor numérico"); valorDigitado = leitor.nextDouble(); System.out.println("Finalizando o programa"); } } Código-fonte 1 – Classe em Java para ler um valor numérico

Fonte: Elaborado pelo autor (2024)

Essa classe é um alvo perfeito para que uma exceção ocorra. Quer ver só? Se executarmos essa classe e digitarmos um valor numérico quando for solicitado, o programa finalizará sem erros. Mas e se, eventualmente, alguém escrever um número e, acidentalmente, acrescentar uma letra ao lado?

Figura 2 – Exceção gerada durante a execução de um programa

Fonte: Elaborado pelo Autor (2024)

Aquilo que antes entendíamos como “o programa deu erro”, agora sabemos que se trata de uma exceção, ou seja: algo aconteceu durante a execução do programa que gerou um comportamento inesperado e levou o programa a ser encerrado antes da hora, note que a frase “Finalizando o programa”, que deveria ser impresso no final, não foi exibida porque o programa foi interrompido. Essa exceção ocorreu, pois o Scanner esperava receber um valor do tipo double e quando recebeu um texto (“10a”), não soube como lidar com aquele dado.

Essa é a importância de tratar a as exceções, para lidar com situações adversas e não parar a execução do programa de forma abrupta.

### 1.4 Tipos de Exceções

No Java, as exceções são representadas por classes e são divididas em categorias com base em como são tratadas pelo compilador e pelo programador, ou seja, cada tipo de problema é representado por uma classe específica. Essencialmente, existem dois tipos principais de exceções: Exceções Verificadas (Checked Exceptions) e Exceções Não Verificadas (Unchecked Exceptions), além dos Erros. Cada tipo tem seu papel e maneira de ser tratado dentro de uma aplicação. As exceções verificadas (checked) são aquelas que o compilador exige que sejam tratadas ou declaradas no método que as pode gerar. Elas são chamadas de

"verificadas" porque o compilador verifica durante a compilação para garantir que essas exceções sejam capturadas ou declaradas por meio de um bloco try-catch ou pela cláusula throws. Essas exceções geralmente indicam condições de erro que um programa bem projetado deve antecipar e estar preparado para tratar, como falhas na leitura de um arquivo ou na conexão com um banco de dados.

As exceções não verificadas (unchecked) não precisam ser explicitamente tratadas ou declaradas nos métodos. Elas são verificadas em tempo de execução, não em tempo de compilação. No exemplo acima, a exceção gerada foi InputMismatchException, que é do tipo não verificada, pois não obrigou o programador a tratar essa exceção. Os erros (error) são um tipo especial de condição que também é representado como uma classe no Java, mas eles são usados para situações graves que normalmente não podem ser tratadas pelos desenvolvedores. Exemplos incluem OutOfMemoryError e StackOverflowError. Esses não são considerados exceções em si, pois não são destinados a ser capturados ou tratados pelo programa; em vez disso, eles indicam problemas que estão além do controle do programador, como a exaustão dos recursos do sistema.

Figura 3 – Hierarquia de classes das Exceptions

Fonte: Elaborado pelo autor (2024)

Observe na figura a hierarquia das classes que representam as exceções no Java. No topo da hierarquia está a classe Throwable. Essa classe é a superclasse de todas as classes que representam exceções e possui duas subclasses diretas que

são importantes para diferenciar os tipos de problemas que podem ocorrer: Error e Exception. A classe Error representa problemas graves em uma aplicação e normalmente não são tratadas pelo desenvolvedor. Erros são usados para condições anormais que ocorrem na JVM (Java Virtual Machine) e indicam problemas sérios que geralmente estão fora do controle do programador. As classes OutOfMemoryError, StackOverflowError e LinkageError são filhas de Error e representam diferentes erros que podem ocorrer. A classe Exception também é uma subclasse direta de Throwable e é a categoria geral para todas as exceções em Java, que o desenvolvedor pode tratar. As exceções derivadas de Exception são divididas em duas grandes categorias: exceções verificadas (checked exceptions) e não verificadas (unchecked exceptions). Exceções verificadas são todas as subclasses de Exception que não são subclasses de RuntimeException, elas estão em amarelo na hierarquia. Exceções não verificadas são todas as exceções que herdam de RuntimeException, marcadas em verde na imagem. Agora que entendemos que os Error não devem ser gerenciados por nós e conhecemos os diferentes tipos de exceções, vamos aprender como tratá-las adequadamente!

### 1.5 O bloco try...catch!

Para tratarmos exceções em Java, existe um mecanismo simples de usar e de entender. É uma estrutura chamada popularmente de *try...catch*.

O *try* é um bloco que permite executar um conjunto de código enquanto fornece uma maneira de capturar e tratar exceções que podem ser lançadas durante a sua execução. Sua sintaxe básica é a seguinte:

try { //operações a realizar }catch (TipoDeExceção){ //O que fazer em caso de exceção } Código-fonte 2 – Sintaxe do bloco try...catch

Fonte: Elaborado pelo autor (2024)

Como podemos observar, a estrutura básica do try-catch é dividida em duas partes principais:

- try: Este é o bloco de código que você deseja monitorar para possíveis exceções. O código dentro do bloco try é executado normalmente até que uma exceção seja lançada.
- catch: Este bloco é executado se e quando uma exceção é lançada dentro do bloco try. O catch permite que você defina um conjunto de código que reage à exceção, tratando-a de alguma forma, como registrando um erro ou tentando uma recuperação alternativa. Vamos adaptar o programa anterior, para que a exceção seja tratada e o
programa não pare inesperadamente. import java.util.Scanner;

public class ViewTratamentoExcecoes { public static void main(String[] args) { double valorDigitado; Scanner leitor = new Scanner(System.in);

System.out.println("Digite um valor numérico"); try { valorDigitado = leitor.nextDouble();

} catch (Exception e){ System.out.println("Algo errado ocorreu ao tentar armazenar esse valor. Verifique se ele é numérico");

} System.out.println("Finalizando o programa"); } } Código-fonte 3 – Programa alterado para ter a exceção tratada

Fonte: Elaborado pelo autor (2024)

Ao rodar o programa e inserir um dado inválido através do Scanner, o bloco try identifica a irregularidade, e então, o bloco catch, ao capturar a exceção, nos possibilita apresentar uma mensagem informativa, evitando assim a finalização abrupta do programa devido a um erro de digitação.

Figura 4 – Resultado da execução do programa quando há uma exceção

Fonte: Elaborado pelo autor (2024)

Mas o que é aquele “*Exception e”* que utilizamos no bloco catch? É o argumento que define o tipo de exceção que o bloco catch está preparado para tratar. Neste caso, Exception é a classe base para as exceções em Java. Capturá-la significa que o bloco catch pode tratar qualquer exceção que seja uma instância de Exception ou de suas subclasses. Como funciona? Quando o código dentro de um bloco try é executado e uma exceção ocorre, a execução do bloco é interrompida imediatamente. O Java então procura o primeiro bloco catch correspondente que pode tratar a exceção lançada, com base no tipo da exceção.

Se um bloco catch apropriado é encontrado, o Java executa o código dentro desse bloco catch. Se nenhum bloco catch correspondente for encontrado, a exceção se propaga, potencialmente terminando o programa se não for capturada e tratada. Porém, se nenhuma exceção for lançada dentro do bloco try, todo o conteúdo desse bloco será executado sem interrupções, e os blocos catch associados não serão acionados. Exatamente, podemos utilizar múltiplos blocos catch vinculados a um único bloco try, permitindo-nos capturar e gerenciar de forma distinta cada tipo de problema. Isso se deve ao fato de que diferentes problemas são representados por diferentes classes de exceção, possibilitando um tratamento específico para cada tipo de problema que possa surgir. Vamos ver como funciona!

### 1.5 Um mundo cheio de exceções!

Em um sistema propenso a diversas exceções distintas, não parece lógico aplicar uma solução genérica ou exibir uma mensagem padrão para todas, certo? Imagine que desagradável para o usuário (e ineficiente para a equipe de suporte) se toda vez que uma exceção ocorrer, aparecer uma mensagem genérica: “Ocorreu um erro no sistema”. É por isso que existem várias subclasses da classe Exception: para tratar de forma específica os diferentes tipos de exceções. Veja o mar de oportunidades para exceções que existe no código a seguir: import java.util.Scanner;

### public class ViewTratamentoExcecoes {

public static void main(String[] args) { double notas[] = new double[3]; double somaNotas = 0; int posicao = 0; Scanner leitor = new Scanner(System.in);

for (int i = 0; i < notas.length; i++) { System.out.println("Digite a nota da " + (i + 1) + "º avaliação:"); notas[i] = leitor.nextDouble(); somaNotas += notas[i]; }

while (posicao != -1) { System.out.println("Digite o número da avaliação para ver a nota, ou -1 para seguir o programa!"); posicao = leitor.nextInt(); if (posicao != -1) System.out.println("A nota da " + posicao + "º avaliação é " + notas[posicao -1]); }

System.out.println("A média do aluno é " + somaNotas / notas.length); leitor.close(); System.out.println("Finalizando o programa!"); } } Código-fonte 4 – Programa com diversas exceções em potencial

Fonte: Elaborado pelo autor (2024)

Existem exceções que surgem caso o usuário insira um dado incompatível com o esperado pelo método do Scanner, ou ainda, quando se tenta acessar uma posição inexistente de um array. Seria legal podermos mostrar mensagens personalizadas para cada um desses casos, não é?

Para isso, podemos filtrar diferentes tipos de exceção. Veja as principais exceções presentes no Java:

- NullPointerException: Ocorre quando há uma tentativa de usar uma referência que aponta para null em um caso que requer um objeto real, como chamar um método de um objeto nulo.

- ArrayIndexOutOfBoundsException: Lançada para indicar que um índice de array, seja positivo ou negativo, está fora dos limites permitidos.
- InputMismatchException: Lançada pela classe Scanner quando o próximo token não corresponde ao tipo esperado ou está fora do intervalo para o tipo esperado. Essa exceção é comum quando se tenta ler um tipo específico de dado (como um inteiro ou um float) a partir da entrada do usuário, mas o usuário fornece um dado que não pode ser convertido para esse tipo, resultando em um descompasso de tipos de entrada.
- ClassNotFoundException: Essa exceção é lançada quando uma aplicação tenta carregar em uma classe através de seu nome usando algum método do ClassLoader, mas não encontra a definição da classe.
- ArithmeticException: Lançada quando ocorre uma condição excepcional em operações aritméticas, como divisão por zero.
- FileNotFoundException: Uma exceção específica que é lançada quando um programa tenta abrir um arquivo ou um diretório que não existe.
- IOException: Abrange uma ampla gama de falhas de I/O (entrada/saída), incluindo falhas de leitura e escrita em arquivos.
- NumberFormatException: Ocorre quando uma tentativa é feita para converter uma string para um dos tipos numéricos, mas a string não tem o formato apropriado. Como vimos, as exceções geradas pelo uso de um método incompatível no
Scanner são representadas por java.util.InputMismatchException. Já as tentativas de acessar posições inexistentes em um array resultam em java.lang.ArrayIndexOutOfBoundsException. Vamos empregar esses conhecimentos para aprimorar nosso código, implementando tratamentos específicos para essas potenciais exceções.

Um try...catch... que faz o tratamento dessas exceções pode ser visto a seguir:

import java.util.InputMismatchException; import java.util.Scanner; public class ViewTratamentoExcecoes { public static void main(String[] args) { double notas[] = new double[3]; double somaNotas=0; int posicao=0; Scanner leitor = new Scanner(System.in); try { for(int i=0;i<notas.length;i++) { System.out.println("Digite a nota da " + (i+1) + "º avaliação:"); notas[i] = leitor.nextDouble(); somaNotas += notas[i]; }

while(posicao!=-1) { System.out.println("Digite o número da avaliação para ver a nota, ou -1 para seguir o programa!"); posicao=leitor.nextInt(); if (posicao != -1) System.out.println("A nota da " + posicao + "º avaliação é " + notas[posicao -1]); }

System.out.println("A média do aluno é " + somaNotas/notas.length); leitor.close(); }catch(InputMismatchException erro) { System.out.println("Foi digitado um valor inválido"); }catch(ArrayIndexOutOfBoundsException erro) { System.out.println("O número da avaliação não existe."); } System.out.println("Finalizando o programa!"); }

} Código-fonte 5 – Programa com blocos catch para diferentes tipos de exceção

Fonte: Elaborado pelo autor (2024)

Este código exemplifica o tratamento de exceções ao solicitar ao usuário que insira notas para avaliações e, posteriormente, permite consultar essas notas através de índices. O exemplo demonstra o tratamento de exceções para lidar com entradas inválidas e acessos a índices fora dos limites do array. Vamos analisá-lo parte por parte: Primeiramente, o programa define um array “notas” do tipo double, para armazenar as notas de três avaliações. Utilizamos um loop for para solicitar ao usuário que digite as notas, armazenando-as no array e acumulando a soma das notas na variável “somaNotas” para calcular a média mais tarde. Após a coleta das notas, o programa entra em um loop while, pedindo ao usuário para inserir o número de uma avaliação específica para ver sua nota correspondente. Esse loop continua até que o usuário digite -1, indicando o desejo de prosseguir. Finalmente, o programa calcula e exibe a média das notas antes de encerrar. Vamos falar do tratamento de exceções do exemplo!

O bloco try abrange tanto a coleta das notas quanto a consulta delas, protegendo o programa contra dois tipos principais de exceções: InputMismatchException: Esta exceção é lançada pelo Scanner se o usuário digitar um valor que não corresponda ao tipo esperado (double para as notas e int para os números das avaliações). ArrayIndexOutOfBoundsException: Essa exceção é lançada se o usuário tentar acessar uma avaliação cujo número está fora dos limites do array notas (por exemplo, digitando 0 ou um número maior que 3). A mensagem de erro informa ao usuário que o número da avaliação não existe. Cada tipo de exceção é tratado por seu respectivo bloco catch, permitindo a apresentação de mensagens específicas para cada situação. Podemos empregar múltiplos blocos catch conforme necessário, observando a importância de capturar exceções mais específicas antes das mais genéricas. Isso se deve ao fato de que o primeiro bloco catch compatível com a exceção lançada é o que será acionado.

### 1.6 O bloco finally!

O programa anterior, já com a personalização de mensagens que variam de acordo com a exceção detectada, apresenta uma situação curiosa: se uma exceção for lançada antes de alcançar a instrução leitor.close(), essa linha de comando não será executada.

Evidentemente, a ausência dessa linha não causará nada de catastrófico, mas imagine se fosse a linha responsável por fazer o encerramento da conexão com o banco de dados ou alguma outra ação crítica, por exemplo. Para resolver situações em que queremos que determinada parte do código seja executada, independentemente de ter havido ou não exceções, podemos incluir o bloco finally. O finally é um bloco opcional, que pode ser incluído após os blocos catch e reúne todas as instruções que serão executadas obrigatoriamente no programa.

No caso do programa anterior, o fechamento do Scanner pode ser feito dentro desse bloco: import java.util.InputMismatchException; import java.util.Scanner;

public class ViewTratamentoExcecoes { public static void main(String[] args) { double notas[] = new double[3]; double somaNotas=0; int posicao=0; Scanner leitor = new Scanner(System.in); try { for(int i=0;i<notas.length;i++) { System.out.println("Digite a nota da " + (i+1) + "º avaliação:"); notas[i] = leitor.nextDouble(); somaNotas += notas[i]; }

while(posicao!=-1) { System.out.println("Digite o número da avaliação para ver a nota, ou -1 para seguir o programa!"); posicao=leitor.nextInt(); if (posicao != -1) System.out.println("A nota da " + posicao + "º avaliação é " + notas[posicao -1]); }

System.out.println("A média do aluno é " + somaNotas/notas.length); }catch(InputMismatchException erro) { System.out.println("Foi digitado um valor inválido"); }catch(ArrayIndexOutOfBoundsException erro) { System.out.println("O número da avaliação não existe."); } finally { leitor.close(); } System.out.println("Finalizando o programa!"); } } Código-fonte 6 – Programa com uso do bloco finally

Fonte: Elaborado pelo autor (2024)

### 1.7 Lançando exceções

Além de tratar as exceções, nós podemos lançá-las!

Dentro de um método, é possível lançar uma exceção ou propagá-la. Lançar uma exceção de dentro de um método permite sinalizar que ocorreu uma condição excepcional durante a execução desse método. Isso possibilita informar aos métodos chamadores sobre o problema, facilitando a tomada de decisões e o tratamento apropriado dessas situações. Já a propagação de exceções refere-se ao processo pelo qual uma exceção lançada dentro de um método pode ser transmitida ou propagada para os métodos

chamadores na pilha de chamadas. Quando uma exceção não é tratada localmente em um método, ela é automaticamente transmitida para o método que o invocou. Esse processo continua até que a exceção seja capturada e tratada por um bloco try-catch apropriado ou até que atinja o ponto de entrada do programa. Em outras palavras, propagação de exceções acontece quando uma exceção acontece dentro de um método e não é tratada lá dentro, assim ela "sobe" para os métodos que o chamaram, um por um, até que alguém a pegue e lide com a exceção. É como passar um "recado" sobre o erro para os métodos superiores, até que alguém saiba o que fazer com ele. Isso ajuda a lidar com problemas de forma organizada em diferentes partes do programa. Como lançar uma exceção? Utilizando a palavra-chave “throw” com o objeto que representa a exceção. Exemplo:

throw new Exception("Esta é uma mensagem de erro.");

Código-fonte 7 – Exemplo de lançamento de exceção

Fonte: Elaborado pelo autor (2024)

Isso cria uma instância de uma exceção (no exemplo, uma exceção da classe Exception) e a "lança" (ou seja, a envia) para o código que chama o método atual. Quando uma exceção do tipo checked ocorre em um método Java, o método deve declarar explicitamente qual tipo de exceção pode ser lançado. Isso é feito na assinatura do método usando a palavra-chave "throws", seguida do tipo da exceção que pode ser lançada. Essa declaração permite que quem chama o método saiba quais exceções esperar.

public void depositar(double valor) throws Exception { if (valor < 0) throw new Exception("Valor deve ser positivo"); //... } Código-fonte 8 – Assinatura do método definindo o tipo da exceção que pode ser lançada.

Fonte: Elaborado pelo autor (2024)

Neste exemplo, o método depositar pode lançar uma exception, caso o valor informado seja negativo. Vamos para um exemplo completo! Vamos implementar a classe “Funcionario” possua com atributos nome e salário.

Depois, vamos implementar um método capaz de aumentar o salário do funcionário de forma percentual. Porém, não vamos querer que seja possível diminuir um salário, não é mesmo? Ao invés de simplesmente torcermos para que nunca seja possível fazer isso, vamos lançar uma exceção caso alguém tente proceder dessa maneira: package br.com.fiap.empresa.model;

### public class Funcionario {

private String nome;

private double salario;

public void aumentarSalario(int percentual) throws Exception { if (percentual < 0) throw new Exception("O valor percentual deve ser positivo"); salario += salario * percentual / 100; }

### public Funcionario() {}

public Funcionario(String nome, double salario) { this.nome = nome; this.salario = salario; }

### public String getNome() {

return nome; }

public void setNome(String nome) { this.nome = nome; }

public double getSalario() { return salario; }

public void setSalario(double salario) { this.salario = salario; } } Código-fonte 9 – A classe Funcionario lança uma exceção do tipo Exception caso o parâmetro passado para o método aumentarSalario seja negativo

Fonte: Elaborado pelo autor (2024)

Vamos criar uma classe para testar o método e ver se a nossa exceção é acionada corretamente quando tentamos atribuir um salário negativo a um funcionário. Para isso, desenvolva uma classe com o método main, instancie um objeto Funcionario e solicite ao usuário que insira o valor percentual para o aumento do salário do funcionário: package br.com.fiap.empresa.view;

import br.com.fiap.empresa.model.Funcionario; import java.util.Scanner;

### public class FuncionarioView {

### public static void main(String[] args) {

Scanner sc = new Scanner(System.in); Funcionario fun = new Funcionario("Thiago", 1000);

try { System.out.println("Qual o percentual para o aumento do salário?"); int p = sc.nextInt(); fun.aumentarSalario(p); System.out.println("Novo salário: " + fun.getSalario()); } catch (Exception e) { System.err.println("e.getMessage()); } finally { sc.close(); } } } Código-fonte 10 – Classe para testar o método aumentarSalario do funcionário.

Fonte: Elaborado pelo autor (2024)

O comando System.err.println() é igual ao comando System.out.println() que conhecemos, porém, é indicado para imprimir uma mensagem de erro para o usuário. Outro detalhe é o e.getMessage(), um método que recupera uma string que descreve a mensagem de erro. Essa mensagem foi configurada quando a instancia da exceção foi criada, no argumento do construtor, no nosso exemplo, na classe Funcionario: throw new Exception("O valor percentual deve ser positivo");

### 1.8 Criando Exceções personalizadas

Lembra que Exception é a classe base para todas as outras exceções, dessa forma, o catch com Exception captura todas as exceções, ou seja, trata todos os erros possíveis. Mas e se quisermos capturar uma exceção específica, para tratar um problema de forma personalizada? Como lançamos no método aumentarSalario() uma Exception, isso não será possível. Para isso, é necessário a utilização de uma exceção mais específica, como IllegalArgumentException ou a criação de uma. Para criar uma exceção personalizada, precisamos criar uma classe que estenda uma das subclasses de Throwable, como Exception ou RuntimeException, dependendo se queremos uma

exceção do tipo *checked* ou *unchecked*. Em seguida, é comum adicionar construtores que chamam os construtores da superclasse. Veja um exemplo: public class MinhaExcecao extends Exception { public MinhaExcecao(String texto) { super(texto); } } Código-fonte 11 – Exceção personalizada criada através da classe MinhaExcecao

Fonte: Elaborado pelo autor (2024)

Para lançar uma exceção do tipo criado o programador deve indicar a subclasse que foi criada: public class ClassExemplo { public void MetodoExemplo() throws MinhaExcecao{ throw new MinhaExcecao("Exceção personalizada"); } } Código-fonte 12 – Lançamento de exceção do tipo MinhaExcecao

Fonte: Elaborado pelo autor (2024)

E em um eventual uso do bloco try...catch..., essa exceção pode ser identificada
da seguinte maneira: try { //acao }catch(MinhaExcecao excecao){ System.out.println(excecao.getMessage()); } Código-fonte 13 – Detecção de exceção do tipo MinhaExcecao

Fonte: Elaborado pelo autor (2024)

Vamos ajustar a classe funcionário para lançar uma exceção personalizada, a PercentualInvalidoException, geralmente o nome das exceções são descritivas e terminam com “Exception”.

package br.com.fiap.empresa.exception;

public class PercentualInvalidoException extends Exception {

public PercentualInvalidoException() { }

public PercentualInvalidoException(String message) { super(message); } }

Código-fonte 14 – Implementando uma exceção específica

Fonte: Elaborado pelo autor (2024)

Perceba que essa exceção implementa dois construtores, o padrão e o que recebe uma string, que é a mensagem de erro.

Agora vamos ajustar as classes Funcionario e FuncionarioView para utilizar essa nova exceção.

package br.com.fiap.empresa.model;

import br.com.fiap.empresa.exception.PercentualInvalidoException;

### public class Funcionario {

private String nome;

private double salario;

public void aumentarSalario(int percentual) throws PercentualInvalidoException { if (percentual < 0) throw new PercentualInvalidoException("O valor percentual deve ser positivo"); salario += salario * percentual / 100; }

### public Funcionario() {}

public Funcionario(String nome, double salario) { this.nome = nome; this.salario = salario; }

public String getNome() { return nome; }

public void setNome(String nome) { this.nome = nome; }

public double getSalario() { return salario; }

public void setSalario(double salario) { this.salario = salario; } }

Código-fonte 15 – Classe funcionário ajustado para utilizar a nova exceção.

Fonte: Elaborado pelo autor (2024)

Somente o método aumentarSalario() sofreu alteração, ao invés de lançar uma Exception, está lançando uma PercentualInvalidoException.

Agora vamos atualizar a interface de usuário para lidar com esse possível problema, incluindo o caso em que o usuário insira um valor inválido para o percentual. Como temos uma exceção personalizada, podemos tratar cada situação de forma adequada.

package br.com.fiap.empresa.view;

import br.com.fiap.empresa.exception.PercentualInvalidoException; import br.com.fiap.empresa.model.Funcionario; import java.util.InputMismatchException; import java.util.Scanner;

### public class FuncionarioView {

### public static void main(String[] args) {

Scanner sc = new Scanner(System.in); Funcionario fun = new Funcionario("Thiago", 1000);

try { System.out.println("Qual o percentual para o aumento do salário?"); int p = sc.nextInt(); fun.aumentarSalario(p); System.out.println("Novo salário: " + fun.getSalario()); } catch (PercentualInvalidoException e) { System.err.println("O percentual não pode ser negativo"); } catch (InputMismatchException e){ System.err.println("Valor percentual inválido"); } finally { sc.close(); } } }

Código-fonte 16 – Classe FuncionarioView ajustada para tratar os possíveis problemas

Fonte: Elaborado pelo autor (2024)

Ao finalizar nosso estudo sobre exceções, fica claro o quão fundamental é saber lidar com essas situações inesperadas. Entender como capturar e tratar exceções não só ajuda a evitar que nossos programas parem de funcionar de repente, as também torna nosso código mais seguro e fácil de entender. As técnicas que vimos aqui são essenciais para qualquer desenvolvedor que deseje criar programas robustos e de qualidade. Dominar o tratamento de exceções é, sem dúvida, um passo importante para melhorar nossas habilidades de programação e desenvolver aplicações mais confiáveis.

### DESAFIOS PARA FIXAÇÃO DO CONTEÚDO (NÃO AVALIATIVOS)

Desenvolva um Sistema de Gerenciamento de Estoque, um programa em Java para gerenciar o estoque de produtos de uma loja. O sistema deve utilizar uma exceção customizada para tratar casos em que a quantidade solicitada de um produto não está disponível em estoque. Você irá criar um programa que permite ao usuário adicionar produtos ao estoque e depois solicitar a remoção de uma certa quantidade de um produto específico. Se a quantidade solicitada para remoção exceder a quantidade disponível em estoque, o sistema deve lançar e tratar uma exceção customizada. Requisitos:

1. Estrutura de Dados: Utilize uma classe Produto para representar os produtos no estoque. Cada produto deve ter um id, nome e estoque.
2. Adicionar e Remover Produtos: Implemente métodos para adicionar produtos ao estoque e remover uma certa quantidade de um produto específico.
3. Exceção Customizada: EstoqueInsuficienteException, lançada quando uma tentativa é feita para remover uma quantidade maior do que a disponível em estoque para um produto.
4. Interface do Usuário: Permita que o usuário interaja com o sistema através do console (texto), podendo adicionar produtos ao estoque, solicitar a remoção de produtos ou finalizar o programa. Exiba sempre a quantidade atual no estoque.
5. Tratamento e Lançamento de Exceções: No método de remoção, verifique se a quantidade solicitada para remoção não excede a quantidade disponível. Se exceder, lance a EstoqueInsuficienteException. Trate a exceção de forma apropriada, informando ao usuário a situação e permitindo outra tentativa. Mãos à obra!
### Primeiro, implemente a exceção customizada.

package br.com.fiap.loja.exception;

public class EstoqueInsuficienteException extends Exception {

public EstoqueInsuficienteException() { }

public EstoqueInsuficienteException(String message) { super(message); } }

Código-fonte 17 – Exceção customizada para Estoque Insuficiente

Fonte: Elaborado pelo autor (2024)

Agora, prossiga com a implementação da classe Produto, incluindo todos os atributos, construtor com todos os atributos e um construtor padrão, bem como os métodos acessores (getters e setters). Não será preciso implementar o método setEstoque, uma vez que o ajuste do estoque deve ser realizado exclusivamente através dos métodos destinados a aumentar ou reduzir a quantidade de estoque.

package br.com.fiap.loja.model;

import br.com.fiap.loja.exception.EstoqueInsuficienteException;

### public class Produto {

private int id; private String nome; private int estoque;

public void adicionarEstoque(int quantidade){ estoque += quantidade; }

public void removerEstoque(int quantidade) throws EstoqueInsuficienteException { if (quantidade > estoque) throw new EstoqueInsuficienteException("Estoque insuficiente, quantidade disponível: " + estoque); estoque -= quantidade; }

public Produto() { }

public Produto(int id, String nome, int estoque) { this.id = id; this.nome = nome; this.estoque = estoque; }

public int getId() { return id; }

public void setId(int id) { this.id = id; }

public String getNome() { return nome; }

public void setNome(String nome) { this.nome = nome; }

public int getEstoque() { return estoque; }

}

Código-fonte 18 – Classe Produto implementada

Fonte: Elaborado pelo autor (2024)

Para finalizar, desenvolva a classe com o método main, que deve interagir com o usuário, lembre-se de realizar o tratamento das possíveis exceções.

package br.com.fiap.loja.view;

import br.com.fiap.loja.exception.EstoqueInsuficienteException; import br.com.fiap.loja.model.Produto;

import java.util.InputMismatchException; import java.util.Scanner;

public class Main { public static void main(String[] args) {

Scanner sc = new Scanner(System.in); Produto produto = new Produto(1, "Produto Teste",

10);
int op; do { System.out.println("Escolha: \n1-Adicionar estoque \n2-Remover estoque \n0-Sair"); op = sc.nextInt();

switch (op) { case 1: try { System.out.println("Digite a quantidade para adicionar:"); int qtd = sc.nextInt(); produto.adicionarEstoque(qtd); System.out.println("Estoque atual: " + produto.getEstoque()); } catch (InputMismatchException e){ System.out.println("Valor digitado inválido para a quantidade"); } break; case 2: try { System.out.println("Digite a quantidade para remover"); int qtd = sc.nextInt(); produto.removerEstoque(qtd); System.out.println("Estoque atual: " + produto.getEstoque()); } catch (EstoqueInsuficienteException

e) { System.err.println(e.getMessage());
} catch (InputMismatchException e){

System.out.println("Valor digitado inválido para a quantidade"); } break; case 0: System.out.println("Finalizando o programa"); break; default: System.out.println("Opção inválida"); } } while (op != 0); sc.close(); } }

Código-fonte 19 – Classe View implementada

Fonte: Elaborado pelo autor (2024)

### REFERÊNCIAS

ANICHE, Mauricio. **Orientação a Objetos e SOLID para Ninjas: Projetando Classes** **Flexíveis.** São Paulo: Casa do Código, 2018. BLOCH, Joshua. **Java Efetivo: As Melhores Práticas Para a Plataforma Java**. São Paulo: Pearson, 2019. COLHO, Alex. **Java com Orientação a Objetos.** Rio de Janeiro: Ciência Moderna,

2012. DEITEL P, DEITEL H. **Java Como Programar.** 10ª ed. Pearson, 2016. HORSTMANN, Cay; CORNELL, Gary. **Core Java. Volume I-Fundamentos. 8.ed.** São Paulo: Pearson 2009. LEITE, Thiago; **Orientação a Objetos: Aprenda seus Conceitos e suas** **Aplicabilidades de Forma Efetiva**. São Paulo: Casa do Código, 2020. SIERRA, Kathy; BATES, Bert. **Use a cabeça! Java**. Rio de Janeiro: Alta Books, 2010 SCHILDT, Herbert. **Java: A Referência Completa.** São Paulo: Pearson, 2019. TURINI, Rodrigo. **Java 9 Interativo, Reativo e Modularizado**. São Paulo: Casa do Código, 2017.