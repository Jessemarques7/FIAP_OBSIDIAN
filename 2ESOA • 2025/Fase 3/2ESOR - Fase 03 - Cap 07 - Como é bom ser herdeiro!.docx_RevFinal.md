### Como é bom ser herdeiro!

## AGORA UM POUCO DE CIÊNCIA DE DADOS E MUITO CÓDIGO

# COMO É BOM SER HERDEIRO!

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Itens do menu com características próprias e características em comum

com os demais itens..................................................................................................6

Figura 2 – Rascunho da classe “PratoQuente”......................................................... 7

Figura 3 – Rascunho da classe “Bebida” ..................................................................8

Figura 4 – Nova estrutura das classes com Herança................................................11

Figura 5 – Erro ao tentar instanciar um objeto usando uma classe abstrata.............17

Figura 6 – Diagrama de classes da hierarquia de videogame e portátil....................36

Figura 7 – Game boy é um Videogame Portátil......................................................... 37

Figura 8 – Documentação do Java no site da Oracle................................................38

Figura 9 – Resultado da execução da main com polimorfismo dinâmico..................47

### LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – A superclasse Produto contém todos os atributos e métodos
comuns aos produtos do cardápio............................................................................10
Código-fonte 2 – A subclasse Bebida herda da classe Produto................................ 12
Código-fonte 3 – A subclasse PratoQuente herda da classe Produto.......................12
Código-fonte 4 – Extends indicando herança............................................................ 13
Código-fonte 5 – A subclasse Bebida tem seus próprios atributos e métodos..........13
Código-fonte 6 – Os construtores da subclasse Bebida............................................14
Código-fonte 7 – Classe TestandoHeranca, com a criação de um objeto da classe
Bebida.......................................................................................................................15
Código-fonte 8 – Classe TestandoHeranca usando getters e setters de Bebida......16
Código-fonte 9 – Instanciando um objeto do tipo da superclasse............................. 16
Código-fonte 10 – Indicando que a classe Produto é abstrata..................................17
Código-fonte 11 – Método getResumo() da classe Bebida.......................................18
Código-fonte 12 – Método getResumo() da classe PratoQuente.............................. 19
Código-fonte 13 – Método abstrato getResumo() dentro da superclasse Produto....19
Código-fonte 14 – Superclasse Produto, agora como classe abstrata......................21
Código-fonte 15 – Subclasse Bebida, agora herdando de uma classe abstrata.......22
Código-fonte 16 – Subclasse PratoQuente, agora herdando de uma classe abstrata
..................................................................................................................................23
Código-fonte 17 – Classe Endereco do exercício proposto ......................................26
Código-fonte 18 – Superclasse abstrata Funcionario do exercício proposto ............27
Código-fonte 19 – Subclasse Gerente do exercício proposto...................................29
Código-fonte 20 – Subclasse Programador do exercício proposto........................... 29
Código-fonte 21 – Subclasse Vendedor do exercício proposto.................................30
Código-fonte 22 – Classe ViewGerente do exercício proposto.................................32
Código-fonte 23 – Classe ViewProgramador do exercício proposto......................... 33
Código-fonte 24 – Classe ViewVendedor do exercício proposto............................... 34
Código-fonte 25 – Construtores da classe Usuario...................................................39
Código-fonte 26 – Polimorfismo sendo usado para instanciar usando diferentes
construtores...............................................................................................................40
Código-fonte 27 – Exemplo de sobrecarga de métodos ...........................................42
Código-fonte 28 – Mais um exemplo de sobrecarga de métodos............................. 42
Código-fonte 29 – Testando os métodos sobrecarregados.......................................45
Código-fonte 30 – A classe Funcionario com o método getSaudacao()....................45
Código-fonte 31 – A subclasse Vendedor com o método getSaudacao() sobrepondo
o método da superclasse.......................................................................................... 46
Código-fonte 32 – Demonstrando o polimorfismo dinâmico......................................46
Código-fonte 33 – Criação de método exclusivo para a classe filha......................... 48
Código-fonte 34 – Erro: Não é possível resolver o método
'getPercentualDeComissao' no 'Funcionario'............................................................ 48
Código-fonte 35 – Utilizando CAST para acesso de método na classe filha.............49
Código-fonte 36 – Utilizando a inferência de tipos....................................................49
Código-fonte 37 – Superclasse abstrata Produto......................................................51
Código-fonte 38 – Subclasse Guitarra ......................................................................53
Código-fonte 39 – ArrayList produtos........................................................................53
Código-fonte 40 – Inserindo objetos do tipo Bateria e Guitarra na ArrayList.............54
Código-fonte 41 – Uso do polimorfismo para cada objeto na ArrayList.....................55

### SUMÁRIO

1 COMO É BOM SER HERDEIRO! ..........................................................................5

1.1 Herdar é mais fácil que fazer...............................................................................5
1.1.1 Pensando em termos de herança ....................................................................6
1.1.2 Superclasses e subclasses..............................................................................9
1.1.3 Testando a herança ......................................................................................... 15
1.2 Uma classe abstrata............................................................................................ 16
1.3 Criando uma classe com métodos abstratos.......................................................17
2 SÓ SEI QUE ALGO EU SEI...................................................................................24

2.1 Quem é que manda?........................................................................................... 24
3 ESTUDOS DO POLIMORFISMO...........................................................................35

3.1 Você já sabe! Só não sabe ainda........................................................................35
3.1.1 O que é o polimorfismo?..................................................................................37
3.1.2 Polimorfismo estático (ou sobrecarga de método)...........................................38
3.1.3 Polimorfismo dinâmico (SOBRESCRITA de método).......................................45
3.1.4 Real utilidade do polimorfismo .........................................................................50
REFERÊNCIAS.........................................................................................................56

### 1 COMO É BOM SER HERDEIRO!

A herança é um pilar universal na Programação Orientada a Objetos, sendo

aplicável em qualquer linguagem que adote esse paradigma. Assim como a tradição

é transmitida através das gerações, a herança nos permite estender e aprimorar as

características de classes existentes, criando uma hierarquia que reflete a

organização natural do mundo ao nosso redor.

Imagine as classes como personagens em uma narrativa fascinante, cada uma

com sua própria personalidade e habilidades únicas. A herança permite que esses

personagens compartilhem características comuns e, ao mesmo tempo, evoluam em

direções distintas.

Ao longo deste capítulo, desvendaremos os mistérios da herança em Java,

revelando técnicas que capacitam os programadores a criar hierarquias de classes

elegantes e robustas. Cada linha de código que escreveremos será como uma pista

em um quebra-cabeça, encaixando-se perfeitamente para formar um panorama

### compreensível e eficiente.

Prepare-se para mergulhar fundo nesse domínio intrigante, onde a herança não

é apenas uma ferramenta, mas uma arte que eleva a qualidade e a clareza do código.

Ao final desta jornada, você estará equipado com o conhecimento necessário para

criar estruturas de software sólidas e flexíveis, aproveitando ao máximo o potencial da

### herança em Java.

### 1.1 Herdar é mais fácil que fazer

Uma pergunta rápida: é mais fácil comprar um terreno, sementes de boa

qualidade, contratar pessoal e criar processos ou simplesmente herdar uma fazenda

### de plantio de laranja?

Claro que a herança pode trazer algumas dores de cabeça, mas parece ser

### muito mais fácil reaproveitar o trabalho.

### 1.1.1 Pensando em termos de herança

Já prestou atenção nos menus dos restaurantes? Geralmente existem pratos

quentes, pratos frios, bebidas e sobremesas, todos dentro do mesmo menu,

separados por páginas ou colocados em seções diferentes.

Todos esses elementos fazem parte do cardápio de um restaurante, mas que

tal explorarmos a ideia de herança neste contexto?

Imagine que cada item do restaurante compartilhe algumas características em

comum com outros itens, e que tenha certas características que lhe são próprias.

Figura 1 – Itens do menu com características próprias e características em comum com os demais

itens

Fonte: Gerado por IA (2024)

Não está tão simples identificar isso? Então vamos pensar juntos! Vamos

rascunhar os métodos e os atributos da classe à qual pertenceria uma macarronada,

por exemplo:

Figura 2 – Rascunho da classe “PratoQuente”

Fonte: Elaborado pelo autor (2024)

Utilizamos um diagrama de classes para modelar a classe Prato Quente. O

diagrama de classe é uma representação visual que descreve a estrutura e os

relacionamentos entre as classes em um sistema orientado a objetos. Fornecendo

