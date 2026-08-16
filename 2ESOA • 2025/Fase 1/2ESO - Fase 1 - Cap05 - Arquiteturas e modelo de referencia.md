Arquiteturas e modelo de referência em redes

## A FANTÁSTICA FÁBRICA DE SOFTWARE

# ARQUITETURAS E MODELO DE REFERÊNCIA EM

# REDES

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – As sete camadas do modelo OSI da ISO................................................ 8

Figura 2 – Camadas do modelo TCP/IP................................................................... 10

Figura 3 – Exemplos de protocolos na arquitetura TCP/IP....................................... 12

Figura 4 – Comparativo entre o modelo de referência OSI e o modelo TCP/IP....... 13

Figura 5 – Camadas, interfaces e protocolos............................................................ 15

Figura 6 – Comunicação entre duas redes locais por meio da Internet.................... 16

Figura 7 – Troca de Informações entre camadas correspondentes.......................... 17

Figura 8 – Informações trocadas entre as camadas da arquitetura TCP/IP............. 18

Figura 9 – Requisição de uma página *web* a partir de um navegador *web*.............. 19

Figura 10 – Preenchimento do protocolo HTTP em complemento à URL fornecida 20

Figura 11 – Etapa 1: a camada de aplicação............................................................ 21

Figura 12 – Etapa 2: a camada de transporte........................................................... 23

Figura 13 – Etapa 3: a camada de rede.................................................................... 24

Figura 14 – Etapa 4: a camada de acesso à rede.................................................... 26

Figura 15 – Um quadro pronto para ser encaminhado para a rede local.................. 27

Figura 16 – Análise do quadro pelo *switch* (1).......................................................... 28

Figura 17 – O quadro alcança o seu destino............................................................ 28

Figura 18 – Análise pelas camadas da arquitetura TCP/IP no servidor.................... 29

Figura 19 – Conteúdo da página requisitada............................................................ 30

### SUMÁRIO

1 ARQUITETURAS E MODELO DE REFERÊNCIA EM REDES............................. 4

1.1 Introdução ........................................................................................................... 4
1.2 Da origem das redes à independência dos níveis de evolução.......................... 5
1.3 O modelo OSI da ISO ......................................................................................... 6
1.4 A pilha de protocolos na arquitetura TCP/IP....................................................... 9
2 COMPARAÇÃO ENTRE OS MODELOS OSI E TCP/IP........................................ 13

2.1 A comunicação em redes seguindo uma arquitetura.......................................... 14
2.2 Exemplo de comunicação seguindo a arquitetura TCP/IP.................................. 16
2.3 Passo 1: a camada de aplicação........................................................................ 18
2.4 Passo 2: a camada de transporte....................................................................... 22
2.5 Passo 3: a camada de rede................................................................................ 23
2.6 Passo 4: a camada de acesso à rede................................................................. 25
2.7 Análise realizada pelos protocolos no destino.................................................... 29
Considerações finais................................................................................................. 31
REFERÊNCIAS......................................................................................................... 32

### 1 ARQUITETURAS E MODELO DE REFERÊNCIA EM REDES

### 1.1 Introdução

Nos últimos anos, houve um crescimento significativo na quantidade e no tamanho das redes de comunicação ao redor do mundo. Uma estimativa publicada pelo Internet World Stats aponta que, em julho de 2000, aproximadamente 360 milhões de usuários no mundo estavam conectados à Internet, o que representava aproximadamente 6% da população mundial. Em junho de 2020, com base nos dados da mesma estimativa, aproximadamente 4,8 bilhões de usuários já estavam conectados à Internet, o que representava aproximadamente 62% da população mundial (INTERNET WORLD STATES, 2021). E esse crescimento continuará à medida que novos sistemas (e serviços associados) sejam desenvolvidos e estejam disponíveis aos usuários. Ao mesmo tempo em que os dispositivos de acesso às redes e o próprio acesso evoluam e se tornem mais acessíveis às pessoas ao redor do mundo. Você, um profissional da área de Engenharia de Software, certamente contribuirá para esse crescimento ao desenvolver um novo sistema ou um novo módulo para um sistema já existente, o que resultará na evolução de algum serviço disponível na Internet. Isso também poderá ocorrer a partir do desenvolvimento de um aplicativo (um *app)* para um dispositivo móvel. Ao mesmo tempo, algum outro profissional da área de engenharia de *hardware* contribuirá desenvolvendo um novo dispositivo de acesso, por exemplo, um celular, ou um novo módulo para um dispositivo de acesso já existente. Além disso, podemos imaginar que, enquanto você contribui para o desenvolvimento do sistema e outro profissional contribui para a evolução de um dispositivo de acesso, muitos outros profissionais estarão trabalhando para implantarem novos meios de transmissão, como, por exemplo, no lançamento de novos cabos ópticos submarinos que interligam continentes ou novos sistemas de transmissão de dados via satélite. Ao final, o sistema ou *app* que você ajudou a desenvolver poderá ser utilizado a partir do dispositivo de acesso desenvolvido por outro grupo de profissionais em algum outro local do planeta, cujo acesso só foi possível por algum meio de

transmissão, mesmo que vocês nunca tenham trocado nenhuma informação. É essa independência que contribui para o crescimento da Internet, com diferentes profissionais e indústrias contribuindo em diferentes níveis sem a necessidade de interagirem durante o desenvolvimento. Mas essa independência dos níveis de desenvolvimento e evolução das redes de comunicação só é possível atualmente devido ao desenvolvimento de arquiteturas de redes e de protocolos, e isso será objeto de estudo neste capítulo.

### 1.2 Da origem das redes à independência dos níveis de evolução

