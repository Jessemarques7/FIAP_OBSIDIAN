## JavaServer Pages

# JAVASERVER PAGES

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

## LISTA DE FIGURAS

Figura 1 – Resultado da execução da página JSP............................................. 6

Figura 2 – Processamento da página JSP.......................................................... 8

Figura 3 – Resultado do processamento da página olaMundo.jsp................... 10

Figura 4 – Código HTML gerado após processamento da página AloMundo.jsp11

Figura 5 – Resultado de uma *Expression* exibindo uma data........................... 13

Figura 6 – Resultado da página inicio.jsp com *include* do menu.jsp no browser16

Figura 7 – Código-fonte do resultado da página inicio.jsp com *include* do menu.jsp

.......................................................................................................................... 16

Figura 8 – Resultado da página com comentários............................................ 18

Figura 9 – Resultado da página com comentários – Código HTML/FONTE.... 19

Figura 10 – Página origem.jsp.......................................................................... 21

Figura 11 – Página destino.jsp.......................................................................... 22

Figura 12 – Página login.jsp.............................................................................. 25

Figura 13 – Página servicos.jsp apresentando o valor do atributo da sessão.. 25

Figura 14 – Página index.jsp apresentando o valor do atributo da sessão....... 25

Figura 15 – Página index.jsp apresentando o resultado do código contador de visitas

.......................................................................................................................... 27

Figura 16 – Resultado da página inicio.jsp com *include* do menu.jsp............... 30

Figura 17 – Resultado da página inicio.jsp com a *Action forward* para a página

index.jsp............................................................................................................ 32

Figura 18 – Criando um projeto Java Web – Parte 1........................................ 33

Figura 19 – Criando um projeto Java Web – Parte 2........................................ 34

Figura 20 – Criando um projeto Java Web – Parte 3........................................ 35

Figura 21 – Site do *Bootstrap*............................................................................ 35

Figura 22 – Download do *Bootstrap*.................................................................. 36

Figura 23 – Criando uma pasta no projeto........................................................ 37

Figura 24 – Estrutura final dos arquivos do *Bootstrap* e JS.............................. 38

Figura 25 – Download do jQuery....................................................................... 39

Figura 26 – Criando uma página JSP – Parte 1................................................ 40

Figura 27 – Criando um projeto Java Web – Parte 2........................................ 41

Figura 28 – Resultado da execução da página inicial....................................... 44

## LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Exemplo de uma página JSP.................................................. 6
Código-fonte 2 – Tag para introdução de código Java no HTML........................ 7
Código-fonte 3 – Exemplo de *Scriptlets*.............................................................. 9
Código-fonte 4 – Exemplo de *Scriptlet* no formato *tag* XML............................... 9
Código-fonte 5 – Página olaMundo.jsp............................................................. 10
Código-fonte 6 – Exemplo de *declaration*......................................................... 11
Código-fonte 7 – Exemplo de *Expression*......................................................... 12
Código-fonte 8 – Sintaxe geral de uma *Directiva*.............................................. 13
Código-fonte 9 – Exemplo de *Directiva page*.................................................... 13
Código-fonte 10 – Exemplo de *Directiva page* com import............................... 14
Código-fonte 11 – Exemplo de utilização de *Directiva include (inicio.jsp)*........ 15
Código-fonte 12 – *SNIPPET* menu.jsp.............................................................. 15
Código-fonte 13 – *Directiva Taglib*.................................................................... 17
Código-fonte 14 – Exemplo de comentário em páginas JSP............................ 17
Código-fonte 15 – Exemplo de comentários JSP e HTML................................ 18
Código-fonte 16 – Comentários JAVA dentro dos *Scriptlets*............................. 19
Código-fonte 17 – Exemplo de objeto implícito *out*........................................... 20
Código-fonte 18 – Página origem.jsp................................................................ 21
Código-fonte 19 – Página destino.jsp com o objeto *request*............................. 22
Código-fonte 20 – Exemplo de objeto implícito *response*................................. 22
Código-fonte 21 – Página login.jsp com o objeto *session* sendo criado........... 24
Código-fonte 22 – Página index.jsp recebendo o atributo que foi criado na sessão
.......................................................................................................................... 24
Código-fonte 23 – Página serviços.jsp recebendo o atributo que foi criado na sessão
.......................................................................................................................... 24
Código-fonte 24 – Exemplo de código de contador de visitas.......................... 26
Código-fonte 25 – Exemplo de Action JSP....................................................... 28
Código-fonte 26 – Exemplo de *Action include*.................................................. 28
Código-fonte 27 – Página inicio.jsp................................................................... 29
Código-fonte 28 – *SNIPPET* menu.jsp.............................................................. 29
Código-fonte 29 – Sintaxe *Action Forward* sem parâmetros com URL relativa 31 Código-fonte 30 – Sintaxe *Action forward* com parâmetros com URL relativa. 31 Código-fonte 31 – Página index.jsp recebendo os parâmetros da *Action forward*31
Código-fonte 32 – Página header.jsp com link para o css do *Bootstrap*........... 41
Código-fonte 33 – Página footer.jsp com *javascripts*........................................ 41
Código-fonte 34 – Página inicial da aplicação – index.jsp................................ 42
Código-fonte 35 – Menu para a aplicação........................................................ 43
Código-fonte 36 – Página inicial com o menu................................................... 44

## SUMÁRIO

1 JAVASERVER PAGES...................................................................................... 5

1.1 Introdução ....................................................................................................... 5
1.2 Vantagens de utilizar JSP............................................................................... 7
1.3 Processamento do JSP................................................................................... 7
1.4 Elementos do JSP........................................................................................... 8
1.4.1 Scriptlets....................................................................................................... 9
1.5.1 Declarations ................................................................................................. 11
1.5.2 Expressions.................................................................................................. 12
1.5.3 Directivas...................................................................................................... 13
1.5.4 Comentários................................................................................................. 17
1.6 Objetos implícitos............................................................................................ 19
1.6.1 Objeto out..................................................................................................... 20
1.6.2 Objeto request.............................................................................................. 20
1.6.3 Objeto response........................................................................................... 22
1.6.4 Objeto session.............................................................................................. 23
1.6.5 Objeto application......................................................................................... 26
1.6.6 Objeto pageContext..................................................................................... 27
1.7 JSP actions ..................................................................................................... 28
1.7.1 Action <jsp:include>..................................................................................... 28
1.7.2 Action <jsp:forward>..................................................................................... 30
1.8 Prática!............................................................................................................ 32
ATIVIDADE: CALCULADORA FATORIAL / FIBONACCI..................................... 45
REFERÊNCIAS..................................................................................................... 47

