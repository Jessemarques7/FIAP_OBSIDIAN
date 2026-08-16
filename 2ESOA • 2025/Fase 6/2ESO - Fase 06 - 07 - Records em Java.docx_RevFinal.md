Records

## AGORA É HORA DE CONSOLIDAR OS CONHECIMENTOS

# RECORDS

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

Records

### LISTA DE FIGURAS

Figura 1 – Ilustração de plano cartesiano com as coordenadas x e y...................... 6

Figura 2 – Criando um Record no IntelliJ IDEA........................................................ 12

Figura 3 – Exception lançada porque o preço é menor do que zero........................ 18

Figura 4 – Teste da implementação do exercício..................................................... 28

Records

### LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Record que possui as coordenadas x e y...................................... 7
Código-fonte 2 – A classe Java com a mesma estrutura que o Record................... 9
Código-fonte 3 – Estrutura básica de um record....................................................... 11
Código-fonte 4 – Record para representar um produto............................................ 12
Código-fonte 5 – Utilizando o Record dentro do método main................................. 13
Código-fonte 6 – Adicionando métodos no Record................................................... 14
Código-fonte 7 – Utilizando o método customizado no record.................................. 14
Código-fonte 8 – Sobrescrevendo o método toString............................................... 15
Código-fonte 9 – Testando a customização do método toString.............................. 16
Código-fonte 10 – Construtor canônico..................................................................... 18
Código-fonte 11 – Criando um Produto com valor negativo..................................... 18
Código-fonte 12 – Construtor compacto................................................................... 20
Código-fonte 13 – Construtor adicional..................................................................... 22
Código-fonte 14 – Utilizando os dois construtores para inicializar os Produtos........ 22
Código-fonte 15 – Record Aluno para armazenar os dados e calcular a aprovação 25

Records

### SUMÁRIO

1 RECORDS ............................................................................................................. 5

1.1 Características do Record................................................................................... 10
1.2 Sintaxe e estrutura dos records.......................................................................... 11
1.3 Construtores em Records ................................................................................... 16
1.3.1 Construtor Canônico........................................................................................ 16
1.3.2 Construtor Compacto....................................................................................... 19
1.3.3 Construtores Adicionais................................................................................... 20
REFERÊNCIAS......................................................................................................... 29

Records

### 1 RECORDS

Os records são uma novidade empolgante introduzida no Java 14, pensada para facilitar a vida dos desenvolvedores. Imagine que você está cansado de escrever as mesmas linhas de código repetidamente, só para criar classes que armazenam alguns dados. Pois bem, os records estão aqui para resolver isso de forma simples e eficiente! Basicamente, os records são uma maneira mais curta e elegante de declarar classes que são usadas principalmente para guardar informações. Em vez de escrever construtores, getters, equals, hashCode e toString manualmente, o Java faz isso tudo para você com os records. Isso não só economiza tempo, mas também torna o código mais legível e fácil de manter. Vamos pensar em um exemplo prático. Suponha que você precise criar uma classe para representar um ponto no plano cartesiano, com coordenadas x e y.

Records

Figura 1 – Ilustração de plano cartesiano com as coordenadas x e y

Fonte: Elaborado pelo autor (2024)

Antes dos records, você teria que escrever bastante código boilerplate. Este código boilerplate incluiria a declaração dos atributos, o construtor, os métodos getter para acessar os atributos, e os métodos equals, hashCode e toString para comparar, calcular o hash e representar o objeto como uma string, ou seja, muito código repetitivo. Esse código repetitivo é necessário, mas não adiciona novas funcionalidades ou lógica ao seu programa. Agora, com os records, você pode fazer tudo isso em uma única linha de código! Veja só:

Records

public record Ponto(int x, int y) {}

Código-fonte 1 – Record que possui as coordenadas x e y

Fonte: Elaborado pelo autor (2024)

