Servlets

## PENSANDO APLICAÇÃO MOBILE

# SERVLETS

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

Servlets

### LISTA DE FIGURAS

Figura 1 – Sistema realizando *Request/Response*............................................. 6

Figura 2 – Exemplo de requisição a uma Servlet................................................ 7

Figura 3 – Ciclo de vida de uma Servlet............................................................. 8

Figura 4 – Sequência de eventos em uma Servlet........................................... 10

Figura 5 – Exemplo de uma URL para requisição............................................ 15

Figura 6 – Métodos para recuperar cada informação da requisição................. 16

Figura 7 – Exemplo de formulário HTML .......................................................... 18

Figura 8 – Página de resposta de sucesso....................................................... 22

Figura 9 – Página de resposta de erro.............................................................. 23

Figura 10 – Visão geral do processamento da request pela Servlet................. 24

Figura 11 – Resultado da execução do código do formulário HTML................ 25

Figura 12 – Exemplo do formulário HTML (calculadora) enviando as informações

.......................................................................................................................... 28

Figura 13 – Página resposta.jsp após ter recebido o atributo enviado pela *Servlet*

.......................................................................................................................... 28

Figura 14 – Visão geral do fluxo de processamento da request....................... 29

Figura 15 – Resultado da execução do código do formulário HTML................ 31

Figura 16 – Página resposta.jsp apresentando o resultado em HTML ao cliente33

Figura 17 – Diagrama ilustrando o *request* gerado por meio de um link.......... 34

Figura 18 – Aba Servers ................................................................................... 35

Figura 19 – Configurando o servidor – Parte 1................................................. 36

Figura 20 – Configurando o servidor – Parte 2................................................. 37

Figura 21 – Tomcat na aba Servers.................................................................. 37

Figura 22 – Criando um projeto web no Eclipse – Parte 1................................ 38

Figura 23 – Criando um projeto web no Eclipse – Parte 2................................ 39

Figura 24 – Configurando o Content directory.................................................. 40

Figura 25 – Adicionando o projeto ao Tomcat - 1............................................. 41

Figura 26 – Adicionando o projeto ao Tomcat - 2............................................. 42

Figura 27 – Estrutura do projeto web................................................................ 43

Figura 28 – Criando uma página HTML – Parte 1............................................ 44

Figura 29 – Criando uma classe Servlet – Parte 1............................................ 46

Figura 30 – Criando uma classe Servlet – Parte 2............................................ 47

Figura 31 – Criando uma página JSP– Parte 1................................................. 49

Figura 32 – Criando uma página JSP– Parte 2................................................. 50

Figura 33 – Executando a aplicação no Tomcat (servidor) – Parte 1............... 51

Figura 34 – Executando a aplicação no Tomcat (servidor) – Parte 2............... 52

Figura 35 – Resultado da execução da página index.html no navegador........ 52

Figura 36 – Preenchimento do formulário......................................................... 53

Figura 37 – Resultado do envio dos dados do formulário................................. 53

Figura 38 – Exibição do link que foi adicionado à página................................. 54

Figura 39 – Resultado da ação de clicar no link............................................... 56

Servlets

### LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Exemplo de uma *Servlet*.......................................................... 9
Código-fonte 2 – Exemplo do método getHeaderNames.................................. 11
Código-fonte 3 – Exemplo do método getHeader............................................. 12
Código-fonte 4 – Exemplo do método setAttribute e getAttribute..................... 13
Código-fonte 5 – Exemplo do método getAtributteNames................................ 13
Código-fonte 6 – Exemplo do método getCookies............................................ 14
Código-fonte 7 – Exemplo do método getSession............................................ 14
Código-fonte 8 – Exemplo do método getParameter........................................ 15
Código-fonte 9 – Exemplo de método addCookie............................................. 17
Código-fonte 10 – Exemplo de método setContentType.................................. 17
Código-fonte 11 – Exemplo de método getWriter............................................. 17
Código-fonte 12 – Exemplo de implementação do formulário HTML................ 19
Código-fonte 13 – Propriedade action da tag <form> do HTML....................... 19
Código-fonte 14 – Exemplo de uma *Servlet* com seu mapeamento inicial....... 20
Código-fonte 15 – Exemplo de uma *Servlet* com seu mapeamento alterado... 20 Código-fonte 16 – Propriedade action com o valor ajustado para o mapeamento da
Servlet............................................................................................................... 21
Código-fonte 17 – Exemplo de formulário HTML para recuperação de parâmetros
.......................................................................................................................... 21
Código-fonte 18 – Exemplo de Servlet para recuperação de parâmetros........ 22
Código-fonte 19 – Exemplo de formulário HTML (calculadora) para a passagem de
parâmetros........................................................................................................ 25
Código-fonte 20 – Exemplo do método doPost da *Servlet* recebendo os parâmetros
do formulário ..................................................................................................... 26
Código-fonte 21 – Exemplo da página resposta.jsp com a EL......................... 28
Código-fonte 22 – Exemplo de link apontando para Servlet............................. 30
Código-fonte 23 – Exemplo de link apontando para Servlet e passando um
parâmetro.......................................................................................................... 30
Código-fonte 24 – Exemplo de link apontando para Servlet e passando um
parâmetro.......................................................................................................... 31
Código-fonte 25 – Exemplo: código na *Servlet* recebendo/repassando o parâmetro
enviado por link................................................................................................. 32
Código-fonte 26 – Código da página resposta.jsp recuperando atributo por EL
passada pela *Servlet*......................................................................................... 33
Código-fonte 27 – Formulário de cadastro de produto...................................... 45
Código-fonte 28 – Implementação do ProdutoServlet...................................... 48
Código-fonte 29 – Página que exibe as informações enviadas pelo formulário 50
Código-fonte 30 – Link para chamar uma Servlet............................................. 53
Código-fonte 31 – Método doGet da Serlvet..................................................... 55
Código-fonte 32 – Formulário de cadastro de produto...................................... 56

Servlets

### SUMÁRIO

1 SERVLETS......................................................................................................... 5

1.1 Introdução: Servlets ........................................................................................ 5
1.2 Requisição e resposta..................................................................................... 5
1.3 Requisição a uma Servlet............................................................................... 7
1.4 Ciclo de vida de uma *Servlet*........................................................................... 8
1.5 Sequência de eventos no HttpServlet............................................................. 10
1.5.1 Interface HttpServletRequest....................................................................... 10
1.5.2 Interface HttpServletResponse.................................................................... 16
1.6 Aplicação web................................................................................................. 18
1.7 Recuperação de parâmetros........................................................................... 18
1.8 Mapeamento das *Servlets*............................................................................... 19
1.9 Servlet request................................................................................................ 24
1.10 Request por meio de links............................................................................. 29
1.11 Prática!.......................................................................................................... 34
REFERÊNCIAS..................................................................................................... 58

Servlets

### 1 SERVLETS

### 1.1 Introdução: Servlets

Chegou o momento de integrar as páginas web com a plataforma Java. Dessa forma, será possível interagir com páginas HTML para realizar operações com o banco de dados, como um cadastro, busca ou alteração, por exemplo. Assim, você poderá “dar vida” às páginas web que precisará implementar em seu projeto PBL. O componente da plataforma Java Web que será responsável por fazer “esse meio de campo” entre a página (interface) e o modelo de negócio (model) é a Servlet.

