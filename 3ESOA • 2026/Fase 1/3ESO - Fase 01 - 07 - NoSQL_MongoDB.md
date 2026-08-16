### NoSQL e MongoDB

## PENSANDO APLICAÇÃO MOBILE

# NOSQL E MONGODB

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Modelo simples de um JSON................................................................... 7

Figura 2 – Contraste Chave-valor e Documentos..................................................... 8

Figura 3 – Arquitetura MongoDB............................................................................... 10

Figura 4 – Ops Manager ........................................................................................... 11

Figura 5 – Gerenciamento de memória..................................................................... 12

Figura 6 – MongoDB replica set................................................................................ 15

Figura 7 – Replica Set regras.................................................................................... 16

Figura 8 – Grupo de instâncias Mongodb................................................................. 16

Figura 9 – Indexação Mongodb................................................................................. 17

Figura 10 – Modelo de dados.................................................................................... 18

Figura 11 – Modelagem relacional............................................................................ 19

Figura 12 – MongoDB............................................................................................... 20

Figura 13 – MongoDB............................................................................................... 21

Figura 14 – Inicializando o cluster no MongoDB Atlas.............................................. 24

Figura 15 – Criar usuário no MongoDB Atlas............................................................ 25

Figura 16 – Endereço de IP 0.0.0.0/0 configurado no MongoDB Atlas..................... 26

Figura 17 – Opções de conexão com o banco.......................................................... 26

Figura 18 – Instalando o MongoDB Compass pelo Home Brew............................... 27

Figura 19 – MongoDB Compass com string de conexão local host.......................... 28

Figura 20 – Verificando detalhes de conexão para o Compass na interface do Atlas

.................................................................................................................................. 28

Figura 21 – Se conectando ao Atlas pelo MongoDB compass................................. 29

Figura 22 – Utilizando o Mongosh através do MongoDB Compass.......................... 30

Figura 23 – Extensão oficial do MongoDB para o VS Code..................................... 31

### LISTA DE COMANDOS DE PROMPT DO SISTEMA OPERACIONAL

Comando de prompt 1 – Instalação do MongoDB pelo Chocalatey no Windows..... 22
Comando de prompt 2 – Instalação do Xcode command-line tools.......................... 22
Comando de prompt 3 – Instalação do MongoDB Community pelo home brew...... 23
Comando de prompt 4 – Iniciar e parar o serviço do MongoDB............................... 23

### SUMÁRIO

1 NOSQL E MONGODB ........................................................................................... 5

1.1 Características e funcionalidades....................................................................... 5
1.2 Chave-valor e formato BSON.............................................................................. 6
1.3 Vantagens e considerações................................................................................ 8
1.4 Visão geral da arquitetura................................................................................... 10
1.4.1 Como funciona?............................................................................................... 13
1.4.2 Replicação e alta disponibilidade..................................................................... 14
1.4.3 Redundância e disponibilidade de dados......................................................... 14
1.4.4 Replicação no MongoDB.................................................................................. 15
1.4.5 Sharding........................................................................................................... 17
1.5 Modelo de dados................................................................................................. 18
1.6 Setup local 21
1.6.1 MongoDB no Windows..................................................................................... 22
1.6.2 MongoDB no Mac............................................................................................. 22
1.7 MongoDB Atlas ................................................................................................... 23
1.7.1 Configurando uma instância do MongoDB Atlas.............................................. 24
2 AMBIENTE DE DESENVOLVIMENTO.................................................................. 27

2.1 MongoDB Compass............................................................................................ 27
2.2 Mongosh.............................................................................................................. 29
2.3 VS Code.............................................................................................................. 30
2.4 DataGrip.............................................................................................................. 31
2.5 NoSQLBooster.................................................................................................... 32
REFERÊNCIAS......................................................................................................... 33

### 1 NOSQL E MONGODB