## 1 JAVASERVER PAGES

## 1.1 Introdução

Integrar páginas HTML com a plataforma Java, apenas com o uso de Servlets recuperando dados de formulários e construindo páginas de resposta é funcional, porém trabalhoso e ruim de dar manutenção. Neste contexto, vamos estudar uma tecnologia que potencializa a construção de aplicações web em apoio às Servlets, o Java Server Pages (JSP). JSP é uma tecnologia que auxilia os desenvolvedores de software a criarem páginas web, geradas dinamicamente e baseadas em HTML, Extensible Markup Language (XML) ou outros tipos de documentos. Lançada em 1999 pela Sun Microsystems, a JSP é similar ao PHP, porém utiliza a linguagem de programação Java.

Para implantar e executar Java Server Pages é requerido um servidor web compatível com um container Servlet, como Apache Tomcat, RedHat JBoss Wildfly ou Oracle Glassfish. Por ser baseada na linguagem de programação Java, tem a vantagem da portabilidade de plataforma, que permite a sua execução em diversos sistemas operacionais, como o Windows da Microsoft, Unix e Linux, pois é executada com a ajuda do servidor de aplicação. Este recurso permite ao desenvolvedor web produzir aplicações que acessem o banco de dados, manipulem arquivos, capturem informações a partir de formulários, além de informações sobre o usuário e sobre o servidor. Uma página criada com a tecnologia JSP, após implantada em um servidor de aplicação compatível com a tecnologia Java EE, é transformada por uma Servlet. (Código-fonte “Exemplo de uma página JSP”).

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "[http://www.w3.org/TR/html4/loose.dtd"](http://www.w3.org/TR/html4/loose.dtd")> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <title>Exemplo JSP</title> </head> <body>

<ul>

<%for(int x = 0; x < 10; x++){%>

<li><%=x %></li>

<%}%>

</ul>

</body> </html> Código-fonte 1 – Exemplo de uma página JSP

Fonte: Elaborado pelo autor (2016)

O código-fonte possui a extensão **.jsp**, porém tem características de um arquivo HTML comum, com o diferencial de permitir o uso de código Java embutido, que ao ser processado por um Web *Container* gera o resultado exibido na Figura “Resultado da execução da página JSP”.

Figura 1 – Resultado da execução da página JSP

Fonte: Elaborado pelo autor (2016)

Nesta ilustração, podemos ver que foi gerado o resultado esperado, a iteração do loop **for** dentro dessa *tag* especial, que é apresentada no Código-fonte “Tag para introdução de código Java no HTML”.

<% .... %>
Código-fonte 2 – Tag para introdução de código Java no HTML

Fonte: Elaborado pelo autor (2016)

Estas tags são chamadas de Scriptlets e permitem inserir códigos Java dentro de um código em HTML. Assim, por meio da tecnologia JSP podemos integrar código Java com código HTML em um único arquivo.

## 1.2 Vantagens de utilizar JSP

Sabemos ser possível utilizar as *Servlets* para criar e enviar uma página HTML para o usuário. Porém, utilizar as instruções **println** para criar o conteúdo de uma página inteira é trabalhoso. Fazer manutenção ou construir páginas complexas com CSS e Javascript, é impraticável. Imagine o tamanho da Servlet que precisaríamos criar para gerar uma página que tenha um menu, um campo de busca e uma tabela, por exemplo. É mais amigável desenvolver uma página web em um editor que entenda as *tags* e tenha suporte a essa tecnologia. Outra vantagem é que estamos separando as responsabilidades em camadas, o que deixa nosso sistema com uma arquitetura mais adequada. E por que não utilizar somente código HTML? Infelizmente, o código HTML é estático, ou seja, não podemos construir uma página dinamicamente só com ele.

## 1.3 Processamento do JSP

Como funciona o processamento de um JSP? A Figura “Processamento da página JSP” apresenta a sequência de processos para que um JSP possa ser processado a fim de se tornar a página HTML final.

Figura 2 – Processamento da página JSP

Fonte: Tutorialspoint (2011)

- 1-Ocorre uma requisição HTTP do browser para servidor onde está a aplicação web.
- 2 e 3 - Os componentes JSP presentes no servidor de aplicação realizam a conversão do texto do JSP para o código Java, transformando-o em uma *Servlet*.
- 4-Esses mesmos componentes JSP realizam a compilação do arquivo transformado.
- 5 - O servidor de aplicação executa a *Servlet* que foi gerada a partir do JSP e gera uma resposta HTML para o cliente.
- 6 - O servidor de aplicação encaminha a resposta HTML para o cliente.
## 1.4 Elementos do JSP

Vamos abordar os principais elementos de uma página JSP. Cada elemento é responsável por alguma função na página, por exemplo, para utilizar uma biblioteca

de *tags*, precisamos utilizar o elemento “Diretiva”, a fim de escrever código Java, utilizamos os *Scriptlets*, e assim por diante.

## 1.4.1 Scriptlets

Os *Scriptlets* são blocos de código Java inseridos dentro das páginas JSP. Como vimos, os Scriptlets devem iniciar com <% e terminar com %>, conforme exemplo do Código-fonte “Exemplo de Scriptlets”.

<% String str = "JSP"; %> Código-fonte 3 – Exemplo de *Scriptlets*

Fonte: Elaborado pelo autor (2016)

Mas também podem ser escritos no formato de *tag* XML, conforme exemplo do Código-fonte “Exemplo de *Scriptlet* no formato *tag* XML” <jsp:scriptlet>

String str = "JSP";

</jsp:scriptlet> Código-fonte 4 – Exemplo de *Scriptlet* no formato *tag* XML

Fonte: Elaborado pelo autor (2016)

Entre estas *tags* podemos inserir código Java e, assim que o JSP for processado, será interpretado e executado. Os elementos HTML devem estar fora dos *Scriptlets*, somente código Java pode ser inserido nesse bloco. O Código-fonte “Página olaMundo.jsp” mostra um exemplo de página JSP.

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <title>Alô Mundo!</title> </head> <body>

<p>Alô Mundo!</p>

<p> <% out.println("Seu IP é : " + request.getRemoteAddr()); %> </p>

</body> </html> Código-fonte 5 – Página olaMundo.jsp

Fonte: Elaborado pelo autor (2016)

Podemos perceber que neste código existe a implementação dos *Scriptlets,* utilizando um método do objeto *request* para recuperar o IP do usuário. Na Figura “Resultado do processamento da página olaMundo.jsp,” é apresentado o resultado da execução da página no browser do usuário.

Figura 3 – Resultado do processamento da página olaMundo.jsp

Fonte: Elaborado pelo autor (2016)

Já na Figura “Código HTML gerado após processamento da página AloMundo.jsp”, exibimos o código-fonte da página HTML. Para ver o código-fonte,

você pode clicar com o botão direito do mouse e escolher a opção “Código Fonte” ou algo similar, dependendo do navegador que estiver utilizando.

Figura 4 – Código HTML gerado após processamento da página AloMundo.jsp

Fonte: Elaborado pelo autor (2016)

Nesta figura podemos observar o código HTML final, e que os *Scriptlets* sumiram. O que aconteceu? Podemos ver apenas o resultado do processamento da página JSP, ou seja, HTML regular puro, gerado pelo servidor de aplicação. Lembre- se de que o browser consegue interpretar o código HTML, mas ele não consegue compreender código Java.

## 1.5.1 Declarations

Declarations são declarações de variáveis ou métodos que podem ser utilizados dentro da página JSP. São parecidos com os atributos de uma classe. O Código-fonte “Exemplo de declaration” apresenta alguns exemplos:

<%! String nome = "JSP"; %> <%! int nr = 0; %> <%! Object obj = new Object(); %> Código-fonte 6 – Exemplo de *declaration*

Fonte: Elaborado pelo autor (2016)

Uma *declaration* começa com o sinal de **<%!** e termina com **%>**. Note que é muito parecido com *Scriptlets*, porém o início da declaração possui o caractere “!” (exclamação).

## 1.5.2 Expressions

O elemento *Expression* é parecido com os *Scriptlets* e *Declarations*, porém a principal diferença é que o utilizamos para dar saída em informações que serão apresentadas nas páginas JSP. O detalhe está na sintaxe da *Expression* que, diferentemente dos outros dois elementos, não se utiliza de ponto e vírgula para encerrar a linha. E, para apresentar a informação, utiliza-se operador de atribuição (sinal de igual). Vejamos um exemplo com o Código-fonte “Exemplo de Expression”:

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <title>Expression</title> </head> <body>

A data de hoje é : <%=(new java.util.Date()).toLocaleString()%>

</body> </html> Código-fonte 7 – Exemplo de *Expression*

Fonte: Elaborado pelo autor (2016)

O resultado da execução pode ser visto na Figura “Resultado de uma *Expression* exibindo uma data”.

Figura 5 – Resultado de uma *Expression* exibindo uma data

Fonte: Elaborado pelo autor (2022)

## 1.5.3 Directivas

*Directivas* são utilizadas para alterar informações em um contexto geral das páginas JSP. A *Directiva* é formada pela mesma sintaxe dos *Scriptlets*, porém no sinal que abre o elemento deve ser adicionado o caractere @ (arroba), veja os exemplos de Códigos-fonte “Sintaxe geral de uma *Directiva” e “*Exemplo de *Directiva page”.* <%@ nome_directiva atributos %> Código-fonte 8 – Sintaxe geral de uma *Directiva*

Fonte: Elaborado pelo autor (2016)

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> Código-fonte 9 – Exemplo de *Directiva page*

Fonte: Elaborado pelo autor (2016)

Podemos definir juntamente com as *Directivas*:

1) Propriedades na página.
2) Incluir código de uma fonte externa na página.
3) Definir TagLibs.
**TagLibs** – São um conjunto de *tags* HTML customizadas para utilização específica em páginas JSP. Seu formato é igual ao de uma *tag* HTML, porém no momento do processamento são interpretadas de maneira diferente.