*Servlets* são classes Java que realizam o direcionamento de requisições feitas por clientes, como os navegadores (Mozilla Firefox ! ", Chrome ! " ), eles são responsáveis por receber os dados para serem processados e devolver uma resposta a esses clientes.

Essas classes são instaladas em um *Web Container* (Servidor de Aplicação), o que permite à *Servlet* tratar essas requisições.

### 1.2 Requisição e resposta

Para promover a interação entre os diversos componentes envolvidos na programação Web dinâmica, a *Servlet* deve receber uma requisição e devolver uma resposta ao cliente. Veja um exemplo na figura “Sistema realizando *Request/Response”*.

Servlets

Figura 1 – Sistema realizando *Request/Response*

Fonte: Elaborado pelo autor (2016), adaptado por FIAP (2017)

Uma *Servlet* tem a função de recuperar as informações enviadas pelo usuário (por meio de uma requisição) e passar essas informações para outros componentes da aplicação para que sejam processadas. Depois, estes componentes devem retornar algum valor para que a *Servlet* possa enviar uma resposta para o usuário. Parece ou não parece com o meio de campo de um time de futebol? Poderíamos até ilustrar com uma narração. “Olá, iniciamos mais uma transmissão on-line. Aqui quem fala é o seu navegador e vou narrar o processo pelo qual o usuário realiza uma pesquisa. E iniciamos mais uma partida em que temos o usuário, que está indeciso sobre o que pesquisar. O sistema está alerta e tenta autocompletar as frases do usuário, mas ele dribla o sistema e escreve a frase por si mesmo. E lá vai ele chegando perto do botão de Enviar, com o mouse ele vai, vai, vai. Clicou, ele clicou! CLICOUUUUUUUU!!!!!!! “Agora vamos ao nosso comentarista. Diz aí, Servidor de Aplicação, o que só você viu.”

Servlets

“Olha, navegador, eu percebi que o usuário ficou um pouco indeciso na hora de clicar e não aceitou a assistência de autocompletar do sistema. Após o clique, a *Servlet* agarrou a informação, passou para os componentes auxiliares que a processaram, somente depois ela deu a resposta do clique para o usuário, que ficou feliz com a resposta obtida nesse processo de pesquisa realizado aqui hoje e tão brilhantemente narrado por você, navegador.” “Bem amigos, encerramos aqui mais uma transmissão on-line. Quero agradecer a participação do usuário, Servidor de Aplicação, aqui no nosso sistema e até o próximo processo!”

### 1.3 Requisição a uma Servlet

Na figura “Exemplo de requisição a uma Servlet” podemos ver que a Servlet é acessada por vários clientes simultaneamente.

Figura 2 – Exemplo de requisição a uma Servlet

Fonte: Elaborado pelo autor (2016), adaptado por FIAP (2017)

Servlets

Isso é possível pelo fato de terem sido criadas *threads* (linhas de execução paralelas) para cada um dos clientes.

Cada requisição a uma *Servlet* é executada em uma *thread*. O objeto *Servlet* é único na aplicação *Threads são recursos que permitem a execução paralela de* *processos; multitarefas.*

### 1.4 Ciclo de vida de uma Servlet

Alguns objetos têm seu ciclo de vida dividido em etapas bem definidas; os objetos são criados e destruídos dinamicamente em um sistema Orientado a Objetos. E isso não é diferente com as *Servlets*, veja a figura “Ciclo de vida de uma Servlet”.

Figura 3 – Ciclo de vida de uma Servlet

Fonte: Elaborado pelo autor (2016), adaptado por FIAP (2017)

- As *Servlets* são instanciadas pelo *container*, na primeira vez que são acessadas.
- Após iniciadas, as *Servlets* podem atender as requisições.

Servlets

- O *container* decide a hora de destruir as *Servlets* (chamando o método destroy()). *O container é um servidor de aplicação utilizado para servir de ponte*
*(middleware) entre diferentes aplicações, integrando os sistemas. Um container muito* *conhecido e apreciado pela comunidade Java é o Apache Tomcat.*

Para uma classe “se tornar” uma *Servlet*, basta que herde de **HttpServlet**. Esta herança transforma uma classe em *Servlet*, que está pronta para atender às requisições dos clientes. Para isso, a classe deve sobrescrever os métodos **doGet** e/ou **doPost**, dependendo do tipo de requisição que será tratada. O Código-fonte “Exemplo de uma Servlet”, ilustra um exemplo que sobrescreve os métodos **doGet** e **doPost**, assim como o método init(), que é chamado pelo *container* após a mesma ser instanciada.

### public class MeuServlet extends HttpServlet {

public void init(ServletConfig config) throws ServletException { }

public void destroy() { }

protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException { }

public void doPost(HttpServletRequest request, HttpServletResponse response)throws ServletException, IOException { } } Código-fonte 1 – Exemplo de uma *Servlet*

Fonte: Elaborado pelo autor (2016)

Servlets

**ATENÇÃO:** No código-fonte “Exemplo de uma Servlet”, temos dois métodos dentro da *Servlet*: doGet e doPost, os quais representam métodos do protocolo HTTP, o GET e o POST, pois dependendo de como as informações serão submetidas a partir da página HTML, você terá que esperar essas informações em um destes métodos.

### 1.5 Sequência de eventos no HttpServlet

Podemos ver na figura “Sequência de eventos em uma Servlet” como ocorre a sequência de eventos disparados por meio de um *request* até atingir um dos dois métodos que vão processá-lo*.*

Figura 4 – Sequência de eventos em uma Servlet

Fonte: Elaborado pelo autor (2016), adaptado por FIAP (2017)

### 1.5.1 Interface HttpServletRequest

A interface **HTTPServletRequest** contém vários métodos para lidar com as solicitações do cliente. Sempre que uma *Servlet* é invocada, o *container* Web passa

Servlets

os objetos que implementam a interface **HTTPServletRequest** para o método **service**()*.* A interface HTTPServletRequest:- Representa a requisição feita pelo usuário. - Possibilita obter dados enviados pelo *browser*, atributos, informações de endereço de IP, protocolo etc.Possui alguns métodos importantes:

**Enumeration getHeaderNames() -**obtém o nome de todos os atributos do *header* HTTP passados pelo *browser*. Com esse método, é possível listar os nomes dos parâmetros que são enviados na requisição. Estes nomes serão utilizados para recuperar os valores dos atributos. Dessa forma, podemos saber o nome do browser do usuário e qual tipo de dado foi enviado, por exemplo. A implementação pode ser visualizada no código-fonte “Exemplo do método getHeaderNames”.

Enumeration<String> h = request.getHeaderNames();

while (h.hasMoreElements()) { System.out.println("Elemento :" + h.nextElement()); } Código-fonte 2 – Exemplo do método getHeaderNames

Fonte: Elaborado pelo autor (2016)

O resultado da execução deste código-fonte é apresentado a seguir: Saida: Elemento :host Elemento :user-agent Elemento :accept Elemento :accept-language Elemento :accept-encoding Elemento :dnt Elemento :referer Elemento :cookie Elemento :connection Elemento :content-type Elemento :content-length

Servlets