O nome MongoDB deriva da palavra inglesa humongous, termo que pode ser traduzido como “gigantesco”. É um banco orientado a documentos e não possui conceito de tabelas, esquemas, transações, joins e chaves estrangeiras (MONGODB,

2018). Desenvolvido em C++, o MongoDB tem como filosofia facilitar o desenvolvimento de aplicações. É desprovido de esquema (schema free ou schemaless) e seus dados são armazenados no formato BSON (Binary JSON). Um único servidor MongoDB pode armazenar vários bancos sem perder performance graças a sua arquitetura de escala horizontal. Será que para utilizarmos essa ferramenta com características tão diferentes dos tradicionais bancos relacionais teremos uma maior complexidade na hora de instalarmos e configurarmos nosso ambiente?
### 1.1 Características e funcionalidades

O MongoDB é um produto de servidor de banco de dados de software livre que é usado para armazenamento orientado a documentos. O MongoDB melhorou o desempenho porque torna o armazenamento de dados mais rápido e fácil usando esquemas de bancos de dados dinâmicos semelhantes ao JSON, em vez de sistemas de bancos de dados relacionais tradicionais de tabelas e SQL. Por esse motivo, o MongoDB é categorizado como servidor de banco de dados NoSQL. O esquema do banco de dados dinâmico usado no MongoDB é chamado de BSON. Basicamente, nesse tipo de banco (document-based ou document-oriented), temos coleções de documentos, nas quais cada documento é autossuficiente, ele contém todos os dados que possa precisar, em vez do conceito de não repetição + chaves estrangeiras do modelo relacional. A ideia é que você não tenha de fazer JOINs, pois eles prejudicam muito a performance em suas queries (são um mal necessário no modelo relacional,

infelizmente). Você modela a sua base de forma que a cada query vai uma vez ao banco e com apenas uma chave primária pega tudo o que precisa. O escalonamento horizontal com Sharding é muito bem implementado no MongoDB. Sharding é utilizado quando temos muitos dados e estamos no limite do disco, e dessa forma, dividimos esses dados entre várias máquinas e temos mais rendimento e maior capacidade de armazenamento em disco. Portanto, quanto mais Shards, maior será o armazenamento e o desempenho. O MongoDB disponibiliza essa opção. Para mais detalhes sobre Sharding, podemos consultar a documentação oficial na página oficial do MongoDB. Banco de dados relacionais muito utilizados como o MySQL não suportam esse tipo de solução por padrão, para isso teríamos que manipular os dados em uma camada acima da base de dados, sendo muito mais trabalhoso.

### 1.2 Chave-valor e formato BSON

Dados desestruturados são um problema para a imensa maioria dos bancos de dados relacionais, mas não tanto para o MongoDB. Quando o seu schema é variável, é livre, usar MongoDB vem muito bem a calhar. Os documentos BSON (JSON binário) do Mongo são schemaless e aceitam quase qualquer coisa que você quiser armazenar, sendo um mecanismo de persistência perfeito para uso com tecnologias que trabalham com JSON nativamente, como JavaScript (e, consequentemente, Node.js). BSON Document: cenários altamente recomendados e utilizados atualmente são os catálogos de produtos de e-commerces. Telas de detalhes de produto em ecommerces são extremamente complicadas devido à diversidade de informações aliada a milhares de variações de características entre os produtos, que acabam resultando em dezenas de tabelas se aplicado sobre o modelo relacional. Em MongoDB, essa problemática é tratada de uma maneira muito mais simples, que será explicada mais adiante.

Figura 1 – Modelo simples de um JSON

Fonte: MongoDB (2020)

Além do formato de documentos utilizado pelo MongoDB ser perfeitamente intercambiável com o JSON serializado do JS, MongoDB opera basicamente de maneira assíncrona em suas operações, assim como o próprio Node.js, o que nos permite ter uma persistência extremamente veloz, aliado a uma plataforma de programação igualmente rápida. Os bancos de dados orientados a documentos são uma das principais categorias de bancos de dados NoSQL. Os bancos de dados de gráficos são semelhantes, mas adicionam outra camada, o relacionamento, o que lhes permite vincular documentos para uma passagem rápida. Os bancos de dados orientados a documentos são inerentes aos bancos de dados chave-valor. A diferença reside na forma como os dados são processados; em um banco de dados chave-valor, os dados são considerados inerentemente para o banco de dados, enquanto um sistema orientado a documentos depende da estrutura interna no documento para extrair metadados que o mecanismo de banco de dados usa para otimização adicional.

Figura 2 – Contraste Chave-valor e Documentos

Fonte: Elaborado pelo autor (2019)

