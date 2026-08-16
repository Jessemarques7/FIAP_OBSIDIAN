### Introdução à redes de comunicação

## A FANTÁSTICA FÁBRICA DE SOFTWARE

# INTRODUÇÃO À REDES DE COMUNICAÇÃO

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Possibilidades para conexão em uma rede de comunicação doméstica. 8

Figura 2 – Mapa de cabos submarinos para comunicação de dados....................... 10

Figura 3 – Mapa do sudoeste dos EUA com destaque para as conexões ARPANET,

em 1969 .................................................................................................................... 11

Figura 4 – Representação dos mais diversos dispositivos conectados no conceito de

IoT............................................................................................................................. 13

Figura 5 – Rede de comunicação do sistema RNP em 2020................................... 19

Figura 6 – Exemplos para *Local Area Network* (LAN).............................................. 20

Figura 7 – *Wide Area Network*.................................................................................. 21

Figura 8 – *Metropolitan Area Network*....................................................................... 22

Figura 9 – *Wireless Metropolitan Area Network*........................................................ 23

Figura 10 – *Wireless Local Area Network*................................................................. 23

Figura 11 – *Personal Area Network*.......................................................................... 24

Figura 12 – *Storage Area Network*............................................................................ 25

### LISTA DE QUADROS

Quadro 1 – Evolução das redes de comunicação..................................................... 15

### SUMÁRIO

1 INTRODUÇÃO À REDES DE COMUNICAÇÃO.................................................... 5

1.1 Introdução ........................................................................................................... 5
1.2 A origem das redes de comunicação.................................................................. 7
1.3 ARPANET: o embrião da Internet....................................................................... 10
1.4 Das redes de computadores à Internet das Coisas (IoT).................................... 12
1.5 A necessidade de protocolos e origem da arquitetura TCP/IP........................... 16
1.6 Classificação das redes de comunicação........................................................... 19
Considerações finais................................................................................................. 25
REFERÊNCIAS......................................................................................................... 27

### 1 INTRODUÇÃO À REDES DE COMUNICAÇÃO

### 1.1 Introdução

Para compreender a importância do estudo das redes de comunicação, pense que você terá que passar um período de um mês em um local sem nenhum acesso à Internet, a rede mundial de comunicação. No período em que passar nesse local, **você não terá acesso** a: mensagens instantâneas (por exemplo, o WhatsApp), Google, YouTube, Facebook, Wikipédia, jogos online, Netflix, iTunes, e-mail e também não terá acesso aos mecanismos de busca de informações. Enquanto passa pelo período de um mês nesse local, imagine que não poderá realizar compras *on-line*, tampouco comparar preços quando for realizar uma compra de forma presencial. Você não terá nem mesmo acesso a serviços *on-line* que lhe permitam achar um caminho em um mapa *on-line* que lhe permita sair desse local.

Você tem dimensão de como seria passar pelo período de um mês nessas condições? As pessoas com mais de 40 anos de vida certamente sabem como é viver nesse mundo, uma vez que passaram uma boa parte de suas vidas, se não a maior parte, sem o acesso à Internet. Isso porque o acesso à Internet é algo relativamente novo no mundo. No Brasil, entre 20 e 25 anos. Assim, podemos afirmar seguramente que os avanços proporcionados pelas tecnologias de redes proporcionaram talvez as transformações mais significativas no mundo nos últimos anos. Essas transformações estão ajudando a moldar um mundo em que as fronteiras, as distâncias geográficas e as limitações de acesso físico deixam de ser obstáculos e se tornam cada vez menos relevantes. Estamos vivendo uma revolução, com a Internet sendo um agente de transformação na forma como realizamos nossas interações sociais, comerciais, políticas e pessoais. Além disso, a Internet permite e incentiva a formação de comunidades globais, sem fronteiras, trazendo uma série de oportunidades. Você precisa estar preparado para aproveitar essas oportunidades, estudando e aprendendo cada vez mais!

As redes também mudaram a forma como aprendemos. O acesso à instrução de qualidade, ao conhecimento, já não é restrito aos alunos que vivem próximos ao local onde o ensino é oferecido. O ensino *on-line* à distância pôs fim às barreiras geográficas e facilitou o desenvolvimento de competências para que possamos aproveitar as oportunidades. O acesso facilitado a redes rápidas e resilientes permite o enriquecimento do processo de aprendizagem. Assim, ao final desta fase, você será capaz de:

- Compreender os principais conceitos relacionados às redes de comunicação.
- Identificar as camadas das arquiteturas de redes de comunicação e fazer uso dos conceitos relacionados para a configuração, manutenção e evolução de redes de comunicação.
- Identificar e configurar dispositivos intermediários presentes nas redes de comunicação.
- Compreender a estrutura de comunicação de grandes redes, como a Internet, e identificar as estratégias para escolha de rotas para comunicação entre dois elementos que estejam em redes de comunicação distintas.
- Fazer uso das diferentes formas de identificação (endereços) dos elementos envolvidos na comunicação em redes.
- Configurar os principais serviços em redes de comunicação.
- Compreender os aspectos relacionados à segurança da informação e especificar formas de elevar o nível de segurança para usuários nas redes de comunicação. Iniciaremos nosso estudo compreendendo como as redes de comunicação
evoluíram desde sua origem até os dias atuais da Internet, a rede mundial de comunicação. Em seguida, estudaremos as arquiteturas e os endereçamentos envolvidos em uma comunicação de dados, com destaque para um conjunto de protocolos denominado **TCP/IP**, que é a base da Internet. Posteriormente,

concentraremos nosso estudo em uma parte importante desse protocolo, o endereçamento utilizado pelo protocolo ***Internet Protocol***, também conhecido pelo seu acrônimo IP (ou endereçamento IP) e, a partir daí, passaremos a configurar equipamentos intermediários de redes. Por último, estudaremos a forma de funcionamento dos principais serviços de comunicação disponíveis na Internet e os principais conceitos relacionados à segurança dos usuários ao utilizarem esses serviços.

### 1.2 A origem das redes de comunicação

Fazemos uso de redes de comunicação em nosso dia a dia quando utilizamos um dispositivo como um *smartphone* ou qualquer outro dispositivo com recursos computacionais (por exemplo, um *notebook*, um microcomputador *desktop*, uma *smartTV* ou um *videogame* conectado à Internet), para enviar uma informação ou para receber alguma informação de um outro dispositivo também conectado a uma rede de comunicação. Essa informação pode estar representada nos mais diversos formatos, por exemplo: um texto, uma foto, um vídeo, um metadado ou uma instrução para um jogo em um videogame conectado a uma rede. O que antes era um recurso destinado às organizações passou a fazer parte de nossos lares, permitindo a conexão entre uma grande variedade de dispositivos, desde a automação de algumas atividades domésticas até o acesso às mais diversas fontes para entretenimento. A Figura “Possibilidades para conexão em uma rede de comunicação doméstica” ilustra um exemplo doméstico para um ambiente de rede de comunicação.

Figura 1 – Possibilidades para conexão em uma rede de comunicação doméstica

Fonte: Linksys (2020)

Atualmente podemos perceber que as redes de comunicação estão cada vez mais presentes na vida das pessoas. Frequentemente fazemos uso de uma infraestrutura de comunicação para uma conexão realizada a partir dos mais diversos dispositivos nos mais diversos locais: seja fazendo uso de um *smartphone* enquanto aguarda um ônibus, um potente *desktop* em um escritório de uma organização, um *notebook* em um laboratório escolar, um *videogame* ou uma *smartTV* no ambiente doméstico para acesso a um serviço de *streaming,* como o Netflix.

Assim, em uma definição formal, pode-se dizer que uma **rede de** **comunicação** se constitui de **um conjunto de dois ou mais dispositivos que se** **interligam com o objetivo de trocar informações e, quando possível,** **compartilhar recursos computacionais**. Exemplos de recursos computacionais que podem ser compartilhados entre os dispositivos incluem: área para armazenamento de dados, processador (capacidade de processamento), uma impressora ou um sistema.

Como estamos em um curso superior de graduação, torna-se importante também compreendermos alguns conceitos de autores consagrados na área acadêmica de redes de computadores e, em seguida, compreender também como as redes de computadores evoluíram para as redes de comunicação:

- Para Tanenbaum (2011 *apud* BRITO *et al.,* 2019, p. 57): “Rede de Computadores é um conjunto de computadores autônomos interconectados por uma única tecnologia”. Nessa definição, a tecnologia de interconexão pode ser de diferentes tipos: fios de cobre, fibra ótica, ondas eletromagnéticas ou outras.
- Em 2011, Peterson e Davie (2011) definiram que a característica fundamental das redes de computadores é a sua generalidade. Ao se referir à generalidade, os autores demonstram que as redes de computadores são construídas com dispositivos de propósito geral e não são otimizadas para fins específicos, tais como as redes de telefonia ou uma rede de sinal de TV.
- Kurose e Ross (2016 *apud* SANTOS *et al.,* 2016, p. 3) apresentam que o “termo ‘Redes de Computadores’ começa a soar um tanto envelhecido devido à grande quantidade de equipamentos e tecnologias não tradicionais que são usadas na Internet”. Isso nos permite evoluir para o conceito de redes de comunicação, o que ficará mais evidente conforme avançamos em nosso estudo ao longo desta fase. A essa altura, você já é capaz de identificar que o maior exemplo de uma rede
de comunicação é a Internet. Sim, a Internet é uma grande rede de comunicação que envolve diferentes meios de transmissão e que permite aos seus usuários a troca de informações por meio do uso dos mais diversos tipos de dispositivos de acesso com recursos computacionais. A Figura “Mapa de cabos submarinos para comunicação de dados” apresenta uma imagem com um mapa real de cabos ópticos submarinos interligando os continentes e distribuindo a conexão com a Internet no globo terrestre. Você pode ter acesso a informações detalhadas e constantemente atualizadas desses links visitando <[https://www.submarinecablemap.com/](https://www.submarinecablemap.com/)>.

Figura 2 – Mapa de cabos submarinos para comunicação de dados

Fonte: Submarine Cable Map (2021)

A Internet é uma grande rede de comunicação descentralizada e de proporção global, conectando um conjunto de redes locais menores ao redor do globo terrestre. As redes locais, por sua vez, oferecem o acesso aos dispositivos finais dos usuários. Veremos, então, que a Internet é uma grande rede de comunicação que conecta redes de comunicação menores. É importante destacar que a comunicação entre os mais diversos dispositivos na Internet atualmente só é possível porque houve um trabalho enorme de engenheiros especializados em comunicação de dados no projeto de uma arquitetura de protocolos de comunicação que evoluíram ao longo de anos e que estudaremos no decorrer deste curso. Para compreendermos os conceitos relacionados às redes de comunicação atuais, as arquiteturas existentes e seus protocolos, é imprescindível conhecermos um mínimo de seu histórico de evolução.

### 1.3 ARPANET: o embrião da Internet

Para compreendermos a Internet atual, presente de forma cotidiana em nossas vidas, é importante voltar no tempo e compreender a sua evolução.

Em um breve resumo, podemos dizer que, em 1966, o Departamento de Defesa dos Estados Unidos iniciou, por meio de sua agência DARPA *(Defense* *Advanced Research Projects Agency),* projetos para a interligação de computadores em centros militares e de pesquisa nos Estados Unidos com o objetivo de criar um sistema distribuído de comunicação e controle com fins militares.

Assim, o final da década de 1960 e início da década de 1970 marcou o começo de uma rede de comunicação nos Estados Unidos da América denominada *Advanced Research Projects Agency Network* (ARPANET, em português: Rede da Agência para Projetos de Pesquisa Avançada). Assim, como apresentado na Figura “Mapa do sudoeste dos EUA com destaque para as conexões ARPANET, em 1969”, a rede ARPANET conectava inicialmente quatro universidades importantes nos Estados Unidos: Universidade da Califórnia em Los Angeles, o Stanford Research Institute, a Universidade da Califórnia em Santa Bárbara e a Universidade de Utah.

Figura 3 – Mapa do sudoeste dos EUA com destaque para as conexões ARPANET, em 1969

Fonte: Submarine Cablemap (2021)

O principal objetivo teórico da ARPANET era formar uma arquitetura de rede de computadores robusta e que pudesse continuar operando mesmo com a perda de um conjunto de dispositivos de comunicação, mantendo a comunicação com os dispositivos restantes. Para alcançar esse objetivo, o sistema de comunicação

deveria permitir a utilização de diversos tipos de dispositivos, ser dividido em diversos níveis de protocolos distintos para permitir a evolução independente de cada um deles e ser baseado em transferência de pedaços de informação, denominados “pacotes de dados”. Esse conceito foi vital para a constituição da Internet como a conhecemos hoje.

A ARPANET foi inicialmente financiada pela Agência de Projetos de Pesquisa Avançada (ARPA, acrônimo em inglês para *Advanced Research Projects Agency)* do Departamento de Defesa dos Estados Unidos e foi ampliada em 1981, quando a Fundação Nacional da Ciência (NSF, sigla em inglês para *National Science* *Foundation)* dos Estados Unidos financiou a *Computer Science Network* (CSNET, em português, Rede de Ciência da Computação). No início dos anos 1980, a NSF financiou o estabelecimento de centros nacionais de supercomputação em várias universidades e proporcionou interconectividade em 1986 com o Projeto National Science Foundation Network (NSFNet), que também criou acesso aos *sites* eletrônicos por computadores nos Estados Unidos a partir de organizações de pesquisa e educação. A ARPANET foi desativada em 1990, mas seu legado permitiu alcançarmos o que hoje conhecemos como a rede Internet: uma rede de alcance mundial capaz de permitir a comunicação entre dois dispositivos nos pontos mais distantes do globo terrestre.

### 1.4 Das redes de computadores à Internet das Coisas (IoT)

Como apresentado anteriormente, as redes de comunicação começaram a se tornar conhecidas durante a década de 1960, quando foi necessário interligar grandes computadores com a finalidade de trocar dados entre eles e compartilhar recursos computacionais, como processador e dispositivos de armazenamento de dados. Surgiam aí as **redes de computadores**, uma vez que interligavam computadores de grande porte. Veremos que, com o passar dos anos, com a miniaturização dos circuitos eletrônicos, o conceito de computador evoluiu de grandes equipamentos para os mais diversos dispositivos computacionais, como um *smartphone* ou até mesmo um *videogame*. Podemos dizer seguramente que o mais simples dos *smartphones* atualmente possui uma capacidade de processamento muito maior que os grandes computadores que ocupavam salas inteiras na década

de 1960. Por isso, com o passar dos anos, o estudo sobre redes de computadores passou a ser referenciado como o estudo das **redes de comunicação**, com foco muito maior em serviços e nos meios de comunicação disponíveis na rede do que o antigo foco nos dispositivos finais (os computadores que permitiam o acesso às redes).

Atualmente, fazemos uso das redes de comunicação a partir dos mais diversos dispositivos (objetos físicos) que possuem algum recurso computacional ou tecnologia embarcada capaz de receber e de transmitir dados. Entre esses diversos dispositivos, podemos citar como exemplo: microcomputador *desktop*, um *notebook*, um *smartphone*, uma central multimídia em um veículo automotor, um *smartwatch* e até mesmo alguns aparelhos domésticos. Enfim, as mais diversas “coisas conectadas”, o que deu origem ao termo **Internet das coisas** (do inglês *Internet of* *things (IoT)*).

Figura 4 – Representação dos mais diversos dispositivos conectados no conceito de IoT

Fonte: Scorsim (2019)

Atualmente, a expressão “Internet das coisas” designa a conexão avançada de dispositivos, de sistemas e de serviços. Ultrapassa o conceito tradicional M2M *(machine-to-machine* em inglês, ou, em português, máquina a máquina ou computador a computador) e engloba uma ampla variedade de protocolos, domínios e aplicações.

A Internet das Coisas emergiu dos avanços de várias áreas, como sistemas embarcados, microeletrônica, comunicação e sensoriamento. Em poucas palavras, a Internet das Coisas é, então, nada mais que uma extensão da Internet atual, que proporciona aos objetos do dia a dia (quaisquer que sejam), mas com capacidade computacional e de comunicação, se conectarem à Internet.

Podemos dizer então que uma rede IoT é uma extensão da Internet atual, que possibilita que objetos comuns ao nosso dia a dia, quaisquer que sejam, mas que tenham capacidade computacional e de comunicação, se conectem à Internet. A conexão com a rede mundial de computadores possibilita, em primeiro lugar, controlar remotamente os objetos e, em segundo lugar, que os próprios objetos sejam usados como provedores de informações e serviços. Essas novas capacidades dos objetos comuns abrem caminho a inúmeras possibilidades, tanto no âmbito acadêmico quanto no industrial. Uma enorme quantidade de oportunidades em um mercado ávido por bons profissionais na área de TI que possuam uma base sólida em sua formação. Como você sabe, atualmente, não só computadores convencionais estão conectados à Internet, mas também uma grande heterogeneidade de equipamentos, tais como TVs, *notebooks*, automóveis, *smartphones*, consoles de jogos, *webcams* e a lista aumenta a cada dia. Acompanhando essa (re)evolução, percebemos uma grande quantidade de novas oportunidades que surgem com a possibilidades de diversas aplicações, como, por exemplo: cidades inteligentes *(Smart Cities),* saúde *(Healthcare),* casas inteligentes *(Smart Home)* e as atuais revoluções na indústria e no comércio. Na IoT, eventualmente, a unidade básica de hardware apresentará ao menos uma das seguintes características (Loureiro *et al.,*2003):

I) Unidade(s) de processamento. II) Unidade(s) de memória. III) Unidade(s) de comunicação. IV) E unidade(s) de sensor(es) ou atuador(es). Aos dispositivos com essas qualidades é dado o nome de objetos inteligentes
(*Smart Objects*). Os objetos, ao estabelecerem comunicação com outros objetos