uma visão abstrata das entidades principais do sistema, identificando as classes, seus

atributos, métodos e as associações entre elas.

Representar uma classe através de um diagrama é extremamente simples,

envolvendo três partes principais. Primeiramente, temos o nome da classe, que é

destacado no topo e fornece uma identificação única para a entidade. Em seguida,

encontramos a seção de atributos, onde são listadas as características ou

propriedades da classe. Cada atributo é geralmente acompanhado por seu tipo de

dado. Logo após, temos a seção de métodos, que enumera as operações ou

comportamentos que a classe pode executar. Cada método também é associado a

seu respectivo tipo de retorno e parâmetros.

Dessa forma, podemos identificar que a macarronada, assim como qualquer

outro objeto de PratoQuente, possui um nome, um preço, uma lista de ingredientes e

uma quantidade de pessoas que o prato serve.

Se fizermos a mesma coisa para um drinque da casa, por exemplo, notaremos

### uma coisa curiosa:

Figura 3 – Rascunho da classe “Bebida”

Fonte: Elaborado pelo autor (2024)

Os drinques da casa, assim como qualquer outra bebida, têm algo em comum

com os objetos da classe PratoQuente: todos têm nome, preço e lista de ingredientes.

O que muda é que a classe bebida tem a quantidade de líquido em ml, e a classe

PratoQuente tem a quantidade de pessoas que podem se servir daquele prato.

Uma alternativa que seguiria o paradigma POG (Programação Orientada a

Gambiarras), famoso entre os programadores preguiçosos, seria manter um atributo

“genérico” chamado “quantidade” e, às vezes, interpretar que esse atributo significa

quantidade em ml, enquanto, em outras vezes, interpretar que ele significa quantidade

de pessoas.

Que tal usarmos o poder da orientação a objetos para fazer isso de uma forma

mais elegante?

### 1.1.2 Superclasses e subclasses

Uma saída muito mais inteligente para o nosso problema do cardápio é

reunirmos em uma superclasse chamada Produto (ou qualquer outro nome que faça

sentido dentro do universo estudado) todos os atributos e métodos em comum que

### existem nas classes que rascunhamos:

public class Produto { private String nome; private String ingredientes; private double preco;

### public Produto() {

}

public Produto(String nome, String ingredientes, Double preco) { this.nome = nome; this.ingredientes = ingredientes; this.preco = preco; }

public String getNome() { return nome; }

public void setNome(String nome) { this.nome = nome; }

public String getIngredientes() { return ingredientes; }

public void setIngredientes(String ingredientes) { this.ingredientes = ingredientes; }

public double getPreco() { return preco; }

public void setPreco(double preco) { this.preco = preco; }

} Código-fonte 1 – A superclasse Produto contém todos os atributos e métodos comuns aos produtos do cardápio

Fonte: Elaborado pelo autor (2024)

“O que essa classe tem de tão super?”, você deve estar pensando. Ela recebe

essa denominação porque podemos criar classes-filhas a partir dela. Ou seja,

podemos criar classes que *herdem* os atributos e métodos dessa classe.

A herança é uma técnica que permite a reutilização de atributos e métodos de

uma classe ao definir outra classe, estabelecendo assim uma hierarquia entre as

classes. Dessa forma, podemos criar as classes PratoQuente e Bebida como sendo

### classes-filhas da classe Produto.

Dessa forma, as subclasses herdarão todas as características definidas na

classe Produto e poderão adicionar ou modificar aquelas que são específicas para

### cada uma delas.

Figura 4 – Nova estrutura das classes com Herança

Fonte: Elaborado pelo autor (2024)

Note que as classes “PratoQuente” e “Bebida” possuem uma seta branca

apontando para a classe “Produto”. Essa é a representação da herança no diagrama.

Observe também que não estamos repetindo o código (definindo atributos e métodos

iguais nas classes “PratoQuente” e “Bebida”), como foi feito anteriormente. Isso é o

reaproveitamento de código! E não o CTRL + C e CTRL + V, como poderia imaginar.

Vamos para a implementação! A subclasse Bebida herda da classe Produto.

public class Bebida extends Produto { private int quantidade;

public Bebida() { super(); }

public Bebida(String nome, String ingredientes, double preco, int quantidade) { super(nome, ingredientes, preco);

this.quantidade = quantidade; }

public int getQuantidade() { return quantidade; }

public void setTamanho(int quantidade) { this.quantidade = quantidade; }

} Código-fonte 2 – A subclasse Bebida herda da classe Produto

Fonte: Elaborado pelo autor (2024)

A subclasse “PratoQuente” herda da classe Produto.

public class PratoQuente extends Produto { private int serve; public PratoQuente() { super(); }

public PratoQuente(String nome, String ingredientes, double preco, int serve) { super(nome, ingredientes, preco); this.serve = serve; }

public int getServe() { return serve; }

public void setServe(int serve) { this.serve = serve; } } Código-fonte 3 – A subclasse PratoQuente herda da classe Produto

Fonte: Elaborado pelo autor (2024)

Uau! Tem um monte de coisas novas para a gente entender dentro desse

### código, não é?

Vamos começar do início, com a palavra *extends*:

public class Bebida extends Produto { ...

} Código-fonte 4 – Extends indicando herança

Fonte: Elaborado pelo autor (2024)

Quando escrevemos a linha “*public class Bebida extends Produto*”, indicamos

o seguinte para o Java: “Estamos criando uma classe chamada Bebida, e essa classe

### herda da classe Produto”.

### Mas herda o quê?

A herança faz com que a subclasse (classe filha) herde todos os atributos e

métodos da superclasse (classe mãe), com exceção dos construtores.

Quer dizer que a nossa classe-filha (Bebida) também tem métodos setNome,

### getNome, setPreco, getPreco, setIngredientes e getIngredientes.

Mas de nada serviria a herança se a subclasse fosse idêntica à superclasse,

não é?

É por isso que a subclasse pode ter atributos e métodos próprios! Foi o que

fizemos ao criar o atributo “quantidade” e os métodos *setQuantidade* e *getQuantidade*

### dentro da classe Bebida:

... { private int quantidade; ... public int getQuantidade() { return quantidade; } public void setQuantidade(int quantidade) { this.quantidade = quantidade; } } Código-fonte 5 – A subclasse Bebida tem seus próprios atributos e métodos

Fonte: Elaborado pelo autor (2024)

Mas o que deve estar gerando dúvida é a forma como escrevemos os nossos

### construtores, não é?

A classe Produto tem dois construtores: um vazio e outro que preenche os

### atributos nome, preço e ingredientes.

Porém, neste capítulo, discutimos que a herança envolve apenas atributos e

### métodos, com exceção dos construtores.

Na prática, isso significa que a classe Bebida não herdou os construtores da

classe Produto. Então, o que fazemos para usar esses construtores? Usamos a

palavra *super!*

A palavra “super” serve para a subclasse acessar a superclasse! Na prática,

### observamos o seguinte:

public class Bebida extends Produto { ...

public Bebida() { super(); }

public Bebida(String nome, String ingredientes, Double preco, int quantidade) { super(nome, ingredientes, preco); this.quantidade = quantidade; }

} Código-fonte 6 – Os construtores da subclasse Bebida

Fonte: Elaborado pelo autor (2024)

Quando observamos o construtor “public Bebida(String nome, String

ingredientes, double preco, int quantidade)”, percebemos que os parâmetros nome,

ingredientes e preço são passados para dentro do construtor da superclasse.

Isso ocorre na linha: “super(nome, ingredientes, preco)”.

No construtor vazio ocorreu o mesmo processo, porém, o super() está

chamando o construtor padrão da classe pai (Produto). Quando isso acontece,

podemos apagar a linha do super(), pois o Java colocará automaticamente quando a

chamada for para um construtor padrão. E uma regra importante é que o construtor

da classe filha sempre precisa chamar um construtor da classe pai, na primeira linha

### de seu construtor.

Que tal criarmos uma classe de teste para entendermos melhor o que

### aconteceu com a tal da herança?

### 1.1.3 Testando a herança

Criaremos a classe denominada “TestandoHeranca”, incluindo o método main,

com o propósito de compreender plenamente os impactos que a herança causou em

nosso código.

Dentro da main, criaremos um objeto do tipo Bebida, informando todos os

atributos no momento de instanciar o objeto.

### public class TestandoHeranca {