Após o surgimento das primeiras redes, o seu crescimento e a sua evolução se deram, inicialmente, de maneira desordenada entre os mais diversos fabricantes e fornecedores. Ou seja, cada um implementava seu *hardware* e *software* da maneira que lhe fosse mais vantajoso, criando seu próprio padrão para comunicação em redes. O resultado é que redes de computadores com tecnologia de um determinado fabricante geralmente eram incompatíveis com redes que adotaram tecnologia de outro fabricante. Isso trazia um enorme problema, tanto para os desenvolvedores de soluções quanto para os clientes (proprietários) dessas redes, que se tornavam totalmente dependentes de seus fornecedores. Além de não conseguirem ou enfrentarem muita dificuldade quando era necessário interligar redes de fabricantes diferentes. Durante as décadas de 1960 e 1970, foram criadas muitas tecnologias de redes, sendo que cada uma apresentava uma estrutura específica de *hardware*. Essas estruturas eram de arquitetura monolítica, o que significa que os desenvolvedores trabalhavam com todos os elementos (todos os níveis) envolvidos no processo, sem separação. Ou seja, um mesmo desenvolvedor tinha que se preocupar com o sistema, o *hardware* envolvido na comunicação e o meio de transmissão.

Essa forma de desenho era pouco prática, uma vez que, com esse grande bloco de informações, todos os elementos tinham que ser modificados caso ocorresse uma pequena mudança em alguma parte da estrutura.

Surgiu então a necessidade de definição de uma arquitetura que fosse padrão para as redes, o que permitiria que equipamentos de fabricantes distintos pudessem se interconectar, além de permitir independência entre os níveis (por exemplo, o desenvolvedor de um sistema não deveria se preocupar com o meio de transmissão por onde os dados trafegarão).

### 1.3 O modelo OSI da ISO

A Organização Internacional de Padrões (do inglês, *International Organization* *for Standardization* – ISO), foi uma das primeiras organizações a definir formalmente uma arquitetura-padrão, ou modelo, com objetivo de facilitar o processo de interconectividade entre máquinas de diferentes fabricantes. Assim, em 1984, tornou disponível o modelo chamado Interconexão de Sistemas Abertos (do inglês: *Open* *Systems Interconnection* – OSI) ou **modelo OSI**. Trata-se de um modelo que estabelece padrões e orientações para que ocorra a interconectividade de dois dispositivos de rede, independentemente das empresas envolvidas na fabricação das tecnologias envolvidas. Isto é, um modelo que permite uma independência de fabricantes, em que uma tecnologia desenvolvida por um poderá se interconectar com facilidade à tecnologia desenvolvida por outro fabricante, desde que ambos sigam os padrões descritos no modelo no momento do desenvolvimento de sua tecnologia. O modelo OSI apresenta uma organização em camadas, ou módulos, para as funcionalidades envolvidas em uma comunicação em redes. Assim, não temos mais uma estrutura monolítica, na qual um fabricante terá que cuidar de toda a tecnologia envolvida na comunicação em rede. Um fabricante poderá desenvolver sua tecnologia em uma ou mais camadas, seguindo os padrões definidos para tal. Outros fabricantes poderão desenvolver suas tecnologias na mesma ou em outras camadas, também seguindo os padrões definidos. Ao final, visto que todos sigam os padrões definidos pelo modelo, a interoperabilidade entre os diferentes fabricantes se dará naturalmente, uma vez que o padrão definido em cada camada prevê a interface com os padrões definidos para as outras camadas.

Este conceito de modelo baseado em sete camadas foi fornecido por Charles Bachman, um pesquisador estadunidense, em uma de suas publicações. A evolução do projeto OSI começou a partir de experiência com a ARPANET. Assim, seguindo a lógica da organização de padrões em camadas, considere que você, ao desenvolver um sistema que funcionará em uma rede de comunicação, deverá seguir os padrões definidos para a camada respectiva ao seu sistema sem ter que conhecer as tecnologias de outras camadas. Por exemplo, você não precisará conhecer os padrões da camada que cuidará dos meios de transmissão (onde se situam os padrões para cabos metálicos, cabos ópticos ou sinal *wireless*).

Isso é muito vantajoso e facilita a evolução tecnológica, já que o desenvolvimento em uma camada não afetará necessariamente todas as demais camadas, diferentemente do que ocorria no passado, antes da criação desse modelo de referência para utilização daqueles que trabalhavam para a evolução das tecnologias de rede (por exemplo, indústria, pesquisadores e estudiosos). Como é considerado uma referência, o modelo OSI serve de base para que ocorra a comunicação em qualquer tipo de rede (de curta, média ou longa distância), independente dos fabricantes envolvidos. O surgimento do modelo permitiu, então, a padronização e a interoperabilidade (operação entre sistemas de fabricantes distintos). O modelo OSI organiza suas orientações em pilhas de protocolos, ou **camadas**. Cada camada organiza um conjunto de regras que define como serão realizados a operação e o intercâmbio das informações entre dois sistemas. Todas as funções necessárias para que ocorra a interconectividade de dispositivos de rede foram organizadas em sete camadas no modelo OSI, numeradas de 1 a 7 e apresentadas na Figura “As sete camadas do modelo OSI da ISO”:

Figura 1 – As sete camadas do modelo OSI da ISO

Fonte: Elaborado pelo autor (2022)

