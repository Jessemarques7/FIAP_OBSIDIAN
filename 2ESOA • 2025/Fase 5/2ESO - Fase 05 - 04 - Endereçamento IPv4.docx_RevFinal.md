### Endereçamento IPv4

## UTILIZANDO A PRÁTICA COM BASE NA TEORIA

# ENDEREÇAMENTO IPV4

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – As camadas no modelo de referência OSI/ISO e no modelo da arquitetura

TCP/IP....................................................................................................................... 5

Figura 2 – Representação para o endereço IPv4 131.108.122.204......................... 8

Figura 3 – Três redes distintas conectadas a um dispositivo roteador..................... 10

Figura 4 – As classes de endereços IPv4................................................................. 11

Figura 5 – Classe A para endereços IPv4................................................................. 12

Figura 6 – Um exemplo de endereço IPv4 na classe A............................................ 13

Figura 7 – Classe B para endereços IPv4................................................................. 14

Figura 8 – Exemplo de um endereço IPv4 na classe B............................................ 15

Figura 9 – Classe C para endereços IPv4................................................................ 15

Figura 10 – Exemplo de endereço IPv4 na classe C................................................ 17

Figura 11 – Classe E para endereços IPv4............................................................... 17

Figura 12 – Representação da utilização de máscara de rede (200.18.160.130)

.................................................................................................................................. 23

Figura 13 – Representação da utilização de máscara de rede (200.18.X.X)............ 25

Figura 14 – Representação de uma rede com estrutura de endereçamento

CIDR/VLSM............................................................................................................... 29

### LISTA DE TABELAS

Tabela 1 – Endereços IPv4 reservados para endereçamento privado..................... 19

### SUMÁRIO

1 ENDEREÇAMENTO IPV4...................................................................................... 5

1.1 A arquitetura TCP/IP........................................................................................... 5
1.1.1 O protocolo IP .................................................................................................. 6
1.1.2 Endereços IP versão 4 (IPv4).......................................................................... 7
1.1.3 Classes de endereçamento de IPv4................................................................ 11

1.1.3.1 Classe A	12
1.1.3.2 Classe B	13
1.1.3.3 Classe C	15
1.1.3.4 Classe D e E	17
1.1.4 Endereçamento IPv4 em redes privadas......................................................... 18
1.1.5 CIDR (Classless Inter-Domain Routing)........................................................... 20
1.1.5.1 Endereçamento em sub-redes	22
1.1.5.2 Flexibilidade de endereçamento: VLSM (Variable Length Subnet Masks)	25

CONSIDERAÇÕES FINAIS...................................................................................... 30
REFERÊNCIAS......................................................................................................... 31
GLOSSÁRIO............................................................................................................. 32

### 1 ENDEREÇAMENTO IPV4

### 1.1 A arquitetura TCP/IP

TCP/IP é um acrônimo para o termo ***Transmission Control*** ***Protocol/Internet Protocol**.* Faz referência a uma arquitetura que consiste em um conjunto de protocolos de comunicação na qual dois dos mais importantes protocolos (o IP e o TCP) deram seus nomes à arquitetura. Por isso, a arquitetura TCP/IP é, na maioria das vezes, referenciada como Protocolos TCP/IP ou, simplesmente, **Protocolo TCP/IP**.

Como vimos, a arquitetura TCP/IP, assim como o modelo de referência OSI da ISO, realiza a divisão de funções do sistema de comunicação de redes em uma estrutura de camadas. Na arquitetura TCP/IP, as camadas são: **aplicação,** **transporte, rede e acesso à rede.** Assim como no modelo de referência OSI/ISO, as camadas da arquitetura TCP/IP são representadas por uma pilha, como ilustrado na figura “As camadas no modelo de referência OSI/ISO e no modelo da arquitetura TCP/IP”.

Figura 1 – As camadas no modelo de referência OSI/ISO e no modelo da arquitetura TCP/IP

Fonte: Elaborado pelo autor (2019)

Neste capítulo, o foco de estudo é a camada de rede, uma camada que possui dentre suas funções prover um esquema de endereçamento para identificação de *hosts* na rede de comunicação. Para entender a importância disso, imagine o envio de uma encomenda entre duas pessoas (ou duas empresas) localizadas em qualquer lugar do planeta. Para que a encomenda parta de uma origem e alcance um destino, com identificação de quem enviou, serão necessários dois endereços exclusivos: o endereço de origem da encomenda e o endereço de destino da encomenda. De forma análoga, para que haja comunicação entre dois *hosts* em uma rede de comunicação serão necessários no mínimo dois endereços: o endereço do *host* de origem e o endereço do *host* de destino! Então, na camada de rede da arquitetura TCP/IP há um serviço de endereçamento fornecido pelo protocolo IP (*Internet Protocol*): o endereço IP.

### 1.1.1 O protocolo IP

O protocolo IP é parte da arquitetura TCP/IP e é responsável pela comunicação entre *hosts* conectados em redes de comunicação que utilizam a arquitetura de rede TCP/IP. O protocolo IP provê a capacidade de comunicação entre cada elemento componente da rede (*host*) para permitir o transporte de uma mensagem de uma origem até o destino. As funções mais importantes realizadas pelo protocolo IP são:

(1) A atribuição de um esquema de endereçamento para os *hosts* (alvo de
estudo nesse capítulo).

(2) Prover capacidade de rotear (escolher o melhor caminho) e tomar
decisões de roteamento para o transporte das mensagens entre os elementos que interligam as redes (alvo de estudo posterior).

Um ponto importante é que todo dispositivo (*host*) em uma rede de comunicação que utiliza a arquitetura TCP/IP precisará, no mínimo, de um endereço exclusivo para identificá-lo. Esse esquema de endereçamento é fornecido por um dos protocolos que compõem a arquitetura TCP/IP: o **protocolo IP**.

O esquema de endereçamento provido pelo protocolo IP possui versões, sendo a versão 4 (IPv4) uma versão importante, ainda presente em muitas redes de

comunicação ao redor do mundo, mas que vem sendo substituída gradativamente pela versão 6 (IPv6).

### 1.1.2 Endereços IP versão 4 (IPv4)

O protocolo de Internet versão 4 (IPv4) é a quarta versão do protocolo de Internet (IP) e foi implementado para a construção da ARPANET. Essa versão do Protocolo IP ainda é responsável pelo endereçamento de dispositivos e roteamento da maior parte do tráfego da Internet, apesar da contínua implementação de um sucessor desse protocolo, o IPv6. O IPv4 está descrito no Internet Engineering Task Force (IETF) na publicação RFC 791 (de setembro de 1981), em substituição a anterior definição (RFC 760, de janeiro de 1980), e opera em um modelo de entrega dos pacotes de comunicação por “melhor esforço” (*best effort*), em que não há garantia da entrega dos pacotes ao seu destino, nem há garantia da entrega na sequência correta ou ainda, que não haverá a duplicação de pacotes na entrega. Porém, para garantir uma comunicação entre dois dispositivos na rede comunicação, estes aspectos, incluindo a integridade dos dados, são cuidadosamente abordados por uma camada superior de protocolo de transporte, tais como o protocolo de controle de transmissão (*Transmission Control Protocol*- TCP).

Um Endereço IPv4 é um endereço lógico de 32 *bits*, escrito em 4 octetos (4 conjuntos de oito *bits*) representados em decimal, cada um variando de O a 255. Os números são separados por pontos. Por exemplo: **131.108.122.204** é um endereço IPv4 válido para um *host* e sua notação em binário seria **10000011.01101100.01111010.11001100.**

Cada endereço IP engloba duas partes: uma parte que serve como identificador da rede e outra parte que serve como o identificador do *host*. O identificador da rede identifica a rede onde se encontram todos os *hosts* da mesma rede local. O identificador do *host* identifica um dispositivo em uma rede local, como um computador, um *smartphone*, um *tablet* ou um roteador. Assim, o protocolo IPv4 utiliza parte do endereço para definir **a rede** ao qual o *host* pertence (prefixo) e parte para especificar **o *host* dentro dessa rede** (sufixo).

Caso fossem utilizados, por exemplo, 2 *bytes* de um endereço IPv4 para definir a rede e os outros 2 *bytes* para definir o *host*, a estrutura de endereçamento IPv4 permitiria criar 65.536 redes, com 65.536 endereços em cada uma. Uma vez que utiliza endereços de 32 *bits*, o IPv4 limita o número de endereços em

4.294.967.296 (2
32 ) endereços.

Como vimos, cada *host* que esteja utilizando a arquitetura TCP/IP exige pelo menos **um endereço IP exclusivo**. Ou seja, cada interface ativa de conexão à rede em um *host* precisará de um endereço IP. A exclusividade de endereço deve ser sempre mantida, principalmente ao se conectar à Internet.

O endereço IPv4 **131.108.122.204** está sendo usado como exemplo na figura “Representação para o endereço IPv4 131.108.122.204”.

Figura 2 – Representação para o endereço IPv4 131.108.122.204

Fonte: Elaborado pelo autor (2019)

### Para pensar:

No cenário estudado até o momento temos alguns problemas:

1. Somente 65.536 redes no mundo todo poderiam acessar a Internet.
2. Em uma rede, o número máximo de *hosts* seria em torno de 65.534 e redes
domésticas ou redes de pequenas empresas “desperdiçariam” endereços IP com seu pequeno número de *hosts*.

3. Não há endereços suficientes ao se considerar a estimativa de crescimento
mundial.

Agora analise o seguinte exemplo: A figura “Três redes distintas conectadas a um dispositivo roteador” ilustra uma situação em que há três segmentos de redes locais interconectados por um dispositivo roteador com três interfaces de conexão. Olhando para os endereços IPv4 atribuídos a cada *host* (PC) você pode notar, por exemplo, que um grupo de *hosts* conectados a um dos segmentos de rede local tem os endereços IPv4 da forma **200.1.2.X**. Isto é, compartilham os 24 *bits* mais à esquerda do endereço IP. Assim, podemos dizer que esta parte do endereço forma o identificador da rede local e que os 8 *bits* restantes permitem identificar cada *host* desta rede local (**.10** e

**.20**). O endereço da rede local seria **200.1.2.0 /24**, em que a notação **“/24”** é também conhecida como máscara de rede e indica que os 24 *bits* mais à esquerda dos 32 *bits* do endereço IPv4 identificam a rede.

