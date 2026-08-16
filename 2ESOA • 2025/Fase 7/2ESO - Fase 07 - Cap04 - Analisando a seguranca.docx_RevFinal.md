### Analisando a segurança na rede

## AGORA SIM, UM FULL STACK

# ANALISANDO A SEGURANÇA NA REDE

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Incidentes reportados ao Cert.br envolvendo equipamentos conectados à

Internet no Brasil....................................................................................................... 4

Figura 2 – Topologia com **descrição** de uma Política de Segurança a ser

implementada por meio de ACLs nas interfaces do roteador................................... 12

Figura 3 – Topologia com a **tradução** de uma Política de Segurança em regras

ACLs nas interfaces do roteador............................................................................... 13

Figura 4 – Representação de uma ACL de entrada e uma ACL de saída em um

roteador..................................................................................................................... 14

Figura 5 – Representação de tráfego ACL em duas versões de protocolo IP em um

roteador..................................................................................................................... 16

Figura 6 – Detalhes da sintaxe de um comando para uma ACL padrão.................. 18

Figura 7 – Configuração de uma ACL padrão........................................................... 19

Figura 8 – Configuração e exibição de regras de uma ACL padrão......................... 19

Figura 9 – Funcionamento de máscara curinga em filtros de pacotes...................... 21

Figura 10 – Resultados da aplicação de uma máscara curinga............................... 21

Figura 11 – Exemplos de máscara curinga em ACLs............................................... 22

Figura 12 – Exemplos de máscara curinga em ACLs............................................... 23

Figura 13 – Cálculo da Máscara Curinga: exemplo 1............................................... 24

Figura 14 – Cálculo da Máscara Curinga: exemplo 2............................................... 24

Figura 15 – Cálculo da Máscara Curinga: exemplo 3............................................... 25

Figura 16 – Palavras-chave em Máscara Curinga: exemplo para host.................... 26

Figura 17 – Palavras-chave em Máscara Curinga: exemplo para any..................... 26

Figura 18 – Procedimento de configuração de regras de uma ACL padrão............. 27

Figura 19 – Procedimento de configuração de regras de uma ACL padrão para

permitir uma rede específica (rede 192.168.10.0 /24).............................................. 28

Figura 20 – Procedimento de configuração de regras de uma ACL padrão para negar

pacotes de um host específico (192.168.10.10) e permitir pacotes de uma sub-rede
específica.................................................................................................................. 29

Figura 21 – Procedimento de configuração de regras de uma ACL padrão para negar

pacotes de um host específico.................................................................................. 30

Figura 22 – Procedimento de exibição de regras de uma ACL em uma interface do

roteador..................................................................................................................... 31

Figura 23 – Procedimento de exibição de regras de uma ACL em uma interface do

roteador..................................................................................................................... 31

### SUMÁRIO

1 ANALISANDO A SEGURANÇA NA REDE............................................................ 4

1.1 Introdução ........................................................................................................... 4
1.2 Conceitos de Segurança Computacional............................................................ 5
1.3 Formas de proteção............................................................................................ 8
1.4 Listas de Controle de Acesso (ACL)................................................................... 10
1.5 Operação de uma Lista de Controle de Acesso (ACL)....................................... 13
1.6 Configuração de uma Lista de Controle de Acesso (ACL) Padrão..................... 17
1.7 O uso de Máscara Curinga em Lista de Controle de Acesso (ACL) Padrão...... 20
1.8 Exemplos de Lista de Controle de Acesso (ACL) Padrão................................... 27
1.9 Exibindo o resultado da configuração de uma ACL............................................ 31
Considerações finais................................................................................................. 32
REFERÊNCIAS......................................................................................................... 34

### 1 ANALISANDO A SEGURANÇA NA REDE

### 1.1 Introdução

Com a proliferação de ferramentas de ataques automáticos pela Internet, a facilidade crescente de se obter informações sobre quebras de segurança, o lançamento e divulgação de modernas técnicas, o número de tentativas de ataque e o sucesso dessas tentativas tem crescido de forma assustadora. Isso pode ser comprovado nas diversas pesquisas realizadas por órgãos especializados em segurança. A Figura “Incidentes reportados ao Cert.br envolvendo equipamentos conectados à Internet no Brasil” apresenta um estudo do Cert.br, que mantém estatísticas sobre notificações de incidentes a ele reportados.

Figura 1 – Incidentes reportados ao Cert.br envolvendo equipamentos conectados à Internet no Brasil

Fonte: CERT.BR (2019)

O CERT.br é o Grupo de Resposta a Incidentes de Segurança para a Internet no Brasil, mantido pelo NIC.br, do Comitê Gestor da Internet no Brasil. É responsável

por tratar incidentes de segurança em computadores que envolvam redes conectadas à Internet no Brasil. Ao analisar o crescimento no número de incidentes envolvendo a Internet no Brasil, percebemos que é necessário o desenvolvimento constante de novas técnicas que possam prover segurança computacional.

No meio computacional, o termo segurança da informação é usado com o significado de minimizar vulnerabilidade de dados, informação, conhecimento e infraestrutura que os suporta. Vulnerabilidade é qualquer fraqueza que pode ser explorada para se violar um sistema ou as informações que ele contém.

A segurança computacional está relacionada à necessidade de proteção contra o acesso ou a manipulação (intencional ou não) de informações confidenciais por elementos não autorizados e a utilização não autorizada do computador ou de seus dispositivos periféricos. A necessidade de proteção deve ser definida em termos das possíveis ameaças e riscos e dos objetivos de uma organização, formalizada nos termos de uma política de segurança. A segurança computacional depende mais do que a integridade do software e mecanismos de proteção do sistema operacional em uso; ela também é dependente da própria configuração e uso do software com base na política de segurança previamente definida. Este capítulo apresenta conceitos importantes sobre segurança em redes de computadores e explica como configurar e solucionar problemas de Listas de Controle de Acesso (ACL) como parte de uma solução de segurança. Serão apresentadas dicas, considerações, recomendações e orientações sobre como usar ACL.

### 1.2 Conceitos de Segurança Computacional