O modelo OSI é composto por sete camadas e cada uma delas realiza funções específicas no processo de comunicação em redes. As camadas do modelo OSI são: camada 7 – aplicação (do inglês *application*); camada 6 – apresentação (do inglês *presentation*); camada 5 – sessão (do inglês *session*); camada 4 – transporte (do inglês *transport*); camada 3 – rede (do inglês *network*); camada 2 – ligação de dados (do inglês *data link*), muitas vezes, referenciada como camada de enlace; e camada 1 – física (do inglês *physical*). Os padrões estão organizados no modelo OSI de forma que entre cada camada exista um padrão para interface. Esse padrão para interface permite que as tecnologias situadas em camadas diferentes troquem informações entre si. O padrão de interface também define quais primitivas, operações e serviços uma camada inferior oferece à camada imediatamente superior. Cada camada é independente e executa somente suas funções, independente das funções das outras camadas. Assim, por exemplo, a camada 2 (enlace, ou também conhecida como ligação de dados) define padrões para uma transmissão livre de erros, não importando se na

camada 1 (física) esteja sendo utilizado como meio de transmissão um cabo de par trançado, um cabo óptico ou uma tecnologia *Wi-Fi*. Apesar da divisão em sete níveis no modelo OSI, pode-se considerar genericamente que as três camadas mais baixas do modelo cuidam dos aspectos relacionados à transmissão propriamente dita, a quarta camada lida com a comunicação fim a fim, enquanto as três camadas superiores apresentam os aspectos relacionados à aplicação, que fornece a interface com o usuário do sistema. Cabe destacar que, em termos de nomenclatura, alguns autores (e entre eles o famoso pesquisador e autor Tanenbaum (2011)) consideram que o modelo OSI não deve ser chamado de “arquitetura de redes”, pois não especifica os serviços e protocolos exatos que devem ser usados em cada camada e apenas informa o que cada camada deve fazer. Entretanto, todos concordam que o surgimento do modelo OSI permitiu comunicação entre máquinas heterogêneas ao definir diretivas genéricas para a construção de redes de computadores (sejam elas de curta, média ou longa distância) independente da tecnologia utilizada. Uma maneira bastante simples de enxergar a funcionalidade do modelo OSI é imaginar que cada camada tem como função adicionar um cabeçalho aos dados do usuário a serem transmitidos para outro sistema. Desse modo, a função de cada camada do outro sistema é exatamente a inversa, isto significa retirar os cabeçalhos dos dados que chegam e entregá-los ao usuário em sua forma original.

### 1.4 A pilha de protocolos na arquitetura TCP/IP

Apesar de o modelo OSI ser a referência para o estudo e a nomenclatura dos níveis de atuação das tecnologias envolvidas nas redes de comunicação, a arquitetura TCP/IP surgiu com os primórdios da Internet e está em uso até os dias de hoje tanto nas redes internas (Intranets) como na Internet, tornando a arquitetura mais referenciada pela indústria atualmente.

Apesar do TCP/IP apresentar uma pilha (conjunto) de protocolos que realmente foi implementada na prática durante o desenvolvimento da Internet e é utilizada até os dias de hoje, precisamos conhecer ambos os modelos (TCP/IP e OSI/ISO). Isso justifica-se pelo fato de muitos fabricantes de equipamentos de rede classificarem o

nível de atuação de seus equipamentos conforme as camadas do modelo de referência OSI. Isso ocorre porque as classificações e padronização na indústria se iniciaram com o modelo OSI e, portanto, ele acabou se tornando um modelo teórico para os desenvolvedores e estudiosos. A arquitetura TCP/IP é composta por quatro camadas (formando a pilha da estrutura do protocolo), como apresentado na Figura “Camadas do modelo TCP/IP”:

Figura 2 – Camadas do modelo TCP/IP

Fonte: Elaborado pelo autor (2020)

O TCP/IP teve origem em um estudo feito pelos pesquisadores estadunidenses Vinton Cerf e Robert Kahn (1974), que propuseram um grupo de protocolos centrais para satisfazer as seguintes necessidades na então ARPANET:

- Permitir o roteamento entre redes diferentes (chamadas *subnets* ou sub- redes).
- Garantir a independência da tecnologia de redes utilizada para poder conectar as sub-redes.

- Tornar o uso de *hardware* na rede independente do seu fabricante.
- Possibilitar a recuperação de falhas ocorridas durante uma transmissão. Originalmente, os protocolos propostos para satisfazer as necessidades
anteriores foram chamados de NCP *(Network Control Program),* mas, em 1978, passaram a ser chamados de TCP/IP. Em 1980, o DARPA começou a implementar o TCP/IP na ARPANET, dando origem à Internet (como descrito na RFC 760 e na RFC 761). Em 1983, o DARPA finalizou a conversão de todos os seus computadores e exigiu a implementação do TCP/IP em todos os computadores que quisessem se conectar à ARPANET que, futuramente, se transformou no que conhecemos hoje como Internet.

Assim, o conjunto de protocolos inicialmente desenvolvido para a ARPANET se tornou uma arquitetura de protocolos (arquitetura TCP/IP) para o desenvolvimento da Internet e que também pode ser compreendido como a estrutura lógica fundamental para prover a comunicação entre os mais diversos tipos de dispositivos conectados à rede mundial de computadores. Então, quando se faz referência ao protocolo TCP/IP, na verdade, faz-se referência a um conjunto de protocolos que compõe a arquitetura TCP/IP. A referência está associada a uma arquitetura que consiste em um conjunto de protocolos de comunicação em que dois dos mais importantes protocolos (o IP e o TCP) emprestaram seus nomes à arquitetura. Por isso, a arquitetura TCP/IP é na maioria das vezes referenciada como Protocolos TCP/IP ou, simplesmente, Protocolo TCP/IP. A arquitetura TCP/IP, assim como o modelo de referência OSI da ISO, realiza a divisão de funções do sistema de comunicação de redes em uma estrutura de camadas. Na arquitetura TCP/IP, as camadas são aplicação, transporte, rede (também referenciada como Internet) e acesso à rede. Assim como no modelo de referência OSI/ISO, as camadas da arquitetura TCP/IP são representadas por uma pilha, como ilustrado na Figura “Comparativo entre o modelo de referência OSI e o modelo TCP/IP”. A família de protocolos TCP/IP foi pioneira na utilização do conceito de níveis, formando uma arquitetura estruturada, racional e simples, fácil de modificar. Posteriormente, a ISO adotou esses conceitos para criar o modelo OSI.

