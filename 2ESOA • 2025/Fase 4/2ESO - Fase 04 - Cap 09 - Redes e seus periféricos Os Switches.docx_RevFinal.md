### Redes e seus periféricos: Os switches

## A UM PASSO DO TÃO SONHADO FULL STACK

# REDES E SEUS PERIFÉRICOS: OS SWITCHES

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Representação de uma topologia de rede local (LAN) em estrela e em

estrela estendida.......................................................................................................5

Figura 2 – Representação de um equipamento *switch*.............................................5

Figura 3 – Um exemplo de um Switch de 24 portas (24 interfaces de conexão com a

rede local)..................................................................................................................6

Figura 4 – Os endereçamentos utilizados em redes de comunicação e os modelos

em camadas..............................................................................................................7

Figura 5 – Representação da estrutura de um endereço MAC.................................8

Figura 6 – Uma rede local com quatro hosts e seus respectivos endereços ............9

Figura 7 – Um exemplo de tabela MAC na memória de um *switch*........................... 10

Figura 8 – Representação de portas de um *switch* associadas a três VLANs..........13

Figura 9 – Ligação entre switches com duas VLANs configuradas........................... 17

Figura 10 – Ligação entre *switches* utilizando portas *trunk*.......................................18

Figura 11 – Topologia em anel, com redundância e *loop* nas ligações entre os

*switches*.....................................................................................................................19

Figura 12 – Topologia em anel, com redundância e *loop* nas ligações entre os

*switches*.....................................................................................................................20

### SUMÁRIO

1 REDES E SEUS PERIFÉRICOS: OS SWITCHES.................................................4

1.1 Introdução...........................................................................................................4
1.2 *Switch*: Um dispositivo da camada de enlace .....................................................4
1.3 Endereço MAC....................................................................................................7
1.4 Tabelas de endereços MAC................................................................................8
1.5 Modos de operação e interfaces.........................................................................11
1.6 Half-duplex..........................................................................................................11
1.6.1 Full-duplex........................................................................................................11
1.7 Interfaces de camada 3 em um switch................................................................ 12
1.8 Virtual Local Area Network-VLAN .....................................................................13
2 TIPOS DE VLAN....................................................................................................15

2.1 VLAN baseada em portas...................................................................................15
2.2 VLAN Associados por Endereço MAC................................................................ 16
2.3 VLANS baseado em protocolos de rede............................................................. 16
2.4 Trunking..............................................................................................................17
2.5 Spanning Tree Protocol – STP............................................................................18
REFERÊNCIAS.........................................................................................................21

### 1 REDES E SEUS PERIFÉRICOS: OS SWITCHES

### 1.1 Introdução

O *switch* é um equipamento que possibilita a interconexão entre vários *hosts* em uma rede local (LAN, do inglês *Local Area Network*), utilizando um processo de comutação para receber quadros (*frames*) contendo os dados, processá-los e encaminhá-los a um *host* de destino por uma de suas interfaces (portas). Essencialmente, os *switches* utilizados em redes locais de comunicação são dispositivos com várias interfaces, também chamadas de portas, que operam na camada de enlace de dados (camada 2 do modelo OSI) e que examinam e usam endereços da subcamada de controle de acesso ao meio (endereços MAC) para transmitir ou filtrar o tráfego, além de permitir a interconexão entre *hosts* simulando uma conexão ponto a ponto. Neste capítulo estudaremos esse importante equipamento presente em praticamente todas as redes locais com mais de um *host* utilizando cabos metálicos como meio de transmissão.

### 1.2 Switch: Um dispositivo da camada de enlace

A topologia física da maioria das redes locais é baseada em um padrão da camada de enlace do modelo OSI (camada 2, equivalente à camada de acesso à rede do modelo TCP/IP) conhecido como **padrão Ethernet**. Nesse padrão, a topologia física mais comum é uma estrela ou uma estrela estendida. Isso significa que, na maioria das redes Ethernet, os dispositivos finais (*hosts*) geralmente estão conectados a um *switch* de rede local (um dispositivo que atua na camada 2 do modelo OSI) que estabelece conexões ponto a ponto.

Figura 1 – Representação de uma topologia de rede local (LAN) em estrela e em estrela estendida