Observe que é possível recuperar qualquer atributo do cabeçalho HTTP. Os nomes dos atributos foram exibidos na saída da execução do método **getHeaderNames()**. **String getHeader(String)** – obtém o valor de um atributo no header HTTP.

A implementação pode ser visualizada no código-fonte “Exemplo do método getHeader”.

System.out.println(request.getHeader("user-agent")); Código-fonte 3 – Exemplo do método getHeader

Fonte: Elaborado pelo autor (2016)

Abaixo, apresentamos um exemplo de saída da execução do código:

Saida: Mozilla/5.0 (Windows NT 10.0; WOW64; rv:47.0) Gecko/20100101 Firefox/47.0

Neste exemplo obtemos o nome e versão do navegador que realizou a requisição. **getAttribute(String) / setAttribute(String, Object)-**permite obter e armazenar objetos java temporariamente na requisição. Esses métodos serão úteis no momento de passar informações da Servlet para a página web. A implementação pode ser visualizada no código-fonte “Exemplo do método setAttribute e getAttribute”.

request.setAttribute("Attr1","1"); request.setAttribute("Attr2","2"); request.setAttribute("Attr3","3"); request.setAttribute("Attr4","4");

System.out.println("Atributo 1 :" + request.getAttribute("Attr1"));

Servlets

System.out.println("Atributo 2 :" + request.getAttribute("Attr2")); System.out.println("Atributo 3 :" + request.getAttribute("Attr3")); System.out.println("Atributo 4 :" + request.getAttribute("Attr4")); Código-fonte 4 – Exemplo do método setAttribute e getAttribute

Fonte: Elaborado pelo autor (2016)

Após armazenar os valores na *request* com o método **setAttribute()**, o código utiliza o método **getAttribute()** para recuperar os valores armazenados e exibe-os no console do eclipse. O resultado da execução pode ser visto abaixo:

Saída: Atributo 1 :1 Atributo 2 :2 Atributo 3 :3 Atributo 4 :4

**Enumeration getAttributeNames()-**obtém todos os nomes dos atributos armazenados na requisição.

O código-fonte “Exemplo do método getAtributteNames” recupera todos os nomes de atributos armazenados no *request* e imprime no console.

Enumeration<String> atrib = request.getAttributeNames();

while (atrib.hasMoreElements()) { System.out.println("Elemento :" + atrib.nextElement()); } Código-fonte 5 – Exemplo do método getAtributteNames

Fonte: Elaborado pelo autor (2016)

### Resultado da execução:

Servlets

Saida: Elemento :Attr1 Elemento :Attr2 Elemento :Attr3 Elemento :Attr4

**Cookie[] getCookies()** – obtém os cookies enviados pelo browser. Cookies são informações que o browser do usuário pode armazenar por um período maior de tempo, muito útil para identificar o usuário e suas preferências.

A implementação pode ser visualizada no código-fonte “Exemplo do método getCookies”.

Cookie[] cookie = request.getCookies(); for(Cookie c : cookie){ System.out.println("Nome do Cookie :" + c.getName()); System.out.println("Nome do Cookie :" + c.getValue()); } Código-fonte 6 – Exemplo do método getCookies

Fonte: Elaborado pelo autor (2016)

**HttpSession getSession()** – obtém a seção do usuário. Esse objeto pode armazenar informações do usuário por um período maior de tempo na aplicação Java. A implementação pode ser visualizada no código-fonte “Exemplo do método getSession”.

HttpSession sessao = request.getSession(); Código-fonte 7 – Exemplo do método getSession

Fonte: Elaborado pelo autor (2016)

**String getParameter(String)**-obtém informações submetidas de um formulário ou link HTML (abordaremos esse método com mais detalhes no decorrer do capítulo).

Servlets

A implementação pode ser visualizada no código-fonte “Exemplo do método getParameter”.

String nome = request.getParameter("nome"); Código-fonte 8 – Exemplo do método getParameter

Fonte: Elaborado pelo autor (2016)

Esse método é o principal na relação entre as páginas HTML/JSP e as *Servlets*, pois é por meio dele que recuperamos os valores de formulários, por exemplo.

Agora que já conhecemos alguns métodos da Interface HttpServletRequest, vamos entender um pouco mais sobre request por meio do protocolo HTTP. A figura “Exemplo de uma URL para requisição” apresenta as partes de uma URL utilizada para realizar uma requisição no servidor.

Figura 5 – Exemplo de uma URL para requisição

Fonte: Elaborado pelo autor (2016), adaptado por FIAP (2017)

Servlets

Já a figura “Métodos para recuperar cada informação da requisição” detalha os métodos da interface **HttpServletRequest** que são utilizados para recuperar cada informação da requisição.

Figura 6 – Métodos para recuperar cada informação da requisição

Fonte: Elaborado pelo autor (2016), adaptado por FIAP (2017)

### 1.5.2 Interface HttpServletResponse

A interface **HTTPServletResponse** contém vários métodos que permitem à *Servlet* responder às solicitações do cliente, representa a resposta que será enviada. Possui alguns métodos: **addCookie(Cookie) -**adiciona um cookie na resposta que será enviado para o browser. A implementação pode ser visualizada no código-fonte “Exemplo do método addCookie”.

Servlets

Cookie cookie = new Cookie("cookieTeste1", "Alexandre|Carlos" ); response.addCookie(cookie); Código-fonte 9 – Exemplo de método addCookie

Fonte: Elaborado pelo autor (2016)

**setContentType(String) -**informa o tipo de retorno que será enviado para o browser. Podemos determinar o tipo como uma página HTML, pdf, texto, imagem, json etc. A implementação pode ser visualizada no Código-fonte “Exemplo do método setContentType”.

response.setContentType("text/html"); Código-fonte 10 – Exemplo de método setContentType

Fonte: Elaborado pelo autor (2016)

**getWriter()**-obtém o objeto **PrintWriter** para envio de texto/html para o browser. Com ele é possível escrever tags HTML e textos que serão exibidos para o usuário.

A implementação pode ser visualizada no código-fonte “Exemplo do método getWriter”.

response.setContentType("text/html"); PrintWriter out = response.getWriter(); out.println("<html>"); out.println("<body>"); out.println("Exemplo Servlet"); out.println("</body>"); out.println("</html>"); Código-fonte 11 – Exemplo de método getWriter

Fonte: Elaborado pelo autor (2016)

Servlets

### 1.6 Aplicação web

Após discorrermos um pouco sobre as *Servlets* e os principais métodos das interfaces que representam o *request* e o *response* (HttpServletRequest e HttpServletResponse), vamos implementar uma *Servlet* que interage com uma página HTML.

### 1.7 Recuperação de parâmetros

Imagine que você criou uma página em HTML com diversos elementos (*tags)*. Sabemos que cada um deles exerce algum tipo de função ao ser interpretado pelo navegador e que todos possuem atributos. São eles que possibilitam a captura das informações no momento da requisição (*request*) nas *Servlets*. Na figura “Exemplo de formulário HTML” é apresentado um formulário para validação de *login* e senha do usuário. O Código-fonte “Exemplo de implementação do formulário HTML” exibe a implementação em HTML deste formulário.

Figura 7 – Exemplo de formulário HTML

Fonte: Elaborado pelo autor (2016)