Atualmente, o conjunto de protocolos TCP/IP inclui muitos protocolos. A figura “Exemplos de protocolos na arquitetura TCP/IP” mostra alguns dos mais populares. Os protocolos individuais são organizados em camadas que usam o modelo de protocolo TCP/IP: aplicação, transporte, rede (ou Internet) e acesso à rede. Os protocolos que compõem o TCP/IP são específicos para as camadas de aplicação, transporte e Internet. Os protocolos da camada de acesso à rede são responsáveis pela entrega do pacote IP pelo meio físico. Esses protocolos da camada inferior foram desenvolvidos por várias empresas de padrões. A arquitetura TCP/IP é implementada como uma pilha de protocolos TCP/IP nos dispositivos de origem e destino envolvidos na comunicação para prover entrega fim a fim de aplicações pela rede. Os protocolos Ethernet são usados para transmitir o pacote IP pelo meio físico usado pela rede local (LAN).

Figura 3 – Exemplos de protocolos na arquitetura TCP/IP

Fonte: Elaborado pelo autor (2020)

A arquitetura TCP/IP foi projetada especialmente para ser a arquitetura de protocolos utilizados na rede que futuramente constituiu a Internet. Sua característica principal é o suporte direto à comunicação entre redes de comunicação entre diversos tipos de equipamentos.

### 2 COMPARAÇÃO ENTRE OS MODELOS OSI E TCP/IP

Enquanto o modelo OSI organiza seus padrões em sete camadas, a arquitetura TCP/IP é composta por quatro camadas (formando a pilha de protocolos da estrutura TCP/IP) e, na prática, as camadas 5, 6 e 7 do modelo OSI foram mescladas para formar a camada de aplicação do TCP/IP. Já as camadas 3 e 4 do modelo OSI são similares às camadas 2 e 3 do TCP/IP, inclusive a camada de transporte do TCP/IP tem o mesmo nome, porém a camada 3 do modelo OSI (rede) no TCP/IP, muitas vezes, é referenciada como camada Internet. Por fim, as camadas 1 e 2 do modelo OSI foram mescladas no TCP/IP para formar a camada de acesso aos meios ou acesso à rede. A Figura “Comparativo entre o modelo de referência OSI e o modelo TCP/IP” ilustra a relação de camadas entre os dois modelos.

Figura 4 – Comparativo entre o modelo de referência OSI e o modelo TCP/IP

Fonte: Elaborado pelo autor (2020)

Os protocolos que compõem a pilha de protocolos TCP/IP também podem ser descritos em termos do modelo de referência OSI. No modelo OSI, a camada de acesso à rede e a camada de aplicação presentes no modelo TCP/IP são divididas para descrever funções discretas que devem ocorrer nessas camadas.

Na camada de acesso à rede, a pilha de protocolos TCP/IP não especifica que protocolos usar ao transmitir por um meio físico, ele descreve somente a transmissão da camada de Internet aos protocolos da rede física. As camadas 1 e 2 do modelo OSI discutem os procedimentos necessários para acessar a mídia e o meio físico para enviar dados por uma rede.

A camada 3 do modelo OSI, a camada de rede, é mapeada diretamente para a camada da Internet TCP/IP. Essa camada é usada para descrever os protocolos que endereçam e encaminham mensagens em uma rede. A camada 4 do modelo OSI, a camada de transporte, é mapeada diretamente para a camada de transporte TCP/IP. Essa camada descreve os serviços e as funções gerais que fornecem uma entrega ordenada e confiável de dados entre os *hosts* origem e destino. A camada de aplicação TCP/IP inclui uma série de protocolos que fornecem uma funcionalidade específica a uma variedade de aplicações de usuário final. As camadas 5, 6 e 7 do modelo OSI são usadas como referências para desenvolvedores e fornecedores de software de aplicação para produzir produtos que operem nas redes.

Ambos os modelos TCP/IP e OSI são usados geralmente para referenciar protocolos em várias camadas. Como o modelo OSI separa a camada de enlace de dados da camada física, geralmente é usado para referenciar as camadas inferiores.

### 2.1 A comunicação em redes seguindo uma arquitetura

Como visto anteriormente, a arquitetura de uma rede é formada por camadas (ou níveis), interfaces e protocolos. As camadas são processos, implementados por *hardware* ou *software* em um dispositivo, que se comunicam com o processo correspondente em outro dispositivo na rede. Cada camada oferece um conjunto de serviços ao nível (camada) superior, usando funções realizadas no próprio nível e serviços disponíveis nos níveis (camadas) inferiores. Em uma estrutura baseada em camadas, os dados transferidos em uma comunicação de um nível específico em um dispositivo transmissor (por exemplo, o nível de aplicação) não são enviados diretamente ao processo do mesmo nível em

outro dispositivo receptor. Os dados são encaminhados primeiramente através de cada camada adjacente no dispositivo transmissor até o nível físico, onde é transmitido, para alcançar o outro dispositivo. Após alcançar o dispositivo receptor, os dados serão encaminhados através de cada nível adjacente nesse dispositivo até a sua camada de aplicação. Uma representação desse processo é apresentada na

Figura “Camadas, interfaces e protocolos”:

Figura 5 – Camadas, interfaces e protocolos

Fonte: Elaborado pelo autor (2020)