Fonte: Elaborado pelo autor (2020)

Como pode ser observado na figura “Representação de uma topologia de rede local (LAN) em estrela e em estrela estendida”, um *switch* geralmente é representado por um símbolo composto de um retângulo com setas sobrepostas.

Figura 2 – Representação de um equipamento *switch*

Fonte: Elaborado pelo autor (2020)

O *switch* permite a conexão de *hosts* por meio de suas portas. É possível encontrar *switches* com diversos tamanhos, variando de 4 portas até 48 portas (ou mais em alguns modelos especiais), operando em velocidades que podem variar entre Fast Ethernet (100 Mbps) e 10 Gbps (ou mesmo maior, em modelos muito especializados). É possível também associar alguns modelos de *switches* para permitir a conexão de mais dispositivos a um mesmo segmento de rede, com maior número de portas. A figura “Um exemplo de um *switch* de 24 portas (24 interfaces de conexão com a rede local)” apresenta um *switch* de 24 interfaces de conexão (portas) com a rede

local. Em cada interface pode ser conectado um *host* formando uma topologia em estrela ou ainda, outro *switch*, formando uma topologia estrela estendida.

Figura 3 – Um exemplo de um Switch de 24 portas (24 interfaces de conexão com a rede local)

Fonte: TP-Link (2021)

Um *switch*, que atua na camada 2, executa o *switching (*escolha da porta para encaminhamento dos quadros) e a filtragem desses quadros com base apenas no endereço da camada de enlace de dados. Dessa forma, enquanto um roteador (que atua na camada 3 do modelo OSI) toma decisões de encaminhamento de pacotes (roteamento) com base no endereço IP, um *switch* toma decisões de encaminhamento de quadros (*switching*) com base no endereço de controle de acesso à mídia (endereço MAC), um endereço na interface de rede do *host* conectado à rede de comunicação. Cabe ressaltar que o endereço MAC associado a cada interface que conecta um dispositivo à rede recebe esse endereço no momento de sua fabricação. A figura “Os endereçamentos utilizados em redes de comunicação e os modelos em camadas” apresenta o posicionamento de um roteador e de um *switch* modelo OSI e no modelo TCP/IP e os respectivos endereços utilizados para o encaminhamento de pacotes (roteador) e quadros (*switch*).

Figura 4 – Os endereçamentos utilizados em redes de comunicação e os modelos em camadas

Fonte: Elaborado pelo autor (2020)

Os protocolos de rede (como a pilha de protocolos TCP/IP) e os aplicativos de usuário são transparentes ao *switch*. Isso significa que um switch não analisa detalhes de protocolo ou de aplicação para o encaminhamento de quadros: um *switch* toma decisão de encaminhamento de quadros apenas com base no endereço MAC. Um *switch* de camada 2 cria uma tabela de endereços MAC e utiliza essa tabela para tomar decisões de encaminhamento de quadros pelas suas interfaces (portas) de comunicação. Dessa forma, os *switches* de camada 2 encaminham quadros em uma rede local de forma independente, mas dependem dos roteadores para transmitir dados para outras redes.

### 1.3 Endereço MAC

Um endereço de controle de acesso à mídia (endereço MAC) de um dispositivo é um identificador único atribuído a uma interface de rede (ou *Network Interface* *Controller*, abreviado por NIC). Um endereço MAC pode ser referenciado como o “endereço gravado no NIC”, o “endereço de *hardware*”, o “endereço físico” ou o “endereço Ethernet”. O endereço MAC é formado por um conjunto de 6 bytes separados por dois pontos (“:”) ou hífen (“-”), sendo cada byte representado por dois algarismos na forma hexadecimal, por exemplo, "00:19:B9:FB:E2:58". É possível encontrar

também, de forma menos comum, uma representação utilizando “.” para separar grupos de 2 *bytes*, como, "0019.B9FB.E258". Cada algarismo em hexadecimal corresponde a uma palavra binária de 4 *bits*, desta forma, os 12 algarismos que formam o endereço totalizam 6 *bytes* (48 *bits*), como apresentado na figura “Representação da estrutura de um endereço MAC”.

Figura 5 – Representação da estrutura de um endereço MAC

Fonte: Elaborado pelo autor (2020)