Para uma discussão sobre segurança computacional, é necessário primeiramente ter em mente três importantes conceitos básicos de segurança da informação: *confidencialidade, integridade* e *disponibilidade* e também três conceitos relacionados às pessoas que usam tal informação: *autenticação,* *autorização* e *não-repúdio*. Quando informações são lidas ou copiadas por alguém não autorizado a fazê-lo, o resultado é conhecido como perda de confidencialidade. Para alguns

tipos de informações, confidencialidade é um atributo indispensável. Como exemplo, podemos considerar dados de pesquisas, especificações de um novo produto e estratégias de investimento empresarial. Em algumas localizações, há uma obrigação moral (e até mesmo legal em alguns casos) de proteger a privacidade dos dados referentes a um indivíduo. Isto é particularmente verdadeiro para empresas como bancos, companhias de empréstimo, companhias de cartão de crédito e empresas na área de saúde. Informações podem ser corrompidas quando disponíveis em uma rede. Quando uma informação é modificada de uma forma não esperada, o resultado é conhecido com perda de integridade. Isso significa que mudanças não autorizadas são realizadas nas informações, seja por erro humano ou de forma intencional. Integridade é particularmente importante para informações de segurança críticas e dados financeiros usados para atividades como controle de tráfego aéreo, contabilidade financeira e transações bancárias. A informação também pode ser apagada ou ser inacessível, resultando na falta de disponibilidade. Isso significa que pessoas que são autorizadas a acessar a informação, não podem fazê-la.

Disponibilidade é frequentemente o atributo mais importante em negócios que dependem da informação. Disponibilidade de uma rede é importante quando se depende da conexão com a rede para realização de atividades essenciais à execução da missão da organização. Quando um usuário não pode acessar a rede ou serviços específicos suportados pela rede, dizemos que houve uma falha conhecida como uma negação do serviço (*DoS – Denial of Service*). Para tornar a informação disponível para aqueles que precisam dela e são autorizados a acessá-la, organizações usam autenticação e autorização. Autenticação é utilizada para provar que o usuário é quem diz ser. Este processo envolve alguma coisa que o usuário conhece (como uma senha), alguma coisa que ele tenha (como um *smartcard*) ou alguma coisa sobre o usuário que prove sua identificação (com o uso de recursos biométricos). Autorização, por sua vez, é o ato de determinar se um usuário particular (ou sistema computacional) tem o direito de executar certa atividade, como a leitura de um arquivo ou a execução de um programa. Autenticação e autorização são processos empregados em conjunto. Os usuários precisam ser autenticados antes de executarem uma atividade que eles

estão autorizados a executar. A segurança fica mais forte quando o resultado de uma autenticação não pode ser negado posteriormente (ou seja, o usuário não poderá negar que executou uma determinada atividade). Este processo é conhecido como não-repudiação. Atualmente é muito comum os relatos sobre o ganho de acesso não autorizado à informação em uma rede insegura e de modo inverso e que está cada vez mais difícil identificar os invasores. Mesmo que os usuários não possuam nada importante armazenado em seus computadores, o computador pode ser visto como um ponto fraco que poderá ser explorado para facilitar o acesso não autorizado às informações de uma organização. Em muitas vezes, informações aparentemente simples podem contribuir para o comprometimento de um sistema computacional. Informações que os invasores consideram úteis incluem quais hardwares, softwares, configurações, tipo de conexão com a rede, número de telefones e procedimentos de acesso e autorização estão sendo utilizados. Informações relacionadas à segurança podem permitir que indivíduos não autorizados ganhem o acesso a importantes arquivos e programas e, dessa forma, comprometam a segurança do sistema. Exemplos de informações importantes são: senhas, informações pessoais e algoritmos de criptografia. Conforme relatos de importantes centros mundiais especializados em segurança computacional (ex. CERT e NBSO), ninguém está imune quando se está conectado à Internet.

Diversas estatísticas demonstram que entre os afetados estão grandes bancos e companhias financeiras, companhias de seguro, órgãos governamentais, hospitais, *network service providers e* universidades. Entre as invasões, muitas irão acarretar perda financeira de forma direta (ex. uma transferência monetária) e/ou indireta (comprometimento da imagem da organização).

### 1.3 Formas de proteção

A tarefa de um profissional na área de TI, em especial o administrador de rede, fica extremamente sobrecarregada com administração dos recursos necessários para a administração de segurança. Em apoio a essa árdua tarefa, uma grande variedade de soluções tem sido desenvolvida para ajudar organizações e administradores a proteger seus sistemas e informações contra invasores. Essas soluções ajudam a definir regras, detectar atividades suspeitas, proteger contra-ataques ou operações não-usuais e responder a eventos que afetam a segurança. Entre as formas de proteção destacam-se:

a. ***Política de segurança:*** uma política de segurança é um conjunto de normas, regras e práticas que regulam como uma organização gerencia, protege e distribui suas informações e recursos. Um dado sistema é considerado seguro em relação a uma política de segurança, caso garanta o cumprimento das leis, regras e práticas definidas nessa política. Uma política de segurança provê formas de preservação da confidencialidade, integridade e disponibilidade da informação. Uma política de segurança deve incluir regras detalhadas, definindo como as informações e recursos da organização devem ser manipulados ao longo de seu ciclo de vida, ou seja, desde o momento que passam a existir no contexto da organização até quando deixam de existir. A implantação de uma política de segurança baseia-se na aplicação de regras que limitam o acesso de uma entidade às informações e aos recursos, com base na comparação do seu nível de autorização relativo a essa informação ou recurso, na designação da sensibilidade da informação ou recurso e na forma de acesso empregada. Assim, a política de segurança define o que é, e o que não é permitido, em termos de segurança, durante a operação de um dado sistema. A base de uma política de segurança é a definição do comportamento autorizado para os indivíduos que interagem com um sistema.
b. ***Firewall:*** Um *firewall* é uma coleção de hardware e software projetado para examinar o tráfego em uma rede e os serviços requisitados. Ele é basicamente um dispositivo que impede que pessoas externas acessem