Os protocolos são conjuntos de regras e formatos que permitem a comunicação entre as camadas nos diferentes dispositivos. Em cada camada, podem ser definidos um ou mais protocolos. Já as interfaces representam o limite entre cada nível adjacente em que uma camada compreende as informações vindas de outra camada. Seguindo as descrições anteriores e tendo como referência a Figura “Camadas, interfaces e protocolos”, apresenta camadas genéricas para a comunicação em um sistema computacional. Com exceção da camada mais alta, cada camada é usuária dos serviços prestados pela camada imediatamente inferior (n-1) e presta serviços para a camada imediatamente superior (n+1). Essa troca de informações entre as camadas adjacentes ocorre por meio da troca de primitivas de serviços (funções que

um nível oferece ao nível imediatamente superior de forma a prover a comunicação entre eles) nas interfaces entre as camadas. A seção seguinte apresentará como isso ocorre na prática em um exemplo de comunicação em redes.

### 2.2 Exemplo de comunicação seguindo a arquitetura TCP/IP

Para compreendermos como se dá a comunicação em uma rede seguindo um modelo em camadas, vamos considerar o cenário apresentado na Figura “Comunicação entre duas redes locais por meio da Internet”:

Figura 6 – Comunicação entre duas redes locais por meio da Internet

Fonte: Elaborado pelo autor (2020)

No cenário apresentado, temos duas redes locais (LAN), sendo a LAN 1 representando a rede local de uma pequena empresa e a LAN 2 representando uma rede local em uma residência. As duas redes estão ligadas à Internet que, na figura, está representada pelo desenho de uma nuvem. Em nosso primeiro exemplo, um usuário no *notebook* localizado na rede local LAN 1 utilizará um navegador *web (web browser)* para requisitar uma página WWW hospedada no servidor que se encontra na mesma rede local, a LAN 1. Para isso, temos uma aplicação *(software)* instalada no servidor localizado na rede LAN 1 e que funcionará como servidor de páginas WWW. Essa aplicação foi

desenvolvida seguindo os padrões definidos pelo protocolo para comunicações WWW, o protocolo HTTP *(Hypertext Transfer Protocol).* Do outro lado, no *notebook* também localizado na rede LAN 1, temos outra aplicação *(software)* que será utilizada como navegador *web* e que também foi desenvolvida seguindo os padrões definidos pelo protocolo HTTP.

Assim como acontece em todas as comunicações em redes que seguem a arquitetura TCP/IP, veremos nesse exemplo que cada camada da arquitetura no equipamento cliente (*notebook*) trocará informações com a respectiva camada no equipamento servidor, como demonstrado na Figura “Troca de informações entre camadas correspondentes”.

Figura 7 – Troca de Informações entre camadas correspondentes

Fonte: Elaborado pelo autor (2020)

As informações que serão trocadas entre as camadas em nosso exemplo estão destacadas na Figura “Informações trocadas entre as camadas da arquitetura TCP/IP”.

Figura 8 – Informações trocadas entre as camadas da arquitetura TCP/IP

Fonte: Elaborado pelo autor (2020)

Cada uma das informações destacadas na figura e que serão trocadas entre as camadas será objeto de estudo ao longo do curso. Nesse momento, devemos considerar apenas que essas informações são complementares e fornecem um esquema de endereçamento para identificar a origem e o destino no processo de comunicação entre dois equipamentos.

### 2.3 Passo 1: a camada de aplicação

A camada de aplicação é a camada que fornece aos programas de rede os padrões para que possam se comunicar por meio de uma rede com outros programas. Alguns programas específicos são levados em conta nessa camada. Eles proveem serviços que fornecem suporte direto às aplicações do usuário. Esses programas e seus correspondentes protocolos incluem: o HTTP (para navegação na *World Wide Web*), o FTP (para transporte de arquivos), o SMTP (para envio de email), o SSH (para login remoto seguro), o DNS (para tradução de endereços) e muitos outros. Uma vez que o dado de uma aplicação foi codificado dentro de um padrão de um protocolo da camada de aplicação, ele será passado para a próxima camada da pilha IP: a camada de transporte.

Em nosso exemplo, a comunicação entre o cliente *(notebook* na LAN 1) e o servidor (também na LAN 1) terá início a partir da execução do *software* responsável pela requisição da página WWW, um navegador *web* (ou *web browser).* Ao executar um navegador *web*, como apresentado na Figura “Requisição de uma página *web* a partir de um navegador *web*”, o *software* escolhido estará preparado para fazer uso do protocolo de camada de aplicação para acesso ao serviço escolhido: o protocolo HTTP.

Figura 9 – Requisição de uma página *web* a partir de um navegador*web*

Fonte: Elaborado pelo autor (2020)

Em nosso exemplo, a página requisitada está no endereço virtual (URL, de *Uniform Resource Locator*) www.fiap.com.br, como demonstrado na Figura “Requisição de uma página *web* a partir de um navegador *web*”. Apesar de não ter sido informado o protocolo HTTP inicialmente, o navegador *web* identifica que esse será o protocolo a ser utilizado e complementa a URL

fornecida com essa informação após o usuário teclar <ENTER> ou acionar o botão GO. O resultado pode ser visto na Figura “Preenchimento do protocolo HTTP em complemento à URL fornecida”. Cabe enfatizar que isso ocorre pelo fato de o navegador *web* ter sido desenvolvido seguindo as definições do protocolo HTTP.

Figura 10 – Preenchimento do protocolo HTTP em complemento à URL fornecida

Fonte: Elaborado pelo autor (2020)

