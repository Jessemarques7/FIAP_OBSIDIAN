### Endereçamento IPv6

## UTILIZANDO A PRÁTICA COM BASE NA TEORIA

# ENDEREÇAMENTO IPV6

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Estrutura para distribuição de IPs na Internet.......................................... 6

Figura 2 – Propriedades de *Wi-fi* para um equipamento com sistema operacional

Windows.................................................................................................................... 10

Figura 3 – Plano inicial de transição para o IPv6...................................................... 10

Figura 4 – Plano atualizado de transição para o IPv6............................................... 11

Figura 5 – Topologia de uma rede doméstica conectada à Internet, com destaque

para o cabeçalho de um pacote de dados (PDU) no protocolo IPv4........................ 12

Figura 6 – Campos de um pacote de dados utilizando o protocolo IPv4.................. 13

Figura 7 – Representação do cabeçalho do protocolo IPv6 em um pacote de dados

.................................................................................................................................. 14

Figura 8 – Comparativo entre os cabeçalhos no protocolo IPv4 e IPv6................... 15

### LISTA DE QUADROS

Quadro 1 – Resumo comparativo dos protocolos IPv4 e IPv6.................................. 9
Quadro 2 – Comparativo entre os cabeçalhos IPv4 e IPv6...................................... 16

### SUMÁRIO

1 ENDEREÇAMENTO IPV6..................................................................................... 5

1.1 Introdução ........................................................................................................... 5
1.2 A distribuição dos endereços IP na Internet........................................................ 6
1.3 A origem do IPv6 e um breve comparativo com o IPv4...................................... 7
1.4 A transição do IPv4 para o IPv6.......................................................................... 9
1.5 Principais características do IPv6 ....................................................................... 12
1.6 Endereçamento no protocolo IPv6...................................................................... 17
1.7 Segurança em IPv6............................................................................................. 19
1.8 IPv6 e IPsec........................................................................................................ 20
1.9 Proteções contra varreduras de rede.................................................................. 21
1.10 IPv6 e *firewalls*.................................................................................................. 22
CONCLUSÃO............................................................................................................ 24
REFERÊNCIAS......................................................................................................... 26
GLOSSÁRIO............................................................................................................. 27

### ENDEREÇAMENTO IPV6

### 1.1 Introdução

A Internet, uma rede pública de comunicação de dados entre os mais diversos tipos de dispositivos conectados, possui controle descentralizado e utiliza o **conjunto de protocolos** denominado **TCP/IP** (na maioria das vezes, referenciado apenas como **protocolo TCP/IP**). Ao se afirmar que utiliza diversos tipos de dispositivos conectados, se refere não somente a computadores e celulares, mas qualquer dispositivo que tenha capacidade de se conectar à Internet e trocar informações por meio dela. Cada um desses diversos dispositivos conectados à Internet precisará de um endereço de Internet, que será provido pelo protocolo de Internet (IP, acrônimo do inglês *Internet Protocol*), que é parte da arquitetura do protocolo TCP/IP. Assim, o protocolo de Internet (IP) é o responsável por identificar cada dispositivo presente na rede, por meio de números que chamamos de endereços IP e, por encapsular todos os dados que fluem por intermédio da rede, agregando a eles informações suficientes para que cheguem a seus destinos. Assim, o protocolo IP contém a estrutura de endereçamento para que haja a comunicação entre *hosts* conectados em redes de comunicação que utilizam a arquitetura de rede TCP/IP. O esquema de endereçamento IP previsto em sua versão 4, o IPv4, apesar de ainda ser amplamente utilizado na Internet, está passando por um processo de evolução em função do esgotamento dos endereços IPv4 disponíveis para novas redes e equipamentos. É importante lembrar que, embora o surgimento de soluções como o DHCP (*Dynamic Host Configuration Protoco*l) e o NAT (*Network Address Translation*) permitiu a economia na utilização de endereços IPv4, essas soluções não foram suficientes para resolver os problemas decorrentes do crescimento da Internet e o consequente esgotamento dos endereços disponíveis na versão 4 para endereçamento e identificação de equipamentos na rede mundial de computadores. É importante também destacar que enquanto a Internet crescia, soluções como o NAT e DHCP permitiram que os engenheiros de redes ganhassem tempo para desenvolver uma nova versão de um protocolo de Internet que fosse baseada

nos princípios que fizeram o sucesso do IPv4, porém que fosse capaz de suprir as falhas apresentadas por ele.

### 1.2 A distribuição dos endereços IP na Internet