sua rede. Esse dispositivo é, em geral, um computador, um roteador, um computador que executa um filtro de pacotes independente (*standalone)*, um software *proxy* ou um *firewall-in-a-box* (um dispositivo proprietário de hardware que desempenha as funções de filtro e *proxy*). Seu propósito é eliminar, do fluxo, aqueles pacotes ou requisições que não se encaixam nos critérios de segurança previamente estabelecidos pela organização em sua Política de Segurança. Uma vez que os *firewalls* são tipicamente a primeira linha de proteção contra invasores, sua configuração deve ser cuidadosamente implementada e testada antes que conexões sejam estabelecidas entre a rede interna e a Internet. O *firewall* fundamenta-se no fato de que normalmente a segurança é inversamente proporcional à complexidade. Assim, proteger máquinas de uso geral onde são executadas diferentes aplicações e de variados portes é uma tarefa complicada, pois é muito improvável que nenhuma das várias aplicações apresente falhas que possam ser exploradas para violar a segurança do sistema. Dessa forma, fica muito mais fácil garantir a segurança isolando os dispositivos de uso geral de acessos externos, usando uma barreira de proteção que impeça a exploração das possíveis falhas.

***c. Sistema de Detecção de Intrusão:*** A detecção de intrusão é a prática de utilizar ferramentas automatizadas e inteligentes para detectar tentativas de invasão em tempo real. Apesar do uso dos diversos esquemas de segurança existentes, ainda existe a possibilidade de ocorrência de falhas nesses esquemas e, portanto, é desejável a existência de sistemas capazes de realizar a detecção de tais falhas e informar o administrador da rede. Intrusões podem ser difíceis de detecção porque existem muitas formas pela qual elas podem acontecer. Intrusos podem explorar as fraquezas conhecidas da arquitetura dos sistemas ou explorar o conhecimento de um sistema operacional para conseguir a autenticação normal de um processo. A tentativa de retirar uma falha do sistema pode introduzir uma nova falha ou expor uma falha existente, dando a oportunidade para um novo ataque. Uma quebra de segurança pode ser definida como uma ação ou um conjunto
de ações que vão contra a política de segurança vigente. Essa política de segurança

é criada com as necessidades particulares de cada local. Desta forma, o que é considerado uma quebra de segurança pode variar conforme o local. A política de segurança definirá o que pode ou não pode ser feito, por quem e sob quais circunstâncias. Ela define os procedimentos (Plano de Emergência) a serem tomados frente a uma invasão, quais são os recursos que devem ser prioritariamente protegidos, que nível de risco é aceitável, além de resolver questões éticas e polêmicas, por exemplo, se o administrador ou chefe tem o direito de ler o e-mail dos funcionários. Uma vez que se tenha tudo definido e que cada usuário e administrador esteja ciente dessa política, tem-se um quadro em que é fácil determinar se uma ação é considerada uma quebra de segurança e que medidas podem ser tomadas.

### 1.4 Listas de Controle de Acesso (ACL)

Uma das habilidades mais importantes para um profissional que atua na área de redes é o domínio de Listas de Controle de Acesso (ACL, do inglês *Access Control* *List*). A configuração de ACL em roteadores constitui mais um mecanismo para elevar segurança para uma rede. Para compreender a aplicação de ACL é importante ter em mente que profissionais da área de redes geralmente utilizam mecanismos de firewall para proteger suas redes do acesso externo não autorizado, ou para envio de dados não autorizados a partir da rede sob sua responsabilidade. Assim, podemos dizer que um firewall é configurado para filtrar a entrada e/ou a saída de pacotes não autorizados ou potencialmente perigosos em uma rede. Na maioria dos roteadores é possível realizar a configuração de filtragem de pacotes, de forma que seja possível incorporar ao roteador funcionalidades de um firewall simples, com recursos de filtragem básica com uso de ACL. Com isso, é possível utilizar ACL parar bloquear determinado tipo de tráfego ou permitir somente o tráfego autorizado entre redes.

Uma ACL pode ser compreendida como um conjunto de comandos (regras) que controlam se um roteador **permitirá** ou **negará** a passagem de pacotes por suas interfaces, utilizando como referência as informações encontradas no cabeçalho dos

pacotes. As ACLs estão entre os recursos do software utilizados com maior frequência em roteadores. Quando configuradas, as ACLs podem executar as seguintes tarefas:

- **Limitar o tráfego e aumentar o desempenho da rede:** por exemplo, se a política de segurança de uma empresa para a sua rede não permite tráfego de vídeo, ACLs que bloqueiam tráfego de vídeo podem ser configuradas no roteador e aplicadas em uma interface para realizar o bloqueio. Isso reduziria significativamente a carga da rede e aumentaria o seu desempenho.
- **Fornecer controle de fluxo de tráfego:** as ACLs podem restringir o fornecimento de atualizações de roteamento para garantir que as atualizações sejam de uma fonte conhecida.
- **Fornecer um nível básico de segurança para acesso à rede:** as ACLs podem permitir que um *host* acesse uma parte de uma rede externa a ele e, ao mesmo tempo, impedir que outro *host* acesse a mesma área. Por exemplo, o acesso à rede do setor financeiro poderá ser restrito a usuários autorizados.
- **Filtram tráfego com base no tipo de tráfego:** uma ACL pode, por exemplo, permitir tráfego de correio eletrônico, mas bloquear todo o tráfego de Telnet.
- **Selecionam hosts para permitir ou negar acesso aos serviços de rede:** as ACLs podem permitir ou negar a um usuário o acesso a tipos de protocolo, como FTP ou HTTP. Por padrão, um roteador vem de fábrica sem ACLs configuradas. Portanto, um
roteador não filtra o tráfego de pacotes. Também por padrão, o tráfego de pacotes entra por uma interface de um roteador e é encaminhado por outra interface seguindo as informações na tabela de roteamento do roteador. Entretanto, quando uma ACL for aplicada a uma interface, o roteador executará a tarefa adicional de avaliar todos os pacotes de rede que passam pela interface para determinar se o pacote pode entrar ou sair (ser encaminhado) pelo roteador.

A Figura “Topologia com descrição de uma Política de Segurança a ser implementada por meio de ACLs nas interfaces do roteador” apresenta uma topologia de redes com regras de uma política de segurança que deverão ser traduzidas em regras em ACLs a serem aplicadas nas interfaces de um roteador, transformando esse roteador em um firewall.

