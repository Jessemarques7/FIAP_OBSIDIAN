Serviços

## AGORA É HORA DE CONSOLIDAR OS CONHECIMENTOS

# SERVIÇOS

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

Serviços

### LISTA DE FIGURAS

Figura 1 – As camadas no modelo OSI/ISO e no modelo TCP/IP............................ 6

Figura 2 – Interação entre um *smartphone* e um *web server* utilizando o protocolo

HTTP......................................................................................................................... 8

Figura 3 – Envio de um *e-mail* utilizando o protocolo SMTP e o recebimento

utilizando POP3......................................................................................................... 9

Figura 4 – Transações entre cliente e servidor utilizando os protocolos HTTP/1.1 e

HTTP/2...................................................................................................................... 14

Figura 5 – Acesso a um servidor *web* do Google por meio do endereço IP

216.58.202.14 ........................................................................................................... 17
Figura 6 – Representação da estrutura hierárquica do DNS.................................... 19

Figura 7 – Funcionamento do serviço DNS.............................................................. 24

Figura 8 – Representação da transferência de arquivos via FTP............................. 26

Figura 9 – Representação do Serviço FTP............................................................... 27

Figura 10 – Representação de uma rede VPN com tunelamento *LAN to LAN*......... 30

Figura 11 – Representação de uma rede VPN com tunelamento *Client to LAN*...... 31

Serviços

### LISTA DE TABELAS

Tabela 1 – Relação de portas da camada de transporte e serviços da camada de

aplicação................................................................................................................... 11

Tabela 2 – *Top-level-domains*................................................................................... 20

Serviços

### SUMÁRIO

1 SERVIÇOS............................................................................................................. 5

1.1 Histórico .............................................................................................................. 5
1.2 A camada de aplicação rede............................................................................... 7
1.3 Protocolos de aplicação...................................................................................... 7
1.4 Hospedagem: Clientes e Servidores................................................................... 9
1.4.1 A comunicação pela rede................................................................................. 9
1.5 O serviço WWW.................................................................................................. 11
1.6 O protocolo HTTP ............................................................................................... 13
1.7 Formato de mensagens HTTP............................................................................ 15
1.8 Serviços de DNS e DDNS................................................................................... 16
1.9 Os componentes do DNS.................................................................................... 19
1.9.1 Funcionamento das pesquisas do DNS........................................................... 22
2 DDS DINÂMICO (DDNS)....................................................................................... 25

2.1 O serviço de transferência de arquivos (FTP)..................................................... 26
2.2 Protocolo FTP ..................................................................................................... 27
2.3 O serviço VPN..................................................................................................... 27
2.4 Tunelamento ....................................................................................................... 29
2.5 Motivações para a utilização de VPN.................................................................. 31
CONSIDERAÇÕES FINAIS...................................................................................... 33
REFERÊNCIAS......................................................................................................... 34
GLOSSÁRIO............................................................................................................. 35

Serviços

### 1 SERVIÇOS

Os serviços são a ‘razão de ser’ das redes de comunicação. São exemplos de serviços da Internet: *e-mail*, WWW (*World Wide Web*), troca de mensagens instantâneas e transferência de arquivo. Caso não existisse a possibilidade de se criar algum serviço útil, não haveria necessidade de se projetar protocolos de comunicação para sustentá-la. Desde o surgimento das redes de comunicação, em especial, a Internet, muitos serviços engenhosos em rede foram desenvolvidos. E continuam sendo desenvolvidos ou aprimorados! Os serviços de rede em um *host* podem se comunicar com aplicativos e serviços em execução em outro *host* na rede de comunicação. Você já parou para pensar como esses dados são comunicados por meio da Internet de forma eficiente? Esse capítulo aborda os principais serviços disponíveis em redes de comunicação de dados e o seu funcionamento.

### 1.1 Histórico

No início, há mais de 40 anos, os serviços nas redes de comunicação eram compostos por aplicações baseadas em texto. Apesar de muito básicas quando comparadas aos serviços multimídia que temos hoje, se tornaram populares na década de 1980, inclusive o acesso remoto a computadores (serviço de Telnet), o correio eletrônico (serviço de *e-mail*), a transferência de arquivos (serviço de FTP), e os grupos de discussão e bate-papo (serviços de *chats*). Porém, foi na década de 1990, que os serviços baseados em aplicações multimídia se tornaram populares e impulsionaram o interesse dos usuários pela utilização da Internet. Entre esses serviços multimídia foram destaque a WWW, a telefonia por Internet, a videoconferência e o áudio e vídeo sob demanda. Na arquitetura das redes de comunicação, os serviços estão estruturados nas camadas superiores. Na arquitetura de comunicação TCP/IP, as camadas mais inferiores têm a função de transmitir os dados enviados pelos serviços disponíveis na camada de aplicação de maneira confiável, mas não fornecem serviços diretos aos usuários. Já a camada de aplicação fornece diretamente estes serviços e, sendo assim, a camada de aplicação é “a razão de ser de uma rede de computadores”. Na

Serviços

arquitetura TCP/IP não há as camadas de seção e apresentação existentes na arquitetura OSI/ISO que, na maioria das aplicações, são pouco usadas. Essas duas camadas estão incluídas na camada de aplicação, como apresentado na figura “As camadas no modelo OSI/ISO e no modelo TCP/IP”.

Figura 1 – As camadas no modelo OSI/ISO e no modelo TCP/IP

Fonte: Elaborado pelo autor (2019)

Camada de aplicação é um termo utilizado para designar uma camada de abstração que engloba protocolos responsáveis por serviços que realizam a comunicação fim a fim entre aplicações. No modelo OSI/ISO é a sétima camada e é responsável por prover serviços para aplicações. Com isso, a camada de aplicação separa a existência de comunicação em rede entre processos de diferentes computadores. Também é a camada número quatro do modelo TCP/IP que engloba também as camadas de apresentação e sessão do modelo OSI. Entre os protocolos que possibilitam a implementação de serviços na camada de aplicação estão o HTTP, DNS, FTP, VPN e o SMTP. Como nas outras camadas, os protocolos da camada de aplicação contam com os protocolos das camadas inferiores para realizar o transporte dos dados pela rede. Ou seja, os dados do protocolo de aplicação são **encapsulados** nos protocolos das camadas inferiores.

Serviços

### 1.2 A camada de aplicação rede