## 1.5.3.1 Directiva Page

A *Directiva page* é responsável por definir propriedades da página, tais como a linguagem que será utilizada, o tipo de texto que será formatado, o *charset* para a codificação da página, veja o Código-fonte “Exemplo de *Directiva page* com import”.

<%@ page import="java.util.*" language="java" contentType="text/html; charset=ISO-8859-1" pageEncoding="ISO-8859-1"%> Código-fonte 10 – Exemplo de *Directiva page* com import

Fonte: Elaborado pelo autor (2016)

Entre as propriedades dessa *Directiva*, podemos destacar a **import**, que nos permite utilizar toda a API Java na página JSP. No exemplo do código-fonte, podemos ver que a *Directiva page* utiliza o **import** do pacote **java.util**. Com isso, podemos utilizar as classes e interfaces desse pacote, como o **List** e o **ArrayList**, lembrando que, para utilizar o código Java na página JSP, precisamos dos *Scriptlets*.

## 1.5.3.2 Directiva include

A *Directiva include* é responsável por realizar a inclusão de um arquivo na página atual. O *include* pode ser utilizado para adicionar arquivos a fim de compor a página atual, hoje o desenvolvimento é modularizado, e com *include* você pode criar partes do seu site como se fosse um lego. O interessante aqui é que, quando o arquivo é incluído na página atual, ele se torna parte dela, então o ideal é você criar “*SNIPPETS*”.

**SNIPPETS** – Trechos de códigos independentes do contexto em que está inserido.

Vejamos um exemplo de página JSP que inclui um menu. A seguir, são apresentados os Códigos-fonte “Exemplo de utilização de *Directiva include (inicio.jsp)”* e “SNIPPET menu.jsp”, respectivamente.

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <link rel="stylesheet" type="text/css" href="css/estilo.css"> <title>Página Inicial</title> </head> <body>

<!--Aqui está inserido o menu. --> <nav> <%@ include file="menu.jsp" %> </nav>

</body> </html> Código-fonte 11 – Exemplo de utilização de *Directiva include (inicio.jsp)*

Fonte: Elaborado pelo autor (2016)

<p>SCRIPTS WEB</p> <ul> <li>JSP</li> <li>ASP</li> <li>PHP</li> <li>CFM</li> <li>CGI</li> </ul> Código-fonte 12 – *SNIPPET* menu.jsp

Fonte: Elaborado pelo autor (2016)

No exemplo, observamos que temos duas páginas, uma com a estrutura HTML completa e a outra, que é o *SNIPPET*, apenas com o código necessário para utilização na inclusão. O resultado é apresentado na Figura “Resultado da página inicio.jsp com *include* do menu.jsp no browser”, em que podemos ver que a página inicio.jsp foi exibida no browser com o código do menu.jsp.

Figura 6 – Resultado da página inicio.jsp com *include* do menu.jsp no browser

Fonte: Elaborado pelo autor (2016)

Podemos ainda analisar o código HTML final, que o browser está exibindo (Figura “Código-fonte do resultado da página inicio.jsp com *include* do menu.jsp”). É possível ver que no final é uma página integrada.

Figura 7 – Código-fonte do resultado da página inicio.jsp com *include* do menu.jsp