Figura 2 – Topologia com **descrição** de uma Política de Segurança a ser implementada por meio de

ACLs nas interfaces do roteador

Fonte: Elaborado pelo autor (2020)

Seguindo as regras definidas na política de segurança apresentadas na figura, uma ACL pode ser compreendida como uma lista sequencial de instruções de **permissão** ou de **negação**, conhecidas como entradas de controle de acesso (ACEs).

As ACEs também são chamadas de instruções da ACL. Quando o tráfego da rede passa através de uma interface de roteador configurada com uma ACL, o roteador compara as informações no pacote com cada ACE, em ordem sequencial, para determinar se o pacote corresponde a uma das ACEs. Esse processo é chamado de filtragem de pacote.

Na Figura “Topologia com a tradução de uma Política de Segurança em regras ACLs nas interfaces do roteador”, as regras definidas em uma política de segurança implementada na figura anterior (com a descrição) foram traduzidas em regras em

ACLs aplicadas nas interfaces do roteador. Ao longo desse tópico, estudaremos a construção dessas regras.

Figura 3 – Topologia com a **tradução** de uma Política de Segurança em regras ACLs nas interfaces

do roteador

Fonte: Elaborado pelo autor (2020)

### 1.5 Operação de uma Lista de Controle de Acesso (ACL)

Uma ACL agrupa um conjunto de regras que permitem maior controle dos pacotes que chegam às interfaces de entrada de um roteador, pacotes que são retransmitidos através do roteador e pacotes que saem das interfaces do roteador. As ACLs não atuam em pacotes que se originam do roteador. A filtragem de pacotes controla o acesso a uma rede analisando os pacotes de entrada e saída, encaminhando-os ou rejeitando-os com base nos critérios fornecidos. A filtragem de pacotes pode ocorrer na camada 3 ou na camada 4, como mostrado na

Figura “Representação de uma ACL de entrada e uma ACL de saída em um roteador”.

As ACLs que criam regras que filtram pacotes somente com informações da camada 3 (endereço IP) são denominadas **ACLs padrão**. As ACLs que criam regras

que filtram pacotes somente com informações da camada 3 (endereço IP) e camada 4 (portas TCP ou portas UDP) são denominadas **ACLs estendidas**.

Figura 4 – Representação de uma ACL de entrada e uma ACL de saída em um roteador

Fonte: Elaborado pelo autor (2020)

O endereço IPv4 de origem é um critério de filtragem definido em cada ACE de uma ACL IPv4 padrão. Um roteador configurado com uma ACL IPv4 padrão extrai o endereço IPv4 de origem do cabeçalho do pacote. O roteador começa na parte superior da ACL e compara o endereço com cada ACE sequencialmente. Quando houver correspondência, o roteador realizará a instrução, permitindo ou negando o pacote. Depois que uma correspondência for feita, as ACEs restantes na ACL, se houver, não serão analisadas. Caso o endereço IPv4 de origem não corresponda a nenhuma ACE na ACL, o pacote será descartado pelo roteador.

Importante

Por questões de segurança, a partir do momento que configurar uma ACL em uma interface do roteador, tudo o que não estiver explicitamente permitido, será bloqueado pela interface do roteador. Assim, é como se a última instrução de uma ACL fosse um comando para negar todo o tráfego não liberado anteriormente (um *deny* implícito). É como se essa instrução fosse automaticamente inserida no final de cada ACL, embora não esteja fisicamente presente. O “deny implícito” bloqueará todo o tráfego e, assim, uma ACL que não tenha pelo menos uma instrução de permissão bloqueará todo o tráfego.

Além da permissão ou negação de tráfego, as ACLs podem ser usadas selecionando tipos de tráfego que serão analisados, enviados ou processados de outras formas. Por exemplo, as ACLs podem ser usadas para classificar o tráfego para ativar o processamento de prioridade. Esse recurso é uma forma de priorizar determinados tipos de tráfego, possibilidade uma melhor qualidade do serviço.

As ACLs podem ser configuradas para serem aplicadas ao tráfego de entrada e de saída, como mostrado na Figura “Representação de uma ACL de entrada e uma ACL de saída em um roteador”. As ACLs configuradas em roteador podem ser:

- **ACLs de entrada**: os pacotes de entrada são processados antes de serem roteados para a interface de saída. Uma ACL de entrada é eficiente porque economiza o tempo gasto com a pesquisas de roteamento quando houver uma regra para descartar o pacote. Se o pacote for permitido pela ACL de entrada, ele será processado para roteamento. As ACLs de entrada são mais usadas para filtrar pacotes quando a rede conectada a uma interface de entrada é a única origem dos pacotes que precisa ser examinada (regras baseadas apenas no endereço de origem).
- **ACLs de saída**: os pacotes de entrada são encaminhados para a interface de saída e processados em seguida por meio da ACL de saída (se houver a configuração dessas regras). As ACLs de saída são mais usadas quando o mesmo filtro é aplicado aos pacotes que vêm de várias interfaces de entrada antes de saírem da mesma interface de saída. A configuração de ACLs em um roteador pode ser uma tarefa complexa. Para
cada interface do roteador pode haver várias políticas necessárias para gerenciar o tipo de tráfego permitido para entrar e sair dessa interface. O roteador na Figura “Representação de tráfego ACL em duas versões de protocolo IP em um roteador” tem duas interfaces configuradas para IPv4 e IPv6. Caso seja necessário ACLs para os dois protocolos, em ambas as interfaces e em ambas as direções, isso exigiria oito ACLs separadas. Cada interface teria quatro ACLs; duas ACLs para IPv4 e duas ACLs para o IPv6. Para cada protocolo, uma ACL é para tráfego de entrada e uma para o tráfego de saída. As ACLs não precisam ser configuradas em ambas as direções em um roteador. O número de ACLs e a direção aplicada à interface dependerão da política de segurança (requisitos de segurança) que está sendo implementados.

Figura 5 – Representação de tráfego ACL em duas versões de protocolo IP em um roteador

Fonte: Elaborado pelo autor (2020)

