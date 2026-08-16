## Biblioteca JSP

# BIBLIOTECA JSP

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

## LISTA DE FIGURAS

Figura 1 – Recuperação do atributo usuário por meio de EL na página JSP..... 8

Figura 2 – Resultado na página JSP com EL..................................................... 9

Figura 3 – Resultado da operação da EL realizando validação........................ 10

Figura 4 – Resultado da página exemplo1.jsp que envia dados para outra página

JSP.................................................................................................................... 14

Figura 5 – Resultado da página exemplo2.jsp com os dados que foram enviados da

página exemplo1.jsp......................................................................................... 15

Figura 6 – Resultado da página exemplo1.jsp com *Scriptlets*.......................... 19

Figura 7 – Resultado da página exemplo1.jsp com *TagLibs*............................ 20

Figura 8 – Estrutura de pastas Eclipse............................................................. 22

Figura 9 – *Jars* das *TagLibs* na pasta lib.......................................................... 23

Figura 10 – Resultado da página exemplo1.jsp com a TagLib forEach............ 27

Figura 11 – Resultado da página de formatação de data................................. 32

Figura 12 – Resultado da página de formatação de números.......................... 35

Figura 13 – Criando um projeto web – Parte 1................................................. 36

Figura 14 – Criando um projeto web – Parte 2................................................. 37

Figura 15 – Criando um projeto web – Parte 3................................................. 38

Figura 16 – Criando uma página JSP – Parte 1................................................ 39

Figura 17 – Criando uma página JSP – Parte 2................................................ 40

Figura 18 – Criando o formulário – Parte 1....................................................... 42

Figura 19 – Criando o formulário – Parte 2....................................................... 42

Figura 20 – Execução da página JSP de cadastro de produto......................... 44

Figura 21 – Criação da classe *Servlet* – Parte 1............................................... 44

Figura 22 – Criação da classe *Servlet* – Parte 2............................................... 45

Figura 23 – Criação da classe *Java Bean* Produto – Parte 1........................... 46

Figura 24 – Criação da classe *Java Bean* Produto – Parte 2........................... 47

Figura 25 – Configuração das bibliotecas JSTL................................................ 51

Figura 26 – Teste do cadastro de produto........................................................ 53

Figura 27 – Teste da mensagem de sucesso................................................... 53

Figura 28 – Teste da listagem de produto e menu............................................ 57

## LISTA DE QUADROS

Quadro 1 – Operadores EL............................................................................... 11
Quadro 2 – Objetos implícitos para EL............................................................. 12
Quadro 3 – Tabela de *tags* da biblioteca *core*.................................................. 25
Quadro 4 – Atributos da *tag import*................................................................... 30
Quadro 5 – *Tags* de *formatting*......................................................................... 31
Quadro 6 – Quadro com opções para o *pattern* de data................................... 33

## LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Exemplo de código-fonte para página de *script* JSP com EL.. 7
Código-fonte 2 – Exemplo de *Servlet* realizando *request* para JSP................... 7
Código-fonte 3 – JSP com EL recuperando atributo no *request*......................... 8
Código-fonte 4 – JSP com EL realizando operações.......................................... 9
Código-fonte 5 – EL executando uma operação de validação.......................... 10
Código-fonte 6 – Página exemplo1.jsp com exemplo de envio de dados para a
página JSP........................................................................................................ 13
Código-fonte 7 – Página exemplo2.jsp recebendo os dados da página exemplo1.jsp
.......................................................................................................................... 14
Código-fonte 8 – Atributo do tipo *JavaBean(Object)*, que foi criado no *request*16 Código-fonte 9 – EL recuperando atributo enviado no *request* “cli” em página JSP
.......................................................................................................................... 16
Código-fonte 10 – Exemplo de *bean* padrão..................................................... 17
Código-fonte 11 – EL acessando os atributos nome e idade do objeto “cli” em página
JSP.................................................................................................................... 18
Código-fonte 12 – Página JSP exemplo1.jsp com *Scriptlets*............................ 19
Código-fonte 13 – Página JSP exemplo1.jsp com *TagLibs*.............................. 20
Código-fonte 14 – Diretiva *taglib* com *import* para a biblioteca core................ 23
Código-fonte 15 – *Servlet* gerando um ArrayList no *request* e enviando para a página
JSP.................................................................................................................... 26
Código-fonte 16 – Página com o código da TagLib para iteração da lista........ 27
Código-fonte 17 – Página com o código da TagLib if....................................... 28
Código-fonte 18 – Página com o código da TagLib choose.............................. 28
Código-fonte 19 – Página com o código da TagLib out.................................... 29
Código-fonte 20 – Página com o código da TagLib url..................................... 29
Código-fonte 21 – Página com o resultado da TagLib url................................. 29
Código-fonte 22 - Página com o código da TagLib import................................ 30
Código-fonte 23 – Página com o código da diretiva *taglib* e o *prefix* para a biblioteca
*formatting*.......................................................................................................... 30
Código-fonte 24 – Página com exemplos da *tag* formatDate............................ 32
Código-fonte 25 – Página com o código da *tag* formatNumber........................ 34
Código-fonte 26 – Página header.jsp com link para o css do *Bootstrap*........... 40
Código-fonte 27 - Página footer.jsp com *javascripts*......................................... 40
Código-fonte 28 – Menu para a aplicação....................................................... 41
Código-fonte 29 – Página de cadastro de produto............................................ 43
Código-fonte 30 – *Java Bean* Produto.............................................................. 48
Código-fonte 31 – Implementação da *Servlet*................................................... 50
Código-fonte 32 – Exibindo a mensagem de sucesso...................................... 52
Código-fonte 33 – Ajuste na *Servlet* para a funcionalidade de listagem........... 54
Código-fonte 34 – Página JSP de listagem de produtos.................................. 55
Código-fonte 35 – Página JSP de listagem de produtos................................... 56

## SUMÁRIO

1 BIBLIOTECA JSP............................................................................................... 6

1.1 Recuperando dados com EL........................................................................... 6
1.2 Objetos implícitos............................................................................................ 12
1.3 EL e *JavaBeans*.............................................................................................. 15
1.4 JSTL................................................................................................................ 18
1.5 Utilização......................................................................................................... 21
1.6 TagLibs – Core................................................................................................ 24
1.6.1 <c:forEach>.................................................................................................. 25
1.6.2 <c:if>............................................................................................................. 27
1.6.3 <c:choose> <c:when> <c:otherwise>........................................................... 28
1.6.4 <c:out> ......................................................................................................... 28
1.6.5 <c:url> .......................................................................................................... 29
1.6.6 <c:import> .................................................................................................... 29
1.7 TagLibs – Formatting ...................................................................................... 30
1.7.1 <fmt:formatDate> ......................................................................................... 31
1.7.2 <fmt:formatNumber>.................................................................................... 33
1.8 Prática!............................................................................................................ 35
ATIVIDADE-PIZZARIA DO SR. JOSÉ................................................................ 58

REFERÊNCIAS..................................................................................................... 60

GLOSSÁRIO......................................................................................................... 61

## 1 BIBLIOTECA JSP

*A Expression Language* (EL) e a biblioteca de *tags Java Standard Tag Libraries*

*(JSTL)* otimizam a elaboração de aplicações web ao serem utilizadas em Java Server

Pages (JSP), pois tornam a implementação das nossas aplicações muito mais

## simples, limpas e produtivas.

*Expression Language* como o próprio nome diz, é uma linguagem de expressão

utilizada em páginas JSP. A EL começou como parte do projeto JSTL, e foi

originalmente chamada *Spring Expression Language* (SPEL). Era uma linguagem de

*scripts* que permitia o acesso a componentes Java (*JavaBeans*) por meio de JSP.

Ao longo dos anos, a EL evoluiu para incluir funcionalidades mais avançadas,

surgindo, assim, a especificação JSP 2.0. A criação de *scripts* foi pensada para os

web designers, que possuem pouco ou praticamente nenhum conhecimento da

linguagem Java. Essa linguagem de *script* fez do JSP uma linguagem de *script* no

## verdadeiro sentido da palavra.

