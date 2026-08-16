Cloud Computing & Data Science aplicações na Nuvem

# CLOUD COMPUTING & DATA SCIENCE APLICAÇÕES NA

# NUVEM

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

## LISTA DE FIGURAS

Figura 1 – Exemplos de IaaS.................................................................................... 6

Figura 2 – Exemplos de PaaS................................................................................... 7

Figura 3 – Serviços de Cloud.................................................................................... 8

Figura 4 – Serviços de Cloud NIST........................................................................... 9

Figura 5 – Software as a Service.............................................................................. 10

Figura 6 – Gartner Evolução..................................................................................... 13

Figura 7 – Arquitetura AWS ...................................................................................... 14

Figura 8 – Infraestrutura AWS................................................................................... 15

Figura 9 – Criando conta em AWS............................................................................ 16

Figura 10 – Console de gerenciamento AWS........................................................... 17

Figura 11 – Security Groups ..................................................................................... 19

Figura 12 – Acesso EC2 ........................................................................................... 20

Figura 13 – Instância................................................................................................. 21

Figura 14 – Seleção de AMIs gratuitas..................................................................... 22

Figura 15 – Seleção da instância.............................................................................. 23

Figura 16 – Criando chave........................................................................................ 23

Figura 17 – Detalhes da chave................................................................................. 24

Figura 18 – Rede e IPs ............................................................................................. 25

Figura 19 – Armazenamento..................................................................................... 26

Figura 20 – Executar instância.................................................................................. 26

Figura 21 – Conectando a máquina virtual............................................................... 27

Figura 22 – Obter senha ........................................................................................... 27

Figura 23 – Descriptografar senha............................................................................ 28

Figura 24 – Execução do arquivo de conexão remota.............................................. 29

Figura 25 – Processo de autenticação...................................................................... 30

Figura 26 – Amazon Machine Image (AMI)............................................................... 31

Figura 27 – Smart Cities............................................................................................ 32

## SUMÁRIO

1 CLOUD COMPUTING & DATA SCIENCE APLICAÇÕES NA NUVEM................. 4

1.1 Introdução ........................................................................................................... 4
1.2 Definições e terminologias.................................................................................. 5
1.2.1 Classes de serviços ......................................................................................... 5
1.2.2 Tipos de Cloud................................................................................................. 8
1.3 Explorando o ambiente SaaS.............................................................................. 10
1.4 Visão do mercado ............................................................................................... 12
1.5 Construindo Cloud com AWS.............................................................................. 13
1.5.1 Configurando conta AWS................................................................................. 15
1.5.2 Security Groups................................................................................................ 17
1.5.3 Subindo instâncias AWS.................................................................................. 19
2 SMART CITIES CONECTADAS À AWS................................................................ 32

2.1 Transporte e mobilidade...................................................................................... 32
REFERÊNCIAS......................................................................................................... 35

## 1 CLOUD COMPUTING & DATA SCIENCE APLICAÇÕES NA NUVEM

## 1.1 Introdução

O conceito de Cloud Computing refere-se à utilização da memória e das capacidades de armazenamento e cálculo de computadores e servidores compartilhados e interligados por meio da Internet, seguindo o princípio da computação em grade. O armazenamento de dados é feito em serviços que poderão ser acessados de qualquer lugar do mundo, a qualquer hora, não havendo necessidade de instalação de um software ou de um Banco de Dados. O acesso ao Cloud se dá pela Internet (por isso, o conceito de nuvem). O uso desse modelo é mais viável do que a utilização de um servidor como unidade física principal. Num sistema operacional disponível na Internet (pode ser acessado por qualquer *browser*), você interliga o seu computador à sua máquina Cloud e, assim, obtém acesso a informações, arquivos e programas num lugar único, independentemente da plataforma, de forma rápida. O termo Cloud refere-se a uma rede ou à Internet, em outras palavras, podemos dizer que Cloud é algo que está presente em um local remoto. A nuvem pode fornecer serviços pela rede, ou seja, em redes públicas ou em redes privadas, – WAN, LAN ou VPN. Aplicativos, como e-mail, webconferência, Gerenciamento de Relacionamento com o Cliente (CRM), todos são executados na nuvem. Cloud Computing refere-se a manipular, configurar e acessar os aplicativos on-line. Oferece armazenamento de dados on-line, infraestrutura e aplicativos. Cloud Computing é uma combinação de recursos de computação, com base em software e hardware, fornecidos como um serviço de rede. Existem certos serviços e modelos trabalhando por trás deste cenário, tornando a computação em nuvem viável e acessível aos usuários finais; alguns modelos de trabalho para computação em nuvem são do tipo: **Público**, **Privado** e **Híbrido**, como modelos de implementação, ou seja, em que ela está localizada.