Há uma padronização dos endereços MAC administrada pela IEEE (Institute of Electrical and Electronics Engineers) que define que os três primeiros *bytes*, chamados OUI (*organizationally unique identifier*), são destinados a identificação do fabricante (eles são gerenciados pela própria IEEE), como representado na figura “Representação da estrutura de um endereço MAC”. Os três últimos *bytes* são definidos pelo fabricante e o fabricante se torna responsável pelo controle da numeração de cada placa que produz. Apesar de ser único e gravado em *hardware*, o endereço MAC pode ser alterado em alguns casos por meio de técnicas específicas.

### 1.4 Tabelas de endereços MAC

Um *switch* determina como encaminhar quadros de dados que chegam por uma de suas portas utilizando uma tabela de endereços MAC criada por ele. Um *switch* cria sua tabela de endereços MAC, gravando os endereços MAC dos *hosts* conectados a cada uma de suas portas. Depois que um endereço MAC para um *host*

específico em uma porta específica estiver gravado na tabela de endereços, o *switch* saberá enviar, nas transmissões subsequentes, o tráfego destinado para esse host específico pela porta associada a ele. A figura “Uma rede local com quatro hosts e seus respectivos endereços MAC” apresenta uma topologia para uma rede local com quatro hosts e seus respectivos endereços MAC, enquanto a figura “Um exemplo de tabela MAC na memória de um *switch*” apresenta a tabela MAC construída pelo *switch* para essa rede.

Figura 6 – Uma rede local com quatro hosts e seus respectivos endereços MAC

Fonte: Elaborado pelo autor (2020)

Quando um quadro de dados de entrada for recebido por uma porta de um *switch* e o endereço MAC destino desse quadro não estiver na tabela, o *switch* encaminhará o quadro para todas as portas, exceto para a porta na qual ele foi recebido. Quando o *host* de destino responde, o *switch* grava o endereço MAC do host na tabela de endereços MAC, juntamente com o endereço MAC origem do quadro. Em redes com vários *switches* interconectados, as tabelas de endereços MAC registram vários endereços MAC para as portas que conectam os *switches*, que representa o conjunto de *hosts* conectados àquele *switch*. Assim, geralmente, as portas do *switch* usadas para interconectar dois *switches* têm vários endereços MAC gravados na tabela de endereços MAC.

Figura 7 – Um exemplo de tabela MAC na memória de um *switch*

Fonte: Elaborada pelo autor (2020)

Em resumo, a construção de uma tabela de endereços MAC se dá com as seguintes etapas:

- **Etapa 1:** O *switch* recebe um quadro de *broadcast* de um *host* por uma porta.
- **Etapa 2:** O *switch* insere o endereço MAC origem e a porta do *switch* que recebeu o quadro na tabela de endereços MAC.
- **Etapa 3:** Como o endereço destino é um *broadcast*, o *switch* envia o quadro para todas as portas, exceto aquela em que recebeu o quadro.
- **Etapa 4:** O dispositivo destino responde ao *broadcast* com um quadro endereçado ao *host* de origem.
- **Etapa 5:** O *switch* insere o endereço MAC do *host* que respondeu e o número da porta do *switch* que recebeu o quadro na tabela de endereços MAC. O endereço destino do quadro e da porta associada é então inserido na tabela de endereços MAC.
- **Etapa 6:** O *switch* pode agora enviar quadros entre os dispositivos de origem e de destino sem a necessidade de envio de *broadcasts*, pois tem as entradas na tabela de endereços que identificam as portas associadas.

### 1.5 Modos de operação e interfaces

Embora os protocolos de rede e aplicativos do usuário sejam transparentes aos *switches*, estes equipamentos podem operar em modos diferentes ao enviar quadros Ethernet em uma rede de comunicação. Uma das configurações mais básicas de um *switch* é a configuração duplex de cada porta individual conectada a cada *host*. Uma porta em um *switch* deve ser configurada para corresponder às configurações duplex do tipo de meio físico. Há dois tipos de configurações duplex usadas para comunicação em uma rede Ethernet: *half-duplex* e *full-duplex*.

### 1.6 Half-duplex

