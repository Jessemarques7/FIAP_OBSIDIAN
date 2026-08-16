Dispositivos de redes e meios de transmissão

## AGORA UM POUCO DE CIÊNCIA DE DADOS E MUITO CÓDIGO

# DISPOSITIVOS DE REDES E MEIOS DE TRANSMISSÃO

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Exemplos de meios de transmissão......................................................... 6

Figura 2 – Exemplos de dispositivos finais, dispositivos intermediários e meios de

transmissão...............................................................................................................9

Figura 3 – Exemplo de um *switch* de camada 2........................................................ 10

Figura 4 – Exemplo de utilização de *switch* em uma rede local................................ 11

Figura 5 – Exemplo de um *switch* de camada 3........................................................ 12

Figura 6 – Exemplo de ligações entre roteadores.....................................................12

Figura 7 – Exemplo de um roteador..........................................................................13

Figura 8 – *Access point*............................................................................................. 14

### SUMÁRIO

1 DISPOSITIVOS DE REDES E MEIOS DE TRANSMISSÃO..................................4

1.1 Equipamentos em redes de comunicação........................................................... 4
1.1.1 Meios de transmissão, dispositivos e serviços.................................................4
1.1.2 Meio de transmissão........................................................................................ 5
1.1.3 Dispositivos finais............................................................................................. 7
1.1.3.1 Dispositivos finais clientes e servidores........................................................ 7
1.1.4 Dispositivos intermediários de rede..................................................................8
2 DETALHES DOS DISPOSITIVOS INTERMEDIÁRIOS..........................................10

2.1 O equipamento *switch*......................................................................................... 10
2.1.1 a. *Switch* de camada 2.....................................................................................10
2.1.2 b. *Switch* de camada 3.....................................................................................11
2.2 O equipamento roteador......................................................................................12
2.3 O equipamento *access point*...............................................................................13
2.4 O equipamento roteador *wireless*........................................................................14
CONSIDERAÇÕES FINAIS......................................................................................16
REFERÊNCIAS.........................................................................................................17

### 1 DISPOSITIVOS DE REDES E MEIOS DE TRANSMISSÃO

A Internet, a rede mundial de comunicação, pode ser vista como uma infraestrutura global de redes de comunicação interconectadas umas às outras. A Internet constitui-se, então, de uma grande rede para interligar redes menores. Para interligar os mais diversos dispositivos finais (por exemplo: *desktops*, *notebooks*, *smartphones* e *tablets)* que permitem o acesso dos usuários aos serviços e tecnologias disponíveis na Internet, torna-se necessária a utilização de diferentes tipos de dispositivos intermediários de conexão (por exemplo: *access* *points*, *switches* e roteadores). Os dispositivos intermediários fornecem aos dispositivos finais a conexão a uma rede local e, também, a conexão de uma rede local a outras redes, facilitando o trânsito das comunicações entre os dispositivos finais. Neste capítulo, serão apresentados os principais dispositivos intermediários utilizados em uma rede de comunicação, bem como suas principais características e sua importância no contexto das redes. Conhecer os dispositivos intermediários e o seu papel nas redes de comunicação permitirá a você, além de compreender o funcionamento da rede, extrair o máximo de recursos que esses equipamentos podem oferecer para que os sistemas que desenvolve funcionem em sua plenitude.

### 1.1 Equipamentos em redes de comunicação

Existem diversos tipos de recursos que compõem uma rede de comunicação. Eles variam desde uma simples placa de rede instalada em um *desktop* ou um servidor até roteadores de alto desempenho, que operam o núcleo das grandes redes de comunicação. A seguir, estudaremos alguns desses recursos.

### 1.1.1 Meios de transmissão, dispositivos e serviços

O caminho que uma mensagem percorre desde um emissor até um receptor em uma rede de comunicação pode ser tão simples quanto um único cabo metálico

de par trançado conectando um computador a outro ou o sinal *Wi-Fi* propagado por um ponto de acesso. Esse caminho também pode ser tão complexo quanto uma malha de cabos ópticos submarinos atravessando oceanos e compondo um conjunto de redes que literalmente atravessa o globo. A infraestrutura de rede fornece um caminho estável e confiável sobre o qual as comunicações podem ocorrer. É possível organizar a infraestrutura de rede em três categorias de componentes:

- Meio de transmissão.
- Dispositivos (finais e intermediários).
- Serviços. Os meios físicos de transmissão e os dispositivos são os elementos físicos ou
o *hardware* da rede. O *hardware* é geralmente composto pelos componentes visíveis da plataforma de rede, tais como um *notebook*, um *desktop*, um *switch*, um roteador, um ponto de acesso *(access point)* sem fio ou os cabos usados para conectar os dispositivos. Os serviços incluem muitas das aplicações de rede comuns que as pessoas usam todos os dias, como: serviços de hospedagem de *e-mail*, serviços de hospedagem *web*, serviço de vídeo *on demand* e serviços de jogos *on-line*.

### 1.1.2 Meio de transmissão

A comunicação por uma rede é transmitida por um meio de transmissão. O meio de transmissão fornece o canal sobre o qual a mensagem transita desde sua origem até o seu destino. Atualmente, as redes utilizam basicamente três tipos de meio de transmissão para interconectar dispositivos e fornecer o caminho sobre o qual os dados podem ser transmitidos. Como mostra a Figura “Exemplos de meios de transmissão”, os principais meios de transmissão são:

- Cabos metálicos que transmitem os dados codificados em impulsos elétricos.

- Cabos ópticos que transmitem os dados codificados como pulsos (ondas) de luz.
- Sinal *wireless* (sem fio), em que os dados são codificados transmitidos como comprimentos de onda do espectro eletromagnético.
Figura 1 – Exemplos de meios de transmissão

Fonte: Elaborado pelo autor (2023)
 Diferentes tipos de meios de transmissão em redes de comunicação possuem
diferentes características e benefícios. Nem todos os meios de transmissão têm as mesmas características, sendo cada um apropriado para uma determinada finalidade específica. Alguns dos critérios que devem ser considerados durante a escolha do meio de transmissão em uma rede de comunicação são:

- A distância máxima pela qual o meio físico consegue carregar um sinal antes que ele sofra atenuação e não seja mais compreensível.

- O tipo de ambiente onde o meio será instalado.
- O volume de dados e a velocidade na qual eles devem ser transmitidos.
- O custo do meio de transmissão e o custo de sua instalação.
### 1.1.3 Dispositivos finais

Os dispositivos finais são os dispositivos de rede com os quais as pessoas são mais familiarizadas, uma vez que estão na origem e no destino de uma mensagem transmitida pela rede. Para distinguir um dispositivo final de outro, cada interface do dispositivo com uma rede é identificada por um endereço. Geralmente, esse endereço já vem definido de fábrica. Quando um dispositivo final inicia uma comunicação, ele utilizará o endereço do dispositivo final de destino para especificar para onde a mensagem deve ser enviada.

### 1.1.3.1 Dispositivos finais clientes e servidores

Todos os dispositivos finais conectados a uma rede e que participam diretamente na comunicação nessa rede podem ser chamados também de *hosts*. Um *host,* então, é um termo genérico utilizado por muitos autores e profissionais para designar os dispositivos finais nas redes de comunicação. Em redes de comunicação, os servidores são dispositivos finais *(hosts)* que têm um *software* que lhes permite fornecer aos clientes informações na forma de serviços, como *e-mail*, vídeo ou páginas *web*. Cada serviço a ser oferecido aos clientes exige um software de servidor específico. Por exemplo, um servidor de páginas WWW precisará fazer uso de um *software* de servidor *web* para fornecer esse serviço à rede. Um dispositivo final com *software* de servidor pode fornecer serviços simultaneamente para vários clientes. Além disso, um único dispositivo final pode executar vários tipos de *software* de servidor, tornando-se então um servidor de vários serviços. Em uma residência ou em uma empresa pequena pode ser necessário que um computador atue como um servidor de arquivos, um servidor *web* e um servidor de *e-mail*.