Como não pode haver repetição de endereços IP na Internet, eles são um recurso que tem de ser gerenciado de forma centralizada. Desde a época da ARPANET existe, na rede, uma autoridade com o objetivo de efetuar esse controle, chamada *Internet Asigned Numbers Authority*, ou IANA. Atualmente, a função da IANA é realizada pela ICANN (*Internet Corporation* *for Assigned Names and Numbers*) e a estrutura de distribuição de endereços IP é hierárquica, contando também com organizações regionais, chamadas de *Regional* *Internet Registries*, ou RIRs, e, em alguns casos, estruturas nacionais, chamadas de *National Internet Registries*, ou NIRs. Há cinco RIRs: o ARIN, na América do Norte; o LACNIC, na América Latina e Caribe; o RIPE NCC, abrangendo a Europa e parte da Ásia; o AFRINIC, na África e o APNIC, na região da Ásia e Oceania. Uma representação da presença dessas entidades no mundo é apresentada na figura “Estrutura para distribuição de IPs na Internet”.

Figura 1 – Estrutura para distribuição de IPs na Internet

Fonte: BEIJER (2013)

Cada uma das organizações representadas na figura é responsável por definir as regras de distribuição dos endereços em sua respectiva área de atuação e por implementá-las. Essa definição de políticas é feita por meio de processos *bottom-up*, com a participação dos próprios operadores da Internet, que utilizam os recursos de endereçamento. Em alguns países, há entidades nacionais para a distribuição dos IPs. No caso do Brasil, por exemplo, é o NIC.br quem gerencia esse recurso ([https://nic.br/](https://nic.br/)). Isso acontece aqui por dois motivos principais:

- Primeiro, por razões históricas. A Internet chegou ao Brasil muito cedo, e o LACNIC ainda não existia quando o Registro.br, hoje um departamento do NIC.br, começou a fazer a distribuição dos endereços. O NIC.br foi uma das instituições que ajudou a fundar o LACNIC.
- Segundo, há a questão da linguagem. Enquanto praticamente todo o restante da América Latina fala espanhol, no Brasil fala-se português. No Brasil, quando os provedores Internet e outros sistemas autônomos
necessitam ampliar suas redes, solicitam os recursos de numeração (endereços IP) ao NIC.br. Este fornece os recursos enquanto tiver em seu estoque, que é compartilhado com o estoque do LACNIC. Uma vez que o estoque do LACNIC estiver com níveis muito baixos, ele solicita à IANA que lhe forneça mais endereços para gerenciar. Para o IPv4, contudo os estoques da IANA e do APNIC terminaram em 2011. Os demais estoques regionais estão praticamente esgotados.

### 1.3 A origem do IPv6 e um breve comparativo com o IPv4

Em dezembro de 1993 a IETF (*Internet Engineering Task Force*) formalizou, por meio da RFC 1550, as pesquisas a respeito da nova versão do protocolo IP, solicitando o envio de projetos e propostas para o desenvolvimento de um novo protocolo. Essa foi umas das primeiras ações do grupo de trabalho da IETF denominado *Internet Protocol Next Generation* (IPng). As principais questões que deveriam ser abordadas na elaboração da nova versão do protocolo IP foram: escalabilidade, segurança, configuração e administração de rede, suporte a QoS (*Quality of Service*), mobilidade, políticas de roteamento e possibilidade de transição.

A recomendação final para o novo protocolo de Internet passou a incorporar endereços de 128 *bits* e essa nova versão passou a ser referenciada oficialmente como IPv6. As especificações da IPv6 foram apresentadas inicialmente na RFC 1883 de dezembro de 1995. No entanto, em dezembro de 1998, essa RFC foi substituída pela RFC 2460, a principal publicação da origem do IPv6. Como principais mudanças em relação ao IPv4 destacam-se:

- **Maior capacidade para endereçamento:** no IPv6, o espaço para endereçamento aumentou de 32 *bits* para 128 *bits*, permitindo níveis mais específicos de agregação de endereços, identificar uma quantidade muito maior de dispositivos na rede e implementar mecanismos de autoconfiguração.
- **Simplificação do formato do cabeçalho:** alguns campos do cabeçalho IPv4 foram removidos ou tornaram-se opcionais, com o intuito de reduzir o custo do processamento dos pacotes nos roteadores.
- **Suporte a cabeçalhos de extensão:** as opções não fazem mais parte do cabeçalho base, permitindo um roteamento mais eficaz, limites menos rigorosos em relação ao tamanho e a quantidade de opções, e uma maior flexibilidade para a introdução de novas opções no futuro.
- **Capacidade de identificar fluxos de dados:** foi adicionado um novo recurso que permite a identificação de pacotes que pertençam a determinados tráfegos de fluxos, para os quais podem ser requeridos tratamentos especiais, como QoS (acrônimo do inglês *Quality of Service*).
- **Suporte a autenticação e privacidade:** foram especificados cabeçalhos de extensão capazes de fornecer mecanismos de autenticação, garantir a integridade e a confidencialidade dos dados transmitidos. Além disso, o IPv6 também apresentou mudanças no tratamento da
fragmentação dos pacotes, que passou a ser realizada apenas na origem. O IPv6 passa a permitir o uso de conexões fim a fim, princípio que havia sido quebrado com a utilização de NAT no IPv4, além de apresentar recursos que facilitam a configuração de redes e melhorias em relação ao IPv4.

O quadro “Resumo comparativo dos protocolos IPv4 e IPv6” apresenta um resumo comparativo entre a versão 4 e a versão 6 do protocolo de Internet, cujos detalhes serão estudados ao longo desse capítulo.

Quadro 1 – Resumo comparativo dos protocolos IPv4 e IPv6

Fonte: Elaborado pelo autor (2020)

### 1.4 A transição do IPv4 para o IPv6

O IPv6 foi projetado de tal forma que não é totalmente compatível com o IPv4. Ou seja, o protocolo IPv4 e o protocolo IPv6 não podem interoperar diretamente. Ainda assim, o plano inicial para a transição era relativamente simples: ambos os protocolos podem conviver, sem problemas, nos mesmos equipamentos e *softwares*, como pode ser observado na figura “Propriedades de *wi-fi* para um equipamento com sistema operacional Windows”, que apresenta a configuração de uma interface *wi-fi* para um equipamento com o sistema operacional Windows. Na figura é possível verificar que a possibilidade de configuração de endereçamento IPv4 e, ao mesmo tempo, endereçamento IPv6. O plano inicial era, então, fazer uma transição gradual, mantendo o IPv4, e adicionando o IPv6 em todos os dispositivos da Internet ao longo do tempo, de forma que, antes dos endereços livres IPv4 esgotaram-se, o IPv6 estivesse instalado em toda a Internet.

Figura 2 – Propriedades de *Wi-fi* para um equipamento com sistema operacional Windows

Fonte: Elaborado pelo autor (2020)

Tecnicamente o plano era muito simples de ser executado. Contudo, esse plano não levou em consideração aspectos econômicos e políticos em toda a sua complexidade, conforme mostra a figura a seguir.

Figura 3 – Plano inicial de transição para o IPv6

Fonte: Kashiwakura e Moreiras (2013)

Embora o IPv6 tenha sido projetado para ser um protocolo melhor do que o IPv4, a característica que realmente se sobressai é a sua capacidade maior de

endereçamento. O IPv6 é superior em outros aspectos, mas não de forma que seja unanimemente considerado um grande diferencial. Os gestores de TI viram-se ante a seguinte situação, na última década ou pouco mais: sabiam da importância do IPv6 e de sua implantação, mas sabiam também que teriam de gastar recursos para isso, sem benefícios a curto prazo, e que se não fizessem nada o problema real só se manifestaria após muito tempo. Ou seja, poderiam adiar a implantação do IPv6, aparentemente sem consequências negativas, e assim fez a maioria. O atraso na implantação do IPv6 na Internet nos fez chegar em um ponto em que o esgotamento do IPv4 já é uma realidade, e o IPv6 está longe de estar difundido em toda a Internet. Nessa situação, os novos usuários da rede necessitam ainda de endereços IP versão 4, para acessar conteúdo e serviços que ainda não implantaram o novo protocolo. Nessa situação, são necessárias tecnologias para a transição que permitam que, ao mesmo tempo em que se implanta o IPv6, se compartilhe também endereços IPv4. A representação desse plano é apresentada na figura “Plano atualizado de transição para o IPv6”.

Figura 4 – Plano atualizado de transição para o IPv6

Fonte: Kashiwakura e Moreiras (2013)

É uma situação transitória e espera-se que dure pouco tempo. Em alguns lugares pode ser mesmo que ainda possa ser evitada, caso se acelere

suficientemente a implantação do IPv6 por parte dos provedores de serviço na rede. Espera-se que a transição para o IPv6 seja rápida. Provavelmente, ele estará plenamente difundido na Internet nos próximos anos. No Brasil, o Comitê Gestor da Internet ([http://cgi.br](http://cgi.br)) coordena o cronograma para a implantação do protocolo no país. Ele é construído com base no diálogo com diversos provedores de acesso, de serviços e operadoras de telecomunicações.

### 1.5 Principais características do IPv6

Para compreensão das principais características do IPv6, torna-se necessária a compreensão da estrutura de seu cabeçalho e das diferenças entre os cabeçalhos da versão IPv4, de forma que seja possível compreender o que aprimorado no funcionamento do protocolo. A figura a seguir apresenta uma topologia de uma rede local doméstica, com um *notebook* conectado via *wi-fi* a um roteador *wireless* que, por sua vez, está conectado à Internet. Observa-se na topologia que o *notebook* recebeu um pacote de dados (PDU, do inglês *Protocol Data Unit*), cujos detalhes são apresentados à esquerda da topologia. Ao revisar os campos do PDU observa-se que está utilizando a versão 4 do protocolo IP, sendo possível também observar todos os campos que compõem uma PDU no IPv4.

Figura 5 – Topologia de uma rede doméstica conectada à Internet, com destaque para o cabeçalho

de um pacote de dados (PDU) no protocolo IPv4

Fonte: Elaborado pelo autor (2020)

Na figura “Campos de um pacote de dados utilizando o protocolo IPv4” é possível observar todos os campos que compõem um pacote de dados utilizando o protocolo IPv4.

Figura 6 – Campos de um pacote de dados utilizando o protocolo IPv4

Fonte: Elaborado pelo autor (2020)

Como apresentado na figura, o cabeçalho IPv4 é composto por 12 campos fixos, que podem ou não conter opções responsáveis por fazer com que o tamanho varie de 20 a 60 *bytes*. Estes campos são destinados transmitir informações, com destaque para:

- A versão do protocolo.
- O tamanho do cabeçalho e dos dados.
- O tipo do serviço a ser utilizado.
- O tamanho total do pacote.
- A fragmentação dos pacotes.
- O tempo de vida do pacote.
- O protocolo da camada seguinte (TCP, UDP, ICMP).
- A integridade dos dados (*checksum*).

- O endereço de origem do pacote (SRC IP).
- O endereço de destino do pacote (DST IP). Algumas mudanças foram realizadas no formato do cabeçalho base do IPv6
de modo a torná-lo mais simples. O número de campos foi reduzido para apenas oito e o tamanho foi fixado de 40 *bytes*. Além disso, ele ficou mais flexível e eficiente com a adição de cabeçalhos de extensão que não precisam ser processados por roteadores intermediários. Tais alterações permitiram que, mesmo com um espaço de endereçamento quatro vezes maior que o do IPv4, o tamanho total do cabeçalho IPv6 fosse apenas duas vezes. Entre as mudanças ocorridas no cabeçalho do IPv6, destaca-se a remoção de seis dos campos existentes cabeçalho IPv4. Isso ocorre como resultado tanto da inutilização de suas funções quanto de sua reimplementação com o uso de cabeçalhos de extensão. A figura “Representação do cabeçalho do protocolo IPv6 em um pacote de dados” apresenta os campos do cabeçalho IPv6.

Figura 7 – Representação do cabeçalho do protocolo IPv6 em um pacote de dados

Fonte: Elaborado pelo autor (2020)

A figura “Comparativo entre os cabeçalhos no protocolo IPv4 e IPv6” apresenta um resumo comparativo entre as diferenças dos cabeçalhos no protocolo IPv4 e no protocolo IPV6.

Figura 8 – Comparativo entre os cabeçalhos no protocolo IPv4 e IPv6

Fonte: Elaborado pelo autor (2020)

Analisando a figura observa-se que a primeira remoção foi a do campo “Tamanho do Cabeçalho” (IHL) que se tornou desnecessário uma vez que seu valor foi fixado. A seguir, os campos “Identificação”, “Flags”, “Deslocamento do Fragmento” e “Opções e Complementos” passaram a ter suas informações indicadas em cabeçalhos de extensão apropriados. Por fim, o campo “Soma de Verificação” (*Checksum*) foi descartado com o objetivo de deixar o protocolo mais eficiente já que outras validações são realizadas pelos protocolos das camadas superiores da rede. Outra alteração realizada com o intuito de agilizar o processamento foi a renomeação e reposicionamento de quatro campos conforme a quadro Comparativo entre os cabeçalhos IPv4 e IPv6.

Quadro 2 – Comparativo entre os cabeçalhos IPv4 e IPv6

Fonte: Elaborado pelo autor (2020)

Como resultado, o cabeçalho do IPv6 fiou organizado com os seguintes campos:

- **Versão (4 *bits*)**- identifica a versão do protocolo utilizado. No caso, o valor
desse campo é 6.

- **Classe de tráfego (8 *bits*)** – identifica os pacotes por classes de serviços ou
prioridade. Ele provê as mesmas funcionalidades e definições do campo “Tipo de Serviço do IPv4″.

- **Identificador de fluxo (20 *bits*)** – identifica pacotes do mesmo fluxo de
comunicação. Idealmente esse campo é configurado pelo endereço de destino para separar os fluxos de cada uma das aplicações e os nós intermediários de rede podem utilizá-lo de forma agregada com os endereços de origem e destino para realização de tratamento específico dos pacotes.

- **Tamanho dos dados (16 *bits*)** – indica o tamanho, em *bytes*, apenas dos
dados enviados junto ao cabeçalho IPv6. Substituiu o campo tamanho total do IPv4, que indicava o tamanho do cabeçalho mais o tamanho dos dados transmitidos. Contudo o tamanho dos cabeçalhos de extensão também é somado nesse novo campo.

- **Próximo cabeçalho (8 bits)** – identifica o cabeçalho de extensão que segue
o atual. Ele foi renomeado (no IPv4, chamava-se protocolo) para refletir a nova organização dos pacotes IPv6, uma vez que ele deixou de conter os valores referentes a outros protocolos, para indicar os tipos dos cabeçalhos de extensão.

- **Limite de Encaminhamento (8 bits)** – esse campo é decrementado a cada
salto de roteamento e indica o número máximo de roteadores pelos quais o pacote

pode passar antes de ser descartado. Ele padronizou o modo como o campo tempo de vida (TTL) do IPv4 vinha sendo utilizado, o qual diferia significativamente da descrição original que o definia como o tempo, em segundos, para o pacote ser descartado caso não chegasse ao seu destino.

- **Endereço de origem (128 bits)** – indica o endereço de origem do pacote.
- **Endereço de destino (128 bits)** – indica o endereço de destino do pacote.
### 1.6 Endereçamento no protocolo IPv6

O protocolo IPv6 apresenta como principal característica e justificativa maior para o seu desenvolvimento, o aumento no espaço para endereçamento para equipamentos conectados à Internet. Por isso, é importante conhecermos as diferenças entre os endereços IPv4 e IPv6, saber reconhecer a sintaxe dos endereços IPv6 e conhecer os tipos de endereços IPv6 existentes e suas principais características. Como já vimos antes, no IPv4, o campo do cabeçalho reservado para o endereçamento possui 32 *bits*. Este tamanho possibilita um máximo de

4.294.967.296 endereços distintos. A época de seu desenvolvimento, está quantidade era considerada suficiente para identificar todos os computadores na rede e ainda acomodar o surgimento de novas sub-redes. No entanto, com o rápido crescimento da Internet, surgiu o problema da escassez dos endereços IPv4, motivando a criação de uma nova geração do protocolo IP. O IPv6 possui um espaço para endereçamento de 128 *bits*, sendo possível obter 340.282.366.920.938.463.463.374.607.431.768.211.456 endereços. Este valor representa aproximadamente 79 octilhões (7,9×10
28 ) de vezes a quantidade de endereços IPv4 e representa, também, mais de 56 octilhões (5,6×10 28 ) de endereços por ser humano na Terra, considerando-se a população estimada em 6 bilhões de habitantes. Os 32 *bits* dos endereços IPv4 são divididos em quatro grupos de 8 *bits* cada, separados por “.”, escritos com dígitos decimais. Por exemplo: **192.168.0.10**.

Já a representação dos endereços IPv6, divide o endereço em oito grupos de *bits*, separando-os por “:”, escritos com dígitos hexadecimais (0-F). Por exemplo: **2001:0DB8:AD1F:25E2:CADE:CAFE:F0CA:84C1** Na representação de um endereço IPv6 é permitido utilizar tanto caracteres maiúsculos quanto minúsculos.

Além disso, regras de abreviação podem ser aplicadas para facilitar a escrita de alguns endereços muito extensos. É permitido omitir os zeros a esquerda de cada bloco de 16 *bits*, além de substituir uma sequência longa de zeros por “::”. Por exemplo, o endereço **2001:0DB8:0000:0000:130F:0000:0000:140B** pode ser escrito como **2001:DB8:0:0:130F::140B** ou **2001:DB8::130F:0:0:140B**. Neste exemplo, é possível observar que a abreviação do grupo de zeros só pode ser realizada uma única vez, caso contrário poderá haver ambiguidades na representação do endereço. Se o endereço anterior fosse escrito como 2001:DB8::130F::140B, não seria possível determinar se ele corresponde a 2001:DB8:0:0:130F:0:0:140B, a 2001:DB8:0:0:0:130F:0:140B ou 2001:DB8:0:130F:0:0:0:140B. Esta abreviação pode ser feita também no fim ou no início do endereço, como ocorre em 2001:DB8:0:54:0:0:0:0 que pode ser escrito da forma 2001:DB8:0:54::. Outra representação importante é a dos prefixos de rede. Em endereços IPv6 ela continua sendo escrita do mesmo modo que no IPv4, utilizando a notação CIDR (de *Classless Inter-Domain Routing*). Esta notação é representada da forma “*endereço-IPv6/tamanho do prefixo*”, em que “*tamanho do prefixo*” é um valor decimal que especifica a quantidade de *bits* contíguos à esquerda do endereço que compreendem o prefixo. O exemplo de prefixo de sub-rede apresentado a seguir indica que dos 128 *bits* do endereço, 64 *bits* são utilizados para identificar a sub- rede.

- Prefixo: 2001:db8:3003:2::/64
- Prefixo global: 2001:db8::/32
- ID da sub-rede: 3003:2 Esta representação também possibilita a agregação dos endereços de forma
hierárquica, identificando a topologia da rede por meio de parâmetros como posição

geográfica, provedor de acesso, identificação da rede e divisão da sub-rede. Com isso, é possível diminuir o tamanho da tabela de roteamento nos roteadores e agilizar o encaminhamento dos pacotes. Com relação a representação dos endereços IPv6 em URLs (*Uniform Resource Locators*), estes agora passam a ser representados entre colchetes. Deste modo, não haverá ambiguidades caso seja necessário indicar o número de uma porta juntamente com a URL. Observe os exemplos a seguir:

- [http://[2001:12ff:0:4::22](http://[2001:12ff:0:4::22)]/index.html
- [http://[2001:12ff:0:4::22](http://[2001:12ff:0:4::22)]:8080 Existem no IPv6 três tipos de endereços definidos:
- ***Unicast*** – este tipo de endereço identifica uma única interface, de modo que um pacote enviado a um endereço *unicast* é entregue a uma única interface conectada à rede.
- ***Anycast*** – identifica um conjunto de interfaces. Um pacote encaminhado a um endereço *anycast* é entregue a interface pertencente a este conjunto mais próxima da origem (de acordo com distância medida pelos protocolos de roteamento). Um endereço *anycast* é utilizado em comunicações de um-para-um-de-muitos.
- ***Multicast*** – também identifica um conjunto de interfaces, entretanto, um pacote enviado a um endereço *multicast* é entregue a todas as interfaces associadas a esse endereço. Um endereço *multicast* é utilizado em comunicações de um para muitos. Diferente do IPv4, no IPv6 não existe endereço *broadcast*, responsável por
direcionar um pacote para todos os nós de um mesmo domínio. No IPv6, essa função foi atribuída à tipos específicos de endereços *multicast*.

### 1.7 Segurança em IPv6

Quando o protocolo IPv4 foi concebido, definiu-se que os dados enviados em um determinado pacote IP não receberiam, nesta camada, qualquer tipo de criptografia e, caso esta proteção fosse necessária, caberia à camada de aplicação

esta responsabilidade. Dessa forma, pode-se dizer que o protocolo IPv4 transporta os dados de forma que os torna visível em caso de uma interceptação, deixando a criptografia (segurança) para ser implementado por outros protocolos complementares. Outro ponto, também não previsto na concepção do protocolo IP, é a autenticidade do pacote, por exemplo, o endereço IP de origem contido no pacote pode ser alterado ou falsificado e o dispositivo destino não terá como validar sua autenticidade.

### 1.8 IPv6 e IPsec

Uma extensão do protocolo IP, que visa prover serviços de segurança como autenticação, integridade e confidencialidade foi desenvolvida em uma combinação de protocolos (comumente referenciada como suíte de protocolos) denominada IPsec. Os serviços são providos na camada IP e oferecem, por conseguinte, proteção às camadas superiores. A arquitetura do IPsec foi originalmente especificada na RFC2401 em 1998 e posteriormente atualizada pela RFC4301 em

2005. Ela foi desenvolvida originalmente para o IPv6, mas adaptado para funcionar também com o IPv4. É pouco utilizado, contudo, com o IPv4, porque não funciona em conjunto com o NAT (*Network Address Translation*), serviço amplamente difundido em redes desse tipo. Então, como o IPsec foi desenvolvido para ser utilizado junto ao IPv6 cuja especificação original não considera a utilização de NAT e como o NAT altera o endereço de origem do pacote antes de encaminhá-lo, isto invalida o pacote com IPsec. Para que o IPsec funcione por intermédio de NAT algumas adaptações são necessárias, por exemplo, pode ser utilizado NAT que em vez de alterar o endereço de origem no próprio pacote encapsula o pacote original que será desencapsulado no destino. Um ponto fundamental para o funcionamento do IPsec são as chaves a serem usadas para autenticação, integridade e criptografia. É necessário que os dois lados saibam as chaves que devem ser usadas. Um ponto recorrente quando se fala de criptografia é como trocar as chaves por um meio que ainda não está seguro. As ideias básicas de utilizar outro meio como telefone ou *e-mail* criptografado são válidas, mas necessitam de intervenção humana. O IPsec sugere a utilização de um

protocolo (o protocolo IKE) que resolve a maior parte dos possíveis ataques, mas que ainda possui algumas vulnerabilidades. Uma última consideração com relação ao IPsec é que apesar de não ter sido projetado como técnica de transição de IPv4 para IPv6, ele pode ser utilizado com esta finalidade, tratando todo o pacote IPv6 como dado e encapsulando este em um pacote ESP IPv4. IPsec também pode ser utilizado para encapsular um pacote IPv4 em IPv6.

### 1.9 Proteções contra varreduras de rede

Um ataque muito comum em redes IPv4 é a varredura de redes (*port scan* *atack*) para determinar quais são os endereços IP válidos em uma rede e quais portas (TCP ou UDP) estão abertas para, posteriormente, atacar os dispositivos. Como as redes IPv4 possuem uma pequena quantidade de endereços possíveis, torna-se relativamente fácil verificar se um IPv4 está em uso ou não. Na publicação ‘IPv6 Básico’ do NIC.br, disponível on-line em [http://ipv6.br](http://ipv6.br) e que subsidiou o conteúdo deste capítulo, é apresentado um cálculo que ilustra bem essa operação:

Se todos os endereços IPv4 fossem verificados sequencialmente a uma taxa de 1.000 endereços por segundo seriam necessários 50 dias para varrer os

4.294.967.296 endereços IPv4. A primeira forma de defesa do IPv6 é a grande quantidade de endereços possíveis. Se considerarmos somente os 64 bits menos significativos do endereço, utilizados na autoconfiguração, uma varredura destes endereços com a mesma taxa de 1000 endereços por segundo seriam necessários 257.698.037.760 dias ou 705 milhões de anos. Se considerarmos todos os 128 bits disponíveis do endereçamento seriam necessários 10,8 x 1030 (10,8 noniliões) de anos (IPV6.BR, 2021. Disponível em: <[http://ipv6.br/post/enderecamento/](http://ipv6.br/post/enderecamento/)>. Acesso em: 20 set. 2021.).
Entretanto, não é possível afirmar que esta quantidade de endereços é suficiente para proteger redes de ataques de varredura. Pesquisas nas redes atuais mostram que apesar da grande quantidade de endereços possíveis, alguns padrões de endereçamento existem. Existindo um padrão, passa a ser possível fazer uma varredura desde que se utilize alguma inteligência, buscando por endereços dentro dos padrões e descobrindo dispositivos em tempo suficiente para a realização de ataques.

### 1.10 IPv6 e firewalls

No IPv4 o ARP (*Address Resolution Protocol*) era um protocolo independente do IP, que funcionava entre as camadas 2 e 3. Normalmente, o mapeamento entre os endereços IP e os endereços físicos (endereços de camada 2, como o endereço MAC) não eram uma preocupação no uso de firewalls. No IPv6, essa função é realizada por novos protocolos, que utilizam mensagens ICMPv6. Outras mudanças, como a nova autoconfiguração *stateless* e a não fragmentação dos pacotes por roteadores, também dependem de troca de informações via ICMPv6. Logo, há aqui uma grande mudança de paradigma: se os pacotes ICMPv6 forem arbitrariamente bloqueados, a rede simplesmente para de funcionar. Os componentes de segurança de redes, tais como listas de controle de acesso (ACLs) de roteadores e *firewalls*, devem ser geridos cuidadosamente para preservar a funcionalidade ICMPv6. Quaisquer medidas de segurança em um segmento de rede devem permitir os nós IPv6 a usarem ICMPv6 para realizar as tarefas essenciais como *Neighbor Discovery* e *Path MTU Discovery*, entre outras. Se um roteador IPv6 não for capaz de receber mensagens de *Router* *Solicitation* nem de respondê-las, os nós que enviaram as mensagens podem se encontrar na situação de negação de serviço (*denial of service*). As mensagens de *Path MTU Discovery* devem poder atravessar os perímetros da rede, de modo a permitir o funcionamento apropriado de comunicações IPv6 fim a fim. Quaisquer redes IP, independentemente de serem somente IPv4 ou serem pilha dupla (IPv4 e IPV6), devem possuir a capacidade de detectar e verificar pacotes ICMPv6 e IPv6. A ausência dessa capacidade permite que IPv6 mal-intencionados atuem em redes que deveriam operar somente em IPv4. ICMPv6 é fundamental para a operação de redes IPv6, e mesmo IPv6 maliciosos dependem de ICMPv6 para atuarem. Administradores e gestores de redes devem verificar se suas ferramentas de monitoração conseguem analisar o tráfego ICMPv6 de forma similar ao que já é feito com ICMP no IPv4. É importante estabelecer políticas de filtragem para a rede local de modo a limitar mensagens ICMPv6 que possam trafegar entre a rede local e a Internet. O tratamento de regras de *firewall* para o tráfego de ICMPv6 requer uma precisão maior do que o equivalente para IPv4. Determinados aspectos do IPv6, tal como o *Path MTU Discovery*, requerem a transmissão das mensagens ICMPv6

associadas (e.g., *Packet Too Big*) para o funcionamento adequado. Por outro lado, mensagens associadas a outros aspectos, como o *Neighbor Discovery*, não devem ser transmitidas além do *link* local. Consequentemente, a opção de permitir tudo ou bloquear tudo para gerência de tráfego ICMP, a qual poderia ser aplicada em IPv4, não é apropriada para IPv6.

*Firewalls* deveriam ser capazes de bloquear ou permitir tráfego ICMPv6 seletivamente com base no tipo e no código. *Firewalls* mais sofisticados podem fazer melhor ao associar tipos específicos de mensagens ICMPv6 orientados à conexão (tais como *Packet Too Big* ou, em algumas situações, *Destination Unreachble*) aos registros de estados correspondentes para conexões existentes (fluxos TCP, UDP ou SCTP), de modo que esses *firewalls stateful* possam ser mais restritivos quanto aos tipos permitidos para os nós que legitimamente possam ser parte dos fluxos de tráfego permitidos.

### CONCLUSÃO

Neste capítulo, vimos que desde 1983 a Internet é baseada no Protocolo IP versão 4, ou IPv4. Também verificamos que uma das funções do protocolo de Internet é identificar cada dispositivo na rede mundial com um endereço numérico único, que chamamos de endereço IP, e toda a comunicação entre dispositivos conectados na rede depende desses endereços. No Brasil e na América Latina já não temos mais endereços IPv4 disponíveis para conectar novos dispositivos e, por isso, quando não se utiliza recursos de NAT, faz-se uso de uma nova versão do protocolo IP nas redes: o IPv6. Assim vimos que o IPv6 é uma nova versão do IP, uma evolução do IPv4, com muito mais endereços. Entretanto, estudamos que o IPv6 é suficientemente diferente do IPv4 para que eles não sejam compatíveis, ou seja, eles não interoperam. Não dá para usar IPv4 em uma parte da Internet e IPv6 em outra, porque esses diferentes pedaços, simplesmente, não poderiam se comunicar. Essa foi uma decisão de projeto necessária para acrescentar algumas características interessantes no novo protocolo.

Apesar disso, por ter complicado um pouco a transição, foi adotada uma solução relativamente simples: os dois serão utilizados em paralelo durante uma fase de transição. O caminho é usar ambos simultaneamente por alguns anos e, depois, ir desativando o protocolo antigo aos poucos. Muitos *sites* importantes, por exemplo, já funcionam tanto com o IPv6, como com o protocolo antigo. Com isso, o fim do IPv4 não acontecerá de uma hora para outra. Tecnologias como NAT, CIDR e DHCP que foram desenvolvidas com bastante sucesso contribuíram e continuarão contribuindo para dar mais tempo a essa transição.

O IPv6 é fundamental, então, para a expansão da Internet, possibilitando a continuidade da adição de novos usuários e o desenvolvimento da Internet das Coisas, interligando os mais diversos tipos de objetos inteligentes. Mesmo que uma determinada rede já esteja conectada à Internet e tenha endereços IP versão 4 suficientes para a sua expansão, nos próximos anos, ela não pode ficar à parte na transição para o IPv6.

Desde meados de 2000, a implantação do IPv6 está em andamento nas redes de comunicação. Conhecer a estrutura atual do endereço IPv6 permite a você, profissional de Engenharia de Software, compreender os desafios que este protocolo impõe aos sistemas computacionais.

### REFERÊNCIAS

BEIJER. IPS da APNIC – Ásia e Pacífico! **Redes Linux**, 18 nov. 2013. Disponível em: <[https://linuxrede.wordpress.com/category/roteamento/](https://linuxrede.wordpress.com/category/roteamento/)> Acesso em: 12 nov.

2024. COMER, D. **Redes de Computadores e Internet.** 6 ed. São Paulo: Editora Bookman, 2016. FOROUZAN, B. A.; MOSHARRAF, F. **Redes de Computadores:** uma **abordagem** **top-down**. São Paulo: editora AMGH, 2013. IPV6.BR. Endereçamento. Disponível em: <[http://ipv6.br/post/enderecamento/](http://ipv6.br/post/enderecamento/)>. Acesso em: 17 nov. 2023 KASHIWAKURA, M. K.; MOREIRAS, A. M. **Esgotamento do IPv4 e implantação** **do IPv6.** Curitiba: Núcleo de Informação e Coordenação do Ponto BR, 2013. KUROSE, J. F.; ROSS, K. W. **Redes de Computadores e a Internet: uma** **abordagem top-down**. 7 ed. São Paulo: Editora Pearson Universidades, 2016. TANENBAUM, A. S. **Redes de Computadores.** 5 ed. São Paulo: Editora Pearson Universidades, 2011. STALLINGS, W. **Redes e sistemas de comunicação de dados.** 2 ed. São Paulo: Editora GEN LTC, 2017.

### GLOSSÁRIO

### Termo Explicação.

Qualquer dispositivo (por exemplo: microcomputador *desktop*, *notebook*, *tablet*, *smartphone*, *smart watch* e geladeira) conectado a uma rede, podendo oferecer informações, recursos, serviços e aplicações aos usuários ou outros equipamentos ***Host*** (*hosts*) em uma rede de comunicação. Todo *host* na Internet precisa obrigatoriamente ter configurado a arquitetura TCP/IP e possuir um endereço único e exclusivo (o seu identificador) fornecido por meio dessa arquitetura: **o endereço IP.**

Um nome próprio utilizado para denominar uma rede mundial de comunicação que interliga redes de comunicação no mundo inteiro. É formada pela conexão entre centenas de milhares de redes menores. A Internet tem suas políticas controladas **Internet** pelo IAB *(*Internet Architecture Board), um fórum patrocinado pela Internet Society, uma comunidade aberta formada por usuários, fabricantes, representantes governamentais e pesquisadores. Assim, dizemos que a gestão da Internet é descentralizada.

*internet* (com letra minúscula) e *internetworking* são termos usados para definir uma rede genérica formada pela interligação de redes utilizando o ***internet* e *internetworking*** protocolo TCP/IP, por exemplo, três redes isoladas que decidem trocar informações entre si utilizando a arquitetura TCP/IP.

**NAT** Em redes de computadores, *network address*

*translation* (NAT), também conhecido como *masquerading*, é uma técnica que consiste em reescrever os endereços IP de origem de um pacote que passam por um roteador ou *firewall*, de maneira que um computador de uma rede interna (utilizando um endereço IP privado, que não é visível para a Internet) tenha acesso ao exterior ou rede mundial de computadores, tendo seu endereço privado traduzido para um endereço público.