**Observação:** o primeiro passo no processo de comunicação, como veremos em detalhes ao longo deste curso, será uma consulta a um serviço DNS *(Domain* *Name System)* para a tradução do endereço URL www.fiap.com.br no endereço IP *(Internet Protocol)* utilizado pelo servidor que hospeda a página *web* requisitada. Para efeitos de simplificação do processo e facilitação da compreensão do conceito envolvido, nosso exemplo não detalhará a comunicação com o serviço DNS. O exemplo considerará que esse serviço realizou a tradução do endereço www.fiap.com.br no endereço IP 192.168.1.2, que é o endereço do servidor. Assim, concentraremos nosso exemplo no funcionamento apenas do protocolo HTTP. Os detalhes do funcionamento do protocolo HTTP e dos esquemas de endereçamento

envolvidos na comunicação, incluindo o endereço IP, serão vistos em detalhes ao longo deste curso. No primeiro, o *software* cliente (navegador *web)* seguirá os procedimentos definidos na camada de aplicação da arquitetura TCP/IP para, entre outras ações, organizar uma requisição HTTP (HTTP *request)* a ser encaminhada pela rede até alcançar a camada de aplicação do servidor correspondente, como demonstrado na

Figura “Etapa 1: a camada de aplicação”:

Figura 11 – Etapa 1: a camada de aplicação

Fonte: Elaborado pelo autor (2020)

Entretanto, a requisição HTTP não é encaminhada diretamente para a camada de aplicação do servidor. Antes que essa requisição alcance o meio de transmissão da rede de comunicação, deverá ser encaminhada à camada seguinte, a camada de transporte.

### 2.4 Passo 2: a camada de transporte

Os protocolos na camada de transporte podem resolver problemas como confiabilidade (o dado alcançou seu destino?) e integridade (os dados chegaram na ordem correta?). Na pilha de protocolos TCP/IP, os protocolos de transporte também determinam para qual aplicação um dado qualquer é destinado, por meio de uma associação de um endereço de porta (TCP ou UDP) à aplicação. Na camada de transporte, aplicações irão, em sua maioria, fazer uso de um protocolo denominado TCP *(Transfer Control Protocol)* ou de um protocolo denominado UDP *(User Datagrama Protocol),* e aplicações são frequentemente associadas com um número de porta de conexão (um endereço que identificará a aplicação) em um desses endereços. Portas para aplicações servidores são oficialmente definidas por um órgão internacional denominado IANA *(Internet* *Assigned Numbers Authority),* mas desenvolvedores de novos protocolos frequentemente escolhem os números de portas por convicção própria. Uma vez que é raro ter mais que alguns poucos programas servidores no mesmo servidor, problemas com conflito de portas são raros. Aplicações também geralmente permitem que o usuário especifique números de portas arbitrários por intermédio de parâmetros em tempo de execução. Veremos isso em detalhes ao longo do curso e você terá a chance de desenvolver sua própria aplicação e escolher um endereço da camada de transporte (porta TCP ou porta UDP) para identificar sua aplicação quando ela estiver em execução em um servidor. Em nosso exemplo, a requisição HTTP estruturada na camada de aplicação é encaminhada para a camada de transporte. Uma vez que o protocolo HTTP define que deverá ser utilizado o protocolo TCP na camada de transporte (em vez do UDP), ela está preparada para acrescentar à requisição HTTP recebida da camada de aplicação as informações correspondentes na camada de transporte. Em nosso exemplo, serão acrescentadas as informações de porta TCP de origem (para identificar a aplicação do cliente) e a porta TCP de destino (que identificará a aplicação de destino no servidor). As informações acrescentadas na camada de transporte são ilustradas na

Figura “A camada de transporte”:

Figura 12 – Etapa 2: a camada de transporte

Fonte: Elaborado pelo autor (2020)

As informações da requisição HTTP recebidas da camada de aplicação são concatenadas com as informações da camada de transporte na etapa 2. A esse agrupamento (frequentemente referenciado como PDU, do inglês *Protocol Data Unit)* é dado o nome de **segmento**. Assim, quando falamos em segmento, estamos nos referindo à PDU da camada de transporte (que contém informações da própria camada e as informações da camada de aplicação). Em seguida, a camada de transporte encaminha o segmento para a próxima camada, a de rede.

### 2.5 Passo 3: a camada de rede

A camada de rede é responsável por receber a PDU da camada de transporte (o segmento) e acrescentar informações de endereçamento que permitam identificar o equipamento de origem e o equipamento de destino na comunicação. Em uma analogia à comunicação por cartas, seria o equivalente a acrescentar o endereço do

remetente e do destinatário, o que permitirá que a carta alcance seu destino e o receptor saiba o endereço caso deseje enviar uma outra carta em resposta. O endereço utilizado na camada de rede é definido pelo protocolo *Internet* *Protocol* (IP) e comumente referenciado como endereço IP. Ao acrescentar as informações da camada de rede à PDU recebida da camada de transporte, temos um novo PDU que recebe o nome de **pacote**. Então, quando nos referimos a pacote de dados, estamos nos referindo a uma PDU da camada de rede. Além disso, a estrutura de endereços acrescentada pela camada de rede permitirá que os pacotes sejam roteados (seja realizado o roteamento) por meio de redes distintas até que alcancem o seu destino. Roteamento, neste caso, refere-se à escolha do melhor caminho entre uma origem e um destino, considerando que há possibilidade de diversos caminhos entre uma origem e um destino na Internet. Em nosso exemplo, a camada de rede acrescentará ao segmento recebido da camada de transporte o endereço IP do *notebook* (endereço IP 192.168.1.3) e o endereço IP do servidor (endereço IP 192.168.1.2). A Figura “Etapa 3: a camada de rede” ilustra a atuação da camada de rede na transformação do PDU recebido da camada de transporte em um PDU que receberá o nome de **pacote**.

