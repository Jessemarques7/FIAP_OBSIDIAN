### Estudo das Datas

## AGORA SIM, UM FULL STACK

# ESTUDO DAS DATAS

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Ilustração de integração de um App com uma API de cotação de

criptoativos................................................................................................................ 5

Figura 2 – Analisando as requisições e respostas HTTP pelo navegador................ 16

Figura 3 – Site para utilização ou download do Postman......................................... 18

Figura 4 – Site para realizar o download do Insomnia.............................................. 19

Figura 5 – Primeira requisição utilizando o Insomnia................................................ 20

Figura 6 – Wizard para criar o projeto Maven com Jersey e Grizzly......................... 24

Figura 7 – Wizard para criar o projeto Maven com Jersey e Grizzly......................... 25

Figura 8 – Dependências adicionadas pelo Maven.................................................. 34

Figura 9 – Log no console indicando que a aplicação está executando................... 37

Figura 10 – Teste do Endpoint da nossa aplicação.................................................. 38

### LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Arquivo pom.xml............................................................................ 29
Código-fonte 2 – Definição básica do projeto........................................................... 30
Código-fonte 3 – Gerenciamento das versões das dependências............................ 31
Código-fonte 4 – Gerenciamento das dependências do projeto............................... 33
Código-fonte 5 – Dependências adicionadas pelo Maven........................................ 37
Código-fonte 6 – Classe que implementa o Endpoint testado.................................. 40

### SUMÁRIO

1 ESTUDO DAS DATAS........................................................................................... 5

1.1 Para Que Serve Uma API Restful?..................................................................... 6
1.2 O coração da web: Protocolo HTTP.................................................................... 6
1.3 Conversando com a Web: A arte dos verbos HTTP........................................... 7
1.3.1 GET: O espectador curioso.............................................................................. 7
1.3.2 POST: O construtor.......................................................................................... 8
1.3.3 PUT: O renovador............................................................................................ 8
1.3.4 DELETE: O demolidor...................................................................................... 8
1.4.1 URL, O Endereço do Destino........................................................................... 10
1.4.2 Método, O Tipo do Pedido............................................................................... 10
1.4.3 Headers, Os Detalhes Específicos................................................................... 10
1.4.5 Body, O Conteúdo da Mensagem.................................................................... 11
1.4.6 O Que Acontece Quando Você Faz Uma Requisição?................................... 11
1.5 Decifrando as respostas HTTP........................................................................... 12
1.5.1 Status Code: O Humor do Servidor.................................................................. 12
1.5.2 Headers: Detalhes Extras da Resposta........................................................... 14
1.5.3 Body: A Substância da Resposta..................................................................... 14
1.5.4 Como os Navegadores Usam as Respostas HTTP......................................... 15
1.6 Construção de API com Java.............................................................................. 21
REFERÊNCIAS......................................................................................................... 41

### 1 ESTUDO DAS DATAS

Imagine que queremos verificar as últimas cotações de criptomoedas ou obter informações sobre nosso Pokémon favorito. Talvez estejamos desenvolvendo um aplicativo que fornece previsões meteorológicas em tempo real ou que integra funcionalidades de redes sociais. Para todas essas situações, uma API RESTful é justamente o que precisamos!

Figura 1 – Ilustração de integração de um App com uma API de cotação de criptoativos

Fonte: Elaborado pelo autor (2024)

APIs RESTful (Representational State Transfer) são a espinha dorsal da interação entre sistemas na internet atualmente. São elas que permitem que diferentes softwares "conversem" entre si de forma rápida e eficiente. Sem as APIs, a integração entre as diversas ferramentas e serviços que usamos diariamente seria complicada, se não impossível.

### 1.1 Para Que Serve Uma API Restful?

Empresas de tecnologia de todos os tamanhos utilizam APIs RESTful para criar redes de dados interoperáveis que são acessíveis por uma variedade de dispositivos e clientes. Por exemplo, uma aplicação móvel que consulta um servidor para obter informações sobre o clima provavelmente utiliza uma API RESTful para fazer essas requisições. Outros usos incluem integrações entre diferentes serviços online, como redes sociais, serviços de pagamento e plataformas de dados. APIs RESTful são cruciais para a construção de serviços modernos na internet, facilitando a comunicação entre sistemas e permitindo a criação de soluções complexas e escaláveis. A sua adesão aos padrões da web e sua eficiência em lidar com as requisições de dados as tornam uma escolha popular para desenvolvedores e empresas globais. Vamos começar nossos estudos explorando os padrões web, essenciais para as APIs RESTful e que fazem parte do nosso cotidiano ao navegarmos na internet.

### 1.2 O coração da web: Protocolo HTTP

Quando navegamos na internet, acessamos links, assistimos a vídeos ou verificamos nosso feed de notícias, existe um herói invisível trabalhando nos bastidores para que tudo isso aconteça suavemente: o protocolo HTTP (HyperText Transfer Protocol). Imagine o HTTP como o entregador de pizza da internet, que constantemente transporta suas solicitações (pedidos de pizza) para o servidor (a pizzaria) e traz de volta os dados que você quer (uma deliciosa pizza quente). Mas no caso do HTTP, em vez de pizza, ele entrega dados!

HTTP é o protocolo fundamental usado na comunicação entre navegadores (clientes) e servidores na internet. Sempre que você entra em um site, seu navegador envia uma série de solicitações HTTP ao servidor onde o site está hospedado. O servidor, após receber essas solicitações, as processa e responde com os dados necessários, como páginas HTML, imagens ou vídeos. E tudo isso acontece em questão de milissegundos!