Aqui estão algumas diretrizes para o uso de ACLs:

- Use as ACLs em roteadores com firewall posicionados entre a rede interna e uma rede externa como a Internet.
- Use as ACLs em um roteador posicionado entre duas partes da rede para controlar o tráfego que chega ou sai de uma determinada parte da rede interna.
- Configure ACLs em roteadores de borda, isto é, roteadores situados nas bordas de suas redes. Isso fornece um buffer muito básico de rede externa, ou entre uma área menos controlada da sua própria rede e uma área mais delicada de sua rede.
- Configure ACLs para cada protocolo de rede configurado nas interfaces do roteador de borda. Você pode configurar uma ACL por protocolo, por direção e por interface:

- Uma ACL por protocolo: para controlar o fluxo de tráfego em uma interface, deve-se definir uma ACL para cada protocolo ativado na interface.
- Uma ACL por direção: controlam o tráfego em uma direção de cada vez em uma interface. Duas ACLs separadas devem ser criadas para controlar o tráfego de entrada e de saída.
- Uma ACL por interface: controlam o tráfego de uma interface, por exemplo, GigabitEthernet 0/0.
### 1.6 Configuração de uma Lista de Controle de Acesso (ACL) Padrão

Para usar ACLs padrão numeradas em um roteador Cisco, você deve, primeiro, configurar as regras que irão compor a ACL padrão e, depois, ativá-la em uma interface do roteador (interface de entrada ou interface de saída). O comando de configuração global **access-list** define uma ACL padrão com um número entre 1 e 99. O software IOS da Cisco, a partir da versão 12.0.1, estendeu esses números permitindo que números de 1300 a 1999 possam ser utilizados para ACL padrão. Dessa forma, é possível ter um máximo de 798 ACLs padrão possíveis. Esses números adicionais são chamados de ACLs de IPv4 expandido. A Figura “Detalhes da sintaxe de um comando para uma ACL padrão” fornece uma explicação detalhada da sintaxe da ACL padrão.

Figura 6 – Detalhes da sintaxe de um comando para uma ACL padrão

Fonte: Elaborado pelo autor (2020)

A sintaxe completa do comando para criar uma ACL padrão é a seguinte:

Router(config)# **access-list** *access-list-number* { **deny** | **permit** | **remark**} *fonte* [ *source-wildcard*][ **log**] ACEs podem negar ou permitir pacotes com origem em um host individual ou intervalo de endereços de host. Para criar uma instrução de host na ACL numerada 10, que permita um host específico com o endereço IPv4 **192.168.10.10**, você deve inserir:

**R1(config)# access-list 10 deny host 192,168.10.10**

Como mostrado na Figura “Configuração de uma ACL padrão”, para criar uma instrução que permita um intervalo de endereços IPv4 em uma ACL numerada 10 e todos os endereços IPv4 na rede **192.168.10.0/24**, você deve inserir:

**R1(config)# access-list 10 permit 192.168.10.0 0.0.0.255**

O parâmetro **0.0.0.255**, apresentado após o número IP da rede, é denominado máscara curinga. Uma máscara curinga é utilizada para o agrupamento de endereços IP em um intervalo e será visto um pouco mais à frente.

Figura 7 – Configuração de uma ACL padrão

Fonte: Elaborado pelo autor (2020)

Para remover a ACL, o comando global de configuração **no access-list** é utilizado. Na Figura “Configuração de uma ACL padrão”, a utilização do comando **show** **access-list** confirma que a lista de acesso 10 foi removida.

Normalmente, quando um administrador criar uma ACL, a finalidade de cada instrução é conhecida e compreendida. Entretanto, para garantir que o administrador e outros recordem a finalidade de uma instrução, é necessário incluir anotações. A palavra-chave **remark** é usada para a documentação e facilita muito a compreensão da lista de acesso. Cada observação é limitada a 100 caracteres. A ACL, na Figura “Configuração e exibição de regras de uma ACL padrão”, embora bastante simples, é utilizada como um exemplo. Durante a revisão da ACL na configuração usando o comando **show running-config**, as observações também são exibidas.

Figura 8 – Configuração e exibição de regras de uma ACL padrão

Fonte: Elaborado pelo autor (2020)

Após a configuração de uma ACL IPv4 padrão, ela deverá ser vinculada a uma interface usando o comando **ip access-group** no modo configuração de interface. A regra definida na ACL somente estará ativa (ou seja, passará a funcionar somente) após a vinculação da ACL à interface. O comando para vincular uma ACL a uma interface é:

Router(config-if)# **ip access-group** { *access-list-number* | *access-list-* *name*} { **in** | **out**}

Para remover uma ACL de uma interface, insira o comando **no ip access-** **group** na interface e insira no comando global **no access-list** para remover a ACL inteira.

### 1.7 O uso de Máscara Curinga em Lista de Controle de Acesso (ACL) Padrão

As ACEs IPv4 incluem o uso de máscaras curinga. Uma máscara curinga é uma sequência de 32 dígitos binários usados pelo roteador para determinar que bits do endereço serão examinados para uma correspondência. Como ocorre com as máscaras de sub-rede, os números 1 e 0 na máscara curinga identificam como lidar com os bits correspondentes do endereço IPv4. Porém, em uma máscara curinga, esses bits são usados para fins diferentes e seguem regras diferentes. As máscaras de sub-rede usam os binários 1 e 0 para identificar a rede, sub- rede e a parte de host de um endereço IPv4. As máscaras curinga utilizam os binários 1 e 0 para filtrar endereços IPv4 individuais ou grupos de endereços IPv4 para permitir ou negar acesso a recursos. As máscaras curinga e as máscaras de sub-rede diferem na maneira de corresponder ao binário 1s e 0s. As máscaras curinga utilizam as seguintes regras para corresponder ao binário 1s e 0s:

- **Máscara curinga 0** – verifica o valor de bit correspondente no endereço.
- **Máscara curinga 1** – ignora o valor de bit correspondente no endereço.
A Figura “Funcionamento de máscara curinga em filtros de pacotes” apresenta como diferentes máscaras curingas filtram os endereços IPv4. No exemplo, lembre-

