### Conceitos e Paradigma de POO

## A FANTÁSTICA FÁBRICA DE SOFTWARE

# CONCEITOS E PARADIGMA DE POO

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Separar os ingredientes faz parte do paradigma do bolo........................ 5

Figura 2 – Diagrama de solução procedural para média aritmética.......................... 7

Figura 3 – Ao reunir as características marcantes e relevantes, podemos criar a

classe “Personagem” ................................................................................................ 11

Figura 4 – Essa conta de luz armazena vários dados que fazem dela uma conta de

luz: os atributos......................................................................................................... 12

Figura 5 – Lançar um feitiço é uma ação produzida pela classe ao qual o

Personagem Mágico pertence.................................................................................. 13

Figura 6 – Os personagens acima são objetos (instâncias) da classe

PersonagemMagico .................................................................................................. 14

Figura 7 – Um martelo é uma ótima ferramenta para bater pregos, mas ele é

péssimo para parafusar............................................................................................. 16

### SUMÁRIO

1 CONCEITO E PARADIGMA DE POO ................................................................... 4
2 INTRODUÇÃO....................................................................................................... 5

2.1 Afinal, o que é um paradigma em linguagem de programação?......................... 5
2.1.1 Então existem diferentes formas de programar!.............................................. 6
2.1.2 Os conceitos básicos da Orientação a Objetos............................................... 8
2.2 Conceitos Básicos............................................................................................... 9
2.4 Por que todo desenvolvedor precisa entender os paradigmas?......................... 15
REFERÊNCIAS......................................................................................................... 17

### 1 CONCEITO E PARADIGMA DE POO

Iniciaremos a nossa jornada na programação orientada a objetos com a linguagem de programação Java. Já falamos sobre essa poderosa linguagem de programação e apresentamos as ferramentas necessárias para o desenvolvimento.

É muito bom deixar claro que a programação Orientada a Objetos não é uma exclusividade do Java. Diversas linguagens de programação adotam este paradigma e, em geral, atualmente, as linguagens de programação adotam mais de um paradigma.

Você já avançou bastante no design de software até aqui, mas, agora, com uma pitada a mais de sabor, chegou o momento da receita. Mas, calma, se você não tem tanta afinidade com os preparos culinários, não tem problema, nossa delícia tem a ver com o paradigma da linguagem de programação orientada a objetos. É que usaremos o passo a passo de uma receita para explicar isso com mais detalhes. Está pronto? Tigela e colher nas mãos, ops... computador na mão e vamos em frente.

### 2 INTRODUÇÃO

### 2.1 Afinal, o que é um paradigma em linguagem de programação?

Quando vamos fazer um bolo, existem diversas etapas durante o processo de preparo para que o resultado seja delicioso. Separar todos os ingredientes, medir, misturar os ingredientes secos, misturar os líquidos, acrescentar o fermento, bater e assar (viu só como estudar programação pode ser saboroso?). A sequência de tarefas que foi proposta agora é um paradigma: devemos sempre iniciar separando os ingredientes, seguir medindo, partir para a mistura dos secos, dos líquidos, do fermento e só então bater a massa e assar.

Figura 1 – Separar os ingredientes faz parte do paradigma do bolo

Fonte: Freepik (2023)

O paradigma é, portanto, um exemplo-guia, um modelo ou uma **forma de** **pensar** a solução para um problema. Em programação de computadores, um paradigma é a maneira como pensamos e lidamos com as estruturas de programação, em qualquer programa que vamos fazer.

### 2.1.1 Então existem diferentes formas de programar!

Sozinho, sem a ajuda de ninguém, você deve ter chegado à conclusão do que vai motivar nosso estudo: existem outras formas de programar. Sim! Até este momento, quando fazíamos um programa, obedecíamos a uma sequência bem definida: entrada, processamento e saída. Além disso, criávamos **variáveis** para armazenar valores temporariamente e **funções** para executarmos tarefas específicas. Essas funções, também chamadas de procedimentos, serviam para modularizar um programa e, a todo momento, podíamos chamar cada uma delas a fim de realizar uma tarefa específica.

Infelizmente, no paradigma procedural faltam recursos para tornar a relação entre os dados e os procedimentos mais próxima da realidade. Um exemplo simples é o de um programa que calcula a média aritmética entre duas notas de um aluno de um colégio:

Figura 2 – Diagrama de solução procedural para média aritmética

Fonte: Elaborado pelo autor (2023)

Quem faz a relação entre os valores das notas do aluno com a média obtida e o aluno em questão é o programador. Não há **nada** no paradigma usado que garanta que as notas pertençam ao aluno, ou mesmo que a nota e o aluno são informações que têm relação.

Imagine fazer um sistema de gestão escolar completo, criando variáveis e funções para cada elemento que quisermos representar no sistema: alunos,

funcionários, professores, boletins, provas, calendários, turmas etc. Seria um trabalho imenso, que demandaria tempo de desenvolvimento e tempo de manutenção. Foi para resolver o problema de conseguirmos representar elementos reais no ambiente virtual que nasceu outro paradigma de programação: a orientação a objetos.