Vamos usar uma analogia simples: você está em um restaurante (o cliente) e pede um hambúrguer ao garçom (o servidor HTTP). Você específica como quer o hambúrguer, talvez com queijo extra e sem cebola, e o garçom anota seu pedido. Ele leva seu pedido à cozinha, onde é preparado conforme sua especificação, e depois retorna com seu hambúrguer pronto. No mundo da internet, o pedido é uma 'requisição HTTP', e o hambúrguer é a 'resposta HTTP'.

### 1.3 Conversando com a Web: A arte dos verbos HTTP

Assim como em uma conversa, na qual usamos verbos para expressar ações, o HTTP tem seus próprios "verbos" para indicar diferentes ações que os clientes desejam que o servidor execute. Vamos mergulhar no mundo dos verbos HTTP, explorar o que cada um faz e por que são tão importantes para a criação de aplicações web e APIs RESTful.

### 1.3.1 GET: O espectador curioso

O verbo HTTP GET é como um turista com uma câmera, sempre pronto para capturar informações sem interferir no cenário. Quando digitamos uma URL no navegador, método GET é utilizado para "olhar" a página sem modificar nada no servidor. É o método mais comum e, provavelmente, o primeiro que todo desenvolvedor aprende.

- Uso típico: Buscar dados, como páginas web ou resultados de pesquisa.
- Exemplo: Quando você acessa a lista de filmes em um serviço de streaming, seu aplicativo provavelmente faz uma requisição GET para obter e mostrar a lista.

### 1.3.2 POST: O construtor

O método POST é como um construtor que chega com tijolos e cimento para adicionar algo novo ao seu edifício. Usado para enviar dados ao servidor, o POST é crucial quando você preenche um formulário online, faz um cadastro em um site ou envia uma selfie para seu perfil social.

- Uso típico: Submeter dados a serem processados, como um formulário de contato.
- Exemplo: Criar um perfil em um site. O navegador envia suas informações através de um POST, e o servidor as usa para registrar um novo usuário.
### 1.3.3 PUT: O renovador

Imagine o verbo PUT como uma grande reforma em sua casa. Semelhante ao POST, mas usado principalmente para atualizar dados existentes. Se você precisa corrigir seu perfil ou atualizar um post no blog, PUT é o método a ser utilizado.

- Uso típico: Atualizar dados completos em um recurso específico.
- Exemplo: Alterar seu endereço de entrega em um aplicativo de compras. O PUT substitui o endereço antigo pelo novo que você forneceu.
### 1.3.4 DELETE: O demolidor

Como um personagem de um filme de ação, o verbo DELETE entra em cena para remover algo definitivamente. Quando você exclui um tweet embaraçoso ou cancela uma conta online, por trás dos panos, é o DELETE que está fazendo o trabalho pesado.

- Uso típico: Remover um recurso existente.

- Exemplo: Apagar um vídeo antigo do seu canal no YouTube. Uma vez que você confirma a exclusão, um comando DELETE é enviado para remover o vídeo do servidor.
### 1.3.5 PATCH: O restaurador de arte

Menos conhecido, mas igualmente importante, PATCH é usado para fazer alterações parciais em um recurso. É como se você decidisse retocar a pintura na parede sem precisar repintar tudo.

- Uso típico: Modificar partes específicas de um recurso.
- Exemplo: Atualizar seu status em uma rede social. O PATCH altera apenas a parte do seu perfil onde o status é armazenado, deixando o resto intacto. Dominar os verbos HTTP é como aprender a dançar com a web — cada
passo (ou método) tem seu propósito e momento certo. Quer esteja construindo um blog simples ou uma complexa aplicação de comércio eletrônico, saber quando e como usar cada verbo HTTP pode fazer a diferença entre uma aplicação que se move graciosamente e uma que tropeça nos seus próprios pés. Então, da próxima vez que você interagir com a web, pense em qual verbo HTTP você está "dançando" e como ele contribui para a harmonia do universo digital!

### 1.4 Mergulhando no mundo das requisições HTTP

Se você já se perguntou como é possível que um simples clique em um link ou o envio de um formulário na web traga exatamente o que você deseja, a resposta está na magia das requisições HTTP. Uma requisição HTTP é composta por várias partes, cada uma desempenhando um papel vital no diálogo entre seu navegador (cliente) e o servidor. Vamos desvendar os componentes que fazem de cada requisição HTTP uma obra-prima da comunicação na web.

### 1.4.1 URL, O Endereço do Destino

A URL (Uniform Resource Locator) funciona como o endereço de entrega para a sua requisição. Ela diz ao servidor exatamente onde entregar a resposta que você está pedindo, seja uma página da web, uma imagem ou um arquivo de vídeo. Exemplo: Quando você digita www.exemplo.com/pagina, está enviando uma requisição para o servidor do exemplo.com pedindo pela página.

### 1.4.2 Método, O Tipo do Pedido

Como discutimos anteriormente, o método (também conhecido como "verbo") define o tipo de operação que você deseja realizar. Os mais comuns são GET, POST, PUT, DELETE e PATCH. Exemplo: Um GET para www.exemplo.com/pagina simplesmente pede para ver a página, enquanto um POST para a mesma URL pode significar que você está enviando informações (como um formulário preenchido).

### 1.4.3 Headers, Os Detalhes Específicos

Os headers (cabeçalhos) da requisição carregam detalhes adicionais sobre o navegador do usuário, o tipo de conteúdo que pode ser aceito, credenciais de autenticação, e muito mais. Pense nos headers como as instruções especiais que você dá ao servidor — como pedir uma pizza sem cebola. Exemplo: Um header pode dizer ao servidor que tipo de respostas o cliente pode entender — por exemplo, apenas JSON ou também XML.

### 1.4.5 Body, O Conteúdo da Mensagem

Não todas, mas algumas requisições HTTP (como POST, PUT e PATCH) incluem um body, que é basicamente o conteúdo ou os dados da mensagem. Se você está enviando um formulário ou fazendo uma atualização, o body da sua requisição carrega esses dados. Exemplo: em uma requisição POST para criar uma conta, o body pode conter seu nome de usuário e senha.