Figura 13 – Etapa 3: a camada de rede

Fonte: Elaborado pelo autor (2020)

O próximo passo será encaminhar o pacote (PDU da camada de rede) para a próxima camada: a camada de acesso à rede, também referenciada como camada de enlace ou de ligação de dados.

### 2.6 Passo 4: a camada de acesso à rede

Podemos compreender a camada de acesso à rede muito mais como um processo que pode ser controlado tanto em *software (device driver)* para a interface de rede (cabeada ou *wireless*) quanto em *firmware* ou *chipsets* especializados presentes no *hardware*. Esses executarão as funções da camada de acesso à rede, como adicionar endereços da interface de rede dos equipamentos aos pacotes recebidos da camada de rede e prepará-lo para transmissão por intermédio da camada física. A camada de enlace executa muitas outras funções e acrescenta muitas outras informações que compõem um cabeçalho *(header)* aos pacotes recebidos da camada de rede, mas que não serão objetos de estudo neste curso. Caso queira saber mais a respeito, pesquise na literatura indicada das referências bibliográficas. O pacote recebido da camada de rede após receber as informações da camada de acesso à rede passa a se chamar **quadro**. Então, quando fazemos referência a um quadro *(frame)* em comunicação estamos fazendo referência à PDU da camada de acesso à rede. Em nosso exemplo, a camada de acesso à rede na origem *(notebook* na LAN

1) acrescentará os endereços físicos (endereço MAC) da interface de rede que será utilizada pelo notebook para a transmissão do quadro e, ainda, o endereço físico (endereço MAC) da interface de rede do servidor que receberá o quadro (já que ele está na mesma rede, dado que esse procedimento seria um pouco diferente se o servidor estivesse em outra rede). A Figura “Etapa 4: a camada de acesso à rede” ilustra atuação da camada de acesso à rede transformando um pacote recebido da camada de rede em um quadro pronto para ser encaminhado pela rede LAN 1.

Figura 14 – Etapa 4: a camada de acesso à rede

Fonte: Elaborado pelo autor (2020)
 Um dado importante é que os quadros existem apenas no âmbito das redes locais. Quando o destino de um quadro for um equipamento fora da rede local, em vez da camada de enlace acrescentar o endereço MAC do equipamento de destino, acrescentará o endereço MAC da interface de *gateway* (porta do roteador que servirá de saída para a rede local). O *gateway* removerá as informações do quadro e encaminhará pacotes para a próxima rede. Assim, os pacotes serão roteados até alcançarem a rede de destino. Estudaremos isso em detalhes quando formos analisar o papel dos roteadores e dos protocolos de roteamento. A Figura “Um quadro pronto para ser encaminhado para a rede local” demonstra que a interface de rede do *notebook* localizado na rede LAN 1 entregará o quadro para o meio de transmissão, que irá transmiti-lo até o próximo equipamento.

Figura 15 – Um quadro pronto para ser encaminhado para a rede local

Fonte: Elaborado pelo autor (2020)
 O quadro será transmitido pela rede local por intermédio do meio de transmissão existente (por exemplo, cabos metálicos de par trançado ou sinal *wireless* (*Wi-Fi*)). Em nosso exemplo, o *notebook* está conectado a um equipamento *switch*, que é um equipamento tipicamente de camada 2. Aqui cabe lembrar que, quando nos referimos a equipamentos, frequentemente utilizamos o modelo OSI e não mais a arquitetura TCP/IP. Assim, seguindo o padrão de mercado, dizemos que o *switch* é um dispositivo de camada 2 do modelo OSI da ISO (a camada de enlace). Uma vez que o *switch* é um equipamento de camada 2, possui capacidade para receber o quadro e interpretar as informações da camada 2 (ou de acesso à rede do modelo TCP/IP): ou seja, o *switch* é capaz de interpretar os endereços MAC adicionados pela camada de acesso à rede e fazer o encaminhamento do quadro para o seu destino, o servidor localizado na rede LAN 1. Assim como apresentado na Figura “Análise do quadro pelo *switch* (1)”, o *switch* receberá o quadro encaminhado pela interface de rede do *notebook* por meio do meio de transmissão existente e, em seguida, analisará os endereços de camada 2 antes de encaminhar o quadro ao seu destino correto.

Figura 16 – Análise do quadro pelo *switch* (1)

Fonte: Elaborado pelo autor (2020)
 Ao alcançar seu destino, como apresentado na Figura “O quadro alcança o seu destino”, a interface de rede do servidor retirará o quadro do meio de transmissão e um processo inverso ocorrerá.
Figura 17 – O quadro alcança o seu destino

Fonte: Elaborado pelo autor (2020)

### 2.7 Análise realizada pelos protocolos no destino

Ao analisar a Figura “Análise pelas camadas da arquitetura TCP/IP no servidor”, é possível identificar que cada camada tem como função adicionar informações respectivas à própria camada (um cabeçalho) aos dados do usuário a serem transmitidos para outro sistema. Desse modo, a função de cada camada do outro sistema é exatamente a inversa, ou seja, retirar os cabeçalhos dos dados que chegam e entregá-los ao usuário em sua forma original.

Figura 18 – Análise pelas camadas da arquitetura TCP/IP no servidor

Fonte: Elaborado pelo autor (2020)

Em nosso exemplo, após receber o quadro pela interface de rede, o equipamento de destino (o servidor) passará a analisar as informações encaminhadas pela origem da comunicação (o *notebook).* Cada camada da arquitetura TCP/IP realizará a análise da informação encaminhada por sua camada equivalente na origem, como ilustrado na Figura “Análise pelas camadas da arquitetura TCP/IP no servidor”. A camada de acesso à rede no servidor dará início à etapa 1: analisará as informações colocadas no quadro pela camada de acesso à rede do equipamento de origem. Em seguida, irá remover as informações do quadro e entregar o pacote para a camada de rede, que dará início à segunda etapa.