Servlets

<form action="ExemploServlet" method="post"> <fieldset> <legend>Validação</legend> <label>Login</label> <input type="text" name="login"> <hr /> <label>Senha</label> <input type="text" name="senha"> </fieldset> <input type="submit" value="Enviar"> </form> Código-fonte 12 – Exemplo de implementação do formulário HTML

Fonte: Elaborado pelo autor (2016)

Note que, neste código-fonte, o formulário utiliza o método **POST** do **HTTP** (method), pois este é o verbo mais adequado para um formulário de login. O método **GET** é mais utilizado para recuperar informações – uma busca, por exemplo. Vale observar também a propriedade ***action*** do formulário, essa configuração define o destino das informações do formulário, ou seja, a URL que será utilizada para enviar os dados para o servidor, no código-fonte acima, o ***ExemploServlet*** representa o endereço ou o mapeamento de uma *Servlet* no sistema.

### 1.8 Mapeamento das Servlets

No formulário que está sendo apresentado no Código-fonte “Propriedade action da tag <form> do HTML”, podemos ver que a propriedade action aponta para o nome da *Servlet*. É isso mesmo?

<form action="ExemploServlet" method="post"> <!—Código…--> </form> Código-fonte 13 – Propriedade action da tag <form> do HTML

Fonte: Elaborado pelo autor (2016)

É, mais ou menos, mais ou menos!

Servlets

Sempre que você criar uma *Servlet*, a IDE não tem como saber qual será o endereço, mapeamento ou apelido que você vai definir, então, a IDE assume que o mapeamento será o próprio nome da classe. O mapeamento pode ser realizado por meio do arquivo **web.xml** da aplicação ou de ***annotations***. Anotações em java começam com o caractere @(arroba). Elas têm a função de colocar mais informações em uma classe, método, atributo, parâmetro de método etc. Nesse caso, a anotação **@WebServlet** está informando à **url** que a classe *Servlet* está esperando para ser invocada. Veja a implementação no código-fonte “Exemplo de uma *Servlet* com seu mapeamento inicial”.

@WebServlet("/ExemploServlet") public class ExemploServlet extends HttpServlet {
//.....
} Código-fonte 14 – Exemplo de uma *Servlet* com seu mapeamento inicial

Fonte: Elaborado pelo autor (2016)

Porém, deixar o mesmo nome da classe na url não é bom e podemos ver de longe o porquê. Primeiro, você vai ter um formulário html a que todo mundo vai ter acesso, ou seja, o nome da sua *Servlet* exposto para todos. Isso pode ser um comportamento de risco para o seu sistema, então seria bom mudar esse mapeamento para algo mais amigável e totalmente diferente do nome da *Servlet*. O que acha? Vamos mudar para “/exemplo” – não se esqueça da barra, pois isso indica ao servidor que esse é um mapeamento da *Servlet*. Veja a implementação no código- fonte “Exemplo de uma *Servlet* com seu mapeamento alterado”.

@WebServlet("/exemplo") public class ExemploServlet extends HttpServlet {
//.....
} Código-fonte 15 – Exemplo de uma *Servlet* com seu mapeamento alterado

Fonte: Elaborado pelo autor (2016)

Servlets

Pronto, agora, a *Servlet* será conhecida em nossa aplicação como “/exemplo”. Dessa forma, basta colocar esse nome nos links e formulários para submeter as informações, conforme mostrado no código-fonte “Propriedade action com o valor ajustado para o mapeamento da Servlet”.

<form action="exemplo" method="post"> <!—Código..--> </form> Código-fonte 16 – Propriedade action com o valor ajustado para o mapeamento da Servlet

Fonte: Elaborado pelo autor (2016)

Já no código-fonte “Exemplo de formulário HTML para recuperação de parâmetros”, é apresentado o código completo do formulário HTML com o valor da action ajustado*.* Esse é o momento de implementar a *Servlet* que receberá a requisição deste formulário.

<form action="exemplo" method="post"> <fieldset> <legend>Validação</legend> <label>Login</label> <input type="text" name="login"> <hr /> <label>Senha</label> <input type="text" name="senha"> </fieldset> <input type="submit" value="Enviar"> </form> Código-fonte 17 – Exemplo de formulário HTML para recuperação de parâmetros

Fonte: Elaborado pelo autor (2016)

A Servlet controla o fluxo das informações em nossa aplicação web. Podemos ver claramente no código-fonte “Exemplo de Servlet para recuperação de parâmetros”, os parâmetros que foram passados por meio do request via método POST; basta verificar o que os métodos request.getParameter("login") e request.getParameter("senha") estão recebendo. Atente mais uma vez para o código HTML e perceba o nome dos campos do formulário, eles estão representados aqui

Servlets

como parâmetros dos métodos, já com suas informações para serem coletadas, armazenadas e processadas.

protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException { String login = request.getParameter("login"); String senha = request.getParameter("senha");

if(login.equals("userx") && senha.equals("xxxxx")){ response.sendRedirect("sucesso.html"); }else{ response.sendRedirect("acesso_negado.html"); }

} Código-fonte 18 – Exemplo de Servlet para recuperação de parâmetros

Fonte: Elaborado pelo autor (2016)

Neste exemplo, estamos ainda realizando uma pequena validação para verificar se a senha e o nome do usuário estão corretos. Para devolver uma resposta para o usuário, vamos redirecioná-lo para páginas HTML estáticas, ou seja, páginas que já existem e não foram geradas naquele momento. Logo mais, vamos trabalhar com páginas web dinâmicas. A figura “Página de resposta de sucesso” mostra uma página HTML estática que existe em nosso sistema e para onde o cliente foi direcionado após ter sido validado com sucesso.

Figura 8 – Página de resposta de sucesso

Fonte: Elaborado pelo autor (2016)

Servlets

Caso não passe na validação, o cliente será direcionado para a página de acesso negado (figura “Página de resposta de erro”), que também já existe em nosso sistema.

Figura 9 – Página de resposta de erro

Fonte: Elaborado pelo autor (2016)

O que vimos foi o processo de ***request*** e ***response***, em que o cliente gera uma requisição para a Servlet e esta recebe a requisição originada em um dos métodos do HTTP (**GET** ou **POST**). Existem dois métodos – **doGet** e **doPost** – responsáveis por receber os parâmetros que vêm no ***request*** para a *Servlet* e geram o ***response*** para o cliente, que sempre será HTML. A figura “Visão geral do processamento da request pela Servlet” mostra o *request* que foi gerado pelo formulário e enviado para a *Servlet*, e depois, exibe a resposta para o usuário, redirecionando-o para uma página HTML.

Servlets

Figura 10 – Visão geral do processamento da request pela Servlet

Fonte: Elaborado pelo autor (2016), adaptado por FIAP (2017)

### 1.9 Servlet request

Acabamos de ver a passagem de parâmetros (valores) de páginas HTML para a *Servlet* e a geração de um *response* para o cliente com páginas HTML estáticas, que já estavam preparadas para esse fim. Mas, e se você precisar passar uma informação dinamicamente? Por exemplo, em uma página, você tem uma calculadora simples para a realização de operações matemáticas e quer saber o resultado. A resposta para o cliente não poderia ser previamente criada, porque os resultados são infinitos, então, para esse problema, vamos utilizar a *Servlet* como um *requester* ou cliente. A Servlet é capaz de enviar *requests* para outras páginas, passando um determinado valor como o resultado de uma operação matemática. Vamos então demonstrar isso com uma calculadora simples em HTML, observe o código-fonte “Exemplo de formulário HTML (calculadora) para a passagem de parâmetros”.