As aplicações de rede da Internet permitem que os usuários possam fazer coisas úteis e interessantes na rede. Sem as aplicações, a Internet não teria sentido. As aplicações de rede são programas que rodam nos *hosts* e se comunicam entre si utilizando a infraestrutura de rede. São programas de aplicação típicos da Internet: o *login* remoto a sistemas (Telnet ou SSH), a transferência de arquivos (FTP), o correio eletrônico (*e-mail*), a WWW (*world wide web*), o bate-papo em rede (*chat*), telefonia na Internet (VoIP), a videoconferência, a execução de áudio e vídeo sob demanda.

Os serviços existentes nas redes de comunicação são implementados por aplicações de rede (*softwares*) que seguem um determinado protocolo de comunicação ou, como dizem no jargão dos sistemas operacionais, processos que se comunicam entre si pela da troca de mensagens por intermédio da rede.

A Internet oferece o suporte para a troca de mensagens entre as aplicações por meio de canais de comunicação lógicos, que são oferecidos pelos protocolos TCP/IP.

### 1.3 Protocolos de aplicação

Além do TCP/IP, cada aplicação utiliza protocolos específicos, chamados protocolos de aplicação, que definem como os processos de aplicação (serviços), rodando em diferentes computadores, trocam mensagens entre si. Em particular, os protocolos de aplicação definem:

- Os tipos de mensagens trocadas, por exemplo, uma mensagem de solicitação, envio de mensagem ou resposta.
- A sintaxe e a semântica das mensagens, definindo os campos de cada mensagem e seu significado.
- As regras que definem quando e como um processo envia ou responde uma mensagem.

Serviços

Os protocolos de aplicação são partes importantes de um serviço em uma rede de comunicação. Por exemplo, a WWW é um serviço na rede de comunicação que permite aos usuários obterem sob demanda “páginas multimídia” disponíveis na Internet. Os componentes do serviço WWW incluem documentos em formato HTML (*HypeTtext Markup Language*), navegadores *web* conhecidos como *web browsers* ou ainda, clientes HTTP (navegadores como o Google Chrome, o Safari ou o Firefox), servidores de páginas *web* (conhecidos como *web server*) ou ainda, sistemas HTTP Server (como o Apache do Linux ou o Microsoft *Internet Information Server*) e o protocolo de aplicação HTTP (*Hipertext Transfer Protocol*). A ilustração da interação entre esses elementos pode ser observada na figura “Interação entre um *smartphone* e um *web server* utilizando o protocolo HTTP”.

Figura 2 – Interação entre um *smartphone* e um *web server* utilizando o protocolo HTTP

Fonte: Elaborado pelo autor (2019)

Da mesma forma, o correio eletrônico (*e-mail*) tem vários componentes, incluindo os servidores que hospedam (*mail server*) as caixas postais dos usuários, os leitores de correio eletrônico que permitem ler e criar mensagens, um padrão que define a estrutura das mensagens eletrônicas, os protocolos de aplicação, cujo principal é o SMTP (*Simple Mail Transfer Protocol*), que definem como as mensagens são trocadas entre os servidores e entre os servidores e os leitores de correio eletrônico.

Serviços

Figura 3 – Envio de um *e-mail* utilizando o protocolo SMTP e o recebimento utilizando POP3

Fonte: Elaborado pelo autor (2019)

### 1.4 Hospedagem: Clientes e Servidores

A comunicação em um serviço (ou uma aplicação) está estruturada tipicamente em duas partes: um lado **cliente** que requisita ou envia uma informação e um lado **servidor** que responde ou armazena a informação. Por exemplo, um navegador *web* implementa o lado cliente do HTTP e um servidor *web*, por exemplo, o Apache executa o lado servidor HTTP, como visto na figura “Interação entre um *smartphone* e um *web* *server* utilizando o protocolo HTTP”.

Para algumas aplicações, um *host* pode implementar ora o lado cliente ora o lado servidor. Por exemplo, considere um acesso remoto utilizando o serviço SSH entre um *host* A e um *host* B. Caso o *host* A inicie a seção SSH, então A é o cliente e B é o servidor. Por outro lado, caso o *host* B inicie a seção, ele será o cliente e A o servidor. Da mesma forma, na aplicação de correio eletrônico: o servidor que envia uma mensagem, implementa o lado cliente do SMTP e o servidor que recebe a mensagem implementa o lado servidor, como ilustrado na figura “Envio de um *e-mail* utilizando o protocolo SMTP e o recebimento utilizando POP3”.

### 1.4.1 A comunicação pela rede

Portanto uma aplicação envolve a comunicação de dois processos pela rede. Os dois processos se comunicam por meio do envio e recebimento de mensagens através mecanismos chamados portas (*sockets*). Os processos assumem que há uma infraestrutura de transporte no outro lado da porta do processo emissor que transportará as mensagens até a porta do processo destino. Esse serviço de

Serviços

transporte está estruturado na camada de transporte, que pode ser observada na figura “As camadas no modelo OSI/ISO e no modelo TCP/IP”. O conceito de portas faz parte da implementação dos protocolos de transporte da Internet TCP e UDP. Em resumo, os protocolos de transporte estabelecem um canal de comunicação lógico para a transferência de mensagens porta a porta entre os processos de aplicação rodando em dois computadores remotos. Internet, Na cada um dos serviços mais conhecidos, utilizam portas padronizadas para seus protocolos. Por exemplo: (a) um serviço *web* instalado em um servidor é originalmente identificado pela porta 80, (b) um serviço de correio eletrônico pode ser acessado em um determinado servidor pela porta 25. A relação das portas mais comumente utilizadas na internet pode ser observada na tabela “Relação de portas da camada de transporte e serviços da camada de aplicação”.

**Porta na camada de Transporte**

20/TCP

21/TCP

22/TCP,UDP 23/TCP,UDP

25/TCP,UDP

53/TCP,UDP 57/TCP 67/UDP 68/UDP 69/UDP 70/TCP 79/TCP 80/TCP 109/TCP 110/TCP

**Serviço na camada de Aplicação** FTP (*File Transfer Protocol*- Protocolo de transferência de arquivo) - Porta de dados do FTP FTP (*File Transfer Protocol*- Protocolo de transferência de arquivo) - Porta do protocolo de transferência de arquivos SSH (*Secure Shell* – *login* remoto seguro) -Usada para *logins* seguros, transferência de arquivos e redirecionamento de porta *Telnet Protocol*- Comunicação de texto sem encriptação SMTP (*Simple Mail Transfer Protocol*- Protocolo simples de envio de *e-mail*) - usada para roteamento de *e-mail* entre servidores (Atualmente, é recomendada a porta 587, conforme o Comitê Gestor da Internet no Brasil CGI.br). DNS (*Domain Name System*- Sistema de nome de domínio) MTP, *Mail Transfer Protocol*(Protocolo de transferência de *e-mail*) BOOTP (*BootStrap Protocol*) *server*; também utilizada por DHCP (Protocolo de configuração dinâmica do *host*) BOOTP *client*, também utilizada por DHCP TFTP (*Trivial File Transfer Protocol*) (Protocolo de transferência de arquivo trivial) Gopher (Protocolo para indexar repositórios) Finger *protocol* (Serviço Finger para informações de contato do usuário) HTTP (*Hypertext Transfer Protocol*- Protocolo de transferência de hipertexto) - usada para transferir páginas WWW POP (*Post Office Protocol*) - Protocolo de correio eletrônico, versão 2 POP3 (*Post Office Protocol version 3*) - Protocolo de correio eletrônico, versão 3