Na segunda etapa, a camada de rede analisará as informações acrescentadas pela camada de rede do equipamento de origem, removendo essas informações em seguida e entregando o segmento para a camada de transporte. A camada de transporte, ao receber o segmento, dará início à etapa 3, analisando as informações acrescentadas pela camada de transporte do equipamento de origem. As informações permitirão o encaminhamento da requisição à aplicação responsável pelo atendimento da requisição HTTP. A requisição será entregue à aplicação correta no servidor, que irá analisar e preparar a resposta. Assim, uma resposta será preparada seguindo os mesmos passos descritos anteriormente: quando o *notebook* preparou uma requisição HTTP a ser encaminhada ao servidor. A resposta passará por todas as camadas no servidor, ganhará o meio de transmissão e alcançará o *notebook*. Ao alcançar o *notebook*, a resposta passará por todas as camadas até alcançar o navegador *web* responsável pela requisição.

Finalmente a resposta será processada pelo navegador *web* e apresentada ao usuário, como demonstrado na Figura “Conteúdo da página requisitada”:

Figura 19 – Conteúdo da página requisitada

Fonte: Elaborado pelo autor (2020)

### Considerações finais

Neste capítulo, vimos que as redes de comunicação evoluíram significativamente nos últimos anos. Essa evolução, tanto de tecnologia quanto no número de usuários conectados, só foi possível graças à definição de arquiteturas de rede que permitiram a interoperabilidade entre sistemas abertos. Dizemos que um sistema é aberto quando permite a interconexão com outros sistemas, de diferentes desenvolvedores. Uma arquitetura de uma rede é formada por camadas (ou níveis), interfaces entre essas camadas e protocolos que definem a forma de desenvolver a tecnologia relacionada à camada. As camadas podem, então, ser vistas como processos implementados por *hardware* ou *software* em um dispositivo de rede e que se comunicam com um processo correspondente em outro dispositivo na rede. Cada camada oferece um conjunto de serviços ao nível (camada) superior, usando funções realizadas no próprio nível e serviços disponíveis nos níveis (camadas) inferiores. A especificação de uma arquitetura deve conter informações suficientes para permitir que um desenvolvedor projete um sistema ou construa um *hardware* tirando o máximo proveito de cada camada.

Conhecer uma arquitetura de redes como o TCP/IP permitirá a você uma melhor compreensão das tecnologias envolvidas em redes de comunicação, além de desenvolver competências que se tornarão um diferencial ao desenvolver sistemas que consigam explorar ao máximo as oportunidades apresentadas por essas tecnologias.

### REFERÊNCIAS

CERF, V. G.; KAHN, R. E. A Protocol for Packet Network Intercommunication. **IEEE** **Trans on Comm,** [S.l.], vol. Com-22, n. 5, maio 1974. COMER, D. **Redes de computadores e Internet.**6 ed. São Paulo: Editora Bookman,

2016. FOROUZAN, B. A.; MOSHARRAF, F. **Redes de computadores:** uma abordagem top-down. São Paulo: Editora AMGH, 2013. INTERNET WORLD STATES. **Internet Growth Statics.** 3 jul. 2021. Disponível em: [https://www.internetworldstats.com/emarketing.htm](https://www.internetworldstats.com/emarketing.htm). Acesso em: 16 set. 2021. KUROSE, J. F.; ROSS, K. W. **Redes de computadores e a Internet:** uma abordagem top-down. 7. ed. São Paulo: Editora Pearson Universidades, 2016. RFC 760. **DOD Standard:** Internet Protocol. 1980. Disponível em: [https://tools.ietf.org/html/rfc760](https://tools.ietf.org/html/rfc760). Acesso em: 16 set. 2021. RFC 761. **Internet Protocol:** DARPA Internet Program – Protocol Specification. 1981. Disponível em: [https://tools.ietf.org/html/rfc791](https://tools.ietf.org/html/rfc791). Acesso em: 16 set. 2021. STALLINGS, W. **Redes e sistemas de comunicação de dados.** 2. ed. São Paulo: Editora GEN LTC, 2017. TANENBAUM, A. S. **Redes de computadores.** 5. ed. São Paulo: Editora Pearson Universidades, 2011.

### GLOSSÁRIO

### Termo Explicação

Qualquer dispositivo (por exemplo: microcomputador *desktop*, *notebook*, *tablet*, *smartphone*, *smart watch* e geladeira) conectado a uma rede, podendo oferecer informações, recursos, serviços e aplicações aos usuários ou ***Hos*t** outros equipamentos (*hosts*) em uma rede de comunicação. Todo *host* na Internet precisa, obrigatoriamente, ter configurado a arquitetura TCP/IP e possuir um endereço único e exclusivo (o seu identificador) fornecido por meio dessa arquitetura: **o endereço IP.**

Um nome próprio utilizado para denominar uma rede mundial de comunicação que interliga redes de comunicação no mundo inteiro. É formada pela conexão entre centenas de milhares de redes menores. A Internet tem suas políticas controladas **Internet** pelo IAB *(Internet Architecture Board),* um fórum patrocinado pela Internet Society, uma comunidade aberta formada por usuários, fabricantes, representantes governamentais e pesquisadores. Assim, dizemos que a gestão da Internet é descentralizada.

*internet* (com letra minúscula) e *internetworking* são termos usados para definir uma rede genérica formada pela interligação de redes utilizando o ***internet* e *internetworking*** protocolo TCP/IP, por exemplo, três redes isoladas que decidem trocar informações entre si utilizando a arquitetura TCP/IP.