Os bancos de dados de documentos armazenam todas as informações para um determinado objeto em uma única instância. Isso faz com que o mapeamento de objetos no banco de dados seja uma tarefa simples, eliminando o mapeamento objeto- relacional, tornando-os atraentes para aplicativos web, que estão sujeitos a mudanças contínuas, sendo a velocidade uma questão importante.

### 1.3 Vantagens e considerações

São várias as vantagens de usar o MongoDB em servidores de banco de dados contemporâneos.

- **Simplicidade:** o MongoDB, sendo um sistema de gerenciamento de banco de dados não sql, é muito mais simples, e as complexidades que vêm com bancos de dados relacionais são removidas no MongoDB. Como JSON, o armazenamento orientado a documentos simplifica os sistemas de banco de dados.

- **Replicação e Confiabilidade de Dados:** o MongoDB permite que os usuários repliquem dados em vários servidores espelhados, o que garante a confiabilidade dos dados. No caso de um servidor travar, seu espelho ainda estará disponível e o processamento do banco de dados permanecerá inalterado.
- **Consultas NoSQL:** o MongoDB possui um mecanismo de consulta não sql que resulta em funcionalidades de armazenamento e recuperação de dados extremamente rápidas. As consultas orientadas a documentos com base em JSON são extremamente rápidas em comparação com as consultas sql tradicionais.
- **Migrações Gratuitas de Esquema:** no MongoDB, o esquema é definido pelo código. Portanto, no caso de migrações de banco de dados, não ocorre nenhum problema de compatibilidade de esquema.
- **Escalabilidade Horizontal Eficiente**: como o MongoDB é um banco de dados não relacional, ele é mais adequado para os cenários em que a escalabilidade horizontal é importante.
- **Código aberto:** o MongoDB é um servidor de banco de dados que é de código aberto e personalizável de acordo com os requisitos da organização. O MongoDB é altamente recomendado em cenários em que o processamento
rápido e a simplicidade são a chave. Devido ao seu mecanismo de consulta baseado no NoSQL, ele é robusto, escalável e altamente eficiente. Uma desvantagem é quando queremos alterar todos os registros relacionados a uma unidade semântica, nesse caso é preciso tratar um a um. Uma pergunta a ser respondida ainda é sobre a dúvida que todos os usuários têm em relação ao suporte do MongoDB que as grandes empresas e projetos de alto valor necessitam. Até que ponto o MongoDB oferece esse suporte necessário? Outro ponto é em relação à disponibilidade do serviço. Essas e outras perguntas serão respondidas ao longo do tempo, o fato é que muitas empresas de grande porte têm utilizado em projetos de complexidade média, uma escolha natural devido ao pequeno

tempo que essa nova tecnologia está no mercado e os resultados têm sido muito satisfatórios. Este é um vacilo muito comum por aqueles que se apaixonam pelo paradigma documental: armazenar objetos ultra complexos. Tenha em mente algumas limitações do MongoDB:

- Seu documento pode ter no máximo 16 Mb de tamanho.
- O nível máximo de profundidade de um documento é 100. Convenhamos: escrever um documento dessa magnitude não é uma boa ideia
em lugar algum, mas já ouvi alguns casos nos quais isso ocorreu. Sendo assim tenha isso em mente.

### 1.4 Visão geral da arquitetura

A arquitetura do MongoDB Enterprise Server possui várias camadas e componentes.

Figura 3 – Arquitetura MongoDB

Fonte: MongoDB (2020)

As camadas centrais e mais importantes são Ops Manager, Compass e Connector for BI. O MongoDB Ops Manager é um módulo para realizar o gerenciamento do banco de dados com funcionalidades como monitoração e alertas, otimização de consultas, automação, configuração e backup e recovery.

Figura 4 – Ops Manager

Fonte: MongoDB (2020)

MongoDB Compass é uma interface gráfica *client* para acessar o banco de dados permitindo a visualização do schema de dados, a exploração dos dados armazenados e consultas ad-hoc. MongoDB Connector for BI tem diversos dispositivos para conexão com as mais diferentes ferramentas de visualização analíticas do mercado, como Tableau, Microstrateg e Looker. A camada do Enterprise Server tem recursos como engine para gravação em memória, auditoria, autenticação e criptografia. Os administradores podem usar o log de auditoria nativo do MongoDB para registrar todas as atividades e alterações realizadas no banco de dados. A autenticação para simplificar o controle de acesso ao banco de dados, incluindo LDAP, Windows Active Directory, Kerberos, certificados x.509 e AWS IAM.