Antes da EL, o JSP consistia em algumas *tags* especiais, como *Scriptlets*,

expressões e outros elementos, em que o código Java era escrito explicitamente nas

páginas JSP. Isso talvez seja ruim, pois misturar código Java com *tags* pode deixar o

código confuso, difícil de compreender. Assim, a utilização de JSTL e EL vai tornar o

código mais limpo e claro, já que será possível implementar as páginas com código

## Java por meio de tags.

Antes da EL, o JSP se parecia com um código “macarrônico”.

## 1.1 Recuperando dados com EL

A grande vantagem de utilizar EL nas páginas é a facilidade de recuperar os

atributos que foram inseridos em algum escopo (*request*, *session*, *application*,

*pageContext*). A sintaxe é bem simples, utilizamos o caractere $ e as chaves ${ }.

Dentro das chaves, colocamos o valor da chave em que o atributo foi inserido. Analise

o código-fonte “Exemplo de código-fonte para página de *script* JSP com EL”.

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html> <html lang="pt-br"> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <meta name="viewport" content="device-width"> <title>Exemplo EL</title> </head> <body>

<a href="Servlet">Enviar para Servlet</a> <h1>${atributoDoRequest}</h1>

<body> </html> Código-fonte 1 – Exemplo de código-fonte para página de *script* JSP com EL

Fonte: Elaborado pelo autor (2017)

Com a EL, só precisamos saber o nome que foi dado ao atributo, não é

## necessário nenhum código Java.

Imagine o cenário: criamos na *Servlet* um atributo para enviar um texto para a

página JSP receber e exibir na tela. Anteriormente, era preciso utilizar *Scriptlets* e,

com isso, tínhamos que misturar código Java com *tags*. Agora podemos receber esse

atributo por meio da EL de uma forma mais simples e clara, observe o código da

*Servlet* que envia um atributo para a página JSP (Código-fonte “Exemplo de Servlet

## realizando request para JSP”).

protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

String nome = "Alexandre"; request.setAttribute("usuario", nome); request.getRequestDispatcher("pagina.jsp").forward(request, response);

} Código-fonte 2 – Exemplo de *Servlet* realizando *request* para JSP

Fonte: Elaborado pelo autor (2017)

Na *Servlet*, criamos o atributo “usuario” no *request*. Agora, vamos analisar o

código para recuperar o atributo que foi enviado para a página utilizando EL (Código-

fonte “JSP com EL recuperando atributo no *request”*).

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html> <html lang="pt-br"> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <meta name="viewport" content="device-width"> <title>Exemplo EL</title> </head> <body>

<h1>${usuario}</h1>

<body> </html> Código-fonte 3 – JSP com EL recuperando atributo no *request*

Fonte: Elaborado pelo autor (2017)

A utilização da EL se dá pela chamada **“${}”**, neste exemplo **${usuario}** dentro

da página JSP; o atributo que retornaremos deve estar entre chaves “{ }”. Observe

que não é necessário colocar aspas entre o nome do atributo.

Podemos conferir o resultado desse processo na Figura “Recuperação do

atributo usuário por meio de EL na página JSP”.

Figura 1 – Recuperação do atributo usuário por meio de EL na página JSP

Fonte: Elaborado pelo autor (2017)

A EL pode fazer muito mais do que recuperar valores de atributos, conforme

podemos ver no Código-fonte “JSP com EL realizando operações”. O resultado da

execução é exibido na Figura “Resultado na página JSP com EL”.

<%@ page language="java" contentType="text/html; charset=UTF- 8" pageEncoding="UTF-8"%> <!DOCTYPE html> <html> <head> <meta charset="UTF-8"> <meta name="viewport" content="width=device-width, initial- scale=1.0"> <title>Exemplo EL</title> </head> <body> <h1>Operação com EL : ${((((10 * 26)/57)+9))}</h1>

</body> </html> Código-fonte 4 – JSP com EL realizando operações

Fonte: Elaborado pelo autor (2017)

Figura 2 – Resultado na página JSP com EL

Fonte: Elaborado pelo autor (2017)

Além de operações matemáticas, como mostrado, podemos realizar

comparações e operações com *Strings*, como concatenação. No Código-fonte “EL

executando uma operação de validação” é realizada uma operação ternária.

<%@ page language="java" contentType="text/html; charset=UTF- 8" pageEncoding="UTF-8"%> <!DOCTYPE html> <html> <head> <meta charset="UTF-8"> <meta name="viewport" content="width=device-width, initial- scale=1.0"> <title>Exemplo EL</title> </head> <body> <h1>Operação ternária</h1> <h2>Você recebeu dois números verifique se a soma desses números é maior ou igual a 20, caso seja realize a impressão na tela da mensagem "O número é maior ou igual à 20.", caso contrário faça a impressão da mensagem "O número é menor do que

20.":</h2> <p>${(17 > 7) ? 'O número é maior ou igual à 20.' : 'O número é menor do que 20.' }</p> </body> </html>
Código-fonte 5 – EL executando uma operação de validação

Fonte: Elaborado pelo autor (2017)

A Figura “Resultado da operação da EL realizando validação” apresenta o

resultado da execução da página. Observe que o resultado é: “O número é menor do

que 20”.

Figura 3 – Resultado da operação da EL realizando validação

Fonte: Elaborado pelo autor (2017)

Praticamente, podemos executar qualquer operação básica com EL, como

comparações, operações matemáticas e acesso a objetos e coleções que estão em

algum escopo. No Quadro “Operadores EL”, apresentamos todos os operadores que

podemos utilizar com a EL em páginas JSP.

Quadro 1 – Operadores EL

Fonte: Tutorials Point (2016)

## 1.2 Objetos implícitos

Acabamos de mencionar que podemos acessar os objetos e coleções que

estão em algum escopo. Isso acontece porque temos acesso a vários objetos que

estão implícitos nas páginas JSP. No Quadro “Objetos implícitos para EL”, podemos

ver o nome e a descrição desses objetos implícitos.

Quadro 2 – Objetos implícitos para EL

Fonte: Elaborado pelo autor (2017)

Você se lembra de que podemos acessar os atributos que foram adicionados

em algum escopo por meio da EL simplesmente referenciando o seu nome? Por

exemplo, o código *request.setAttribute(“usuario”,”Teste”);* adiciona um atributo com o

nome “usuario” e valor “Teste”. Na página JSP, podemos recuperar este valor com a

expressão ${usuario}. Porém, podemos também adicionar atributos em todos os

outros escopos. Quando não especificamos o escopo, a EL procura pelo atributo em

todos. Para procurar em um escopo específico, precisamos utilizar o nome do escopo,

junto do nome do atributo: ${requestScope.usuario}; neste exemplo, a EL procura pelo

## atributo somente no escopo de request.

Vamos desenvolver um exemplo que trabalha com o objeto implícito **param**.

Vamos passar parâmetros para outro JSP e recuperá-los por meio desse objeto

implícito. O Código-fonte “Página exemplo1.jsp com exemplo de envio de dados para

a página JSP” apresenta o formulário que envia os parâmetros para uma outra página

JSP.

<%@ page language="java" contentType="text/html; charset=UTF- 8" pageEncoding="UTF-8"%> <!DOCTYPE html> <html> <head> <meta charset="UTF-8"> <meta name="viewport" content="width=device-width, initial- scale=1.0"> <title>Exemplo EL / Objetos Implicitos</title> </head> <body> <div class="container"> <h1>Envio de parâmetros para outra página JSP.</h1> <form action="exemplo2.jsp" method="get"> <fieldset> <legend>Formulário</legend> <div> <label for="pNome">Nome</label> <input type="text" name="nome" id="pNome" placeholder="Digite o seu nome"> </div> <div> <label for="pIdade">Idade</label> <input type="number" name="idade" id="pIdade" placeholder="Digite a sua idade"> </div> <div> <input type="submit" value="Enviar"> </div> </fieldset> </form> <div> </body> </html> Código-fonte 6 – Página exemplo1.jsp com exemplo de envio de dados para a página JSP

Fonte: Elaborado pelo autor (2017)