(dispositivos), manifestam o conceito de estarem em rede, como apresentado anteriormente.

### Década Acontecimento

1960 Surgimento da ARPANET nos Estados Unidos conectando inicialmente quatro universidades: Universidade da Califórnia em Los Angeles, o Stanford Research Institute, a Universidade da Califórnia em Santa Bárbara e a Universidade de Utah.

### 1970 Criação da arquitetura TCP/IP.

Criação do primeiro *software* para troca de *e-mail*. Criação do primeiro computador pessoal Altair, por Bill Gates.

1980 Criação do termo “internet”. Surgimento do primeiro provedor de acesso à Internet.

1990 Criação do primeiro navegador WWW (*browser)* gráfico. A Internet se torna comercial é há um grande crescimento no acesso. Surgimento do termo Internet das Coisas.

2000 Popularização do uso da internet. Uso da telefonia móvel e utilização das redes sem fio.

2010 Popularização da Internet das Coisas. As conexões do Brasil aos Estados Unidos, África e Europa, por meio de cabos ópticos submarinos, alcançam velocidades superiores a 100 Gbps.

2020 A RNP realiza testes de transmissão a 100 Gbps em seu *backbone* nacional e em sua ligação com os Estados Unidos. Quadro 1 – Evolução das redes de comunicação