A criptografia dos dados está presente no MongoDB enquanto os dados estiverem circulando pela rede, no uso do banco de dados e nos dados armazenados, seja no disco ou em backups. Uma camada à esquerda destaca suporte 24x7 composta por plataforma para certificações, patches emergenciais, trocas de experiências entre clientes e treinamentos. Uma camada à direita para licenciamento comercial com aspectos relacionados a indenizações, limitação de responsabilidades e garantias. O MongoDB é altamente escalável e não possui um ponto único de falha. É composto por um nó árbitro (heartbeat), um nó primário (primary ou master) e muitos nós secudários (secondary ou slaves), ou seja, replicação master-slave. Os nós secundários são cópias do nó primário e usados para leituras ou backups. O MongoDB usa arquivos mapeados de memória para gerenciamento de arquivos, portanto, nesse componente, ele depende muito do lado do sistema operacional. Mas vamos ver isso com base no sistema operacional Linux. O MongoDB mapeia arquivos na memória usando a chamada padrão mmap da glibc.

Figura 5 – Gerenciamento de memória

Fonte: MongoDB (2020)

### 1.4.1 Como funciona?

No início, o MongoDB mapeia todos os seus arquivos de armazenamento de dados na memória. RAM não é usado de todo, esse processo só reserva o espaço de endereço. Isso é refletido como uso de memória virtual pelo processo mongod. Eles podem ser encontrados no topo (VIRT) ou no monitor MongoDB (Memory Virt). Basicamente, eles refletem o tamanho dos dados + índices. O uso de memória Res / RSS não reflete nada de relevante. Então, de certo modo, todos os dados e índices estão na memória, divididos por pequenas páginas de memória. O MongoDB possui ponteiros para cada página, mas eles ainda não estão na RAM. Quando uma consulta real é feita, o MongoDB localiza a página que contém os dados necessários e lê esses dados a partir da memória em geral, e não importa se os dados estão na RAM ou não. Como não pode saber disso, apenas envia o pedido para o endereço na memória. O resto vai até o sistema operacional. Inicializa essas páginas na RAM no primeiro uso. Essas páginas inicializadas são conhecidas como páginas de cache, seu tamanho total pode ser visto com o comando 'free' (coluna 'cache'). O problema é que o sistema operacional expira depois de algum tempo. Essa expiração é inevitável, não importa o quanto de RAM esteja disponível. É um processo de todo o sistema operacional baseado em recência de uso. Existe um processo kswapd que é executado periodicamente e verifica se a página foi acessada desde a execução anterior. Se tiver, não faz nada. Se não, divide a idade por dois. Quando a idade chega a zero, essa página se torna candidata a despejo (Bem, isso nunca se torna zero ou provavelmente perto disso, eu não sei exatamente a matemática envolvida). Esse mecanismo, arquivo mmap'ing, é usado para todos os arquivos no sistema. Os arquivos de log também são mapeados, portanto, quanto mais logs, mais RAM é usada pelas páginas de cache. Há alguma dependência no uso de RAM: quanto maior o uso de RAM "ativa" (consulte vmstat -s), mais frequentemente o kswapd é executado e mais rápido é o processo de envelhecimento.

O MongoDB informa o tamanho real dos dados na RAM e a idade máxima desses dados. Assim, podemos ver que, no caso do gerenciamento de memória, mongodb depende muito do lado do sistema operacional e isso poderia causar alguns efeitos negativos, como expiração do cache e eliminação de dados da RAM, apenas porque o sistema operacional acha que os dados já devem ter expirado.

### 1.4.2 Replicação e alta disponibilidade

Um conjunto de réplicas no MongoDB é um grupo de processos mongod que mantém o mesmo conjunto de dados. Os conjuntos de réplicas fornecem redundância e alta disponibilidade e são a base para todas as implantações de produção. Essa seção apresenta a replicação no MongoDB, bem como os componentes e a arquitetura dos conjuntos de réplicas. Também fornece tutoriais para tarefas comuns relacionadas a conjuntos de réplicas.