A comunicação em *half-duplex* baseia-se no fluxo de dados unidirecional em que o envio e o recebimento de dados não são realizados ao mesmo tempo. Isso é semelhante à maneira como os rádios bidirecionais (*walkie-talkies*) funcionam, em que apenas uma pessoa pode falar por vez. As comunicações em *half-duplex* apresentam problemas de desempenho devido à espera constante, pois os dados só podem fluir em uma direção por vez. As conexões em *half-duplex* costumam ser vistas em *hardware* mais antigo, como *hubs*. Os nós conectados a *hubs* que compartilham sua conexão a uma porta do *switch* devem operar no modo *half-duplex*, visto que os *hosts* devem ser capazes de detectar colisões. Os *hosts* podem operar no modo *half-duplex* se a placa de rede não puder ser configurada para operações em *full-duplex*. Nesse caso, a porta no *switch* também é padronizada no modo *half-duplex*. Devido a tais limitações, a comunicação em *full-duplex* substituiu a comunicação em *half-duplex* no *hardware* mais recente.

### 1.6.1 Full-duplex

Na comunicação em *full-duplex*, o fluxo de dados é bidirecional para que os dados possam ser enviados e recebidos ao mesmo tempo. A comunicação bidirecional aumenta o desempenho reduzindo o tempo de espera entre as transmissões. A maioria das placas de rede Ethernet, Fast Ethernet e Gigabit Ethernet atualmente no mercado oferece a capacidade *full-duplex*. No modo *full-duplex*, o

circuito de detecção de colisão é desativado. Os quadros enviados pelos dois hosts envolvidos na comunicação usam dois circuitos separados no cabo de rede. As conexões em *full-duplex* exigem um switch que suporte *full-duplex* ou uma conexão direta entre dois nós que suportem *full-duplex*. Os *hosts* que possuem interfaces de rede que suportem *full-duplex* devem ser conectados às portas do *switch* que são configuradas para operar em modo *full-duplex*. Na maioria dos *switches*, as portas Fast Ethernet e portas conhecidas como 10/100/1000, a configuração é automática. As portas operam no modo *half* ou *full-* *duplex* quando são definidas como 10 ou 100 Mb/s, mas quando configuradas como

1.000 Mbps elas operam apenas no modo *full-duplex*.
### 1.7 Interfaces de camada 3 em um switch

Os *switches* de alguns fabricantes podem possuir alguns tipos de interfaces de camada 3. Uma interface de camada 3 é aquela que permite o encaminhamento de pacotes IP para um destino com base no endereço IP. Nesse caso, dizemos que temos um *switch* (um dispositivo naturalmente de camada 2) operando também em camada 3. Os principais tipos de interfaces da camada 3 são:

- **Interface do *switch* virtual (SVI):** a interface lógica em um switch associado a uma rede local virtual (VLAN).
- **Porta Roteada:** a porta física em um *switch* de camada 3 configurado para atuar como uma porta do roteador.
- **EtherChannel de camada 3**: a interface lógica em um dispositivo associado a um pacote de portas roteadas. As portas roteadas (Camada 3) permitem que os *switches* atuem como
roteadores de forma eficaz. Cada porta nesse tipo de switch pode ser configurada como uma porta em uma rede IP independente. Os EtherChannels de camada 3 são usados para agrupar *links* Ethernet de Camada 3 entre os *switches* para agregar a largura de banda, normalmente em *uplinks*.

### 1.8 Virtual Local Area Network-VLAN

Uma rede local Virtual, comumente chamada de VLAN (do inglês *Virtual Local* *Area Network*), é uma rede logicamente independente, configurada em um *switch*. Uma VLAN pode ser vista como a divisão de uma rede local LAN em agrupamentos lógicos de hosts (agrupamento lógico) que tem a intenção de segmentar a rede em pequenos domínios de difusão de quadros (domínios de broadcast). Em resumo, a utilização de VLANs permite a divisão de uma rede local LAN, com um único domínio de *broadcast*, em redes locais menores (redes virtuais), cada uma com seu próprio domínio de *broadcast*. Essa divisão pode se dar por meio da criação de VLANs a partir da associação de portas de um *switch* às VLANs criadas (como se um *switch* fosse fisicamente dividido em *switches* menores). A ideia central da tecnologia VLAN é dividir uma LAN em segmentos lógicos em vez de físicos (sem a necessidade de remanejamento de equipamentos ou cabos). Uma LAN pode ser dividida em diversas LANs lógicas denominadas VLANs. As VLANs podem ser configuradas em *switches* projetados para aceitar essa configuração, não sendo uma técnica disponível em todos os switches disponíveis no mercado. Para configurar uma rede baseada em VLANs, o administrador da rede decide em quantas VLANs irá dividir sua rede LAN, quais computadores estarão em qual VLAN e qual será o nome de cada uma. A figura “Representação de portas de um *switch* associadas a três VLANs” representa um *switch* de 24 portas (inicialmente todas estavam na mesma VLAN, a VLAN *default*) com três novas VLANS criadas. Pela imagem temos:

Figura 8 – Representação de portas de um *switch* associadas a três VLANs

Fonte: Elaborada pelo autor (2020)

Ao analisar a figura “Representação de portas de um *switch* associadas a três VLANs”, observamos que algumas portas foram associadas a 3 VLANs (VLAN1, VLAN2 e VLAN3), enquanto algumas portas permaneceram na VLAN default. Assim, temos:

- VLAN default: portas 1,3, 5, 7, 9 e 10.
- VLAN 1: portas 2, 4, 6 e 8.
- VLAN 2: portas 11,12, 13, 14, 15 e 16.
- VLAN 3: portas de 17 a 24. Como apresentado, várias VLANs podem coexistir em um mesmo *switch* de
forma a dividir uma rede local (física) em mais de uma rede local (virtual), criando domínios de *broadcast* isolados. Uma VLAN também torna possível colocar em um mesmo domínio de *broadcast*, *hosts* com localizações físicas distintas e ligados a *switches* diferentes. O mecanismo mais básico das VLAN consiste na atribuição de cada uma das portas do *switch* a uma dada VLAN, de modo que haja comunicação direta apenas entre portas pertencentes à mesma VLAN. Pacotes recebidos pelo *host* em uma porta pertencente a uma VLAN, mesmo que sejam de *broadcast*, nunca são retransmitidos para portas pertencentes a VLANs diferentes (ou seja, cada VLAN é um domínio de broadcast independente). A atribuição de uma porta (física) de um *switch* a uma dada VLAN pode ser feita por intermédio de configuração (VLAN estáticas), ou então de forma automática (VLAN dinâmicas). No segundo caso, a atribuição de uma porta a uma VLAN pode fazer-se com base em critérios como o endereço MAC do *host* conectado a uma porta (critério de camada 2), do seu endereço IP (critério de camada 3), ou ainda por autenticação através do protocolo 802.1x.

### 2 TIPOS DE VLAN

As portas de um *switch* podem pertencer a uma ou mais VLANs. Para criar uma rede virtual em um *switch*, a porta de um *switch* deve ser associada à VLAN. Os métodos de associação de VLANs podem ser configurados para operar de forma estática ou dinâmica O método de associação de VLAN estática é o mais comum, sendo geralmente implantado em um ambiente de rede com poucos usuários. Nas VLANs do tipo estática, uma ou mais portas do *switch* são associadas a uma determinada VLAN e pertencerão a essa VLAN até que sejam alteradas as configurações. Após a criação da rede lógica VLAN, uma porta ou um conjunto de portas do *switch* é associado à VLAN criada. Os *hosts* conectados às portas irão pertencer as VLANs associadas. Caso um *host* mude de porta, poderá ocorrer deste *host* trocar de VLAN. Por este motivo, este método requer maior controle por parte do administrador. O método de atribuição de VLAN dinâmica funciona de maneira em que um dispositivo conectado a um segmento de rede receba uma atribuição de VLAN de forma automatizada. Utilizando aplicações que realizem este tipo de tarefa, é possível associar portas a VLANs por meio de endereçamento de *hardware* do *host* (o endereço MAC), por protocolos ou de forma autenticada.

### 2.1 VLAN baseada em portas