se de que o binário 0 significa um bit que deve coincidir, e o binário 1 significa um bit que pode ser ignorado.

Figura 9 – Funcionamento de máscara curinga em filtros de pacotes

Fonte: Elaborado pelo autor (2020)

As máscaras curinga são normalmente chamadas de máscaras inversas. A razão é que, diferentemente de uma máscara de sub-rede em que binário 1 é igual a uma correspondência e o binário 0 não é uma correspondência, em uma máscara curinga ocorre o contrário disso. A Tabela “Resultados da aplicação de uma máscara curinga” mostra os resultados de aplicar uma máscara curinga 0.0.255.255 a um endereço IPv4 de 32 bits. Lembre-se de que um 0 binário exibe um valor que será associado.

Figura 10 – Resultados da aplicação de uma máscara curinga

Fonte: Elaborado pelo autor (2020)

A Figura “Exemplos de máscara curinga em ACLs” fornece três exemplos de máscaras curinga.

Figura 11 – Exemplos de máscara curinga em ACLs

Fonte: Elaborado pelo autor (2020)

No primeiro exemplo apresentado, a máscara curinga estipula que cada bit do IPv4 192.168.1.1 deve coincidir exatamente. No segundo exemplo, a máscara curinga estipula que haverá total correspondência. Já no terceiro exemplo, a máscara curinga estipula que qualquer host na rede 192.168.1.0/24 será correspondente. A seguir, a Figura “Exemplos de máscara curinga em ACLs” apresenta as máscaras curinga para corresponder a intervalos

Figura 12 – Exemplos de máscara curinga em ACLs

Fonte: Elaborado pelo autor (2020)

Os exemplos da Figura “Exemplos de máscara curinga em ACLs: exemplo 1” e da Figura “Exemplos de máscara curinga em ACLs: exemplo 1” são mais complexos. No exemplo 1, os dois primeiros octetos e os quatro primeiros bits do terceiro octeto precisam coincidir exatamente. Os últimos quatro bits no terceiro octeto e o último octeto podem ser qualquer número válido. Isso resulta em uma máscara que procure o intervalo de redes 192.168.16.0 a 192.168.31.0. O exemplo 2 mostra uma máscara curinga que corresponde aos dois primeiros octetos e o último bit menos significativo no terceiro octeto. O último octeto e os sete primeiros bits no terceiro octeto podem ser qualquer número válido. O resultado é uma máscara que permite ou nega todos os hosts das sub-redes ímpares de rede principal

192.168.0.0. Calcular as máscaras curinga pode ser um desafio. Um método de atalho é subtrair a máscara de sub-rede de 255.255.255.255, como apresentado nos exemplos a seguir:
a) Cálculo da máscara curinga: Exemplo 1 No primeiro exemplo da Figura “Cálculo da Máscara Curinga: exemplo 1”,
considere que você quer permitir acesso a todos os usuários da rede 192.168.3.0.

Como a máscara de sub-rede é 255.255.255.0, você poderia subtrair de

255.255.255.255 a máscara de sub-rede 255.255.255.0. A solução produz a máscara curinga 0.0.0.255.
Figura 13 – Cálculo da Máscara Curinga: exemplo 1

Fonte: Elaborado pelo autor (2020)

b) Cálculo da máscara curinga: Exemplo 2 No segundo exemplo da Figura “Cálculo da Máscara Curinga: exemplo 2”,
considere que você quer permitir acesso à rede para 14 usuários na sub-rede

192.168.3.32/28. A máscara de sub-rede para a sub-rede de IPv4 é 255.255.255.240, portanto subtraia de 255.255.255.255 a máscara de sub-rede 255.255.255.240. A solução desta vez produz a máscara curinga 0.0.0.15.
Figura 14 – Cálculo da Máscara Curinga: exemplo 2

Fonte: Elaborado pelo autor (2020)

c) Cálculo da máscara curinga: Exemplo 3 No terceiro exemplo na Figura “Cálculo da Máscara Curinga: exemplo 3”,
considere que você desejasse corresponder apenas as redes 192.168.10.0 e

192.168.11.0. Novamente, você subtrai de 255.255.255.255 a máscara de sub-rede regular, que, nesse caso, seria 255.255.254.0. O resultado é 0.0.1.255.

Figura 15 – Cálculo da Máscara Curinga: exemplo 3

Fonte: Elaborado pelo autor (2020)
 Você pode obter o mesmo resultado com instruções como as duas mostradas abaixo: R1(config)# access-list 10 permit 192.168.10.0 0.0.1.255 R1(config)# access-list 10 permit 192.168.11.0 0.0.1.255 É muito mais eficiente configurar a máscara curinga da seguinte forma: R1(config)# access-list 10 permit 192.168.10.0 0.0.1.255 Considere um exemplo em que você precisa corresponder redes no intervalo entre 192.168.16.0/24 e 192.168.31.0/24. Essas redes seriam resumidas para
192.168.16.0/20. Nesse caso, 0.0.15.255 é a máscara curinga correta para configurar uma instrução eficiente da ACL, como mostrado abaixo: R1(config)# access-list 10 permit 192.168.16.0 0.0.15.255 Trabalhar com representações decimais de bits binários de máscara curinga pode ser entediante. Para simplificar a tarefa, as palavras-chaves **host** e **any** ajudam a identificar os usos mais comuns de máscara curinga. Essas palavras-chave eliminam as máscaras curinga durante a identificação de um host específico ou toda uma rede. Essas palavras-chave também facilitam a leitura de uma ACL, fornecendo dicas visuais quanto aos critérios de origem ou destino.

A palavra-chave **host** substitui a máscara 0.0.0.0. Essa máscara indica que todos os bits do endereço IPv4 precisam corresponder para filtrar apenas um endereço de host. A opção **any** substitui o endereço IPv4 e a máscara 255.255.255.255. Essa máscara instrui o sistema a ignorar todo o endereço IPv4 ou a aceitar qualquer endereço. A Figura “Palavras-chave em Máscara Curinga: exemplo para host” apresenta um exemplo do processo de máscara curinga com um endereço IPv4 exclusivo. No exemplo, em vez de inserir 192.168.10.10 0.0.0.0, você pode usar host 192.168.10.10.