### 1.4.3 Redundância e disponibilidade de dados

A replicação fornece redundância e aumenta a disponibilidade dos dados. Com várias cópias de dados em diferentes servidores de banco de dados, a replicação fornece um nível de tolerância a falhas contra a perda de um único servidor de banco de dados. Em alguns casos, a replicação pode fornecer maior capacidade de leitura, pois os clientes podem enviar operações de leitura para servidores diferentes. Manter cópias de dados em diferentes data centers pode aumentar a localização e disponibilidade dos dados para aplicativos distribuídos. Você também pode manter cópias adicionais para fins dedicados, como recuperação de desastres, relatórios ou backup.

### 1.4.4 Replicação no MongoDB

O Replica Sets é um grupo de processos do mongod que mantém o mesmo conjunto de dados. Os conjuntos de réplicas fornecem redundância e alta disponibilidade. Quando o nó primário falha, o árbitro escolherá qual nó secundário será o novo primário. Quando o nó primário anterior retornar, o novo nó primário promove seu recovery.

Figura 6 – MongoDB replica set

Fonte: MongoDB (2020)

Replica set define regras (rules) para escrita e para controlar onde os dados são escritos e lidos. Regras podem ser alteradas sem modificar a aplicação.

Figura 7 – Replica Set regras

Fonte: MongoDB (2020)

Um conjunto de réplicas é um grupo de instâncias mongod que mantém o mesmo conjunto de dados. Um conjunto de réplicas contém vários nós de suporte de dados e, opcionalmente, um nó de árbitro. Dos nós portadores de dados, um e apenas um membro é considerado o nó primário, enquanto os outros nós são considerados secundários.

Figura 8 – Grupo de instâncias Mongodb

Fonte: MongoDB (2020)

O nó primário recebe todas as operações de gravação. Um conjunto de réplicas pode ter apenas um primário capaz de confirmar gravações com preocupação de gravação {w: "majoritária"}; embora, em algumas circunstâncias, outra instância

mongod possa temporariamente acreditar que também é primária. [1] O primário registra todas as alterações em seus conjuntos de dados em seu log de operação, ou seja, oplog. Para obter mais informações sobre a operação do nó primário, consulte Replica Set Primary.

### 1.4.5 Sharding

O MongoDB tem uma funcionalidade de autosharding que aumenta a escrita, permitindo scale-out. O MongoDB executa automaticamente sharding e quando os nós contêm uma quantidade diferente de dados, o MongoDB redistribui automaticamente os dados, para que a carga seja igualmente distribuída pelos nós. O mongod funciona como um roteador de consultas, uma interface entre a aplicação e o sharded cluster. O config servers possui parâmetros de configuração para o cluster e os metadados e não é um replica set. Replica Sets são para alta disponibilidade e leitura performática, não para escrita performática. Cada Partição/Sharding tem sua própria replica.

Figura 9 – Indexação Mongodb

Fonte: MongoDB (2020)

MongoDB suporta a indexação de campos da mesma maneira que um banco de dados relacional; no entanto, não há junções entre coleções. Cada coleção pode ter até 64 índices. Ao criar uma coleção, um índice exclusivo é criado automaticamente para **_id**.

Documentos do MongoDB são armazenados em uma forma binária de JSON chamada formato BSON. O BSON suporta Boolean, float, string, número inteiro, data e tipos binários. Devido à estrutura do documento, o MongoDB é um banco de dados schema less sendo assim fácil adicionar novos campos num documento ou alterar a estrutura existente de um modelo.

### 1.5 Modelo de dados

Em termos gerais, o MongoDB segue uma mesma estrutura quando se trata de macro-objetos, porém, para que haja performance, outros objetos são referência de sua arquitetura:

Figura 10 – Modelo de dados

Fonte: MongoDB (2020)

Dentro da modelagem relacional, o ponto-chave são a não redundância e os relacionamentos, já no MongoDB isso seria um empecilho. Não há **JOINs**:

Figura 11 – Modelagem relacional

Fonte: MongoDB (2020)