Os Modelos de Serviços são os de referência nos quais o Cloud Computing é baseado e podem ser categorizados em três modelos básicos de serviços, como:

- Infraestrutura como Serviço (IaaS).
- Plataforma como Serviço (PaaS).
- Software como Serviço (SaaS). Neste capítulo, vamos aprofundar nossos conhecimentos relativos à
construção prática desses ambientes e entender como podemos aproveitar melhor essa estrutura para construir ambientes rápidos e seguros. Além da hiperconectividade manifesta no incremento exponencial da conectividade entre máquinas e dispositivos. Mas estamos agora vivendo uma nova revolução na Internet, onde dispositivos inteligentes passam a coletar e processar informações em um nível nunca visto. Essa é a revolução do IoT. A Gartner estimou que em 2023 teríamos cerca de 43 bilhões de dispositivos inteligentes conectados à internet.

Vamos ser realistas: 43 bilhões de dispositivos é quase 7 vezes a população de todo o planeta. Se as redes sociais geraram tanto impacto no mercado, podemos apenas imaginar as imensas oportunidades geradas pelo novo mundo do IoT. Considerando apenas o Brasil, um estudo do International Data Corporation (IDC) para 2022 projeta esse mercado em cerca de US$ 1,6 bilhão, composto por soluções e serviços, o que representa um crescimento de 17,6% em relação ao ano anterior. Outro estudo, da McKinsey Global Institute, prevê que o impacto de IoT na economia, alcance até 11% do Produto Interno Bruto do planeta em 2025.

A hiperconectividade, as alavancas da mudança digital e o impacto da sociedade colaborativa são algumas das principais dimensões desta Revolução Digital.

## 1.2 Definições e terminologias

## 1.2.1 Classes de serviços

A infraestrutura de Cloud é constituída por um conjunto de hardwares e softwares que asseguram as características da computação em nuvem, sendo

definida por duas camadas: física e abstração de recursos. A camada física consiste em recursos de hardware necessários para suportar os serviços fornecidos na Cloud, que, tipicamente, incluem servidores, unidades físicas de armazenamento e componentes de infraestrutura de rede. A camada de abstração compõe software implementado sobre a camada física que manifesta as características essenciais de Cloud Computing. Os modelos de serviços disponibilizados nessa camada de abstração estão divididos nas seguintes classes:

- **Serviços de Infraestruturas:** disponibiliza capacidade de processamento, armazenamento de dados, redes de comunicações, entre outros, em que os consumidores podem implementar, instalar e executar qualquer tipo de aplicação de software, incluindo sistemas operativos. Este modelo de serviços é designado **IaaS (Infrastructure as a Service)**. **IaaS** é a entrega de infraestrutura de tecnologia como um serviço escalável sob
demanda. O IaaS fornece acesso a recursos fundamentais, como máquinas físicas, máquinas virtuais, armazenamento virtual etc.

- Geralmente, faturado com base no uso ambiente virtualizado.
- Geralmente, multitenant.
- Pode ser acoplado a serviços gerenciados para sistemas operacionais e suporte a aplicativos.
Figura 1 – Exemplos de IaaS

Fonte: Elaborado pelo autor (2023)

- **Serviços de Plataformas**: fornece frameworks aplicacionais e uma série de APIs que permitem a programação ou a composição de aplicações de software para serem disponibilizadas na nuvem. Este modelo de serviços é designado **PaaS (Platform as a Service).** A **PaaS** provê o ambiente de tempo de execução para aplicativos, ferramentas
de desenvolvimento e implantação etc.; supre todos os recursos necessários para suportar o ciclo de vida completo da criação e entrega de aplicativos e serviços da Web inteiramente a partir da Internet.

Normalmente, os aplicativos devem ser desenvolvidos com uma plataforma especificamente que possua:

- Arquitetura multicamada altamente escalável.
- Ambiente Multitenant.
Figura 2 – Exemplos de PaaS

Fonte: Elaborado pelo autor (2023)

- **Serviços de Software:** disponibiliza ao consumidor aplicações de software fornecidas pelo prestador de serviços que são executadas nas infraestruturas da Cloud. O acesso às aplicações pode ser feito por meio de vários tipos de dispositivos que disponham de web browser e acesso à rede (por exemplo: PCs, smartphones ou tablets). Este modelo de serviços é designado **SaaS (Software as a Service).**

Figura 3 – Serviços de Cloud

Fonte: scala it (2023)
 Assim, pode-se considerar a computação em nuvem como sendo um modelo
de distribuição de serviços que oferece recursos de computação por meio da rede, tipicamente a Internet, disponíveis a qualquer momento e em qualquer lugar, mediante subscrição. Basta os consumidores possuírem dispositivos computacionais com web browser e acesso à Internet, tais como PCs, smartphones e tablets.

## 1.2.2 Tipos de Cloud

Independentemente das classes de serviços disponibilizadas, uma solução de Cloud Computing pode ser implementada nos seguintes tipos de Cloud, classificadas como Cloud Pública, Cloud Privada e Cloud Híbrida. A solução depende, essencialmente, da forma como a Cloud é implementada.

- **Cloud Privada (Private Cloud)**: a infraestrutura de Cloud é aprovisionada para o uso exclusivo de uma única organização. A propriedade, a gestão e a operação das infraestruturas subjacentes são de responsabilidade da organização, de uma entidade externa ou de uma combinação de ambas e

podem ser implementadas no Data Center da organização (*on-premise*) ou do fornecedor de serviços (*off-premise*).

- **Cloud Pública (Public Cloud)**: a infraestrutura de Cloud é aprovisionada para o uso do público em geral. A propriedade, a gestão e a operação podem ser feitas por uma empresa específica, para fins de negócio; por uma universidade, para fins acadêmicos; por uma organização governamental; ou uma combinação de ambos. É implementada nas instalações do respectivo fornecedor de serviços de Cloud.
- **Cloud Híbrida (Hybrid Cloud):** é uma composição de duas ou mais infraestruturas de Cloud distintas, tornando-se uma única entidade, mas ligadas entre si por meio de tecnologias normalizadas ou proprietárias que permitem a portabilidade de dados e aplicações. Essencialmente, é a combinação de Clouds Públicas com Clouds Privadas. A Figura “Serviços de Cloud NIST” resume o modelo visual da definição de Cloud Computing do NIST.
Figura 4 – Serviços de Cloud NIST

Fonte: Modelo visual de Cloud Computing do NIST (2018)

## 1.3 Explorando o ambiente SaaS

O SaaS pode ser visto como um modelo de negócio para as indústrias de software, em que o software é disponibilizado como um serviço, implementado em plataformas web de forma nativa e acedido através da utilização de tecnologias e protocolos de Internet. Do ponto de vista dos clientes, o SaaS é um software que não é instalado localmente na infraestrutura do cliente (*on-premise*), mas, sim, utilizado através da web e pago pelo tempo de uso dos serviços. Um aspecto importante nas arquiteturas SaaS é o envolvimento de uma infraestrutura compartilhada entre diversos clientes, o que caracteriza um de seus grandes desafios de construção. Quando se pensa em SaaS, implicitamente associa- se o conceito de multi-inquilino (*multitenant*). Esse conceito refere-se à partilha de várias instâncias do mesmo software por diversos utilizadores de forma simultânea. O termo *tenant* é utilizado para designar o inquilino ou o cliente que acede ao software pela web. O objetivo desta abordagem é disponibilizar os mesmos recursos de software para um número muito maior de clientes. O software é totalmente executado na nuvem e o utilizador não precisa instalá-lo ou atualizá-lo. A Figura “Software as a Service” apresenta um esboço do conceito do modelo SaaS.

Figura 5 – Software as a Service

Fonte: Adaptado por FIAP (2021)