### 1.4.6 O Que Acontece Quando Você Faz Uma Requisição?

Quando você clica em "enviar" ou "buscar", sua requisição HTTP viaja através da internet até o servidor correspondente. Podemos simplificar os passos desta forma:

1. **Montagem da Requisição:** Seu navegador prepara a requisição, completando a URL, o método, os headers e, se necessário, o body.
2. **Envio**: A requisição é enviada através da internet.
3. **Processamento pelo Servidor:** O servidor recebe a requisição, interpreta-a e toma a ação requerida.
4. **Resposta:** O servidor prepara uma resposta e a envia de volta ao navegador, completando o ciclo. Agora sabemos como é uma requisição enviada ao servidor, agora vamos
desvendar a resposta que podemos obter.

### 1.5 Decifrando as respostas HTTP

Assim como na vida e na comunicação via web, não apenas fazemos perguntas ou solicitações — também recebemos respostas. E no mundo do HTTP, entender essas respostas é importante para saber se tudo ocorreu como esperado, se algo deu errado, ou se há algo a mais que precisamos fazer. Quando enviamos uma requisição HTTP, como já vimos, ela viaja pelo ciberespaço até o servidor. Depois de processar sua solicitação, o servidor envia algo de volta — uma resposta HTTP. Essa resposta é estruturada de forma que seu navegador possa entender e usar os dados recebidos. Vamos explorar os componentes de uma resposta típica.

### 1.5.1 Status Code: O Humor do Servidor

O status code é um número de três dígitos que o servidor envia para informar o resultado da sua requisição. Pense nisso como o humor do servidor — está tudo bem, há um problema, ou talvez o servidor esteja confuso. Os status codes são agrupados em categorias:

- 200s: Sucesso! O servidor entendeu e atendeu sua requisição.
- 300s: Redirecionamento. O que você pediu está em outro lugar.
- 400s: Erro do cliente. Talvez você tenha digitado algo errado?
- 500s: Erro do servidor. Algo deu errado do lado deles. Você com certeza já se deparou com o famoso status 404. Esse é o drama do
"Não Encontrado". Basicamente, é a internet dizendo: "Desculpe, procurei em todo lugar, mas não achei o que você está pedindo."

Mas o 404 é só a ponta do iceberg! Temos uma variedade enorme desses códigos, e cada um conta uma história diferente. Vamos ver os status codes que são especialmente úteis na implementação de APIs RESTful. Esses códigos ajudam a comunicar o resultado de operações de API de uma maneira padronizada,

facilitando para desenvolvedores entenderem rapidamente se algo deu certo ou errado, e o que precisam fazer a seguir.

- **200 OK**- Este é o cara legal da história. Você pede algo e a internet responde: "Tudo certo, amigo! Aqui está." É o sinal de que sua solicitação foi bem-sucedida e tudo está funcionando como deveria.
- **201 Created**- Este é um dos favoritos quando você está lidando com APIs RESTful. O status 201 é usado para dizer "Ei, aquele recurso que você quis criar foi criado com sucesso!". É uma ótima notícia, especialmente após você enviar dados para criar algo novo, como um usuário ou um post em um blog.
- **204 No Content**- O 204 é bem minimalista. Ele é usado quando a ação foi executada com sucesso, mas não há nada para mostrar. Por exemplo, você pede para deletar um registro e a operação é bem-sucedida. O servidor então responde com um 204, indicando que "Tudo certo, mas não tenho nada mais para te mostrar aqui".
- **400 Bad Request**- Este é para quando algo dá errado do lado do cliente que está fazendo a solicitação. O status 400 é um jeito educado do servidor dizer, "Desculpa, mas não entendi o que você quer. Pode verificar e tentar de novo?" É um lembrete para verificar se todos os dados enviados estão corretos e completos.
- **401 Unauthorized**- Aqui é como se você tentasse entrar numa festa VIP sem estar na lista. O 401 aparece quando você precisa de uma permissão especial para acessar algo na API ou internet.
- **403 Forbidden**- Mais sério que o 401, o 403 é como um segurança te barrando na entrada, mesmo se você tentar argumentar. Este status é usado quando você está autenticado, ou seja, o servidor sabe quem você é, mesmo assim você não tem permissão para acessar o recurso desejado.
- **404 Not Found**- Já bem conhecido, também aparece frequentemente em APIs. Significa que o recurso que você tentou acessar não foi encontrado.

Pode ser um indicativo de que o endpoint está errado ou o recurso foi removido.

- **500 Internal Server Error**-O temido 500 é como se todo o sistema tivesse dado um grande soluço. É um código genérico que indica que algo deu muito errado no servidor, e é um problema que precisa ser investigado pelos desenvolvedores. Esses status codes formam uma parte essencial da comunicação em APIs
RESTful, ajudando tanto no desenvolvimento quanto no diagnóstico e correção de problemas. Ao usar esses códigos de forma consistente, os desenvolvedores podem garantir uma interação mais clara e eficiente entre diferentes sistemas e aplicativos.

### 1.5.2 Headers: Detalhes Extras da Resposta

Assim como na requisição, os headers da resposta carregam informações adicionais. Eles podem dizer ao seu navegador como cachear a informação, que tipo de arquivo foi enviado, e muito mais.

Exemplo: Um header de resposta pode indicar que o conteúdo retornado é um HTML, JSON ou um arquivo PDF.

### 1.5.3 Body: A Substância da Resposta

O body da resposta é onde o conteúdo real que você solicitou reside. Se for uma página web, o body conterá o HTML. Se for uma API que retorna dados, você provavelmente encontrará um JSON ou XML aqui.