Clientes são os dispositivos finais que possuem instalado um *software* que permitirá que solicitem e exibam as informações obtidas de um servidor. Um exemplo de *software* cliente é um navegador *web*, como Chrome, Firefox ou Microsoft Edge. Um único dispositivo final pode também executar vários tipos de *software* cliente ao mesmo tempo. Por exemplo, um usuário pode verificar *e-mails* e exibir uma página *web* enquanto envia mensagens instantâneas e ouve rádio pela Internet a partir de um único dispositivo final. O *software* cliente e o *software* servidor são geralmente executados em dispositivos finais separados, mas também é possível que um dispositivo final execute as duas funções ao mesmo tempo, atuando como cliente e como servidor. Em pequenas empresas e em residências, muitos computadores funcionam na rede como servidores e clientes ao mesmo tempo. Os dispositivos finais utilizam uma interface de conexão com as redes. É essa interface que permite o envio de dados para rede e recebimento de dados da rede. Essa interface pode fornecer um conector (porta de conexão) para um cabo (metálico ou óptico) ou, ainda, funcionar como uma antena de emissão de ondas do espectro eletromagnético e, nesse caso, referenciadas como interface *wireless* (sem fio). As interfaces para cabos físicos (ópticos ou metálicos) são mais fáceis de serem visualizadas nos dispositivos finais, bastando analisar onde o cabo se conecta. Como exemplo, veja em seu *notebook* ou *desktop* onde está a interface utilizada para conexão à rede utilizando um cabo. Por outro lado, as interfaces *Wi-Fi* geralmente não são tão fáceis de serem visualizadas. Como exemplo, analise seu celular e tente identificar onde está a interface para emissão e recepção de sinal *Wi-* *Fi*.

### 1.1.4 Dispositivos intermediários de rede

Dispositivos intermediários conectam dispositivos finais à rede e são utilizados também para conectar várias redes individuais e formar uma rede maior e interconectada. Eles oferecem conectividade e asseguram que os dados fluam pela rede.

Esses dispositivos intermediários usam o endereço do dispositivo final de destino, em conjunto com as informações sobre as interconexões de rede, para determinar o caminho que as mensagens devem percorrer na rede. A Figura “Exemplos de dispositivos finais, dispositivos intermediários e meios de transmissão” apresenta alguns exemplos de elementos para as definições apresentadas.

Figura 2 – Exemplos de dispositivos finais, dispositivos intermediários e meios de transmissão

Fonte: Elaborado pelo autor (2023)

### 2 DETALHES DOS DISPOSITIVOS INTERMEDIÁRIOS

### 2.1 O equipamento switch

Os *switches* são dispositivos intermediários que normalmente operam na camada 2 (camada de enlace) do modelo OSI. Porém há modelos mais atuais de *switch* que podem operar também na camada 3 do modelo OSI (camada de rede).

### 2.1.1 a. Switch de camada 2

Os *switches* de camada 2 (ou *layer 2*), também conhecidos como comutadores, são equipamentos cuja função é examinar os quadros de dados que chegam a cada uma de suas portas (interfaces) e decidir se esses quadros estão endereçados para um *host* conectado em uma dessas portas. Essa decisão é realizada com base no endereço de camada 2 (o endereço MAC) que identifica cada uma das interfaces de rede nos dispositivos finais. Como apresentado na Figura “Exemplo de um *switch* de camada 2”, os *switches* são equipamentos dotados de múltiplas portas para a conexão de dispositivos finais ou para ligação com outros dispositivos intermediários (por exemplo: outros *switches*, roteadores ou *access* *points*).

Figura 3 – Exemplo de um *switch* de camada 2

Fonte: D-Link (2021)

A utilização de um *switch* em uma rede de comunicação permitirá conexões que formarão uma topologia conhecida como topologia física estrela, como apresentado na Figura “Exemplo de utilização de *switch* em uma rede local”.

Figura 4 – Exemplo de utilização de *switch* em uma rede local

Fonte: Elaborado pelo autor (2021)

### 2.1.2 b. Switch de camada 3

Apesar de tradicionalmente os *switches* operarem na camada de enlace do modelo OSI (camada 2), alguns fabricantes desenvolveram o conceito de *switch* de camada 3 *(level 3).* Esses equipamentos apresentam todas as funções de um *switch* de camada 2, mas, além disso, permitem a realização de operações com base no esquema de endereçamento da camada 3 do modelo OSI: o endereço IP. Um exemplo de operação realizado por um *switch* de camada 3 é a possibilidade de segmentação de redes locais, com criação de sub-redes e o encaminhamento de pacotes entre essas sub-redes com base no endereçamento IP. Outro exemplo é a possibilidade de configuração de um serviço DHCP *(Dynamic* *Host Configuration Protocol)* para distribuição de endereçamento IP de forma