A Figura “Resultado da página exemplo1.jsp que envia dados para outra página

## JSP” exibe o resultado desta execução.

Figura 4 – Resultado da página exemplo1.jsp que envia dados para outra página JSP

Fonte: Elaborado pelo autor (2017)

O Código-fonte “Página exemplo2.jsp recebendo os dados da página

exemplo1.jsp” utiliza a **EL** e o objeto implícito **param** para recuperar o nome e a idade

advindos do formulário HTML. Note que **nome** e **idade** são os nomes dos campos do

formulário que foram enviados como parâmetro para essa página.

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html> <html> <head> <meta charset="UTF-8"> <meta name="viewport" content="width=device-width, initial- scale=1.0"> <title>Página do :${param.nome}</title> </head> <body> <h1>Recuperando os parâmetros do objeto implicito param.</h1> <p>Nome :${param.nome}</p> <p>Idade :${param.idade}</p> </body> </html> Código-fonte 7 – Página exemplo2.jsp recebendo os dados da página exemplo1.jsp

Fonte: Elaborado pelo autor (2017)

Podemos ver a recepção do objeto implícito da mesma forma como

trabalhamos com qualquer outro atributo dentro do escopo da página JSP. A Figura

“Resultado da página exemplo2.jsp com os dados que foram enviados da página

exemplo1.jsp” apresenta o resultado da execução da página, os valores “Alexandre”

e 22 foram utilizados no formulário, para teste.

Figura 5 – Resultado da página exemplo2.jspcom os dados que foram enviados da página

exemplo1.jsp

Fonte: Elaborado pelo autor (2017)

## 1.3 EL e JavaBeans

A EL facilita a leitura e o acesso aos **JavaBeans**. Por exemplo, imagine que

precisamos exibir todos os dados do usuário do sistema Health Track. Este usuário

possui quinze informações que são importantes, como nome, data de nascimento,

## sexo, endereço etc.

Claro que podemos enviar cada informação como um atributo na *request*.

Porém, será preciso adicionar estes quinze atributos separadamente. Imagine o

trabalho. Então, por que não criar uma classe **Usuario** (JavaBean) e depois instanciá-

lo, colocar todas as informações em seus atributos e, finalmente, adicionar esse objeto

como um atributo no *request*? Fácil! Um atributo no *request* com todas as informações,

que pode ser recuperado com a EL, na página JSP.

JavaBeans são classes com atributos, ao menos um construtor e métodos

getter / setter para seus atributos. São utilizadas para representar modelos de dados

no sistema.

Vejamos um exemplo com o Código-fonte “Atributo do tipo JavaBean(Object),

## que foi criado no request”:

protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {

Cliente cliente = new Cliente("Alexandre",40); request.setAttribute("cli",cliente); request.getRequestDispatcher("pagina.jsp").forward(request, response); } Código-fonte 8 – Atributo do tipo *JavaBean(Object)*, que foi criado no *request*

Fonte: Elaborado pelo autor (2017)

Neste código-fonte podemos ver um método de uma *Servlet* que cria uma

instância de um **JavaBean** (Cliente) e define um atributo no **request** chamado “**cli**”,

que será enviado para a página JSP.

Agora, veremos na página JSP a recuperação deste atributo com a EL, no

Código-fonte “EL recuperando atributo enviado no *request* “cli” em página JSP”.

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html> <html lang="pt-br"> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <meta name="viewport" content="device-width"> <title>Exemplo JavaBean com EL</title> </head> <body>

<h2>${cli.nome}</h2> <h2>${cli.idade}</h2>

<body> </html> Código-fonte 9 – EL recuperando atributo enviado no *request* “cli” em página JSP

Fonte: Elaborado pelo autor (2017)

Neste código-fonte, podemos ver como recuperar um **JavaBean** por meio da

EL na página JSP. Basta chamar o atributo que foi enviado por meio do request, nesse

caso, **“cli”**. Se observarmos os **JavaBeans**, vamos ver que possuem os atributos que

estão sendo acessados por meio da EL.

Para ser possível recuperar os atributos de um **JavaBean**, que foi enviado

como atributo, devemos implementar a estrutura completa, com os métodos *get* e *set*.

Vejamos o Código-fonte “Exemplo de *bean* padrão” para a classe **JavaBean** “Cliente”.

package br.com.fiap.ead;

## public class Cliente {

private String nome; private int idade;

public Cliente(){}

public Cliente(String nome, int idade){ this.nome = nome; this.idade = idade; }

public String getNome() { return nome; }

public void setNome(String nome) { this.nome = nome; }

public int getIdade() { return idade; }

public void setIdade(int idade) { this.idade = idade; }

} Código-fonte 10 – Exemplo de *bean* padrão

Fonte: Elaborado pelo autor (2017)

A regra para que tudo funcione é que tenha os métodos *get* e *set*, a EL

internamente realiza acesso aos atributos por meio destes métodos.

Portanto, para recuperar a informação o **JavaBean** precisa do método *get*, já

para adicionar uma informação, será preciso o método *set*. Porém, na EL sempre

referenciamos o nome do atributo, já que existe um padrão de nomenclatura para os

métodos *get* e *set*. No Código-fonte “EL acessando os atributos nome e idade do

objeto “cli” em página JSP”, a EL utiliza o método getNome() e getIdade() para

recuperar e exibir os valores na página JSP.

<h2>${cli.nome}</h2> <h2>${cli.idade}</h2>

Código-fonte 11 – EL acessando os atributos nome e idade do objeto “cli” em página JSP

Fonte: Elaborado pelo autor (2017)

**Atenção**: Você deve utilizar o nome correto dos atributos ou a EL não vai

conseguir acessá-los dentro da estrutura do projeto.

## 1.4 JSTL

JSTL Tag Library ou simplesmente TagLibs é uma coleção de *tags* que

possuem funções da linguagem Java, ou seja, podemos utilizar *tags* para adicionar

## comandos Java na página JSP.

Dessa forma, podemos utilizar um laço **for**, uma estrutura de decisão do tipo

**if/else** ou **switch-case** diretamente no JSP por meio de *tags*.

O intuito da criação destas bibliotecas foi facilitar a vida do desenvolvedor,

suprimindo códigos “macarrônicos”, aqueles cheios de *Scriptlets* com código Java no

## meio do HTML, um verdadeiro caos.

Para exemplificar essa mudança, vamos desenvolver uma página que utiliza

código Java e outra que utiliza o JSTL. O Código-fonte “Página JSP exemplo1.jsp com

Scriptlets” apresenta um JSP que utiliza código Java.

<%@ page language="java" contentType="text/html; charset=UTF- 8" pageEncoding="UTF-8"%> <!DOCTYPE html> <html> <head> <meta charset="UTF-8"> <meta name="viewport" content="width=device-width, initial- scale=1.0"> <title>Exemplo JSP / Scriptlets</title> </head> <body>

<% String msg = "Alô mundo!"; %>

<p>Mensagem :<%=msg%></p> </body> </html> Código-fonte 12 – Página JSP exemplo1.jsp com *Scriptlets*

Fonte: Elaborado pelo autor (2017)

A Figura “Resultado da página exemplo1.jsp com *Scriptlets”* exibe o resultado

## da execução da página.

Figura 6 – Resultado da página exemplo1.jspcom *Scriptlets*

Fonte: Elaborado pelo autor (2017)

Agora, vamos ver como a JSTL e a EL praticamente resolveram isso,

eliminando linhas de código Java nativo em uma página JSP. Vamos analisar o

## Código-fonte “Página JSP exemplo1.jsp com TagLibs”.

<%@ page language="java" contentType="text/html; charset=UTF- 8" pageEncoding="UTF-8"%>