Exemplo: Se você pediu os últimos resultados de um jogo, o body pode conter os detalhes dos pontos, jogadores e estatísticas em formato JSON.

### 1.5.4 Como os Navegadores Usam as Respostas HTTP

Quando seu navegador recebe uma resposta HTTP, ele faz várias coisas com essa informação:

1. Analisa o Status Code: Isso ajuda o navegador a decidir o que fazer a seguir. Se tudo estiver OK (200), ele processará os dados. Se houver um redirecionamento (300), ele seguirá para o novo local. Erros (400s ou 500s) podem mostrar mensagens ou páginas de erro.
2. Processa os Headers: O navegador usa os headers para entender como tratar o conteúdo, como armazenar em cache ou se há necessidade de segurança extra.
3. Exibe o Body: Finalmente, o navegador apresenta o conteúdo do body. Se for uma página web, ele renderiza o HTML e mostra para você. Se forem dados de uma API, eles podem ser processados por um aplicativo para mostrar a informação de forma útil. Vamos explorar na prática como funcionam as requisições e respostas HTTP,
incluindo os headers, o body, os status codes e os métodos usados. Para começar, abra seu navegador e visite um site, como o da faculdade (www.fiap.com.br). A maioria dos navegadores modernos possui ferramentas integradas que nos permitem fazer isso. Usaremos o Google Chrome como exemplo nesta exploração.

Uma vez que a página esteja carregada, abra as Ferramentas do Desenvolvedor — isso pode ser feito pressionando Ctrl+Shift+I no Windows ou Cmd+Option+I no Mac, clicando com o botão direito em qualquer parte da página e selecionando "Inspecionar", ou através do menu do navegador em Mais ferramentas ou Desenvolvedor Web.

Navegue até a aba "Network" (Rede). Se esta aba estiver vazia, recarregue a página para que o navegador comece a registrar o tráfego de rede. Ao recarregar, você verá uma lista de requisições feitas pela página. Clicando em qualquer uma dessas requisições, você pode explorar detalhes específicos como os Headers, que mostram os métodos HTTP usados, URLs, status codes e outros cabeçalhos que

descrevem a requisição e a resposta, e a aba "Response", onde o conteúdo real retornado pelo servidor pode ser visualizado.

Figura 2 – Analisando as requisições e respostas HTTP pelo navegador

Fonte: Elaborado pelo autor (2024)