public static void main(String[] args) { Bebida bebida = new Bebida("Suco de Laranja", "Água, laranja, açucar, gelo", 7.85, 500); System.out.print("A bebida informada foi " + bebida.getNome()); System.out.print(", é composta por " + bebida.getIngredientes()); System.out.print(", custa R$" + bebida.getPreco()); System.out.print(" e a sua quantidade é de " + bebida.getQuantidade() + "ml"); }

} Código-fonte 7 – Classe TestandoHeranca, com a criação de um objeto da classe Bebida

Fonte: Elaborado pelo autor (2024)

Perceba que, dentro da classe Bebida, nós não escrevemos os métodos

getNome(), getIngredientes() e getPreco(). Esses métodos estão disponíveis para uso

porque desenvolvemos a classe Bebida utilizando herança.

Se ajustássemos a classe “TestandoHeranca” para que os dados dos atributos

nome, ingredientes e preço fossem definidos através dos métodos de configuração

(setters) em vez de serem passados pelo construtor, o código poderia se parecer com

o seguinte:

### public class TestandoHeranca {

public static void main(String[] args) { Bebida bebida = new Bebida(); bebida.setNome("Suco de laranja"); bebida.setIngredientes("Água, laranja, açúcar e gelo"); bebida.setPreco(7.85);

bebida.setQuantidade(500); System.out.print("A bebida informada foi " + bebida.getNome()); System.out.print(", é composta por " + bebida.getIngredientes()); System.out.print(", custa R$" + bebida.getPreco()); System.out.print(" e a sua quantidade é de " + bebida.getQuantidade() + "ml"); }

} Código-fonte 8 – Classe TestandoHeranca usando getters e setters de Bebida.

Fonte: Elaborado pelo autor (2024)

Percebeu o poder da herança? Podemos fazer o mesmo em outras classes

que compartilham atributos e métodos, deixando o código mais claro, organizado e

eficiente.

### 1.2 Uma classe abstrata

No sistema que estamos usando neste capítulo, seria possível que alguém

### escrevesse a linha abaixo:

public static void main(String[] args) { Produto produto = new Produto(); } Código-fonte 9 – Instanciando um objeto do tipo da superclasse

Fonte: Elaborado pelo autor (2024)

Mas essa linha faz sentido? Faz sentido que criemos um produto no nosso

cardápio de restaurante que não seja um PratoQuente, uma Bebida, uma Sobremesa,

um PratoFrio ou alguma subclasse que herda de produto?

Claro que existem argumentações para todos os lados, mas vamos partir do

pressuposto de que não faça sentido criar um objeto da classe Produto. E agora? O

que fazer? Devemos *avisar* os programadores para nunca instanciarem um objeto

### desse tipo? E se alguém esquecer?

Podemos criar a classe Produto como uma classe abstrata*.* Classe abstrata

nada mais é do que uma classe que não pode ser usada para instanciar um objeto,

tendo por objetivo oferecer um design comum às suas subclasses.

Além disso, a classe abstrata pode (e até deve, preferencialmente) conter um

ou mais métodos abstratos, que são métodos que possuem somente a assinatura,

sem um conteúdo, deixando a responsabilidade da sua implementação para as

classes filhas.

Está tudo muito abstrato? Então vamos colocar a mão na massa!

### 1.3 Criando uma classe com métodos abstratos

Acabamos de concluir que a classe Produto não deveria ser utilizada para

instanciar objetos e deveria, portanto, ser uma classe abstrata.

Para fazer isso, basta acrescentarmos a palavra reservada *abstract* na hora de

### iniciarmos o código da classe:

... public abstract class Produto { ... } Código-fonte 10 – Indicando que a classe Produto é abstrata

Fonte: Elaborado pelo autor (2024)

Simplesmente por termos feito a indicação de que a classe Produto é abstrata,

o IntelliJ IDEA indica um erro quando tentamos instanciar um objeto da classe Produto:

Figura 5 – Erro ao tentar instanciar um objeto usando uma classe abstrata

Fonte: Autor (2024)

Se posicionar o cursor sobre o erro (indicado por sublinhado vermelho), a IDE

fornecerá uma explicação do problema ocorrido. Esse princípio se aplica a todos os

### erros e pode auxiliar nas correções.

Além dessa característica, uma classe abstrata pode incluir métodos abstratos.

### O que são esses métodos?

Métodos abstratos são métodos que não estão implementados, ou seja, que

não têm seus códigos escritos dentro da classe.

### Então, para que eles servem?

Esses métodos desempenham o papel de contratos, estabelecendo a estrutura

que deve ser seguida pelas subclasses concretas (não abstratas). A existência de

métodos abstratos permite que classes abstratas expressem expectativas quanto ao

comportamento de suas subclasses sem a necessidade de especificar completamente

a implementação. Essa abstração proporciona flexibilidade, permitindo que diferentes

subclasses forneçam suas próprias implementações específicas, ao mesmo tempo

em que seguem as diretrizes definidas pela classe abstrata.

Vamos pensar em um exemplo bem simples: imagine que todos os produtos

do nosso cardápio devam ter um método que retorne, em formato String, todos os

detalhes sobre aquele produto (nome, preço etc.). Você concorda que, mesmo que a

classe “Bebida” e a classe “PratoQuente” tenham textos diferentes para retornar, a

### assinatura do método será a mesma?

Concordando ou não, podemos demonstrar isso via código:

//Método para retornar String com todos os detalhes public String getResumo() { return "Nome: " + this.getNome() + "\nIngredientes: " + this.getIngredientes() + "\nPreco: R$" + this.getPreco() + "\nQuantidade: " + this.getQuantidade() + "ml"; } Código-fonte 11 – Método getResumo() da classe Bebida

Fonte: Elaborado pelo autor (2024)

//Método para retornar String com todos os detalhes public String getResumo() { return "Nome: " + this.getNome() + "\nIngredientes: " + this.getIngredientes() + "\nPreco: R$" + this.getPreco() + "\nServe: " + this.getServe() + " pessoas"; }

Código-fonte 12 – Método getResumo() da classe PratoQuente

Fonte: Elaborado pelo autor (2024)

As assinaturas de ambos os métodos são: *public String getResumo()*.

Agora, considere o cenário em que um desenvolvedor da equipe está

encarregado de criar a classe Sobremesa e, por acidente, esquece de implementar o

método getResumo(). Ou ainda, cria o método, mas o configura para retornar um

número inteiro em vez de um texto. Isso poderia resultar em caos e na falta de

### padronização entre nossas classes, não concorda?

Por outro lado, não seria possível criar um método *getResumo()* dentro da

classe Produto (que é herdada por todas as outras), porque o *getResumo()* de

“PratoQuente” não tem o código idêntico ao *getResumo()* de “Sobremesa” ou

“Bebida”.

É aí que entra o método abstrato!

Com ele, nós podemos indicar apenas a assinatura do método dentro da

superclasse, obrigando a subclasse a implementar o método usando aquela

assinatura.

Para criar o método abstrato dentro da classe “Produto”, indicamos da seguinte

forma:

... public abstract class Produto { ... //Criando método abstrato que deverá ser //implementado pela subclasse public abstract String getResumo(); } Código-fonte 13 – Método abstrato getResumo() dentro da superclasse Produto

Fonte: Elaborado pelo autor (2024)

Ao fazermos isso, obrigamos o programador das subclasses a fazer uma das

duas coisas: ou ele cria a subclasse como abstract e, portanto, não pode criar nenhum

objeto com ela e pode conter métodos abstratos, ou ele implementa o método

getResumo() usando a assinatura que indicamos (o método precisa retornar uma

String e não pode receber nenhum parâmetro).

### Dessa maneira, nossas classes ficam atualizadas.

### Superclasse Produto como classe abstrata:

package br.com.fiap.restaurante.model;

//Aqui inicia a superclasse Produto public abstract class Produto { //Atributos comuns a todos os produtos //Como são privados, só são visíveis na própria classe private String nome; private String ingredientes; private double preco;

//Abaixo, construtores (que não serão herdados, mas podem //ser acessados através de super()) public Produto() { }

public Produto(String nome, String ingredientes, double preco) { this.nome = nome; this.ingredientes = ingredientes; this.preco = preco; }

//abaixo, métodos que serão herdados public String getNome() { return nome; } public void setNome(String nome) { this.nome = nome; } public String getIngredientes() { return ingredientes; } public void setIngredientes(String ingredientes) { this.ingredientes = ingredientes; } public double getPreco() { return preco; } public void setPreco(double preco) { this.preco = preco; }

//Criando método abstrato que deverá ser //implementado pela subclasse public abstract String getResumo();

} Código-fonte 14 – Superclasse Produto, agora como classe abstrata