O modelo SaaS permite o desenvolvimento de novas oportunidades de negócio para a indústria de software, principalmente porque os custos de entrada são totalmente diluídos pelas Clouds com o estabelecimento de modelos de pagamento dos serviços de acordo com a utilização (*pay-per-use*). Não existe qualquer custo inicial e a capacidade de computação é escalonável, de acordo com as necessidades dos utilizadores. Qualquer fornecedor de software com uma base instalada de elevada dimensão não poderá ignorar essa realidade e terá que preparar convenientemente o seu posicionamento nesse novo mercado. Essa preparação passa, necessariamente, pela adaptação da sua oferta e consequente reestruturação de todas as áreas de suporte. No modelo SaaS, o cliente não compra o software como no modelo tradicional. Portanto, não exige um grande investimento inicial na aquisição de tecnologia, software e hardware e não se vê obrigado a aguardar um longo período de tempo para amortizar o investimento efetuado. Em vez disso, o cliente adquire as licenças para utilização de software como um serviço através da rede, tipicamente, a Internet. As arquiteturas das soluções SaaS permitem atender vários utilizadores em simultâneo e possibilitam um aumento ou diminuição do número de utilizadores de acordo com as necessidades dos clientes desse tipo de serviço. Esse tipo de arquitetura é orientado aos serviços e suportado em arquiteturas SOA, permitindo às organizações disponibilizarem soluções de software, como serviços através da Internet, e adotarem modelos de cobrança de acordo com o uso efetivo dos serviços em um determinado período.

Os utilizadores das soluções SaaS acedem às respectivas funcionalidades via interface web, em qualquer parte do mundo, por meio de um computador, tablet ou smartphone que disponha de acesso à Internet. As soluções de software SaaS podem ser alojadas em plataformas web ou instaladas nos centros de dados das empresas fornecedoras de serviços SaaS, ligadas à Internet. Evitam, dessa forma, a necessidade de instalação, atualização e manutenção do software nas máquinas dos utilizadores.

## 1.4 Visão do mercado

O mercado do Cloud Computing encontra-se em crescimento e já conta com os principais fornecedores, como a Amazon, com a **AWS (Amazon Web Services),** em que se destaca a EC2 (Amazon Elastic Compute Cloud); a Microsoft, com o **Microsoft Azure**; a Google, com **Google APPs;** a Salesforce, com Force.com para o desenvolvimento de aplicações de negócio na sua tecnologia proprietária. A Amazon oferece serviços SaaS na forma de Amazon Web Services (AWS), focando em oferecer recursos de computação aos utilizadores através da web. A AWS fornece várias aplicações de suporte ao negócio na sua infraestrutura de serviços desenvolvida de acordo com o paradigma de Cloud Computing. O objetivo dos serviços da Amazon é oferecer na nuvem uma plataforma de infraestrutura altamente confiável, escalável e de baixo custo. A AWS, em particular os serviços Amazon Elastic Cloud Computing Services, conhecidos por Amazon EC2, são uma verdadeira solução *on-demand* que disponibiliza um conjunto de recursos computacionais e soluções de infraestruturas web de acordo com as necessidades dos consumidores. O Microsoft Azure é um conjunto cada vez maior de serviços de nuvem para ajudar as organizações a enfrentar seus desafios de negócios. Oferece a liberdade de criar, gerenciar e implantar aplicativos em uma enorme rede global, usando suas ferramentas e estruturas favoritas. O Google fornece serviços SaaS num conjunto de aplicações que designa de Google Apps. Essas aplicações abrangem diversas áreas funcionais, desde correio eletrônico (Gmail), agendas pessoais (Google Calendar), ferramentas de chat (Google Chat) e mesmo aplicações de processamento de texto (Google Docs) ou folhas de cálculo (Google Spreadsheets). Dada a sua natureza, essas aplicações estão disponíveis, em qualquer parte e a qualquer momento, para utilizadores que possuam máquinas computacionais com web browser e conexão com a Internet. Na Figura “Gartner Evolução”, podemos ver as evoluções, com destaque para as três principais empresas no “mundo Cloud”.

Figura 6 – Gartner Evolução

Fonte: Adaptado por FIAP (2021)

## 1.5 Construindo Cloud com AWS

A Amazon Web Services (AWS) consiste em produtos e serviços em nuvem seguros que oferecem poder computacional, armazenamento de banco de dados, entrega de conteúdo e outras funcionalidades para ajudar as empresas a escalar e crescer. Veja como milhões de clientes estão utilizando os produtos e as soluções da nuvem AWS para criar aplicativos sofisticados, com mais flexibilidade, escalabilidade e confiabilidade. A Amazon Web Services (AWS) fornece vários serviços, como:

- **Amazon Elastic Compute Cloud (EC2):** Máquinas virtuais para execução de software personalizado.
- **Amazon Simple Storage Service (S3):** Armazenamento simples com acesso a serviço Web.
- **Amazon DynamoDB:** Banco de dados NoSQL distribuído em vários serviços mapeados na AWS.
- **Amazon Elastic MapReduce:** Computação MapReduce Escalável.

- **Amazon SimpleDB:** Banco de dados NoSQL simples.
Figura 7 – Arquitetura AWS

Fonte: Elaborado pelo autor (2021)
 Na Figura “Infraestrutura AWS”, conseguimos observar um pouco de toda a
infraestrutura da AWS – composta por: computação, redes, análises, ferramentas para desenvolvimento, ferramentas para desenvolvedores, serviços de segurança, banco de dados etc.

Figura 8 – Infraestrutura AWS

Fonte: Elaborado pelo autor (2021)

## 1.5.1 Configurando conta AWS

Registre-se para uma conta em: <**aws.amazon.com**>. Você precisa escolher um nome de **usuário** e **uma senha**. Eles serão apenas para a interface de gerenciamento. Seus programas/serviços usarão outras credenciais (chaves RSA, chaves de acesso etc.) para interagir com a AWS.

Figura 9 – Criando conta em AWS

Fonte: Elaborado pelo autor (2021)

O console de gerenciamento da AWS é usado para controlar muitos serviços da AWS. Por exemplo, iniciar/parar instâncias do EC2, criar buckets do S3 etc.

Dentro da AWS, temos um serviço chamado EC2, que é um IaaS (Infraestrutura como Serviço), em que você pode alugar vários tipos de máquinas virtuais por hora. Em suas VMs, você pode executar seus próprios programas (Linux, Windows). Exemplos: servidor Web, mecanismo de pesquisa, renderizador de filme.

Figura 10 – Console de gerenciamento AWS

Fonte: Elaborado pelo autor (2021)

Quando iniciamos uma instância, qual software será instalado nela? O software é retirado de uma **Amazon Machine Image (AMI)**, selecionado quando se inicia uma instância. Essencialmente, um sistema de arquivos que contém o sistema operacional, os aplicativos e, potencialmente, outros dados e como obtenho uma AMI?

A Amazon fornece vários servidores genéricos, por exemplo, Amazon Linux, Fedora Core e Windows Server. Você pode montar sua própria máquina virtual e até mesmo rodar seu próprio kernel personalizado (com algumas restrições).

## 1.5.2 Security Groups

Um **Security Group** atua como um firewall virtual que controla o tráfego para uma ou mais instâncias. Ao executar uma instância, você pode associar um ou mais

Security Groups a ela. Você adiciona regras a cada Security Group, o que permite tráfego de entrada ou de saída das instâncias associadas. Você pode modificar as regras para um Security Group a qualquer momento. As novas regras são aplicadas automaticamente a todas as instâncias ligadas ao Security Group. Quando decidimos se devemos permitir que o tráfego atinja uma instância, avaliamos todas as regras de todos os Security Groups vinculados à instância. Se houver requisitos que não sejam atendidos pelos Security Groups, você pode manter seu próprio firewall em qualquer uma das instâncias, além de usar Security Groups. Se você precisar permitir tráfego para uma instância do Windows, consulte grupos de segurança do Amazon EC2 para instâncias Windows no Guia do Usuário do Amazon EC2 para instâncias do Windows.

Ao executar uma instância em uma VPC, você precisa especificar um Security Group criado para a VPC. Depois de executar uma instância, você pode alterar seus Security Groups. Os Security Groups estão associados a interfaces de rede. A alteração dos Security Groups de uma instância modifica os Security Groups vinculados à interface de rede primária (eth0). Para obter mais informações, consulte Como alterar os grupos de segurança de uma instância, no Guia do Usuário da Amazon VPC. Você também pode alterar os Security Groups ligados a qualquer outra interface de rede.

Figura 11 – Security Groups

Fonte: Elaborado pelo autor (2021)

## 1.5.3 Subindo instâncias AWS