Alguns fabricantes usam os números de portas de *switches* como uma característica para a criação de VLANs. Por exemplo, o administrador pode definir que estações conectadas às portas 1, 2, 3 e 7 pertencem à VLAN 1; estações conectadas às portas 4, 10 e 12 pertencem à VLAN 2 e, assim por diante, como apresentado na figura “Representação de portas de um *switch* associadas a três VLANs”. No uso desta técnica, a porta do *switch* é associada a uma determinada VLAN sem levar em conta o *host* ou o sistema conectado à porta, mesmo que sejam oriundos de localidades diferentes. Este método apresenta como desvantagem o fato de que, quando se refere à conexão de um repetidor, um *hub* ou qualquer outro dispositivo de rede partilhado a

uma porta pertencente a uma VLAN, todos os equipamentos conectados a esse dispositivo passarão a fazer parte deste VLAN. Por outro lado, caso haja um deslocamento de uma porta para outra, como o movimento de um *host* de um local para um local diferente, fora do dispositivo ao qual se encontrava conectado, o administrador da rede terá de reconfigurar a VLAN associando este *host* à sua VLAN correspondente.

### 2.2 VLAN Associados por Endereço MAC

Outra forma de agrupamento de VLANs se faz por meio da utilização do endereço físico das interfaces de rede dos *hosts* (endereço MAC). Nesse método, o administrador de redes associa um endereço MAC de um host a uma determinada VLAN no *switch*. Assim, os *hosts* podem ser movidos para qualquer localização dentro da LAN que continuarão a fazer parte da mesma rede virtual (VLAN), sem qualquer reconfiguração posterior. Uma das desvantagens da implementação de VLANs com base nos endereços MAC é a exigência de que todos os *hosts* estejam configurados logo no início em pelo menos uma VLAN. Contudo, essa exigência de uma configuração prévia obrigatória, impede que *hosts* não autorizados se conectem à rede apresentando, assim, um acréscimo à segurança. Por outro lado, a atribuição inicial pode se tornar muito trabalhosa quando se trata de uma rede de grande porte, ou seja, uma rede que dispõe de um elevado número de *hosts*.

### 2.3 VLANS baseado em protocolos de rede

Em redes que utilizam diferentes protocolos de comunicação (IP, IPX, NetBIOS, Apple Talk) esta configuração pode ser usada para agrupar cada protocolo em uma VLAN diferente. Os Switches verificam cada pacote para identificar a qual rede virtual está associado por meio do tipo de protocolo usado. Apesar de se basear em endereçamento da camada de rede estes *switches* não realizam funções de roteamento, sendo restritamente usado para identificação e agrupamento das VLANs.

Neste tipo de configuração a identificação dos *hosts* que integram uma determinada VLAN é feita com base em informações da camada de rede, mas ainda assim, não se deve confundir esta etapa com a função de roteamento em redes de comunicação. A organização de VLANs por protocolo e a mobilidade física das estações de trabalho sem a necessidade de reconfiguração de endereços IP estão dentre as vantagens de se utilizar este tipo de VALN. Uma das desvantagens deste tipo de VLAN sobre os dois tipos anteriores está relacionado ao desemprenho. É necessário um tempo maior para a análise de endereços IP em pacotes de transmissão do que endereços MAC em quadros, o que pode inserir maior latência na comunicação.

### 2.4 Trunking

Uma porta em um *switch* inicialmente pertence e trafega dados de uma única VLAN. Dessa forma, originalmente quando um *switch* A é conectado a outro *switch*, o *switch* B, as duas portas envolvidas na conexão devem pertencer à mesma VLAN para que haja comunicação entre os *hosts* de uma mesma VLAN em *switches* diferentes. Caso haja mais de uma VLAN configuradas nos switches, deve-se utilizar uma conexão para cada VLAN, como apresentado na figura “Ligação entre *switches* com duas VLANs configuradas”.

Figura 9 – Ligação entre switches com duas VLANs configuradas

Fonte: Elaborada pelo autor (2020)

Entretanto, esse tipo de ligação consumirá portas e cabos, sendo necessária a sua otimização. A solução encontrada foi a possibilidade de associar uma porta de conexão do *switch* a mais de uma VLAN, permitindo que por essa porta trafeguem dados de mais de um tipo de VLAN. A esse tipo de configuração de porta é dado o nome de **tronco** (no inglês, *trunk*).