### 2.1.2 Os conceitos básicos da Orientação a Objetos

A Programação Orientada a Objetos (POO) é um paradigma de programação poderoso e amplamente utilizado, que revolucionou a forma como desenvolvemos software. A POO é um estilo de programação que se baseia na ideia de que o mundo real pode ser modelado por meio de objetos. Esses objetos são representações de entidades ou conceitos do mundo real e contêm tanto seus atributos (características) quanto seus comportamentos (ações). A interação entre os objetos ocorre através de troca de mensagens, em que um objeto solicita a outro objeto que execute algum comportamento específico. É um modelo que visa estruturar o código de forma mais organizada, modular e reutilizável. Para ilustrar, consideremos um carro, aquele que você pode estar usando atualmente. Essa "entidade" detém informações específicas, como o tipo de motor, capacidade do tanque de combustível, tamanho dos pneus, se possui tração nas quatro rodas ou apenas em duas, tamanho do chassi, entre outros detalhes. Além disso, o carro é capaz de realizar diversas operações, como ligar, desligar, acelerar, frear, virar, entre outras. Agora, como o carro é fabricado no mundo real? Quais componentes o constituem? Podemos fazer um paralelo de como as coisas são construídas no mundo real e no desenvolvimento de sistemas que utiliza o paradigma orientado a objetos. Essa "entidade" carro é construída a partir de diversos "componentes" como o motor, transmissão, tanque de combustível, sistema de suspensão, volante, bancos, faróis, entre outros. Cada um desses componentes pode carregar informações próprias, ter funcionalidades específicas e ser composto por peças menores. E para que o carro funcione adequadamente, todos esses componentes devem estar interconectados e colaborar harmoniosamente.

Esse princípio encontra aplicação no desenvolvimento de sistemas com a abordagem orientada a objetos. Um software é composto por múltiplos objetos que interagem entre si. Cada objeto assume responsabilidades definidas dentro do sistema, assim como os componentes de um carro têm funções bem definidas:

- Motor: gera energia mecânica.
- Transmissão: controla a distribuição da potência.
- Sistema de suspensão: proporciona conforto e estabilidade.
- Volante: direciona a direção do carro.
- Faróis: iluminam o caminho à noite.
- Entre outros componentes com funções específicas. Essa abordagem oferece vantagens, como a possibilidade de reutilização de
código e facilidade na manutenção. Similar ao mundo real, um componente de um carro (motor, sistema de suspensão, faróis etc.) pode ser incorporado a diferentes modelos de automóveis. Se um componente apresenta falhas, pode ser substituído de forma relativamente direta, assim como no desenvolvimento de sistemas. Vantagens da POO

- Reutilização de código: objetos podem ser reutilizados em diferentes partes do programa.
- Modularidade: o código é dividido em classes e objetos independentes.
- Manutenção facilitada: mudanças em um objeto não afetam diretamente outros objetos.
- Abstração: foco nos aspectos importantes e ocultamento dos detalhes complexos.
### 2.2 Conceitos Básicos

Vamos falar sobre os tópicos principais da programação orientada a objetos, para depois nos aprofundarmos nos conceitos de forma prática.

Tudo começa pela classe, que é um bloco de construção fundamental na programação orientada a objetos. Ela serve como um modelo para criar objetos, especificando seus atributos (variáveis) e comportamentos (métodos). Atributos são variáveis que armazenam valores, como o nome e preço de um produto. Já os métodos são ações que o objeto pode executar, realizar um pagamento, calcular o frete etc. Dentro da programação orientada a objetos existem quatro pilares: encapsulamento, herança, polimorfismo e abstração. Encapsulamento é o princípio de esconder detalhes internos do objeto e expor apenas uma interface bem definida para o mundo exterior. A herança permite criar uma classe baseada em outra classe existente, herdando seus atributos e métodos. Isso promove a reutilização de código e a criação de hierarquias de classes, permitindo que classes filhas herdem características das classes pai. O polimorfismo permite que objetos de diferentes classes sejam tratados de maneira uniforme através de uma classe base comum. Isso permite escrever código mais genérico e flexível, adaptando-se automaticamente às diferentes classes que implementam o mesmo contrato. A abstração é a representação de um objeto do mundo real em forma de código, enfocando apenas os detalhes relevantes e ignorando aqueles irrelevantes. Isso ajuda a simplificar o design e a melhorar a compreensão do código.

### 2.3 Classes

Imagine que você está construindo um mundo de personagens mágicos. Cada personagem tem sua própria personalidade, habilidades especiais e coisas que eles podem fazer. Agora, para criar e controlar esses personagens de maneira organizada, você precisa de um plano ou modelo que defina quem eles são e o que podem fazer. Isso é exatamente o que uma classe faz. Uma classe é como um esboço detalhado que você cria antes de fazer um desenho. Ela descreve como cada personagem será, o que eles terão e como eles vão agir.

Figura 3 – Ao reunir as características marcantes e relevantes, podemos criar a classe “Personagem”