No exemplo, podemos ver a aba "Rede" das Ferramentas do Desenvolvedor no navegador Google Chrome enquanto o site da FIAP é acessado. Esta interface detalha as requisições HTTP enviadas e as respostas recebidas. A URL solicitada [https://www.fiap.com.br/](https://www.fiap.com.br/) indica que a página principal da FIAP foi carregada usando o método HTTP GET, comum para recuperar dados, como páginas ou recursos. O código de status 200 OK confirma que a requisição foi bem-sucedida e o servidor respondeu como esperado. Além disso, os cabeçalhos da resposta incluem informações como a data e hora da resposta, o tipo de conteúdo text/html; charset=UTF-8, indicando que é uma página HTML com codificação UTF-8, e diretivas de cache-control. Outros detalhes como o endereço IP do servidor e políticas de segurança também são visíveis. As abas como "Cabeçalhos", "Visualização", "Resposta", e outras na parte inferior da ferramenta oferecem uma análise mais profunda sobre a natureza da requisição e da resposta.

Através do navegador, é possível enviar requisições do tipo GET para acessar informações. No entanto, para utilizar outros verbos HTTP, como POST, PUT, PATCH e DELETE, é necessário o uso de uma ferramenta adicional.

Para tal, ferramentas como Postman e Insomnia são essenciais, pois são desenvolvidas especialmente para facilitar a manipulação e o teste de diferentes tipos de requisições HTTP além do GET. Elas oferecem interfaces gráficas amigáveis que permitem aos desenvolvedores criarem, enviarem e visualizarem respostas para requisições utilizando qualquer um dos métodos HTTP. Por exemplo, o método POST é utilizado para enviar dados ao servidor, o PUT para atualizar dados existentes, o PATCH para realizar alterações parciais em dados e o DELETE para eliminar dados.

Adicionalmente, tanto o Postman quanto o Insomnia suportam a configuração de cabeçalhos personalizados, autenticação e gerenciamento de variáveis de ambiente. Essas funcionalidades as tornam ferramentas valiosas para testar e desenvolver APIs complexas em diferentes ambientes, seja de desenvolvimento ou produção.

Ambos, Postman e Insomnia, são classificados como clientes de interface de desenvolvimento de API, ou API Clients, que facilitam a construção, teste, documentação e monitoramento de APIs. Estas ferramentas são projetadas para auxiliar no desenvolvimento de APIs RESTful, simplificando o envio de requisições HTTP, visualização de respostas, automação de testes, organização de requisições em coleções e a colaboração entre equipes.

Para começar a usar o Postman, crie uma conta no site oficial (www.postman.com), você pode escolher entre usar diretamente no seu navegador através da versão web ou baixar a aplicação para Windows, Mac ou Linux para uso offline. Após o registro, acesse o dashboard do Postman, onde é possível começar a criar e gerenciar coleções de requisições. Se optar pela instalação da versão desktop, o processo é simples: baixe e execute o instalador, siga as instruções na tela e, após a instalação, faça login com sua conta para sincronizar suas configurações e coleções com a versão web.

Figura 3 – Site para utilização ou download do Postman

Fonte: Elaborado pelo autor (2024)

Disponível como uma aplicação de desktop, o Insomnia pode ser baixado e instalado em sistemas operacionais como Windows, Mac e Linux. Para começar, visite o site oficial do Insomnia ([https://insomnia.rest/download](https://insomnia.rest/download)) e faça o download da versão apropriada para seu sistema operacional. Após o download, siga o processo de instalação, que é direto e rápido. Uma vez instalado, o Insomnia permite que você crie requisições, configure métodos HTTP, adicione cabeçalhos, e gerencie corpos de requisição de maneira intuitiva e organizada. Além das funcionalidades básicas de requisição e resposta, o Insomnia se destaca por seu suporte nativo ao GraphQL, oferecendo um ambiente especializado para trabalhar com essa linguagem de consulta.

Assim como no Postman, você pode organizar suas requisições em Workspaces e utilizar Environments para gerenciar variáveis em diferentes ambientes de desenvolvimento. A interface do Insomnia é projetada para ser limpa e fácil de usar, favorecendo um fluxo de trabalho eficiente e menos carregado visualmente em comparação com outras ferramentas do mesmo tipo. A documentação do Insomnia é também bastante detalhada, fornecendo aos usuários

novos e experientes as informações necessárias para aproveitar ao máximo a ferramenta.

Figura 4 – Site para realizar o download do Insomnia

Fonte: Elaborado pelo autor (2024)

Escolha a ferramenta de sua preferência! Há várias opções disponíveis no mercado. Neste caso, vamos utilizar o Insomnia.

Após instalar o Insomnia, iniciar e realizar a primeira requisição é um processo simples e direto. Ao abrir o Insomnia pela primeira vez, você será recebido por uma interface limpa, onde poderá começar a configurar sua primeira requisição. Primeiro, crie um Workspace clicando em “Create” e escolha “Request” como tipo de documento a ser criado. Dê um nome ao seu Workspace e à sua primeira requisição para organização. No campo de URL, digite <[https://www.fiap.com.br](https://www.fiap.com.br)> para configurar o destino da sua requisição. Como você está apenas fazendo uma requisição simples para obter a página inicial da FIAP, configure o método para GET, que é o padrão para recuperar dados. Não é necessário adicionar cabeçalhos ou corpo de requisição para este tipo de operação. Após configurar esses detalhes, clique no botão “Send” no canto superior direito. O Insomnia executará a requisição

HTTP e exibirá a resposta do servidor na mesma janela. Você poderá ver o código de status da resposta, como 200 para sucesso, e o corpo da resposta, que, neste caso, seria o HTML da página inicial da FIAP. Esta operação básica mostra como o Insomnia pode ser usado para testar APIs e sites, fornecendo uma plataforma visual e eficiente para entender e validar as respostas do servidor.

Figura 5 – Primeira requisição utilizando o Insomnia

Fonte: Elaborado pelo autor (2024)

Explore a ferramenta, veja as opções para enviar uma requisição e outras informações da resposta, como o cabeçalho, código fonte etc.

Agora que já exploramos os conceitos básicos do protocolo HTTP, entendemos o que são APIs RESTful e familiarizamo-nos com ferramentas como Postman e Insomnia, é o momento perfeito para avançarmos na nossa jornada de aprendizado sobre APIs. O próximo passo é estudar como desenvolver uma API em Java utilizando JAX-RS, uma especificação de API para a criação de serviços web de acordo com o estilo RESTful.

### 1.6 Construção de API com Java

Para desenvolver uma API em Java, é essencial familiarizar-se com três componentes principais: JAX-RS, Jersey e Grizzly. **JAX-RS (Java API for RESTful Web Services)** é uma especificação da plataforma Java Enterprise Edition (Java EE) que fornece suporte para a criação de APIs RESTful, ou seja, serviços web que seguem o estilo arquitetural REST. O JAX- RS facilita o desenvolvimento desses serviços ao oferecer um conjunto de anotações Java para mapear classes Java para recursos web e métodos Java para ações HTTP. Essas anotações simplificam o desenvolvimento, pois permitem definir rotas, métodos HTTP (como GET, POST, PUT, DELETE), e tipos de conteúdo que serão consumidos e produzidos pela API (como XML e JSON) de forma declarativa e intuitiva. **Jersey** é uma implementação de referência da especificação JAX-RS. Funciona como uma biblioteca que estende as capacidades do JAX-RS, fornecendo uma estrutura que permite construir e implantar APIs RESTful de maneira eficaz e eficiente. Jersey facilita o manejo de solicitações e respostas, o tratamento de erros, e a interação com diferentes formatos de mídia. Além do Jersey, existem outras implementações de JAX-RS, como RESTEasy e Apache CXF, que também fornecem ferramentas e recursos para desenvolver APIs RESTful, cada uma com suas particularidades e vantagens, permitindo aos desenvolvedores escolherem a opção que melhor se adapta às necessidades de seus projetos. **O Grizzly** é um servidor web leve e de alto desempenho, projetado para a implementação de aplicações Java baseadas em redes. Desenvolvido pela Oracle, ele utiliza a tecnologia Java NIO (New I/O) para permitir operações de entrada/saída não bloqueantes, proporcionando maior eficiência no gerenciamento de conexões simultâneas. O Grizzly é conhecido por sua escalabilidade e capacidade de lidar com grandes volumes de tráfego, sendo frequentemente utilizado em servidores de aplicativos como o GlassFish. Além disso, ele oferece suporte a diversos protocolos, como HTTP, WebSocket e SSL, facilitando a criação de aplicativos web robustos e responsivos.

Como eles trabalham juntos? Quando desenvolvendo uma API RESTful usando JAX-RS com Jersey em Grizzly, o fluxo geralmente envolve:

- **Desenvolvimento**: Desenvolvemos a API usando as anotações, classes e interfaces definidas pelo JAX-RS e implementadas pelo Jersey.
- **Execução**: Quando o Grizzly recebe uma requisição HTTP destinada à sua API, ele a processa usando a implementação Jersey de JAX-RS, que, por sua vez, chama o método Java apropriado definido em sua aplicação. Outra ferramenta importante será o Maven, um recurso essencial para
desenvolvedores Java, que simplifica a construção e o gerenciamento de projetos de software. Imagine ter um assistente que cuida de todas as tarefas repetitivas e complexas do desenvolvimento, como gerenciar bibliotecas, compilar código, rodar testes e criar pacotes para distribuição. É exatamente isso que o Maven faz. Ele automatiza e padroniza o processo de construção de projetos, tornando a vida dos desenvolvedores muito mais fácil. No coração do Maven está o arquivo pom.xml (Project Object Model), que atua como um roteiro para o seu projeto. Neste arquivo, você especifica as dependências (bibliotecas e componentes externos que seu projeto precisa, como o Jersey ou driver do banco), as configurações de build e os plugins que você deseja usar. Por exemplo, se seu projeto precisa de uma biblioteca específica, basta adicioná-la ao pom.xml, e o Maven a baixa automaticamente do repositório central do Maven ou de outros repositórios que você especificar. Uma das grandes vantagens do Maven é sua capacidade de padronizar a estrutura dos projetos, independente da IDE que esteja utilizando. Isso significa que qualquer desenvolvedor que se junte ao seu projeto pode entender rapidamente onde encontrar o código-fonte, os testes e os recursos. A estrutura típica de um projeto Maven inclui diretórios claros para o código-fonte principal, testes e recursos, facilitando a navegação e a manutenção. Vamos criar o nosso projeto! Siga os passos:

1. Abra o IntelliJ IDEA.

2. Acesse File > New > Project, para criar um projeto.
3. No painel da esquerda, selecione "Maven Archetype" sob "Generators".
4. Configure o Projeto:
- Name: Dê um nome ao seu projeto. Por exemplo, fiap-api.
- Location: Escolha o local onde deseja salvar o projeto.
- JDK: Selecione a versão do JDK, é possível baixar automaticamente a versão escolhida.
- Catalog: Selecione “Maven Central” para usar o catálogo de archetypes do Maven.
- Archetype: escolha “org.glassfish.jersey.archetypes:jersey-quickstart- grizzly2”, para criar um projeto pré-configurado com o Jersey e grizzly.
- Version: versão do archetype.
5. Clique no botão create. Pronto!

Figura 6 – Wizard para criar o projeto Maven com Jersey e Grizzly

Fonte: Elaborado pelo autor (2024)
 Criar um projeto Maven escolhendo um archetype é uma maneira eficiente de
iniciar um novo projeto com uma estrutura pré-definida e um conjunto de configurações padrão. Um archetype no Maven funciona como um template que fornece a base para o seu projeto, incluindo a estrutura de diretórios, arquivos de configuração e dependências iniciais. Ao usar um archetype, você garante que seu projeto segue as melhores práticas desde o início e economiza tempo na configuração inicial. Criamos um projeto com o archetype "org.glassfish.jersey.archetypes:jersey- quickstart-grizzly2", garantindo que todas as dependências e configurações

necessárias estejam incluídas, deixando-nos prontos para começar a desenvolver a aplicação imediatamente. Vamos explorar o nosso projeto.

Figura 7 – Wizard para criar o projeto Maven com Jersey e Grizzly

Fonte: Elaborado pelo autor (2024)

### Dentro do diretório do projeto temos:

- src/main/java: Código-fonte principal, incluindo a classe principal Main.java que inicia o servidor Grizzly e as classes de recursos JAX-RS como MyResource.java.
- src/main/resources: Diretório para arquivos de recursos.
- src/test/java: Diretório para testes.
- pom.xml: Contém as dependências e configurações do Maven. O pom.xml (Project Object Model) é o arquivo de configuração central em um
projeto Maven. Ele define todas as configurações, dependências e parâmetros de construção do projeto, vamos decifrar o pom.xml gerado no projeto.

<project xmlns="[http://maven.apache.org/POM/4.0.0"](http://maven.apache.org/POM/4.0.0") xmlns:xsi="[http://www.w3.org/2001/XMLSchema-instance"](http://www.w3.org/2001/XMLSchema-instance")

xsi:schemaLocation="[http://maven.apache.org/POM/4.0.0](http://maven.apache.org/POM/4.0.0) [http://maven.apache.org/maven-v4_0_0.xsd"](http://maven.apache.org/maven-v4_0_0.xsd")>

<modelVersion>4.0.0</modelVersion>

<groupId>org.example</groupId> <artifactId>fiap-api</artifactId> <packaging>jar</packaging> <version>1.0-SNAPSHOT</version> <name>fiap-api</name>

<dependencyManagement> <dependencies> <dependency> <groupId>org.glassfish.jersey</groupId> <artifactId>jersey-bom</artifactId> <version>${jersey.version}</version> <type>pom</type> <scope>import</scope> </dependency> </dependencies> </dependencyManagement>

<dependencies>

<dependency>

<groupId>org.glassfish.jersey.containers</groupId> <artifactId>jersey-container-grizzly2- http</artifactId> </dependency> <dependency> <groupId>org.glassfish.jersey.inject</groupId> <artifactId>jersey-hk2</artifactId> </dependency>

<!--uncomment this to get JSON support: <dependency> <groupId>org.glassfish.jersey.media</groupId> <artifactId>jersey-media-json- binding</artifactId> </dependency> --> <dependency> <groupId>org.junit.jupiter</groupId> <artifactId>junit-jupiter</artifactId> <version>${junit-jupiter.version}</version> <scope>test</scope> </dependency> </dependencies>

<build>

<plugins> <plugin>

<groupId>org.apache.maven.plugins</groupId> <artifactId>maven-compiler- plugin</artifactId> <version>3.8.1</version> <inherited>true</inherited> <configuration> <source>1.8</source> <target>1.8</target> </configuration> </plugin> <plugin> <groupId>org.codehaus.mojo</groupId> <artifactId>exec-maven-plugin</artifactId> <version>1.2.1</version> <executions> <execution> <goals> <goal>java</goal> </goals> </execution> </executions> <configuration>

<mainClass>org.example.Main</mainClass>

</configuration> </plugin> <plugin> <!--Surefire support for JUnit-5 -->

<groupId>org.apache.maven.plugins</groupId> <artifactId>maven-surefire- plugin</artifactId> <version>3.2.1</version> </plugin> </plugins> </build>

<properties> <jersey.version>4.0.0-M1</jersey.version> <junit-jupiter.version>5.10.1</junit- jupiter.version> <project.build.sourceEncoding>UTF- 8</project.build.sourceEncoding>

<surefire.mvn.plugin.version>3.2.1</surefire.mvn.plugin.versio n> </properties> </project>

Código-fonte 1 – Arquivo pom.xml

Fonte: Elaborado pelo autor (2024)

Vamos analisar o pom.xml que contém todas as configurações necessárias para compilar, construir e executar o projeto, além de gerenciar suas dependências. A área de informações básicas do projeto inclui elementos essenciais que identificam e descrevem o projeto. Esta seção tipicamente contém o groupId, que representa a organização ou grupo ao qual o projeto pertence, o artifactId, que é o identificador único do projeto dentro do grupo, e a version, que especifica a versão atual do projeto, frequentemente usando SNAPSHOT para versões em desenvolvimento. Além disso, o elemento packaging define o tipo de artefato que será gerado, como jar ou war. Juntos, esses elementos formam a identidade única do projeto no repositório Maven, permitindo que ele seja facilmente gerenciado, versionado e compartilhado.

<modelVersion>4.0.0</modelVersion> <groupId>org.example</groupId> <artifactId>fiap-api</artifactId> <packaging>jar</packaging> <version>1.0-SNAPSHOT</version> <name>fiap-api</name> Código-fonte 2 – Definição básica do projeto

Fonte: Elaborado pelo autor (2024)

Neste trecho do pom.xml, foram definidas informações básicas do projeto:

- modelVersion: Define a versão do modelo POM, geralmente 4.0.0.
- groupId: O identificador do grupo ou organização que mantém o projeto. Aqui, é org.example, podemos alterar para br.com.fiap.
- artifactId: O identificador do artefato ou módulo dentro do grupo. Aqui, é fiap-api.
- packaging: O tipo de pacote gerado pelo projeto, como jar, war etc. Aqui, é jar.

- version: A versão do projeto, 1.0-SNAPSHOT, indicando que está em desenvolvimento.
- name: Nome do projeto. Depois temos o gerenciamento das versões das dependências. <dependencyManagement>
<dependencies> <dependency> <groupId>org.glassfish.jersey</groupId> <artifactId>jersey-bom</artifactId> <version>${jersey.version}</version> <type>pom</type> <scope>import</scope> </dependency> </dependencies> </dependencyManagement> Código-fonte 3 – Gerenciamento das versões das dependências

Fonte: Elaborado pelo autor (2024)

O elemento dependencyManagement é uma ferramenta poderosa para gerenciar versões e configurações de dependências em projetos multi-módulo. Ele permite que centralizar a gestão de dependências em um único ponto, garantindo que todas as dependências do projeto utilizem versões consistentes e evitando a necessidade de especificar a versão em cada módulo individual.

- dependencyManagement: Usado para centralizar e gerenciar versões de dependências.
- jersey-bom: BOM (Bill of Materials) para Jersey, que garante que todas as dependências do Jersey sejam compatíveis entre si. A versão é referenciada por uma variável ${jersey.version}.

Finalmente o gerenciamento das dependências (frameworks e bibliotecas) do projeto. A área de dependencies do arquivo pom.xml é onde declaramos todas as bibliotecas e componentes externos que seu projeto precisa para compilar, testar e executar. Cada dependência é especificada com seu groupId, artifactId, e version, e essas informações permitem que o Maven baixe automaticamente os pacotes necessários do repositório central ou outros repositórios configurados. Esta seção simplifica significativamente o gerenciamento de dependências, garantindo que todas as bibliotecas necessárias sejam integradas ao projeto de maneira consistente e atualizada. Além disso, podemos especificar o escopo de cada dependência, como compile, test, provided ou runtime, determinando em que fase do ciclo de vida do build a dependência é necessária.

<dependencies> <dependency>

<groupId>org.glassfish.jersey.containers</groupId> <artifactId>jersey-container-grizzly2- http</artifactId> </dependency> <dependency> <groupId>org.glassfish.jersey.inject</groupId> <artifactId>jersey-hk2</artifactId> </dependency> <!--JSON support --> <dependency> <groupId>org.glassfish.jersey.media</groupId>

<artifactId>jersey-media-json- binding</artifactId> </dependency> <dependency> <groupId>org.junit.jupiter</groupId> <artifactId>junit-jupiter</artifactId> <version>${junit-jupiter.version}</version> <scope>test</scope> </dependency> </dependencies> Código-fonte 4 – Gerenciamento das dependênciasdo projeto

Fonte: Elaborado pelo autor (2024)

O nosso projeto foi criado com essas dependências:

- jersey-container-grizzly2-http: Dependência para o servidor Grizzly com suporte ao Jersey.
- jersey-hk2: Dependência para injeção de dependências com Jersey e HK2.
- jersey-media-json-binding: (comentado) Dependência para suporte a JSON.
- junit-jupiter: Dependência para o framework de testes JUnit 5, usada no escopo de teste. Depois podemos adicionar mais dependências, para adicionar o driver do
banco de dados por exemplo. Podemos visualizar todas as dependências que o Maven baixou no IntelliJ IDEA na seção de "External Libraries".

Figura 8 – Dependências adicionadas pelo Maven

Fonte: Elaborado pelo autor (2024)

Vamos analisar a classe Main.java do projeto:

package org.example;

import org.glassfish.grizzly.http.server.HttpServer; import org.glassfish.jersey.grizzly2.httpserver.GrizzlyHttpServerFact ory; import org.glassfish.jersey.server.ResourceConfig;

import java.io.IOException; import java.net.URI;

/**

* Main class. * */
public class Main { // Base URI the Grizzly HTTP server will listen on public static final String BASE_URI = "[http://localhost:8080/"](http://localhost:8080/");

/**

* Starts Grizzly HTTP server exposing JAX-RS
resources defined in this application.

* @return Grizzly HTTP server. */
public static HttpServer startServer() {

// create a resource config that scans for JAX-RS resources and providers // in org.example package final ResourceConfig rc = new ResourceConfig().packages("org.example");

// create and start a new instance of grizzly http server // exposing the Jersey application at BASE_URI return GrizzlyHttpServerFactory.createHttpServer(URI.create(BASE_URI), rc); }

/**

* Main method.
* @param args
* @throws IOException */
public static void main(String[] args) throws IOException { final HttpServer server = startServer(); System.out.println(String.format("Jersey app started with endpoints available at " + "%s%nHit Ctrl-C to stop it...", BASE_URI)); System.in.read(); server.stop();

} } Código-fonte 5 – Dependências adicionadas pelo Maven

Fonte: Elaborado pelo autor (2024)

Este código Java configura e inicia um servidor HTTP usando Grizzly e Jersey para criar uma API RESTful. Na classe principal, ele define a URI base como [http://localhost:8080/](http://localhost:8080/) onde o servidor irá escutar. O método startServer cria uma configuração de recursos que escaneia o pacote org.example em busca de recursos JAX-RS, e então inicia o servidor Grizzly com essa configuração. Se alteramos o pacote em nossa aplicação, precisamos ajustar essa configuração. No método main, o servidor é iniciado e uma mensagem é exibida para informar que a aplicação está disponível. O servidor continua rodando até que o usuário pressione Ctrl-C no console, momento em que o servidor é interrompido. Vamos testar a aplicação! Para isso, execute a classe Main e veja a mágica acontecer!

Figura 9 – Log no console indicando que a aplicação está executando

Fonte: Elaborado pelo autor (2024)

Para testar, abra o navegador ou o insomnia/postman e acesse a seguinte URL: [http://localhost:8080/myresource](http://localhost:8080/myresource)

Figura 10 – Teste do Endpoint da nossa aplicação

Fonte: Elaborado pelo autor (2024)

Perfeito! Está funcionado! Mas de onde veio essa funcionalidade? A implementação está na classe MyResource.java. Vamos explorá-la:

package org.example;

import jakarta.ws.rs.GET; import jakarta.ws.rs.Path; import jakarta.ws.rs.Produces; import jakarta.ws.rs.core.MediaType;

/**

* Root resource (exposed at "myresource" path) */
@Path("myresource") public class MyResource {

/**

* Method handling HTTP GET requests. The returned
object will be sent

* to the client as "text/plain" media type. *
* @return String that will be returned as a
text/plain response. */ @GET @Produces(MediaType.TEXT_PLAIN) public String getIt() { return "Got it!"; } }

Código-fonte 6 – Classe que implementa o Endpoint testado

Fonte: Elaborado pelo autor (2024)

O código acima define uma classe Java chamada MyResource, que representa um recurso da web exposto como uma API RESTful usando o framework JAX-RS. A classe está no pacote org.example e usa várias anotações do JAX-RS para configurar seu comportamento. A anotação @Path("myresource") na classe indica que essa classe estará acessível na URL /myresource do servidor. Isso significa que qualquer requisição HTTP feita para [http://localhost:8080/myresource](http://localhost:8080/myresource) será tratada por essa classe. Dentro da classe MyResource, há um método getIt anotado com @GET e @Produces(MediaType.TEXT_PLAIN). A anotação @GET indica que este método trata requisições HTTP do tipo GET, ou seja, ele será chamado quando um cliente fizer uma requisição GET para o caminho /myresource. A anotação @Produces(MediaType.TEXT_PLAIN) indica que o método produzirá uma resposta no formato de texto simples (text/plain). O método getIt simplesmente retorna a string "Got it!". Isso significa que quando um cliente acessar a URL /myresource com uma requisição GET, o servidor responderá com o texto "Got it!" como resposta. Altere o texto de retorno e teste novamente o endpoint! Dessa forma, após compreendermos os conceitos básicos do protocolo HTTP e explorarmos ferramentas como Postman e Insomnia para testar APIs, podemos avançar para o desenvolvimento de nossa própria API RESTful em Java utilizando JAX-RS. Nos próximos passos, aprofundaremos nosso conhecimento nas anotações JAX-RS, que permitem mapear métodos Java para operações HTTP, e implementaremos todos os métodos HTTP principais, como GET, POST, PUT, DELETE e PATCH. Isso nos permitirá construir uma API completa e funcional, capaz de realizar operações complexas de maneira eficiente e organizada.

### REFERÊNCIAS

BARNES, David J. **Programação Orientada a Objetos com Java: Uma introdução** **Prática Utilizando Blue J.** São Paulo: Pearson, 2004. COLHO, Alex. **Java com Orientação a Objetos**. Rio de Janeiro: Ciência Moderna,

2012. DEITEL P, DEITEL H. **Java Como Programar, 10ª ed.** Pearson, 2016. HORSTMANN, Cay; CORNELL, Gary. **Core Java. Volume I-Fundamentos. 8.ed**. São Paulo: Pearson 2009. SIERRA, Kathy; BATES, Bert. **Use a cabeça! Java**. Rio de Janeiro: Alta Books,
2010.