Servlets

<form action="exemplo" method="post"> <fieldset> <legend>CALCULAR</legend> <label>Valor -1</label> <input type="text" name="valor1"> <hr /> <label>Operação</label> <select name="operacao"> <option value="soma">+</option> <option value="subtracao">-</option> <option value="multiplicacao">*</option> <option value="divisao">/</option> </select> <hr /> <label>Valor -2</label> <input type="text" name="valor2"> </fieldset> <input type="submit" value="Enviar"> </form> Código-fonte 19 – Exemplo de formulário HTML (calculadora) para a passagem de parâmetros

Fonte: Elaborado pelo autor (2016)

A figura “Resultado da execução do código do formulário HTML” exibe o resultado do código HTML.

Figura 11 – Resultado da execução do código do formulário HTML

Fonte: Elaborado pelo autor (2016)

O processo de passagem de parâmetros é o mesmo, nada muda, porém, adicionaremos agora algumas informações na *Servlet*.

Servlets

Vamos dar uma olhada na *Servlet* com esse novo processo, por meio do código-fonte “Exemplo do método doPost da *Servlet* recebendo os parâmetros do formulário”.

public void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

int result = 0;

if(request.getParameter("operacao").equals("soma")){

result = Integer.parseInt(request.getParameter("valor1")) + Integer.parseInt(request.getParameter("valor2"));

}else if(request.getParameter("operacao").equals("subtracao")){

result = Integer.parseInt(request.getParameter("valor1")) - Integer.parseInt(request.getParameter("valor2"));

}else if(request.getParameter("operacao").equals("multiplicacao")){

result = Integer.parseInt(request.getParameter("valor1")) * Integer.parseInt(request.getParameter("valor2"));

}else if(request.getParameter("operacao").equals("divisao")){

result = Integer.parseInt(request.getParameter("valor1")) / Integer.parseInt(request.getParameter("valor2")); }

request.setAttribute("resultado", result);

request.getRequestDispatcher("resposta.jsp").forward(req uest, response); } Código-fonte 20 – Exemplo do método doPost da *Servlet* recebendo os parâmetros do formulário

Fonte: Elaborado pelo autor (2016)

Servlets

Neste exemplo a *Servlet* recebe os parâmetros que são os dois números e a operação matemática que será realizada. O primeiro a ser avaliado é o parâmetro operação, para determinar qual operação será executada com os demais valores passados. Por fim, foi criado um atributo no *request*. O atributo é criado no estilo chave e valor, **request.setAttribute("resultado", result)**, “resultado” é a chave e o *result* o valor. Esse valor foi adicionado no *request* que será encaminhado para a página **resposta.jsp** por meio do seguinte método: request.getRequestDispatcher("resposta.jsp").forward(request, response).

O ***forward*** é um método encapsulado que leva as informações para a página de destino, no caso, a página **resposta.jsp**. Agora falta recuperar as informações na página de destino. Como vamos realizar esse processo?