Assim, uma porta tronco é uma porta que carrega o tráfego de múltiplas VLANs e pertence, por *default,* a todas as VLANs configuradas no *switch*. Uma porta tronco permitirá, então, o tráfego de dados de mais de uma VLAN, economizando ligações entre os *switches*, como apresentado na figura “Ligação entre switches utilizando portas *trunk*”.

Figura 10 – Ligação entre *switches* utilizando portas *trunk*

Fonte: Elaborada pelo autor (2020)

### 2.5 Spanning Tree Protocol – STP

O *Spanning Tree Protocol* (normalmente referenciado pelo acrônimo STP) é um protocolo para equipamentos de rede que permite resolver problemas de *loop* em uma topologia com anéis nas ligações, auxiliando na melhor performance da rede. A função básica do STP é evitar *loops* em transmissão *broadcast* que passem por *switches*. O protocolo STP possibilita a inclusão de ligações redundantes, provendo caminhos alternativos no caso de falha de uma dessas ligações. Nesse contexto, ele serve para evitar a formação de *loops* entre os equipamentos e permitir a ativação e desativação automática dos caminhos alternativos. A figura “Topologia em anel, com redundância e *loop* nas ligações entre os *switches*” apresenta uma topologia em anel, em que é possível observar um loop na ligação entre os *switches*.

Figura 11 – Topologia em anel, com redundância e *loop* nas ligações entre os *switches*

Fonte: Elaborada pelo autor (2020)

Considerando o cenário da figura “Topologia em anel, com redundância e *loop* nas ligações entre os *switches*”, a existência de *loop* na ligação entre os switches impossibilita o funcionamento da rede sem a utilização de um protocolo *Spanning* *Tree*. O algoritmo de ***Spanning Tree*** determina qual é o caminho mais eficiente (de menor custo) entre cada segmento separado por *switches* e, deixará os demais caminhos que formam o loop desativados. Caso ocorra um problema nesse caminho, o algoritmo irá recalcular, entre os existentes, o novo caminho mais eficiente, habilitando-o automaticamente. O nome deriva do algoritmo *spanning tree* em teoria dos grafos. O protocolo *Spanning Tree* (STP) é um protocolo de rede que garante uma topologia livre de *loop* para qualquer LAN Ethernet e é padronizado como IEEE

802.1D. Como o nome sugere, este protocolo cria uma árvore de expansão dentro de uma rede de malha de conectados a pontes de camada 2 (tipicamente Ethernet) e desativa os *links* que não fazem parte da árvore de expansão, deixando um único caminho ativo entre dois nós da rede, como apresentado a seguir.

Figura 12 – Topologia em anel, com redundância e *loop* nas ligações entre os *switches*

Fonte: Elaborada pelo autor (2020)
 Analisando a figura “Topologia em anel, com redundância e loop nas ligações entre os switches” vemos que os *switches* configurados com o protocolo *Spanning* *Tree*, escolheram um caminho para ser desabilitado. Isso ocorreu com o Switch1 marcando uma de suas portas como porta não ativa (*Non-Designed Port*) e mantendo as demais como portas ativas (*Designed Port*). Caso haja um problema em algum dos *links* ativos, os *switches* automaticamente irão refazer a configuração, ativando e desativando *links* até que haja uma topologia funcional e livre de *loops*.

### REFERÊNCIAS

COMER, D. **Redes de Computadores e Internet**. 6 ed. São Paulo: Editora Bookman,

2016. FOROUZAN, B. A.; MOSHARRAF, F. **Redes de Computadores: uma abordagem** **top-down**.São Paulo: editora AMGH, 2013. KUROSE, J. F.; ROSS, K. W. **Redes de Computadores e a Internet: uma** **abordagem top-down**. 7 ed. São Paulo: Editora Pearson Universidades, 2016. TANENBAUM, A. S. **Redes de Computadores**. 5 ed. São Paulo: Editora Pearson Universidades, 2011. TP-LINK. **Switch Gigabit de mesa ou montável em rack de 24 portas.** Disponível em: <[https://www.tp-link.com/br/business-networking/unmanaged-switch/tl-](https://www.tp-link.com/br/business-networking/unmanaged-switch/tl-) sg1024d/>. Acesso em: 30 abr. 2024. STALLINGS, W. **Redes e sistemas de comunicação de dados**. 2 ed. São Paulo: Editora GEN LTC, 2017.