Atualmente, a AWS dispõe de um nível de serviços que permite obter, gratuitamente, experiência prática com a plataforma, os produtos e os serviços da AWS. Esse nível gratuito possui alguns limitadores para testes e fica disponível pelo prazo de 12 meses. Depois de acessar o site da AWS e realizar o cadastro de sua conta, vamos criar duas instâncias e mostrar as possíveis configurações para o EC2. Faça login a partir da página <[https://aws.amazon.com/](https://aws.amazon.com/)>.

A partir do Console de gerenciamento da AWS, selecione, como mostrado na figura a seguir, a opção serviços da AWS e, em seguida, a opção EC2.

Figura 12 – Acesso EC2

Fonte: Elaborado pelo autor (2021)

Em seguida, no painel à esquerda, selecione a opção “Executar instância” para iniciar o processo de definição do tipo de AMI/VM que será utilizada. Como ilustrado na Figura “Instância”, primeiro, selecione a opção Instâncias e, em seguida, clique no botão Executar instância quando estiver disponível.

Figura 13 – Instância

Fonte: Elaborado pelo autor (2023)

Na **Etapa 1:** definimos o nome da máquina virtual e selecionamos o tipos de AMIs (Amazon Machine Image) que serão utilizadas para subir nossas instâncias. Segundo a AWS, se sua conta de usuário é nova, o nível de uso gratuito, utilizando uma máquina t2.micro (ou t3.micro nas regiões em que o t2.micro está indisponível) permite iniciar e executar microinstâncias por 750 horas sem custos. A filtragem por nível gratuito apenas permite encontrar AMIs que suportam o nível de uso gratuito, se usado com uma microinstância. Observe que você ainda pode ser cobrado pelo uso de alguns produtos da AWS, a menos que suas opções de infraestrutura e serviço permaneçam dentro do nível de uso gratuito.

Figura 14 – Seleção de AMIs gratuitas

Fonte: Elaborado pelo autor (2023)

Em seguida, vamos escolher as opções de Sistema Operacional para subir nossa instância no EC2 da AWS.

Selecione a opção “Microsoft Windows Server 2022 Base”, como mostrado na figura. Na **Etapa 2:** Escolha um tipo de instância. O Amazon EC2 fornece uma ampla seleção de tipos de instâncias otimizados para atender a diferentes usos. Para você entender um pouco melhor, as instâncias são servidores virtuais que podem executar aplicativos. Segundo a AWS, eles têm combinações variadas de CPU, memória, armazenamento e capacidade de rede e oferecem a flexibilidade de escolher a combinação apropriada de recursos para seus aplicativos.

Note, como ilustrado na figura a seguir, que a opção t2.micro está “Qualificado para o nível gratuito”, assim o torna elegível e disponível de forma gratuita e será a instância utilizada.

Figura 15 – Seleção da instância

Fonte: Elaborado pelo autor (2023)

**Etapa 3:** Configurar “Par de chaves” – Configure o tipo de login na VM, caso seja seu primeiro acesso, crie um novo par de chaves como na figura abaixo

Figura 16 – Criando chave

Fonte: Elaborado pelo autor (2023)

Nomeie a chave, selecione o tipo “RSA” e formato “.pem”, apos isso basta clicar em “Criar par de chave”, então um arquivo .pem sera disponibilizado para download no seu navegador. Guarde este arquivo, ele será utilizado posteriormente para logar na sua VM.

Figura 17 – Detalhes da chave

Fonte: Elaborado pelo autor (2023)

**Etapa 4:** Configurações de Rede – Nas configurações de IP, iremos deixar o default 0.0.0.0/0, com isso é possível conectar qualquer computador a nossa VM, para uma segurança mais elaborada, podemos conectar apenas nosso IP ou então setar um range de IPs validos. Como esta VM é a título de testes, deixaremos o default.

Figura 18 – Rede e IPs

Fonte: Elaborado pelo autor (2023)

**Etapa 5:** Configurações de Armazenamento – Nesta etapa selecionaremos o tipo de armazenamento da nossa VM, neste caso utilizaremos a configuração “qualificada para nível gratuito” que é 30 GB de armazenamento de uso geral (SSD) ou armazenamento magnético do EBS.

Figura 19 – Armazenamento

Fonte: Elaborado pelo autor (2023)

Por fim, agora na **Etapa 6:** Revisar o lançamento da instância – Você pode revisar os detalhes de lançamento da instância. Se julgar necessário, volte em cada uma das etapas para editar as alterações para cada sessão. Clique no botão “Executar instância”, como exibido na figura a seguir para concluir o processo de inicialização.

Figura 20 – Executar instância

Fonte: Elaborado pelo autor (2023)

Com isso sua máquina estará criada com sucesso. Já sabemos que nosso usuário é o “Administrator”, mas ainda precisamos utilizar o acesso remoto para conectá-la. Para que isso seja possível, iremos utilizar a chave “. pem” que foi feita download na etapa anterior. Na tela de “Instâncias” selecione a máquina que criamos e clique em “Conectar”.

Figura 21 – Conectando a máquina virtual

Fonte: Elaborado pelo autor (2023)

Clique na aba “Cliente RDP” e em seguida, “Obter Senha”.

Figura 22 – Obter senha

Fonte: Elaborado pelo autor (2023)

Agora faça o upload do arquivo “.pem” que geramos na etapa anterior e clique em “Descriptografar senha” com isso sua senha estará disponível para acessar a VM de forma remota.

Figura 23 – Descriptografar senha

Fonte: Elaborado pelo autor (2023)

Após clicar no botão, você voltará a visualizar a sua instância. Utilize a Conexão de Área de Trabalho Remota para acessar a VM. Utilize o IP público disponível na tela de “Instância” para se conectar.

Figura 24 – Execução do arquivo de conexão remota

Fonte: Elaborado pelo autor (2023)

Em seguida, insira a senha do usuário administrador, aquela gerada e mostrada na Figura “Credenciais de acesso”, e confirme a conexão.

Figura 25 – Processo de autenticação

Fonte: Elaborado pelo autor (2023)

Após realizar estas etapas, você, finalmente, estará pronto para acessar diretamente sua máquina por meio dos serviços de EC2 da AWS.

Figura 26 – Amazon Machine Image (AMI)

Fonte: Elaborado pelo autor (2023)

## 2 SMART CITIES CONECTADAS À AWS

## 2.1 Transporte e mobilidade

A tecnologia em nuvem será a infraestrutura básica das cidades mais sustentáveis do futuro, mas você pode começar a transformação da sua cidade hoje mesmo. A AWS e o seu ecossistema de parceiros podem ajudar você a implementar soluções de Cidades Inteligentes para oferecer suporte às suas metas de Eficiência Energética, Qualidade do Ar, Transporte Inteligente, Segurança Pública, Saúde Pública e outros programas focados na melhoria da qualidade de vida dos cidadãos.

O que torna uma Cidade Inteligente? Seus dados e sua visão! Ao aproveitar as várias fontes de dados existentes e integrar conjuntos de dados adicionais, você pode criar programas e serviços modernos que tornam uma Cidade Inteligente. Por meio de sensores, conectividade e análises, a AWS pode ajudar a iniciar a transformação.

Figura 27 – Smart Cities

Fonte: Elaborado pelo autor (2021)

A AWS dispõe de um amplo conjunto de produtos em nuvem globais, como computação, armazenamento, bancos de dados, análises, redes, dispositivos móveis, ferramentas de desenvolvedor, ferramentas de gerenciamento, IoT, segurança e aplicativos corporativos. É possível usar esses serviços para criar rapidamente

soluções ágeis, seguras e econômicas. Existe também a opção de implantar soluções fornecidas pelos parceiros AWS. Quando falamos de transporte e mobilidade atualmente, as soluções que são baseadas na AWS auxiliam as cidades a implementar sistemas de transporte inteligentes que usam os dados, os aplicativos e a tecnologia para ajudar a movimentar pessoas e mercadorias de forma mais rápida, econômica e eficiente. Veja a seguir alguns casos de uso comuns.

- **Semáforos Inteligentes** O **Miovision TrafficLink** monitora e gerencia semáforos remotamente para
priorizar recursos e resolver problemas antes que eles aumentem. Uma arquitetura aberta permite a integração fácil e segura ao hardware e software dos gabinetes de tráfego atuais, sem necessidade de atualizações. Com as câmeras do SmartView, o TrafficLink oferece detecção e informações práticas usando a AI (Inteligência Artificial) de tráfego mais avançada do mundo, que define a base da cidade conectada. Fornece ainda suporte à tecnologia de veículo para cruzamento (V2I), enquanto possibilita a priorização de trânsito atual.

- **Cruzamentos Inteligentes** O **GRIDSMART** é um produto de controle de cruzamentos que “vê” o centro do
cruzamento. O sistema GRIDSMART é composto por uma câmera em formato de sino e conectado a um processo (GS2) no gabinete de tráfego. Esse sistema controla o cruzamento, fornece transmissões de vídeo para reconhecimento de situações e coleta e registra dados sobre tudo o que acontece no cruzamento, como contagens, velocidade, classificação de veículos, entre outros.

- **Iluminação pública inteligente** O **Philips CityTouch** é um sistema de gerenciamento para iluminação pública.
Ele dispõe de aplicativos da Web simples para o gerenciamento de fluxos de trabalho de análise, planejamento e manutenção. O CityTouch permite que as cidades monitorem o consumo de energia da iluminação pública e identifiquem as unidades de iluminação que precisam de reparo. Aprimorem ainda a tomada de decisões e o uso de recursos, monitorando, gerenciando e medindo seu sistema de gerenciamento de iluminação com o CityTouch.

- **Aplicativo de transporte público** O aplicativo móvel da **Moovit** transforma os passageiros de ônibus e trens em
sensores em tempo real para os governos municipais. Ele é integrado aos sistemas de back-end das cidades a fim de melhorar o serviço e a experiência do passageiro, e baseado na nuvem da AWS no mundo todo.

Mais à frente, vamos aprender um pouco sobre quais são os benefícios que a Cloud pode nos oferecer para trabalhar com outras verticais de negócio, tais como Segurança Pública, Saúde Pública, Meio Ambiente e Qualidade de Vida.

## REFERÊNCIAS

AMAZON WEB SERVICES. **Cidades inteligentes, conectadas e sustentáveis com** **AWS.** Disponível em: [https://aws.amazon.com/pt/smart-cities/](https://aws.amazon.com/pt/smart-cities/). Acesso em: 14 ago.

2025. AMAZON WEB SERVICES. **Grupos de segurança do Amazon EC2 para instâncias** **do Linux.** Disponível em: [https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/using-network-](https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/using-network-) security.html. Acesso em: 14 ago. 2025. AMAZON WEB SERVICES. **Infraestrutura global da AWS.** Disponível em: [https://aws.amazon.com/pt/about-aws/global-infrastructure/](https://aws.amazon.com/pt/about-aws/global-infrastructure/). Acesso em: 14 ago.
2025. CIELEN, D.; MEYSMAN, A. D. B.; ALI, M. **Introducing Data Science**. Shelter Island: Manning, 2016. ENTERPRISE CONTROL SYSTEMS. **Modular & Containerized Data Centers.** [s.d]. Disponível em: [https://www.datacenterexperts.com/products/modular-self-contained-](https://www.datacenterexperts.com/products/modular-self-contained-) data-centers.html. Acesso em: 14 ago. 2025. MICROSOFT. **Microsoft Azure.** Disponível em: <[https://azure.microsoft.com/pt-br/](https://azure.microsoft.com/pt-br/)>. Acesso em: 14 ago. 2025. NUBLING, G. **Cloud Computing aplicada ao Cenário Corporativo**. 2011. Disponível em: [http://www.fatecsp.br/dti/tcc/tcc0038.pdf](http://www.fatecsp.br/dti/tcc/tcc0038.pdf). Acesso em: 14 ago. 2025. RUPARELIA, N. B. **Cloud Computing**. Cambridge: The MIT Press, 2016. VAQUERO, L. M.; RODERO-MERINO, L.; CACERES, J.; LINDNER, M. A break in the Clouds: towards a Cloud definition. **SIGCOMM Comput. Commun.**, v. 39, n. 1, p. 50- 5, 2009. VELTE, A. T.; VELTE, T. J.; ELSENPETER, R. **Cloud Computing – A Practical** **Approach.** Nova York: McGraw-Hill Education, 2009. ZHANG, Q.; CHENG, L.; BOUTABA, R. Cloud Computing: state-of-the-art and research challenges. **Journal of Internet Services and Applications**, v, 1, n. 1, p. 07-18, 2010.