Fonte: Elaborado pelo autor (2020)

### 1.5 A necessidade de protocolos e origem da arquitetura TCP/IP

A essa altura, é possível que você esteja se perguntando como é possível dois dispositivos distintos trocarem informações, como, por exemplo, o seu *smartphone* e o servidor de dados da FIAP, ou a sua *smartTV* em sua casa e o servidor de *streaming* da Netflix. Como é possível esses equipamentos tão distintos, na maioria das vezes de fabricantes diferentes, utilizando *softwares* e *hardwares* também distintos, se entenderem em uma comunicação? A resposta é que isso só é possível a partir da adoção de protocolos comuns entre os mais diversos fabricantes, e podemos dizer ainda que essa é a essência que possibilitou a existência da Internet como a conhecemos hoje. Em redes de comunicação, **um protocolo pode ser definido como uma** **convenção, um padrão ou uma regra que controla e possibilita uma conexão,** **comunicação e a transferência de dados entre dispositivos computacionais.** Assim, de maneira simples, um protocolo pode ser definido como "as regras que governam" a sintaxe, a semântica e a sincronização da comunicação entre os dispositivos. Os protocolos podem ser implementados nos dispositivos pelo hardware, software ou por uma combinação dos dois em um processo de comunicação.

*Como se chegou a um protocolo aceito por todo o mundo e que permitisse a troca* *de informações entre os mais diversos dispositivos localizados nos pontos mais* *distantes do globo terrestre?*

Para alcançarmos essa resposta, mais uma vez é importante conhecer a evolução da ARPANET. Basicamente, a ARPANET foi estruturada como uma rede de comutação de pacotes de dados e a primeira rede a implementar um conjunto de protocolos conhecido como TCP/IP, que constitui a base da Internet atual. O conceito de pacotes, comutação de pacotes e os protocolos descritos no conjunto TCP/IP se tornaram a base técnica da Internet como a conhecemos hoje e será parte integrante de nossos estudos. Durante os anos de 1970 até 1983, a arquitetura dos protocolos que constituem o TCP/IP ainda estava sendo projetada e a ARPANET era formada por