E pronto! Com essa simples declaração, você já tem uma classe completa com todas as funcionalidades básicas prontas para uso. Mas como seria a implementação da mesma estrutura do record em uma classe Java? Vamos ver!

Records

import java.util.Objects;

public class Ponto { private final int x; private final int y;

// Construtor public Ponto(int x, int y) { this.x = x; this.y = y; }

// Getters public int getX() { return x; }

public int getY() { return y; }

// Sobrescrita do método equals @Override public boolean equals(Object o) { if (this == o) return true;

Records

if (o == null || getClass() != o.getClass()) return false; Ponto ponto = (Ponto) o; return x == ponto.x && y == ponto.y; }

// Sobrescrita do método hashCode @Override public int hashCode() { return Objects.hash(x, y); }

// Sobrescrita do método toString @Override public String toString() { return "Ponto{" + "x=" + x + ", y=" + y + '}'; } } Código-fonte 2 – A classe Java com a mesma estrutura que o Record

Fonte: Elaborado pelo autor (2024)

Notamos a grande diferença de código? No final, ambos os arquivos oferecem as mesmas funcionalidades, mas a quantidade de código e o esforço necessários para implementação são significativamente diferentes.

Records

Os records são especialmente úteis quando precisamos de classes simples e imutáveis, ou seja, classes onde os valores dos atributos não mudam depois de serem definidos. Isso é ótimo para garantir a segurança e a consistência dos dados em nossa aplicação.

### 1.1 Características do Record

A principal motivação por trás da introdução dos records em Java foi reduzir o volume de código repetitivo e padronizado, conhecido como código boilerplate. Em muitas aplicações, especialmente aquelas que seguem padrões como DTO (Data Transfer Object), é comum termos classes que existem apenas para armazenar dados. Essas classes, muitas vezes, exigem a escrita de construtores, métodos getter, equals, hashCode e toString, o que pode ser tedioso e propenso a erros. Os records foram introduzidos para simplificar esse processo, permitindo que os desenvolvedores criem essas classes de dados de forma mais rápida e eficiente. **Vantagens:**

- **Redução de Código Boilerplate:** com records, você pode declarar uma classe de dados em uma única linha de código. O compilador se encarrega de gerar automaticamente os construtores e métodos essenciais, como getter, equals, hashCode e toString.
- **Imutabilidade:** os atributos dos records são finais por padrão, promovendo a imutabilidade. Isso significa que, uma vez criado, o estado do objeto não pode ser alterado, tornando o código mais seguro e fácil de razonar.
- **Clareza e Simplicidade:** a declaração de records é direta e clara, melhorando a legibilidade do código. Menos código boilerplate significa menos distração e um foco maior na lógica da aplicação.
- **Desempenho e Consistência:** por serem imutáveis, os records ajudam a evitar problemas relacionados à concorrência e tornam o código mais previsível. Além disso, a consistência dos métodos gerados automaticamente (como equals e hashCode) ajuda a evitar bugs sutis.

Records

- **Manutenção Facilitada:** com menos código para escrever e manter, as chances de introduzir erros são reduzidas. Isso também facilita a refatoração e a evolução do código ao longo do tempo. Os records em Java foram criados para tornar o desenvolvimento mais
eficiente, reduzindo a quantidade de código repetitivo e promovendo práticas de programação mais seguras e limpas. Eles são especialmente úteis em cenários onde classes de dados simples são necessárias, permitindo que os desenvolvedores foquem mais na lógica de negócios e menos nos detalhes de implementação.

### 1.2 Sintaxe e estrutura dos records

A sintaxe e a estrutura dos records são diretas e concisas, permitindo que você defina uma classe completa com um mínimo de código. A declaração de um record é feita utilizando a palavra-chave record seguida pelo nome do record e uma lista de parâmetros que definem os atributos. Aqui está a sintaxe básica:

public record NomeDoRecord(TipoAtributo1 nomeAtributo1, TipoAtributo2 nomeAtributo2) { // Corpo opcional } Código-fonte 3 – Estrutura básica de um record

Fonte: Elaborado pelo autor (2024)

Vamos considerar um exemplo onde precisamos representar um produto em uma loja, com atributos como nome, preço e quantidade em estoque. Para isso, no IntelliJ IDEA, podemos seguir a criação de uma classe normalmente e, antes de finalizar, definir o tipo de elemento do Java como um record:

Records

Figura 2 – Criando um Record no IntelliJ IDEA

Fonte: Elaborado pelo autor (2024)

Depois, basta adicionar os parâmetros, que serão os dados que o record pode armazenar:

public record Produto(String nome, double preco, int quantidadeEmEstoque) {} Código-fonte 4 – Record para representar um produto

Fonte: Elaborado pelo autor (2024)

Neste exemplo, Produto é um record que encapsula três atributos: nome, preco e quantidadeEmEstoque. Com essa declaração, o compilador Java gera automaticamente os métodos getters, equals, hashCode e toString, além de um construtor que inicializa esses atributos. Vamos utilizar esse Record para instanciar um objeto, atribuindo valores aos seus atributos e depois, exibindo os valores através dos getters e toString.

Records

public class Main { public static void main(String[] args) { Produto produto = new Produto("Laptop", 1500.00,

10);
System.out.println(produto.nome()); // Saída: Laptop System.out.println(produto.preco()); // Saída:

1500.0
System.out.println(produto.quantidadeEmEstoque()); // Saída: 10 System.out.println(produto); // Chama o método toString() } } Código-fonte 5 – Utilizando o Record dentro do método main

Fonte: Elaborado pelo autor (2024)

Neste exemplo, temos a classe Main com o método main, que é onde o programa começa a ser executado. Primeiro, criamos um objeto Produto chamado produto, passando "Laptop", 1500.00 e 10 como valores para o nome, preço e quantidade em estoque, respectivamente. Em seguida, usamos System.out.println para imprimir cada atributo do produto usando os métodos nome(), preco() e quantidadeEmEstoque(), que são gerados automaticamente pelo record. Por fim, quando imprimimos o próprio objeto produto, o método toString é chamado automaticamente, mostrando uma representação em texto do produto, como Produto[nome=Laptop, preco=1500.0, quantidadeEmEstoque=10]. Embora a maioria dos métodos seja gerada automaticamente, podemos personalizar o comportamento do record conforme necessário. Por exemplo, vamos adicionar métodos e sobrescrever os métodos gerados.

Records

Primeiro, vamos adicionar um método para calcular e retornar o valor total em estoque de um produto.

public record Produto(String nome, double preco, int quantidadeEmEstoque) {

// Método adicional para calcular o valor total em estoque public double valorTotalEmEstoque() { return preco * quantidadeEmEstoque; } } Código-fonte 6 – Adicionando métodos no Record

Fonte: Elaborado pelo autor (2024)

Para utilizar o método, basta criar o objeto Produto e chamar o método:

public class Main { public static void main(String[] args) { Produto produto = new Produto("Laptop", 1500.00,

10);
System.out.println(produto.valorTotalEmEstoque()); //Saída: 15000.0 } } Código-fonte 7 – Utilizando o método customizado no record

Fonte: Elaborado pelo autor (2024)

Além de adicionar novos métodos, também é possível sobrescrever os métodos gerados automaticamente em um record. Vale lembrar que os records não

Records

suportam herança como as classes tradicionais. Eles são implicitamente finais, o que significa que não podem ser estendidos. Isso faz parte do objetivo dos records: fornecerem uma maneira simples e imutável de agrupar dados. Para o nosso exemplo, vamos sobrescrever o método toString() no Produto.

public record Produto(String nome, double preco, int quantidadeEmEstoque) {

public String toString() { return "Nome=" + nome + ", preco=" + preco +", quantidadeEmEstoque=" + quantidadeEmEstoque; }

// Método adicional para calcular o valor total em estoque public double valorTotalEmEstoque() { return preco * quantidadeEmEstoque; }

} Código-fonte 8 – Sobrescrevendo o método toString

Fonte: Elaborado pelo autor (2024)

Além do método toString(), podemos sobrescrever os métodos gerados que são gerados automaticamente: equals(), hashCode(), customizar os Getters e os Construtores. Para testar a customização do método toString(), crie um objeto Produto e imprima-o, utilizando o System.out.println.

Records

public class Main { public static void main(String[] args) { Produto produto = new Produto("Laptop", 1500.00,

10);
System.out.println(produto); // Chama o método toString() } } Código-fonte 9 – Testando a customização do método toString

Fonte: Elaborado pelo autor (2024)

Observe que, ao executar o código, o produto será exibido da forma que o método toString() foi implementado.

### 1.3 Construtores em Records

Os records em Java simplificam a definição de classes de dados ao gerar automaticamente um construtor que inicializa todos os seus componentes. No entanto, há flexibilidade para personalizar esse comportamento conforme necessário. Existem três maneiras principais de definir construtores em records: o construtor compacto, o construtor canônico e o construtor adicional.

### 1.3.1 Construtor Canônico

O construtor canônico é gerado automaticamente pelo compilador e inicializa todos os componentes do record. Podemos sobrescrever este construtor para adicionar validação ou outra lógica durante a criação do objeto.

Records

public record Produto(String nome, double preco, int quantidadeEmEstoque) {

// Construtor canônico com validação public Produto(String nome, double preco, int quantidadeEmEstoque) { if (preco < 0) { throw new IllegalArgumentException("O preço não pode ser negativo"); } if (quantidadeEmEstoque < 0) { throw new IllegalArgumentException("A quantidade em estoque não pode ser negativa"); } this.nome = nome; this.preco = preco; this.quantidadeEmEstoque = quantidadeEmEstoque; }

public String toString() { return "Nome=" + nome + ", preco=" + preco +", quantidadeEmEstoque=" + quantidadeEmEstoque; }

// Método adicional para calcular o valor total em estoque public double valorTotalEmEstoque() {

Records

return preco * quantidadeEmEstoque; }

} Código-fonte 10 – Construtor canônico

Fonte: Elaborado pelo autor (2024)

No exemplo acima, adicionamos validação ao construtor canônico para garantir que o preço e a quantidade em estoque não sejam negativos. Na classe de teste, caso seja informado algum valor negativo para o preco ou quantidade em estoque, uma exception será lançada.

public class Main { public static void main(String[] args) { Produto produto = new Produto("Laptop", -1500.00,

10);
System.out.println(produto); } } Código-fonte 11 – Criando um Produto com valor negativo

Fonte: Elaborado pelo autor (2024)

No exemplo, quando o produto é criado com o valor -1500.00, uma IllegalArgumentException será lançada e será exibida no console, junto da mensagem de erro, pois, nenhum tratamento de exceção foi realizado.

Figura 3 – Exception lançada porque o preço é menor do que zero

Fonte: Elaborado pelo autor (2024)

Records

### 1.3.2 Construtor Compacto

O construtor compacto permite definir o construtor canônico de uma maneira mais concisa, omitindo a lista de parâmetros e delegando ao compilador a tarefa de inferir os componentes. Simplesmente escrevemos a lógica de validação ou inicialização diretamente no corpo do construtor.

public record Produto(String nome, double preco, int quantidadeEmEstoque) {

// Construtor compacto com validação public Produto { if (preco < 0) { throw new IllegalArgumentException("O preço não pode ser negativo"); } if (quantidadeEmEstoque < 0) { throw new IllegalArgumentException("A quantidade em estoque não pode ser negativa"); } }

public String toString() { return "Nome=" + nome + ", preco=" + preco +", quantidadeEmEstoque=" + quantidadeEmEstoque; }

// Método adicional para calcular o valor total em estoque

Records

public double valorTotalEmEstoque() { return preco * quantidadeEmEstoque; }

} Código-fonte 12 – Construtor compacto

Fonte: Elaborado pelo autor (2024)

A estrutura e o resultado são os mesmos do construtor canônico, mas sem a necessidade de declarar explicitamente a lista de parâmetros e atribuir os seus valores, já que o compilador trata disso. Muito mais simples, compacto!

### 1.3.3 Construtores Adicionais

Para finalizar, é possível definir construtores adicionais para criar objetos de maneiras alternativas. Esses construtores adicionais permitem flexibilidade extra na criação de objetos, configurando valores padrão ou permitindo inicializações parciais. Para definir um construtor adicional, criamos um construtor dentro do record que não necessariamente recebe todos os parâmetros do record. Em vez disso, ele pode definir valores padrão ou fornecer uma forma alternativa de inicializar a instância do record. Normalmente, um construtor adicional chamará o construtor canônico (ou compacto) usando a palavra-chave this. No nosso exemplo, podemos definir um construtor adicional para permitir a criação de um Produto sem especificar a quantidadeEmEstoque, assumindo que o valor padrão é zero.

Records

public record Produto(String nome, double preco, int quantidadeEmEstoque) {

// Construtor compacto com validação public Produto { if (preco < 0) { throw new IllegalArgumentException("O preço não pode ser negativo"); } if (quantidadeEmEstoque < 0) { throw new IllegalArgumentException("A quantidade em estoque não pode ser negativa"); } }

// Construtor adicional public Produto(String nome, double preco) { this(nome, preco, 0); // Chama o construtor canônico, definindo quantidadeEmEstoque como 0 }

public String toString() { return "Nome=" + nome + ", preco=" + preco +", quantidadeEmEstoque=" + quantidadeEmEstoque; }

// Método adicional para calcular o valor total em estoque

Records

public double valorTotalEmEstoque() { return preco * quantidadeEmEstoque; }

} Código-fonte 13 – Construtor adicional

Fonte: Elaborado pelo autor (2024)

Agora podemos inicializar um produto de duas formas, informando todos os dados: nome, preço e quantidade em estoque, ou somente o nome e preço, dessa forma o estoque será 0. Vamos testar essas duas formas de criar um Produto.

public class Main { public static void main(String[] args) { // Usando o construtor canônico Produto produto1 = new Produto("Laptop", 1500.00,

10);
System.out.println(produto1);

// Usando o construtor adicional Produto produto2 = new Produto("Smartphone",

800.00);
System.out.println(produto2); } } Código-fonte 14 – Utilizando os dois construtores para inicializar os Produtos

Fonte: Elaborado pelo autor (2024)

Records

Observe que o produto2 terá como o estoque o valor 0 (zero). É possível adicionar quantos construtores forem necessários. Ao usar construtores adicionais, podemos simplificar a criação de objetos e reduzir a necessidade de repetição de código, ao mesmo tempo que mantém as validações e a consistência dos dados.

### Vamos praticar!

Você foi contratado para desenvolver um sistema de gerenciamento de estudantes para uma universidade. O objetivo é criar uma estrutura que permita armazenar informações básicas sobre os estudantes, como nome, idade, curso e média. Além disso, você deve implementar uma funcionalidade para calcular se o estudante está aprovado com base em sua média. Crie um Record para armazenar as informações do aluno e inclua validação no construtor para garantir que a idade e a média sejam valores positivos ou zero. Adicione um método que retorna verdadeiro ou falso, dependendo da média do aluno. A média de aprovação deve ser recebida como parâmetro do método. Por fim, sobrescreva o método toString() para fornecer uma representação amigável do estudante. Bora!

Records

public record Aluno(String nome, int idade, String curso, double media) {

// Construtor com validação public Aluno { if (idade < 0) { throw new IllegalArgumentException("A idade não pode ser negativa"); } if (media < 0) { throw new IllegalArgumentException("A média não pode ser negativa"); } }

// Implementação do método que verifica se o aluno está ou não aprovado public boolean estaAprovado(double mediaAprovacao) { return media >= mediaAprovacao; }

// Sobrescrevendo toString para uma representação personalizada @Override public String toString() { return nome + ", " + idade + " anos. Curso: " + curso + ", média: " + media; }

Records

} Código-fonte 15 – Record Aluno para armazenar os dados e calcular a aprovação

Fonte: Elaborado pelo autor (2024)

Agora, implemente uma classe com o método main, onde o usuário deve inserir os dados de dois alunos. Após inserir os dados, exiba as informações dos alunos e peça ao usuário que insira a média de aprovação, para calcular se os alunos foram ou não aprovados.

import java.util.Scanner;

public class Main { public static void main(String[] args) { Scanner scanner = new Scanner(System.in);

// Coletando dados do primeiro estudante System.out.println("Informe os dados do primeiro estudante:"); System.out.print("Nome: "); String nome1 = scanner.nextLine(); System.out.print("Idade: "); int idade1 = scanner.nextInt(); scanner.nextLine(); // Consumir a nova linha System.out.print("Curso: "); String curso1 = scanner.nextLine(); System.out.print("Nota Média: "); double notaMedia1 = scanner.nextDouble(); scanner.nextLine(); // Consumir a nova linha

Records

Aluno aluno1 = new Aluno(nome1, idade1, curso1, notaMedia1);

// Coletando dados do segundo estudante System.out.println("\nInforme os dados do segundo estudante:"); System.out.print("Nome: "); String nome2 = scanner.nextLine(); System.out.print("Idade: "); int idade2 = scanner.nextInt(); scanner.nextLine(); // Consumir a nova linha System.out.print("Curso: "); String curso2 = scanner.nextLine(); System.out.print("Nota Média: "); double notaMedia2 = scanner.nextDouble(); scanner.nextLine(); // Consumir a nova linha

Aluno aluno2 = new Aluno(nome2, idade2, curso2, notaMedia2);

// Exibindo informações dos estudantes System.out.println("\nInformações dos Estudantes:"); System.out.println(aluno1); System.out.println(aluno2);

### // Verificando aprovação

Records

System.out.print("\nInforme a nota de corte para aprovação: "); double notaCorte = scanner.nextDouble();

System.out.println("\nResultados da Aprovação:"); System.out.println(aluno1.nome() + " está aprovada? " + aluno1.estaAprovado(notaCorte)); System.out.println(aluno2.nome() + " está aprovado? " + aluno2.estaAprovado(notaCorte));

scanner.close(); } } Código-Fonte 13 – Classe de teste do record de aluno.

Fonte: Elaborado pelo Autor (2024)

### Vamos testar tudo!

Records

Figura 4 – Teste da implementação do exercício

Fonte: Elaborado pelo autor (2024)

Dessa forma, exploramos a funcionalidade dos records, uma adição poderosa e moderna à linguagem Java que facilita a criação de classes de dados imutáveis. Vimos como os records podem reduzir significativamente o código boilerplate, tornando o desenvolvimento mais eficiente e o código mais limpo.

Records

### REFERÊNCIAS

BARNES, David J. **Programação Orientada a Objetos com Java: Uma introdução** **Prática Utilizando Blue J.** São Paulo: Pearson, 2004. COLHO, Alex. **Java com Orientação a Objetos**. Rio de Janeiro: Ciência Moderna,

2012. DEITEL P, DEITEL H. **Java Como Programar, 10ª ed.** Pearson, 2016. HORSTMANN, Cay; CORNELL, Gary. **Core Java. Volume I-Fundamentos. 8.ed**. São Paulo: Pearson 2009. SIERRA, Kathy; BATES, Bert. **Use a cabeça! Java**. Rio de Janeiro: Alta Books,
2010.