<%@ taglib prefix="c" uri="[http://java.sun.com/jsp/jstl/core"%](http://java.sun.com/jsp/jstl/core"%)>

<!DOCTYPE html> <html> <head> <meta charset="UTF-8"> <meta name="viewport" content="width=device-width, initial- scale=1.0"> <title>Exemplo JSP / Scriptlets</title> </head> <body>

## <c:set var="msg" value="Alô mundo!"/>

<p>Mensagem :${msg}</p>

</body> </html> Código-fonte 13 – Página JSP exemplo1.jsp com *TagLibs*

Fonte: Elaborado pelo autor (2017)

Não se preocupe com essas novas *tags*, veremos com detalhes a seguir. Nesse

momento, perceba que o código ficou mais organizado e fácil de ser entendido, até

mesmo por uma pessoa que não conhece a linguagem Java, mas conhece HTML.

A Figura “Resultado da página exemplo1.jsp com *TagLibs”* exibe o resultado

da página no browser. Note que o resultado é o mesmo.

Figura 7 – Resultado da página exemplo1.jspcom *TagLibs*

Fonte: Elaborado pelo autor (2017)

Por meio desta tecnologia, o desenvolvimento e a manutenção das páginas

## JSP ficou muito mais fácil.

## 1.5 Utilização

Veremos como é fácil utilizar as *TagLibs* dentro de nossas páginas JSP.

## Estamos utilizando o JSP e as Servlets para construir nossas aplicações

## web. Porém, é possível utilizar o JSTL com outros frameworks Java web, por

## exemplo, o Spring MVC.

Para começar, precisamos das bibliotecas (*jars)* das *TagLibs*. TagLibs são

dependências externas; um projeto da Apache do grupo Jakarta.

Para fazer o download dos *jars*, acesse:

<[https://tomcat.apache.org/download-taglibs.cgi](https://tomcat.apache.org/download-taglibs.cgi)>

Depois de realizar o download dos arquivos, precisamos ir até a pasta *lib* do

projeto.

No Eclipse, vamos até a pasta WebContent e expandiremos toda a estrutura

de pastas, conforme a Figura “Estrutura de pastas Eclipse”.

Figura 8 – Estrutura de pastas Eclipse

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

Agora, copiamos os arquivos na pasta lib que está dentro da pasta WEB-INF

(Figura “Jars das TagLibs na pasta lib”). Diferentemente de projeto com conexão em

banco de dados, neste projeto web, não será preciso adicionar os *jars* no *build path*,

pois como é uma aplicação web, existe essa pasta específica para adicionar as

bibliotecas.

Figura 9 – *Jars* das *TagLibs* na pasta lib

Fonte: Elaborado pelo autor (2017)

Caso copie os *jars* em qualquer outra pasta e adicione no *build path*, o projeto

pode até compilar, porém, quando executar, o servidor não será capaz de encontrar

as bibliotecas e o erro *ClassNotFoundException* vai acontecer.

Agora só falta ir para a página JSP e realizar a referência a essas bibliotecas

## via diretiva taglib.

No Código-fonte “Página JSP exemplo1.jsp com *TagLibs”*, apresentamos um

primeiro exemplo de uso do JSTL. Neste código, realizamos a referência da **taglib**

para a página funcionar corretamente, percebeu? Fique atento ao topo da página e

vai perceber uma segunda diretiva chamada **taglib**, é esta diretiva que nos permite

utilizar as TagLibs em nossas páginas JSP.

No Código-fonte “Diretiva *taglib* com *import* para a biblioteca core”,

## apresentamos separadamente a chamada da taglib.

<%@taglib prefix="c" uri="[http://java.sun.com/jsp/jstl/core"%](http://java.sun.com/jsp/jstl/core"%)> Código-fonte 14 – Diretiva *taglib* com *import* para a biblioteca core

Fonte: Elaborado pelo autor (2017)

## Vamos aos detalhes desta diretiva:

- **taglib**: nome da diretiva.
- **prefix:** propriedade que nos permite criar um token (identificador da *tag* na página JSP). Ex: <**c**:if test=””></**c**:if>. Você pode colocar o que quiser com prefix, porém existe uma convenção que pede o uso da letra “c”, por estar trabalhando com a biblioteca “core”. O exemplo aqui fala da biblioteca core, mas temos mais uma que é a formatting. Em *formatting*, a convenção pede (fmt), que é o acrônimo de formatar, logo vamos falar mais dela.
- **uri:** caminho relativo da api (biblioteca local). O servidor de aplicação usa esse caminho relativo para carregar o conjunto de *tags* específicas para o
## token selecionado em prefix.

Existem 4 grupos de bibliotecas nos quais podemos classificar as TagLibs:

- Core tags.
- Formatting tags.
- SQL tags.
- XML tags. Vamos abordar as duas principais, que são mais utilizadas no mercado: *core* e
*formatting*.

## 1.6 TagLibs – Core

A biblioteca **core** da TagLibs resume, em seu interior, as principais instruções

da linguagem Java no formato de *tag*. No Quadro “Tabela de *tags* da biblioteca *core”*,

apresentamos todas as *tags* da biblioteca core.

Quadro 3 – Tabela de *tags* da biblioteca *core*

Fonte: Tutorials Point (2016)

Vamos abordar as *tags* principais desta biblioteca.

**1.6.1 <c:forEach>**
- Permite iterar uma lista de elementos.
- Ótima para montar tabelas e selects (combobox).

Vamos desenvolver um exemplo que utiliza essa *tag* para exibir uma tabela

para o usuário. Para isso, precisamos implementar uma *Servlet* que envia um objeto

de *Collections* (Lista) para a página JSP, conforme o Código-fonte “*Servlet* gerando

um ArrayList no *request* e enviando para a página JSP”.

protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException { ArrayList<String> nomes = new ArrayList<String>(); nomes.add("Alexandre"); nomes.add("Carlos"); req.setAttribute("lista", nomes); }

Código-fonte 15 – *Servlet* gerando um ArrayList no *request* e enviando para a página JSP

Fonte: Elaborado pelo autor (2017)

Observe que o nome do atributo inserido no *request* foi “**lista**”, esse nome será

utilizado para recuperar as informações na página JSP.

Agora vamos ver na página JSP (Código-fonte “Página com o código da TagLib

para iteração da lista”); como ela recupera esse atributo e utiliza a *tag* <c:forEach>

## para montar a tabela.

<%@ page language="java" contentType="text/html; charset=UTF- 8" pageEncoding="UTF-8"%> <%@ taglib prefix="c" uri="[http://java.sun.com/jsp/jstl/core"%](http://java.sun.com/jsp/jstl/core"%)> <!DOCTYPE html> <html> <head> <meta charset="UTF-8"> <meta name="viewport" content="width=device-width, initial- scale=1.0"> <title>Exemplo JSP / TagLibs</title> </head> <body> <table border="1"> <tr> <th>Nome</th> </tr> <c:forEach var="n" items="${lista}"> <tr> <td>${n}</td>

</tr> </c:forEach> </table> </body> </html> Código-fonte 16 – Página com o código da TagLib para iteração da lista

Fonte: Elaborado pelo autor (2017)

A *tag* <c:forEach> possui dois atributos principais, o **var** define o nome da

variável que vai receber cada um dos itens da coleção, já o atributo **items** define a

coleção que será utilizada para a iteração. É muito parecido com o **foreach** do Java.

Observe também que a primeira linha da tabela não precisa estar dentro do

*foreach*, pois ela define a coluna de cabeçalho da tabela. A Figura “Resultado da

página exemplo1.jsp com a TagLib forEach” exibe o resultado do processo com a

## TagLib forEach.

Figura 10 – Resultado da página exemplo1.jsp com a TagLib forEach

Fonte: Elaborado pelo autor (2017)

**1.6.2 <c:if>** *Tag* que realiza uma estrutura de seleção (if). O atributo **test** recebe uma EL que realiza uma comparação e resulta em um *boolean*. Note que não temos a *tag* **else** do **if**. Alguns exemplos são apresentados no Código-fonte “Página com o código da
## TagLib if”.

<c:if test="${numero > 100 }"> <p>Valor Maior que 100</p> </c:if> <c:if test="${not empty lista }"> <!--Tabela --> </c:if> <c:if test="${usuario == 'admin' }"> <p>Ola Administrador!</p> </c:if>

Código-fonte 17 – Página com o código da TagLib if

Fonte: Elaborado pelo autor (2017)

## 1.6.3 <c:choose> <c:when> <c:otherwise>

Muito parecido com o **switch-case** do Java. Permite testar várias condições;

somente um bloco é executado. Como não existe a *tag **else***, podemos utilizar essas

*tags* para ter esse comportamento, já que é possível realizar o teste com o <c:when>

e adicionar a *tag* <c:otherwise> para funcionar como o **else**.

A seguir, um exemplo no Código-fonte “Página com o código da TagLib

choose”.

<c:choose> <c:when test="${numero > 100 }"> <p>Valor Maior que 100</p> </c:when> <c:when test="${numero < 50}"> <p>Valor Menor que 50</p> </c:when> <c:otherwise> <p>Valor entre 50 e 100</p> </c:otherwise> </c:choose>

Código-fonte 18 – Página com o código da TagLib choose

Fonte: Elaborado pelo autor (2017)

**1.6.4 <c:out>** Utilizado para exibir informações na página. Apresentamos um exemplo no Código-fonte “Página com o código da TagLib”.

<c:out value="${numero}"/>

Código-fonte 19 – Página com o código da TagLib out.

Fonte: Elaborado pelo autor (2017)

**1.6.5 <c:url>** Permite criar links com parâmetros. Dessa forma, o código fica mais fácil de ser entendido, já que não é necessário criar uma *String* com concatenações. Podemos adicionar a quantidade de parâmetros que forem necessários. O Código-fonte “Página com o código da TagLib url” exibe um exemplo. <c:url value="editarCliente" var="link"> <c:param name="nome" value="${cli.nome}"/> </c:url> <a href="${link}">Cliente</a>
Código-fonte 20 – Página com o código da TagLib url

Fonte: Elaborado pelo autor (2017)

Depois, podemos ver o resultado da execução da página JSP no browser.

Apresentamos o resultado no Código-fonte “Página com o resultado da TagLib url”.

<a href="editarCliente?nome=Alexandre">Cliente</a>

Código-fonte 21 – Página com o resultado da TagLib url

Fonte: Elaborado pelo autor (2017)

**1.6.6 <c:import>** Permite importar páginas web do mesmo contexto (aplicação), de contextos diferentes e até mesmo de máquinas diferentes. O Quadro “Atributos da tag import” mostra os atributos relacionados a esta tag e o Código-fonte “Página com o código da
## TagLib import” um exemplo de aplicação.

Quadro 4 – Atributos da *tag import*

Fonte: Elaborado pelo autor (2017)

## <c:import url="exemplo2.jsp" scope="session"/>

Código-fonte 22 - Página com o código da TagLib import

Fonte: Elaborado pelo autor (2017)

## 1.7 TagLibs – Formatting

As *tags* de formatação JSTL são usadas para formatar e exibir texto, data, hora

## e números para sites internacionalizados.

Assim como a *taglib core*, precisamos adicionar a *taglib* de *formatting* nas

páginas que utilizarão a formatação (Código-fonte “Página com o código da diretiva

*taglib* e o *prefix* para a biblioteca *formatting”)*.

<%@ taglib prefix="fmt" uri="[http://java.sun.com/jsp/jstl/fmt"%](http://java.sun.com/jsp/jstl/fmt"%)>

Código-fonte 23 – Página com o código da diretiva *taglib* e o *prefix* para a biblioteca *formatting*

Fonte: Elaborado pelo autor (2017)

O quadro com a lista de tags formatting podem ser visualizadas no Quadro

## “Tags de formatting”.

Quadro 5 – *Tags* de *formatting*

Fonte: Tutorials Point (2016)

A seguir, vamos a explicação de algumas mais usadas.

**1.7.1 <fmt:formatDate>** Já tentou exibir na página JSP um objeto que representa uma data? Se já tentou, percebeu que não é muito amigável o que é exibido. Por isso, precisamos utilizar um formatador. Só necessitamos de atenção, pois deve-se passar um objeto de data (*Date*) e não uma *String* para a *tag*. No Código-fonte “Página com exemplos da *tag* formatDate”, apresentamos vários exemplos. Criamos um objeto chamado
## data, que recebe a data atual.

<%@ taglib prefix="c" uri="[http://java.sun.com/jsp/jstl/core"](http://java.sun.com/jsp/jstl/core") %> <%@ taglib prefix="fmt" uri="[http://java.sun.com/jsp/jstl/fmt"](http://java.sun.com/jsp/jstl/fmt") %>

<html> <head> <title>JSTL Formatação de datas</title> </head> <body> <h3>Formatação de datas:</h3> <c:set var="data" value="<%=new java.util.Date()%>" />

<p>Data Formatada (1): <fmt:formatDate type="time" value="${data}" /></p> <p>Data Formatada (2): <fmt:formatDate type="date" value="${data}" /></p> <p>Data Formatada (3): <fmt:formatDate type="both" value="${data}" /></p> <p>Data Formatada (4): <fmt:formatDate pattern="dd/MM/yyyy" value="${data}" /></p>

</body> </html> Código-fonte 24 – Página com exemplos da *tag* formatDate

Fonte: Elaborado pelo autor (2017)

O resultado pode ser visualizado na Figura “Resultado da página de formatação

de data”.

Figura 11 – Resultado da página de formatação de data

Fonte: Elaborado pelo autor (2017)

O atributo **type** determina o tipo de dado que será exibido, a data, hora ou

ambos. O atributo **value** recebe o objeto *Date*, que representa a data e será

formatado. Podemos ainda utilizar o atributo **pattern** para determinar exatamente a

forma como a data será exibida. No “Quadro com opções para o pattern de data”,

apresentamos os valores possíveis para este atributo.

Quadro 6 – Quadro com opções para o *pattern* de data

Fonte: Elaborado pelo autor (2017)

**1.7.2 <fmt:formatNumber>** Podemos formatar números no formato de moedas e porcentagem, e utilizar a localização do usuário para mostrar o valor da moeda local. O atributo **value** recebe o número que será formatado, já o atributo **type** recebe o tipo de formatação, como **number** para número, **currency** para valores monetários e **percent** para porcentagens. Também é possível utilizar o atributo **pattern**, para definir

detalhadamente o tipo de formatação. Vide exemplos da tag de formatação de

números no Código-fonte “Página com o código da *tag* formatNumber”.

<%@ page language="java" contentType="text/html; charset=UTF- 8" pageEncoding="UTF-8"%> <%@ taglib prefix="c" uri="[http://java.sun.com/jsp/jstl/core"%](http://java.sun.com/jsp/jstl/core"%)> <%@ taglib prefix="fmt" uri="[http://java.sun.com/jsp/jstl/fmt"%](http://java.sun.com/jsp/jstl/fmt"%)>

<html> <head> <title>JSTL Formatação de Números</title> </head> <body> <h3>Formatar Números:</h3> <c:set var="valor" value="999.888" /> <p> Número Formatado (1): <fmt:formatNumber value="${valor}" type="currency" /> </p> <p> Número Formatado (2): <fmt:formatNumber type="number" maxIntegerDigits="3" value="${valor}" /> </p> <p> Número Formatado (3): <fmt:formatNumber type="number" maxFractionDigits="3" value="${valor}" /> </p> <p> Número Formatado (4): <fmt:formatNumber type="percent" value="${valor}" /> </p> <p> Número Formatado (5): <fmt:formatNumber type="number" pattern="###.###E0" value="${valor}" /> </p> </body> </html>

Código-fonte 25 – Página com o código da *tag* formatNumber

Fonte: Elaborado pelo autor (2017)

Utilizamos o valor 999.888 para realizar os testes de formatação. Veja que

podemos determinar o tipo e a quantidade de dígitos, tanto na parte inteira quanto na

## parte fracionária (maxIntegerDigits e maxFactionDigits).

O resultado pode ser observado na Figura “Resultado da página de formatação

de números”.

Figura 12 – Resultado da página de formatação de números

Fonte: Elaborado pelo autor (2017)

As *tags formatting* estão intimamente ligadas às configurações do navegador

do usuário, principalmente no que diz respeito à língua e à localização.

## 1.8 Prática!

Vamos para uma prática que utilizará: JSP, *Servlets*, JSTL e EL. Neste projeto,

vamos desenvolver as funcionalidades de cadastro e listagem de produtos.

O primeiro passo é criar um projeto Java web. No eclipse, utilize a opção: File

> New > Dynamic Web Project (Figura “Criando um projeto web – Parte 1”).

Figura 13 – Criando um projeto web – Parte 1

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

Nomeie o projeto por JSTL configure o Apache Tomcat (Figura “Criando um

## projeto web – Parte 2”).

Figura 14 – Criando um projeto web – Parte 2

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

Clique em Next duas vezes, verifique se o Content directory está definido com

WebContent e finalize o processo (Figura “Criando um projeto web – Parte 3”).

Figura 15 – Criando um projeto web – Parte 3

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

Para deixar a aplicação com um layout profissional, vamos utilizar o *Bootstrap*.

Crie um diretório chamado **resources** dentro de **Web Content**, copie os arquivos de

css e JavaScript do *Bootstrap* e *jQuery*.

Agora, devemos criar os arquivos JSP que serão aplicados em todas as

páginas do projeto: *header*, *footer* e menu.

Clique com o botão direito do mouse na pasta “Web Content” e escolha a opção

“New” > “JSP File” (Figura “Criando uma página JSP – Parte 1”).

Figura 16 – Criando uma página JSP – Parte 1

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

O próximo passo é dar nome ao JSP. Vamos colocar o nome de “*header”* e

finalizar o processo (Figura “Criando uma página JSP – Parte 2”).

Figura 17 – Criando uma página JSP – Parte 2

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

Como as outras páginas vão “incluir” o código desta que acabamos de criar,

não é necessário que tenha a estrutura completa de uma página HTML, mas sim a

parte que queremos adicionar nas outras páginas. Deste modo, como vamos utilizar

somente o css do *Boostrap*; adicionaremos o link para este css (Código-fonte “Página

header.jsp com link para o css do *Bootstrap”*).

<link rel="stylesheet" type="text/css" href="resources/css/bootstrap.min.css"> Código-fonte 26 – Página header.jsp com link para o css do *Bootstrap*

Fonte: Elaborado pelo autor (2016)

Vamos criar outra página JSP (footer.jsp) para adicionar os *javascripts* (Código-

## fonte “Página footer.jsp com os javascripts”).

<script type="text/javascript" src="resources/js/jquery-

3.6.3.js"></script> <script type="text/javascript" src="resources/js/bootstrap.min.js"></script>
Código-fonte 27 - Página footer.jsp com *javascripts*

Fonte: Elaborado pelo autor (2016)

Para finalizar, vamos criar um menu para a aplicação. Se olharmos a

documentação do *Bootstrap*, na área de componentes, existem vários exemplos de

*navbar.* Vamos utilizar o primeiro exemplo para adicionar o menu em nosso sistema.

Crie um arquivo de nome “menu.jsp”. Neste menu, adicione o código da navbar

do *Bootstrap* (Código-fonte “Menu para a aplicação”).

<nav class="navbar navbar-expand-lg navbar-dark bg-dark"> <a class="navbar-brand" href="#">Navbar</a> <button class="navbar-toggler" type="button" data- toggle="collapse" data-target="#navbarSupportedContent" aria- controls="navbarSupportedContent" aria-expanded="false" aria- label="Toggle navigation"> <span class="navbar-toggler-icon"></span> </button>

<div class="collapse navbar-collapse" id="navbarSupportedContent"> <ul class="navbar-nav mr-auto"> <li class="nav-item active"> <a class="nav-link" href="#">Home <span class="sr- only"></span></a> </li> <li class="nav-item"> <a class="nav-link" href="#">Link</a> </li> <li class="nav-item"> <a class="nav-link disabled" href="#">Disabled</a> </li> </ul> <form class="navbar-nav mr-auto" style="margin-left: auto"> <input class="form-control mr-sm-2" type="text" placeholder="Search" aria-label="Search"> <button class="btn btn-outline-success my-2 my-sm-0" type="submit">Search</button> </form> </div> </nav> Código-fonte 28 – Menu para a aplicação

Fonte: Elaborado pelo autor (2016)

Observe que fizemos um pequeno ajuste, para deixar a *navbar* de outra cor.

Substituímos a classe “navbar-light bg-ligth” por “navbar-dark bg-dark”, para alterar a

cor de fundo da barra de navegação.

O próximo passo é criar a tela com um formulário de cadastro de produto.

Crie uma página JSP conforme a Figura “Criando o formulário – Parte 1”.

Figura 18 – Criando o formulário – Parte 1

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

Vamos utilizar “cadastro-produto.jsp” para o nome da página (Figura “Criando

## o formulário – Parte 2”).

Figura 19 – Criando o formulário – Parte 2

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

Agora, vamos para a implementação. Desenvolva o formulário de cadastro de

produto, com os campos nome, quantidade e valor. O formulário deve ter o *action* para

“produto” e o método POST. Conforme o Código-fonte “Página de cadastro de

produto”.

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "[http://www.w3.org/TR/html4/loose.dtd"](http://www.w3.org/TR/html4/loose.dtd")> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <title>Cadastro de Produto</title> <%@ include file="header.jsp" %> </head> <body>

<%@ include file="menu.jsp" %> <div class="container"> <h1>Cadastro de Produto</h1>

<form action="produto" method="post"> <div class="form-group"> <label for="id-nome">Nome</label> <input type="text" name="nome" id="id- nome" class="form-control"> </div> <div class="form-group"> <label for="id-qtd">Quantidade</label> <input type="text" name="quantidade" id="id-qtd" class="form-control"> </div> <div class="form-group"> <label for="id-valor">Valor</label> <input type="text" name="valor" id="id- valor" class="form-control"> </div> <input type="submit" value="Salvar" class="btn btn-primary"> </form> </div> <%@ include file="footer.jsp" %>

</body> </html>

Código-fonte 29 – Página de cadastro de produto

Fonte: Elaborado pelo autor (2017)

Observe que utilizamos as classes do *Bootstrap* “form-group” e “form-control”,

o primeiro para agrupar o *label* e o campo e o segundo para dar um estilo ao campo

de *input*. Observe também que incluímos os JSPs: *header*, para fazer o link do css,

*footer*, para os *scripts* e menu para adicionar a barra de navegação.

O resultado da execução pode ser visto na Figura “Execução da página JSP de

## cadastro de produto”.

Figura 20 – Execução da página JSP de cadastro de produto

Fonte: Elaborado pelo autor (2017)

Para executar, clique com o botão direito do mouse na página JSP e escolha a

opção “Run as” > “Ru non Server”, depois escolha o Tomcat 9.

Agora chegou o momento de criar a *Servlet* que receberá os dados do

formulário. Clique com o botão direito do mouse na pasta src e escolha New > Servlet

(Figura “Criação da classe *Servlet* – Parte 1”).

Figura 21 – Criação da classe *Servlet* – Parte 1

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

Configure o pacote e o nome da classe *Servlet*. Como sugestão, utilizamos

“br.com.fiap.controller” para o pacote e “ProdutoServlet” para a classe (Figura

“Criação da classe *Servlet* – Parte 2”).

Figura 22 – Criação da classe *Servlet* – Parte 2

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

Para agrupar as informações do produto, precisamos de uma classe *Java*

*Bean*. Dessa forma, vamos criar uma classe “Produto”. Clique com o botão direito do

mouse na pasta src e escolha “New” > “Class” (Figura “Criação da classe *Java Bean*

## Produto – Parte 1”).

Figura 23 – Criação da classe *Java Bean* Produto – Parte 1

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

Para deixar o projeto bem estruturado, vamos criar um pacote para a classe

Produto, para isso, renomeie o *package* para “br.com.fiap.bean”. Depois de dar o

nome à classe, finalize o processo (Figura “Criação da classe *Java Bean* Produto –

## Parte 2”).

Figura 24 – Criação da classe *Java Bean* Produto – Parte 2

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

A classe Produto deve conter os atributos: nome, quantidade e preço. Iguais

aos campos do formulário. Faça a implementação conforme o Código-fonte “*Java*

## Bean Produto”.

package br.com.fiap.bean;

## public class Produto {

private String nome;

private int quantidade;

private double valor;

public Produto() { super(); }

public Produto(String nome, int quantidade, double valor) { super(); this.nome = nome; this.quantidade = quantidade; this.valor = valor; }

public String getNome() { return nome; }

public void setNome(String nome) { this.nome = nome; }

public int getQuantidade() { return quantidade; }

public void setQuantidade(int quantidade) { this.quantidade = quantidade; }

public double getValor() { return valor; }

public void setValor(double valor) { this.valor = valor; }

}

Código-fonte 30 – *Java Bean* Produto

Fonte: Elaborado pelo autor (2017)

Para finalizar a classe, crie os *gets* e *sets* para encapsular os atributos. Crie

também os construtores, um que receba como parâmetro os valores para todos os

atributos e outro que seja um construtor padrão, isto é, um construtor sem parâmetros.

Dica: após a criação dos atributos, pressione Ctrl + 3 no Eclipse e digite

generate constructor using fields. Faça o mesmo para declarar os métodos getter /

## setter (generate getters and setters).

Agora estamos prontos para implementar a *Servlet*. Essa classe tem a

responsabilidade de recuperar os dados enviados pelo usuário, enviar estes dados

para outra parte da aplicação, responsável pelas regras de negócio ou persistência e,

por fim, devolver uma informação para o usuário.

## Analise o Código-fonte “Implementação da Servlet”.

package br.com.fiap.controller;

import java.io.IOException; import java.util.ArrayList; import java.util.List;

import javax.servlet.ServletException; import javax.servlet.annotation.WebServlet; import javax.servlet.http.HttpServlet; import javax.servlet.http.HttpServletRequest; import javax.servlet.http.HttpServletResponse;

import br.com.fiap.bean.Produto;

@WebServlet("/produto") public class ProdutoServlet extends HttpServlet {

private static List<Produto> lista = new ArrayList<Produto>();

private static final long serialVersionUID = 1L;

protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

//Recupera os parâmetros do formulário String nome = request.getParameter("nome");

int qtd = Integer.parseInt(request.getParameter("quantidade")); double valor = Double.parseDouble(request.getParameter("valor"));

//Cria um objeto do tipo Produto Produto produto = new Produto(nome, qtd, valor);

//Adiciona o produto na lista lista.add(produto);

//Mensagem de sucesso request.setAttribute("msg","Produto cadastrado!");

request.getRequestDispatcher("cadastro- produto.jsp").forward(request, response); }

} Código-fonte 31 – Implementação da *Servlet*

Fonte: Elaborado pelo autor (2017)

Como configuramos a *action* do formulário com “produto”, precisamos colocar

o mesmo valor na anotação @WebServlet(“/produto”), e devemos, também,

implementar o código no método doPost, já que o formulário HTML utiliza o método

POST, que é mais indicado para cadastros.

Como ainda não vamos utilizar o banco de dados, empregaremos uma coleção

(*List*) de Produtos para gravar as informações. Esta lista deve ser estática, pois deve

pertencer à classe e não à instância desta classe. Assim, todos os objetos dessa

*Servlet* compartilham a mesma lista, ou seja, todos possuem a mesma informação.

Isso será feito para simular o banco de dados, mas não se preocupe, logo

## implementaremos uma aplicação completa.

Dentro do método doPost, recuperamos todas as informações do formulário por

meio da *request* e do método getParameter(“campo”); lembre-se de que o valor do

parâmetro do método deve ser o mesmo do nome do campo do formulário do qual

## você quer recuperar o valor.

Depois de recuperar os valores, instanciamos uma classe Produto, passando

os valores em seu construtor. Com isso, podemos adicionar esse objeto na lista para

## “salvar no banco de dados”.

Por fim, devemos dar uma resposta para o usuário. Vamos adicionar uma

mensagem como um atributo do *request* e depois encaminhar uma página, que neste

caso será a mesma página de cadastro de produto.

O último detalhe é ajustar a página JSP para exibir esta mensagem. Mas, antes,

vamos adicionar as bibliotecas JSTL na nossa aplicação. Copie e cole os dois *jars*

dentro do diretório Web Content > WEB-INF > lib (Figura “Configuração das

bibliotecas JSTL”).

Figura 25 – Configuração das bibliotecas JSTL

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

Agora, podemos utilizar a *tag* JSTL <c:if> para testar se existe uma mensagem

no *request* e exibir a caixa de mensagem (Código-fonte “Exibindo a mensagem de

sucesso”).

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <%@ taglib prefix="c" uri="[http://java.sun.com/jsp/jstl/core"](http://java.sun.com/jsp/jstl/core") %> <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "[http://www.w3.org/TR/html4/loose.dtd"](http://www.w3.org/TR/html4/loose.dtd")> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">

<title>Cadastro de Produto</title> <%@ include file="header.jsp" %> </head> <body>

<%@ include file="menu.jsp" %> <div class="container"> <h1>Cadastro de Produto</h1>

**<c:if test**=**"**${**not empty** msg }**">** **<div class=**"alert alert-success"**>** ${msg} **</div>** **</**c:if**>**

<form action="produto" method="post"> <div class="form-group"> <label for="id-nome">Nome</label> <input type="text" name="nome" id="id- nome" class="form-control"> </div> <div class="form-group"> <label for="id-qtd">Quantidade</label> <input type="text" name="quantidade" id="id-qtd" class="form-control"> </div> <div class="form-group"> <label for="id-valor">Valor</label> <input type="text" name="valor" id="id- valor" class="form-control"> </div> <input type="submit" value="Salvar" class="btn btn-primary"> </form> </div> <%@ include file="footer.jsp" %>

</body> </html>

Código-fonte 32 – Exibindo a mensagem de sucesso

Fonte: Elaborado pelo autor (2017)

Implementamos o teste para que a caixa não seja sempre visível, já que não

queremos mostrar quando não existir uma mensagem. Adicionamos uma classe do

*Bootstrap* na <div> para criar uma caixa de mensagem de sucesso. Não podemos nos

esquecer de adicionar a *taglib* na página.

Agora, já podemos testar. Execute a página e preencha os campos do

formulário (Figura “Teste do cadastro de produto”).

Figura 26 – Teste do cadastro de produto

Fonte: Elaborado pelo autor (2017)

Podemos ver a mensagem de sucesso após enviar os dados para o servidor,

clicando no botão Salvar (Figura “Teste da mensagem de sucesso”).

Figura 27 – Teste da mensagem de sucesso

Fonte: Elaborado pelo autor (2017)

Cadastro realizado! Vamos desenvolver a funcionalidade de listagem de

produtos. O primeiro passo é ajustar a *Servlet*, ou seja, implementar o método doGet,

pois a *Servlet* será acionada por meio de um link e não de um formulário.

A *Servlet* precisa enviar a lista para a tela JSP e depois encaminhar o usuário

para a página de listagem. São duas linhas de código! Observe o Código-fonte “Ajuste

na *Servlet* para a funcionalidade de listagem”.

@Override protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException { request.setAttribute("produtos", lista); request.getRequestDispatcher("lista- produto.jsp").forward(request, response); } Código-fonte 33 – Ajuste na *Servlet* para a funcionalidade de listagem

Fonte: Elaborado pelo autor (2017)

A página JSP deve se chamar “lista-produtos.jsp”, sendo o nome do atributo

## com a lista “produtos”.

Vamos criar esta página JSP dentro do diretório Web Content. O Código-fonte

“Página JSP de listagem de produtos” apresenta a implementação da página.

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <%@ taglib prefix="c" uri="[http://java.sun.com/jsp/jstl/core"](http://java.sun.com/jsp/jstl/core") %> <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "[http://www.w3.org/TR/html4/loose.dtd"](http://www.w3.org/TR/html4/loose.dtd")> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <title>Cadastro de Produto</title> <%@ include file="header.jsp" %> </head> <body>

<%@ include file="menu.jsp" %> <div class="container"> <h1>Produtos</h1> <table class="table table-striped"> <tr> <th>Nome</th> <th>Quantidade</th> <th>Valor</th> </tr> <c:forEach items="${produtos }" var="p"> <tr> <td>${p.nome}</td> <td>${p.quantidade}</td>

<td>${p.valor}</td> </tr> </c:forEach> </table> </div> <%@ include file="footer.jsp" %>

</body> </html> Código-fonte 34 – Página JSP de listagem de produtos

Fonte: Elaborado pelo autor (2017)

Utilizamos o *include* para adicionar o menu, css e *scripts* na página. Criamos

uma tabela HTML com uma classe do *Bootstrap*, para estilizar. Para exibir todos os

itens cadastrados, utilizamos a *taglib* <c:forEach>;não se esqueça de adicionar a

## taglib na página.

A *tag* <c:forEach> recebe a lista no atributo **itens**, por isso, utilizamos a EL com

o nome do atributo que foi adicionado na *Servlet* (produtos). O atributo **var** define o

nome da variável que receberá cada item da lista. Desta forma, basta utilizar a variável

## para acessar os atributos do produto.

Para finalizar, não podemos simplesmente executar a página como fizemos

com o cadastro. Precisamos, primeiro, executar a *Servlet*, pois é ela que envia os

produtos cadastrados para a página JSP exibir. Assim, podemos testar a

funcionalidade de listagem executando o projeto e ajustando a URL com o endereço

[http://localhost:8080/JSTL/produto](http://localhost:8080/JSTL/produto)

Desta forma, o browser envia uma requisição com o método GET para a

*Servlet*, que devolve a página JSP com a lista de produtos.

Para que não seja preciso sempre modificar a URL para acessar a página,

vamos arrumar os links da barra de navegação. Assim, abra o JSP de menu e ajuste

os links, conforme o Código-fonte “Página JSP de listagem de produtos”.

<nav class="navbar navbar-expand-lg navbar-dark bg-dark"> <a class="navbar-brand" href="home.jsp">FIAP</a> <button class="navbar-toggler" type="button" data- toggle="collapse" data-target="#navbarSupportedContent" aria- controls="navbarSupportedContent" aria-expanded="false" aria- label="Toggle navigation"> <span class="navbar-toggler-icon"></span> </button>

<div class="collapse navbar-collapse" id="navbarSupportedContent"> <ul class="navbar-nav mr-auto"> <li class="nav-item"> <a class="nav-link" href="cadastro- produto.jsp">Cadastro</a> </li> <li class="nav-item"> <a class="nav-link" href="produto">Produtos</a> </li> </ul> <form class="navbar-nav mr-auto" style="margin-left:auto"> <input class="form-control mr-sm-2" type="text" placeholder="Search" aria-label="Search"> <button class="btn btn-outline-success my-2 my-sm-0" type="submit">Search</button> </form> </div> </nav>

Código-fonte 35 – Página JSP de listagem de produtos

Fonte: Elaborado pelo autor (2017)

Observe que o link para a página de cadastro é o próprio nome da página JSP,

porém, para a página de listagem, é o valor configurado na *Servlet*, no

@WebServlet(“/produto”).

Agora é só testar! Cadastre alguns produtos e depois teste a listagem. O

resultado da listagem é apresentado na Figura “Teste da listagem de produto e menu”.

Figura 28 – Teste da listagem de produto e menu

Fonte: Elaborado pelo autor (2017)

Por enquanto, estamos utilizando uma lista estática para simular o banco de

dados, isso significa que as informações ficam em memória, e caso o servidor seja

atualizado ou reinicializado, as informações serão perdidas.

Mas não se preocupe! Teremos a oportunidade de desenvolver uma aplicação

completa, com banco de dados e a arquitetura MVC. Então, pratique e fique preparado

## para esse novo desafio.

## ATIVIDADE-PIZZARIA DO SR. JOSÉ

Essa atividade não é avaliativa, caso queira ter um feedback, entre em contato

## com seu tutor pelo Teams.

Desde que surgiu, como um pedaço de massa achatado com algum recheio, a

pizza se popularizou pelo mundo, sofrendo adaptações e melhorias.

Atualmente, existem muitas pizzarias espalhadas pelo mundo, inclusive no

## Brasil em praticamente todas as regiões.

Neste contexto, você foi requisitado para desenvolver um sistema para a nova

pizzaria do Sr. José. Este senhor, filho de mãe italiana e pai libanês, precisa de algo

versátil, inicialmente simples, mas com aptidão para adaptações futuras.

Assim sendo, a primeira release do sistema deve conter:

## Aplicação web com:

§ Tela inicial (home) da pizzaria, com fotos, notícias, destaques etc.

## § Tela de cadastro de pizzas.

§ Tela de visualização, edição e exclusão de pizzas.

§ Tela com formulário de contato (pesquise sobre Java Mail).

Os atributos de pizza são: nome (sabor), tipo (doce ou salgada), preço,

ingredientes, calorias estimadas, tamanho (pequena, média ou grande) e borda

## recheada (sim ou não).

- O CRUD pode ser simulado; crie classe para estas operações.
- Crie SNIPPETS para header, footer e menu. **Use JSTL** nas páginas JSP.
- Customize o layout com Bootstrap, jQuery, CSS e JavaScript.
- Realize todos os testes. No final, você deve entregar a interface da aplicação com as principais telas. Caso deseje um feedback, avise o seu tutor via chat privado do Teams.

Para entregar, exporte o projeto pelo eclipse e combine com seu tutor como

## fazer a entrega.

Lembre-se de que, para exportar o projeto, clique com o botão direito do mouse

no projeto e escolha: Export > Export. Depois, dentro do diretório “General”, escolha

a opção “Archive File” e clique em “next”. Verifique se o projeto está marcado. Clique

no botão “browser” e escolha o diretório e o nome do arquivo, depois finalize o

processo. Com isso, um arquivo do tipo **zip** foi gerado no diretório escolhido.

## Bom trabalho!

## REFERÊNCIAS

TUTORIALS POINT. **JSP – Standard Tag Library (JSTL) Tutorial**. [s.d.]. Disponível em: <[https://www.tutorialspoint.com/jsp/jsp_standard_tag_library.htm](https://www.tutorialspoint.com/jsp/jsp_standard_tag_library.htm)>. Acesso em: 14 ago. 2025.

TUTORIALS POINT. **JSP -Expression Language (EL)**. [s.d.]. Disponível em: <[https://www.tutorialspoint.com//jsp/jsp_expression_language.htm](https://www.tutorialspoint.com//jsp/jsp_expression_language.htm)>. Acesso em: 14 ago. 2025.

## GLOSSÁRIO

Acrônimo de *JavaServer Pages Standard Tag* JSTL *Library*. O mesmo que *JavaServer Pages Standard Tag* *TagLibs* *Library*. *Expression Language*, linguagem baseada em EL expressões ativa nas páginas JSP. Linguagem utilizada para escrever código Java *Scriptlets* em páginas JSP através dos marcadores <% %>. Ação realizada pelo usuário ao submeter *request* informações ao servidor e do servidor ao devolver informações ao usuário. *JavaBeans* Classe Java com atributos e suas operações.

*beans* Classe Java com atributos e suas operações. Operações da classe Java para interação com *get/set* os atributos. Marcações do tipo XHTML/XML/HTML que são *tags* traduzidas pelo servidor e transformadas em código Java. Nome de uma fundação de desenvolvimento de software, no qual diversos outros grupos Apache pertencem ao primeiro. A fundação é famosa por possuir o desenvolvimento dos melhores servidores web do planeta. Nome de grupo da Fundação Apache, que é Jakarta responsável pelo desenvolvimento das JSTL. Um JAR (Java ARchive) é um formato de arquivo de pacote normalmente usado para *jars* agregar muitos arquivos de classe Java e metadados e recursos associados (texto, imagens etc.) em um arquivo para distribuição. Um ambiente de desenvolvimento integrado é um aplicativo de software que fornece instalações completas para programadores de IDE computador desenvolverem software. Uma IDE normalmente consiste em um editor de código-fonte, ferramentas de automação de compilação e um depurador.