Figura 3 – Três redes distintas conectadas a um dispositivo roteador

Fonte: Elaborado pelo autor (2019)
 Um endereço IPv4 identifica a interface de conexão de um *host* à rede. Caso o *host* tenha mais de uma interface de conexão (interface de rede), mais de um endereço IPv4 será necessário. Observe então que cada *host* precisará de pelo menos um endereço IPv4 exclusivo. Alguns endereços são reservados para funções especiais:
- **Endereço de rede:** Identifica a própria rede e não uma interface de rede específica, representado por todos os *bits* de *host* com o valor 0 (ZERO).
- **Endereço de *broadcast*:** Um endereço que não é atribuído a nenhuma interface de rede, mas pode ser utilizado para envio de uma comunicação a todos os *hosts* em uma rede específica. Esse endereço é representado por todos os *bits* de *host* com o valor 1 (um). Desta forma, para cada rede o primeiro endereço (endereço de rede) e o último (endereço de *broadcast*) são reservados e não podem ser usados por interfaces de rede. Ou seja, em cada rede há dois endereços que não podem ser atribuídos a *hosts:* o endereço de rede e o endereço de *broadcast*.
- **Endereço de *loopback*:** Um endereço utilizado por serviços instalados em um *host* para comunicação de testes no próprio *host*. Serve para realizar um teste enviando uma mensagem para o próprio *host*, ficando a mensagem no nível IP, sem ser enviada à rede. Este endereço é **127.0.0.1** e permite a comunicação interprocessos (entre aplicações) situados no mesmo *host*.