O MongoDB não pode substituir bancos de dados relacionais, mas deve ser visto como uma alternativa a ele. O MongoDB pode ser instalado no Windows, Linux e MAC, portanto, é um banco de dados de plataforma cruzada. Ele não suporta junções, mas pode representar estruturas de dados hierárquicas avançadas. E o melhor recurso é o mais fácil: é facilmente escalável e pode proporcionar alto desempenho.

Figura 12 – MongoDB

Fonte: MongoDB (2020)

O banco de dados MongoDB consiste em um conjunto de bancos de dados no qual cada banco de dados contém várias coleções. O MongoDB é sem esquema, o que significa que cada coleção pode conter diferentes tipos de objetos. Todo objeto também é chamado de documento, que é representado como uma estrutura JSON (JavaScript Object Notation): uma lista de pares de valores-chave. O valor pode ser de três tipos: um valor primitivo, uma matriz de documentos ou novamente uma lista de pares de valores-chave.

Figura 13 – MongoDB

Fonte: MongoDB (2020)

### 1.6 Setup local

Para estudarmos o MongoDB, teremos algumas alternativas de como utilizá-lo, sendo a mais comum a instalação local do banco. Um banco de escala horizontal tende a ser complexo para configurar manualmente, pois existe a necessidade de construir um cluster (conjunto de computadores conectados) com diferentes máquinas (físicas ou virtuais) para que o processamento e armazenamento paralelo de dados possa ser distribuído entre os nós (cada computador de um cluster). Essa abordagem é muito útil para ambientes escaláveis e produtivos, mas para nosso ambiente de desenvolvimento, não precisaremos desse tipo de configuração, pois podemos instalar a versão Standalone (nó único) na nossa máquina, possibilitando uma configuração simples e que não limitará os nossos estudos. A diferença principal será a falta de replicabilidade e a alta disponibilidade, mas como nosso ambiente é local e para fins acadêmicos, isso não será um problema.