Fonte: Gerado por IA (2023)

Dentro dessa classe, você define "atributos", que são como as características únicas de cada personagem. Por exemplo, você pode ter um atributo chamado "cor do cabelo" ou "poder mágico". Esses atributos ajudam a definir o que torna cada personagem especial.

Figura 4 – Essa conta de luz armazena vários dados que fazem dela uma conta de luz: os atributos

Fonte: Neoenergia (2023)

Além disso, você também coloca "métodos" na classe. Esses métodos são como as ações que os personagens podem realizar. Eles podem ser coisas como "lançar feitiço", "voar" ou "falar com animais". Cada método contém instruções detalhadas sobre como o personagem realiza essa ação específica.

Figura 5 – Lançar um feitiço é uma ação produzida pela classe ao qual o Personagem Mágico

pertence

Fonte: Gerado por IA (2023)

Agora, quando você quer criar um personagem no seu mundo mágico, você usa a classe como um plano para construí-lo. Você preenche os detalhes específicos, como a cor do cabelo e o poder mágico, e cria um personagem único, baseado na estrutura definida nesta classe.

Figura 6 – Os personagens acima são objetos (instâncias) da classe PersonagemMagico

Fonte: Gerado por IA (2023)

Resumindo, uma classe é como um plano detalhado para criar objetos em seu programa. Ela define quais características esses objetos terão (os atributos) e o que eles podem fazer (os métodos). Essa estrutura organizada e detalhada torna mais fácil criar e controlar os objetos em um sistema de maneira eficiente e organizada.

### 2.4 Por que todo desenvolvedor precisa entender os paradigmas?

Desenvolver um sensor que compõe um sistema de IoT, um *ERP*, um aplicativo para lista de compras ou um chatbot para treinamento interno de funcionários parecem ser tarefas com algumas coisas em comum? O que acha? Sim? Veja: todas são
soluções computacionais, precisam de um programador e todas... er.... Pensando
bem, será que elas são atividades assim tão parecidas? Ao desenvolver um sensor para o sistema de IoT, por exemplo, provavelmente vamos utilizar uma linguagem de programação estruturada, como a linguagem C. Isso vai nos permitir usar menos recursos computacionais e realizar tarefas simples de forma relativamente rápida, afinal, um sensor para esse sistema só precisa fazer uma leitura de dados e um envio. No caso do ERP, o cenário muda bastante. Como representar todas as entidades que compõem o sistema principal? Como representar as interações entre os clientes, produtos e vendedores de maneira que correspondam à realidade? O Java, com seu paradigma orientado a objetos, será uma solução melhor do que a linguagem C. Para desenvolver um aplicativo de lista de compras, mais de uma solução parece ser viável. Escolher um paradigma estruturado, porém, pode ser uma escolha que atrapalhará a **escalabilidade** desse sistema no futuro, quando seu aplicativo passar a ter capacidade de interagir com outros usuários e suas listas. Por fim, no caso do chatbot, em que será necessário aplicar lógica muito mais do que procedimentos, uma linguagem do paradigma de Lógica e Matemática pode oferecer mais recursos ao desenvolvedor.

Figura 7 – Um martelo é uma ótima ferramenta para bater pregos, mas ele é péssimo para parafusar

Fonte: Freepik (2023)

Quando pensamos nesse cenário, é evidente a vantagem para um desenvolvedor conhecer os diferentes paradigmas e linguagens existentes no mercado: ele precisará analisar qual é a melhor ferramenta para o problema que quer resolver no momento. A partir de hoje, mais do que pensar em “qual linguagem eu devo aprender agora”, pense: “qual é o tipo de problema que eu quero resolver?”. E aí, já sabe? Sobre o sistema de gestão, já demos uma dica! Vamos avançar e conhecer mais desse paradigma da orientação a objetos com a linguagem Java.

### REFERÊNCIAS

ANICHE, Mauricio. Orientação a Objetos e SOLID para Ninjas: Projetando Classes Flexíveis. São Paulo: Casa do Código, 2018. BLOCH, Joshua. Java Efetivo: As Melhores Práticas Para a Plataforma Java. São Paulo: Pearson, 2019. COELHO, Alex. **Java com Orientação a Objetos**. Rio de Janeiro: Ciência Moderna,

2012. DEITEL P, DEITEL H. **Java Como Programar, 10ª ed.** Pearson, 2016. HORSTMANN, Cay; CORNELL, Gary. **Core Java. Volume I-Fundamentos. 8.ed**. São Paulo: Pearson 2009. LEITE, Thiago; Orientação a Objetos: Aprenda seus Conceitos e suas Aplicabilidades de Forma Efetiva. São Paulo: Casa do Código, 2020. SIERRA, Kathy; BATES, Bert. **Use a cabeça! Java**. Rio de Janeiro: Alta Books, 2010 SCHILDT, Herbert. Java: A Referência Completa. São Paulo: Pearson, 2019. TURINI, Rodrigo. Java 9 Interativo, Reativo e Modularizado. São Paulo: Casa do Código, 2017.