Para garantir endereços exclusivos em âmbito mundial, os endereços IPv4 são distribuídos (licenciados) a partir de uma localização central. Para os domínios Internet no Brasil, essa distribuição fica a carga do Comitê Gestor da Internet no Brasil ([http://cgi.br](http://cgi.br)).

### 1.1.3 Classes de endereçamento de IPv4

Quando a arquitetura IPv4 foi criada, existiam quatro classes básicas de licenças para endereços IPv4, cada uma especificando uma gama de endereços que pudessem ser atribuídos à licença de redes IPv4 e ainda, uma quinta classe que foi reservada para estudos e desenvolvimentos futuros, como ilustrado na figura “As classes de endereços IPv4”.

Figura 4 – As classes de endereços IPv4

Fonte: Elaborado pelo autor (2019)

Das cinco classes de endereço IP, os endereços atribuídos a *host* são classe A, B ou C. Na figura, as classes de endereços IPv4, o prefixo identifica um endereço de rede, enquanto o sufixo indica o endereço do *host* naquela rede. Por exemplo, em um endereço IPv4 classe A **10.252.253.15**, o endereço **10.0.0.0** irá indicar a rede. De mesma forma, a parte **.252.253.15** indicará exclusivamente um *host* dentro da rede **10.0.0.0**.

### 1.1.3.1 Classe A

Na classe A, os primeiros 8 *bits* identificavam a rede e os últimos 24 *bits* poderiam ser atribuídos aos *hosts* nesta rede, o que permitiria 224 endereços. Pode- se dizer ainda que, nos endereços da classe A, o primeiro *byte* indica o endereço de rede e os três *bytes* restantes indicam o endereço de *host*. Outra característica da classe A é que o primeiro bit dos endereços é sempre 0. Considerando que os números com o primeiro *bit* em 0 vão de 0 a 127 e descartando os endereços de rede 0 e 127 (reservados), podemos ter então 126 redes com até 16.777.214 hosts, como demonstrado na figura “Classe A para endereços IPv4”.

Figura 5 – Classe A para endereços IPv4

Fonte: Elaborado pelo autor (2019)

Observe na figura que 3 octetos (3 *bytes*) são reservados para *host* na classe

A. Considerando que o maior número que conseguimos escrever com 1 byte é 256 (2 8 ), temos:
**256 x 256 x 256 = 16.777.216** endereços*

* Menos os dois endereços inválidos para host: **X.0.0.0** (que será utilizado para endereçar a rede) e **X.255.255.255** (que será utilizado como endereço de *broadcast* na rede). Um exemplo de endereço na classe A é apresentado a seguir:

Figura 6 – Um exemplo de endereço IPv4 na classe A

Fonte: Elaborado pelo autor (2019)

### 1.1.3.2 Classe B

Nos endereços da Classe B os dois primeiros *bytes* indicam o endereço de rede e os dois *bytes* restantes indicam o endereço de *host*. Os dois primeiros *bits* do primeiro *byte* dos endereços da classe B são sempre 1 e 0. Com a combinação dos seis *bits* restantes do primeiro *byte* e o segundo *byte* podemos ter:

### 64(26) x 256 = 16.384 redes

Na classe B o espaço de endereçamento para hosts seria de 216 endereços.

Observe na figura “Classe B para endereços IPv4” que 2 octetos (2 *bytes*) são reservados para *host* na Classe B.

Figura 7 – Classe B para endereços IPv4

Fonte: Elaborado pelo autor (2019)

Considerando que o maior número que conseguimos escrever com 1 byte é 256 (2 8 ), temos que cada rede comporta até 65.534 hosts:

### 256 x 256 = 65.536 endereços*

* Menos os dois endereços inválidos para *host*: **X.X.0.0** (que será utilizado para endereçar a rede) e **X.X.255.255** (que será utilizado como endereço de *broadcast* na rede). Os endereços de redes possíveis em uma Classe B são:
### de 128.0.0.0 a 191.255.0.0

Os detalhes de um endereço Classe B, o endereço **191.168.13.20**, podem ser observados na figura “Exemplo de um endereço IPv4 na Classe B”.

Figura 8 – Exemplo de um endereço IPv4 na classe B

Fonte: Elaborado pelo autor (2019)

### 1.1.3.3 Classe C

Nos endereços da classe C os três primeiros *bytes* indicam o endereço de rede e o *byte* restante indica o endereço de *host*. Os três primeiros *bits* dos primeiro byte dos endereços da classe C são sempre **1, 1 e 0**, como pode ser observado na figura “Classe C para endereços IPv4”.

Figura 9 – Classe C para endereços IPv4

Fonte: Elaborado pelo autor (2019)

Com a combinação dos cinco *bits* restantes do primeiro *byte* e o segundo e terceiro *bytes*, podemos ter:

32 (2) x 256x 256 = 2.097.152 **redes**.

Observe na figura “Classe C para endereços IPv4” que 1 octeto (1 byte) é reservado para *host* na classe C. Considerando que o maior número que conseguimos escrever com 1 *byte* é 256 (2 8 ), temos que cada rede comporta até 254 *hosts*:

**256** *endereços**

* Menos os dois endereços inválidos para *host*: X.X.X.0 (que será utilizado para endereçar a rede) e **X.X.X.255** (que será utilizado como endereço de *broadcast* na rede). Dessa forma, cada rede classe C comporta no máximo 254 *hosts* (pois 0 e 255 são reservados, respectivamente, para identificar a rede e o endereço de broadcast). Os endereços de redes na classe C são:
### de 192.0.0.0 a 223.255.255.0

Um exemplo de endereço IP na classe C é apresentado na figura “Exemplo de endereço IPv4 na Classe C”.

Figura 10 – Exemplo de endereço IPv4 na classe C

Fonte: Elaborado pelo autor (2019)

### 1.1.3.4 Classe D e E

Os endereços da Classe D são utilizados para mensagens *multicast*, ou mensagens de grupo. Um grupo *multicast* pode conter diversos *hosts* e todos os hosts que tiverem se cadastrado num grupo *multicast* receberão as mensagens enviadas para o grupo. Essa técnica é utilizada para a difusão de informações, como programas de TV e rádio via TCP/IP.

Já a classe E foi reservada para pesquisa e estudos futuros, não estando disponível para alocação de endereçamento a *hosts*. Os quatro primeiros *bits* do primeiro *byte* dos endereços da Classe E são sempre todos 1, como na figura “Classe E para endereços IPv4”.

Figura 11 – Classe E para endereços IPv4

Fonte: Elaborado pelo autor (2019)

Dessa forma, os endereços reservados na classe E são:

### de 240.0.0.0 a 255.0.0.0

### 1.1.4 Endereçamento IPv4 em redes privadas

No endereçamento IPv4 há também o conceito de rede privada (*private* *network*), que consiste em uma rede que utiliza um espaço privado de endereços IP, seguindo os padrões estabelecidos pela RFC 1918 para redes IPv4.

Seguindo a RFC, há blocos de endereços IPv4 que são reservados para uso por *hosts* que precisam se comunicar com outros *hosts* em uma rede privada (**que** **não faz parte da Internet**). Assim, uma vez que não fazem parte da Internet, não precisam “gastar” endereços IPv4 exclusivos e destinados à Internet (conhecidos como endereços IPv4 públicos). Dessa forma, podem fazer uso de faixas de endereçamento IP específicas para redes privadas (conhecidas como faixas de endereço IPv4 privado). Entretanto, quando *hosts* de rede privada (utilizando endereço IP privado) precisarem se conectar à Internet precisarão ter seus endereços privados traduzidos para endereços IPv4 públicos. Esse processo é realizado pelo roteador (*gateway*) no momento do encaminhamento do pacote de dados da rede local que utiliza o endereço IP privado para a rede pública e recebe o nome de NAT (*Network Address* *Translation*). O NAT será objeto de estudo futuro neste módulo.

A utilização de endereçamento IPv4 privados é muito comum nas redes locais domésticas e em boa parte das pequenas redes de comunicação, uma vez que não há a necessidade de que todos os *hosts* da rede possuam um IPv4 público. Outra razão que torna importante os IPs privados é o número limitado de IPs públicos disponíveis. Por enquanto, é preciso ter em mente que os endereços IPv4 atualmente reservados a redes privadas na Internet são apresentados na tabela “Endereços IPv4 reservados para endereçamento privado”.

**Número de endereços**

|Faixa de|Classe|Maior bloco|
|---|---|---|
|endereços IP|Original|CIDR|

**Nome** **IP**

De **10.0.0.0** a 8-bit block 16.777.216 Uma classe A 10.0.0.0 /8

**10.255.255.255** De **172.16.0.0** a
12-bit block 1.048.576 16 classes B 172.16.0.0 /12

**172.31.255.255** De **192.168.0.0** a
16-bit block 65.536 256 classes C 192.168.0.0 /16

**192.168.255.255** De **169.254.0.0** a
16-bit block 65.536 Uma classe B 169.254.0.0 /16

**169.254.255.255**
Tabela 1 – Endereços IPv4 reservados para endereçamento privado

Fonte: Elaborado pelo autor (2019)

Uma vez que o núcleo da Internet precisa de endereçamento IP público para realizar a troca de informações na Internet, os equipamentos desse núcleo (os roteadores) são configurados para descartar qualquer tráfego que use um IP privado. Este isolamento garante que uma rede privada tenha uma maior segurança, pois não é possível, em geral, ao mundo externo criar uma conexão direta a um *host* que use um IP privado. Como as conexões não podem ser feitas entre diferentes redes privadas por meio da Internet, diferentes organizações podem usar a mesma faixa de IP privado sem que haja conflitos. Assim, sempre que um dispositivo em uma rede que utiliza equipamento de endereçamento IP privado precisar se comunicar com outras redes utilizando a Internet, será necessário que haja um *gateway* para garantir que a rede externa seja vista com um endereço que seja "real" (ou endereço IP público) de maneira que o roteador permita a comunicação. Normalmente, este *gateway* será um serviço NAT

ou um servidor *proxy*. Isso, porém, pode causar problemas ao se tentar conectar redes que usem os mesmos endereços privados.

### 1.1.5 CIDR (Classless Inter-Domain Routing)

Na prática, as classes de endereçamento não são mais utilizadas em sua forma original no endereçamento de *hosts* em arquitetura de endereçamento IPv4 atualmente. Isso ocorre visto que, com o crescimento do número de organizações de pequeno e médio porte, o espaço de endereçamento IPv4 ficou limitado. Entretanto, a compreensão dos conceitos associados ao esquema de classes de endereçamento IPv4 é fundamental para a compreensão da estrutura relacionada à forma como os endereços são empregados hoje. Por exemplo, uma rede classe C (com 3 *bytes* para identificar rede, ou seja, 24 *bits* ou /24) pode endereçar até 254 *hosts*, o que pode ser muito pouco para muitas organizações. Já uma classe B (com 2 *bytes* para identificar a rede, isto é, 16 *bits* ou /16), poderia acomodar até 65.534 *hosts*, o que seria demais para uma organização com, por exemplo, 2000 computadores. Esse problema foi resolvido pelo IETF com a definição do padrão chamado CIDR (C*lassless Inter-Domain* *Routing*), que permite as organizações obterem um **identificador de rede com** **qualquer tamanho** (e não mais ficando limitado ao tamanho das Classes A, B ou

C). O CIDR foi introduzido em 1993 como um refinamento para a forma como o tráfego era conduzido pelas redes que utilizavam o protocolo IPv4. Apesar das possibilidades que a criação das classes de endereços proporcionou, a estrutura ainda era pouco flexível, causando o desperdício de endereços IPv4. Por exemplo, uma rede doméstica ou de uma pequena empresa com 10 *hosts* utilizaria toda uma classe C de endereços (254 *hosts*), desperdiçando muitos endereços, ou pior, uma empresa com 300 computadores precisaria utilizar uma classe B que comporta até 65.534 *hosts*, desperdiçando 65.234 endereços. Para resolver esse problema, esquema CIDR foi introduzido, no qual a divisão do endereço IP em endereço de rede e endereço de *host* não é mais determinada pela classe do endereço, mas pela máscara de sub-rede, que indica quantos *bits* compõem o endereço de rede.

A notação utilizada pelo CIDR é **A.B.C.D/x**, em que o x é a máscara de rede que indica o número de bits reservados para a identificação da rede. Por exemplo, uma organização com 2000 computadores poderia solicitar um bloco de 2048 endereços, cuja notação seria A.B.C.D/21, e indica que os primeiros 21 *bits* identificam a rede e os 11 *bits* restantes (211 =2048) caracterizam o espaço de endereçamento. No caso de uma rede interna a uma organização utilizando, por exemplo, o endereçando 10.50.0.0/16 (classe B privada) é possível atribuir internamente até

65.536 endereços. Como visto anteriormente, alguns endereços IP têm utilização especial, por convenção, um endereço de rede tem o campo identificador de *host* com todos os *bits* iguais a 0. Pode-se também fazer referência a todos os *hosts* de uma rede por meio de um endereço de *broadcast*, no qual todos os bits são iguais a
1. Um endereço com todos os 32 *bits* iguais a 1 é considerado um endereço de *broadcast* para a rede do *host* origem da comunicação. Já foi definido também que o endereço 127.0.0.0 é reservado para realização de testes de comunicação nos hosts (*loopback*) e para comunicação entre processos do mesmo *host*. A forma original de dividir o endereçamento IP em rede e *host*, foi feita por meio de classes. Um endereçamento de classe A consiste, como visto, em endereços que tem uma porção de identificação de rede de 1 *byte* e uma porção de identificação de *host* de 3 *bytes*. Desta forma, é possível endereçar até 256 redes com 2 elevado a 32 *hosts*. Um endereçamento de classe B utiliza 2 *bytes* para rede e 2 *bytes* para *host*, enquanto um endereço de classe C utiliza 3 *bytes* para rede e 1 *byte* para *host*. Para permitir a distinção de uma classe de endereço para outra, utilizou-se os primeiros *bits* do primeiro *byte* para estabelecer a distinção, como visto na figura “As classes de endereços IPv4”. Nesta forma de divisão é possível acomodar um pequeno número de redes muito grandes (classe A) e um grande número de redes pequenas (classe C). Como visto, essa forma de divisão é histórica e não é mais empregada na Internet devido ao uso de uma variação que é a sub-rede, o que veremos na próxima seção.

### 1.1.5.1 Endereçamento em sub-redes

A divisão de endereçamento IPv4 tradicional da Internet, em classes, apresentou problemas de eficiência na distribuição de endereços. Cada rede na Internet, tenha ela 5, 200, 2000 ou 30 *hosts,* deveria ser compatível com uma das classes de endereços.

O número de redes interligando-se à Internet a partir de 1988 aumentou, causando o agravamento do problema de disponibilidade de endereços na Internet, especialmente o desperdício de endereços em classes C e B. Desta forma, buscou- se alternativas para aumentar o número de endereços de rede disponíveis sem afetar o funcionamento dos sistemas existentes. A melhor alternativa foi flexibilizar o conceito de classes, em que a divisão entre rede e *host* ocorria somente a cada 8 *bits* (cada octeto). A solução encontrada foi utilizar a identificação de rede e *host* no endereçamento IP de forma variável, podendo utilizar qualquer quantidade de *bits* e não mais múltiplos de 8 *bits*, conforme ocorria anteriormente. Um identificador adicional, a **máscara** de rede, identifica em um endereço IP, que porção de *bits* é utilizada para identificar a rede e que porção de *bits* é utilizada para identificar o *host*. Assim como em um endereço IPv4, a máscara de rede é formada por 4 *bytes* com uma sequência contínua de 1 s, seguida de uma sequência de 0 s. A porção de *bits* em 1 identifica quais *bits* são utilizados para identificar a rede no endereço e a porção de bits em 0, identifica que *bits* do endereço identificam o *host*.

A máscara pode ser compreendida também como um número inteiro que diz a quantidade de *bits* 1 utilizados. Por exemplo, uma máscara com valor

255.255.255.192, poderia ser representada como /26. Este tipo de notação é
empregado em protocolos de roteamento mais recentes.

As máscaras associadas originalmente às classes A, B e C são um subconjunto das possibilidades do esquema utilizado atualmente, conforme mostrado abaixo:

- **Classe A:** máscara equivalente = 255.0.0.0
- **Classe B:** máscara equivalente = 255.255.0.0
- **Classe C:** máscara equivalente = 255.255.255.0
Um exemplo de utilização de máscara para o endereço IPv4

200.18.160.130 é ilustrado na figura “Representação da utilização de máscara de rede.”
Figura 12 – Representação da utilização de máscara de rede (200.18.160.130)

Fonte: Elaborado pelo autor (2019)
 Observando a figura, identificamos que no endereço **200.18.160.X** a parte de rede possui 26 *bits* para identificar a rede e os 6 *bits* restantes para identificar os *hosts*. Desta forma, o endereço **200.18.160.0** da antiga classe C, fornecido a um conjunto de redes pode ser dividido em quatro redes com as identificações abaixo. Note que os 4 endereços de rede são independentes entre si. Elas podem ser empregadas em redes completamente separadas, e até mesmo serem utilizadas em organizações distintas. Para facilitar a compreensão, a representação a seguir está no formato:

decimal.decimal.decimal.binário.

200.18.160.[00XXXXXX]
200.18.160.[01XXXXXX]
200.18.160.[10XXXXXX]
200.18.160.[11XXXXXX] Acerca da identificação da rede, são utilizados os mesmos critérios anteriores,
ou seja, todos os *bits* de identificação do *host* são 0. Quando os bits do host são todos 1, isto identifica um *broadcast* naquela rede específica. Desta forma, temos as seguintes identificações para endereço de rede:

200.18.160.0
200.18.160.64
200.18.160.128 e
200.18.160.192
Os endereços de *broadcast* nas redes são:

200.18.160.63
200.18.160.127
200.18.160.191 e
200.18.160.255
Os possíveis endereços de *host* em cada rede são:

200.18.160.[1-62]
200.18.160.[65-126]
200.18.160.[129-190] e
200.18.160.[193-254]
A figura a seguir apresenta uma representação da utilização de máscara para o endereçamento IP 200.18.X.X

Figura 13 – Representação da utilização de máscara de rede (200.18.X.X)

Fonte: Elaborado pelo autor (2019)

O mesmo raciocínio de sub-rede pode ser usado para agrupar várias redes da antiga classe C em uma rede com capacidade de endereçamento de um maior número de hosts. Um endereço da antiga classe A como, 32.X.X.X, poderia ser dividido de qualquer forma por meio da máscara.

### 1.1.5.2 Flexibilidade de endereçamento: VLSM (Variable Length Subnet Masks)

Uma conclusão que se pode obter até o momento é que uma identificação de uma rede, composta de um endereço de rede e uma máscara (p.ex.,

200.18.171.64 e máscara 255.255.255.192) é, na verdade, um espaço de endereçamento, que pode ser usado da forma mais indicada. Exemplificando, um espaço de endereçamento dado por: Rede = 32.10.20.128 com máscara 255.255.255.192. Pode endereçar 64 endereços (62 endereços válidos) em uma rede só. Mas podemos subdividi-lo em sub-redes, de tal forma que poderemos ter:
- 1 rede de 64 endereços (usando o endereço e a máscara como estão).
- 2 redes de 32 endereços (aumentando em mais um bit a máscara).

Neste caso temos o endereço **32.10.20.128** dividido da seguinte forma:

**Rede 1: 32.10.20.128** com máscara **255.255.255.224** e

### Rede 2: 32.10.20.160 com máscara 255.255.255.224

Cada rede formada pode ter até 30 endereços, uma vez que devemos sempre reservar os *bits* **todos zero** para o endereço de rede e os *bits* todos um para o endereço de *broadcast*.

Desta forma, os endereços de *host* em cada rede são: **Rede 1: 32.10.20.[129 a 158]** e

### Rede 2: 32.10.20.[161 a 190]

Note que se deve sempre respeitar o espaço de endereçamento original. Um dos erros mais comuns é utilizar parte do endereçamento vizinho, o que está errado, visto que pertence a outro espaço de endereçamento.

- 4 redes de 16 endereços (aumentando em dois *bits* a máscara original).

Neste caso, temos o endereço **32.10.20.128** dividido da seguinte forma:

||Rede 1:|32.10.20.128 com máscara 255.255.255.240||
|---|---|---|---|
|Cada rede formada pode ter até 14 hosts. Então, os endereços de hosts em cada rede são:|Rede 2: Rede 3: Rede 4: Rede 1: 32.10.20.[129 Rede 2: 32.10.20.[145 Rede 3: 32.10.20.[161 Rede 4: 32.10.20.[177|32.10.20.144 com máscara 255.255.255.240 32.10.20.160 com máscara 255.255.255.240 32.10.20.176 com máscara 255.255.255.240|a 142] a 158] a 174] a 190]|

Note que o espaço de endereçamento original sempre se manteve, variando de 128 a 191.

- 8 redes de 8 endereços.
- 16 redes de 4 endereços (em que 4 endereços são na verdade duas estações, devido aos endereços reservados de rede e broadcast). E somente isso, uma vez que 32 redes de 2 estações não seria possível, pois
seria uma rede sem nenhum *host*, tendo em vista que os dois endereços disponíveis já seriam utilizados para rede e *broadcast*.

Entretanto, as formas anteriores ainda não são as únicas formas de divisão do espaço de endereçamento. Podemos dividir em mais uma dezena de forma, utilizando divisões do espaço de endereçamento de forma não homogênea. Dessa forma, o CIDR prevê uma técnica de utilização de máscaras de comprimento variável: o VLSM (*Variable Length Subnet Masks*). O VLSM é utilizado para alocar endereços IP em sub-redes de acordo com as necessidades individuais e não nas regras de uso generalizado em toda a rede. Assim a divisão de rede/*host* pode ocorrer em qualquer fronteira de *bits* no endereço. Porque as distinções de

classes normais são ignoradas, o novo sistema foi chamado de *routing* sem classes. Isto levou a que o sistema original passasse a ser chamado de *routing* de classes. Um exemplo claro pode ser dado observando redes reais, nas quais a quantidade de *hosts* pode variar bastante entre cada uma. Supondo que o espaço de endereçamento acima com capacidade de endereçar 64 *hosts* deva ser utilizado em uma empresa com 50 *hosts*. Estes 50 *hosts* estão divididos em 3 redes, sendo uma com 30 *hosts* e duas com 10 *hosts*. Observe que nenhuma das formas de divisão acima são aceitáveis, já que, ou não comportam o número de redes necessárias (divisão em duas), ou não comportam o número de *hosts* (divisão em 4).

A solução é realizar uma divisão do espaço de endereçamento de forma não homogênea. Isto é realizado utilizando metade do espaço original para a rede de 30 hosts e dividindo o espaço restante em duas redes de 16 endereços. De forma resumida, a divisão é da seguinte forma:

O espaço original; é dividido em dois, onde temos duas redes de 32 endereços:

### Rede 1: 32.10.20.128 com máscara 255.255.255.224

### Rede 2: 32.10.20.160 com máscara 255.255.255.224

Utiliza-se a rede 1 que possui os endereços de host **32.10.20.[129 a 158]** para a rede com 30 hosts. A rede 2 é na verdade um outro espaço de endereçamento dado por **32.10.20.160** com máscara **255.255.255.224**. Podemos então dividir este espaço de endereçamento em duas redes, bastando aumentar um *bit* na máscara de rede: **Rede 2: 32.10.20.160** com máscara **255.255.255.240**

### Rede 3: 32.10.20.176 com máscara 255.255.255.240

O resultado final são três redes, em que:

- A rede 2 possui os endereços de rede **32.10.20.[161 a 174]** para os hosts; e
- A rede 3 possui os endereços **32.10.20.[177 a 190]** para os hosts.

A figura “Representação de uma rede com estrutura de endereçamento CIDR/VLSM” mostra um exemplo de redes de uma empresa que ao se ligar à Internet, recebeu o espaço de endereçamento **200.18.171.0** com máscara

**255.255.255.0** para ser utilizado em suas três redes internas. As redes possuem cada uma 50 *hosts*, de modo que a divisão mais adequada é dividir o espaço em 4 redes de 64 endereços. Neste caso o espaço de endereçamento **200.18.171.0** com máscara
**255.255.255.0** foi dividido em três sub-redes. Duas utilizando máscara
**255.255.255.192** com capacidade de endereçar até 62 hosts (64 endereços após retirar o **[000000]** (endereço de rede) e o **[111111]** (endereço *broadcast*)). Uma terceira utilizando máscara **255.255.255.128** com capacidade de endereçar até 126 hosts (126 endereços após retirar o **[000000]** (endereço de rede) e o **[111111]** (endereço broadcast)). Observe que, neste exemplo, para a Internet, as três redes são vistas como uma só, uma vez que as rotas na Internet sempre se referem à rede **200.18.171.0** com máscara **255.255.255.0**. Por isto, os termos rede e espaço de endereçamento são utilizados de forma indistinta.
Figura 14 – Representação de uma rede com estrutura de endereçamento CIDR/VLSM

Fonte: Elaborado pelo autor (2019)

### CONSIDERAÇÕES FINAIS

Neste capítulo, vimos que todo dispositivo final (microcomputador *desktop*, *notebook*, *tablet*, *smartphone*, impressora etc.) utiliza a rede de comunicação Internet precisa de um endereço exclusivo, denominado endereço IP. Vimos que um endereço IP é um rótulo numérico atribuído a cada *host* conectado a uma rede de comunicação que utiliza o protocolo de Internet para comunicação. Quando um profissional de sistemas de informação desenvolver um sistema e for instalá-lo em um equipamento na Internet, fará uso de um endereço IP, que servirá a duas funções principais: (1) identificação da interface do *host* que se conecta à rede e que possui o sistema instalado e (2) endereçamento de localização da rede onde está esse *host*. Apesar de atualmente a versão mais utilizada do Protocolo IP ainda ser a versão 4(IPv4), o crescimento da Internet levou ao esgotamento do número de endereços IPv4 disponíveis e uma nova versão do IP (IPv6) foi desenvolvida em 1995 e padronizada como RFC 2460 em 1998. A implantação do IPv6 está em andamento desde meados de 2000 nas redes de comunicação e será objeto de estudo no próximo capítulo. Conhecer a estrutura atual do endereço IPv4 permite a você, profissional de sistemas de informação, compreender as limitações que este protocolo impõe aos sistemas computacionais e também estar preparado para um melhor entendimento da nova versão IPv6. Todo esse conhecimento será um grande diferencial quando for desenvolver seus sistemas ou implantar sistemas existentes.

### REFERÊNCIAS

COMER, D. **Redes de Computadores e Internet.** 6 ed. São Paulo: Editora Bookman, 2016. FOROUZAN, B. A.; MOSHARRAF. **Redes de Computadores: uma abordagem** **top-down**. São Paulo: editora AMGH, 2013. KUROSE, J. F.; ROSS, K. W. **Redes de Computadores e a Internet: uma** **abordagem top-down**. 7 ed. São Paulo: Editora Pearson Universidades, 2016. STALLINGS, W. **Redes e sistemas de comunicação de dados.** 2 ed. São Paulo: Editora GEN LTC, 2017. TANENBAUM, A. S. **Redes de Computadores.** 5 ed. São Paulo: Editora Pearson Universidades, 2011.

### GLOSSÁRIO

### Termo Explicação

Qualquer dispositivo (por exemplo: microcomputador *desktop*, *notebook*, *tablet*, *smartphone*, *smart watch* e geladeira) conectado a uma rede, podendo oferecer informações, recursos, serviços e aplicações aos usuários ou outros equipamentos **Host** (*hosts*) em uma rede de comunicação. Todo *host* na Internet precisa obrigatoriamente ter configurado a arquitetura TCP/IP e possuir um endereço único e exclusivo (o seu identificador) fornecido por meio dessa arquitetura: **o endereço IP**.

Um nome próprio utilizado para denominar uma rede mundial de comunicação que interliga redes de comunicação no mundo inteiro. É formada pela conexão entre centenas de milhares de redes menores. A Internet tem suas políticas controladas **Internet** pelo IAB *(*Internet Architecture Board), um fórum patrocinado pela Internet Society, uma comunidade aberta formada por usuários, fabricantes, representantes governamentais e pesquisadores. Assim, dizemos que a gestão da Internet é descentralizada.

*internet* (com letra minúscula) e *internetworking* são termos usados para definir uma rede genérica formada pela interligação de redes utilizando o ***internet* e *internetworking*** protocolo TCP/IP, por exemplo, três redes isoladas que decidem trocar informações entre si utilizando a arquitetura TCP/IP.