A instalação local requer uma série de etapas que foram documentadas pelo próprio time do MongoDB e disponibilizados em português. Para consultar, acesse o endereço: [https://www.mongodb.com/pt-br/docs/manual/administration/install-](https://www.mongodb.com/pt-br/docs/manual/administration/install-) community/

### 1.6.1 MongoDB no Windows

Para aqueles que preferem uma instalação utilizando gerenciadores de pacotes, o Windows conta com o Chocolatey. Para instalar a ferramenta e conhecer mais sobre suas possibilidades, visite: [https://chocolatey.org/install](https://chocolatey.org/install)

Para instalar o MongoDB através do Chocolatey, abra o PowerShell como administrador e rode o seguinte comando:

$ choco install mongodb Comando de prompt 1 – Instalação do MongoDB pelo Chocalatey no Windows

Fonte: Elaborado pelo autor (2024)

### 1.6.2 MongoDB no Mac

Para aqueles mais familiarizados com o sistema operacional da Apple, a forma mais simples de gerir versões de software, instalar e desinstalar aplicações, é utilizando um gerenciador de pacotes. No Mac, esse gerenciador se chama Home Brew e pode ser instalado seguindo os passos presentes na documentação oficial da ferramenta.

Um pré-requisito para instalação do MongoDB, assim como diversos outros bancos e linguagens de programação, é o Xcode command-line tools, da Apple. Para instalá-lo basta rodar o seguinte comando no terminal:

$ xcode-select --install Comando de prompt 2 – Instalação do Xcode command-line tools

Fonte: Elaborado pelo autor (2024)

Com o Xcode Command-line Tools e o Home Brew instalados, vamos rodar os seguintes comandos no terminal para a instalação do MongoDB:

$ brew tap mongodb/brew $ brew update $ brew install mongodb-community@7.0 Comando de prompt 3 – Instalação do MongoDB Community pelo home brew

Fonte: Elaborado pelo autor (2024)

Após estas etapas o servidor do MongoDB e o Mongosh (ferramenta de linha de comando) estarão instalados e prontos para serem executados. Assim como outros bancos de dados, o servidor do MongoDB precisa ser inicializado como um serviço, sendo assim precisaremos executar comandos de start (para iniciar o serviço) e stop (para encerrarmos o serviço) através dos comandos:

$ brew services start mongodb-community@7.0 $ brew services stop mongodb-community@7.0 Comando de prompt 4 – Iniciar e parar o serviço do MongoDB

Fonte: Elaborado pelo autor (2024)

### 1.7 MongoDB Atlas

Apesar do mais natural para a maior parte dos estudantes ser utilizar uma instalação local, alguns softwares não precisam estar instalados para que possamos estudá-los. O MongoDB é um banco Open Source que é mantido ativamente pela empresa Atlas, cujo produto é uma versão em nuvem deste poderoso banco de dados. O MongoDB Atlas é o serviço autogerenciado que abstrai para os usuários a complexidade de configuração do banco, seja para uma versão Standalone ou em um gigantesco cluster para ambientes produtivos. Esse serviço é pago, mas para nossa sorte, a Atlas oferece uma versão gratuita onde podemos utilizar uma instancia de MongoDB diretamente na nuvem, usufruindo da flexibilidade de um serviço online, a simplicidade de não precisar instalar o software localmente, e a robustez de um

produto atualizado constantemente pelos maiores contribuidores do projeto open source do MongoDB.

### 1.7.1 Configurando uma instância do MongoDB Atlas

Para darmos início, precisamos criar uma conta gratuita no Atlas. Basta acessar o endereço [https://www.mongodb.com/cloud/atlas/register](https://www.mongodb.com/cloud/atlas/register) e se registrar com um endereço de e-mail da FIAP ou pessoal. Escolha o tier M0, que é o gratuito, em qualquer uma das provedoras de nuvem e aguarde o cluster ser inicializado.

Figura 14 – Inicializando o cluster no MongoDB Atlas

Fonte: Elaborado pelo autor (2024)

Na própria interface do Atlas, poderemos utilizar os recursos já disponíveis, carregar dados, consultar, criar visualizações, e assim por diante. Mas o que realmente nos interessa aqui é viabilizar a conexão deste banco através de outras ferramentas, e para isso precisamos criar um novo usuário de banco de dados para o nosso cluster (que será utilizado fora do ambiente Atlas) e abrir os endereços de IP para qualquer lugar! Assim não teremos problemas em acessar o serviço de diferentes dispositivos.

Para criar um novo usuário, vamos em Database Access > Add new database user. Adicione um usuário e senha e selecione a role desse novo usuário como Atlas Admin. Depois clique no botão Add User para concluir.

Figura 15 – Criar usuário no MongoDB Atlas

Fonte: Elaborado pelo autor (2024)

Por fim, vá para a aba Network Access e adicione a regra de IP para o endereço

0.0.0.0/0, que significa toda a internet. Essa não é uma prática segura do ponto de vista profissional, outras técnicas de segurança são aplicadas em ambientes profissionais, mas para o nosso ambiente de estudos isso facilitará para não ficarmos bloqueados por questões de configuração de rede no futuro.

Figura 16 – Endereço de IP 0.0.0.0/0 configurado no MongoDB Atlas

Fonte: Elaborado pelo autor (2024)
 Pronto, agora já podemos começar a acessar nosso banco através da ferramenta de nossa escolha. Para verificarmos as possibilidade e strings de conexão, vamos em Database > Connect. Aqui o Atlas vai fornecer para nós algumas formas de se conectar ao nosso novo cluster, sendo que o MongoDB Atlas é a mais comum por ser a ferramenta mantida pelo próprio MongoDB.
Figura 17 – Opções de conexão com o banco

Fonte: Elaborado pelo autor (2024)

### 2 AMBIENTE DE DESENVOLVIMENTO

### 2.1 MongoDB Compass

Como dito anteriormente, o MongoDB Compass é a ferramenta mais utilizada para acessar bancos MongoDB seja no ambiente Atlas ou não. Para instalar o compass, podemos acessar o site oficial e baixar o executável para a plataforma que estiver utilizando. Também temos a opção de instalar através dos gerenciadores de pacote Chocolatey e Home Brew, de preferência para estas instalações sempre que possível pois são mais fáceis de gerenciar versões e desinstalar softwares sem deixar traços na máquina. Exemplo de instalação do compass no Mac:

Figura 18 – Instalando o MongoDB Compass pelo Home Brew

Fonte: Elaborado pelo autor (2024)

Se você estiver utilizando o MongoDB instalado localmente, a sua string de conexão será, provavelmente, o local host: *mongodb://localhost:27017.*

Figura 19 – MongoDB Compass com stringde conexão local host

Fonte: Elaborado pelo autor (2024)

Para se conectar em um cluster Atlas, na lista de opções que vimos no tópico anterior, clique em Compass e veja a string de conexão que precisará ser editada com suas credenciais de usuário.

Figura 20 – Verificando detalhes de conexão para o Compass na interface do Atlas

Fonte: Elaborado pelo autor (2024)

Edite a string de conexão adicionando o usuário e senha criados anteriormente, teremos algo parecido com este exemplo: *mongodb+srv://**lbrandi**: **senha123**@cluster0.b0ysxkl.mongodb.net/* Cole a string de conexão no Compass e clique em connect, como no exemplo abaixo:

Figura 21 – Se conectando ao Atlas pelo MongoDB compass

Fonte: Elaborado pelo autor (2024)

Pronto! Agora estamos conectados e prontos para utilizar a ferramenta.

### 2.2 Mongosh

O Mongosh é a CLI do MongoDB. Essa é a forma mais básica de acessarmos o banco, e normalmente é como configuramos servidores e desenvolvemos automações para ambientes produtivos, pois não temos nenhuma assistência visual, apenas a linha de comando. Podemos instalar o Mongosh diretamente no terminal, mas ao instalar o MongoDB compass, o Mongosh vem instalando automaticamente e podemos utilizar

os recursos de linha de comando diretamente por lá, o que evitaria uma instalação adicional e traz mais comodidade para os estudos.

Figura 22 – Utilizando o Mongosh através do MongoDB Compass

Fonte: Elaborado pelo autor (2024)

### 2.3 VS Code

Uma outra alternativa que agrada a muitos desenvolvedores que buscam centralizar seu ambiente de trabalho em poucos softwares, é a instalação da extensão do MongoDB no VS Code.

Figura 23 – Extensão oficial do MongoDB para o VS Code

Fonte: Elaborado pelo autor (2024)

As strings de conexão são as mesmas utilizadas anteriormente, sendo que o principal diferencial da extensão é que o mongosh não vem instalado, então para utilizar dos recursos de linha de comando precisamos fazer a instalação manual da ferramenta para uma experiência mais completa.

### 2.4 DataGrip

Agora entramos nas opções de cliente de banco de dados. Assim como já utilizamos o Oracle SQL Developer para acessar nossos bancos de dados Oracle, podemos acessar o Mongo através de uma interface mais parecida com o que já

estamos acostumados, com a vantagem de que algumas dessas ferramentas oferecem suporte a SQL tradicional em algumas consultas! O DataGrip é a ferramenta paga mais completa em relação a conexões com bancos de dados, e com um e-mail de estudante é possível utilizar a ferramenta por 1 ano gratuitamente, podendo ser renovada enquanto estiver com um e-mail estudantil ativo. Sendo assim, é uma ótima oportunidade para utilizar essa ferramenta não só com MongoDB mas com qualquer outro banco de dados durante seus estudos. Para realizar a instalação é possível utilizar os gerenciados de pacote Chocolatey e Home Brew ou através do site oficial da JetBrains.

### 2.5 NoSQLBooster

O NoSQLBooster é a alternativa gratuita ao DataGrip pois oferece um serviço muito interessante especificamente para MongoDB, podendo converter SQL puro em consultas ao MongoDB. A limitação dessa ferramenta é que ela não seria utilizada para outros bancos apesar de ter uma maior integração e algumas funcionalidades que não estão presentes nativamente no DataGrip. Para instalar e testar essa alternativa, podemos, como sempre, utilizar os gerenciadores de pacotes, ou baixar pelo site oficial da ferramenta a versão correta para nossa plataforma.

### REFERÊNCIAS

HOWS, D; MEMBREY, P.; PLUGGE, E. **Introdução ao MongoDB.** São Paulo: Novatec, 2015. MONGODB, Corporate. **The MongoDB 7.0 Manual**. 2024. Disponível em: <[https://www.mongodb.com/docs/manual/](https://www.mongodb.com/docs/manual/)>. Acesso em: 17 jun. 2025.