automática aos dispositivos finais na rede local. Esses conceitos serão estudados em detalhes ao longo deste curso. A Figura “Exemplo de um *switch* de camada 3” apresenta um *switch* CISCO Catalyst 49481, que realiza as funções descritas.

Figura 5 – Exemplo de um *switch* de camada 3

Fonte: CISCO (2021)

### 2.2 O equipamento roteador

Um roteador é um dispositivo intermediário que opera na camada de rede (camada 3) e o dispositivo que possibilita a conexão entre redes diferentes. Assim, um roteador é um dispositivo intermediário que conecta uma rede a outra rede, por exemplo, uma rede doméstica à rede Internet. Dessa forma, um roteador em uma rede se liga a um ou mais roteadores em outras redes, criando uma infraestrutura de caminhos de conexão entre redes. Essa ligação entre roteadores constitui o núcleo da Internet e será estudada em detalhes ao longo deste curso. A Figura “Exemplo de ligações entre roteadores” apresenta a ligação entre diversos equipamentos roteadores, constituindo uma rede de longo alcance com caminhos redundantes.

Figura 6 – Exemplo de ligações entre roteadores

Fonte: Elaborado pelo autor (2021)

A Figura “Exemplo de um roteador” apresenta um roteador CISCO modelo

1841.
Figura 7 – Exemplo de um roteador

Fonte: Mega Smart (2021)
 Além de prover a capacidade de ligação entre redes diferentes, o roteador desempenha um papel essencial, que é selecionar o caminho mais apropriado entre as redes e repassar os pacotes recebidos até que eles alcancem o seu destino. Ou seja, realizar o roteamento: encaminhar os pacotes para o melhor caminho disponível para um determinado destino. O roteador provê a comunicação entre duas ou mais redes, gerencia o tráfego de uma rede local e controla o acesso aos seus dados, de acordo com as determinações do administrador da rede. O roteador pode ser uma máquina dedicada, sendo um equipamento de rede específico para funções de roteamento; ou pode ser também um *software* instalado em um computador.
### 2.3 O equipamento access point

O *access point* (muitas vezes referenciado pela sigla AP) é um dispositivo que permite interligar duas redes sem fio entre site ou uma rede a vários dispositivos. Em geral, o *access point* se conecta a uma rede cabeada e fornece acesso sem fio a esta rede para dispositivos móveis no raio de alcance do sinal de rádio. A principal função de um AP é transformar o sinal que recebe por meio de um cabo ou outro meio em um sinal sem fio, ou seja, uma rede em que dispositivos

finais possam se conectar e comunicar com demais dispositivos finais que estejam interligados na mesma rede. Assim, um *access point* possui a capacidade de ser o centralizador de acesso de dispositivos interligados sem fio, ou seja, ele atua como o equipamento que gerenciará as conexões sem fio dentro de uma rede local. Comumente conectado a um *switch,* a fim de promover o acesso à rede local em uma empresa.

Figura 8 – *Access point*

Fonte: FcInfo (2020)

### 2.4 O equipamento roteador wireless

Enquanto os *access point*s oferecem a retransmissão de um sinal por radiofrequência, o roteador *wireless* oferece, além do sinal de radiofrequência *(Wi-* *Fi),* a função de roteamento e outras mais, como DHCP e *firewall*, por exemplo. Assim como os roteadores descritos anteriormente, pode ser utilizado para conectar redes diferentes entre si. O cenário comum para uso de um roteador *wireless* é o de uma residência ou pequena empresa, para permitir a conexão à Internet e tornar o acesso via *Wi-Fi* aos usuários que desejarem se

conectar. Um roteador *wireless* pode compartilhar a Internet em uma rede local tanto por meio de cabos quanto por meio de sinal *Wi-Fi* por meio de suas antenas. Fisicamente, um roteador *wireless* é muito parecido com o *access point* e, na maioria das vezes, um mesmo equipamento pode desempenhar as duas funções.

### CONSIDERAÇÕES FINAIS