Figura 16 – Palavras-chave em Máscara Curinga: exemplo para host

Fonte: Elaborado pelo autor (2020)

A Figura “Palavras-chave em Máscara Curinga: exemplo para any” apresenta um exemplo de processo de máscara curinga com um endereço IPv4 Match **Any**. No exemplo da figura anterior, em vez de inserir 0.0.0.0 255.255.255.255, você pode usar a palavra-chave **any** sozinha.

Figura 17 – Palavras-chave em Máscara Curinga: exemplo para any

Fonte: Elaborado pelo autor (2020)

A Figura “Procedimento de configuração de regras de uma ACL padrão” lista as etapas e a sintaxe para configurar e aplicar uma ACL padrão numerada em um roteador com o uso de Máscara curinga.

Figura 18 – Procedimento de configuração de regras de uma ACL padrão

Fonte: Elaborado pelo autor (2020)

### 1.8 Exemplos de Lista de Controle de Acesso (ACL) Padrão

Vamos analisar mais alguns exemplos do uso de ACLs em redes de comunicação. A figura a seguir mostra um exemplo de uma ACL projetada para permitir uma única rede.

Figura 19 – Procedimento de configuração de regras de uma ACL padrão para permitir uma rede

específica (rede 192.168.10.0 /24)

Fonte: Elaborado pelo autor (2020)

A ACL apresentada na figura permite que apenas o tráfego com origem na rede

**192.168.10.0** seja enviado para a interface **S0/0/0**. O tráfego proveniente de redes diferentes de **192.168.10.0** será bloqueado (Lembre-se que tudo que não está explicitamente liberado será bloqueado: deny implícito!). A primeira linha identifica a ACL como a lista de acesso 1. Ela permite o tráfego que corresponde aos parâmetros selecionados. Nesse caso, o IPv4 e a máscara curinga que identificam a rede de origem são **192.168.10.00.0.0.255**. Lembre-se de que existe uma instrução implícita **deny all** que equivale a adicionar a linha **access-** **list 1 deny 0.0.0.0 255.255.255.255** ou **access-list deny any** ao final da ACL. O comando de configuração da interface **ip access-group 1 out** vincula e conecta a ACL 1 à interface **serial 0/0/0** como um filtro de saída. Portanto, a ACL 1 só permite que os hosts da rede 192.168.10.0/24 saiam do roteador R1. Ela nega qualquer outra rede que inclua a rede 192.168.11.0

Vamos analisar agora um exemplo de uma ACL construída para bloqueio de pacotes provenientes de um host específico e permissão de pacotes provenientes de todos os equipamentos de uma sub-rede. Para isso, vamos analisar a figura a seguir.

Figura 20 – Procedimento de configuração de regras de uma ACL padrão para negar pacotes de um

host específico (192.168.10.10) e permitir pacotes de uma sub-rede específica

Fonte: Elaborado pelo autor (2020)

Essa figura mostra um exemplo de uma ACL, denominada access-list 1, com três regras. A primeira regra exclui a versão anterior da ACL 1. Em seguida, a segunda regra da ACL nega a entrada pela interface de pacotes com origem no host de PC1, com endereço IP 92.168.10.10. Todos os outros hosts na rede 192.168.10.0/24 são permitidos. A ACL foi aplicada na interface S0/0/0 em uma direção de saída do roteador. A Figura “Procedimento de configuração de regras de uma ACL padrão para negar pacotes de um host específico” mostra mais um exemplo de ACL. A primeira regra nessa ACL substitui o exemplo anterior. Em seguida, esse exemplo apresenta uma regra que nega pacotes com origem em um host específico, o host com endereço

IP 192.168.10.10, mas permite o tráfego de pacotes com origem em todos os demais tráfegos (regra ***permit any***).

Figura 21 – Procedimento de configuração de regras de uma ACL padrão para negar pacotes de um

host específico

Fonte: Elaborado pelo autor (2020)

Os dois primeiros comandos são os mesmos que os do exemplo anterior. O primeiro comando exclui a versão anterior da ACL 1 e a próxima instrução da ACL nega o host do PC1 localizado em 192.168.10.10. A terceira linha é diferente do exemplo anterior e permite a passagem de pacotes com origem em todos os outros hosts. Isso significa que pacotes de todos os outros hosts da rede 192.168.10.0/24 estão permitidos passar pela interface, com exceção do PC1, que foi negado na instrução anterior. Essa ACL é aplicada à interface Gi0/0 na direção de entrada do roteador. Como o filtro afeta apenas a rede local com endereço 192.168.10.0/24 na interface Gi0/0 do roteador, é mais eficiente aplicar a ACL na interface de entrada. A ACL pode ser aplicada na direção de saída da interface S0/0/0, mas, por outro lado, o roteador R1 teria que examinar os pacotes de todas as redes que incluem 192.168.11.0/24.

### 1.9 Exibindo o resultado da configuração de uma ACL

Como mostrado na Figura “Procedimento de exibição de regras de uma ACL em uma interface do roteador”, o comando show ip interface é usado para verificar a ACL na interface. A saída desse comando inclui o número ou o nome da lista de acesso e a direção em que a ACL foi aplicada. A saída mostra que o roteador R1 tem a lista de acesso 1 aplicada à sua interface de saída S0/0/0 e a lista de acesso NO_ACCESS aplicada à interface g0/0 também no sentido de saída.

Figura 22 – Procedimento de exibição de regras de uma ACL em uma interface do roteador

Fonte: Elaborado pelo autor (2020)

O exemplo na Figura “Procedimento de exibição de regras de uma ACL em uma interface do roteador” mostra o resultado da emissão do comando **show access-** **lists** no roteador R1. Para ver uma lista de acesso individual, use o comando **show** **access-lists,** seguido pelo número ou nome da lista de acesso.

Figura 23 – Procedimento de exibição de regras de uma ACL em uma interface do roteador

Fonte: Elaborado pelo autor (2020)

### Considerações finais

