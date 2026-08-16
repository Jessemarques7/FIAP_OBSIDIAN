## APIs e Integração de Sistemas

# APIS E INTEGRAÇÃO DE SISTEMAS

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

## LISTA DE FIGURAS

Figura 1 – Arquitetura de microsserviços da Amazon............................................... 10

Figura 2 – Composição de URL e URN.................................................................... 12

Figura 3 – Selecionando o template do projeto......................................................... 30

Figura 4 – Definindo o nome do projeto.................................................................... 30

Figura 5 – Informações adicionais do projeto........................................................... 31

Figura 6 – Estrutura de projeto ASP.NET WebAPI................................................... 32

Figura 7 – Página inicial da documentação da API................................................... 32

Figura 8 – Resultado da execução pelo software Insomnia...................................... 33

Figura 9 – Adicionar Controller.................................................................................. 35

Figura 10 – Selecionar o Scaffold do Controller........................................................ 36

Figura 11 – Representante cadastro com sucesso................................................... 45

Figura 12 – Representante alterado com sucesso.................................................... 47

Figura 13 – Representante removido com sucesso.................................................. 48

Figura 14 – Acesso sem autorização........................................................................ 56

Figura 15 – Obtendo token de usuário autenticado.................................................. 62

Figura 16 – Menu de configuração do Bearer Token................................................ 63

Figura 17 – Header de autenticação preenchido com Token................................... 63

Figura 18 – Autorizado com sucesso........................................................................ 66

Figura 19 – Sem autorização de acesso................................................................... 66

Figura 20 – Paginação tradicional............................................................................. 73

Figura 21 – Paginação por referência....................................................................... 73

Figura 22 – Swagger V1............................................................................................ 84

Figura 23 – Swagger V2............................................................................................ 85

## LISTA DE QUADROS

Quadro 1 – Permissões de acesso a representantes............................................... 64

## LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Detalhes de um controller.............................................................. 37
Código-fonte 2 – Métodos de consulta de Representantes...................................... 39
Código-fonte 3 – Métodos de criação de Representantes........................................ 43
Código-fonte 4 – Método de criação de Representantes com tratamento de erros.. 44
Código-fonte 5 – JSON Cadastro de Representante................................................ 45
Código-fonte 6 – Métodos de atualização de Representantes................................. 46
Código-fonte 7 – JSON Atualização de Representante............................................ 46
Código-fonte 8 – Métodos de deleção de Representantes....................................... 47
Código-fonte 9 – Configurando a autenticação......................................................... 55
Código-fonte 10 – Autorização no Controller de Representante............................... 56
Código-fonte 11 – Classe UsuarioModel................................................................... 57
Código-fonte 12 – Interface de Serviço de Autenticação.......................................... 57
Código-fonte 13 – Classe de Serviço de Autenticação............................................. 58
Código-fonte 14 – Controller para efetuar autenticação........................................... 60
Código-fonte 15 – JSON para Autenticação............................................................. 62
Código-fonte 16 – Autorização no nível de ação do controller.................................. 65
Código-fonte 17 – Páginação CienteRepository....................................................... 70
Código-fonte 18 – ViewModel para paginação de clientes....................................... 72
Código-fonte 19 – Controller paginação de clientes................................................. 72
Código-fonte 20 – Configurando versionamento de API........................................... 76
Código-fonte 21 – Versionamento do Cliente Controller........................................... 78
Código-fonte 22 – SwaggerConfig.cs........................................................................ 82
Código-fonte 23 – Configurando Swagger................................................................ 83

## SUMÁRIO

1 APIS E INTEGRAÇÃO DE SISTEMAS.................................................................. 6

1.1 Web Services na Arquitetura Microsoft............................................................... 7
1.2 Um pouco sobre API e Integrações.................................................................... 8
1.2.1 Fundamentos ................................................................................................... 10
1.2.2 Protocolo HTTP................................................................................................ 10
1.3 URL..................................................................................................................... 11
1.3.1 URN.................................................................................................................. 11
1.4 URI...................................................................................................................... 12
1.4.1 Simplificação das definições............................................................................ 12
1.5 Verbos HTTP....................................................................................................... 13
1.5.1 GET.................................................................................................................. 14
1.5.2 POST................................................................................................................ 15
1.5.3 PUT.................................................................................................................. 17
1.5.4 DELETE ........................................................................................................... 18
1.5.5 PATCH............................................................................................................. 20
1.5.6 OPTIONS......................................................................................................... 21
1.5.7 HEAD ............................................................................................................... 22
1.5.8 TRACE............................................................................................................. 23
1.5.9 Status Code...................................................................................................... 24
2 PROJETO BASE.................................................................................................... 27

2.1 Ambiente............................................................................................................. 27
2.2 Projeto base de API............................................................................................ 28
2.3 Construindo Controllers....................................................................................... 33
2.4 Requisição GET.................................................................................................. 38
2.5 Rotas e Anotações.............................................................................................. 39
2.6 Interface Uniforme............................................................................................... 42
2.7 Requisições POST.............................................................................................. 43
2.8 Requisições PUT................................................................................................. 45
2.9 Requisições DELETE.......................................................................................... 47
3 SEGURANÇA......................................................................................................... 49

3.1 Filtros................................................................................................................... 49
3.2 Autenticação........................................................................................................ 51
3.3 Autorização ......................................................................................................... 52
3.4 Autenticando o usuário........................................................................................ 53
3.5 Autorizando o acesso do usuário........................................................................ 64
4 TUNNING DE API.................................................................................................. 68

4.1 Paginação ........................................................................................................... 68
4.1.1 Implementação de paginação.......................................................................... 69
4.2 Versionamento.................................................................................................... 74
4.2.1 Versionando nossa API.................................................................................... 75
4.3 Documentação (Swagger/Openapi).................................................................... 79
CONCLUSÃO............................................................................................................ 86
REFERÊNCIAS......................................................................................................... 87

## 1 APIS E INTEGRAÇÃO DE SISTEMAS

À medida que avançamos em nossa jornada através das arquiteturas MVC e ORM do .NET, chegamos agora ao mundo vital dos webservices. Esses são essenciais para estabelecer a comunicação entre nosso sistema e outras aplicações, desempenhando um papel crucial em uma variedade de serviços digitais modernos. Por exemplo, quando você solicita uma corrida no Uber ou pede comida pelo iFood, é o webservice que opera nos bastidores, facilitando essa interação. Mas vamos além desses exemplos cotidianos e explorar outras aplicações intrigantes.

Imagine um dispositivo de Internet das Coisas (IoT), como um termostato inteligente que ajusta automaticamente a temperatura de sua casa baseado no clima e em seus padrões de comportamento. Este dispositivo, utilizando webservices, pode comunicar-se com outros dispositivos domésticos inteligentes através de uma plataforma centralizada na nuvem, otimizando seu uso de energia sem que você precise intervir manualmente. Outro exemplo interessante é o de aplicativos de saúde e fitness que coletam dados através de dispositivos wearables, como relógios inteligentes. Esses aplicativos utilizam webservices para sincronizar e analisar dados de atividade física em tempo real, fornecendo insights personalizados e recomendações de saúde diretamente no seu smartphone. E que tal a interação com assistentes virtuais como Alexa ou Google Home? Quando você pede para tocar uma música ou verificar o tempo, é um webservice que processa suas solicitações de voz, interage com APIs na nuvem e retorna à informação desejada ou executa a ação solicitada. Está pronto para integrar suas soluções de .NET com o vasto ecossistema de outros sistemas através de webservices? A plataforma ASP.NET Core Web API da Microsoft fornece as ferramentas necessárias para construir webservices que podem agir como a espinha dorsal da comunicação entre aplicações variadas, desde simples apps móveis até complexas soluções de IoT e assistentes virtuais, garantindo eficiência, segurança e escalabilidade.

## 1.1 Web Services na Arquitetura Microsoft

Os Web Services, conforme empregados no ecossistema Microsoft, são implementados primordialmente através de ASP.NET Core Web API, que oferece uma plataforma robusta para construir serviços RESTful que podem ser consumidos por uma variedade de clientes, incluindo aplicações móveis, sites e sistemas externos.

Segundo a Microsoft, um Web Service pode ser definido como uma interface que permite a interação entre diferentes softwares em uma rede, utilizando mensagens padrão, o que garante a interoperabilidade entre diferentes sistemas. Esta definição está alinhada com as normativas do W3C, que caracterizam Web Services como sistemas projetados para suportar interações interoperáveis máquina a máquina através de uma rede. No universo Microsoft, os Web Services são projetados para serem altamente escaláveis e seguros, permitindo a comunicação através de protocolos seguros como HTTPS, e serializando dados em formatos como XML e JSON para a transferência de mensagens. Isso é exemplificado no cenário de um cliente utilizando mobile banking para consultar saldo, onde o Web Service no backend da aplicação do banco processa a solicitação e retorna as informações necessárias, com detalhes de autenticação e segurança devidamente gerenciados pelo sistema. Além disso, o desenvolvimento de Web Services em ASP.NET Core suporta uma variedade de padrões de comunicação, incluindo SOAP e REST, com o último sendo o mais comum devido à sua simplicidade e eficiência em ambientes distribuídos e heterogêneos. A Microsoft também apoiou o desenvolvimento e adoção de padrões abertos como esses para facilitar a integração e a comunicação entre diferentes plataformas e tecnologias. Neste capítulo exploraremos como a arquitetura orientada a serviços da Microsoft pode ser utilizada para construir Web Services robustos e escaláveis que não apenas atendem às necessidades de comunicação de aplicativos modernos, mas também suportam a integração complexa entre diferentes sistemas, mantendo a flexibilidade e o baixo acoplamento. Vamos adentrar no design, implementação e consumo de Web Services utilizando ASP.NET Core 8, proporcionando a você as habilidades necessárias para construir e integrar sistemas dinâmicos e responsivos.

Prepare-se para mergulhar na arquitetura de Web Services da Microsoft e descobrir como eles podem ser utilizados para criar soluções poderosas e interconectadas.

## 1.2 Um pouco sobre API e Integrações

Uma API (Interface de Programação de Aplicações) ou Web API representa uma evolução significativa em relação aos tradicionais Web Services, simplificando interações ao descartar detalhes complexos de implementação, como a sintaxe do SOAP. Este avanço permite um tráfego de informações mais leve e uma implementação mais ágil. A Web API utiliza o padrão arquitetural REST, que se concentra na representação de recursos (por exemplo, recursos para "Produtos", recursos para "Clientes") em contraste com o modelo baseado em operações dos Web Services SOAP (por exemplo, consultar clientes, cadastrar clientes). A adoção do padrão REST evoluiu de uma tendência para uma realidade consolidada, especialmente impulsionada pela crescente demanda em aplicações móveis que requerem interfaces cada vez mais simplificadas e otimizadas para a transferência de dados reduzida. Este crescimento exponencial também é alimentado pela necessidade de serviços mais eficientes e escaláveis em um ambiente digital em constante evolução. Dentro deste contexto, o framework ASP.NET Core Web API da Microsoft se destaca como uma plataforma ideal para a construção de aplicações seguindo o padrão REST. Esta escolha é fortalecida pelo suporte robusto do ASP.NET Core à modularidade, segurança, e performance, que são críticos para o desenvolvimento moderno de aplicações. Contrastando com Web Services que tradicionalmente utilizavam XML, uma API REST pode trafegar informações em uma variedade de formatos, incluindo JSON, texto puro e XML, proporcionando aos desenvolvedores a liberdade de escolher o formato que melhor atende suas necessidades específicas. Grandes corporações como Facebook, Google, e LinkedIn não só adotaram esta abordagem, mas também disponibilizam suas próprias APIs para serem utilizadas por parceiros e

desenvolvedores, ampliando significativamente as capacidades de integração e colaboração. Um exemplo particularmente impressionante é a Netflix, que gerencia um vasto número de APIs para lidar com suas complexas necessidades operacionais e de gerenciamento de conteúdo. Estas APIs facilitam uma ampla gama de interações, desde personalização de recomendações de conteúdo e gestão de assinaturas até suporte a diferentes dispositivos e análise de dados de visualização. A capacidade de gerenciar tal quantidade de APIs de forma eficiente é crucial para o suporte ao serviço globalmente distribuído da Netflix, que precisa operar de forma contínua e sem interrupções. Utilizando HTTP como base para REST, ASP.NET Core Web API facilita a criação de APIs que são não apenas escaláveis e poderosas, mas também compatíveis com uma vasta gama de clientes e plataformas, solidificando seu lugar como uma ferramenta essencial no arsenal de desenvolvedores que operam dentro do ecossistema Microsoft e além. Este enfoque moderno e flexível é crucial para o desenvolvimento de soluções que precisam de alta performance e adaptabilidade em diversos cenários de aplicação. Um exemplo exemplar dessa abordagem é a Amazon, que utiliza uma arquitetura de microsserviços para conectar milhares de serviços internos. Cada serviço é acessado através de uma API bem definida, permitindo que eles funcionem de maneira independente, mas coesivamente, dentro de um ecossistema expansivo e complexo. Esse modelo é ideal para ilustrar como uma arquitetura de microsserviços bem implementada pode suportar operações em larga escala, oferecendo agilidade e resiliência em ambientes de TI dinâmicos. A Figura “Arquitetura de microsserviços da Amazon” apresenta a estrutura e integrações entre os serviços.

Figura 1 – Arquitetura de microsserviços da Amazon

Fonte: Amazon (2023)

## 1.2.1 Fundamentos

Como discutido anteriormente, exploramos as nuances entre Web Services, abordando as diferenças entre SOAP e REST, e introduzindo o ASP.NET Web API. No entanto, há fundamentos adicionais essenciais para o entendimento e funcionamento dessas tecnologias, que serão detalhados nos tópicos a seguir.

## 1.2.2 Protocolo HTTP

Não podemos avançar sem destacar o HTTP (Hypertext Transfer Protocol), que é o protocolo da camada de aplicação do modelo OSI utilizado para a transferência de dados na Internet. Este protocolo estabelece um conjunto de regras que permite a comunicação entre máquinas com diferentes configurações, utilizando uma linguagem comum.

O funcionamento do HTTP é baseado na interação de requisição e resposta entre cliente e servidor. O cliente, ao solicitar um recurso na internet, envia um pacote de dados com cabeçalhos (Headers) para um URI (Uniform Resource Identifier) e, em retorno, o servidor responde com o recurso solicitado ou com outros cabeçalhos relevantes.

## 1.3 URL

URL (Uniform Resource Locator) ou Localizador Uniforme de Recursos, é fundamentalmente um endereço que identifica um recurso específico disponível na Internet ou em uma intranet corporativa. Este endereço pode referir-se a um arquivo, uma impressora, ou qualquer outro recurso acessível em uma rede. **Exemplos de URL:**