Fonte: Elaborado pelo autor (2024)

Importante notar que uma classe abstrata pode incluir métodos abstratos, não

sendo obrigatória que todos os métodos sejam abstratos. Observe que os métodos

getters e setters são métodos concretos, ou seja, apresentam uma implementação

definida.

Subclasse Bebida herdando de uma classe abstrata:

package br.com.fiap.restaurante.model; //Aqui inicia a subclasse Bebida //que herda da superclasse Produto public class Bebida extends Produto { //A subclasse tem um atributo a mais do //que a super classe private int quantidade;

//A subclasse tem seus próprios construtores public Bebida() { super(); } public Bebida(String nome, String ingredientes, double preco, int quantidade) { //abaixo, invocamos o construtor da superclasse //para atribuir o nome, os ingredientes e //o preço da bebida super(nome, ingredientes, preco); //como o construtor da superclasse não possui quantidade, //essa atribuição é feita separadamente this.quantidade = quantidade; }

//Os métodos da superclasse já foram herdados, //portanto, bastou criar os métodos exclusivos //da subclasse public int getQuantidade() { return quantidade; } public void setQuantidade(int quantidade) { this.quantidade = quantidade; }

//A superclasse nos obriga a criar //um método chamado getResumo() que retorne uma String @Override

public String getResumo() { return "Nome: " + this.getNome() + "\nIngredientes: " + this.getIngredientes() + "\nPreco: R$" + this.getPreco() + "\nQuantidade: " + this.getQuantidade() + "ml"; } } Código-fonte 15 – Subclasse Bebida, agora herdando de uma classe abstrata

Fonte: Elaborado pelo autor (2024)

Subclasse PratoQuente herdando de uma classe abstrata:

package br.com.fiap.restaurante.model; //Aqui inicia a subclasse PratoQuente //que herda da superclasse Produto public class PratoQuente extends Produto { //A subclasse tem um atributo a mais do //que a super classe private int serve;

//A subclasse tem seus próprios construtores public PratoQuente() { super(); } public PratoQuente(String nome, String ingredientes, double preco, int serve) { //abaixo, invocamos o construtor da superclasse //para atribuir o nome, os ingredientes e //o preço do prato quente super(nome, ingredientes, preco); //como o construtor da superclasse não possui serve, //essa atribuição é feita separadamente this.serve = serve; }

//Os métodos da superclasse já foram herdados, //portanto, bastou criar os métodos exclusivos //da subclasse public int getServe() { return serve; } public void setServe(int serve) { this.serve = serve; }

//A superclasse nos obriga a criar //um método chamado getResumo() que retorne uma String @Override

public String getResumo() { return "Nome: " + this.getNome() + "\nIngredientes: " + this.getIngredientes() + "\nPreco: R$" + this.getPreco() + "\nServe: " + this.getServe() + " pessoas"; } } Código-fonte 16 – Subclasse PratoQuente, agora herdando de uma classe abstrata

Fonte: Elaborado pelo autor (2019)

A utilização da classe Produto como abstrata e a obrigatoriedade de

implementar o método getResumo() nas subclasses, como Bebida e PratoQuente,

oferece uma garantia valiosa para o desenvolvimento do código. Ao fazê-lo, temos a

certeza de que qualquer classe derivada da abstração Produto possui a

implementação do método getResumo(), proporcionando uma base consistente e

previsível em todo o sistema. Isso não apenas reforça a consistência no

comportamento das subclasses, mas também facilita a manutenção e compreensão

do código, criando um ambiente no qual as expectativas quanto às funcionalidades

### essenciais são claras e invariáveis.

Essa abordagem proativa torna-se especialmente valiosa em projetos de médio

a grande porte, onde a padronização e a clareza podem reduzir significativamente a

complexidade do desenvolvimento e promover uma experiência de programação mais

### eficiente e confiável.

### 2 SÓ SEI QUE ALGO EU SEI

Herança... Classe abstrata... Método abstrato... Pacotes... Ufa! São muitos

conceitos legais e diferentes desde que começamos a estudar orientação a objetos.

Que tal a gente fazer um grande exercício para ver se está tudo compreendido?

### 2.1 Quem é que manda?

Na empresa da senhora Undina Souza Barbosa, a USB Systems, todos os

funcionários são cadastrados pelo nome, CPF e endereço. Todos também recebem

um salário fixo e um bônus semestral, mas as coisas começam a ficar diferentes

quando comparamos os Vendedores, os Desenvolvedores e os Gerentes.

- Os gerentes possuem uma sala, onde podem ser encontrados, que possui um número e um ramal telefônico. Os bônus dos gerentes são correspondentes a 5% do faturamento semestral que tiveram.
- Para os vendedores, não existem salas nem ramais. Seus bônus são correspondentes a 1,5% das vendas que realizaram no semestre.
- Para os programadores, existem apenas os ramais por onde podem ser contatados. Seus bônus são sempre de 2% sobre o salário fixo. É importante, também, obter um detalhamento em formato de texto com todos
### os dados de cada funcionário.

Juntando tudo o que estudamos até agora, você consegue criar as classes

necessárias para manipularmos os dados dos Vendedores, Desenvolvedores e

Gerentes? Fazendo inclusive a divisão por pacotes?

A correção desse exercício não envolve apenas o código, mas também a

### compreensão de vários conceitos que estudamos.

Primeiro, vamos pensar nas classes que irão compor o pacote model do nosso

sistema: Vendedores, Desenvolvedores e Gerentes. Essas classes possuem atributos

em comum, como nome, CPF, endereço e salário fixos, além do seu bônus semestral.

É mais interessante, portanto, criarmos uma superclasse chamada

Funcionario, com tudo o que os funcionários partilham.

Além disso, já aprendemos sobre os atributos de referência, como é o caso do

endereço. Portanto, teremos ainda uma quinta classe (endereço).

Vamos começar devagar. Primeiro, a classe Endereco:

package br.com.usbsystem.model;

public class Endereco { private String logradouro; private int numero; private String complemento; private String cep; private String cidade; private String estado;

public Endereco() { }

public Endereco(String logradouro, int numero, String complemento, String cep, String cidade, String estado) { this.logradouro = logradouro; this.numero = numero; this.complemento = complemento; this.cep = cep; this.cidade = cidade; this.estado = estado; }

public String getLogradouro() { return logradouro; }

public void setLogradouro(String logradouro) { this.logradouro = logradouro; }

public int getNumero() { return numero; }

public void setNumero(int numero) { this.numero = numero; }

public String getComplemento() { return complemento; }

public void setComplemento(String complemento) { this.complemento = complemento; }

public String getCep() { return cep; }

public void setCep(String cep) { this.cep = cep; }

public String getCidade() { return cidade; }

public void setCidade(String cidade) { this.cidade = cidade; }

public String getEstado() { return estado; }

public void setEstado(String estado) { this.estado = estado; }

public String getEnderecoCompleto() { return this.logradouro + "," + this.numero + "," + this.complemento + "," + this.cep + "," + this.cidade + "," + this.estado; } }

Código-fonte 17 – Classe Endereco do exercício proposto

Fonte: Elaborado pelo autor (2019)

Agora é hora de criarmos uma classe abstrata para todos os funcionários da

empresa. Essa classe terá os atributos comuns a todos os funcionários (nome,

endereço, CPF e salário fixo), além de métodos comuns a todos os funcionários. Além

disso, incluiremos os métodos getBonus() e getDetalhamento() como métodos

abstratos, visto que são obrigatórios para todos os funcionários, mas seu código

### mudará, dependendo do tipo de funcionário:

package br.com.usbsystem.model;

public abstract class Funcionario {

private String nome; private String cpf; private Endereco endereco; private double salarioFixo;

public Funcionario() { }

public Funcionario(String nome, String cpf, Endereco endereco, double salarioFixo) {

this.nome = nome; this.cpf = cpf; this.endereco = endereco; this.salarioFixo = salarioFixo; }

public String getNome() { return nome; }

public void setNome(String nome) { this.nome = nome; }

public String getCpf() { return cpf; }

public void setCpf(String cpf) { this.cpf = cpf; }

public Endereco getEndereco() { return endereco; }

public void setEndereco(Endereco endereco) { this.endereco = endereco; }

public double getSalarioFixo() { return salarioFixo; }

public void setSalarioFixo(double salarioFixo) { this.salarioFixo = salarioFixo; }

public abstract double getBonus();

public abstract String getDetalhamento();

}