- usada para recebimento de *e-*mail.

Serviços

111/TCP,UDP RPC (Protocolo da chamada de procedimento remoto)

Tabela 1 – Relação de portas da camada de transporte e serviços da camada de aplicação

Fonte: Elaborado pelo autor (2019)

Assim, para que um serviço em um *host* possa enviar uma mensagem ao serviço correspondente em um *host* remoto, ele deve endereçar o serviço remoto que irá receber mensagem. O endereçamento envolve, então, duas partes de informação:

(1) o endereço IP da máquina destino e (2) o número da porta do serviço do lado remoto. Por exemplo, para endereçar o servidor *web* principal da FIAP é preciso fornecer o nome de domínio da máquina responsável por servir as páginas Internet, que será traduzido para seu correspondente endereço IP pelo DNS. Quanto ao número da porta, como algumas aplicações têm o número padronizado, em geral, o agente usuário escolhe o número de porta automaticamente em função da aplicação em uso que, neste caso, será a porta 80 (reservada para o protocolo HTTP).
### 1.5 O serviço WWW

O serviço WWW ou aplicação *web* designa, de forma geral, sistemas projetados para utilização por intermédio de um navegador *web*, por meio de uma rede de comunicação ou aplicativos desenvolvidos utilizando tecnologias web HTML, JavaScript e/ou CSS. Um serviço WWW pode ser executado a partir de um servidor HTTP (Web Host) ou localmente, no próprio *host* do usuário (qualquer dispositivo como um *tablet*, um *notebook* ou um celular).

Uma aplicação *web* é processada em algum servidor *web*, por exemplo, quando você utiliza um navegador *web* para acesso a um *site* de *e-commerce*, a página exibida no navegador é primeiramente processada em um *host* que atua como servidor *web* conectado à Internet, que retorna o processamento das regras de negócio nele contido. Esse é um dos motivos pelo qual, comumente, o serviço é chamado de aplicação *web* e não simplesmente *site web*. A função do servidor *web* é receber uma solicitação (requisição) e devolver (resposta) algo para o solicitante, neste caso, o cliente. A troca de dados na *web* segue um protocolo cliente-servidor denominado HTTP (*Hypertext Transfer Protocol*), que

Serviços