- fiap.com.br
- google.com.br
- facebook.com
## 1.3.1 URN

URN (Uniform Resource Name) representa o nome de um recurso específico que será acessado e não muda independentemente de onde você esteja acessando.

## Exemplos de URN:

- index.html
- contato.aspx
- home.php

## 1.4 URI

URI (Uniform Resource Identifier) é um termo mais abrangente que pode incluir URLs e URNs. É usado para identificar unicamente um recurso em uma rede, permitindo sua localização e acesso. **Exemplos de URI:**

- [https://www.facebook.com/zuck](https://www.facebook.com/zuck)
- [https://www.fiap.com.br/online/graduacao/bacharelado/sistemas-de-](https://www.fiap.com.br/online/graduacao/bacharelado/sistemas-de-) informacao/
- [https://www.google.com.br/search?rlz=1C1HIJA_enBR723BR723&ei=fUyP](https://www.google.com.br/search?rlz=1C1HIJA_enBR723BR723&ei=fUyP) WqryIce5wgTT7pHQAg&q=fiap&oq=fiap&gs_l=psy-
## 1.4.1 Simplificação das definições

Para simplificar: a URI é composta pelo protocolo (http:// ou https://), o local do recurso (URL, como fiap.com.br), e o nome específico do recurso (URN, como /online/graduacao/bacharelado/sistemas-de-informacao/). Esta estrutura permite a fácil localização e acesso a recursos na web, proporcionando uma base para comunicações seguras e eficientes entre cliente e servidor.

Figura 2 – Composição de URL e URN

Fonte: Google Images (2024)

## 1.5 Verbos HTTP

Os verbos HTTP, também conhecidos como métodos HTTP, são utilizados para indicar a ação que está sendo solicitada em uma requisição HTTP. Eles definem a operação que será executada no recurso especificado pelo URI (Uniform Resource Identifier). Os principais verbos HTTP são: GET, POST, PUT, DELETE, PATCH, OPTIONS, HEAD e TRACE.

- **GET** é usado para solicitar dados de um recurso especificado, recuperando informações sem alterar o estado do servidor ou dos recursos.
- **POST** é usado para enviar dados para um servidor com o objetivo de criar um novo recurso, geralmente utilizado para enviar dados de formulários HTML ou criar um novo registro em uma API.
- **PUT** é utilizado para atualizar um recurso existente ou criar um novo recurso se ele não existir, substituindo completamente o conteúdo do recurso pelo novo conteúdo enviado na requisição.
- **DELETE** é usado para excluir um recurso especificado, removendo-o do servidor.
- **PATCH** é utilizado para aplicar modificações parciais a um recurso, alterando apenas uma parte do recurso em vez de substituí-lo inteiramente.
- **OPTIONS** é usado para obter as opções de comunicação disponíveis para o recurso de destino ou servidor, determinando quais métodos HTTP são suportados e quais cabeçalhos HTTP podem ser utilizados na requisição.
- **HEAD** é usado para solicitar apenas os cabeçalhos de uma resposta, sem o corpo da resposta, útil para verificar a existência de um recurso e obter informações sobre ele sem recuperar todo o conteúdo.
- **TRACE** é utilizado para realizar um teste de loopback de uma solicitação ao servidor, utilizado para depuração e diagnóstico, permitindo que um cliente veja o que o servidor recebeu em uma solicitação.

## 1.5.1 GET

O método HTTP GET é uma das principais operações utilizadas para recuperar dados de um servidor web. Ele é amplamente utilizado em APIs e integrações em .NET, principalmente para operações de leitura e consulta de informações. Aqui está uma explicação detalhada do método HTTP GET:

**Objetivo**: O objetivo principal do método GET é solicitar dados de um recurso específico em um servidor web. Ele é utilizado quando o cliente deseja obter informações de um recurso sem modificar seu estado. **Características**: O método GET é um método seguro e idempotente, o que significa que ele não deve alterar o estado do servidor nem dos recursos solicitados. Ele é usado apenas para recuperar informações e não deve causar efeitos colaterais, como alterações no estado do servidor ou na persistência de dados. **Sintaxe**: A requisição GET é feita através de uma URL (Uniform Resource Locator) que aponta para o recurso desejado no servidor.

A estrutura básica de uma requisição GET é: **GET /caminho/do/recurso** **HTTP/1.1** Além do caminho do recurso, a requisição GET pode incluir parâmetros de consulta (query parameters) na URL para filtrar ou paginar os resultados.

**Exemplo de Uso**: Por exemplo, ao fazer uma requisição GET para **[https://api.exemplo.com/users**](https://api.exemplo.com/users**), o cliente está solicitando uma lista de usuários cadastrados no sistema. Se a requisição for bem-sucedida, o servidor irá responder com os dados dos usuários no corpo da resposta, geralmente em formato JSON ou XML.

**Resposta do Servidor**: A resposta do servidor a uma requisição GET inclui um código de status HTTP para indicar o resultado da operação. Um código de status comum é 200 (OK), indicando que a requisição foi bem- sucedida e os dados solicitados estão sendo enviados no corpo da resposta. Outros códigos de status possíveis incluem 404 (Not Found) se o recurso não foi encontrado, 401 (Unauthorized) se a autenticação é necessária, entre outros. **Cache**: Como o método GET é usado apenas para recuperar informações, os resultados podem ser armazenados em cache pelo cliente ou por servidores intermediários para melhorar o desempenho e reduzir a carga no servidor.

O cabeçalho **Cache-Control** é usado para controlar o comportamento de cache das respostas do servidor.

## 1.5.2 POST

O método HTTP POST é uma das principais operações utilizadas no protocolo HTTP para enviar dados para um servidor web. Ele é amplamente empregado em APIs e integrações em .NET para criar ou atualizar recursos no servidor. Vamos explorar em detalhes o funcionamento e aplicação do método POST. **Objetivo**:

O método POST é utilizado para enviar dados para um servidor com o objetivo de criar um novo recurso. Ele também pode ser usado para atualizar um recurso existente, embora o uso mais comum seja para criação de novos recursos.

**Sintaxe**: A requisição POST é feita para uma URL que representa o recurso que será criado ou atualizado no servidor.

A estrutura básica de uma requisição POST é: **POST /caminho/do/recurso** **HTTP/1.1** Além do caminho do recurso, a requisição POST inclui os dados a serem enviados no corpo da requisição, geralmente em formato JSON ou formulário HTML.

**Exemplo de Uso**: Por exemplo, ao fazer uma requisição POST para **[https://api.exemplo.com/users**](https://api.exemplo.com/users**), o cliente está enviando os dados de um novo usuário para serem cadastrados no sistema.

Os dados do usuário, como nome, e-mail e senha, são enviados no corpo da requisição POST. **Resposta do Servidor**: A resposta do servidor a uma requisição POST também inclui um código de status HTTP para indicar o resultado da operação. Um código de status comum é 201 (Created), indicando que o recurso foi criado com sucesso. O servidor também pode responder com um cabeçalho **Location** contendo a URL do novo recurso criado. **Segurança**: O método POST é considerado menos seguro do que o GET, pois os dados enviados no corpo da requisição podem ser interceptados. Portanto, ao enviar dados sensíveis, é importante utilizar conexões HTTPS para criptografar os dados durante a transmissão.

**Uso de CSRF Tokens**: Para prevenir ataques de falsificação de solicitações entre sites (CSRF), é recomendável incluir tokens CSRF nas requisições POST, especialmente em formulários HTML.

## 1.5.3 PUT

O método HTTP PUT é um dos principais métodos utilizados no protocolo HTTP para atualizar ou criar um recurso específico em um servidor web. Ele é amplamente utilizado em APIs e integrações em .NET para operações de atualização de dados. Vamos explorar em detalhes o funcionamento e aplicação do método PUT.

**Objetivo**: O método PUT é utilizado para atualizar um recurso existente ou criar um novo recurso se ele não existir. Ele é usado quando o cliente deseja substituir completamente o conteúdo de um recurso no servidor pelo novo conteúdo enviado na requisição PUT. **Sintaxe**: A requisição PUT é feita para uma URL que representa o recurso que será atualizado ou criado no servidor.

A estrutura básica de uma requisição PUT é: PUT /caminho/do/recurso HTTP/1.1 Além do caminho do recurso, a requisição PUT inclui os dados atualizados do recurso no corpo da requisição, geralmente em formato JSON ou XML.

**Exemplo de Uso**: Por exemplo, ao fazer uma requisição PUT para [https://api.exemplo.com/users/123](https://api.exemplo.com/users/123), o cliente está enviando os dados atualizados do usuário com o ID 123 para serem atualizados no sistema. Se o usuário com o ID 123 existir, seus dados serão substituídos pelos novos dados enviados na requisição PUT. Se o usuário não existir, um novo usuário com o ID 123 será criado com os dados enviados na requisição PUT.

## Resposta do Servidor:

A resposta do servidor a uma requisição PUT inclui um código de status HTTP para indicar o resultado da operação.

Um código de status comum é 200 (OK) ou 204 (No Content), indicando que a requisição foi bem-sucedida e o recurso foi atualizado com sucesso. Se um novo recurso foi criado, o servidor pode responder com o código de status 201 (Created) e incluir um cabeçalho Location contendo a URL do novo recurso criado.

**Segurança**: O método PUT é considerado seguro quando utilizado corretamente, pois apenas o cliente com permissões adequadas pode atualizar ou criar recursos no servidor.

**Idempotência**: O método PUT é considerado idempotente, o que significa que fazer a mesma requisição PUT várias vezes produzirá o mesmo resultado que fazer a requisição apenas uma vez. Se o recurso já existir, ele será substituído pelo novo conteúdo na primeira requisição PUT, e as requisições subsequentes terão o mesmo efeito.

## 1.5.4 DELETE

O método HTTP DELETE é uma das principais operações utilizadas no protocolo HTTP para excluir um recurso específico em um servidor web. Ele é amplamente empregado em APIs e integrações em .NET para operações de exclusão de dados. Vamos explorar em detalhes o funcionamento e aplicação do método DELETE. **Objetivo**: O método DELETE é utilizado para excluir um recurso específico em um servidor web. Ele é usado quando o cliente deseja remover permanentemente um recurso do servidor.

**Sintaxe**:

A requisição DELETE é feita para uma URL que representa o recurso que será excluído no servidor. A estrutura básica de uma requisição DELETE é: **DELETE** **/caminho/do/recurso HTTP/1.1**

**Exemplo de Uso**: Por exemplo, ao fazer uma requisição DELETE para **[https://api.exemplo.com/users/123**](https://api.exemplo.com/users/123**), o cliente está solicitando a exclusão do usuário com o ID 123 do sistema.

Se o usuário com o ID 123 existir, ele será removido permanentemente do sistema. Se o usuário não existir, o servidor pode responder com um código de status 404 (Not Found) indicando que o recurso não foi encontrado. **Resposta do Servidor**:

A resposta do servidor a uma requisição DELETE inclui um código de status HTTP para indicar o resultado da operação. Um código de status comum é 200 (OK) ou 204 (No Content), indicando que a requisição foi bem-sucedida e o recurso foi excluído com sucesso.

Se o recurso não puder ser excluído por algum motivo, o servidor pode responder com um código de status 403 (Forbidden) ou 405 (Method Not Allowed), indicando que a operação de exclusão não é permitida.

**Segurança**:

O método DELETE é considerado seguro quando utilizado corretamente, pois apenas o cliente com permissões adequadas pode excluir recursos no servidor. É importante implementar mecanismos de autenticação e autorização para garantir que apenas usuários autorizados possam realizar operações de exclusão.

**Idempotência**: O método DELETE é considerado idempotente, o que significa que fazer a mesma requisição DELETE várias vezes produzirá o mesmo resultado que fazer a

requisição apenas uma vez. Se o recurso já foi excluído, as requisições DELETE subsequentes terão o mesmo efeito de sucesso.

## 1.5.5 PATCH

O método HTTP PATCH é utilizado para realizar atualizações parciais em um recurso específico em um servidor web. É especialmente útil em APIs e integrações em .NET onde apenas uma parte do recurso precisa ser modificada, sem a necessidade de enviar o recurso completo. **Objetivo:** O método PATCH é usado para aplicar atualizações parciais a um recurso. Ele é ideal para situações em que apenas um conjunto específico de informações precisa ser atualizado. **Sintaxe:** A requisição PATCH é direcionada a uma URL que representa o recurso a ser atualizado. A estrutura básica de uma requisição PATCH é: PATCH /caminho/do/recurso HTTP/1.1 Exemplo de Uso: Por exemplo, ao enviar uma requisição PATCH para [https://api.exemplo.com/users/123](https://api.exemplo.com/users/123) com um corpo de requisição que inclui apenas as informações alteradas (como o endereço de e-mail do usuário), apenas esses dados específicos serão atualizados.

## Resposta do Servidor:

A resposta do servidor a uma requisição PATCH inclui um código de status HTTP para indicar o resultado da operação. Códigos de status comuns são 200 (OK) se a atualização foi bem-sucedida ou 204 (No Content) se a atualização foi bem- sucedida, mas não há conteúdo para retornar. Se o recurso especificado não existir, o servidor pode responder com um código de status 404 (Not Found).

## Segurança:

Como as operações de atualização podem ser sensíveis, é crucial implementar mecanismos de autenticação e autorização rigorosos para garantir que apenas usuários autorizados possam realizar atualizações.

## 1.5.6 OPTIONS

O método HTTP OPTIONS é utilizado para descrever as opções de comunicação disponíveis para um recurso ou servidor. Este método é comumente usado para determinar quais métodos HTTP são suportados por um recurso em APIs e integrações.

## Objetivo:

O método OPTIONS é usado para consultar métodos HTTP suportados por um recurso ou servidor. Ele permite ao cliente saber quais operações são suportadas antes de realizar qualquer ação.

## Sintaxe:

A requisição OPTIONS é geralmente enviada para um recurso específico ou para o servidor como um todo. A estrutura básica de uma requisição OPTIONS é: OPTIONS /caminho/do/recurso HTTP/1.1

## Exemplo de Uso:

Por exemplo, uma requisição OPTIONS enviada para [https://api.exemplo.com/users](https://api.exemplo.com/users) pode retornar informações sobre quais métodos HTTP (como GET, POST, DELETE) são permitidos para esse recurso.

## Resposta do Servidor:

A resposta do servidor inclui cabeçalhos que indicam os métodos HTTP permitidos e, às vezes, outras opções de comunicação. A resposta normalmente não inclui um corpo de mensagem.

## Segurança:

Embora o método OPTIONS não altere nenhum dado, é importante gerenciar quem pode enviar tais requisições para evitar a exposição de metadados críticos sobre o servidor ou recursos.

## 1.5.7 HEAD

O método HTTP HEAD é usado para obter os cabeçalhos de resposta que são idênticos aos de uma requisição GET, mas sem o corpo da resposta. É útil para recuperar metadados sobre um recurso sem transferir todo o conteúdo.

## Objetivo:

O método HEAD é usado para obter metadados de um recurso. Ele é ideal para verificar a existência de um recurso ou para validar metadados sem baixar todo o conteúdo.

## Sintaxe:

A requisição HEAD é similar a uma requisição GET, mas não retorna o corpo do recurso. A estrutura básica de uma requisição HEAD é: HEAD /caminho/do/recurso HTTP/1.1

## Exemplo de Uso:

Por exemplo, uma requisição HEAD para [https://api.exemplo.com/users/123](https://api.exemplo.com/users/123) pode ser usada para verificar se o recurso do usuário existe e para obter os cabeçalhos sem baixar o conteúdo do usuário.

## Resposta do Servidor:

A resposta do servidor inclui apenas cabeçalhos HTTP, sem um corpo de resposta. Isso pode incluir cabeçalhos como Last-Modified ou Content-Type.

## Segurança:

O método HEAD deve ser protegido com mecanismos de autenticação e autorização para prevenir a exposição indevida de informações de cabeçalho.

## 1.5.8 TRACE

O método HTTP TRACE é usado para diagnosticar problemas de comunicação na rede, permitindo que o cliente veja o que está sendo recebido no outro extremo do pedido. É uma ferramenta de diagnóstico útil para desenvolvedores e administradores de rede.

## Objetivo:

O método TRACE é utilizado para realizar um loop de retorno de teste (echo) dos dados recebidos. Ele ajuda a diagnosticar problemas na cadeia de requisição- resposta.

## Sintaxe:

A requisição TRACE é enviada para um recurso específico. A estrutura básica de uma requisição TRACE é: TRACE /caminho/do/recurso HTTP/1.1

## Exemplo de Uso:

Por exemplo, uma requisição TRACE para [https://api.exemplo.com](https://api.exemplo.com) pode ajudar a identificar modificações ou adições feitas por intermediários na cadeia de requisição.

## Resposta do Servidor:

A resposta inclui o conteúdo exato da requisição recebida, permitindo ao cliente ver o que chegou ao servidor. Isso é útil para entender modificações ou adições inesperadas na requisição.

## Segurança:

Devido à natureza sensível das informações retornadas, o método TRACE deve ser cuidadosamente controlado ou desabilitado para evitar riscos de segurança, como ataques de Cross-Site Tracing (XST).

## 1.5.9 Status Code

Os códigos de status HTTP são fundamentais na comunicação entre o cliente e o servidor, indicando o resultado de uma requisição HTTP. Eles são classificados em cinco categorias principais, cada uma refletindo um tipo específico de resposta:

**1xx (Informacional)** Estes códigos indicam que a requisição foi recebida pelo servidor e está sendo processada.

- **100 Continue:** Utilizado para indicar que o servidor está pronto para receber a parte do corpo da requisição, geralmente após o envio dos cabeçalhos.
- **101 Switching Protocols:** Enviado quando o servidor aceita a solicitação do cliente para mudar os protocolos, por exemplo, de HTTP para WebSocket. **2xx (Sucesso)** Confirmam que a requisição foi recebida, compreendida e aceita com sucesso.

- **200 OK:** A resposta padrão para requisições bem-sucedidas, desde a solicitação de uma página web até a submissão de dados.
- **201 Created:** Indica a criação bem-sucedida de um recurso, comumente usado após um POST que resulta na criação.
- **204 No Content:** Aplica-se quando a requisição foi bem-sucedida, mas não há conteúdo para retornar, típico após uma operação DELETE. **3xx (Redirecionamento)** Estes códigos significam que ações adicionais do cliente são necessárias para
completar a requisição.

- **301 Moved Permanently:** Usado para redirecionar permanentemente uma URL para outra, indicando onde o recurso deve ser buscado no futuro.
- **302 Found:** Indica um redirecionamento temporário.
- **304 Not Modified:** Informa que a resposta não foi modificada e pode ser carregada a partir de uma cópia em cache.
## 4xx (Erro do Cliente)

Indicam problemas geralmente originados por falhas do cliente.

- **400 Bad Request:** A requisição não pôde ser processada devido a uma sintaxe incorreta.
- **401 Unauthorized:** Necessária autenticação para acesso ao recurso solicitado.
- **403 Forbidden:** O servidor entendeu a requisição, mas se recusa a autorizá-la.
- **404 Not Found:** O recurso solicitado não foi encontrado no servidor.
## 5xx (Erro do Servidor)

Relacionados a problemas no servidor que impedem a execução de uma requisição válida.

- **500 Internal Server Error:** Um erro genérico indicando que o servidor encontrou uma condição inesperada.
- **503 Service Unavailable:** O servidor está indisponível, geralmente por estar sobrecarregado ou em manutenção. A compreensão adequada destes códigos é essencial para diagnóstico e
resolução de problemas em desenvolvimento web e API, facilitando uma comunicação clara entre clientes e servidores. Saber interpretar e responder adequadamente a esses códigos permite aos desenvolvedores construir aplicações mais robustas e confiáveis.

## 2 PROJETO BASE

## 2.1 Ambiente

O ambiente de starter para APIs e integrações em .NET Core oferece uma estrutura pré-configurada que simplifica significativamente o processo de início de novos projetos de desenvolvimento. Este ambiente é cuidadosamente organizado para promover uma abordagem de desenvolvimento eficiente e consistente. Com uma estrutura de projeto pré-definida, os desenvolvedores encontram pastas bem- organizadas, arquivos de configuração padrão e uma arquitetura projetada para facilitar a modularidade e a reutilização de código. Dentre as configurações iniciais, destaca-se a automação de elementos essenciais como banco de dados, autenticação, autorização e logging. Essas configurações são pré-estabelecidas para eliminar a necessidade de ajustes manuais extensivos, permitindo que os desenvolvedores se concentrem mais na lógica de negócios específica desde o início. Além disso, o ambiente de starter é completamente integrável com ferramentas de desenvolvimento líderes, como Visual Studio e Visual Studio Code. Isso não só abrange modelos de projeto e extensões específicas, mas também adapta os fluxos de trabalho ao contexto do .NET, potencializando a produtividade e facilitando a colaboração em equipe. Para assegurar a qualidade e manutenibilidade do código, são adotados padrões e práticas recomendadas como APIs RESTful, princípios SOLID e padrões de arquitetura. Essas diretrizes ajudam a manter uma alta qualidade de desenvolvimento desde as fases iniciais do projeto. Por fim, o ambiente é acompanhado de uma documentação abrangente e exemplos práticos que orientam os desenvolvedores através de tutoriais passo a passo, exemplos de código comentados e referências de API. Esse suporte detalhado é crucial para ajudar os desenvolvedores a compreender e implementar eficientemente as funcionalidades oferecidas pelo ambiente.

Em resumo, o ambiente de starter para APIs e integrações em .NET Core não só facilita a configuração inicial, como também promove as melhores práticas de desenvolvimento, garantindo que os desenvolvedores possam rapidamente começar a trabalhar nos aspectos mais críticos dos seus projetos.

## 2.2 Projeto base de API

O projeto base de API para APIs e integrações em .NET oferece uma plataforma inicial robusta e funcional que facilita o desenvolvimento de APIs robustas e integrações eficazes em ambientes .NET. Esta estrutura não só incorpora as melhores práticas e padrões de arquitetura, como também integra configurações iniciais essenciais, garantindo uma fundação sólida para o desenvolvimento ágil e eficiente.

- **Estrutura organizada de projeto:** Os projetos são estruturados de forma lógica, com pastas designadas para diferentes componentes como controladores, modelos e serviços. Esta organização reflete as melhores práticas de arquitetura e design, facilitando a manutenção e a escalabilidade do projeto.
- **Configurações pré-definidas:** Configurações cruciais como banco de dados, autenticação, autorização e logging são pré-configuradas para atender aos requisitos de segurança, desempenho e escalabilidade, permitindo que os desenvolvedores se concentrem em personalizar o software para necessidades específicas sem perder tempo com configurações básicas.
- **Padrões e práticas recomendadas:** A adesão a padrões como APIs RESTful e princípios SOLID, junto com um design orientado a interfaces, assegura a consistência, qualidade e manutenibilidade do código ao longo do tempo.
- **Integração com ferramentas de desenvolvimento:** Os projetos são totalmente integráveis com ferramentas populares de desenvolvimento como Visual Studio e Visual Studio Code, oferecendo modelos de projeto,

extensões e fluxos de trabalho que são especialmente adaptados para o desenvolvimento em .NET.

- **Documentação detalhada e exemplos de uso:** Acompanhados de documentação completa e exemplos práticos, esses projetos ajudam os desenvolvedores a compreender e implementar eficientemente as funcionalidades disponíveis, garantindo uma curva de aprendizado suave e um início rápido.
- **Testes automatizados:** Estruturas de testes automatizados são incorporadas para assegurar a qualidade e a estabilidade do código, abrangendo testes unitários e de integração, fundamentais para a entrega de soluções confiáveis. Para começar a criar um novo serviço ASP.NET Core Web API com o nome
"**Fiap.Api.Alunos**", siga os seguintes passos atualizados para o Visual Studio 2022 e .NET Core 8:

1) Abra o Visual Studio.
2) Selecione o menu File > New > Project.
3) No assistente de novo projeto, escolha o template ASP.NET Core Web API.
4) Na janela de configuração do projeto, nomeie seu projeto como Fiap.Api.Alunos e escolha o diretório onde deseja salvar o projeto.
5) Avance e selecione o Target Framework para a versão mais recente, .NET
8.
6) Certifique-se de verificar as opções Configure for HTTPS, Enable Docker, Enable OpenAPI Suport e Use controllers para garantir que seu API adote práticas seguras desde o início.
7) Conclua o assistente e o Visual Studio criará a estrutura do projeto com as pastas Controllers e Models prontas para serem desenvolvidas. A sequência de figuras abaixo, demonstra o fluxo de criação do aplicativo. Observe:

Figura 3 – Selecionando o template do projeto

Fonte: Elaborado pelo autor (2024)

Figura 4 – Definindo o nome do projeto

Fonte: Elaborado pelo autor (2024)

Figura 5 – Informações adicionais do projeto

Fonte: Elaborado pelo autor (2024)
 Após finalizar a operação de criação do projeto, podemos explorar a estrutura
configurada no Visual Studio. No painel **Solutions Explorer**, visualizamos nossa solução e o projeto da WebAPI. Diferentemente dos projetos ASP.NET MVC, o projeto ASP.NET Core Web API contém principalmente a pasta Controllers, já que se concentra no desenvolvimento de APIs e, portanto, não utiliza as pastas Models e Views que são típicas em projetos MVC. Este layout simplificado destaca o foco em serviços de backend e lógica de controle. A figura "Estrutura de projeto ASP.NET WebAPI" ilustrará essa configuração simplificada, enfatizando a organização e as funcionalidades específicas para APIs, sem as camadas adicionais de visualização ou modelo diretamente no projeto, pois o modelo de dados geralmente é gerenciado separadamente ou integrado dentro dos próprios controladores, conforme a necessidade.

Figura 6 – Estrutura de projeto ASP.NET WebAPI

Fonte: Elaborado pelo autor (2024)

Com o projeto já criado, é possível executá-lo imediatamente para validar o funcionamento de uma API de exemplo, chamada WeatherForecast. Ao executar o projeto, o Visual Studio abrirá automaticamente no navegador padrão a página HTML de documentação. Isso ocorre mesmo antes de você fazer qualquer chamada ao endpoint. A figura abaixo apresenta a tela de documentação que é gerada automaticamente, facilitando a compreensão e teste da API desde o início.

Figura 7 – Página inicial da documentação da API

Fonte: Elaborado pelo autor (2024)

Após acessar a tela de documentação, você pode testar o único endpoint disponível até agora. Para isso, utilize o navegador ou uma aplicação cliente, como o

Insomnia ou o Postman. Para executar, basta realizar uma requisição GET para a URL [https://localhost:32768/WeatherForecast](https://localhost:32768/WeatherForecast). Lembre-se de que a porta do servidor pode variar de acordo com a configuração do ambiente de desenvolvimento, então verifique e ajuste conforme necessário. A figura abaixo mostra o resultado dessa execução no software Insomnia.

Figura 8 – Resultado da execução pelo software Insomnia

Fonte: Elaborado pelo autor (2024)

**DICA:** A porta do servidor criada pelo Visual Studio pode variar a cada execução do projeto. Certifique-se de verificar a porta gerada antes de realizar as requisições.

## 2.3 Construindo Controllers

Chegamos ao momento de começar a implementar nosso controller e adicionar as funcionalidades necessárias à nossa aplicação API. Nas fases anteriores, desenvolvemos extensivamente em C# e criamos todas as camadas de uma aplicação robusta, incluindo Repository, Services, ViewModel, e a própria camada de

controllers. Na construção de um projeto WebAPI, nosso foco se volta predominantemente para a camada de controller. Isso significa que vamos parar de responder com páginas HTML e passar a responder com informações organizadas em um padrão JSON, pois nosso cliente deixa de ser humano e se torna uma máquina ou outro sistema, onde o aspecto visual não é mais relevante.

Dito isso, nosso trabalho será agora totalmente focado na camada de controller, enquanto as outras camadas da aplicação já estarão prontas, seguindo um padrão muito semelhante ao desenvolvido no projeto MVC Web “Fiap.Web.Alunos”. Abaixo, segue uma lista com links dos repositórios para adicionar todas as camadas ao nosso projeto de API. Para seguir o desenvolvimento, utilize os links fornecidos:

- Adicionando as camadas Model e DataContext:
- [https://github.com/FIAP/ON_ESO_DOTNET_API/tree/01-model-](https://github.com/FIAP/ON_ESO_DOTNET_API/tree/01-model-) datacontext
- Adicionando a camada Repository:
- [https://github.com/FIAP/ON_ESO_DOTNET_API/tree/02-repositories](https://github.com/FIAP/ON_ESO_DOTNET_API/tree/02-repositories)
- Adicionando a camada Service:
- [https://github.com/FIAP/ON_ESO_DOTNET_API/tree/03-services](https://github.com/FIAP/ON_ESO_DOTNET_API/tree/03-services)
- Projeto Base-Adicionando a camada ViewModel:
- [https://github.com/FIAP/ON_ESO_DOTNET_API/tree/04-mvvm](https://github.com/FIAP/ON_ESO_DOTNET_API/tree/04-mvvm) Utilize esses links para incorporar as camadas necessárias e prosseguir com o
desenvolvimento eficiente do seu projeto API.

**DICA:** Uma excelente maneira de consolidar o conhecimento adquirido é utilizar os links fornecidos acima para revisar as etapas do desenvolvimento. Como sugestão, considere reproduzir todas as fases apresentadas nos links e aplicá-las ao seu projeto. Isso ajudará a reforçar o entendimento prático dos conceitos e técnicas envolvidos.

Vamos começar o desenvolvimento de nosso projeto pela funcionalidade mais simples, que é o contexto do representante. Esta funcionalidade é ideal para começar, pois o representante não possui dependências externas. Seguiremos os passos abaixo para criar o controller. No Visual Studio, clique com o botão direito na pasta **Controllers** do projeto e selecione a opção **Add > Controller**, conforme ilustrado na Figura "Adicionar Controller". O Visual Studio apresentará a janela **Add Scaffold**. Selecione a opção "**API** **Controller – Empty**", que é adequada para ASP.NET 8, conforme mostrado na figura "Selecionar o Scaffold do Controller".

Figura 9 – Adicionar Controller

Fonte: Elaborado pelo autor (2024)

Figura 10 – Selecionar o Scaffold do Controller

Fonte: Elaborado pelo autor (2024)

O próximo passo é nomear o controlador. Em nosso projeto, será chamado **RepresentanteController**. Clique no botão **Add** e aguarde a criação do controlador. Lembre-se de que todos os controladores devem ter o sufixo Controller em seus nomes. Pronto! O primeiro controlador foi criado no projeto. Agora, você pode verificar a classe criada no namespace Controllers. No código-fonte da classe Controller, você encontrará a importação do namespace **Microsoft.AspNetCore.Mvc** e a extensão da classe **ControllerBase**. Além disso, são usados importantes anotações que definem o comportamento e a configuração do controlador:

- **[ApiController]:** Esta anotação indica que a classe é um controlador de API. Ela habilita convenções específicas de API, como o tratamento automático de erros de modelo de estado e inferência de fontes de parâmetro, que simplificam a codificação e promovem práticas recomendadas.
- **[Route("api/[controller]")]:** Define a rota que será usada para acessar o controlador. Neste caso, [controller] é um substituto que corresponde ao nome do controlador, menos o sufixo "Controller". Por exemplo, para o RepresentanteController, a rota seria api/representante. Esta rota é

essencial para definir como os clientes acessarão as funções do controlador através de requisições HTTP. Essas anotações distinguem os controladores de API dos controladores MVC em aplicações web. Em um controlador MVC, geralmente usamos anotações como **[ViewData]** ou **[ViewBag]** para passar dados para as views, e as rotas podem incluir ações explícitas e nomes de views diretamente. Em contraste, um controlador de API, marcado com **[ApiController]** e rotas específicas, é otimizado para o desenvolvimento de interfaces de programação que interagem diretamente com outros sistemas ou clientes, sem envolver a renderização de HTML, focando na troca de dados, geralmente em formato JSON.

using Fiap.Web.Alunos.ViewModel; using Fiap.Web.Alunos.Models; using Fiap.Web.Alunos.Services; using Microsoft.AspNetCore.Mvc; using AutoMapper;

namespace Fiap.Web.Alunos.Controllers { **[ApiController]** **[Route("api/[controller]")]** public class RepresentanteController : **ControllerBase** { private readonly IRepresentanteService _service; private readonly IMapper _mapper;

public RepresentanteController(IRepresentanteService service, IMapper mapper) { _service = service; _mapper = mapper; }

} } Código-fonte 1 – Detalhes de um controller

Fonte: Elaborado pelo autor (2024)

**IMPORTANTE:** No código do **RepresentanteController** acima, apresentamos duas dependências essenciais que não são geradas automaticamente pelo Visual Studio, mas são cruciais para o desenvolvimento da nossa aplicação: o **IRepresentanteService** e o **IMapper**. Ambas as dependências já foram exploradas em capítulos anteriores e são incluídas aqui porque são fundamentais para a funcionalidade do controller.

## 2.4 Requisição GET

Com o **RepresentanteController** já implementado, vamos detalhar a implementação das requisições GET utilizando os verbos HTTP. Essas requisições são fundamentais para recuperar dados dentro de nossa aplicação. O primeiro método GET é destinado a listar todos os representantes disponíveis. Utiliza-se a anotação **[HttpGet]** para definir que este método responde a requisições HTTP GET sem parâmetros adicionais. Dentro do método, a lógica começa com a chamada ao serviço **_service.ListarRepresentantes(),** que busca todos os representantes no banco de dados. Os objetos retornados são então mapeados para o modelo de visualização (**RepresentanteViewModel**) usando o **AutoMapper (_mapper)**. Isso é feito para abstrair os detalhes internos dos modelos de domínio e fornecer uma representação mais adequada para os clientes da API. Por fim, o método retorna a lista de representantes como **ActionResult** com o status **Ok**, indicando sucesso na operação. O segundo método **GET** utiliza um parâmetro de rota, como especificado pela anotação **[HttpGet("{id}")]**. Este método é chamado quando é necessário obter detalhes de um único representante, identificado pelo seu id. A implementação deste método começa com a consulta ao serviço para obter o representante especificado pelo id através do método **_service.ObterRepresentantePorId(id)**. Se o representante não for encontrado, o método retorna **NotFound()**, indicando que o recurso solicitado não está disponível. Se o representante existir, ele é mapeado para **RepresentanteViewModel** e retornado com o status **Ok**. O código-fonte “Métodos de consulta de Representantes” apresenta a implementação final dos métodos.

## [HttpGet]

public **ActionResult<IEnumerable<RepresentanteViewModel>>** **Get()** { var representantes = _service.ListarRepresentantes(); var viewModelList = _mapper.Map<IEnumerable<RepresentanteViewModel>>(representant es); return **Ok(viewModelList);** }

## [HttpGet("{id}")]

public **ActionResult<RepresentanteViewModel> Get(int id)** { var representante = _service.ObterRepresentantePorId(id); if (representante == null) return NotFound();

var viewModel = _mapper.Map<RepresentanteViewModel>(representante); **return Ok(viewModel);** } Código-fonte 2 – Métodos de consulta de Representantes

Fonte: Elaborado pelo autor (2024)

Estes métodos no **RepresentanteController** demonstram como as operações básicas de leitura são implementadas em uma API REST usando ASP.NET Core. Eles fornecem uma base sólida para a construção de interfaces programáticas que são claras, eficientes e fáceis de manter. Para testar seu **RepresentanteController**, faça uma requisição GET no **Insomnia** usando a URL **[http://localhost:](http://localhost:)<porta_da_app>/api/representante** para listar todos os representantes ou **/api/representante/{id}** para um representante específico, e analise os resultados JSON retornados.

## 2.5 Rotas e Anotações

O mecanismo de rotas em ASP.NET Core é responsável por mapear as requisições HTTP aos métodos correspondentes nos controllers. As rotas são

definidas usando a anotação **[Route]** no nível da classe (para definir a base da rota) e podem ser refinadas usando a mesma anotação ou variações dela no nível do método para especificar rotas mais detalhadas.

- **Rota Base:** Como visto, a rota base é geralmente definida no controller e utiliza o nome do controller como parte do caminho da URL. Isso é feito para agrupar todas as ações relacionadas a um recurso específico sob uma única base de URI, o que é uma prática recomendada em design de API RESTful.
- **Rota de Ação:** No nível do método, a rota pode ser especificada para indicar a ação específica sendo realizada. Por exemplo, métodos que acessam recursos específicos podem ter rotas como [HttpGet("{id}")], onde id é um parâmetro de rota. Isso permite que o ASP.NET Core direcione requisições específicas para métodos específicos baseados na URL acessada. Essas ferramentas de roteamento e anotações ajudam a garantir que as APIs
sejam fáceis de entender e utilizar, tanto para desenvolvedores que as mantêm quanto para os clientes que as consomem. Além disso, o uso adequado desses recursos promove a criação de APIs que são seguras, escaláveis e conformes aos princípios RESTful. Já as anotações são ferramentas poderosas que auxiliam no roteamento de dados entre as requisições HTTP e os métodos dos controllers. Elas definem claramente como os dados devem ser lidos das requisições, simplificando o mapeamento de dados e ajudando a manter a clareza e a eficiência do código. Aqui estão algumas das anotações de roteamento de dados mais comuns utilizadas em controllers de API:

- **[FromBody]:** Esta anotação é usada para indicar que um parâmetro do método deve ser deserializado a partir do corpo da requisição HTTP. É comum em métodos POST e PUT, onde o corpo da requisição contém um modelo de dados JSON ou XML que precisa ser convertido para um tipo de objeto .NET. Por exemplo, ao criar um novo recurso, o objeto enviado pelo cliente é extraído do corpo da requisição.
- [**FromQuery]:** Usada para especificar que um parâmetro do método deve ser obtido a partir dos parâmetros de consulta (query string) da URL. Isso é

útil para métodos GET, onde os filtros ou configurações podem ser passados diretamente na URL. Por exemplo, parâmetros como ?page=2&limit=10 podem ser mapeados diretamente para parâmetros do método que controlam a paginação.

- **[FromRoute]:** Esta anotação é aplicada para indicar que um parâmetro do método deve ser preenchido com um valor de uma variável de rota. Em rotas definidas com placeholders, como [HttpGet("{id}")], o id pode ser extraído diretamente da URL e passado ao método correspondente como um parâmetro.
- **[FromHeader]:** Permite que um parâmetro do método seja preenchido com um valor de um cabeçalho HTTP da requisição. Isso pode ser útil para ler informações específicas que não fazem parte do corpo ou da URL, como tokens de autenticação ou informações de configuração específicas do cliente.
- **[FromForm]:** Utilizada para extrair valores de um formulário enviado via requisição POST. É típica em cenários onde o conteúdo do formulário é codificado como application/x-www-form-urlencoded e os dados do formulário precisam ser mapeados para os parâmetros do método. Essas anotações fornecem um controle granular sobre a forma como os dados
são recebidos nos métodos do controller, permitindo que os desenvolvedores configurem precisamente a origem dos dados e como eles devem ser processados. O uso apropriado dessas anotações ajuda a reduzir a complexidade do código, evita erros comuns de manipulação de dados e garante que os dados sejam recebidos de maneira segura e eficiente. Além disso, contribuem para a manutenção dos princípios RESTful ao facilitar a clareza na comunicação entre o cliente e o servidor.

## 2.6 Interface Uniforme

A interface uniforme é um princípio central do estilo arquitetural REST, que garante um método padronizado para interagir com uma Web API. Este conceito implica no uso de HTTP Status Codes para comunicar claramente o resultado de operações HTTP, possibilitando que diferentes clientes — sejam eles serviços, aplicações ou usuários finais — interpretem as respostas de maneira consistente e previsível. Em ASP.NET Core, a interface uniforme é implementada através do uso de tipos de retorno como **ActionResult<T>**, que facilita a criação de respostas HTTP padronizadas, utilizando um conjunto de métodos auxiliares fornecidos pelo framework. Vamos explorar isso usando exemplos de métodos do nosso **RepresentanteController** apresentados anteriormente no código-fonte “Métodos de consulta de Representantes”.

Nesses métodos, utilizamos **ActionResult<T>** para encapsular os dados de retorno juntamente com os códigos de status HTTP. Os métodos **Ok()** e **NotFound()** são exemplos de métodos auxiliares que simplificam o retorno de respostas:

- **Ok():** Retorna o status HTTP 200 (OK), indicando que a operação foi bem- sucedida e os dados são retornados no corpo da resposta.
- **NotFound():** Retorna o status HTTP 404 (Not Found), utilizado para indicar que o recurso solicitado não foi encontrado. Além dos métodos GET exemplificados, outros verbos HTTP podem ser
implementados seguindo o mesmo padrão de interface uniforme:

- **POST:** Utilizado para criar recursos. Um retorno comum para este método é CreatedAtAction(), que retorna o status HTTP 201 (Created) e geralmente inclui um URI para o recurso recém-criado no cabeçalho 'Location'.
- **PUT:** Empregado para atualizar recursos existentes. Comum retornar NoContent() (HTTP 204), indicando que a operação foi bem-sucedida, mas não há nenhum conteúdo para retornar.

- **DELETE:** Usado para remover recursos. Semelhante ao PUT, pode-se retornar NoContent() ou, em alguns casos, Ok() se desejar confirmar a exclusão com uma mensagem ou status. Implementar uma interface uniforme em **APIs REST** utilizando ASP.NET Core
não só reforça a conformidade com os princípios **RESTful** mas também aprimora a interação entre o cliente e o servidor, oferecendo uma comunicação clara e padronizada através dos status de respostas HTTP. Este método assegura uma melhor manutenção, escalabilidade e compreensibilidade da API.

## 2.7 Requisições POST

O método POST é amplamente utilizado em APIs RESTful para criar recursos. Ele recebe dados no corpo da requisição, comumente anotado com **[FromBody]**, indicando que os parâmetros devem ser desserializados diretamente do corpo da requisição recebida. Essa anotação é essencial para garantir que o ASP.NET Core interprete corretamente os dados de entrada como sendo parte do corpo da requisição HTTP.

No método POST do **RepresentanteController**, os dados do representante são recebidos como um **RepresentanteViewModel**. Estes são então mapeados para um modelo de domínio **RepresentanteModel** através do **AutoMapper**, e o serviço correspondente é chamado para criar efetivamente o representante no sistema. Veja o código-fonte “Método de criação de Representante”: **[HttpPost]** public ActionResult Post**([FromBody] RepresentanteViewModel** **viewModel)** { var representante = _mapper.Map<RepresentanteModel>(viewModel); _service.CriarRepresentante(representante); return **CreatedAtAction(nameof(Get), new { id =** **representante.RepresentanteId }, viewModel);** } Código-fonte 3 – Métodos de criação de Representantes

Fonte: Elaborado pelo autor (2024)

Após a criação do representante, o método retorna uma resposta usando **CreatedAtAction**. Este método é uma forma poderosa de indicar que um recurso foi criado com sucesso, retornando um status **HTTP 201 (Created).** Ele também adiciona um cabeçalho 'Location' à resposta, que contém a URI do novo recurso criado, facilitando que o cliente acesse diretamente o novo recurso se necessário.

Embora o código fornecido anteriormente não implemente explicitamente uma resposta para falhas, é prática comum retornar **BadRequest() (HTTP 400)** quando há problemas com os dados fornecidos na requisição, como dados incompletos ou formatados incorretamente. Este tipo de resposta informa ao cliente que houve um erro nos dados enviados e que nenhum recurso foi criado, o código-fonte “Método de criação de Representantes com tratamento de erros” apresenta uma possível abordagem para o retorno de **BadRequest(),** veja: [HttpPost] public ActionResult Post([FromBody] RepresentanteViewModel viewModel) { **if (!ModelState.IsValid) { return BadRequest(ModelState);**

**}**

var representante = _mapper.Map<RepresentanteModel>(viewModel); _service.CriarRepresentante(representante); return CreatedAtAction(nameof(Get), new { id = representante.RepresentanteId }, viewModel); } Código-fonte 4 – Método de criação de Representantes com tratamento de erros

Fonte: Elaborado pelo autor (2024)

Para testar precisamos fazer uma requisição via Insomnia passando dados de um novo representante no body para o controller. Abaixo segue um exemplo de JSON com os dados de um representante para cadastro e a imagem do Insomnia com a configuração da requisição e o sucesso no cadastro do representante.

{ "NomeRepresentante": "Maria Oliveira", "email": "maria.oliveira@email.com", "cpf": "54987609061" } Código-fonte 5 – JSON Cadastro de Representante

Fonte: Elaborado pelo autor (2024)

Figura 11 – Representante cadastro com sucesso

Fonte: Elaborado pelo autor (2024)

Este método POST exemplifica como as operações de criação devem ser tratadas em APIs RESTful, utilizando convenções claras e feedback apropriado ao cliente para facilitar uma integração eficiente e robusta.

**DICA:** Para testar a resposta **BadRequest** da sua API, modifique o conteúdo do **JSON** eliminando um dos campos obrigatórios do representante, como o campo email ou nome. Em seguida, envie novamente a requisição POST. Isso deverá resultar em um retorno do tipo **BadRequest**, indicando que os dados fornecidos são insuficientes ou estão incorretos para o cadastro.

## 2.8 Requisições PUT

O método **PUT** é crucial em APIs RESTful para atualizar recursos existentes. Ele recebe dados no corpo da requisição, geralmente anotado com **[FromBody]**, indicando que os parâmetros devem ser desserializados diretamente do corpo da requisição HTTP. Essa anotação é fundamental para garantir que o ASP.NET Core processe corretamente os dados de entrada como parte do corpo da requisição.

No método **PUT** do **RepresentanteController**, os dados atualizados do representante são recebidos como um **RepresentanteViewModel**. O sistema verifica primeiro se o representante existe. Se não existir, retorna um erro **NotFound()**. Se existir, o sistema mapeia os dados recebidos para o modelo de domínio existente e atualiza o representante no sistema.

## [HttpPut("{id}")]

public ActionResult Put(**int id, [FromBody]** **RepresentanteViewModel viewModel**) { **var representanteExistente =** **_service.ObterRepresentantePorId(id);** if (representanteExistente == null) return **NotFound();**

_mapper.Map(viewModel, representanteExistente); _service.AtualizarRepresentante(representanteExistente); **return NoContent();** } Código-fonte 6 – Métodos de atualização de Representantes

Fonte: Elaborado pelo autor (2024)

Antes de atualizar, o método verifica se o representante especificado existe, retornando **NotFound() (HTTP 404)** se não for encontrado; se existir, os dados do **RepresentanteViewModel** são mapeados para o **RepresentanteModel** existente e atualizados no banco de dados, culminando em uma resposta **NoContent() (HTTP**

**204)** que indica sucesso na atualização sem retornar dados no corpo da resposta. Para testar o método PUT, é necessário enviar uma requisição via ferramenta como o Insomnia ou Postman, passando os dados atualizados de um representante no corpo da requisição para o controller. Abaixo, segue um exemplo de JSON com os dados de um representante para atualização: { "RepresentanteId": 100, "NomeRepresentante": "Maria Oliveira", "email": "maria.oliveira@email.com", "cpf": "54987609061" }
Código-fonte 7 – JSON Atualização de Representante

Fonte: Elaborado pelo autor (2024)

Figura 12 – Representante alterado com sucesso

Fonte: Elaborado pelo autor (2024)

## 2.9 Requisições DELETE

O método **DELETE** é essencial em APIs RESTful para remover recursos existentes. Em contraste com os métodos **POST** e **PUT**, o **DELETE** não tipicamente recebe dados complexos no corpo da requisição, focando-se na identificação do recurso a ser excluído, geralmente especificado através do URI. No método **DELETE** do **RepresentanteController**, o recurso a ser excluído é identificado e passado diretamente ao método como um objeto de modelo. O sistema então procede para remover este recurso do contexto de dados e salvar as alterações, efetivando a remoção. **[HttpDelete("{id}")]** public ActionResult Delete(**int id**) { _service.DeletarRepresentante(id); **return NoContent();** } Código-fonte 8 – Métodos de deleção de Representantes

Fonte: Elaborado pelo autor (2024)

O método **DELETE** do **RepresentanteController** inicia identificando o representante a ser removido através do id fornecido como parâmetro na URL. Após a identificação, o método **DeletarRepresentante(id)** é chamado, responsável por localizar o representante no banco de dados e, caso seja encontrado, proceder com sua remoção. Se a exclusão for realizada com sucesso, o método retorna uma resposta **NoContent() (HTTP 204)**, indicando que a operação foi concluída

eficazmente, mas sem retornar dados no corpo da resposta, em conformidade com as melhores práticas para métodos **DELETE**. É recomendado que o método de serviço **DeletarRepresentante(id)** inclua lógica para verificar se o representante realmente existe antes de tentar excluí-lo. Se o representante não for encontrado, uma resposta adequada **(NotFound HTTP 404)** pode ser retornada para informar ao cliente que o recurso solicitado não foi encontrado. Para testar o método DELETE, uma requisição deve ser enviada via ferramentas como Insomnia ou Postman. A requisição deve especificar o ID do representante a ser removido diretamente na URL. Veja na figura o sucesso de remoção de um representante.

Figura 13 – Representante removido com sucesso

Fonte: Elaborado pelo autor (2024)

Este método **DELETE** exemplifica como as operações de remoção de recursos devem ser administradas em APIs RESTful, adotando convenções claras e práticas de feedback apropriado para garantir uma integração eficaz e segura.

**DICA:** Os controllers adicionais para as funcionalidades de Cliente e Pedido estão disponíveis no projeto no GitHub. Acesse o link para verificar a implementação, que segue uma estrutura similar à do exemplo de Representantes, sem grandes diferenças na forma de implementação.

[https://github.com/FIAP/ON_ESO_DOTNET_API/tree/07-controller-pedido](https://github.com/FIAP/ON_ESO_DOTNET_API/tree/07-controller-pedido)

## 3 SEGURANÇA

## 3.1 Filtros

Os filtros em ASP.NET Core 8 são um recurso poderoso para a manipulação de solicitações HTTP e podem intervir em vários pontos do ciclo de vida de uma solicitação, oferecendo aos desenvolvedores um controle preciso sobre o comportamento de uma aplicação. Os filtros têm um papel crucial no processamento de solicitações HTTP em aplicativos web, tanto em ASP.NET MVC quanto em ASP.NET Core. Eles permitem a execução de lógica antes ou após determinados estágios do processamento de uma solicitação, o que facilita a modificação do comportamento da aplicação em vários pontos do seu ciclo de vida. **Principais tipos de filtros e suas funcionalidades:**

**1) Filtros de Autorização ([Authorize], [AllowAnonymous])** **[Authorize]:** Restringe o acesso a ações ou controladores a usuários
autenticados ou com papéis específicos. **[AllowAnonymous]:** Permite acesso sem restrições, mesmo em áreas protegidas por filtros de autorização.

Utilizados para definir se um usuário tem permissão para acessar uma determinada ação de controlador ou recurso, podendo ser baseados em funções, políticas ou critérios customizados.

**2) Filtros de Exceção ([HandleError], [ExceptionHandler])** **[HandleError]:** Utilizado em ASP.NET MVC para tratar exceções de forma
elegante, permitindo a configuração de páginas de erro específicas. **[ExceptionHandler]:** Em ASP.NET Core, usado para capturar e processar exceções não tratadas ocorridas durante o processamento da ação do controlador.

Esses filtros permitem o log de exceções, notificação de erros aos usuários, ou execução de uma recuperação específica.

## 3) Filtros de Ação ([ActionFilter], [BeforeAfterMethodFilter])

**[ActionFilter]:** Executa lógica antes e depois das ações dos controladores, ideal para validações e modificações de dados de entrada e saída. **[BeforeAfterMethodFilter]:** Exemplo de implementação customizada que pode ser usada para rastrear a execução de métodos específicos dentro de uma ação.

Utilizados para interceptar a execução de ações, permitindo manipulações detalhadas da solicitação.

**4) Filtros de Resultado ([ResultFilter], [AddHeaderAttribute])** **[ResultFilter]:** Modifica ou processa os dados antes de serem enviados ao
cliente. **[AddHeaderAttribute]:** Um filtro customizado para adicionar cabeçalhos HTTP específicos à resposta. Esses filtros são úteis para formatar respostas, aplicar compressão ou cache e outras manipulações antes do envio ao cliente.

**5) Filtros de Recurso ([ResourceFilter], [RequestCultureFilter])** **[ResourceFilter]:** Opera antes e depois do processamento da solicitação por
outros filtros, útil para manipulação de cabeçalhos HTTP e contexto de solicitação.

**[RequestCultureFilter]:** Customizado para alterar a cultura da solicitação, útil em aplicações multilíngues. Operam em um nível mais abrangente, impactando o ciclo completo da solicitação. Os filtros em .NET são instrumentos flexíveis e extensíveis que podem ser utilizados para uma variedade de propósitos, desde segurança e tratamento de exceções até a customização de respostas e manipulação de solicitações. A habilidade em implementar e combinar diferentes tipos de filtros é fundamental para o desenvolvimento de aplicações web robustas, seguras e eficientes em .NET Core 8.

## 3.2 Autenticação

A autenticação em APIs e integrações em .NET é crucial para garantir que apenas usuários autorizados possam acessar recursos e realizar ações. Existem várias maneiras de implementar a autenticação em .NET, cada uma com suas próprias vantagens e casos de uso específicos. Vou explicar algumas das técnicas mais comuns: **Autenticação baseada em token (Token-based Authentication):** Nesse método de autenticação em .NET, após uma autenticação bem- sucedida, um token é gerado e enviado ao cliente, que deve incluí-lo em cada solicitação subsequente para se autenticar. Um dos protocolos mais comuns para implementar esse método é o OAuth 2.0, e no contexto do .NET, bibliotecas como IdentityServer são frequentemente utilizadas para facilitar a implementação do OAuth

2.0.
## Autenticação de API chave (API Key Authentication):

Neste método de autenticação, cada solicitação à API é acompanhada por uma chave de API única, que é utilizada para identificar e autenticar o cliente. Essa abordagem é simples e eficaz para controlar o acesso à API, embora não ofereça granularidade em termos de permissões de usuário. Para implementar esse sistema, é possível fazê-lo manualmente ou utilizar serviços especializados, como o Azure API Management. **Autenticação baseada em cookies:** Neste método de autenticação, após um login bem-sucedido, um cookie de autenticação é enviado ao cliente, que deve incluí-lo em cada solicitação subsequente. O servidor, então, valida esse cookie para verificar a identidade do usuário. No ASP.NET, é possível implementar essa abordagem utilizando o sistema de autenticação Forms Authentication ou ASP.NET Core Identity.

## Autenticação baseada em JWT (JSON Web Tokens):

JWT, que é um formato compacto e autocontido, permite a transmissão segura de informações entre partes na forma de um objeto JSON. Após o login, o servidor gera um token JWT, assinado digitalmente, que contém informações sobre o usuário. Esse token é então enviado ao cliente, que o inclui em todas as solicitações

subsequentes. O servidor, por sua vez, valida e decodifica o token para autenticar o usuário e autorizar o acesso aos recursos desejados. Independentemente do método de autenticação escolhido, é vital garantir a segurança na transmissão das informações de autenticação, como o uso de HTTPS, e seguir as melhores práticas de segurança, incluindo o hashing de senhas. Além disso, aspectos como o gerenciamento de sessões e a renovação e revogação de tokens são cruciais para a segurança contínua das aplicações. Uma vez estabelecida uma autenticação robusta, o próximo passo é considerar a implementação de estratégias de autorização, que determinarão o que o usuário autenticado está permitido fazer dentro do sistema.

## 3.3 Autorização

Autorização em APIs e integrações em .NET é crucial para garantir que apenas usuários ou sistemas autorizados possam acessar recursos específicos ou executar ações determinadas. Este processo é vital para a segurança da aplicação, assegurando que informações sensíveis sejam acessíveis somente por usuários permitidos e que operações críticas sejam realizadas de forma segura. A seguir, detalharemos algumas técnicas comuns de autorização no contexto de .NET.

Controle de Acesso Baseado em Função (Role-Based Access Control-RBAC): No RBAC, o acesso é determinado pelas funções atribuídas aos usuários. Usando o ASP.NET ou ASP.NET Core Identity, você pode definir roles e atribuí-las aos usuários. Após a autenticação, é possível verificar as roles do usuário para decidir se ele pode acessar um recurso específico. As roles são frequentemente usadas em conjunto com claims, que são afirmações sobre o usuário (como nome, e-mail, e role), permitindo uma verificação de autorização mais detalhada e flexível baseada nas características específicas do usuário. Controle de Acesso Baseado em Política (Policy-Based Access Control): Este modelo permite definir políticas detalhadas que estabelecem as condições sob as quais os usuários podem acessar recursos ou executar ações. No ASP.NET Core, a biblioteca de autorização baseada em políticas utiliza expressões fluentes para criar

políticas que podem considerar múltiplos critérios, como a identidade do usuário e as propriedades dos recursos, oferecendo uma flexibilidade superior ao RBAC. Atributos de Autorização: No ASP.NET MVC e ASP.NET Core MVC, atributos de autorização como [Authorize] podem ser usados para restringir o acesso a controladores ou ações específicas. Esses atributos podem ser configurados para utilizar informações do usuário, como roles e claims, para determinar o acesso baseado em condições específicas. Autorização Baseada em Token: Em estratégias que utilizam tokens, como JWT, é possível incluir claims de autorização, como roles e permissões específicas, diretamente no token. Isso permite que o servidor verifique essas informações ao decodificar o token e faça as devidas verificações de autorização. Autorização Dinâmica: Em cenários onde as permissões podem variar de acordo com fatores dinâmicos, como o estado de um recurso ou relações entre entidades, pode-se implementar lógica de autorização personalizada que considere esses elementos antes de conceder ou negar acesso. Ao implementar a autorização em .NET, é essencial considerar a granularidade das permissões e as necessidades específicas de segurança e conformidade da aplicação. Além disso, testes rigorosos são indispensáveis para assegurar que as regras de autorização sejam aplicadas corretamente e para prevenir brechas que possam permitir acesso não autorizado a recursos protegidos.

## 3.4 Autenticando o usuário

Para fortalecer a segurança da nossa aplicação, implementaremos uma camada de autenticação e autorização utilizando tokens **JWT (JSON Web Tokens)**. Esse método é amplamente reconhecido por sua eficácia na segurança de interfaces de programação de aplicações (APIs) e serviços web. Nossa implementação utilizará a biblioteca **Microsoft.AspNetCore.Authentication.JwtBearer**, especificamente projetada para trabalhar com tokens JWT no ambiente .NET. Vamos detalhar os passos para configurar essa abordagem:

**1) Instalação da Biblioteca:** Primeiramente, é necessário instalar a biblioteca Microsoft.AspNetCore.Authentication.JwtBearer. Esta pode ser adicionada

ao projeto via NuGet, o gerenciador de pacotes do .NET, assegurando que tenhamos todas as funcionalidades necessárias para trabalhar com autenticação JWT.

**2) Configuração do Serviço de Autenticação:** No arquivo de configuração da aplicação (Program.cs), adicionamos a autenticação JWT como o método padrão para autenticar e desafiar os usuários. O código-fonte “Configurando a autenticação” apresenta como deve ficar nosso código.
... using Microsoft.AspNetCore.Authentication.JwtBearer;

## #region Banco de dados

#region Repositorios

#region Services

#region AutoMapper

## #region Autenticação builder.Services.AddAuthentication(options =>

## { options.DefaultAuthenticateScheme =

## JwtBearerDefaults.AuthenticationScheme;

**options.DefaultChallengeScheme =** **JwtBearerDefaults.AuthenticationScheme;** **})** **.AddJwtBearer(options =>** **{ options.TokenValidationParameters = new**

## TokenValidationParameters

**{** **ValidateIssuerSigningKey = true,** **IssuerSigningKey = new** **SymmetricSecurityKey(Encoding.UTF8.GetBytes("f+ujXAKHk00L5jlM** **Xo2XhAWawsOoihNP1OiAM25lLSO57+X7uBMQgwPju6yzyePi")),** **ValidateIssuer = false,** **ValidateAudience = false** **};** **});** **#endregion**

builder.Services.AddControllers();

... Código-fonte 9 – Configurando a autenticação

Fonte: Elaborado pelo autor (2024)

Entendendo o código: DefaultAuthenticateScheme e DefaultChallengeScheme: Configuramos o esquema padrão de autenticação e desafio para usar o JwtBearerDefaults.AuthenticationScheme, indicando que o método de autenticação baseado em portador de JWT será o utilizado.

- **Configurações do Token JWT:** Dentro do método AddJwtBearer, definimos os parâmetros para a validação do token JWT:
- **ValidateIssuerSigningKey:** Habilita a validação da chave que assina o token, crucial para a segurança para evitar tokens forjados.
- **IssuerSigningKey:** Define a chave utilizada para assinar o token. É essencial que essa chave seja forte e segura para prevenir ataques de decifração.
- **ValidateIssuer:** Desativado neste contexto, significando que o emissor do token não será validado.
- **ValidateAudience:** Também desativado, indicando que a audiência do token, ou seja, a quem o token se destina, não será validada. Essa configuração garante que nossa aplicação esteja preparada para
autenticar solicitações usando tokens JWT, proporcionando uma camada robusta de segurança que valida a integridade e a autenticidade dos tokens recebidos antes de conceder acesso aos recursos da aplicação. Esse processo é essencial para garantir que apenas usuários autorizados possam acessar funcionalidades sensíveis e dados críticos. Para validar nossa implementação de autenticação, faremos uma modificação no **RepresentanteController** adicionando a anotação [Authorize] ao nível da classe. Essa anotação garantirá que todos os métodos dentro do controller exijam autenticação. Após esta alteração, testaremos a autenticação acessando um dos métodos do controller por meio de uma ferramenta como o Insomnia. Se a requisição

resultar em um status de **401 (Unauthorized)**, isso indica que o mecanismo de autenticação está funcionando corretamente e está sendo efetivamente aplicado ao controller, pois a tentativa de acesso sem as credenciais adequadas está sendo corretamente bloqueada. Abaixo segue o código-fonte de exemplo do **RepresentanteController** e a figura que apresenta o resultado da validação de acesso ao controller. ...

namespace Fiap.Web.Alunos.Controllers { [ApiController] [Route("api/[controller]")] **[Authorize]** public class RepresentanteController : ControllerBase { private readonly IRepresentanteService _service; private readonly IMapper _mapper; ... Código-fonte 10 – Autorização no Controller de Representante

Fonte: Elaborado pelo autor (2024)

Figura 14 – Acesso sem autorização

Fonte: Elaborado pelo autor (2024)

Confirmamos que não temos autorização para acessar o controller, mas como então configuramos a autorização? Primeiramente, precisamos estabelecer um mecanismo de autenticação. Vamos começar criando uma classe de modelo chamada **UserModel**, que representará nosso usuário. Importante destacar que adicionaremos uma propriedade “Role” a essa classe, que será crucial para a gestão de permissões. Após definir o modelo do usuário, criaremos uma classe de serviço, chamada **AuthService**, que simulará a busca e a autenticação do usuário em nossa base de dados.

O próximo passo envolve a criação do **AuthController**, que fará a chamada ao **AuthService**, validará o usuário e, se a validação for bem-sucedida, gerará o token JWT com os dados do usuário obtido. Esse token será então enviado ao cliente, que deverá utilizá-lo em solicitações subsequentes aos endpoints para confirmar sua autorização. O token deve ser incluído no cabeçalho das requisições como um**'Bearer** **Token'**. Para garantir que nossos serviços possam ser gerenciados corretamente, é essencial que **AuthService** implemente uma interface e seja registrada para injeção de dependência no arquivo **Program.cs**. Isso assegura que todas as classes de serviço no projeto possam ser facilmente gerenciadas e injetadas onde forem necessárias. namespace Fiap.Web.Alunos.Models { public class UserModel { public int UserId { get; set; } public string Username { get; set; } public string Password { get; set; } // Em produção, nunca armazene senhas em texto claro. **public string? Role { get; set; }** } } Código-fonte 11 – Classe UsuarioModel

Fonte: Elaborado pelo autor (2024)

using Fiap.Web.Alunos.Models;

namespace Fiap.Api.Alunos.Services { public interface IAuthService { **UserModel Authenticate(string username, string password);**

} } Código-fonte 12 – Interface de Serviço de Autenticação

Fonte: Elaborado pelo autor (2024)

using Fiap.Api.Alunos.Services; using Fiap.Web.Alunos.Models;

namespace Fiap.Web.Alunos.Services { public class AuthService : IAuthService { private List<UserModel> _users = new List<UserModel> { new UserModel { UserId = 1, Username = "operador01", Password = "pass123", Role = "operador" }, new UserModel { UserId = 2, Username = "analista01", Password = "pass123", Role = "analista" }, new UserModel { UserId = 3, Username = "gerente01", Password = "pass123", Role = "gerente" }, new UserModel { UserId = 4, Username = "operador02", Password = "pass123", Role = "operador" }, new UserModel { UserId = 5, Username = "analista02", Password = "pass123", Role = "analista" }, new UserModel { UserId = 6, Username = "gerente02", Password = "pass123", Role = "gerente" }, new UserModel { UserId = 7, Username = "operador03", Password = "pass123", Role = "operador" } };

## public UserModel Authenticate(string username, string password)

## { // Aqui você normalmente faria a verificação de senha de forma segura

## return _users.FirstOrDefault(u => u.Username == username && u.Password == password);

**}** } } Código-fonte 13 – Classe de Serviço de Autenticação

Fonte: Elaborado pelo autor (2024)

using Fiap.Web.Alunos.Models; using Fiap.Web.Alunos.Services; using Microsoft.AspNetCore.Mvc; using Microsoft.IdentityModel.Tokens; using System.IdentityModel.Tokens.Jwt; using System.Security.Claims; using System.Text;

namespace Fiap.Web.Alunos.Controllers { [Route("api/[controller]")] [ApiController] public class AuthController : ControllerBase { private readonly AuthService _authService;

public AuthController() { _authService = new AuthService(); // Em um cenário real, isso deve ser injetado via DI }

[HttpPost("login")] public IActionResult Login([FromBody] UserModel user) { var authenticatedUser = _authService.Authenticate(user.Username, user.Password); if (authenticatedUser == null) { return Unauthorized(); }

## var token = GenerateJwtToken(authenticatedUser);

return Ok(new { **Token = token**}); }

## private string GenerateJwtToken(UserModel user) {

## byte[] secret =

## Encoding.ASCII.GetBytes("f+ujXAKHk00L5jlMXo2XhAWawsOoihNP1OiA

## M25lLSO57+X7uBMQgwPju6yzyePi");

## var securityKey = new

## SymmetricSecurityKey(secret);

## var credentials = new

## SigningCredentials(securityKey,

## SecurityAlgorithms.HmacSha256);

## JwtSecurityTokenHandler jwtSecurityTokenHandler = new JwtSecurityTokenHandler();

## SecurityTokenDescriptor securityTokenDescriptor = new SecurityTokenDescriptor()

**{** **Subject = new** **System.Security.Claims.ClaimsIdentity(new Claim[]** **{ new Claim(ClaimTypes.Name,**

## user.Username), new Claim(ClaimTypes.Role, user.Role),

**new Claim(ClaimTypes.Hash,** **Guid.NewGuid().ToString())** **}),** **Expires = DateTime.UtcNow.AddMinutes(5),** **Issuer = "fiap",** **SigningCredentials = new SigningCredentials( new SymmetricSecurityKey(secret),**

## SecurityAlgorithms.HmacSha256Signature)

**};**

## SecurityToken securityToken = jwtSecurityTokenHandler.CreateToken(securityTokenDescriptor);

**return new** **JwtSecurityTokenHandler().WriteToken(securityToken);** **}** } } Código-fonte 14 – Controller para efetuar autenticação

Fonte: Elaborado pelo autor (2024)

O método **GenerateJwtToken** no **AuthController** é responsável por criar um token JWT (JSON Web Token) para um usuário autenticado, garantindo que ele possa ser identificado e autorizado em solicitações subsequentes ao sistema. Vamos detalhar os passos e componentes chave utilizados neste método: **Geração da Chave de Segurança e Credenciais de Assinatura**: O token JWT é protegido por uma chave secreta, que é usada para assinar o token. No código, essa chave é convertida em bytes e depois usada para criar um **SymmetricSecurityKey**. Essa chave simétrica é utilizada juntamente com o algoritmo **HmacSha256** para configurar as credenciais de assinatura (**SigningCredentials**). Este processo garante que o token não possa ser modificado ou forjado sem a chave secreta correspondente.

**Configuração do Token JWT:** O **JwtSecurityTokenHandler** é usado para manipular o token. Para criar o token, é configurado um **SecurityTokenDescriptor**, que inclui: **Subject (Assunto):** Representa a identidade do usuário no token e é construída usando uma coleção de **Claim**. No exemplo, o nome do usuário (**ClaimTypes.Name**) e sua função (**ClaimTypes.Role**) são incluídos como **claims**, além de um hash único (**ClaimTypes.Hash**) que pode ser usado como identificador de sessão ou similar. **Expires (Expiração):** Define o tempo de vida do token, neste caso, cinco minutos após sua criação. **Issuer (Emissor):** Identifica quem emitiu o token, aqui indicado como "fiap". **SigningCredentials (Credenciais de Assinatura):** As credenciais de assinatura configuradas anteriormente são aplicadas aqui para garantir que o token seja devidamente assinado. **Criação e Retorno do Token:** O **jwtSecurityTokenHandler** cria o token com base nas configurações do **securityTokenDescriptor**. Uma vez que o token é criado, ele é convertido em uma string utilizando **WriteToken(securityToken)**. Este token é então retornado pela função. Este token gerado será então utilizado pelo cliente em solicitações subsequentes para autenticação e autorização, sendo enviado tipicamente no cabeçalho **Authorization** das requisições HTTP como um **"Bearer Token"**. Isso permite que o servidor verifique rapidamente a validade e as permissões do usuário sem necessidade de reautenticá-lo a cada requisição, otimizando tanto a segurança quanto a performance da aplicação. Para testar nossa implementação, você deverá efetuar uma requisição **POST** ao **AuthController**. Utilize a URL [https://localhost:](https://localhost:)<sua_porta>/api/Auth/login e o **JSON** fornecido abaixo para obter um token. Você pode visualizar o processo na figura "Obtendo token de usuário autenticado".

{ "username": "analista01", "password": "pass123" } Código-fonte 15 – JSON para Autenticação

Fonte: Elaborado pelo autor (2024)

Figura 15 – Obtendo token de usuário autenticado

Fonte: Elaborado pelo autor (2024)

Copie o conteúdo retornando na propriedade token do **AuthController**. Em seguida, usando o aplicativo **Insomnia**, vá até a configuração de requisição. Acesse o menu **Auth** e selecione a opção **Bearer Token**. Cole o conteúdo do token obtido na autenticação na caixa de texto **Token**. Observe as figuras a seguir:

Figura 16 – Menu de configuração do Bearer Token

Fonte: Elaborado pelo autor (2024)

Figura 17 – Header de autenticação preenchido com Token

Fonte: Elaborado pelo autor (2024)

A figura acima exibe a requisição já preenchida com o token no formato **Bearer**, mostrando o resultado de sucesso na execução. Isso contrasta com a primeira tentativa, que resultou em um erro de falta de autorização (**401 Unauthorized**).

## 3.5 Autorizando o acesso do usuário

Lembra-se da propriedade Role que adicionamos na classe UserModel? Destacamos sua importância anteriormente, mencionando que ela seria adicionada como uma claim no token de autenticação. Essa propriedade é crucial pois define o nível de acesso do usuário, servindo como nossa principal referência para autorização. Até aqui, entendemos seu papel. Agora, precisamos especificar quais níveis de acesso estão autorizados a acessar e executar cada funcionalidade específica. Para ilustrar isso na prática, o quadro "Permissões de acesso a representantes" estabelece as regras de acesso para cada método do controller. Confira a seguir:

|Método|Verbo|Role|
|---|---|---|
|Get|[HttpGet]|operador, analista, gerente|
|Get(int id)|[HttpGet("{id}")]|analista, gerente|
|Post|[HttpPost]|gerente, analista|
|Put|[HttpPut("{id}")]|gerente|
|Delete|[HttpDelete("{id}")] Quadro 1 – Permissões de acesso a representantes Fonte: Elaborado pelo autor (2024)|gerente|

Para aplicar regras de acesso aos métodos dos controllers, utilizaremos novamente a anotação **[Authorize].** Desta vez, no entanto, aplicaremos essa anotação individualmente a cada método, incluindo um parâmetro chamado Role em sua definição para especificar o nível de acesso necessário. O código-fonte "Autorização no nível de ação do controller" ilustra como essa implementação deve ser feita no nosso controller de representantes.

...

namespace Fiap.Web.Alunos.Controllers { [ApiController] [Route("api/[controller]")] **[Authorize]** public class RepresentanteController : ControllerBase { ...

[HttpGet] **[Authorize(Roles = "operador,analista,gerente")]** public ActionResult<IEnumerable<RepresentanteViewModel>> Get() ...

[HttpGet("{id}")] **[Authorize(Roles = "analista,gerente")]** public ActionResult<RepresentanteViewModel> Get(int id) ...

[HttpPost] **[Authorize(Roles = "gerente,analista")]** public ActionResult Post([FromBody] RepresentanteViewModel viewModel) …

[HttpPut("{id}")] **[Authorize(Roles = "gerente")]** public ActionResult Put( …

[HttpDelete("{id}")] **[Authorize(Roles = "gerente")]** public ActionResult Delete(int id) ... } } Código-fonte 16 – Autorização no nível de ação do controller

Fonte: Elaborado pelo autor (2024)

Como testar? As figuras a seguir apresentarão duas requisições feitas pelo mesmo usuário a métodos diferentes, resultando em respostas distintas: uma bem-

sucedida e outra com a mensagem de erro **403 (Forbidden – Proibido)**. Inicialmente, realizarei o procedimento de login com um usuário da lista do **AuthService** que possui a role de operador. Com o token de autenticação deste usuário, farei uma requisição para o método **Get()**, que deverá responder com o código **200 – OK**. Em seguida, farei uma requisição para o método **Get(int id)**, que resultará em um erro **403 – Forbidden**. Este teste demonstrará como funciona a autorização e o uso das roles: enquanto o método **Get()** permite acesso a todos os usuários autenticados, independentemente de seu papel, o método **Get(int id)** é restrito apenas a usuários com as roles de analista ou gerente. Assim, quando um operador tenta acessar o **Get(int id)**, ele recebe uma mensagem de acesso proibido **(403 – Forbidden)**.

Figura 18 – Autorizado com sucesso

Fonte: Elaborado pelo autor (2024)

Figura 19 – Sem autorização de acesso

Fonte: Elaborado pelo autor (2024)

A segurança em aplicações .NET Core, particularmente em ambientes web e API, é um aspecto fundamental que abrange diversas técnicas e estratégias para proteger dados e funcionalidades críticas. Entre estas técnicas, os filtros

desempenham um papel crucial ao permitirem intervenções precisas em vários estágios do ciclo de vida de uma solicitação HTTP, oferecendo aos desenvolvedores controle robusto sobre a operação e a segurança da aplicação. Desde a autenticação, que assegura que somente usuários autorizados possam acessar recursos específicos, até a autorização que define e verifica os níveis de acesso de um usuário a determinadas funcionalidades, cada componente é vital para a segurança integral da aplicação. Dentro deste contexto, os filtros de ASP.NET Core oferecem uma gama de funcionalidades, como o controle de acesso baseado em roles e permissões, tratamento elegante de exceções, e manipulação detalhada de respostas e solicitações, todos cruciais para o desenvolvimento de soluções web seguras e eficientes. Implementar e entender corretamente essas capacidades não só ajuda em cumprir requisitos técnicos e de negócios, mas também assegura que a aplicação possa resistir a tentativas de violação e abuso, garantindo que a integridade e a confidencialidade dos dados dos usuários sejam mantidas em todos os momentos. Em suma, o domínio das técnicas de segurança em .NET Core é um componente indispensável na caixa de ferramentas de qualquer desenvolvedor que busque excelência e confiança em suas aplicações.

**IMPORTANTE:** Link da solução implementada até o momento para download no GITHUB: [https://github.com/FIAP/ON_ESO_DOTNET_API/tree/08-autenticao-](https://github.com/FIAP/ON_ESO_DOTNET_API/tree/08-autenticao-) autorizacao

## 4 TUNNING DE API

Tuning de API é um processo de ajuste e otimização para melhorar o desempenho, a escalabilidade, a segurança e a usabilidade de uma API. Isso envolve fazer melhorias no tempo de resposta da API, lidar com uma grande quantidade de solicitações simultâneas, implementar medidas de segurança como autenticação e criptografia, monitorar as atividades da API para identificar problemas e fornecer documentação clara e uma interface de usuário intuitiva para facilitar o uso.

## 4.1 Paginação

No desenvolvimento de APIs e integrações usando .NET, a paginação é uma técnica crucial para otimizar tanto o desempenho quanto a eficiência. Especialmente em contextos em que grandes volumes de dados são manipulados, a paginação divide os resultados em partes menores, facilitando tanto a transmissão quanto o processamento. **Benefícios da paginação:** Redução de carga no servidor: Com a paginação, apenas uma fração dos dados é processada e transmitida por vez, diminuindo o uso de recursos.

Melhora na experiência do usuário: Ao limitar o número de itens por página, facilita-se o manuseio e a visualização dos dados no lado do cliente, evitando lentidão e possíveis timeouts. Parâmetros essenciais de paginação:

- **page:** Define o número da página atual.
- **pageSize:** Especifica o número máximo de itens por página. Parâmetros adicionais podem incluir filtros e opções de ordenação para maior
controle sobre os dados exibidos. Implementação no lado do servidor: Utilizando ASP.NET Web API ou ASP.NET Core, os parâmetros de paginação facilitam a consulta apenas dos dados necessários. Métodos de extensão como Skip() e Take() podem ser aplicados em consultas LINQ

para efetuar a paginação diretamente no banco de dados. É crucial também manejar casos de borda, como números de páginas negativas ou tamanhos de página não permitidos. Inclusão de metadados de paginação: Para melhorar a integração cliente- servidor, é recomendável incluir metadados de paginação na resposta da API. Esses dados podem incluir o total de itens, o número total de páginas, e o número da página atual, geralmente encapsulados em um objeto JSON. Ao implementar paginação em APIs .NET, é importante considerar aspectos como desempenho, escalabilidade e usabilidade. Testar a API com diferentes tamanhos de conjuntos de dados e verificar a funcionalidade da paginação são passos essenciais para garantir uma experiência suave e eficaz para o usuário.

## 4.1.1 Implementação de paginação

No projeto atual, estamos explorando duas abordagens de paginação no contexto da funcionalidade de clientes. Essas implementações ocorrem principalmente na camada de **Repository**, onde a lógica de paginação é aplicada. A camada **ViewModel** é responsável por formatar a saída dos dados paginados, apresentando informações dos clientes e links para navegação entre páginas. Segue o código-fonte das duas abordagens de paginação implementadas no repositório **ClienteRepository**: public IEnumerable<ClienteModel> GetAll(**int page, int size**) { return _context.Clientes.Include(c => c.Representante) **.Skip( (page -1) * page )** **.Take( size )** .AsNoTracking() .ToList(); }

public IEnumerable<ClienteModel> GetAllReference(**int** **lastReference**, int size) { var clientes = _context.Clientes.Include(_ => _.Representante) **.Where(c => c.ClienteId > lastReference)**

## .OrderBy( c => c.ClienteId)

## .Take(size)

.AsNoTracking() .ToList();

return clientes; } Código-fonte 17 – Páginação CienteRepository

Fonte: Elaborado pelo autor (2024)

**Implementações de paginação tradicional:** Esta abordagem utiliza os métodos **Skip()** e **Take()** para selecionar uma página específica de dados. O método **GetAll(int page, int size**) recebe o número da página e a quantidade de itens desejados, calculando o offset inicial com **(page - 1) * page**.

- **Vantagens:** Simples e direta, ideal para sistemas onde a consistência dos dados entre páginas é menos crítica. Facilita a navegação para qualquer página diretamente.
- **Desvantagens:** Suscetível a problemas como duplicação ou omissão de registros se os dados forem alterados entre as requisições de paginação (por exemplo, novos registros adicionados ou existentes deletados).
- **Paginação por Referência**: Nesta abordagem, o ID do último cliente visualizado é usado como referência para buscar o próximo conjunto de dados. Este método, **GetAllReference(int lastReference, int size)**, é útil para evitar problemas de paginação quando novos dados são adicionados ou removidos durante a navegação do usuário.
- **Vantagens:** Mais robusta em ambientes onde os dados mudam frequentemente. Reduz o risco de duplicação ou perda de dados entre páginas, pois a consulta sempre se baseia no último registro apresentado, não no número da página.
- **Desvantagens:** Não permite acesso direto a uma página específica, pois depende do ID do último cliente visualizado para a consulta seguinte. Cada método de paginação oferece benefícios dependendo do contexto de uso
específico e das necessidades do sistema, com a paginação tradicional sendo

preferível para dados estáticos e a paginação por referência ideal para ambientes com dados voláteis. A seguir, o código-fonte das classes **ViewModel** para uma exibição adequada da lista de clientes, bem como o código do **ClienteController**, que inclui os métodos Get configurado para aceitarem parâmetros de navegação.

**IMPORTANTE:** Como nosso controller deve ter apenas um método GET, é necessário validar as abordagens de paginação de forma sequencial. Primeiro, execute o método com os parâmetros de número da página e quantidade. Após a validação, comente este trecho do código, remova o comentário de código da segunda abordagem e proceda com a validação.

using Fiap.Web.Alunos.Models; using Fiap.Web.Alunos.ViewModel;

namespace Fiap.Api.Alunos.ViewModel { public class ClientePaginacaoViewModel { public IEnumerable<ClienteViewModel> Clientes { get; set; } public int CurrentPage { get; set; } public int PageSize { get; set; } public bool HasPreviousPage => CurrentPage > 1; public bool HasNextPage => Clientes.Count() == PageSize; **public string PreviousPageUrl => HasPreviousPage ?** **$"/Cliente?pagina={CurrentPage -1}&tamanho={PageSize}" : "";** **public string NextPageUrl => HasNextPage ?** **$"/Cliente?pagina={CurrentPage + 1}&tamanho={PageSize}" : "";** }

public class ClientePaginacaoReferenciaViewModel {

public IEnumerable<ClienteViewModel> Clientes { get; set; } public int PageSize { get; set; } public int Ref { get; set; } public int NextRef { get; set; } **public string PreviousPageUrl =>** **$"/Cliente?referencia={Ref}&tamanho={PageSize}";** **public string NextPageUrl => (Ref < NextRef) ?** **$"/Cliente?referencia={NextRef}&tamanho={PageSize}" : "";** }

} Código-fonte 18 – ViewModel para paginação de clientes

Fonte: Elaborado pelo autor (2024)

[HttpGet] public ActionResult<IEnumerable<ClientePaginacaoViewModel>> Get**([FromQuery] int pagina = 1, [FromQuery] int tamanho = 10**) { var clientes = _service.ListarClientes(pagina, tamanho); **var viewModelList =** **_mapper.Map<IEnumerable<ClienteViewModel>>(clientes);** **var viewModel = new ClientePaginacaoViewModel** **{** **Clientes = viewModelList,** **CurrentPage = pagina,** **PageSize = tamanho** **};** return Ok(**viewModel**); }

//[HttpGet] //public ActionResult<IEnumerable<ClientePaginacaoReferenciaViewModel> > Get(**[FromQuery] int referencia = 0, [FromQuery] int tamanho** **= 10**) //{ // var clientes = _service.ListarClientesUltimaReferencia(referencia, tamanho); // var viewModelList = _mapper.Map<IEnumerable<ClienteViewModel>>(clientes); **// var viewModel = new ClientePaginacaoReferenciaViewModel** **// {** **// Clientes = viewModelList,** **// PageSize = tamanho,** **// Ref = referencia,** **// NextRef = viewModelList.Last().ClienteId** **// };** // return Ok(viewModel); //} Código-fonte 19 – Controller paginação de clientes

Fonte: Elaborado pelo autor (2024)

Figura 20 – Paginação tradicional

Fonte: Elaborado pelo autor (2024)

Figura 21 – Paginação por referência

Fonte: Elaborado pelo autor (2024)

**IMPORTANTE:** Link da solução implementada até o momento para download no GITHUB: [https://github.com/FIAP/ON_ESO_DOTNET_API/tree/09-paginacao](https://github.com/FIAP/ON_ESO_DOTNET_API/tree/09-paginacao)

## 4.2 Versionamento

Versionamento de API é o processo de gerenciamento de mudanças em uma API ao longo do tempo, garantindo a compatibilidade com versões anteriores e fornecendo uma maneira consistente para os clientes consumirem e migrarem para novas versões. No contexto de tuning de API em .NET, o versionamento é uma prática importante para garantir a estabilidade e a evolução controlada da sua API. Vou explicar detalhadamente como implementar o versionamento de API em .NET:

**1) Versionamento na URL** Uma abordagem comum é incluir o número da versão na URL da API. Por
exemplo: **/api/v1/resource** e **/api/v2/resource**. Você pode usar roteamento para direcionar solicitações para controladores correspondentes com base na versão especificada na URL.

**2) Versionamento por cabeçalho** Outra técnica é permitir que os clientes especifiquem a versão desejada da API
por meio de um cabeçalho HTTP personalizado, como **X-API-Version**. Isso permite uma URL mais limpa e simplifica a implementação, mas pode ser menos intuitivo para os desenvolvedores.

## 3) Versionamento por conteúdo

Às vezes, o versionamento pode ser feito com base no formato ou conteúdo da solicitação ou resposta. Por exemplo, você pode oferecer suporte a diferentes formatos de resposta ou estruturas de dados para diferentes versões da API.

**4) Versionamento semântico** O versionamento semântico segue um esquema de numeração específico (por
exemplo, MAJOR.MINOR.PATCH) para indicar mudanças significativas, adições de recursos e correções de bugs. Isso permite que os consumidores da API compreendam rapidamente o impacto das mudanças em uma nova versão.

## 5) Migração e Depreciação

Quando uma nova versão é introduzida, é importante comunicar claramente aos clientes as mudanças e fornecer orientações sobre como migrar para a nova

versão. Às vezes, é necessário manter versões antigas da API por um período de tempo para permitir que os clientes façam a transição de maneira suave. Durante esse período, você pode marcar versões antigas como depreciadas e fornecer um plano para descontinuá-las eventualmente.

**6) Teste de Compatibilidade** Ao introduzir uma nova versão da API, é fundamental testar a compatibilidade
com clientes existentes para garantir que as mudanças não quebrem a funcionalidade existente. Isso pode envolver testes de regressão automatizados e a colaboração com os desenvolvedores dos clientes para validar a integração.

## 4.2.1 Versionando nossa API

Para exemplificar um caso prático de versionamento, utilizaremos o exemplo de paginação discutido anteriormente. Inicialmente, na nossa versão 1, implementamos um método para listar clientes sem paginação. Com o passar dos meses, percebemos um significativo aumento na nossa base de clientes, o que impactou negativamente o desempenho da API. Diante disso, decidimos criar uma nova versão que incluiria a opção de paginação nas buscas.

Ao planejar a substituição desse recurso na API, identificamos um desafio: um aplicativo relacionado já estava disponível na loja com 1000 downloads, sendo que mais de 80% desses usuários possuem uma versão antiga do app e costumam demorar cerca de quatro meses para realizar atualizações. Portanto, precisaríamos manter o endpoint de clientes original ativo para atender a esses usuários, além de disponibilizar a nova versão para os novos usuários e sistemas que demandam a funcionalidade de paginação. Em resumo, manteremos a versão 1 da API sem paginação e introduziremos a versão 2 com paginação implementada, garantindo assim a continuidade do serviço para todos os usuários durante a transição. Para implementar esse mecanismo vamos precisar de duas bibliotecas instaladas no projeto, são elas:

**Asp.Versioning.Http** e **Asp.Versioning.Mvc.ApiExplorer**

Após instalar as bibliotecas necessárias, é importante configurar a aplicação para suportar o versionamento de APIs. O código-fonte “Configurando versionamento de API” apresenta a nova versão do Program.cs: ... **using Asp.Versioning;**

#region Banco de dados

#region Repositorios

#region Services

#region AutoMapper

#region Autenticação

## #region versionamento builder.Services.AddApiVersioning(options =>

## { options.DefaultApiVersion = new ApiVersion(1);

## options.ReportApiVersions = true; options.AssumeDefaultVersionWhenUnspecified = true; options.ApiVersionReader = ApiVersionReader.Combine( new UrlSegmentApiVersionReader(),

**new HeaderApiVersionReader("X-Api-Version"));** **}).AddApiExplorer(options =>** **{ options.GroupNameFormat = "'v'V";**

## options.SubstituteApiVersionInUrl = true;});

## builder.Services.AddEndpointsApiExplorer(); builder.Services.AddSwaggerGen(); #endregion

var app = builder.Build(); ... Código-fonte 20 – Configurando versionamento de API

Fonte: Elaborado pelo autor (2024)

Após configurar a aplicação, é necessário ajustar o controller para adotar o padrão de versionamento, especificando as versões que ele suporta e configurando

seus métodos correspondentes. O código-fonte “Versionamento do Cliente Controller” ilustra a implementação do versionamento no ClienteController.

using Fiap.Web.Alunos.ViewModel; using Fiap.Web.Alunos.Models; using Fiap.Web.Alunos.Services; using Microsoft.AspNetCore.Mvc; using AutoMapper; using Fiap.Api.Alunos.ViewModel; **using Asp.Versioning;**

namespace Fiap.Web.Alunos.Controllers { **[ApiVersion(1, Deprecated = true)]** **[ApiVersion(2)]** [ApiController] **[Route("api/v{v:apiVersion}/[controller]")]** public class ClienteController : ControllerBase { private readonly IClienteService _service; private readonly IMapper _mapper;

public ClienteController(IClienteService service, IMapper mapper) { _service = service; _mapper = mapper; }

## [MapToApiVersion(1)]

[HttpGet] public ActionResult<IEnumerable<ClienteViewModel>> Get() { var clientes = _service.ListarClientes(); var viewModelList = _mapper.Map<IEnumerable<ClienteViewModel>>(clientes); return Ok(viewModelList); }

## [MapToApiVersion(2)]

[HttpGet] public ActionResult<IEnumerable<ClientePaginacaoViewModel>> Get([FromQuery] int pagina = 1, [FromQuery] int tamanho = 10) {

var clientes = _service.ListarClientes(pagina, tamanho); var viewModelList = _mapper.Map<IEnumerable<ClienteViewModel>>(clientes);

var viewModel = new ClientePaginacaoViewModel { Clientes = viewModelList, CurrentPage = pagina, PageSize = tamanho };

return Ok(viewModel); }

...

} } Código-fonte 21 – Versionamento do Cliente Controller

Fonte: Elaborado pelo autor (2024)

O versionamento da API é feito através das anotações **[ApiVersion("x.x")]** e **[MapToApiVersion("x.x")].** A anotação **[ApiVersion]** declara as versões suportadas pelo controller, enquanto **[MapToApiVersion]** associa um método específico a uma versão da API. Por exemplo, o método Get para a versão 1.0 não inclui paginação, enquanto na versão 2.0, a paginação é implementada.

**IMPORTANTE:** Com o versionamento implementado, é necessário que os usuários especifiquem a versão da API na URL de requisição, como v1 ou v2, conforme definido na rota **[Route("api/v{version:apiVersion}/[controller]")]**. Essa abordagem garante que diferentes versões da API possam coexistir e serem mantidas simultaneamente, proporcionando flexibilidade e controle sobre como as funcionalidades são expostas aos usuários da API.

Para exemplificar o uso do endpoint de cliente em diferentes versões, vejamos como você pode interagir com cada uma delas utilizando URLs específicas para as versões v1 e v2.

## 4.3 Documentação (Swagger/Openapi)

A documentação é um aspecto de uma API, pois fornece informações detalhadas sobre como consumir e interagir com sua API de forma eficaz. Uma ferramenta comumente usada para documentação de API é o Swagger, que agora faz parte do **OpenAPI Specification**.

O Swagger/OpenAPI é uma especificação para descrever e documentar APIs RESTful de maneira padronizada e legível por máquina. Ele define um formato de documento JSON ou YAML que descreve os endpoints da API, parâmetros de solicitação, respostas esperadas, esquemas de dados, etc.O ASP.NET Core inclui integração nativa com o Swagger/OpenAPI, facilitando a geração automática da documentação da API. No ASP.NET Core, você pode adicionar o pacote NuGet **Swashbuckle.AspNetCore** para habilitar o suporte ao Swagger/OpenAPI em sua aplicação. Ao desenvolver nossa aplicação, optamos por habilitar o suporte ao Open API através da opção "**Enable Open API Support**", que automaticamente integra o Swagger ao projeto. No entanto, enfrentamos um desafio: o Swagger, devido a uma limitação, não consegue reconhecer e manejar corretamente o versionamento de APIs, o que impede a apresentação adequada da documentação para diferentes versões da API. Para resolver isso, vamos implementar algumas modificações essenciais no projeto para assegurar que o versionamento seja adequadamente refletido no Swagger. O primeiro passo envolve a criação de duas classes, **SwaggerDefaultValues** e **ConfigureSwaggerOptions**, que serão alocadas no arquivo **SwaggerConfig.cs** na raiz do projeto. Em seguida, ajustaremos a configuração de versionamento no arquivo **Program.cs** e modificaremos a configuração do Swagger no método **UseSwaggerUI** para adequar à documentação das diferentes versões. Abaixo, apresentamos os códigos-fontes necessários para essas alterações:

using Asp.Versioning.ApiExplorer; using Microsoft.AspNetCore.Mvc.ApiExplorer; using Microsoft.Extensions.Options; using Microsoft.OpenApi.Models; using Swashbuckle.AspNetCore.SwaggerGen; using System.Text.Json;

namespace Fiap.Api.Alunos { public class SwaggerDefaultValues : IOperationFilter { public void Apply(OpenApiOperation operation, OperationFilterContext context) { var apiDescription = context.ApiDescription;

operation.Deprecated |= apiDescription.IsDeprecated();

foreach (var responseType in context.ApiDescription.SupportedResponseTypes) { var responseKey = responseType.IsDefaultResponse ? "default" : responseType.StatusCode.ToString(); var response = operation.Responses[responseKey];

foreach (var contentType in response.Content.Keys) { if (!responseType.ApiResponseFormats.Any(x => x.MediaType == contentType)) { response.Content.Remove(contentType); } } }

if (operation.Parameters == null) { return; }

foreach (var parameter in operation.Parameters) { var description = apiDescription.ParameterDescriptions

.First(p =>

p.Name == parameter.Name);
parameter.Description ??= description.ModelMetadata?.Description;

if (parameter.Schema.Default == null && description.DefaultValue != null) { var json = JsonSerializer.Serialize( description.DefaultValue, description.ModelMetadata.ModelType); parameter.Schema.Default = OpenApiAnyFactory.CreateFromJson(json); }

parameter.Required |= description.IsRequired; } } }

public class ConfigureSwaggerOptions : IConfigureOptions<SwaggerGenOptions> { private readonly IApiVersionDescriptionProvider provider;

public ConfigureSwaggerOptions(IApiVersionDescriptionProvider provider) => this.provider = provider;

public void Configure(SwaggerGenOptions options) { foreach (var description in provider.ApiVersionDescriptions) { options.SwaggerDoc( description.GroupName, new OpenApiInfo() { Title = "Example API", Description = "An example API", Version = description.ApiVersion.ToString(), }); } } } }

Código-fonte 22 – SwaggerConfig.cs

Fonte: Elaborado pelo autor (2024)

... using Asp.Versioning;

## #region Banco de dados

#region Repositorios

#region Services

#region AutoMapper

#region Autenticação

**#region versionamento** builder.Services.AddApiVersioning(options => { options.DefaultApiVersion = new ApiVersion(1); options.ReportApiVersions = true; options.AssumeDefaultVersionWhenUnspecified = true; options.ApiVersionReader = ApiVersionReader.Combine( new UrlSegmentApiVersionReader(), new HeaderApiVersionReader("X-Api-Version")); }).AddApiExplorer(options => { options.GroupNameFormat = "'v'V"; options.SubstituteApiVersionInUrl = true; });

## builder.Services.AddTransient<IConfigureOptions<SwaggerG enOptions>, ConfigureSwaggerOptions>();

## builder.Services.AddSwaggerGen(options => options.OperationFilter<SwaggerDefaultValues>());

**#endregion**

var app = builder.Build();

## // Configure the HTTP request pipeline. if (app.Environment.IsDevelopment()) { app.UseSwagger();

## app.UseSwaggerUI(options => { foreach (var description in

**app.DescribeApiVersions())**

**{ options.SwaggerEndpoint(**

**$"/swagger/{description.GroupName}/swagger.json", description.GroupName);**

## }});}

app.UseHttpsRedirection();

app.UseAuthorization();

app.MapControllers();

app.Run();

Código-fonte 23 – Configurando Swagger

Fonte: Elaborado pelo autor (2024)

Agora execute o projeto e na tela do navegador que abre automaticamente é possível mudar a versão, além de no visual ficar fácil de entender recursos que foram descontinuados em uma versão e outra. As figuras abaixo apresentam o funcionamento do Swagger e os detalhes de descontinuação de alguns recursos, veja:

Figura 22 – Swagger V1

Fonte: Elaborado pelo autor (2024)

Figura 23 – Swagger V2

Fonte: Elaborado pelo autor (2024)

**IMPORTANTE:** Link da solução implementada até o momento para download no GitHub: [https://github.com/FIAP/ON_ESO_DOTNET_API/tree/10-versionamento](https://github.com/FIAP/ON_ESO_DOTNET_API/tree/10-versionamento)

## CONCLUSÃO

Ao concluirmos a exploração sobre APIs e integrações no contexto do .NET, abordamos desde conceitos fundamentais até aspectos avançados como paginação e versionamento. Neste percurso, aprimoramos o entendimento sobre como estruturar, otimizar e manter APIs robustas e eficientes. Discutimos técnicas essenciais para a eficiência das APIs, com foco em como gerenciar grandes volumes de dados e adaptar-se às mudanças sem interromper os serviços existentes.

Abordamos as limitações e soluções para integrar o Swagger com APIs versionadas, garantindo uma documentação clara e útil para os desenvolvedores. Fornecemos exemplos detalhados de implementação, usando ASP.NET Core, que ilustram a criação e manutenção de endpoints, além de destacar práticas recomendadas. O desenvolvimento e manutenção de APIs eficazes no .NET requerem uma compreensão profunda das ferramentas e técnicas disponíveis, bem como uma constante adaptação às melhores práticas e novas tecnologias. A habilidade de documentar, versionar e otimizar APIs não só melhora a experiência do desenvolvedor, mas também assegura a escalabilidade e sustentabilidade de aplicações em ambientes corporativos dinâmicos. Continuar a explorar novas ferramentas e metodologias em APIs pode enriquecer ainda mais nossas habilidades e eficácia no desenvolvimento. Experimentar com outras formas de documentação e monitoramento de APIs, como Postman e Prometheus, pode oferecer insights adicionais e melhorias operacionais. Ao avançarmos, o foco em segurança, desempenho e experiência do usuário deve permanecer no centro de nossas práticas de desenvolvimento, assegurando que nossas soluções sejam não apenas funcionais, mas também seguras e agradáveis para os usuários finais.

## REFERÊNCIAS

ARORAA, Gaurav; DASH, Tadit. **Building RESTful Web Services with .NET Core.** Massachusetts: O'Reilly Media, 2018. DE SANCTIS, Valerio. **Building Web APIs with ASP.NET Core [Book]**. Massachusetts: O'Reilly Media, 2023. DE SANCTIS, Valerio**. Building Web APIs with ASP.NET Core**. Nova York: Manning Publications, 2023. FAGERBERG, J. **ASP.NET Core MVC For Beginners: How to Build a website.** Independently published, 2018. FREEMAN A. **Pro ASP.NET Core MVC 2**. Pune: Apress, 2017. LOCK, Andrew. **ASP.NET Core in Action, Third Edition**. Nova York: Manning Publications, 2023. MICROSOFT. **Documentação oficial do ASP.NET Core MVC**. Disponível em: [https://docs.microsoft.com/en-us/aspnet/core/mvc](https://docs.microsoft.com/en-us/aspnet/core/mvc) Acesso em: 26 nov. 2025. MICROSOFT. **Introdução ao ASP.NET Core**. Disponível em: [https://learn.microsoft.com/pt-br/aspnet/core/getting-started/?view=aspnetcore-](https://learn.microsoft.com/pt-br/aspnet/core/getting-started/?view=aspnetcore-)

8.0&tabs=windows. Acesso em: 26 nov. 2025. MICROSOFT. **Microsserviços do .NET: Arquitetura de aplicativos .NET em** **contêineres.**2024. Disponível em: Microsserviços do .NET. Arquitetura de aplicativos .NET em contêineres | Microsoft Learn. Acesso em: 26 nov. 2025. MICROSOFT. **Tutoriais e artigos do site oficial do ASP.NET Core**. Disponível em: [https://dotnet.microsoft.com/apps/aspnet/web-apps](https://dotnet.microsoft.com/apps/aspnet/web-apps). Acesso em: 26 nov. 2025. PRICE, M. J. C# 12 and .NET 8 - Modern Cross-Platform Development Fundamentals. Birmingham: Packt Publishing, 2023. RYAN. **ASP.NET Core Web API-The Book**. Birmingham: Packt Publishing, 2024. SIÉCOLA, P. **Web Services REST com ASP.NET Web API e Windows Azure**. São Paulo: Casa do Código, 2016.