computadores de grande porte e minicomputadores interligados e utilizando protocolos diferentes do TCP/IP. Dessa forma, a troca de informações com equipamentos fora da ARPANET não existia, impedindo a conexão de máquinas com outras redes que surgiam. No começo de 1980, a ARPANET foi dividida em ARPANET e MILNET, separando a porção acadêmica e militar. Naquela época, a ARPA decidiu adotar o Unix como sistema operacional prioritário para o suporte de seus projetos de pesquisa (dos quais a ARPANET era um deles), escolhendo a Universidade da Califórnia em Berkeley como centro de desenvolvimento. A ARPA, prevendo a necessidade de expansão das redes, incentivou a criação da arquitetura TCP/IP. Os protocolos da arquitetura TCP/IP começaram a ser projetados em 1977, com o objetivo de constituir um protocolo de comunicação da ARPANET. Em 1983, todas as máquinas da ARPANET passaram a utilizar o TCP/IP como arquitetura de protocolo de comunicação. Isso permitiu o crescimento ordenado da rede, eliminando as restrições dos protocolos anteriores. Desde 1983, começaram a surgir diversas redes paralelas nos Estados Unidos, financiadas por órgãos de fomento à pesquisa, como a CSNET *(Computer Science Net),* HEPNet *(High Energy Physics Net),* SPAN *(Nasa Space Physics Network)* e outras. Por causa da utilização da **arquitetura TCP/IP,** essas redes puderam ser integradas a redes de outros países, caracterizando o início de uso do termo **Internet** em 1988. Em 1993, foram criados os protocolos HTTP *(Hypertext Transfer Protocol)* e o navegador *(browser)* Mosaic, dando início à *World Wide Web* (WWW), que passaram a integrar a arquitetura TCP/IP. Para muitos, a *World Wide Web* foi a grande responsável pelo crescimento exponencial da Internet, uma vez que possibilitou o acesso de forma estruturada a informações com conteúdo rico em gráficos e imagens, o que chamou a atenção dos usuários ao redor do mundo. O surgimento da WWW forneceu um grande impulso no uso comercial da Internet, permitindo às empresas disponibilizar informações e vender produtos via Internet. No Brasil, o acesso à Internet foi iniciado em 1989 com a conexão de instituições acadêmicas como a FAPESP ([http://www.fapesp.br/](http://www.fapesp.br/)), USP ([https://www5.usp.br/](https://www5.usp.br/)), Unicamp ([https://www.unicamp.br/unicamp/](https://www.unicamp.br/unicamp/)), PUC-Rio ([http://www.cce.puc-rio.br](http://www.cce.puc-rio.br)), UFRJ ([https://ufrj.br/](https://ufrj.br/)) e outras. Foram formados dois *backbones* (estrutura de ligação entre redes) regionais, a RedeRio e a ANSP

*(Academic Network at São Paulo:* [http://www.anspnet.org.br/](http://www.anspnet.org.br/)) interligando as principais instituições desses estados. Posteriormente, foi criada a RNP (Rede Nacional de Pesquisa: [https://www.rnp.br/](https://www.rnp.br/)), com o objetivo de formar um *backbone* nacional de acesso à Internet e de estimular a formação de redes regionais, como a Rede Minas, Rede Tchê e outras.

Em 1995, foi liberado o tráfego comercial com a Embratel montando e operando o *backbone* comercial no Brasil. O fornecimento de serviços na arquitetura TCP/IP não foi considerado monopólio da então estatal Telebrás, permitindo o surgimento de provedores comerciais de acesso à Internet no Brasil.

Atualmente, a Internet no Brasil é formada por diversos *backbones* nacionais interligados entre si, como a RNP, e de diversas outras empresas, como Telefônica, Global One e outros provedores de acesso à Internet. O Comitê Gestor da Internet no Brasil ([https://www.cgi.br/](https://www.cgi.br/)) é o responsável pela determinação de regras e políticas para a parte brasileira da Internet e pelo registro de nomes de domínio.br. O *backbone* atual da rede de comunicação do Sistema RNP pode ser observado na

Figura “Rede de comunicação do sistema RNP em 2020”.

Figura 5 – Rede de comunicação do sistema RNP em 2020

Fonte: RNP (2020)

### 1.6 Classificação das redes de comunicação

Para efeitos de estudo, implantação, configuração e manutenção, as redes de comunicação apresentam diversas classificações. Entre as classificações mais comuns está aquela relacionada à abrangência geográfica (alcance) da rede. Dessa forma, temos como definições as principais classificações geográficas:

- **LAN** (sigla do inglês *Local Area Network):* essa classificação refere-se a uma rede de comunicação local. O termo local é utilizado para delimitar uma pequena área geográfica, como uma casa, um escritório, um andar de um prédio, um departamento de uma empresa ou a rede de uma empresa. Observe que uma LAN pode ser tão pequena quanto a rede de comunicação
de uma sala quanto algo maior, referindo-se a uma rede de uma empresa espalhada por diversas salas e até mesmo andares. Assim, aqui poderão surgir algumas dúvidas: como saber onde termina uma LAN? A resposta para isso virá quando estudarmos os dispositivos intermediários de rede, pois veremos que uma rede local termina em um dispositivo que interliga a rede local a uma rede maior ou a uma outra rede local. A esse dispositivo daremos o nome de roteador, que fornecerá o *gateway* (ponto de entrada e saída para rede local). Mas por ora, pense em uma rede local como a parte da rede que interliga equipamentos em uma pequena área geográfica, como demonstrado na Figura “Exemplos para *Local Area Network* (LAN)”.

Figura 6 – Exemplos para *Local Area Network* (LAN)

Fonte: Elaborado pelo autor (2022)

A figura apresenta dois exemplos para redes locais (LAN). Uma delas, a rede local LAN 1, permite a comunicação entre os equipamentos de uma empresa e também com a Internet. A outra, a rede local LAN 2, permite a comunicação entre os equipamentos localizados em uma residência e a Internet. Nos dois exemplos, a

abrangência da rede local (LAN) termina na interface do dispositivo (roteador) que conecta à rede local a uma outra rede (a Internet).

- **WAN** (sigla do inglês *Wide Area Network)*: o termo WAN refere-se a uma rede de longa distância. Trata-se de uma infraestrutura de rede que permite a conexão de equipamentos (ou redes menores) em uma grande área geográfica. A WAN serve de infraestrutura para conexão entre redes locais localizadas em pontos distantes. Um exemplo de WAN é a própria internet.
Figura 7 – *Wide Area Network*

Fonte: Elaborado pelo autor (2019)

- **MAN** (sigla do inglês *Metropolitan Area Network):* o termo era muito utilizado quando se desejava interligar equipamentos (ou redes locais LAN) espalhados em uma área geográfica delimitada por uma cidade (ou entre cidades vizinhas). Assim, contratava-se uma infraestrutura de comunicação de uma operadora de telecomunicações para interligar os locais (por exemplo, dois prédios de uma empresa em locais distintos em uma cidade). Essa nomenclatura também foi bastante utilizada, por exemplo, no início das
redes para TV a cabo, em que uma empresa utilizava uma infraestrutura de comunicação própria ou contratada especificamente para interligar um ou mais pontos da empresa até as residências de seus clientes. Apesar de ainda existirem

muitas redes do tipo MAN nas grandes cidades, é uma nomenclatura que poderá cair em desuso à medida que as empresas e as residências optam por interligar suas redes locais por meio do uso da infraestrutura provida pela Internet.

Figura 8 – *Metropolitan Area Network*

Fonte: Elaborado pelo autor (2019)

- **WMAN** (sigla do inglês *Wireless Metropolitan Area Network)*: trata-se de uma rede MAN conectada por recursos sem fio (antenas, satélites). Apesar de pouco referenciada, trata-se da conexão de dispositivos ou redes locais distribuídas em pontos distantes em uma área metropolitana.

Figura 9 – *Wireless Metropolitan Area Network*

Fonte: Cavalcante (2012) e adaptado pelo autor (2019)

- **WLAN** (acrônimo do inglês *Wireless Local Area Network)*: trata-se de uma especificidade de uma rede local LAN, na qual se utilizam recursos sem fio *(wireless*, geralmente do tipo *Wi-Fi)* como meio de comunicação entre os dispositivos. Trata-se do exemplo mais comum de infraestrutura das redes locais das residências e de pequenas organizações.
Figura 10 – *Wireless Local Area Network*

Fonte: Cavalcante (2012) e adaptado pelo autor (2019)

- **PAN** (acrônimo do inglês *Personal Local Area Network):* termo geralmente utilizado para referenciar uma rede de comunicação entre dispositivos próximos e que utilizam recursos via Bluetooth (tecnologia de comunicação sem fio ponto a ponto). Um exemplo pode ser a conexão entre o celular e uma caixa de som em sua residência. O termo está evoluindo para referenciar também a conexão entre os “dispositivos vestíveis” e dispositivos que funcionam como sensores em ambientes, como, por exemplo, um termômetro ou um termostato com capacidades de comunicação *Bluetooth.*
Figura 11 – *Personal Area Network*

Fonte: Júnior (2012) e adaptado pelo autor (2019)

- **SAN** (acrônimo do inglês *Storage Local Area Network):* faz referência a uma infraestrutura de comunicação destinada a interligar dispositivos para armazenamento de dados, ou seja, utilizada na interligação de *storages*, servidores e dispositivos que permitem a interligação desses equipamentos. Esse tipo de rede geralmente é encontrado em *data* *centers* para permitir uma maior velocidade de conexão entre os dispositivos de armazenamento de dados.

Figura 12 – *Storage Area Network*

Fonte: Esteves (2014) e adaptado pelo autor (2019)

### Considerações finais

Atualmente fazemos uso da Internet, uma rede de comunicação, para os mais diversos propósitos. Desde o estudo ou o entretenimento até a realização de grandes negócios entre organizações espalhadas pelo mundo, a comunicação se faz cada vez mais premente. Assim como o acesso à Internet está cada vez mais facilitado, cada vez mais surgem oportunidades para desenvolvimento de novos serviços ou novas formas de fazer negócio.

A Internet não é de propriedade de nenhum indivíduo, grupo ou organização. Garantir a comunicação efetiva por essa infraestrutura diversa exige a aplicação de tecnologias e protocolos consistentes e geralmente reconhecidos, bem como a cooperação de muitas agências de administração de redes. Há organizações que foram desenvolvidas com o propósito de ajudar a manter a estrutura e a padronização de protocolos e processos da Internet. Essas organizações incluem a *Internet Engineering Task Force* (IETF), a *Internet Corporation for Assigned Names* *and Numbers* (ICANN) e a *Internet Architecture Board* (IAB), além de muitas outras.

Para aproveitar as inúmeras oportunidades disponíveis e que ainda surgirão na Internet, as organizações precisarão cada vez mais desenvolver, manter e evoluir sistemas que possam tirar o máximo proveito dessa imensa rede de comunicação. Assim, cada vez mais o profissional de sistemas de informação precisará conhecer o

funcionamento das infraestruturas das redes de comunicação para aproveitar ao máximo o seu potencial para as inúmeras oportunidades que surgem.

### REFERÊNCIAS

BRITO, L. L. F. *et al.* Protocolos de Comunicação para Internet of Things (IOT). **Intercursos Revista Científica**, [s. l.], v. 17, n. 1, 2019. Disponível em: [https://revista.uemg.br/index.php/intercursosrevistacientifica/article/view/3712](https://revista.uemg.br/index.php/intercursosrevistacientifica/article/view/3712). Acesso em: 15 set. 2021. CAVALCANTE, G. WWAN. **Zona Wireless.** 30 mar. 2012. Disponível em: [http://zonawireless.blogspot.com/2012/03/wwan.html](http://zonawireless.blogspot.com/2012/03/wwan.html). Acesso em: 15 set. 2021. COMER, D. **Redes de computadores e Internet.** 6. ed. São Paulo: Editora Bookman, 2016. ESTEVES, J. Storage NAS, Storage DAS ou Storage SAN? **Storcenter.** 18 fev.

2014. Disponível em: [https://storcenter.com.br/nas-storage-das-storage-san/](https://storcenter.com.br/nas-storage-das-storage-san/). Acesso em: 15 set. 2021. FOROUZAN, B. A.; MOSHARRAF, F. **Redes de Computadores:** uma abordagem top-down. São Paulo: Editora AMGH, 2013. JÚNIOR, A. L. Rede sem fio: Bluetooth. **Teleco.** 29 out. 2012. Disponível em: [https://www.teleco.com.br/tutoriais/tutorialredespbaid/pagina_5.asp](https://www.teleco.com.br/tutoriais/tutorialredespbaid/pagina_5.asp). Acesso em: 15 set. 2021. KUROSE, J. F.; ROSS, K. W. **Redes de computadores e a Internet:** uma abordagem top-down. 7. ed. São Paulo: Editora Pearson Universidades, 2016. LINKSYS. **As vantagens para ter uma rede doméstica conectada.** 2020. Disponível em: [https://www.linksys.com/br/support-article?articleNum=137601](https://www.linksys.com/br/support-article?articleNum=137601). Acesso em: 14 dez. 2020. LOUREIRO, A. A. *et al.* Redes de sensores sem fio. *In:* SIMPÓSIO BRASILEIRO DE REDES DE COMPUTADORES (SBRC), 2003, p. 179–226. PETERSON, L. L.; DAVIE, B. S. **Computer Networks**, **Fifth Edition:** A Systems Approach. 5. ed. San Francisco, CA, USA: Morgan Kaufmann Publishers Inc.,,
2011. REDE NACIONAL DE ENSINO E PESQUISA (RNP). Rede IP. **Conexão em 2020.** Disponível em: [https://www.rnp.br/sistema-rnp/rede-ipe](https://www.rnp.br/sistema-rnp/rede-ipe). Acesso em: 14 dez. 2020. SANTOS, B. P. *et al.* Internet das Coisas: da teoria à prática. *In:* SIQUEIRA, F. A. *et* *al.* (Org.). Minicursos. *In:* SIMPÓSIO BRASILEIRO DE REDES DE COMPUTADORES E SISTEMAS DISTRIBUÍDOS, 34., 2016, Porto Alegre. **Anais** [...]. Porto Alegre: SBC, 2016. p. 1-50. SCORSIM, E. Publicado Decreto do Plano Nacional da Internet das Coisas. **Direito** **da Comunicação**. jun. Disponível em: [https://direitodacomunicacao.com/internet/publicado-decreto-do-plano-nacional-da-](https://direitodacomunicacao.com/internet/publicado-decreto-do-plano-nacional-da-) internet-das-coisas/. Acesso em: 14 dez. 2020.

STALLINGS, W. **Redes e sistemas de comunicação de dados.** 2. ed. São Paulo: Editora GEN LTC, 2017. SUBMARINE CABLE MAP. Disponível em: <[https://www.submarinecablemap.com/](https://www.submarinecablemap.com/)>. Acesso em: 15 set. 2021. TANENBAUM, A. S. **Redes de computadores.** 5 ed. São Paulo: Editora Pearson Universidades, 2011.

### GLOSSÁRIO

### Termo Explicação

Qualquer dispositivo (por exemplo: microcomputador *desktop*, *notebook*, *tablet*, *smartphone*, *smart watch* e geladeira) conectado a uma rede, podendo oferecer informações, recursos, serviços e aplicações aos usuários ou outros equipamentos **host** (*hosts*) em uma rede de comunicação. Todo host na Internet precisa obrigatoriamente ter configurado a arquitetura TCP/IP e possuir um endereço único e exclusivo (o seu identificador) fornecido por meio dessa arquitetura: **o endereço IP.**

Um nome próprio utilizado para denominar uma rede mundial de comunicação que interliga redes de comunicação no mundo inteiro. É formada pela conexão entre centenas de milhares de redes menores. A Internet tem suas políticas controladas **Internet** pelo IAB *(*Internet Architecture Board), um fórum patrocinado pela Internet Society, uma comunidade aberta formada por usuários, fabricantes, representantes governamentais e pesquisadores. Assim, dizemos que a gestão da Internet é descentralizada.

internet (com letra minúscula) e *internetworking* são termos usados para definir uma rede genérica formada pela interligação de redes utilizando o **internet e *internetworking*** protocolo TCP/IP, por exemplo, três redes isoladas que decidem trocar informações entre si utilizando a arquitetura TCP/IP.