Fonte: Elaborado pelo autor (2016)

## 1.5.3.3 Directiva Taglib

A Directiva taglib é responsável por referenciar *TagLibraries* na página JSP. Com essa Directiva é possível utilizar uma infinidade de *tags* customizadas para a construção das páginas JSP. Vejamos o exemplo Código-fonte “Directiva Taglib”:

<%@ taglib prefix="c" uri="[http://java.sun.com/jsp/jstl/core"%](http://java.sun.com/jsp/jstl/core"%)> Código-fonte 13 – *Directiva Taglib*

Fonte: Elaborado pelo autor (2016)

## 1.5.4 Comentários

Os comentários em JSP são parecidos com comentários em HTML, porém não aparecem no resultado do processamento da página.

Comentários de páginas JSP são iguais à notação dos Scriptlets, porém em seu interior eles possuem dois hifens, conforme pode ser visualizado no Código-fonte “Exemplo de comentário em páginas JSP”:

<%--Comentário em páginas JSP --%> Código-fonte 14 – Exemplo de comentário em páginas JSP

Fonte: Elaborado pelo autor (2016)

Para ilustrar a diferença entre comentários JSP e HTML, veja o Código-fonte “Exemplo de comentários JSP e HTML”.

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <title>Comentários</title> </head> <body>

## <p>Aqui foi feito um comentário JSP</p>

## <%--JAVA SERVER PAGES --%>

<p>Aqui foi feito um comentário HTML</p> <!--HYPER TEXT MARKUP LANGUAGE -->

</body> </html> Código-fonte 15 – Exemplo de comentários JSP e HTML

Fonte: Elaborado pelo autor (2016)

Como esperado, o código comentado não aparece no browser do usuário,

Figura “Resultado da página com comentários”.

Figura 8 – Resultado da página com comentários

Fonte: Elaborado pelo autor (2016)

Ao analisar o código HTML final (Figura “Resultado da página com comentários – Código HTML/FONTE”), podemos ver que somente o comentário HTML permanece, pois os elementos JSP são processados no servidor, sendo os comentários com JSP retirados do HTML final.

Figura 9 – Resultado da página com comentários – Código HTML/FONTE

Fonte: Elaborado pelo autor (2016)

Além dos comentários diretamente nas páginas, temos a opção de utilizar os comentários da linguagem Java dentro dos *Scriptlets*, como se estivéssemos em uma classe, conforme podemos visualizar no Código-fonte “Comentários JAVA dentro dos *Scriptlets*”.

<% //Comentário de Linha /* Comentário de Bloco */ %> Código-fonte 16 – Comentários JAVA dentro dos *Scriptlets*

Fonte: Elaborado pelo autor (2016)

## 1.6 Objetos implícitos

Os objetos implícitos são componentes que o servidor disponibiliza em cada página sem a necessidade de declaração. Estes objetos já estão prontos para utilização; estão disponíveis e podem ser acessados diretamente dentro dos *Scriptlets.*

## 1.6.1 Objeto out

O objeto **out** é derivado da classe JspWriter, que permite dar saída aos dados (Código-fonte “Exemplo de objeto implícito out”):

<% //Objeto out out.println("Objetos Implícitos JSP!"); %> Código-fonte 17 – Exemplo de objeto implícito *out*

Fonte: Elaborado pelo autor (2016)

Ele utiliza um método chamado print() ou println() para imprimir as informações na tela.

print() – Imprime as informações sem a quebra de linha. println() – Imprime as informações com uma quebra de linha.

## 1.6.2 Objeto request

O objeto ***request*** é um dos objetos mais importantes a se comentar, ele é responsável pela transmissão de parâmetros, atributos e redirecionamentos. É impossível imaginar um cenário web sem esse objeto.

Derivado da classe **HttpServletRequest**, é responsável por realizar requisições internas e externas. Para exemplificar o objeto ***request***, vamos criar duas páginas JSP, uma chamada **origem**.**jsp** (Código-fonte “Página origem.jsp”) e outra **destino**.**jsp** (Código- fonte “Página destino.jsp com o objeto *request”*) para passar um parâmetro por meio do ***request***.

<%@ page language="java" contentType="text/html; charset=ISO-8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html> <html> <head>

<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <title>ORIGEM DOS DADOS</title> </head> <body>

<!--Link para o envio de parâmetro para a página origem.jsp --> <p><a href="destino.jsp?parametro1=JavaServer_Pages">ENVIO DOS DADOS</a></p>

</body> </html> Código-fonte 18 – Página origem.jsp

Fonte: Elaborado pelo autor (2016)

A Figura “Página origem.jsp” apresenta o resultado da execução do código.

Figura 10 – Página origem.jsp

Fonte: Elaborado pelo autor (2016)

Na página destino.jsp, utilizamos o objeto *request* para recuperar o parâmetro enviado pela página origem.jsp. Depois utilizamos uma *expression* a fim de exibir esse valor na tela.

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <title>DESTINO DOS DADOS</title> </head> <body>

<!--Bloco de Scriptlets para receber o parâmetro da página origem.jsp utilizando o objeto implícito request --> <%

String dados = request.getParameter("parametro1");

%> <!--Bloco de Expression para apresentar o parâmetro recebido --> <p>Parâmetro que foi enviado : <%=dados%></p>

</body> </html> Código-fonte 19 – Página destino.jsp com o objeto *request*

Fonte: Elaborado pelo autor (2016)

O resultado pode ser visto na Figura “Página destino.jsp”. Lembre-se de que para chegar nessa página foi preciso utilizar o link da página **origem**.**jsp**.

Figura 11 – Página destino.jsp

Fonte: Elaborado pelo autor (2016)

## 1.6.3 Objeto response

O objeto ***response*** trabalha em conjunto com o ***request***. Sempre que for realizada uma requisição, deverá ser gerada uma resposta ao cliente. Ou seja, o ***request*** é o *input* (entrada) e o ***response*** é o *output* (saída). O objeto ***response*** deriva da classe **HttpServletResponse** e, assim como os demais objetos, pode ser utilizado implicitamente dentro dos blocos *Scriptlets*. Com esse objeto, podemos controlar o *refresh* (atualização) da página, conforme o exemplo (Código-fonte “Exemplo de objeto implícito *response”*). <% response.setIntHeader("Refresh", 1); %> Código-fonte 20 – Exemplo de objeto implícito *response*

Fonte: Elaborado pelo autor (2016)

## 1.6.4 Objeto session

O objeto ***session*** deriva da classe **HttpSession** e é criado a partir do primeiro ***request*** do cliente para o servidor. Esse objeto possui um ciclo de vida maior do que o ***request**,* assim, podemos adicionar atributos que vão permanecer enquanto o cliente estiver conectado ao sistema. As duas formas de terminar uma sessão do usuário são por *timeout,* ou seja, por um tempo de inatividade do usuário no sistema, e por um método do próprio objeto de sessão, que pode ser utilizado na funcionalidade de *logout*, por exemplo. O objeto ***session*** é muito utilizado nos sistemas para identificar o usuário na aplicação. Vamos criar um exemplo com a utilização do objeto de sessão, para isso vamos desenvolver a página login.jsp e outras duas páginas: index.jsp e servicos.jsp. No login, vamos colocar o nome do nosso usuário na sessão e replicar esse atributo pelas páginas, capturando-o em cada uma delas, conforme o Código-fonte “Página login.jsp com o objeto *session* sendo criado”.

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <title>Exemplo Sessão</title> </head> <body> <% if(request.getParameter("nomeUsuario") != null) session.setAttribute("attrUsuario", request.getParameter("nomeUsuario")); %> <form method="post" action="login.jsp"> <fieldset> <legend>Login</legend> <div> <label>Nome de Usuário</label><br/> <input type="text" name="nomeUsuario">

</div> <div> <label>Senha</label><br/> <input type="password" name="senha"> </div> <div> <input type="submit" value="LOGIN"> </div> </fieldset> </form>

<p><a href="servicos.jsp">SERVIÇOS</a></p> <p><a href="index.jsp">INÍCIO</a></p>

</body> </html> Código-fonte 21 – Página login.jsp com o objeto *session* sendo criado

Fonte: Elaborado pelo autor (2016)

Neste código-fonte podemos observar que o formulário envia as informações para o próprio JSP (login.jsp). Ele valida se existe o parâmetro “nomeUsuario” no ***request***, caso exista, adiciona o valor enviado na sessão, com a chave “attrUsuario”.

Os Códigos-fonte “Página index.jsp recebendo o atributo que foi criado na sessão” e “Página serviços.jsp recebendo o atributo que foi criado na sessão” recuperam o valor armazenado na sessão e exibe na página. <h2>Bem vindo usuário [<%=session.getAttribute("attrUsuario")%>] a página Inicial do Sistema!</h2> <p><a href="servicos.jsp">SERVIÇOS</a></p> <p><a href="login.jsp">LOGIN</a></p> Código-fonte 22 – Página index.jsp recebendo o atributo que foi criado na sessão

Fonte: Elaborado pelo autor (2016)

<h2>Bem vindo usuário [<%=session.getAttribute("attrUsuario")%>] a página de Serviços do Sistema!</h2>

<p><a href="index.jsp">INÍCIO</a></p> <p><a href="login.jsp">LOGIN</a></p> Código-fonte 23 – Página serviços.jsp recebendo o atributo que foi criado na sessão

Fonte: Elaborado pelo autor (2016)

As Figuras “Página login.jsp”, “Página servicos.jsp apresentando o valor do atributo da sessão” e a “Página index.jsp apresentando o valor do atributo da sessão” mostram o resultado da execução das páginas.

Figura 12 – Página login.jsp

Fonte: Elaborado pelo autor (2016)

Figura 13 – Página servicos.jsp apresentando o valor do atributo da sessão

Fonte: Elaborado pelo autor (2016)

Figura 14 – Página index.jsp apresentando o valor do atributo da sessão

Fonte: Elaborado pelo autor (2016)

Observe que o valor do parâmetro enviado foi “fiap”, que pode ser visto nas outras páginas, pois esse valor foi armazenado na sessão do usuário.

Para o teste ficar completo, utilize outro navegador a fim de abrir uma nova sessão. Os valores podem ser diferentes para esses navegadores, já que cada navegador terá uma sessão do usuário.

## 1.6.5 Objeto application

O objeto ***application*** é criado assim que o servidor é inicializado e removido logo que o servidor é finalizado. Um atributo no objeto ***application*** fica disponível para todas as páginas e usuários da aplicação web. Assim, podemos criar o exemplo de um contador de visitas. Um contador de visitas deve contar a quantidade de usuários que visitam a página. Vamos utilizar o método **application.setAttribute(String Key, Object Value);** para definir um atributo no objeto **application**, e o método **application.getAttribute(String Key);** para recuperar esse valor que foi armazenado.

O Código-fonte “Exemplo de código de contador de visitas” apresenta a implementação do contador. <% Integer hitsCount = (Integer)application.getAttribute("hitCounter");

if( hitsCount ==null || hitsCount == 0 ){ /* First visit */ out.println("Welcome to my website!"); hitsCount = 1; }else{ /* return visit */ out.println("Welcome to my website!"); hitsCount += 1; } application.setAttribute("hitCounter", hitsCount);

%>

## <p>Total number of visits: <%= hitsCount%></p>

Código-fonte 24 – Exemplo de código de contador de visitas

Fonte: Elaborado pelo autor (2016)

Primeiro recupera-se o valor do atributo armazenado no objeto ***application*** e depois valida-se vazio ou com o valor 0. Caso esteja com vazio ou zero, o contador é inicializado com o valor 1, caso contrário, o contador é incrementado em 1. Depois, o valor é adicionado novamente na ***application*** e, finalmente, é apresentado na página por meio da ***expression***.

O resultado pode ser visualizado na Figura “Página index.jsp apresentando o resultado do código contador de visitas”.

Figura 15 – Página index.jsp apresentando o resultado do código contador de visitas

Fonte: Elaborado pelo autor (2016)

A cada atualização da página, o valor do contador é incrementado. Caso outro navegador seja aberto, o valor continuará igual para os dois navegadores, ou seja, o valor é único para toda a aplicação.

## 1.6.6 Objeto pageContext

O objeto ***pageContext*** é utilizado como um meio de acesso às informações da página. Está em contato direto com a parte da memória que lida com os erros gerados por meio da URL, bem como o **errorPageURL**. Por meio desse objeto, podemos ter acesso a todos os outros objetos citados anteriormente e diversos métodos, porém um se destaca: o método **removeAttribute** que aceita um ou dois argumentos. Por exemplo: **pageContext.removeAttribute("attrName");** remove o atributo de todos os escopos, bem como PAGE_SCOPE, REQUEST_SCOPE, SESSION_SCOPE e APPLICATION_SCOPE.

Enquanto o código a seguir remove apenas do escopo de página: **pageContext.removeAttribute("attrName", PAGE_SCOPE);** no segundo argumento, podemos determinar o escopo-alvo do qual queremos remover o atributo. Lembrando que esses métodos devem ser chamados dentro de *Scriptlets*.

**errorPageURL**: são aqueles códigos de erros gerados por meio das páginas. Por exemplo: Erro - 404.

## 1.7 JSP actions

As *actions* JSP usam *tags* na sintaxe XML para controlar o comportamento do mecanismo da *Servlet*. Você pode inserir dinamicamente um arquivo, reutilizar componentes *JavaBeans*, encaminhar o usuário para outra página ou gerar HTML dinamicamente. Existe apenas uma sintaxe para o elemento Action, uma vez que está em conformidade com o padrão XML (Código-fonte “Exemplo de Action JSP”).

<jsp:action_name attribute="value" /> Código-fonte 25 – Exemplo de Action JSP

Fonte: Elaborado pelo autor (2016)

Os elementos das *Actions* são basicamente funções predefinidas. A seguir, veremos algumas das mais importantes, para exemplificar sua utilização.

## 1.7.1 Action <jsp:include>

Por meio dessa Action, podemos inserir outros arquivos na página que está sendo gerada. Vejamos a implementação em Código-fonte “Exemplo de Action include”: <jsp:include page="menu.jsp" /> Código-fonte 26 – Exemplo de *Action include*

Fonte: Elaborado pelo autor (2016)

Esta *Action* é muito útil quando se trata de modularizar a aplicação, ou seja, fazer de sua página um verdadeiro lego, isso mesmo, um lego no qual você encaixa cada peça onde quiser. A grande vantagem é o ganho de produtividade. Imagine a cena: você, 1.000 páginas e um cliente impaciente, que lhe diz, “Amigo, eu quero mudar a cor, posição, tamanho e tipo do menu principal”.

No caso do cliente impaciente, basta utilizar uma *Action* JSP para replicar o mesmo arquivo nas 1.000 páginas do projeto fazendo com que, ao invés de modificar as 1.000 páginas, você apenas tenha que realizar a manutenção em uma única, naquela que foi incluída como menu. Muito bom!

Vamos à prática! Os Códigos-fonte “Página inicio.jsp” e “SNIPPET menu.jsp” apresentam a página que utiliza a *Action include* e a página que implementa o menu, respectivamente. <body> <!--Aqui está inserido o menu. --> <nav> <jsp:include page="menu.jsp"></jsp:include> </nav> <hr/>

## <p>Conteúdo da página</p>

</body> Código-fonte 27 – Página inicio.jsp

Fonte: Elaborado pelo autor (2016)

<p>SCRIPTS WEB</p> <ul> <li>JSP</li> <li>ASP</li> <li>PHP</li> <li>CFM</li> <li>CGI</li> </ul> Código-fonte 28 – *SNIPPET* menu.jsp

Fonte: Elaborado pelo autor (2016)

A Figura “Resultado da página inicio.jsp com *include* do menu.jsp” exibe o resultado da execução da página.

Figura 16 – Resultado da página inicio.jsp com *include* do menu.jsp

Fonte: Elaborado pelo autor (2016)

Você deve estar lembrado de uma forma diferente de integrar uma página JSP em outra: a *Directiva include*. A *Action* e a *Directiva include* produzem o mesmo resultado, porém possuem algumas pequenas diferenças. A *Directiva include* insere o JSP no tempo de compilação, assim gera somente uma *Servlet*. Já a *Action include* insere o JSP em tempo de execução, dessa forma gera uma *Servlet* para cada JSP. Ela também pode inserir além de JSP, *Servlets* e HTML. No final, podemos utilizar qualquer um dos métodos para adicionar o menu na nossa aplicação. O importante é não duplicar os códigos!

## 1.7.2 Action <jsp:forward>

Esta *Action* é utilizada para transferir permanentemente o controle para onde a propriedade *page* indicar. Esse local sempre é indicado por uma URL relativa.

Ou seja, podemos utilizar essa *Action* para redirecionar o cliente para qualquer lugar da aplicação. Imagine, por exemplo, um sistema de controle de acesso em que a validação é realizada mediante o nome de usuário e senha; caso a senha ou o nome de usuário sejam digitados incorretamente, o controle é direcionado para uma página de alerta. O Código-fonte “Sintaxe *Action Forward* sem parâmetros com URL relativa” apresenta um exemplo de redirecionamento:

<body>

<jsp:forward page="sucesso.jsp"/>

</body> Código-fonte 29 – Sintaxe *Action Forward* sem parâmetros com URL relativa

Fonte: Elaborado pelo autor (2016)

Existe uma forma de passar parâmetros no *forward*, facilitando, assim, a vida do desenvolvedor. Vamos desenvolver um exemplo implementando uma página que envia e encaminha dois parâmetros para outra página (Código-fonte “Sintaxe *Action forward* com parâmetros com URL relativa”).

<jsp:forward page="index.jsp">

<jsp:param value="Jorginho" name="nome"/> <jsp:param value="25" name="idade"/>

</jsp:forward> Código-fonte 30 – Sintaxe *Action forward* com parâmetros com URL relativa

Fonte: Elaborado pelo autor (2016)

Agora vamos criar o código que vai receber os parâmetros no redirecionamento (Código-fonte “Página index.jsp recebendo os parâmetros da *Action forward”*). <%--Recuperando os parâmetros passados no forward--%>

<p>Nome :<%=request.getParameter("nome")%></p> <p>Idade :<%=request.getParameter("idade")%></p> Código-fonte 31 – Página index.jsp recebendo os parâmetros da *Action forward*

Fonte: Elaborado pelo autor (2016)

O resultado é apresentado na Figura “Resultado da página inicio.jsp com a *Action forward* para a página index.jsp”.

Figura 17 – Resultado da página inicio.jsp com a *Action forward* para a página index.jsp

Fonte: Elaborado pelo autor (2016)

Note que o endereço na barra do navegador ainda é o da página inicial e não o da página que está na *Action forward*. Isso acontece pelo simples fato de a *Action forward* encaminhar juntamente para o valor do seu atributo “page” os objetos request/response, e se você tiver colocado parâmetros ali, eles também serão encaminhados. Resumindo, a URL não muda pelo simples fato de o contexto da página atual ser encaminhado para o alvo, dando oportunidade para recuperarmos as informações que foram enviadas.

## 1.8 Prática!

Pensando nos trabalhos futuros, vamos desenvolver algumas páginas JSP para criar um menu e separar as partes comuns a todas as páginas. Com isso, ganhamos na produtividade e na manutenção de nossas páginas.

Primeiramente, vamos criar um projeto. Clique na opção “File” > “New” > “Dynamic Web Project”, conforme a Figura “Criando um projeto Java Web – Parte 1”.

Figura 18 – Criando um projeto Java Web – Parte 1

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

O próximo passo é dar um nome ao projeto, e como sugestão, utilizamos o nome “JSPs” (Figura “Criando um projeto Java Web – Parte 2”). Não podemos nos esquecer de configurar o servidor, da mesma forma que fizemos no capítulo anterior. Clique em “Target runtime”, escolha a opção “Apache Tomcat”

Figura 19 – Criando um projeto Java Web – Parte 2

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

Depois de configurar o nome do projeto e o servidor, vamos para os próximos passos, clicando no botão “Next”, verifique a existência do WebContent no Content directory, conforme mostrado na Figura “Criando um projeto Java Web – Parte 3”.

Figura 20 – Criando um projeto Java Web – Parte 3

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

Para construir a interface proposta, utilizaremos um framework muito aplicado no mercado, o *Bootstrap*. Para utilizar o *Bootstrap*, vamos baixar os arquivos do endereço: <[http://getbootstrap.com/](http://getbootstrap.com/)> (Figura “Site do *Bootstrap”*).

Figura 21 – Site do *Bootstrap*

Fonte: Getbootstrap (2022)

Clique no botão “Download” para ir à página de download. Aproveite e dê uma olhada na documentação para se inteirar das novidades. A documentação é muito rica e fácil de entender. Utilize o link de download para obter o CSS e JS compilados (Figura “Download do *Bootstrap”*).

Figura 22 – Download do *Bootstrap*

Fonte: Getbootstrap (2022)

Agora que obtivemos os arquivos (faça a extração), precisamos copiá-los dentro do projeto. Para deixar a nossa aplicação bem organizada, vamos criar uma pasta para agrupar os arquivos de css, JavaScript, imagens, ícones etc. Para criar essa pasta, clique com o botão direito do mouse na pasta “Web Content” e escolha a opção “New” > “Folder” (Figura “Criando uma pasta no projeto”).

Figura 23 – Criando uma pasta no projeto

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

A pasta pode possuir qualquer nome, porém os arquivos css e js geralmente ficam em uma pasta chamada “*resources*” ou recursos. Esse é o nome que utilizaremos em nosso projeto. Agora podemos copiar os arquivos nesta pasta. Note que, dentro da pasta *resources,* deixamos a separação dos arquivos javascript e css, cada um em sua respectiva pasta (Figura “Estrutura final dos arquivos do *Bootstrap* e JS”).

Figura 24 – Estrutura final dos arquivos do *Bootstrap* e JS

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

Nesta prática, o *Bootstrap* depende do jQuery, por isso precisamos copiar o arquivo do jQuery na pasta resources/js. Para isso, vá até o endereço do jQuery <[https://jquery.com/download/](https://jquery.com/download/)> e faça o download (Figura “Download do jQuery”).

**Importante:** Leia o conteúdo extra sobre JQuery para compreender seu uso.

Figura 25 – Download do jQuery

Fonte: jQyery (2022)

A sugestão é baixar o “Download the uncompressed, development jQuery 3.6.3”; clique no link com o botão direito, salve o arquivo e depois arraste para a pasta resources/js. Pronto! Agora podemos utilizar o *Bootstrap* para construir as páginas da aplicação.

Precisamos adicionar o css e js em todas as páginas, ou seja, precisamos replicar os códigos <link> e <script> em todas as páginas que utilizam o *Bootstrap*. Por isso, vamos criar uma página JSP para adicionar esse código que se repete e fazer com que as outras páginas JSP a utilizem. Assim, caso seja necessária alguma alteração, basta modificar essa página. Vamos criar o JSP para ter o link do css. Para isso, clique com o botão direito do mouse na pasta “Web Content” e escolha a opção “New” > “JSP File” (Figura “Criando uma página JSP – Parte 1”).

Figura 26 – Criando uma página JSP – Parte 1

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

O próximo passo é dar nome ao JSP. Vamos colocar o nome de “*header”* e finalizar o processo (Figura “Criando um projeto Java Web – Parte 2”).

Figura 27 – Criando um projeto Java Web – Parte 2

Fonte: Elaborado pelo autor. IDE Eclipse (2017)

Como as outras páginas vão “incluir” o código desta página que acabamos de criar, não é necessário que tenha a estrutura completa de uma página HTML, mas sim a parte que queremos adicionar nas outras páginas. Assim, como vamos utilizar somente o css do *Boostrap*; adicionaremos o link para este css (Código-fonte “Página header.jsp com link para o css do *Bootstrap”*). É aqui que você também pode adicionar o link para o seu arquivo de css para customização.

<link rel="stylesheet" type="text/css" href="resources/css/bootstrap.min.css"> Código-fonte 32 – Página header.jsp com link para o css do *Bootstrap*

Fonte: Elaborado pelo autor (2016)

Por que esse código não tem os *javascripts*? Claro que poderíamos adicionar os javascripts do jQuery neste arquivo também, porém esse JSP deve ser “incluído” no cabeçalho (*head*) das páginas, sendo recomendado adicionar os *javascripts* no final, já que uma página é carregada de cima para baixo. É melhor interpretar primeiramente as informações visuais, para dar a sensação de que a página é carregada mais rápido. Vamos criar outra página JSP (footer.jsp) para adicionar os *javascripts* (Código- fonte “Página footer.jsp com os javascripts”).

<script type="text/javascript" src="resources/js/jquery-

3.6.3.js"></script> <script type="text/javascript" src="resources/js/bootstrap.min.js"></script>
Código-fonte 33 – Página footer.jsp com *javascripts*

Fonte: Elaborado pelo autor (2016)

Agora podemos utilizar estas duas páginas. Para isso, vamos criar uma página de exemplo, que será a página inicial da aplicação (index.jsp).

Diferentemente das outras, esta terá a estrutura completa de uma página web (Código-fonte “Página inicial da aplicação – index.jsp”). No cabeçalho, vamos incluir a página header.jsp, e no final, vamos incluir o código da página footer.jsp.

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "[http://www.w3.org/TR/html4/loose.dtd"](http://www.w3.org/TR/html4/loose.dtd")> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <title>Home -JSPs</title> <%@ include file="header.jsp" %> </head> <body> <div class="container"> <h1>JSP -Java ServerPages</h1> </div> <%@ include file="footer.jsp" %> </body> </html> Código-fonte 34 – Página inicial da aplicação – index.jsp

Fonte: Elaborado pelo autor (2016)

Note que adicionamos também uma <div> com a class “*container*” para “zerar” algumas propriedades e dar uma margem à esquerda e outra à direita. Definimos também um título para a página. Para finalizar, vamos criar um menu para a aplicação. Se olharmos a documentação do *Bootstrap*, na área de componentes, existem vários exemplos de *navbar.* Vamos utilizar o primeiro exemplo para adicionar o menu em nosso sistema. Crie um arquivo de nome “menu.jsp”. Neste menu, adicione o código da navbar do *Bootstrap* (Código-fonte “Menu para a aplicação”).

<nav class="navbar navbar-expand-lg navbar-dark bg-dark"> <a class="navbar-brand" href="#">Navbar</a> <button class="navbar-toggler" type="button" data- toggle="collapse" data-target="#navbarSupportedContent" aria- controls="navbarSupportedContent" aria-expanded="false" aria- label="Toggle navigation"> <span class="navbar-toggler-icon"></span> </button>

<div class="collapse navbar-collapse" id="navbarSupportedContent"> <ul class="navbar-nav mr-auto"> <li class="nav-item active"> <a class="nav-link" href="#">Home <span class="sr- only"></span></a> </li> <li class="nav-item"> <a class="nav-link" href="#">Link</a> </li> <li class="nav-item"> <a class="nav-link disabled" href="#">Disabled</a> </li> </ul> <form class="navbar-nav mr-auto" style="margin-left: auto"> <input class="form-control mr-sm-2" type="text" placeholder="Search" aria-label="Search"> <button class="btn btn-outline-success my-2 my-sm-0" type="submit">Search</button> </form> </div> </nav> Código-fonte 35 – Menu para a aplicação

Fonte: Elaborado pelo autor (2016)

Observe que fizemos um pequeno ajuste para deixar a *navbar* de outra cor. Substituímos a classe “navbar-light bg-ligth” por “navbar-dark bg-dark”, para alterar a cor de fundo da barra de navegação. Agora, basta adicionar o *include* na página inicial (Código-fonte “Página inicial com o menu”).

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "[http://www.w3.org/TR/html4/loose.dtd"](http://www.w3.org/TR/html4/loose.dtd")> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <title>Home -JSPs</title> <%@ include file="header.jsp" %> </head> <body> <%@ include file="menu.jsp" %> <div class="container"> <h1>JSP -Java ServerPages</h1> </div> <%@ include file="footer.jsp" %> </body> </html> Código-fonte 36 – Página inicial com o menu

Fonte: Elaborado pelo autor (2016)

Veja como ficou, na Figura “Resultado da execução da página inicial”.

Figura 28 – Resultado da execução da página inicial

Fonte: Elaborado pelo autor (2017)

Neste capítulo, focamos na implementação de um layout que pode ser reaproveitado em todas as páginas de seu projeto PBL.

Vimos que a elaboração de projetos web dinâmicos são enriquecidos quando utilizamos JSP, e que esta tecnologia alinhada com o uso de Servlets propicia a elaboração de sistemas com códigos limpos e elegantes, mais fáceis para reutilização e manutenção. Separar as responsabilidades é uma boa prática que vamos aprendendo cada vez mais conforme avançamos em nosso curso.

## ATIVIDADE: CALCULADORA FATORIAL / FIBONACCI

Essa atividade não é avaliativa, caso queira ter um feedback, entre em contato com seu tutor pelo Teams

A sequência de Fibonacci, é uma sucessão de números inteiros presente em muitos fenômenos da natureza. Leonardo de Pisa, conhecido por Fibonacci, descreveu, no século XIII, o crescimento de uma população de coelhos, a partir desta. Nesta sucessão cada termo subsequente corresponde à soma dos dois anteriores.

## Sequência Fibonacci: 0 1 1 2 3 5 8 13 21...

O fatorial de um número **(n)** é o produto de todos os números inteiros positivos menores ou iguais a **(n)**. A notação representada por **(n!),** foi introduzida por Christian Kramp no século XIX. São importantes em análise combinatória. Por exemplo, cálculo de rotas (roteirização). **Fatorial de 5 -- 5! = 5x4x3x2x1 = 120** O desafio para este capítulo é desenvolver uma aplicação web dinâmica com o uso de Servlets e JSP para calcular o Fatorial de um número ou a série Fibonacci de um termo fornecido pelo usuário.

- Elabore um projeto web dinâmico com o Tomcat.
- Implemente as Servlets de controle.
- Implemente a tela da calculadora utilizando JSP, CSS e Javascript. Use algum
framework para estilizar os componentes.

- Os campos devem receber o nome do usuário, um número ou um termo para
o cálculo e a opção de calcular Fatorial ou Fibonacci. Acrescente também um botão para limpar os campos e um para enviar os dados para análise.

- Após a operação, deve ser exibido o resultado com o nome do usuário o tipo
de cálculo que foi feito e a resposta.

- No caso da sequência Fibonacci, exibir a lista completa de números.
- Realize todos os testes.

- No final, você deve entregar a interface da aplicação com as principais telas.
Tente customizar o layout e até mesmo utilizar algum *template* do framework escolhido. Se você pesquisar, existem vários disponíveis gratuitamente. Caso deseje um *feedback,* avise o seu tutor via chat privado do Teams. Para entregar, exporte o projeto pelo eclipse e combine com seu tutor como fazer a entrega. Lembre-se de que, para exportar o projeto, clique com o botão direito do mouse no projeto e escolha: Export > Export. Depois, dentro do diretório “General”, escolha a opção “Archive File” e clique em “next”. Verifique se o projeto está marcado, não são necessários os outros diretórios. Clique no botão “browser “e escolha o diretório e o nome do arquivo, depois finalize o processo. Com isso, um arquivo do tipo **zip** foi gerado no diretório escolhido. Bom trabalho!

## REFERÊNCIAS

**and**

|SINGH,|C. JSP|Interview|Questions||Answers.|2015.|Disponível|em:|
|---|---|---|---|---|---|---|---|---|
|<[https://beginnersbook.com/2015/03/jsp-interview-questions-and-answers/](https://beginnersbook.com/2015/03/jsp-interview-questions-and-answers/)>. Acesso|||||||||
|em: 14 ago. 2025.|||||||||
|TutorialsPoint. <[https://www.tutorialspoint.com/jsp/jsp_overview.htm](https://www.tutorialspoint.com/jsp/jsp_overview.htm)>. Acesso em: 14 ago. 2025.||JSP|–|Overview.|[s.d.].|Disponível||em:|
|WIKIPÉDIA,|a|enciclopédia|livre.|JavaServer|Pages.|[s.d.].|Disponível|em:|

## <[https://pt.wikipedia.org/wiki/JavaServer_Pages](https://pt.wikipedia.org/wiki/JavaServer_Pages)>. Acesso em: 14 ago. 2025.