Neste capítulo, estudamos um conjunto de elementos que permitem que um dispositivo final troque informações com outros dispositivos finais. Cada um desses elementos será objeto de estudo ao longo deste curso. Teremos oportunidades de configurar e extrair o máximo dos recursos que esses elementos podem oferecer. Um profissional de sistemas de informação que domine esses conceitos e seja capaz de realizar configurações nos equipamentos de uma rede de comunicação certamente terá um diferencial que possibilitará o desenvolvimento de sistemas aproveitando ao máximo o que as redes de comunicação têm a oferecer.

### REFERÊNCIAS

CISCO. **Switch Cisco Catalyst 4948.** Disponível em: [https://www.cisco.com/c/pt_br/support/switches/catalyst-4948-switch/model.html](https://www.cisco.com/c/pt_br/support/switches/catalyst-4948-switch/model.html). Acesso em: 12 set. 2024. COMER, D. **Redes de computadores e Internet.** 6. ed. São Paulo: Editora Bookman. 2016. D-LINK. **Switch Fast-Ethernet 24 portas DES-1024D.** 2021. Disponível em: [https://www.dlink.com.br/produto/switch-fast-ethernet-24-portas-des-1024d/](https://www.dlink.com.br/produto/switch-fast-ethernet-24-portas-des-1024d/). Acesso em: 12 set. 2024. FCINFO. **Access Point Wireless Linksys WAP54G 802.11g.** Disponível em: [https://fcinfo.com.br/access-point-wireless-linksys-wap54g-80211g-166.html](https://fcinfo.com.br/access-point-wireless-linksys-wap54g-80211g-166.html). Acesso em: 16 set. 2021. FOROUZAN, B. A.; MOSHARRAF, F. **Redes de computadores:** uma abordagem top-down. São Paulo: Editora AMGH, 2013. KUROSE, J. F.; ROSS, K. W. **Redes de computadores e a Internet:** uma abordagem top-down. 7. ed. São Paulo: Editora Pearson Universidades, 2016. MEGA SMART. **Roteador Cisco Series 1800 Modelo 1841.** Disponível em [http://www.megaeshop.com.br/roteadores/roteador-cisco-series-1800-modelo-1841](http://www.megaeshop.com.br/roteadores/roteador-cisco-series-1800-modelo-1841). Acesso em: 14 ago. 2023. RFC 760. **DOD Standard – Internet Protocol**. 1980. Disponível em: [https://tools.ietf.org/html/rfc760](https://tools.ietf.org/html/rfc760). Acesso em: 14 ago. 2023. RFC 761. **Internet Protocol:** DARPA Internet Program – Protocol Specification.

1981. Disponível em: [https://tools.ietf.org/html/rfc791](https://tools.ietf.org/html/rfc791). Acesso em: 16 ago. 2023. TANENBAUM, A. S. **Redes de computadores.** 5. ed. São Paulo: Editora Pearson Universidades, 2011. STALLINGS, W. **Redes e sistemas de comunicação de dados.** 2. ed. São Paulo: Editora GEN LTC, 2017.

### GLOSSÁRIO

### Termo Explicação

Qualquer dispositivo (por exemplo: microcomputador *desktop*, *notebook*, *tablet*, *smartphone*, *smart watch* e geladeira) conectado a uma rede, podendo oferecer informações, recursos, serviços e aplicações aos usuários ou outros equipamentos ***Host*** *(hosts)* em uma rede de comunicação. Todo *host* na Internet precisa obrigatoriamente ter configurado a arquitetura TCP/IP e possuir um endereço único e exclusivo (o seu identificador) fornecido por meio dessa arquitetura: **o endereço IP**.

Um nome próprio utilizado para denominar uma rede mundial de comunicação que interliga redes de comunicação no mundo inteiro. É formada pela conexão entre centenas de milhares de redes menores. A Internet tem suas políticas controladas **Internet** pelo IAB (Internet Architecture Board), um fórum patrocinado pela Internet Society, uma comunidade aberta formada por usuários, fabricantes, representantes governamentais e pesquisadores. Assim, dizemos que a gestão da Internet é descentralizada.

*internet* (com letra minúscula) e *internetworking* são termos usados para definir uma rede genérica formada pela interligação de redes utilizando o ***internet* e *internetworking*** protocolo TCP/IP, por exemplo, três redes isoladas que decidem trocar informações entre si utilizando a arquitetura TCP/IP.