Simples, antes de tudo, precisamos informar que somente páginas JSP (Java Server Pages) têm a capacidade de recuperar os dados enviados pela *Servlet*. Os arquivos HTML não possuem tal característica. Por ora, saiba que as páginas JSP trabalham em conjunto com as *Servlets*. Logo, teremos um capítulo totalmente dedicado a esse assunto. Além de termos que recuperar as informações em uma página JSP, precisamos utilizar uma linguagem nativa desse tipo de página, chamada Expression Language (EL, cujo símbolo de utilização é: **${ }**. Agora que já sabemos o que utilizar, vamos ao código-fonte “Exemplo da página **Resposta.jsp com a EL”.**

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <title>Resposta</title> </head> <body>

Servlets

<h1>Resultado da Operação</h1> <p> ${ resultado } </p>

</body> </html> Código-fonte 21 – Exemplo da página resposta.jsp com a EL

Fonte: Elaborado pelo autor (2016)

Este código-fonte ilustra a página resposta JSP com a EL recuperando o valor do atributo resultado, que foi criado na *Servlet* e enviado no *request*. Agora, o resultado deste processo é apresentado nas figuras “Exemplo do formulário HTML (calculadora) enviando as informações” e “Página resposta.jsp após ter recebido o atributo enviado pela *Servlet”*.

Figura 12 – Exemplo do formulário HTML (calculadora) enviando as informações

Fonte: Elaborado pelo autor (2016)

Figura 13 – Página resposta.jsp após ter recebido o atributo enviado pela *Servlet*

Fonte: Elaborado pelo autor (2016)

A visão geral do processo pode ser visualizada na Figura “Visão geral do fluxo de processamento da request”:

Servlets

Figura 14 – Visão geral do fluxo de processamento da request

Fonte: Elaborado pelo autor (2016), adaptado por FIAP (2017)

A página ***calculo.html*** envia uma requisição assim que o usuário clica no botão calcular do formulário. Após o envio do *request*, a *Servlet* recebe as informações e realiza o cálculo necessário. Por fim, adiciona na requisição o valor da resposta do cálculo e encaminha para a página JSP. A página JSP é processada, recupera a informação adicionada pela *Servlet* (atributo) e gera o HTML final, que é enviado no *response* para o usuário. Lembre-se de que aquele HTML gerado como *response* é HTML puro, que o usuário vê ao final de todo o processo, pois ele sempre vai ter um *response*, então considere a figura “Página resposta.jsp após ter recebido o atributo enviado pela *Servlet”* como o equivalente daquele HTML.

### 1.10 Request por meio de links

Até o momento, trabalhamos com formulários para enviar as requisições, porém, podemos realizar os *requests* por meio de links, pois, quando digitamos um endereço no browser, estamos realizando uma requisição, o endereço que aponta para uma página envia uma requisição para o servidor, pedindo que retorne o

Servlets

conteúdo da página no nosso navegador. Um link nada mais é do que um endereço que será utilizado para realizar uma requisição no servidor. Desse modo, podemos apontar o link para uma página ou para a Servlet. Como? Veja o código-fonte “Exemplo de link apontando para Servlet*”*.

<!DOCTYPE html> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <title>Resposta</title> </head> <body>

### <p> <a href="exemplo">LINK PARA A SERVLET</a></p>

<body> </html> Código-fonte 22 – Exemplo de link apontando para Servlet

Fonte: Elaborado pelo autor (2016)

Fácil, não é? Podemos ainda, indagar: como enviar parâmetros para as *Servlets*, do mesmo modo que fizemos com os formulários? Nos links, podemos passar valores para as *Servlets,* utilizando o próprio endereço (URL), assim como uma requisição com um formulário configurado com o método GET. Vamos dar uma olhada no código-fonte “Exemplo de link apontando para Servlet e passando um parâmetro”.

<p> <a href="exemplo?parametro=valor">LINK PARA A SERVLET</a></p> Código-fonte 23 – Exemplo de link apontando para Servlet e passando um parâmetro

Fonte: Elaborado pelo autor (2016)

Basta colocar um sinal de interrogação (?) depois do nome da *Servlet* para podermos adicionar os parâmetros. Um parâmetro é formado pelo nome seguido do sinal de igual e seu valor, conforme o exemplo: **servlet?parametro=valor.**

Mas, e se precisar passar mais de um parâmetro, como fazer? Simples, basta colocar um E comercial (&) depois do valor do último parâmetro para começar um novo: **exemplo?parametro1=valor&parametro2=valor**

Servlets

Nunca se esqueça do sinal de interrogação (?) para separar os parâmetros da *Servlet* e o E comercial (&) para separar os parâmetros.

ATENÇÃO: Os links, por padrão, são submetidos por meio do protocolo HTTP, pelo método GET, então você sempre deve recepcionar os links no método doGet da *Servlet*.

Vamos a mais um exemplo com o código-fonte “Exemplo de link apontando para S*ervlet* e passando um parâmetro”

<p> <a href="exemplo?nome=teste">LINK PARA A SERVLET</a></p> Código-fonte 24 – Exemplo de link apontando para Servlet e passando um parâmetro

Fonte: Elaborado pelo autor (2016)

Neste exemplo, criamos um link em uma página HTML para enviar um parâmetro para a *Servlet*. Já na figura “Resultado da execução do código do formulário HTML”, apresentamos o resultado do código HTML exibido no browser.

Figura 15 – Resultado da execução do código do formulário HTML

Fonte: Elaborado pelo autor (2022)

Servlets

Passamos a utilizar o método **doGet** em vez do **doPost***.t*. Desse modo, podemos observar no código-fonte “Exemplo: código na Servlet recebendo/repassando o parâmetro enviado por link” que estamos recebendo o parâmetro “**nome**” na *Servlet* e adicionado um atributo “**conteudoLink**” no *request* para que a página JSP possa exibi-lo. Por fim, é feito o redirecionamento do *request* para a página JSP, assim a página recupera o atributo enviado e gera o HTML final, que será exibido para o usuário.

protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException { //Parâmetro enviado através do request por um link String parametro = request.getParameter("nome");

//Criando um atributo no request para encaminhar para a página de resposta request.setAttribute("conteudoLink", parametro);

//Realizando o redirecionamento para a página resposta.jsp e // encaminhando as informações no request junto com o response.

request.getRequestDispatcher("resposta.jsp").forward(request, response);

} Código-fonte 25 – Exemplo: código na *Servlet* recebendo/repassando o parâmetro enviado por link

Fonte: Elaborado pelo autor (2016)

Podemos observar, no exemplo do Código-fonte “Código da página resposta.jsp recuperando atributo por EL passada pela Servlet”, a página JSP recuperando a informação enviada*.* Este conteúdo é colocado em um parágrafo na página HTML.

Servlets

<%@ page language="java" contentType="text/html; charset=ISO- 8859-1" pageEncoding="ISO-8859-1"%> <!DOCTYPE html> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1"> <title>Resposta</title> </head> <body>

<h1>Conteúdo do Link</h1> <p> ${ conteudoLink }

</body> </html> Código-fonte 26 – Código da página resposta.jsp recuperando atributo por EL passada pela *Servlet*

Fonte: Elaborado pelo autor (2016)

E, por fim, mostramos, na Figura “Página resposta.jsp apresentando o resultado em HTML ao cliente”, o HTML final que será exibido para o usuário.

Figura 16 – Página resposta.jsp apresentando o resultado em HTML ao cliente

Fonte: Elaborado pelo autor (2022)

Para ilustrar o processo realizado, vamos analisar a figura “Diagrama ilustrando o *request* gerado por meio de um link”.

Servlets

Figura 17 – Diagrama ilustrando o *request* gerado por meio de um link

Fonte: Elaborado pelo autor (2016), adaptado por FIAP (2017)

Nessa figura notamos que praticamente não existem diferenças entre *requests* gerados por links e formulários, pois eles são processados da mesma maneira, a única diferença é o método HTTP que será utilizado. Os links são sempre no método **doGet** e o formulário pode ser qualquer um dos dois (doGet ou doPost), isso vai depender da configuração do formulário no atributo ***method***. Esse recurso é muito útil. Desde que você utilize a lógica certa, as possibilidades são infinitas. Agora que já visualizamos esse novo mundo das aplicações Java Web e alguns de seus componentes, você deve estar pensando onde aplicar tudo isso. Sabemos agora que a *Servlet* é um mediador e se você entender esta tecnologia, as demais que dependem dela vão com certeza ficar mais fáceis.

### 1.11 Prática!

### Vamos praticar!

Primeiramente, vamos configurar o servidor de aplicação-Apache Tomcat. Caso não tenha o recurso, acesse: <[https://tomcat.apache.org/download](https://tomcat.apache.org/download)>. Escolha a versão 9 (*binary distributions core*) e faça o download. Sugestão: descompacte e salve o arquivo na *workspace* do Eclipse; anote este endereço, pois vamos precisar para configurar o Tomcat.

Servlets

No Eclipse, pressione Ctrl+3 e digite servers para habilitar a aba de gerenciamento do servidor de aplicação. (figura “Aba Servers”).

Figura 18 – Aba Servers

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

Clique no link para adicionar um novo servidor e escolha a versão 9, conforme mostrado na figura “Configurando o servidor – Parte 1”.

Servlets

Figura 19 – Configurando o servidor – Parte 1

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

Clique em *Add* para adicionar o Tomcat, indicando o caminho onde você salvou o arquivo.

Na figura “Configurando o servidor – Parte 2”, clique no botão *browse* e navegue até o diretório*.*

Servlets

Figura 20 – Configurando o servidor – Parte 2

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

Clique em Finish e verifique se o Tomcat foi adicionado na aba Servers, conforme mostrado na figura “Tomcat na aba Servers”.

Figura 21 – Tomcat na aba Servers

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

Após instalar o servidor de aplicação, vamos criar um projeto no Eclipse. O projeto será do tipo “Dynamic Web Project”. Comece escolhendo a opção File > New > Dynamic Web Project, conforme a Figura “Criando um projeto web no Eclipse – Parte 1”.

Servlets

Figura 22 – Criando um projeto web no Eclipse – Parte 1

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

Nomeie o projeto por Servlets e na aba Target Runtime selecione o Apache Tomcat que você instalou, conforme mostrado na figura “Criando um projeto web no Eclipse – Parte 2”.

Servlets

Figura 23 – Criando um projeto web no Eclipse – Parte 2

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

Clique em Next duas vezes até chegar na aba Web Module, onde você deve criar o diretório WebContent, conforme mostrado na figura “Configurando o Content directory”.

Servlets

Figura 24 – Configurando o Content directory

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

Clique em Finish para finalizar o processo. Após a instalação do Tomcat e criação da aplicação web, basta vincular o projeto Servlets ao servidor. Clique com o botão direito do mouse no Tomcat na aba servers e depois em *Add and Remove* (figura “Adicionando o projeto ao Tomcat -1”).

Servlets

Figura 25 – Adicionando o projeto ao Tomcat - 1

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

Basta selecionar o projeto e adicionar, conforme pode ser visualizado na Figura “Adicionando o projeto ao Tomcat – 2”.

Servlets

Figura 26 – Adicionando o projeto ao Tomcat - 2

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

Nota: apenas projetos web são visíveis na aba Add and Remove. Agora que

você já tem o Tomcat instalado, basta adicionar seus projetos web ao servidor sempre que necessário. É possível gerenciar mais de um projeto simultaneamente.

Depois de finalizar o processo, observe a estrutura de diretórios que foram criados (figura "Estrutura do projeto web”). Os dois diretórios principais que você precisa identificar são o src/main/java, em que ficam os arquivos Java e o WebContent, nos quais ficam os arquivos web, como páginas, CSS, JavaScript, imagens, fontes etc.

Nota: ao instalar o Tomcat no Eclipse é criado um diretório de nome Servers

com arquivos de configuração do servidor; não apague este arquivo.

Servlets

Figura 27 – Estrutura do projeto web

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

Para o nosso exemplo, vamos criar uma página HTML e um formulário para enviar as informações para uma *Servlet*. Clique com o botão direito do mouse na pasta WebContent e escolha a opção New > HTML File (figura “Criando uma página HTML – Parte 1”).

Servlets

Figura 28 – Criando uma página HTML – Parte 1

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

Agora, dê um nome para a página e finalize o processo. Como sugestão, vamos utilizar o nome “index.html”.

Vamos implementar um formulário HTML para o cadastro de um produto, os campos serão: nome, quantidade e valor, conforme o código-fonte “Formulário de cadastro de produto”.

<!DOCTYPE html> <html> <head> <meta charset="UTF-8"> <title>FIAP -Servlets</title> </head> <body> <h1>Cadastro de Produto</h1> <form action="produto" method="post"> <div> <label for="id-nome">Nome</label> <input type="text" name="nome" id="id-nome">

Servlets

</div> <div> <label for="id-qtd">Quantidade</label> <input type="text" name="quantidade" id="id- qtd"> </div> <div> <label for="id-valor">Valor</label> <input type="text" name="valor" id="id-valor"> </div> <input type="submit" value="Salvar"> </form>

</body> </html> Código-fonte 27 – Formulário de cadastro de produto

Fonte: Elaborado pelo autor (2017)

Observe a configuração do formulário, a *action* é “produto” e o método do HTTP é POST. Só para relembrar, a *action* define a URL para a qual serão enviados os valores do formulário. O método POST envia os parâmetros (valores) do formulário no corpo da requisição, já o método GET envia os valores pela própria URL. Outros pontos importantes são os nomes dos parâmetros. O atributo *name* dos campos define o nome do parâmetro que será enviado para o servidor, esse nome será utilizado na *Servlet* para recuperar as informações inseridas pelo usuário. Agora, vamos criar a *Servlet* para receber as informações do formulário. Clique com o botão direto do mouse na pasta src e escolha a opção New > Servlet (figura “Criando uma classe Servlet – Parte 1”).

Servlets

Figura 29 – Criando uma classe Servlet – Parte 1

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

Como uma *Servlet* é uma classe Java, defina um pacote (Java package) e um nome (Class name). Como sugestão, utilizamos o pacote **br.com.fiap.controller** e o nome de classe **ProdutoServlet** (figura “Criando uma classe Servlet – Parte 2”). Posteriormente, falaremos mais sobre o controller. Por enquanto, vamos utilizar os nomes corretos para ficar mais fácil de entender no futuro. Por padrão, é interessante colocar o nome da classe *Servlet* terminando com *Servlet* (ProdutoServlet) ou *Controller* (ProdutoController). Dessa forma, só de ler o nome da classe já entenderemos a responsabilidade dela no sistema.

Servlets

Figura 30 – Criando uma classe Servlet – Parte 2

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

Vamos ajustar o código da *Servlet* para recuperar as informações do formulário. O primeiro passo é configurar a *Servlet* para atender a *action* (URL) que está configurada no formulário. Dessa forma, o valor do @WebServlet (“/produto”) deve ser igual ao do *action* (“produto”) do formulário. Outro detalhe importante é o método configurado no formulário (POST). Assim, precisamos utilizar o método **doPost** da *Servlet* para recuperar os dados.

Depois de “amarrar” o formulário com a *Servlet*, chegou a hora de recuperar os valores enviados. Para isso, utilizamos o método getParameter(“parametro”), da request. Lembrando que o valor “parâmetro” deve ser igual ao nome do campo do formulário. Os valores sempre são retornados com o tipo *String*, daí a necessidade de realizar as conversões de dados (*integer* e *double*). Imprimimos os valores recuperados no console do eclipse para testar. Por fim, queremos exibir uma página de resposta para o usuário. Nesse momento, não vamos utilizar a *Servlet* para isso, e sim redirecionar para outra página e enviar os dados para que ela possa exibir as informações. Para enviar dados para a página, adicionamos atributos no *request* por meio do método setAttribute (“nome”,” valor”). O “nome” será utilizado pela página para recuperar o valor. Finalmente, redirecionamos a requisição para a página

Servlets

“sucesso.jsp”. Toda essa implementação pode ser vista no código-fonte “Implementação do ProdutoServlet”.

package br.com.fiap.controller;

import java.io.IOException; import javax.servlet.ServletException; import javax.servlet.annotation.WebServlet; import javax.servlet.http.HttpServlet; import javax.servlet.http.HttpServletRequest; import javax.servlet.http.HttpServletResponse;

import org.apache.catalina.connector.Request;

@WebServlet("/produto") public class ProdutoServlet extends HttpServlet {

private static final long serialVersionUID = 1L;

protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException { //Recuperar os parâmetros do formulário HTML String nome = request.getParameter("nome"); int qtd = Integer.parseInt(request.getParameter("quantidade")); double valor = Double.parseDouble(request.getParameter("valor"));

//Exibe os valores no console do eclipse System.out.println(nome + " " + qtd + " " + valor);

//Adiciona atributos no request para exibir na página request.setAttribute("nomeProduto", nome); request.setAttribute("quantidade", qtd); request.setAttribute("valorProduto", valor);

request.getRequestDispatcher("sucesso.jsp").forward(requ est, response); }

} Código-fonte 28 – Implementação do ProdutoServlet

Fonte: Elaborado pelo autor (2017)

Servlets

Agora, precisamos criar a página “sucesso.jsp”. Para isso, clique com o botão direito na pasta WebContent e escolha New > JSP File (figura “Criando uma página JSP– Parte 1”). Vamos precisar de uma página JSP para recuperar as informações enviadas pela Servlet.

Figura 31 – Criando uma página JSP– Parte 1

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

O próximo passo para criar o JSP é dar um nome a ele (figura “Criando uma página JSP– Parte 2”). Depois, é só finalizar.

Servlets

Figura 32 – Criando uma página JSP– Parte 2

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

A implementação do JSP pode ser vista no código-fonte “Página que exibe as informações enviadas pelo formulário”. Utilizamos os nomes dos atributos que foram inseridos na *Servlet* para exibir na página. Os nomes dos atributos devem estar dentro das chaves ${ }. Posteriormente, falaremos sobre o comando chamado *Expression Language*.

<%@ page language="java" contentType="text/html; charset=UTF- 8" pageEncoding="UTF-8"%> <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "[http://www.w3.org/TR/html4/loose.dtd"](http://www.w3.org/TR/html4/loose.dtd")> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=UTF-8"> <title>Sucesso!</title> </head> <body>

<p>O Produto foi cadastrado com sucesso! </p> <p>${nomeProduto }, ${quantidade }, ${valorProduto }</p>

</body> </html> Código-fonte 29 – Página que exibe as informações enviadas pelo formulário

Fonte: Elaborado pelo autor (2017)

Servlets

Chegou o momento de executar o projeto. Clique com o botão direito do mouse na página index.html e escolha Run As > Run on Server (figura “Executando a aplicação no Tomcat (servidor) – Parte 1”).

Figura 33 – Executando a aplicação no Tomcat (servidor) – Parte 1

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

O próximo passo é escolher o servidor para rodar a aplicação, utilizaremos o *Tomcat* (figura “Executando a aplicação no Tomcat (servidor) – Parte 2”).

Servlets

Figura 34 – Executando a aplicação no Tomcat (servidor) – Parte 2

Fonte: Elaborado pelo autor. IDE Eclipse (2022)

Após escolher o servidor, basta finalizar para o *Tomcat* ser inicializado. O resultado da execução pode ser visto na figura “Resultado da execução da página index.html no navegador”.

Figura 35 – Resultado da execução da página index.html no navegador

Fonte: Elaborado pelo autor (2022)

Vamos realizar o teste, preencha com as informações. Lembre-se de que utilizamos o ponto (.) para separar as casas decimais (figura “Preenchimento do formulário”).

Servlets

Figura 36 – Preenchimento do formulário

Fonte: Elaborado pelo autor (2022)

Depois de enviar as informações, clicando no botão **Salvar,** os dados serão exibidos no console do eclipse e na página. Observe a URL do browser, ela foi alterada para o valor da *action* do formulário (figura “Resultado do envio dos dados do formulário”).

Figura 37 – Resultado do envio dos dados do formulário

Fonte: Elaborado pelo autor (2022)

Vamos fazer outro exemplo, agora com links enviando valores para as *Servlets*. Para isso, vamos adicionar um link na página index.html, conforme o código-fonte “Link para chamar uma Servlet”

<a href="produto?codigo=1">Buscar</a> Código-fonte 30 – Link para chamar uma Servlet

Fonte: Elaborado pelo autor (2017)

Esse link pode ser adicionado em qualquer lugar na página. Em nosso exemplo, colocaremos logo depois do formulário (figura “Exibição do link que foi adicionado à

Servlets

página”). Esse link tem o destino para “produto” e envia um parâmetro código com valor 1.

Figura 38 – Exibição do link que foi adicionado à página

Fonte: Elaborado pelo autor (2022)

Para onde será que o link está apontando? Para a *Servlet*. Lembra da configuração do @WebServlet? Não são os mesmos valores? Inclusive é o mesmo valor da *action* do formulário. Mas se o link e o formulário “chamam” a mesma *Servlet*, como vamos diferenciá-los? A resposta é: por meio do método do HTTP. Lembre-se: os links realizam requisições GET, já os formulários podem realizar os dois tipos (GET e POST), assim configuramos o formulário para enviar requisição POST. Dessa forma, quando o link for acionado, o método **doGet** da *Servlet* será chamado. Já quando o formulário for enviado, o método **doPost é** que será acionado.

Vamos implementar o método **doGet** da *Servlet* (código-fonte “Método doGet da Serlvet”).

package br.com.fiap.controller;

import java.io.IOException; import javax.servlet.ServletException; import javax.servlet.annotation.WebServlet; import javax.servlet.http.HttpServlet; import javax.servlet.http.HttpServletRequest; import javax.servlet.http.HttpServletResponse;

Servlets

import org.apache.catalina.connector.Request;

@WebServlet("/produto") public class ProdutoServlet extends HttpServlet {

private static final long serialVersionUID = 1L;

@Override protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException { int codigo = Integer.parseInt(request.getParameter("codigo"));

System.out.println("Código: " + codigo);

request.setAttribute("cod", codigo); request.setAttribute("nome", "Caneta Vermelha"); request.getRequestDispatcher("busca- produto.jsp").forward(request, response); }

protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException { //Recuperar os parâmetros do formulário HTML String nome = request.getParameter("nome"); int qtd = Integer.parseInt(request.getParameter("quantidade")); double valor = Double.parseDouble(request.getParameter("valor"));

//Exibe os valores no console do eclipse System.out.println(nome + " " + qtd + " " + valor);

//Adiciona atributos no request para exibir na página request.setAttribute("nomeProduto", nome); request.setAttribute("quantidade", qtd); request.setAttribute("valorProduto", valor);

request.getRequestDispatcher("sucesso.jsp").forward(requ est, response); }

} Código-fonte 31 – Método doGet da Serlvet

Fonte: Elaborado pelo autor (2017)

Servlets

Este método recupera o parâmetro enviado pelo link (código). Colocamos dois atributos na *request* (código e nome) e encaminhamos a requisição para a página busca-produto.jsp. Finalmente vamos implementar o JSP para exibir as informações que foram enviadas pela *Servlet*. Nela, exibimos o código e o nome do produto; crie o arquivo busca-produto.jsp e implemente conforme o código-fonte “Formulário de cadastro de produto”.

<%@ page language="java" contentType="text/html; charset=UTF- 8" pageEncoding="UTF-8"%> <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "[http://www.w3.org/TR/html4/loose.dtd"](http://www.w3.org/TR/html4/loose.dtd")> <html> <head> <meta http-equiv="Content-Type" content="text/html; charset=UTF-8"> <title>Detalhes Produto</title> </head> <body>

<h1>Detalhes do Produto -${nome } (Código ${cod })</h1>

</body> </html> Código-fonte 32 – Formulário de cadastro de produto

Fonte: Elaborado pelo autor (2017)

Vamos testar. Clique no link e veja o resultado (Figura “Resultado da ação de clicar no link”). Normalmente não é preciso reiniciar o servidor, mas caso precise, pare e execute novamente o *Tomcat*. Eis o resultado:

Figura 39 – Resultado da ação de clicar no link

Fonte: Elaborado pelo autor (2022)

Servlets

Estudamos neste capítulo que a Servlet funciona como um controlador, ou seja, recebe requisições, processa dados e encaminha para respostas aos usuários. A Servlet pode utilizar ou fazer requisições a outras classes também. Comumente, em projetos com conexão a banco de dados, por exemplo, a Servlet interage com camadas de acesso a dados.

Servlets

### REFERÊNCIAS

DE JESUS, A. Carlos. **Servlets** (Apostila-Notas de Aula). São Paulo, 2014. SINGH, Chaitanya. **ServletRequest Interface with example**. 2013. Disponível em: <[http://beginnersbook.com/2013/05/servlet-request-interface/](http://beginnersbook.com/2013/05/servlet-request-interface/)>. Acesso em: 24 jun.

2025. SINGH, Chaitanya. **ServletResponse Interface**. 2013. Disponível em: <[http://beginnersbook.com/2013/05/servlet-response/](http://beginnersbook.com/2013/05/servlet-response/)>. Acesso em: 24 jun. 2025.