Com base no que estudamos neste capítulo, podemos observar que um problema de segurança em um equipamento pode colocar em risco a confidencialidade e a integridade dos dados nele armazenados, seja em ambiente empresarial, seja em uma rede residencial. Além disto, ao ser comprometido, o computador pode ser usado para a prática de atividades maliciosas, por exemplo, servir de repositório para dados fraudulentos, lançar ataques contra outros computadores (e assim esconder a real identidade e localização do atacante), propagar códigos maliciosos e disseminar spam.

O primeiro passo para se prevenir dos riscos relacionados ao uso da Internet é estar ciente de que a identificação dos equipamentos conectados não é "virtual". Tudo o que ocorre ou é realizado por um equipamento conectado à Internet é real: os dados são reais e as empresas e as pessoas com quem você interage são as mesmas que estão fora dela. Desta forma, os riscos aos quais você está exposto ao usá-la são os mesmos presentes no seu dia a dia, e os golpes que são aplicados por meio dela são similares àqueles que ocorrem na rua ou por telefone. É preciso, portanto, que você leve para a Internet os mesmos cuidados e as mesmas preocupações que você tem no seu dia a dia, como: visitar apenas lojas confiáveis, não deixar público os dados sensíveis, ficar atento quando "for ao banco" ou "fizer compras", não passar informações a estranhos ou não deixar a porta da sua casa aberta. Um equipamento que pode ajudar nas questões relacionadas à segurança de uma rede é o roteador, o equipamento responsável pela conexão de uma rede à Internet. Por padrão, um roteador não filtra o tráfego. O tráfego que entra no roteador é, a princípio, analisado somente com base nas informações na tabela de roteamento. Entretanto, é possível configurar filtragem de pacotes na maioria dos roteadores existentes. A filtragem de pacote controla o acesso a uma rede analisando os pacotes de entrada e saída e transmitindo-os ou eliminando-os com base em critérios, como: o endereço IP origem, o endereço IP destino e o protocolo transportado no pacote. Um

roteador de filtragem de pacote utiliza regras para determinar se permite ou nega o tráfego. A filtragem de pacotes é implementada por meio de Listas de Controle de Acesso (ACL), que é uma lista sequencial de instruções de permissão (permit) ou negação (deny) de pacotes.

Conhecer a forma de funcionamento de uma ACL em um roteador é um diferencial que permitirá a você melhorar a segurança da rede de sua casa ou da empresa onde trabalha, o que beneficiará a todos. Todo esse conhecimento será um grande diferencial quando você precisar elevar o nível de segurança no acesso aos sistemas que desenvolveu ou aos sistemas que ajudou a implantar.

### REFERÊNCIAS

CERT.br. Núcleo de Informação e Coordenação do Ponto BR. **Estatísticas Mantidas** **pelo CERT.br.** Disponível em: [https://www.cert.br/stats/](https://www.cert.br/stats/). Acesso em: 12 mar. 2024. CISCO**. Programa Cisco Netacademy**. Disponível em: [http://www.netacad.com](http://www.netacad.com). Acesso em: Acesso em: 12 mar. 2024. COMER, Douglas. **Redes de Computadores e Internet.** Editora Bookman. 6ª edição,

2016. FOROUZAN, Behrouz A.; MOSHARRAF, Firouz. **Redes de Computadores:** uma abordagem top-down.São Paulo, 1ª edição, editora AMGH, 2013. KUROSE, James F.; ROSS, Keith W. **Redes de Computadores e a Internet:** uma abordagem top-down. São Paulo, 7ª edição, Editora Pearson Universidades, 2016. NICBR. Núcleo de Informação e Coordenação do Ponto BR. **IPv6 Básico**. Disponível em: [http://ipv6.br](http://ipv6.br). Acesso em: Acesso em: 12 mar. 2024. TANENBAUM, Andrew S. **Redes de Computadores.** São Paulo, 5ª edição, Editora Pearson Universidades, 2011. STALLINGS, William. **Redes e sistemas de comunicação de dados.** editora GEN LTC, 2ª edição, 2017.

### GLOSSÁRIO

### Termo Explicação

Uma ACL é uma lista sequencial de instruções permit ou deny utilizada para a filtragem de pacotes em roteadores. A filtragem de pacote controla o acesso a uma rede analisando os pacotes de entrada e saída e transmitindo-os ou eliminando-os com base em **ACL** critérios, como: o endereço IP origem, o endereço IP destino e o protocolo transportado no pacote. Um roteador de filtragem de pacote utiliza regras para determinar se permite ou nega o tráfego. Um roteador também pode realizar a filtragem de pacotes na camada 4, a camada de transporte.

Qualquer dispositivo (por exemplo: microcomputador desktop, notebook, tablet, smartphone, *smart watch* e geladeira) conectado a uma rede, podendo oferecer informações, recursos, serviços e aplicações aos usuários ou outros **host** equipamentos (*hosts*) em uma rede de comunicação. Todo host na Internet precisa obrigatoriamente ter configurado a arquitetura TCP/IP e possuir um endereço único e exclusivo (o seu identificador) fornecido por meio dessa arquitetura: **o endereço IP.**

Um nome próprio utilizado para denominar uma **Internet** rede mundial de comunicação que interliga redes de comunicação no mundo inteiro. É formada pela conexão entre centenas de milhares de redes menores. A Internet tem suas políticas controladas

pelo IAB *(Internet Architecture Board*), um fórum patrocinado pela *Internet Society*, uma comunidade aberta formada por usuários, fabricantes, representantes governamentais e pesquisadores. Assim, dizemos que a gestão da Internet é descentralizada.

internet (com letra minúscula) e *internetworking* são termos usados para definir uma rede genérica formada pela interligação de redes utilizando o **internet e *internetworking*** protocolo TCP/IP, por exemplo, três redes isoladas que decidem trocar informações entre si utilizando a arquitetura TCP/IP.

Em redes de computadores, *Network Address* *Translation* (NAT), também conhecido como masquerading, é uma técnica que consiste em reescrever os endereços IP de origem de um pacote que passam por um roteador ou firewall de maneira **NAT** que um computador de uma rede interna (utilizando um endereço IP privado, que não é visível para a Internet) tenha acesso ao exterior ou Rede Mundial de Computadores, tendo seu endereço privado traduzido para um endereço Público.