Código-fonte 18 – Superclasse abstrata Funcionario do exercício proposto

Fonte: Elaborado pelo autor (2019)

A classe Gerente deve herdar da classe funcionário, incluir os atributos ramal,

sala, faturamentoSemestral e, além disso, os métodos que manipulam esses

atributos. Não podemos esquecer, também, de implementar o código dos métodos

abstratos getDetalhamento e getBonus que foram herdados da superclasse:

package br.com.usbsystem.model;

public class Gerente extends Funcionario { public int sala; public int ramal; public double faturamentoSemestral;

public Gerente() { super(); }

public Gerente(String nome, String cpf, Endereco endereco, double salarioFixo, int sala, int ramal, double faturamentoSemestral) { super(nome, cpf, endereco, salarioFixo); this.sala = sala; this.ramal = ramal; this.faturamentoSemestral = faturamentoSemestral; }

public int getSala() { return sala; }

public void setSala(int sala) { this.sala = sala; }

public int getRamal() { return ramal; }

public void setRamal(int ramal) { this.ramal = ramal; }

public double getFaturamentoSemestral() { return faturamentoSemestral; }

public void setFaturamentoSemestral(double faturamentoSemestral) { this.faturamentoSemestral = faturamentoSemestral; }

@Override public double getBonus() { return this.getFaturamentoSemestral() * 0.05; }

@Override public String getDetalhamento() { return "Nome: " + this.getNome() + "\nSala: " + this.getSala() + "\nRamal:" + this.getRamal() + "\nEndereco: " + this.getEndereco().getEnderecoCompleto() + "\nSalario mensal: R$" + this.getSalarioFixo() + "\nFaturamento Semestral: R$" + this.getFaturamentoSemestral() + "\nBônus semestral: " + this.getBonus();

}

} Código-fonte 19 – Subclasse Gerente do exercício proposto

Fonte: Elaborado pelo autor (2019)

A classe Programador deve herdar da classe funcionário, incluir o atributo ramal

e, além disso, os métodos que manipulam esse atributo. Não podemos esquecer de

implementar o código dos métodos abstratos getDetalhamento e getBonus que foram

### herdados da superclasse:

package br.com.usbsystem.model;

public class Programador extends Funcionario { public int ramal;

public Programador() { super(); }

public Programador(String nome, String cpf, Endereco endereco, Double salarioFixo, int ramal) { super(nome, cpf, endereco, salarioFixo); this.ramal = ramal; }

public int getRamal() { return ramal; }

public void setRamal(int ramal) { this.ramal = ramal; }

@Override public double getBonus() { return this.getSalarioFixo() * 0.02; }

@Override public String getDetalhamento() { return "Nome: " + this.getNome() + "\nRamal:" + this.getRamal() + "\nEndereco: " + this.getEndereco().getEnderecoCompleto() + "\nSalario mensal: R$" + this.getSalarioFixo() + "\nBônus semestral: " + this.getBonus(); } }

Código-fonte 20 – Subclasse Programador do exercício proposto

Fonte: Elaborado pelo autor (2019)

A classe “Vendedor” deve herdar da classe funcionário, incluir o atributo

vendasSemestrais e, além disso, os métodos que manipulam esse atributo. Não

podemos esquecer de implementar o código dos métodos abstratos getDetalhamento

e getBonus que foram herdados da superclasse:

package br.com.usbsystem.model;

public class Vendedor extends Funcionario { public double vendasSemestrais;

public Vendedor() { super(); }

public Vendedor(String nome, String cpf, Endereco endereco, double salarioFixo, double vendasSemestrais) { super(nome, cpf, endereco, salarioFixo); this.vendasSemestrais = vendasSemestrais; }

public double getVendasSemestrais() { return vendasSemestrais; }

public void setVendasSemestrais(double vendasSemestrais) { this.vendasSemestrais = vendasSemestrais; }

@Override public double getBonus() { return this.getVendasSemestrais() * 0.015; }

@Override public String getDetalhamento() { return "Nome: " + this.getNome() + "\nEndereco: " + this.getEndereco().getEnderecoCompleto() + "\nSalario mensal: R$" + this.getSalarioFixo() + "\nVendas no semestre: R$" + this.getVendasSemestrais() + "\nBônus semestral: " + this.getBonus(); } }

Código-fonte 21 – Subclasse Vendedor do exercício proposto

Fonte: Elaborado pelo autor (2019)

Por fim, basta criarmos as três classes ViewGerente, ViewProgramador e

ViewVendedor, para realizar o cadastro/alteração e exibição dos respectivos objetos,

fazendo com que o usuário insira todos os dados:

package br.com.usbsystems.view;

import br.com.usbsystem.model.Endereco; import br.com.usbsystem.model.Gerente; import java.util.Scanner;

public class ViewGerente { private static void exibirMenu() { System.out.println("Você deve selecionar uma operação:"); System.out.println("1-Cadastrar/Alterar gerente"); System.out.println("2-Exibir gerente"); System.out.println("3-Sair"); System.out.println("Digite o número da opção "); }

private static Gerente cadastrarGerente() { Gerente gerente = new Gerente(); Scanner sc = new Scanner(System.in); System.out.println("Informe nome do gerente: "); gerente.setNome(sc.nextLine()); System.out.print("Informe o nome da rua," + " o número, o complemento, " + "o CEP, " + "a cidade e o estado," + " teclando enter ao final de cada um : "); gerente.setEndereco(new Endereco(sc.nextLine(), Integer.parseInt(sc.nextLine()), sc.nextLine(), sc.nextLine(), sc.nextLine(), sc.nextLine())); System.out.println("Informe o CPF do gerente: "); gerente.setCpf(sc.nextLine()); System.out.println("Informe o salário fixo do gerente: "); gerente.setSalarioFixo(sc.nextDouble()); System.out.println("Informe o número da sala do gerente: "); gerente.setSala(sc.nextInt()); System.out.println("Informe o ramal do gerente: "); gerente.setRamal(sc.nextInt()); System.out.println("Informe o faturamento semestral do gerente: "); gerente.setFaturamentoSemestral(sc.nextDouble()); return gerente; }

public static void main(String[] args) { Scanner sc = new Scanner(System.in); Gerente gerente = null; int op; do { exibirMenu(); op = sc.nextInt(); switch (op){ case 1: gerente = cadastrarGerente(); break; case 2: if (gerente != null) System.out.println(gerente.getDetalhamento()); else System.out.println("Nenhum gerente cadastrado");

break; case 3: System.out.println("Finalizando o programa!"); break; default: System.out.println("Opção inválida"); }

} while (op != 3);

sc.close(); } }

Código-fonte 22 – Classe ViewGerente do exercício proposto

Fonte: Elaborado pelo autor (2019)

package br.com.usbsystems.view;

import br.com.usbsystem.model.Endereco; import br.com.usbsystem.model.Programador;

import java.util.Scanner;

public class ViewProgramador {

private static void exibirMenu() { System.out.println("Você deve selecionar uma operação:"); System.out.println("1-Cadastrar/Alterar programador"); System.out.println("2-Exibir programador"); System.out.println("3-Sair"); System.out.println("Digite o número da opção "); }

private static Programador cadastrarProgramador() { Programador programador = new Programador(); Scanner sc = new Scanner(System.in); System.out.println("Informe nome do programador: "); programador.setNome(sc.nextLine()); System.out.print("Informe o nome da rua, " + "o número, " + "o complemento, " + "o CEP, " + "a cidade e o estado, " + "teclando enter ao final de cada um : "); programador.setEndereco(new Endereco(sc.nextLine(), Integer.parseInt(sc.nextLine()), sc.nextLine(), sc.nextLine(), sc.nextLine(), sc.nextLine())); System.out.println("Informe o CPF do programador: "); programador.setCpf(sc.nextLine()); System.out.println("Informe o salário fixo do programador: "); programador.setSalarioFixo(sc.nextDouble()); System.out.println("Informe o ramal do programador: "); programador.setRamal(sc.nextInt()); return programador;

}

public static void main(String[] args) { Scanner sc = new Scanner(System.in); Programador programador = null; int op; do { exibirMenu(); op = sc.nextInt(); switch (op){ case 1: programador = cadastrarProgramador(); break; case 2: if (programador != null)

System.out.println(programador.getDetalhamento()); else System.out.println("Nenhum programador cadastrado"); break; case 3: System.out.println("Finalizando o programa!"); break; default: System.out.println("Opção inválida"); }

} while (op != 3);

sc.close(); } }