define como as requisições são iniciadas pelo destinatário, geralmente um navegador da *web* e atendidas por um servidor *web*. O protocolo HTTP utiliza um modelo de solicitações e respostas. Uma solicitação ocorre quando o usuário faz uma solicitação HTTP e o servidor *web* devolve uma resposta HTTP, e o browser verifica como tratar esse conteúdo. Se a resposta que vem do servidor for uma página HTML, então é inserido na resposta HTTP. Assim, segundo o protocolo HTTP, por meio do navegador *web*, um usuário solicita um recurso e recebe uma resposta do servidor. A resposta do servidor pode ser uma informação de recurso não encontrado ou o recurso encontrado. O serviço WWW é constituído, então, por uma aplicação de rede que permite aos usuários obterem conteúdos em formato de páginas *web*, sob demanda. Uma página *web* consiste em objetos, os quais podem ser arquivos HTML, imagens JPEG, imagens GIF, *applets* Java, conteúdo com áudio e vídeo, endereçados por um endereço URL (*Universal Resource Locator*). A maioria das páginas *web* consiste em uma página base HTML e várias referências, conhecidas como *hiperlinks*, para outros objetos ou outras páginas. Um endereço URL tem dois componentes: (1) o nome do computador que hospeda as páginas *web* e (2) o nome do objeto e o caminho onde ele está localizado. Por exemplo, para acesso ao conteúdo dos cursos de graduação da FIAP o endereço URL é: [https://www.fiap.com.br/graduacao/](https://www.fiap.com.br/graduacao/)

em que: [https://www.fiap.com.br](https://www.fiap.com.br) é o endereço do servidor, e /graduacao/ especifica o caminho para o objeto solicitado.

**Para você não esquecer**: O navegador *web* é o agente usuário para a aplicação WWW e implementa o lado cliente do protocolo HTTP. Um servidor *web* hospeda as páginas *web*, as quais são acessadas por seu endereço URL. Um servidor *web* instala o lado servidor do protocolo HTTP.

Serviços

### 1.6 O protocolo HTTP

O protocolo HTTP define como os navegadores *web* (clientes) requisitam páginas de servidores Web. Quando um usuário requisita um objeto, por exemplo, clicando em uma referência de uma página *web*, o navegador envia mensagens de requisição HTTP para o servidor *web*. O servidor recebe a requisição e responde com uma mensagem de resposta HTTP que contém os objetos solicitados (figura “Interação entre um *smartphone* e um *web server* utilizando o protocolo HTTP”). Há mais de uma versão do protocolo HTTP implementadas pelos navegadores. São exemplos de versões: HTTP/0.9, HTTP/1.0, HTTP/1.1 e o HTTP/2. Todas as versões usam como protocolo de transporte o protocolo TCP. O HTTP tem sido usado desde o início dos anos 1990. A primeira versão do protocolo, chamada HTTP/0.9, era um protocolo simples para a transferência de dados no formato de texto pela Internet. A versão HTTP/1.0 foi liberada em 1996 com a finalidade de suprir a necessidade de transferir não apenas texto, passando a considerar dados mais ricos, metadados da requisição e resposta e negociação de conteúdo, por exemplo. A terceira versão, 1.1, foi disponibilizada em 1999. Seu lançamento é considerado um marco e define o padrão da Internet. O protocolo HTTP/1.1, além de resolver inúmeras ambiguidades da versão 1.0, inseriu melhorias de desempenho. A partir dos anos 2000, com crescimento do serviço WWW e, consequentemente, da Internet como um todo, a quantidade de dispositivos conectados a ela cresceu exponencialmente. Com o crescimento surgiu a necessidade de melhorias de desempenho. Foi assim que em 2009 nasceu o SPDY, um protocolo criado por engenheiros da Google para melhoria dos problemas de desempenho que ainda persistiam no HTTP/1.1. Observando os resultados, o *HTTP* *Working Group* (HTTP-WG) lançou, em 2015, 16 anos após o lançamento do HTTP/1.1, o HTTP/2. Sem alterar a semântica do protocolo, foram apresentadas as melhorias significativas no desempenho e transporte das informações, além de uma latência menor e maior rendimento. Um resumo da diferença entre o HTTP/1.1 e o HTTP/2 pode ser observado na figura “Transações entre cliente e servidor utilizando os protocolos HTTP/1.1 e HTTP/2”.

Serviços

Figura 4 – Transações entre cliente e servidor utilizando os protocolos HTTP/1.1 e HTTP/2

Fonte: Elaborado pelo autor (2019)

Para requisitar uma página *web*, o cliente HTTP primeiramente abre uma conexão TCP com o servidor por meio da porta configurada, e a porta TCP padrão é a porta 80. Uma vez aberta a conexão TCP, o cliente e o servidor podem trocar mensagens por meio das suas portas de interface. O HTTP/1.1 é um protocolo sequencial, em que o navegador *web* (cliente) estabelece apenas uma conexão TCP, solicita um arquivo, e somente após recebê- lo, solicita o próximo recurso. Caso um arquivo seja muito grande, ou o processamento por parte do servidor for muito lento, pode comprometer o desempenho no carregamento da página no navegador *web*. Para minimizar isso os navegadores normalmente abrem múltiplas conexões, entre seis e oito, por servidor. Já no HTTP/2, uma conexão TCP será persistente e precisará somente de uma solicitação por origem, onde requisições e respostas paralelas poderão requisitar/receber todos os arquivos necessários. Como resultado foi obtida uma redução de latência na rede e uma melhora de desempenho com: (1) redução no consumo de processamento e memória, (2) redução no custo operacional das redes e (3) uma maior capacidade de uso.

Serviços

### 1.7 Formato de mensagens HTTP

O protocolo HTTP é baseado no paradigma pedido/resposta, havendo dois tipos de mensagens: **mensagens de requisição** e **mensagens de resposta**. A **mensagens de requisição** (*request*) tem a seguinte estrutura: GET /diretorio/pagina.html Host: www.fiap.com.br Connection: close User-agent: Mozilla/4.0 Accept-language:pt (extra carriage return, line feed)

A primeira linha apresenta o comando básico para requisição de uma página *web*, seguido pela parte do URL que indica o caminho e o nome do objeto que se deseja (GET /diretorio/pagina.html). As linhas seguintes, chamadas de cabeçalho, são opcionais. A segunda linha (Host: www.fiap.com.br) indica o nome computador em que reside o objeto requisitado; a terceira linha (Connection: close) informa para fechar a conexão após envio da resposta; a quarta linha (User-agent: Mozilla/4.0) indica o tipo do agente usuário utilizado e a linha (Accept- language:pt) indica que o português é a língua preferencial.

Tudo isso é transparente do ponto de vista do usuário, que visualiza apenas o endereço URL que digitou e o resultado apresentado pelo navegador *web* após o recebimento das mensagens de resposta do servidor *web*. As **mensagens de resposta** (*response*) tem a seguinte estrutura: HTTP/1.1 200 OK Connection: close Date: Thu, 06 Dez 2019 12:00:15 GMT Server: Apache/1.3.0 (Unix) Last-Modified: Mon, 22 Jun 2019 09:23:24 GMT Content-Length: 6821 Content-Type: text/html (data data data data data.. .)

Serviços

A resposta tem três partes, uma primeira linha informando o estado (*status*) da solicitação, seis linhas de cabeçalho e os dados que compõe objeto solicitado. A primeira linha indica a versão do protocolo, o código e estado da mensagem (HTTP/1.1 200 OK). A segunda linha (Connection: close) indica que a conexão será encerrada; a quarta linha (Server: Apache/1.3.0 (Unix)) indica o tipo do servidor. A quarta linha indica a data de acesso ao recurso. A quinta linha (Last- Modified: Mon, 22 Jun 2019 09:23:24 GMT) informa a data da última modificação no objeto solicitado, utilizada por servidores *proxy*. A sexta linha (Content-Length: 6821) indica o tamanho do objeto em *bytes* e a última linha (Content-Type: text/html) informa o conteúdo da mensagem. Os dados vêm em seguida.

### 1.8 Serviços de DNS e DDNS

O DNS (abreviatura do inglês *Domain Name System*) é um serviço de resolução de nomes para redes de comunicação que utilizam a arquitetura TCP/IP. E um sistema hierárquico e distribuído de gestão de nomes para computadores, serviços ou qualquer máquina conectada à Internet ou a uma rede privada doméstica. A sua utilização mais frequente do DNS é a tradução de nomes de domínios, que são mais facilmente memorizáveis, para endereço IP (numéricos com 4 *bytes*), necessários à localização e identificação de serviços e dispositivos. Esse processo é denominado: **resolução de nome**. Em virtude do banco de dados de DNS ser distribuído, o seu tamanho é ilimitado e o seu desempenho não se degrada significativamente quando se adicionam mais registros. Por padrão, o DNS usa o protocolo *User Datagram Protocol* (UDP) na camada de transporte, na porta 53, para servir as solicitações e as requisições.

O DNS apresenta uma arquitetura cliente/servidor, podendo envolver vários servidores DNS na resposta a uma consulta. O servidor DNS resolve nomes para os endereços IP e de endereços IP para os nomes respectivos, permitindo a localização de *hosts* em um determinado domínio.

Para entender a importância e funcionamento do DNS: toda comunicação entre *hosts* conectados à internet precisará de um endereço IP para identificar o *host* de

Serviços

origem e um endereço IP para identificar o *host* de destino. Assim, tomando como exemplo o serviço WWW descrito na seção anterior, é possível digitar um endereço IP do serviço *web* que se deseja alcançar diretamente no navegador *web*, como demostrado na figura “Acesso a um servidor *web* do Google por meio do endereço IP

216.58.202.14”. Assim, tomando como exemplo o endereço IP do servidor de destino como sendo 216.58.202.14 é suficiente para que o navegador *web* do cliente estabeleça a conexão com o servidor *web* de destino e carregue o recurso (página *web)* solicitado.
Figura 5 – Acesso a um servidor *web* do Google por meio do endereço IP 216.58.202.14

Fonte: Elaborado pelo autor (2019)
 Porém não seria nada produtivo se os usuários tivessem que decorar, ou mais realisticamente, consultar uma tabela de números IP toda vez que tivessem que acessar um recurso da rede, seja ele uma página *web* ou um recurso de qualquer outro serviço na Internet. Afinal, muita gente nem lembra do seu próprio número de telefone celular, imagine números IP como seria. Por exemplo, você digita [http://www.fiap.com.br/graduação](http://www.fiap.com.br/graduação) para acessar o *site* da graduação da FIAP, sem ter que se preocupar e nem saber qual o número IP do servidor onde está hospedado o site da FIAP. É muito mais fácil e intuitivo memorizar o endereço www.fiap.com.br que um endereço IP de 4 *bytes*.

Serviços

Entretanto, o endereço [http://www.fiap.com.br/graduação](http://www.fiap.com.br/graduação) precisará ser traduzido para o endereço IP correspondente ao servidor *web* que hospeda os recursos *web* associados para que seja possível estabelecer a comunicação. Mais uma vez, para que haja comunicação entre dois *hosts* na Internet será sempre necessário o endereço IP do *host* de origem e endereço IP do *host* de destino!

Dessa forma, ao se digitar o nome de endereço (URL) [http://www.fiap.com.br/graduação](http://www.fiap.com.br/graduação) em um navegador *web*, o protocolo TCP/IP precisará "descobrir" (o termo técnico é resolver o nome) qual o número IP está associado com o endereço (nome) digitado. Caso não seja possível "descobrir" o número IP associado ao nome, não será possível acessar o recurso desejado. E neste momento que o protocolo TCP/IP faz uso do serviço DNS, cujo papel DNS é "descobrir", ou usando o termo técnico, "resolver" um determinado nome para um endereço IP, por exemplo, resolver o nome www.google.com.br para o endereço IP 216.58.202.14. Resolver um nome significa, então, descobrir e retornar o número IP associado a esse nome. Em termos mais simples, o DNS é um serviço de resolução de nomes, ou seja, quando o usuário tenta acessar um determinado recurso da rede usando o nome de um determinado servidor, o DNS será acionado pelo protocolo TCP/IP e será o responsável por localizar e retornar o número IP associado com o nome utilizado. O DNS pode ser visto, então, como um grande banco de dados distribuído em milhares de servidores DNS no mundo inteiro. Além desse grande banco de dados distribuído em vários servidores DNS, o DNS também possui um conjunto de serviços e funcionalidades, que permitem a pesquisa neste banco de dados. Por exemplo, quando se tenta o acesso a uma pasta compartilhada chamada docs, em um servidor chamado srv-files01.fiap.com.br, usando o caminho \\srv- files01.fiap.com.br\docs, o DNS precisa encontrar o número IP associado com o nome srv-files01.fiap.com.br. Caso a etapa de tradução de nomes para endereço IP falhe, a comunicação não será estabelecida e não será possível o acesso a pasta compartilhada docs.

Serviços

Ao se tentar o acesso a um determinado recurso usando o nome de um servidor, será necessário que o programa Cliente pergunte a algum servidor com possua o serviço DNS ativo algo como:

"DNS, você sabe qual o endereço IP associado com o nome X?".

Ao receber a consulta, o serviço DNS irá pesquisa em sua base de dados ou enviará a pesquisa para outros servidores DNS (dependendo de como foram feitas as configurações do servidor DNS). Uma vez encontrado o número IP, o DNS retornará esse número IP para o programa cliente:

"Este é o número IP associado com o nome X."

### 1.9 Os componentes do DNS

O serviço DNS é baseado em conceitos tais como: espaço de nomes e árvore de domínios. Por exemplo, o espaço de nomes da Internet é hierárquico, baseado no DNS. Para entender melhor estes conceitos, observe o diagrama da figura “Representação da estrutura hierárquica do DNS”:

Figura 6 – Representação da estrutura hierárquica do DNS

Fonte: Elaborado pelo autor (2019)

Serviços

A figura representa uma visão simplificada da estrutura do DNS definida para a Internet. O principal domínio, o domínio root, o domínio de mais alto nível foi nomeado como sendo um ponto (.). No segundo nível foram definidos os chamados "Top-level-domains". Estes domínios são bastante conhecidos, sendo os principais descritos na Tabela “*Top-level-domains”*:

|Top-level-domain|Descrição|
|---|---|
|Com|Organizações comerciais|
|Gov|Organizações governamentais|
|Edu|Instituições educacionais|
|Org|Organizações não comerciais|
|Net|Diversos|
|Mil|Instituições militares|

Tabela 2 – *Top-level-domains*

Fonte: Elaborado pelo autor (2019)

Continuando, observe novamente a figura "Representação da estrutura hierárquica do DNS”, você vai perceber que a estrutura hierárquica continua aumentando. Por exemplo, dentro do domínio **.com**, são criados subdomínios para cada país. Por exemplo: .**br** para o Brasil (.com.br), **.fr** para a França (.com.fr), **uk** para o Reino Unido (.com.uk) e assim por diante. Observe que o nome completo de um domínio é o nome do próprio domínio e mais os nomes dos domínios acima dele, no caminho até chegar ao domínio **root** que é o ponto.

Na figura “Representação da estrutura hierárquica do DNS”, a representação alcança o domínio de uma empresa chamada ABC, que foi registrada no subdomínio (.com.br), ou seja: **abc.com.br**. Este é o domínio DNS da empresa ABC e todos os equipamentos da rede da empresa abc.com.br, farão parte deste domínio. Por exemplo, considere o servidor configurado com o nome de host WWW. O nome completo deste servidor será **www.abc.com.br**, ou seja, é com este nome que ele poderá ser localizado na Internet. O nome completo do servidor com nome de host FTP será: **ftp.abc.com.br**, ou seja, é com este nome que ele poderá ser acessado através da Internet. No banco de dados do DNS é que ficará gravada a informação de

Serviços

qual o endereço IP está associado com www.abc.com.br, qual o endereço IP está associado com ftp.abc.com.br e assim por diante. O nome completo de um computador da rede é conhecido como FQDN -*Full* *Qualifided Domain Name*. Por exemplo ftp.fiap.com.br é um FQDN. ftp (a primeira parte do nome) é o nome de serviço do *host* e o restante representa o domínio DNS no qual está o computador. A união do nome de serviço do host com o nome de domínio é que forma o FQDN. Internamente, a empresa abc.fiap.com.br poderia criar subdomínios, por exemplo: vestibular.fiap.com.br, suporte.fiap.com.br, pesquisa.fiap.com.br e assim por diante. Dentro de cada um destes subdomínios poderia haver servidores e computadores, como por exemplo: srv01.vestibular.abc.com.br, srv- pr01.suporte.fiap.com.br. Observe que, sempre, um nome de domínio mais baixo, contém o nome completo dos objetos de nível mais alto. Por exemplo, todos os subdomínios de fiap.com.br, obrigatoriamente, contém fiap.com.br. Isso é o que define um espaço de nomes contínuo. Dentro de um mesmo nível, os nomes DNS devem ser únicos. Por exemplo, não é possível registrar dois domínios fiap.com.br. Porém é possível registrar um domínio fiap.com.br e outro fiap.edu.br. Dentro do domínio fiap.com.br pode haver um servidor chamado srv01. Também pode haver um servidor srv01 dentro do domínio fiap.edu.br. O que distingue um do outro é o nome completo (FQDN), neste caso: srv01.fiap.com.br e o outro é srv01.fiap.edu.br.

### IMPORTANTE

Qualquer empresa/pessoa legalmente estabelecida no Brasil, como pessoa jurídica (CNPJ) ou física (CPF), e que possua um contato em território nacional poderá registrar um domínio.br. Para isso será necessário entrar em contato com o registro.br.

Registro.br é o departamento do NIC.br responsável pelas atividades de registro e manutenção dos nomes de domínios que usam o .br. Também são responsáveis pelo serviço de distribuição de endereços IPv4 e IPv6 e de números de sistemas Autônomo (ASN) no país. Empresas estrangeiras poderão solicitar um domínio, desde que possuam um procurador legalmente estabelecido no Brasil, de acordo com as regras descritas pelo Registro.br em [https://registro.br/](https://registro.br/).

Serviços

O DNS é formado por uma série de componentes e serviços, os quais atuando em conjunto, tornam possível a tarefa de fazer a resolução de nomes em toda a Internet ou na rede interna de uma organização. Os componentes do DNS são os seguintes:

- **O espaço de nomes DNS:** um espaço de nomes hierárquico e contínuo. Pode ser o espaço de nomes da Internet ou o espaço de nomes DNS interno, de uma organização. Pode ser utilizado um espaço de nomes DNS interno, diferente do nome DNS de Internet da organização ou pode ser utilizado o mesmo espaço de nomes.
- **Servidores DNS:** os servidores DNS contém o banco de dados do DNS com o mapeamento entre os nomes DNS e o respectivo número IP. Os servidores DNS também são responsáveis por responder às consultas de nomes envidas por um ou mais clientes da rede. Existem diferentes tipos de servidores DNS e diferentes métodos de resolução de nomes.
- **Registros do DNS (*Resource Records*):** os registros são as entradas do banco de dados do DNS. Em cada entrada existe um mapeamento entre um determinado nome e uma informação associada ao nome. Pode ser desde um simples mapeamento entre um nome e o respectivo endereço IP, até registros mais sofisticados para a localização de servidores do domínio.
- **Clientes DNS:** são também conhecidos como *resolvers*. Este componente de *software* é responsável por detectar sempre que um programa precisa de resolução de um nome e repassar esta consulta para um servidor DNS. O servidor DNS retorna o resultado da consulta. O resultado é retornado para o *resolver*, o qual repassa o resultado da consulta para o programa que originou a consulta.
### 1.9.1 Funcionamento das pesquisas do DNS

Imagine um usuário, na sua estação de trabalho, navegando na Internet. Ele tenta acessar o site www.example.com. O usuário digita este endereço e tecla *Enter*. O *resolver* (cliente do DNS instalado no *host* do usuário) detecta que existe a necessidade da resolução do nome www.example.com, para descobrir o número IP

Serviços

associado com este nome. O *resolver* envia a pesquisa para o servidor DNS configurado como DNS primário, nas propriedades do TCP/IP da estação de trabalho (ou para o DNS informado pelo DHCP, caso a estação de trabalho esteja obtendo as configurações do TCP/IP, automaticamente, a partir de um servidor DHCP). Existem diferentes maneiras como uma consulta pode ser resolvida, exemplificado na figura “Funcionamento do serviço DNS”. Por exemplo, a primeira vez que um nome é resolvido, o nome e o respetivo número IP são armazenados em memória, no que é conhecido como *cache* do cliente DNS, na estação de trabalho que fez a consulta. Na próxima vez que o nome for utilizado, primeiro sistema operacional em execução no *host* cliente procura no *cache* DNS no cliente, para ver se não existe uma resolução anterior para o nome em questão. Somente se não houver uma resolução no *cache* local do DNS, é que será envida uma consulta para o servidor. Chegando à consulta ao servidor, primeiro o servidor DNS consulta o *cache* do servidor DNS. No *cache* do servidor DNS ficam, por um determinado período de tempo, as consultas que foram resolvidas pelo servidor DNS, anteriormente. Esse processo agiliza a resolução de nomes, evitando repetidas resoluções do mesmo nome. Se não for encontrada uma resposta no *cache* do servidor DNS, o servidor pode tentar resolver a consulta usando as informações da sua base de dados ou pode enviar a consulta para outros servidores DNS, até que uma resposta seja obtida. A seguir, descrevemos detalhes deste processo de enviar uma consulta para outros servidores, processo este chamado de **recursão**.

Serviços

Figura 7 – Funcionamento do serviço DNS

Fonte: Elaborado pelo autor (2019)

Em resumo, o processo de resolução de um nome DNS é composto de duas etapas:

1. A consulta inicia no cliente e é passada para o *resolver* na estação de trabalho do cliente. Primeiro, o *resolver* tenta responder a consulta localmente, usando recursos tais como o *cache* local do DNS e o arquivo *hosts*.
2. Se a consulta não puder ser resolvida localmente, o resolver envia a consulta para o servidor DNS, o qual pode utilizar diferentes métodos (descritos mais adiante), para a resolução da consulta.

Serviços

### 2 DDS DINÂMICO (DDNS)

O DNS dinâmico (DDNS ou *Dynamic DNS*) é um serviço para atualização automática de um servidor de nomes no *Domain Name System* (DNS), em tempo real, com a configuração ativa de DDNS dos nomes de *host* configurados, endereços ou outras informações. Esse serviço é detalhado pelo RFC 2136. Com o DNS dinâmico é possível direcionar um domínio ou subdomínio para um recurso protegido por um *gateway* ao qual foi atribuído um endereço IP dinâmico. O DNS dinâmico surgiu com a necessidade de resolver um grande problema: utilizar servidores ou programas de acesso remoto em uma conexão com um *host* que utiliza IP dinâmico. Ou seja, *hosts* que mudam seu endereço IP frequentemente. Por exemplo: instalar um servidor *web*, configurá-lo para usar a porta 8080 e informar e registrá-lo no DNS com [http://seu-endereço-ip:8080](http://seu-endereço-ip:8080). Entretanto, se houver uma mudança no endereço IP deste servidor, será necessário atualizar o DNS. A solução para o problema é utilizar um serviço de DNS Dinâmico, que torna possível o registro de um endereço de acesso como “meu-nome.no-ip.org” ou “fulano.dyndns.com”, que passa a apontar para o endereço IP corrente. É impossível registrar um domínio usando uma conexão com IP dinâmico, mas é o administrador de um servidor que cria um subdomínio apontando para o seu IP atualmente em uso. Existem diversos serviços de DNS dinâmico, a maioria deles gratuitos. Fornecer domínios virtuais é um serviço muito menos custoso do que fornecer webmails, por exemplo. Por isso, muitas empresas oferecem o serviço gratuitamente, como uma forma de divulgação ou buscando cobrir os custos com anúncios. Alguns exemplos são: [http://www.no-ip.com](http://www.no-ip.com) [http://www.dyndns.com](http://www.dyndns.com) [http://www.da.ru](http://www.da.ru) [http://www.dtdns.com/](http://www.dtdns.com/) [http://dns2go.com](http://dns2go.com)

Serviços

### 2.1 O serviço de transferência de arquivos (FTP)

O serviço de FTP (*File Transfer Protocol*) para transferência de arquivos é composto pelo protocolo de aplicação FTP, que é um protocolo para transferir arquivos de um *host* para outro. Em uma típica sessão FTP um cliente (usuário) pode transferir arquivos de seu *host* para um *host* remoto e vice-versa (*download* e *upload*, respectivamente). O usuário interage com o FTP por meio de um *software* cliente. Primeiro, fornece o nome (ou o endereço IP) do *host* remoto, estabelecendo com isto uma conexão TCP entre o processo FTP cliente e servidor. Depois o usuário deve fornecer sua identificação e sua senha, para então poder executar comandos FTP para transferir arquivos.

Figura 8 – Representação da transferência de arquivos via FTP

Fonte: Elaborado pelo autor (2019)

Um usuário do serviço FTP pode executar comandos FTP modo texto diretamente no *prompt* de comandos de seu sistema operacional. Porém, há uma infinidade de *softwares* com interfaces gráficas que facilitam o processo de transferência de arquivo, como por exemplo, o WS-FTP ou, em alguns casos, até mesmo os navegadores *web*.

Serviços

### 2.2 Protocolo FTP

O protocolo FTP, assim como o HTTP, é parte da arquitetura TCP. Entretanto, é um protocolo com um diferencial: usa duas conexões paralelas TCP para transferir arquivos. Uma para controle da conexão e outra para a transferência de dados. O controle de conexão é usado para trocar informações como a identificação do usuário e senha, e para transferir os comandos FTP para mudar de diretório (cd), solicitar arquivos (*get*) ou enviar arquivos (*put*). A conexão de dados é usada para transferir os arquivos. Cada uma destas duas conexões TCP usa uma porta específica: a conexão de controle de conexão usa a porta 21 e a conexão de dados usa a porta 20, como ilustrado na figura “Representação do Serviço FTP”.

Figura 9 – Representação do Serviço FTP

Fonte: Elaborado pelo autor (2019)

### 2.3 O serviço VPN

O serviço de rede privada virtual, em inglês *Virtual Private Network* (VPN), consiste no estabelecimento de uma rede de comunicações privada construída sobre uma infraestrutura de comunicações pública que, por padrão de construção, é considerada insegura (por exemplo, a Internet). Na Internet, o tráfego de dados é

Serviços

encaminhado por uma rede pública utilizando protocolos padrões, não necessariamente seguros. Em resumo, um serviço de VPN permite criar uma conexão segura e criptografada, que pode ser considerada como um túnel, entre o *host* de origem e um *host* de destino operado pelo serviço VPN.

Em uma VPN é possível estabelecer uma conexão sobre uma infraestrutura pública de comunicação usando tecnologias de tunelamento e criptografia para manter seguros os dados que irão trafegar por essa infraestrutura, fornecendo confidencialidade, autenticação e integridade necessárias para garantir a privacidade deseja nas comunicações. Assim, uma VPN pode ser vista como uma rede privada construída sobre a infraestrutura de uma rede pública (por exemplo, a Internet) na qual o acesso e a troca de dados só são permitidos a pessoas que estejam autorizadas.

As redes públicas não são confiáveis, pois os dados que trafegam nelas podem ser interceptados e capturados. Elas foram construídas dessa forma para privilegiar um custo de utilização inferior aos necessários para o estabelecimento de redes privadas mais seguras, que envolveria a contratação de *links* dedicados e muitos outros equipamentos de alto custo. Com o grande crescimento da Internet, o aumento da sua área de abrangência, a expectativa de uma rápida melhoria na qualidade dos meios de comunicação e o aumento das velocidades de acesso, rapidamente essa se tornou o meio conveniente para as comunicações corporativas. Contudo, o tráfego de informações confidenciais pela Internet só é possível com o uso de alguma tecnologia que torne esse meio inseguro em um meio confiável. A seguir, conheça algumas técnicas para elevar o nível de segurança em uma infraestrutura pública de comunicação.

Serviços

### 2.4 Tunelamento

Uma VPN pode ser compreendida como uma rede privada simulada, na qual os *links* dedicados existentes em uma rede privada convencional são simulados por um túnel (canal seguro sobre uma infraestrutura insegura), que utiliza a técnica de tunelamento.

Essa técnica consiste no encapsulamento ponto a ponto das transmissões dentro de pacotes IP. O tunelamento permite:

- Tráfego de dados de várias fontes para diversos destinos em uma mesma infraestrutura.
- Tráfego de diferentes protocolos em uma mesma infraestrutura a partir de encapsulamento.
- Tratamento de QoS (*Quality of Service*), direcionado e priorizando o tráfego de dados para destinos específicos. Um ponto importante a ser observado é que na estrutura de redes privadas
convencionais as conexões são mantidas por *links* permanentes entre dois pontos da rede. Já nas redes virtuais privadas, as conexões são dinâmicas (e temporárias), já que elas são criadas no momento em que se tornam necessárias e são desativadas quando não são mais necessárias, fazendo com que a banda esteja disponível para outros usuários. Os túneis podem consistir em dois tipos de pontos finais, que podem ser: uma rede local (LAN: *Local Area Network*) ou um usuário remoto tentando acessar a LAN corporativa. No caso de túneis entre duas LANs, chamado de **tunelamento *LAN to LAN***, pode haver um *gateway* seguro (roteador ou *firewall*) em cada ponto, servindo de interface entre o túnel e a LAN privada, como observada na figura “Representação de uma rede VPN com tunelamento *LAN to LAN*”.

Serviços

Figura 10 – Representação de uma rede VPN com tunelamento *LAN to LAN*

Fonte: Elaborado pelo autor (2019)

No caso de túneis entre um usuário remoto e a LAN corporativa é possível o estabelecimento do **tunelamento *Client to LAN***, em que o usuário remoto deve possuir instalado em seu *host* um *software* que possibilite transpor o *gateway* que protege a LAN de destino. Observada na figura “Representação de uma rede VPN com tunelamento *Client to LAN*”.

Serviços

Figura 11 – Representação de uma rede VPN com tunelamento *Client to LAN*

Fonte: Elaborado pelo autor (2019)

### 2.5 Motivações para a utilização de VPN

Uma das principais motivações do uso da VPN em detrimento ao uso das redes privadas convencionais é a redução de custos. Além disso, também é uma vantagem da VPN a sua grande abrangência (acesso de qualquer rede pública) e o fato de serem facilmente escaláveis e a sua segurança.

**a) Redução de custos** As redes dedicadas eram baseadas em diversos *links* dedicados, acarretando
altos custos mensais fixos, principalmente quando se leva em consideração redes WAN que envolvem longas distâncias. As redes dedicadas caíram em desuso com o surgimento da Internet (uma rede pública). Com a combinação de VPN com a Internet, houve em uma redução desses custos, já que se pode utilizar uma infraestrutura compartilhada, com acesso à Internet por meio de um provedor de Internet.

**b) Acesso de qualquer Rede Pública** A VPN provê acesso de qualquer rede pública, visto que com apenas um
*software* de acesso remoto é possível se conectar a ela.

Serviços

### c) Facilmente escaláveis

As VPNs são facilmente escaláveis, uma vez que para se interconectar mais uma rede local à Internet basta contatar o provedor de serviços para a instalação do *link* local e respectiva configuração dos poucos equipamentos nas instalações do cliente. Da mesma forma, quando a utilização da rede esbarrar na banda disponível no *link* local alugado do provedor, basta requisitar um aumento desta banda para se determinar uma melhora considerável no desempenho da rede.

**d) Segurança** A segurança é um aspecto primordial que deve ser levado em consideração
para o desenvolvimento de VPNs sobre a infraestrutura da rede pública já existente. Os protocolos TCP/IP (*Transmission Control Protocol /Internet Protocol*) e a própria Internet não foram originalmente projetados tendo a segurança como prioridade, pois o número de usuários e os tipos de aplicações não exigiam a garantia da mesma. Mas as VPNs exigem para sua implementação um rigoroso cuidado com a segurança, já que elas são substitutas das linhas dedicadas e para tanto devem atender essa premissa. Por esse motivo, houve a necessidade de acrescentar tecnologias que possibilitam a criação de um meio seguro de comunicação dentro da internet. Essas tecnologias devem assegurar que a comunicação esteja protegida de escutas clandestinas, que os dados não sofrerão alterações e que a rede esteja protegida contra intrusos.

Serviços

### CONSIDERAÇÕES FINAIS

A redes de comunicação surgiram inicialmente para possibilitar a troca de informação e compartilhamento de recursos (por exemplo, um dispositivo de armazenamento, como *storage*, uma impressora ou até mesmo capacidade de processamento, por exemplo, processadores). Porém, com o passar dos anos diversos serviços em redes de comunicação foram desenvolvidos e motivaram o crescimento e a interligação entre redes. No início, tivemos os serviços de troca de mensagens (*e-mail*), transferência de arquivos (FTP), disponibilização de informação por meio de páginas hipermídia (WWW) e conexão remota (Telnet). Com o passar dos anos, novos serviços foram desenvolvidos e evoluídos, alcançando os *smartphones* e os mais diversos tipos de dispositivos (“coisas”) conectados à Internet, surgindo o conceito de Internet das Coisas (*Internet of Things*). Foram os serviços e sua evolução que tornaram a Internet popular, e impulsionando o seu desenvolvimento e crescimento até se tornar uma rede de proporções mundiais como a conhecemos hoje. Uma rede com infinitas oportunidades para novos serviços e negócios. Compreender a estrutura dos principais serviços em redes de comunicação é de fundamental importância para o profissional de sistemas de informação, uma vez que possibilita a evolução dos serviços existentes ou o desenvolvimento de novos serviços para o aproveitamento das oportunidades que surgem no mercado.

Serviços

### REFERÊNCIAS

COMER, Douglas. **Redes de Computadores e Internet.** 6 ed. São Paulo: Editora Bookman, 2016. FOROUZAN, B. A.; MOSHARRAF, F. **Redes de Computadores: uma abordagem** **top-down**.São Paulo: Editora AMGH, 2013. KUROSE, J. F.; ROSS, K. W. **Redes de Computadores e a Internet: uma** **abordagem top-down**. 7 ed. São Paulo: Editora Pearson Universidades, 2016. TANENBAUM, A. S. **Redes de Computadores.** 5 ed. São Paulo: Editora Pearson Universidades, 2011. STALLINGS, W. **Redes e sistemas de comunicação de dados.** 2 ed. São Paulo: Editora GEN LTC, 2017.

Serviços

### GLOSSÁRIO

### Termo Explicação

Qualquer dispositivo (por exemplo: microcomputador *desktop*, *notebook*, *tablet*, *smartphone*, *smart watch* e geladeira) conectado a uma rede, podendo oferecer informações, recursos, serviços e aplicações aos usuários ou *Host* outros equipamentos (*hosts*) em uma rede de comunicação. Todo *host* na Internet precisa obrigatoriamente ter configurado a arquitetura TCP/IP e possuir um endereço único e exclusivo (o seu identificador) fornecido por meio dessa arquitetura: **o** **endereço IP**.

DNS *Domain Name System:* serviço de resolução de nomes para redes de comunicação que utilizam a arquitetura TCP/IP.

DDNS *Dynamic Domain Name System: s*erviço para atualização automática de um servidor de nomes no *Domain Name* *System* (DNS), em tempo real.

FTP *File Transfer Protocol:* serviço *para* transferência de arquivos na Internet.

HTTP *Hiper Text Transfer Protocol:* protocolo de transferência de arquivos hipertexto.

SMTP *Simple Mail Transfer Protocol:* protocolo para transferência de *e-* *mails*.

VPN *Virtual Private Network*: consiste no estabelecimento de uma rede de comunicações privada construída sobre uma infraestrutura de comunicações pública.

WWW *World Wide Web:* serviço de páginas multimídia disponível na Internet no formato de hipertexto.