Código-fonte 23 – Classe ViewProgramador do exercício proposto

Fonte: Elaborado pelo autor (2019)

package br.com.usbsystems.view;

import br.com.usbsystem.model.Endereco; import br.com.usbsystem.model.Vendedor;

import java.util.Scanner;

public class ViewVendedor {

private static void exibirMenu() { System.out.println("Você deve selecionar uma operação:"); System.out.println("1-Cadastrar/Alterar vendedor"); System.out.println("2-Exibir vendedor"); System.out.println("3-Sair"); System.out.println("Digite o número da opção "); }

private static Vendedor cadastrarVendedor() { Vendedor vendedor = new Vendedor(); Scanner sc = new Scanner(System.in); System.out.println("Informe nome do vendedor: "); vendedor.setNome(sc.nextLine()); System.out.print("Informe o nome da rua," +

" o número, " + "o complemento, " + "o CEP, " + "a cidade e o estado, " + "teclando enter ao final de cada um : "); vendedor.setEndereco(new Endereco(sc.nextLine(), Integer.parseInt(sc.nextLine()), sc.nextLine(), sc.nextLine(), sc.nextLine(), sc.nextLine())); System.out.println("Informe o CPF do vendedor: "); vendedor.setCpf(sc.nextLine()); System.out.println("Informe o salário fixo do vendedor: "); vendedor.setSalarioFixo(sc.nextDouble()); System.out.println("Informe o total de vendas semestrais do vendedor: "); vendedor.setVendasSemestrais(sc.nextDouble()); return vendedor; }

public static void main(String[] args) { Scanner sc = new Scanner(System.in); Vendedor vendedor = null; int op; do { exibirMenu(); op = sc.nextInt(); switch (op){ case 1: vendedor = cadastrarVendedor(); break; case 2: if (vendedor != null) System.out.println(vendedor.getDetalhamento()); else System.out.println("Nenhum vendedor cadastrado"); break; case 3: System.out.println("Finalizando o programa!"); break; default: System.out.println("Opção inválida"); }

} while (op != 3);

sc.close(); } } Código-fonte 24 – Classe ViewVendedor do exercício proposto

Fonte: Elaborado pelo autor (2019)

Pronto! Tudo certinho? Conceitos compreendidos, programação na ponta dos

dedos e tudo vai ganhando forma. Vamos seguindo!

### 3 ESTUDOS DO POLIMORFISMO

O polimorfismo é como aquela peça-chave na programação que dá um toque

mágico ao código. Imagina você ter uma turma de personagens únicos, cada um com

suas próprias habilidades, mas todos capazes de se encaixar no mesmo papel quando

necessário. É como um elenco versátil em um teatro, onde, mesmo sendo diferentes,

todos podem desempenhar o mesmo papel com estilo próprio. O polimorfismo

adiciona uma dose de diversão e flexibilidade ao código, permitindo que objetos se

transformem em verdadeiros artistas da programação. Pronto para deixar seus

### objetos brilharem no palco do polimorfismo?

### 3.1 Você já sabe! Só não sabe ainda...

Polimorfismo parece um nome difícil para você decorar e que só apareceu

agora para te dar dor de cabeça? E se eu disser que você já sabe exatamente o que

ele é?

Quando criamos uma superclasse chamada *Videogame* e uma subclasse

chamada *Portatil*, que herda da classe *Videogame*, ao criamos o objeto *gameBoy*,

podemos nos referir a ele tanto como *Videogame* quanto como *Portatil*, não é? Isso é

o polimorfismo!

Figura 6 – Diagrama de classes da hierarquia de videogame e portátil

Fonte: Gerado por IA (2024)

A herança faz com que o Game Boy pertença à classe Portatil e à classe

Videogame. Isso faz com que este aparelho tenha as características dos dois

seguimentos.

Figura 7 – Game boy é um Videogame Portátil

Fonte: Gerado por IA (2024)

Essa é a cara do polimorfismo dentro da orientação a objetos. Vamos entender

### como esse conceito é simples?

### 3.1.1 O QUE É O POLIMORFISMO?

A definição que você mais vai ler/ouvir ao longo do seu estudo de programação

orientada a objetos é: “Polimorfismo vem do grego e significa *muitas formas.*”

Essa definição não está incorreta e está presente em diversos livros de

renomados autores da área de programação e na própria documentação que a Oracle

### oferece sobre o Java!

Figura 8 – Documentação do Java no site da Oracle

Fonte: Oracle (2024)

O problema é que a definição, por si só, não nos ajuda muito a entender

exatamente o que é o polimorfismo dentro de orientação a objetos.

Imagine que uma estrutura de programação, como um objeto, possa se

comportar de diferentes formas dentro do sistema de acordo com a situação que se

apresenta. Polimorfismo é exatamente isso, mas é um conceito muito abstrato.

Então, vamos nos lembrar de vezes que você usou o polimorfismo sem mesmo

### se dar conta disso?

### 3.1.2 POLIMORFISMO ESTÁTICO (OU SOBRECARGA DE MÉTODO)

Dê uma olhadinha nos construtores dessa classe a seguir:

public class Usuario { private String username; private String password; private String email;

public Usuario() { }

public Usuario(String username, String password) { this.username = username; this.password = password; }

public Usuario(String username, String password, String email) { this.username = username; this.password = password; this.email = email; } }

Código-fonte 25 – Construtores da classe Usuario

Fonte: Elaborado pelo autor (2024)

Criamos três construtores, com as seguintes assinaturas:

1) Usuario(),
2) Usuario(String username, String password),
3) Usuario(String username, String password, String email).
### Como saberemos qual construtor será usado?

O polimorfismo estático (ou sobrecarga de método) é o que permite que haja

um comportamento diferente (escolha de qual método será usado) justamente pela

forma como esse método for chamado. Se não passarmos nenhum parâmetro para o

construtor, o Java sabe que estamos usando o construtor de assinatura *Usuario()*.

Por outro lado, se passarmos duas Strings, ele saberá que estamos usando o

construtor de assinatura *Usuario(String username, String password)*. E, por fim, se

passarmos três Strings, ele saberá que estamos usando o construtor Usuario(String

### username, String password, String email).

public static void main(String[] args) {

Usuario us1 = new Usuario(); Usuario us2 = new Usuario("Admin", "123"); Usuario us3 = new Usuario("Admin", "123", "a@b.com");

}

Código-fonte 26 – Polimorfismo sendo usado para instanciar usando diferentes construtores

Fonte: Elaborado pelo autor (2024)

Nesse tipo de polimorfismo, determinamos o comportamento que será adotado

(qual método será executado) em tempo de compilação, ou seja, antes do programa

### começar a rodar.

Além dos construtores, outros métodos também podem ser implementados

com sobrecarga, definindo vários métodos com o mesmo nome em uma classe com

uma lista de parâmetros diferente. Isso permite criar métodos com funcionalidades

semelhantes, mas com diferentes formas de entrada ou comportamentos específicos.

Quando um método é chamado, o Java determina qual versão do método usar com

base nos tipos e na quantidade de argumentos passados, assim como foi realizado

nos construtores.

No exemplo, criamos uma classe produto com os atributos nome e preço,

implementamos os getters e setters, e os construtores com todos os atributos e

padrão.

Nessa classe, implementamos dois métodos que calcula o valor do produto

com desconto. O primeiro método recebe como argumento um número do tipo double,

que será o valor em reais para o desconto. O segundo método recebe uma String

como parâmetro, que representa um cupom, caso o cupom informado seja “FIAP20”,

### um desconto de 20% será aplicado.

package br.com.fiap.loja.model;

public class Produto {

private String nome;

private double preco;

public Produto() {}

public Produto(String nome, double preco) {

this.nome = nome;

this.preco = preco;

}

public double calcularDesconto(double valorDesconto){

return preco -valorDesconto;

}

public double calcularDesconto(String cupom){

if (cupom.equals("FIAP20"))

return preco * 0.8;

return preco;

}

### public String getNome() {

return nome;

}

### public void setNome(String nome) {

this.nome = nome;

}

### public double getPreco() {

return preco;

}

### public void setPreco(double preco) {

this.preco = preco;

}

}

Código-fonte 27 – Exemplo de sobrecarga de métodos

Fonte: Elaborado pelo autor (2024)

É possível implementar mais métodos para calcular o desconto na classe

Produto, desde que a lista de parâmetros seja diferente: no tipo, ordem ou quantidade.

Por exemplo, podemos adicionar mais um método que recebe um número inteiro, que

representa o desconto em porcentagem (10%, 20% etc.).

### public double calcularDesconto(int porcentagem){

return preco -preco * porcentagem/100;

}

Código-fonte 28 – Mais um exemplo de sobrecarga de métodos

Fonte: Elaborado pelo autor (2024)

Agora vamos na classe Main para instanciar um produto, pedindo para o

usuário informar o nome e preço.

Depois, vamos implementar um menu para que o usuário escolha o tipo de

desconto que será aplicado, ler o valor necessário e exibir o valor do produto com o

desconto aplicado. Bora lá!

import br.com.fiap.loja.model.Produto;

import java.util.Scanner;

public class Main {

public static void main(String[] args) {

Scanner sc = new Scanner(System.in);

System.out.println("Digite o nome do produto");

String nome = sc.next() + sc.nextLine();

System.out.println("Digite o preço do produto");

double preco = sc.nextDouble();

Produto produto = new Produto(nome, preco);

System.out.println("Escolha um tipo de desconto:

\n1-Valor em reais \n2-Valor em porcentagem \n3-Cupom de

desconto");

int op = sc.nextInt();

switch (op){

case 1:

System.out.println("Digite o valor do

desconto");

double desconto = sc.nextDouble();

//calcula e exibe o valor com desconto em

reais (double)

System.out.println("Valor com desconto: "

+ produto.calcularDesconto(desconto));

break;

case 2:

System.out.println("Digite o valor em

porcentagem");

int porcentagem = sc.nextInt();

//calcula e exibe o valor com o desconto

em porcentagem (int)

System.out.println("Valor com desconto: "

+ produto.calcularDesconto(porcentagem));

break;

case 3:

System.out.println("Digite o cupom de

desconto");

String cupom = sc.next() + sc.nextLine();

//calcula e exibe o valor com desconto com

cupom (String)

System.out.println("Valor com desconto: "

+ produto.calcularDesconto(cupom));

break;

default:

System.out.println("Opção inválida");

}

sc.close();

}

}

Código-fonte 29 – Testando os métodos sobrecarregados

Fonte: Elaborado pelo autor (2024)

### 3.1.3 POLIMORFISMO DINÂMICO (SOBRESCRITA DE MÉTODO)

Para entendermos o polimorfismo dinâmico, vamos pensar em um cenário em

que possamos aplicar a ideia de herança.

Imaginemos que exista a superclasse Funcionario. Para fins didáticos, não

vamos imaginar quais são os atributos e métodos dessa classe, vamos apenas supor

que ela possui um método chamado getSaudacao(), que retorna uma String com a

frase: “Servimos bem para servir sempre” e é chamado na hora de inserir assinaturas

### em e-mail e mensagens para clientes.

public class Funcionario { public String getSaudacao() { return "Servimos bem para servir sempre!"; } }

Código-fonte 30 – A classe Funcionario com o método getSaudacao()

Fonte: Elaborado pelo autor (2024)

Imagine agora que exista uma classe chamada Vendedor, que herda da classe

funcionário, mas que também implementa o método getSaudacao(), sobrepondo (ou

modificando) a implementação do método do pai com a sua própria implementação,

que retorna a frase: “Vendemos mais, vendemos tudo!”.

public class Vendedor extends Funcionario { @Override public String getSaudacao() { return "Vendemos mais, vendemos tudo!"; } }

Código-fonte 31 – A subclasse Vendedor com o método getSaudacao() sobrepondo o método da superclasse

Fonte: Elaborado pelo autor (2024)

O que ocorrerá quando a main a seguir for executada?

public class TestandoPolimorfismo {

public static void main(String[] args) { Funcionario funcionario = new Funcionario(); System.out.println(funcionario.getSaudacao()); //Executa o método do funcionario

Vendedor vendedor = new Vendedor(); System.out.println(vendedor.getSaudacao()); //Executa o método do vendedor

Funcionario teste = new Vendedor(); System.out.println(teste.getSaudacao()); //Executa qual método? }

}

Código-fonte 32 – Demonstrando o polimorfismo dinâmico

Fonte: Elaborado pelo autor (2024)

Os dois primeiros prints estão fáceis, os métodos de suas respectivas classes

serão invocados. Mas e o último print?

Durante a compilação do código, o Java não detecta que nenhuma ação

precisa ser tomada, uma vez a variável “teste” do tipo Funcionario está sendo utilizada

para armazenar um objeto do tipo Vendedor, e como um Vendedor é um Funcionário

(pela herança) está tudo bem. Em tempo de execução, ele executará o método

getSaudacao() da classe Funcionario ou da classe Vendedor?

Figura 9 – Resultado da execução da main com polimorfismo dinâmico

Fonte: Elaborado pelo autor (2024)

Durante o tempo de execução do programa, a JVM percebeu que o objeto

armazenado na variável *teste* tinha sido inicializado como vendedor e, portanto,

deveria se comportar como um objeto dessa classe.

Aí está o polimorfismo dinâmico: em tempo de execução é analisado pela JVM

o comportamento correto que um objeto deve ter.

### Como a JVM consegue decidir?

No exemplo anterior, ambas as classes possuíam o método getSaldacao() e a

JVM foi capaz de chamar o método da classe Vendedor, pois na memória existia um

objeto da classe vendedor instanciado. Já a declaração como Funcionário teste serviu

apenas como ponteiro para este objeto na memória.

Vamos supor agora que a classe Vendedor tivesse um método que a classe

Funcionário não tenha. Vamos supor o método getPercentualDeComissao();

Desta forma, alteramos a classe Vendedor para implementar o novo método:

public class Vendedor extends Funcionario {

@Override public String getSaudacao() { return "Vendemos mais, vendemos tudo!"; }

public double getPercentualDeComissao() { return 12; }

}

Código-fonte 33 – Criação de método exclusivo para a classe filha

Fonte: Elaborado pelo autor (2024

Ao tentar acessar o novo método ocorrerá erro de compilação.

public class TestandoPolimorfismo {

public static void main(String[] args) { Funcionario funcionario = new Funcionario(); System.out.println(funcionario.getSaudacao()); //Executa o método do funcionario

Vendedor vendedor = new Vendedor(); System.out.println(vendedor.getSaudacao()); //Executa o método do vendedor

Funcionario teste = new Vendedor(); System.out.println(teste.getSaudacao()); //Executa o método do vendedor System.out.println(teste.getPercentualDeComissao()); //Erro }

}

Código-fonte 34 – Erro: Não é possível resolver o método 'getPercentualDeComissao' no 'Funcionario'

Fonte: Elaborado pelo autor (2024)

Este erro acontece pois o método getPercentualDeComissao() não está

presente na classe Funcionário, entretanto está sendo chamado fora de contexto.

E agora? O que eu faço? Bom, primeiramente, podemos concluir que Vendedor

pode se comportar como Funcionário, mas Funcionário não pode se comportar como

Vendedor.

Existem duas maneiras para acessarmos o método exclusivo da classe filha e

### manter os benefícios do polimorfismo:

### 1º) Utilizar o cast:

public class TestandoPolimorfismo {

public static void main(String[] args) { Funcionario funcionario = new Funcionario(); System.out.println(funcionario.getSaudacao()); //Executa o método do funcionario

Vendedor vendedor = new Vendedor(); System.out.println(vendedor.getSaudacao()); //Executa o método do vendedor

Funcionario teste = new Vendedor(); System.out.println(teste.getSaudacao()); //Executa o método do vendedor System.out.println(((Vendedor) teste).getPercentualDeComissao()); }

} Código-fonte 35 – Utilizando CAST para acesso de método na classe filha

Fonte: Elaborado por Benefrancis do Nascimento (2024)

O cast é uma conversão, é quando convertemos um valor de um tipo para outro

tipo. Apesar de funcionar, o cast não é a forma mais legível de resolver o problema.

2º) Valer-se da inferência automática de tipos (disponível a partir da versão 10

do Java) ao declarar a variável teste:

public class TestandoPolimorfismo {

public static void main(String[] args) { Funcionario funcionario = new Funcionario(); System.out.println(funcionario.getSaudacao()); //Executa o método do funcionario

Vendedor vendedor = new Vendedor(); System.out.println(vendedor.getSaudacao()); //Executa o método do vendedor

var teste = new Vendedor(); System.out.println(teste.getSaudacao()); //Executa o método do vendedor System.out.println(teste.getPercentualDeComissao()); }

} Código-fonte 36 – Utilizando a inferência de tipos

Fonte: Elaborado pelo autor (2024)

No código acima utilizamos a inferência de tipos que é uma técnica usada por

linguagens tipadas estaticamente, na qual os tipos de variáveis podem ser inferidos

de acordo com o contexto pelo compilador. O Java é uma linguagem de programação

fortemente tipada; ou seja, é necessário manifestar o tipo de dado que será utilizado

ao se declarar uma variável, mas a partir da versão 10 passou a permitir a

possibilidade de declarar variáveis locais utilizando a inferência de tipos. A intenção

foi fornecer ao programador uma opção, não uma obrigação. As variáveis inferidas

devem ser inicializadas de imediato e seu tipo não mudará no decorrer da execução

do programa.

Atenção: O var só poderá ser utilizado no contexto de métodos em variáveis

locais.

### 3.1.4 REAL UTILIDADE DO POLIMORFISMO

Como você é um estudante dedicado, já entendeu bem a utilidade de usarmos

herança. Afinal, é graças a essa propriedade da Orientação a Objetos que podemos

criar uma classe abstrata mais genérica e, depois, subclasses que particularizem

### métodos e atributos mais específicos.

Observe um problema simples que o polimorfismo pode nos ajudar a resolver:

em uma loja que vende diversos instrumentos musicais, como guitarras, baterias e

baixos, além de uma série de particularidades que cada um desses instrumentos

possui (bateria, por exemplo, possui número de tambores, enquanto a guitarra não),

há uma bem gritante: as baterias só podem ser retiradas na loja pessoalmente. Não

podem ser enviadas por correio, por conta do tamanho. Como você faria para exibir

ou não a forma de entrega, dependendo do tipo de produto em uma lista com todos

os produtos?

Se a sua resposta mental for: “É só fazer um if”, você pode não estar extraindo

tudo de bom que a Orientação a Objetos e o polimorfismo têm para oferecer.

Veja só: vamos criar a classe Produto, Guitarra e Bateria em versões bem

simplificadas e incompletas, apenas para partirmos de um exemplo escrito em forma

de código.

public abstract class Produto { public String nome; public String marca;

public Produto() { }

public Produto(String nome, String marca) { this.nome = nome; this.marca = marca; }

public String getNome() { return nome; }

public Produto setNome(String nome) { this.nome = nome; return this; }

public String getMarca() { return marca; }

public Produto setMarca(String marca) { this.marca = marca; return this; }

public String getFormaEntrega() { return "Entregamos esse produto"; }

@Override public String toString() { final StringBuilder sb = new StringBuilder("Produto{"); sb.append("nome='").append(nome).append('\''); sb.append(", marca='").append(marca).append('\''); sb.append('}'); return sb.toString(); } }

Código-fonte 37 – Superclasse abstrata Produto

Fonte: Elaborado pelo autor (2024)

public class Bateria extends Produto { public Integer numeroTambores;

public Bateria() { super(); }

public Bateria(String nome, String marca, Integer numeroTambores) { super(nome, marca); this.numeroTambores = numeroTambores;

}

public Integer getNumeroTambores() { return numeroTambores; }

public Bateria setNumeroTambores(Integer numeroTambores) { this.numeroTambores = numeroTambores; return this; }

@Override public String getFormaEntrega() { return "Apenas retirada na loja!"; }

@Override public String toString() { final StringBuilder sb = new StringBuilder("Bateria{"); sb.append("numeroTambores=").append(numeroTambores); sb.append(", nome='").append(nome).append('\''); sb.append(", marca='").append(marca).append('\''); sb.append('}'); return sb.toString(); } }

Código-fonte 45 - Subclasse Bateria

Fonte: Elaborado pelo autor (2024)

public class Guitarra extends Produto { public String material;

public Guitarra() { super(); }

public Guitarra(String nome, String marca, String material) { super(nome, marca); this.material = material; }

public String getMaterial() { return material; }

public Guitarra setMaterial(String material) { this.material = material; return this; }

@Override public String getFormaEntrega() { return "Entregamos por correios ou retirada!"; }

@Override

public String toString() { final StringBuilder sb = new StringBuilder("Guitarra{"); sb.append("material='").append(material).append('\''); sb.append(", nome='").append(nome).append('\''); sb.append(", marca='").append(marca).append('\''); sb.append('}'); return sb.toString(); } }

Código-fonte 38 – Subclasse Guitarra

Fonte: Elaborado pelo autor (2024)

Para atingirmos o desafio proposto (listar todos os produtos e suas formas de

entrega), poderíamos criar um Array com todas as Baterias e outro com todas as

Guitarras. Isso seria contraproducente para a máquina e para o programador, os dois

### tendo que lidar com dois Arrays.

Então, vamos fazer isso criando uma lista que só suporte que sejam inseridos

### Produtos dentro dela.

import java.util.ArrayList;

public class ListandoPolimorfismo {

public static void main(String[] args) { var produtos = new ArrayList<Produto>(); }

}

Código-fonte 39 – ArrayList produtos

Fonte: Elaborado pelo autor (2024)

A ArrayList é, basicamente, uma estrutura que permite armazenar diversos

objetos dentro de si. Como definimos que essa ArrayList suporta todos os objetos do

tipo Produto, as características da orientação a objetos nos permitirão inserir tanto

baterias quanto guitarras dentro da lista, uma vez que ambas as classes (Bateria,

### Guitarra) herdam de produto.

import java.util.ArrayList;

public class ListandoPolimorfismo { public static void main(String[] args) {

var produtos = new ArrayList<Produto>();

*//sintaxe lista.add(objeto aceito pela lista)* produtos.add(new Bateria("HD-1", "Roland", 7)); produtos.add(new Guitarra("T-506C", "Tagima", "Mapple")); produtos.add(new Bateria("Premium", "Pinguim", 5));

}

}

Código-fonte 40 – Inserindo objetos do tipo Bateria e Guitarra na ArrayList

Fonte: Elaborado pelo autor (2024)

Nosso objetivo é, então, exibir a forma de entrega de cada um dos produtos

que estão na lista. São objetos do tipo Guitarra e Bateria, mas não precisamos checar

o tipo de cada um deles na hora de exibir a mensagem.

O polimorfismo nos garante que, em tempo de execução do programa, a JVM

será capaz de avaliar se um objeto é Guitarra ou Bateria e disparar o método

getFormaEntrega correspondente.

import java.util.ArrayList;

public class ListandoPolimorfismo {

public static void main(String[] args) {

var produtos = new ArrayList<Produto>();

*//sintaxe lista.add(objeto aceito pela lista)* produtos.add(new Bateria("HD-1", "Roland", 7)); produtos.add(new Guitarra("T-506C", "Tagima", "Mapple")); produtos.add(new Bateria("Premium", "Pinguim", 5));

*//looping que executa para cada objeto do tipo Produto* *//presente na lista produtos* for (var produtoNaLista : produtos) { System.*out*.println("O produto: " + produtoNaLista + " tem forma de entrega: " + produtoNaLista.getFormaEntrega()); }

}

}

Código-fonte 41 – Uso do polimorfismo para cada objeto na ArrayList

Fonte: Elaborado pelo autor (2024)

**Dica:** mais importante do que decorar o conceito de polimorfismo, é lembrar que ele existe, e essa é uma grande vantagem da orientação a objetos!

### REFERÊNCIAS

ANICHE, Mauricio. **Orientação a Objetos e SOLID para Ninjas: Projetando Classes** **Flexíveis.** São Paulo: Casa do Código, 2018.

BLOCH, Joshua. **Java Efetivo: As Melhores Práticas Para a Plataforma Java**. São Paulo: Pearson, 2019.

COLHO, Alex. **Java com Orientação a Objetos**. Rio de Janeiro: Ciência Moderna,

2012. DEITEL P, DEITEL H. **Java Como Programar.** 10ª ed. Pearson, 2016. HORSTMANN, Cay; CORNELL, Gary. **Core Java. Volume I - Fundamentos. 8.ed**. São Paulo: Pearson 2009. LEITE, Thiago; **Orientação a Objetos: Aprenda seus Conceitos e suas** **Aplicabilidades de Forma Efetiva**. São Paulo: Casa do Código, 2020. SIERRA, Kathy; BATES, Bert. **Use a cabeça! Java**. Rio de Janeiro: Alta Books, 2010 SCHILDT, Herbert. **Java: A Referência Completa**. São Paulo: Pearson, 2019. TURINI, Rodrigo. **Java 9 Interativo, Reativo e Modularizado**. São Paulo: Casa do Código, 2017.