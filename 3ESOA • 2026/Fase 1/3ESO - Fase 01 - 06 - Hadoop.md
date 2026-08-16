Hadoop

## PENSANDO APLICAÇÃO MOBILE

# HADOOP

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

Hadoop

### LISTA DE FIGURAS

Figura 1 – O que acontece na internet em um minuto?............................................ 7

Figura 2 – Arquitetura Hadoop.................................................................................. 11

Figura 3 – Aplicação acessando NameNode............................................................ 13

Figura 4 – Conteúdo parcial do arquivo core-site.xml............................................... 14

Figura 5 – NameNode acessando dados no DataNode............................................ 15

Figura 6 – Resultado do comando hadoop version................................................... 17

Figura 7 – Erro ao copiar arquivo.............................................................................. 21

Figura 8 – Execução MapReduce no MongoDB....................................................... 30

Figura 9 – Conteúdo no diretório para passar pelo processo de MapReduce.......... 32

Figura 10 – Log de execução do Map Reduce no Hadoop....................................... 33

Figura 11 – Resultado do processo de MapReduce da aplicação WordCount......... 33

Figura 12 – Resultado de busca de dados usando o HIVE...................................... 43

Figura 13 – Resultado de busca de dados usando o HIVE com agrupamento........ 44

Figura 14 – Status do *cluster* Hadoop e resumo (parcial)......................................... 45

Figura 15 – Informação dos *Datanodes*.................................................................... 46

Figura 16 – Informação do *Startup Progress*............................................................ 46

Figura 17 – Informação do menu Utilities.................................................................. 47

Figura 18 – Informação da opção *Browse Directory* no nível de diretório................ 47

Figura 19 – Informação da opção *Browse Directory* no nível de arquivo.................. 48

Figura 20 – Informação dos processos executados no Hadoop............................... 48

Figura 21 – Opções de filtros dos processos no Hadoop......................................... 49

Hadoop

### LISTA DE QUADROS

Quadro 1 – Bytes e grãos de arroz........................................................................... 8
Quadro 2 – Parâmetros do comando ls................................................................... 20

Hadoop

### LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Sequência de comandos de sistema para exibir o conteúdo do
arquivo core-site.xml.......................................................................................... 14
Código-fonte 2 – Sequência de comandos de sistema para exibir o conteúdo do
arquivo hdfs-site.xml.......................................................................................... 16
Código-fonte 3 – Exemplo de uso do comando hadoop.......................................... 17
Código-fonte 4 – Exemplo de uso do comando hdfs............................................... 17
Código-fonte 5 – Sintaxe geral do comando help................................................... 18
Código-fonte 6 – Exemplo de uso do comando help............................................... 18
Código-fonte 7 – Obtendo listagem completa do arquivo de ajuda.......................... 18
Código-fonte 8 – Exemplo de uso do comando ls................................................... 19
Código-fonte 9 – Exemplo de uso do comando ls com o parâmetro –R................. 20
Código-fonte 10 – Exemplo de uso do comando copyFromLocal......................... 21
Código-fonte 11 – Exemplo de uso do comando mkdir.......................................... 21
Código-fonte 12 – Exemplo de uso do comando copyToLocal ............................. 22
Código-fonte 13 – Exemplo de uso do comando cp ................................................ 22
Código-fonte 14 – Exemplo de uso do comando mv................................................. 23
Código-fonte 15 – Exemplo de uso do comando cat .............................................. 23
Código-fonte 16 – Exemplo de uso do comando mkdir......................................... 24
Código-fonte 17 – Exemplo de uso do comando rm................................................. 24
Código-fonte 18 – Exemplo de uso do comando rm com o parâmetro –r............... 25
Código-fonte 19 – Exemplo função MAP definida pelo usuário................................ 27
Código-fonte 20 – Exemplo função REDUCE definida pelo usuário......................... 27
Código-fonte 21 – Criação da coleção BICHOS no MongoDB................................. 28
Código-fonte 22 – Criação função MAP para a coleção BICHOS no MongoDB...... 28
Código-fonte 23 – Criação função REDUCE para a coleção BICHOS no MongoDB 29 Código-fonte 24 – Função reduce para a coleção BICHO no MongoDB simplificada
.................................................................................................................................. 29
Código-fonte 25 – Execução do MAPREDUCE para a coleção BICHOS no MongoDB
.................................................................................................................................. 29
Código-fonte 26 – Exemplo função MAPREDUCE em JAVA................................... 32
Código-fonte 27 – Comandos para gerar o arquivo JAR para execução no HADOOP
.................................................................................................................................. 32
Código-fonte 28 – Comandos para executar o MapReduce utilizando o programa
WordCount dentro da plataforma do HADOOP........................................................ 32
Código-fonte 29 – Iniciando a CLI do HIVE.............................................................. 34
Código-fonte 30 – Listando o arquivo de ajuda da CLI do HIVE............................... 35
Código-fonte 31 – Exemplo de criação de banco de dados no HIVE....................... 35
Código-fonte 32 – Exemplo de teste de existência do banco antes da criação no
HIVE.......................................................................................................................... 35
Código-fonte 33 – Lista todos os bancos presentes no HIVE................................... 36
Código-fonte 34 – Criação de um banco HIVE com JDBC....................................... 36
Código-fonte 35 – Remoção de um banco HIVE...................................................... 37
Código-fonte 36 – Remoção de um banco HIVE com a opção CASCADE.............. 37
Código-fonte 37 – Remoção de um banco HIVE com DROP SCHEMA................... 37
Código-fonte 38 – Remoção de um banco HIVE com JDBC.................................... 38
Código-fonte 39 – Criação de uma tabela HIVE....................................................... 40

Hadoop

Código-fonte 40 – Exibindo as tabelas do banco de dados...................................... 40
Código-fonte 41 – Criação de uma tabela HIVE com ROW FORMAT..................... 40
Código-fonte 42 – Criação de uma tabela HIVE com ROW FORMAT e STORED AS
.................................................................................................................................. 41
Código-fonte 43 – Exemplo de INSERT em tabela HIVE........................................ 42
Código-fonte 44 – Exemplo de LOAD em tabela HIVE............................................ 42
Código-fonte 45 – Operação de consulta a tabela HIVE com filtro pelo ano........... 43
Código-fonte 46 – Operação de consulta a tabela HIVE agrupado pelo ano.......... 43

Hadoop

### SUMÁRIO

1 HADOOP................................................................................................................ 7

1.1 O que é Hadoop?................................................................................................ 9
1.2 Arquitetura Hadoop............................................................................................. 10
1.3 HDFS................................................................................................................... 12
1.3.1 NameNode....................................................................................................... 13
1.3.2 DataNode......................................................................................................... 14
1.3.3 Chunks ou Blocos............................................................................................ 16
1.4 Operações Básicas do HDFS ............................................................................. 16
1.4.1 Invocando o help.............................................................................................. 18
1.4.2 Listando arquivos............................................................................................. 19
1.4.5 Copiando arquivos do sistema de arquivos local para o HDFS....................... 20
1.4.6 Copiando arquivos do HDFS para o sistema de arquivos local....................... 21
1.5 Copiando arquivos do HDFS para o HDFS......................................................... 22
1.6 Movendo arquivos do HDFS para o HDFS......................................................... 23
1.6.1 Exibindo o conteúdo de um arquivo do HDFS................................................. 23
1.6.2 Criando diretórios em um sistema de arquivos HDFS..................................... 24
1.6.3 Removendo diretórios ou arquivos em um sistema de arquivos HDFS........... 24
2 MAPREDUCE ........................................................................................................ 26

2.1 MAP..................................................................................................................... 26
2.2 REDUCE............................................................................................................. 27
2.3 Exemplo de MAPREDUCE EM MONGODB....................................................... 28
2.4 Exemplo de MAPREDUCE EM JAVA................................................................. 30
2.5 HIVE.................................................................................................................... 33
2.5.1 CLI, ou Command Line Interface, do Hive....................................................... 34
2.6 Create DATABASE ............................................................................................. 35
2.7 Drop DATABASE ................................................................................................ 36
2.8 Tipos de Dados................................................................................................... 38
2.8.1 Create TABLE.................................................................................................. 39
2.9 Load DATA.......................................................................................................... 41
2.10 SELECT ............................................................................................................ 42 3 FERRAMENTAS DE MONITORAÇÃO
.................................................................................................................................. **E**
**RRO! INDICADOR NÃO DEFINIDO.**
CONCLUSÃO............................................................................................................ 50
REFERÊNCIAS......................................................................................................... 51

Hadoop

### 1 HADOOP

A cada momento, estamos gerando um grande volume de informações em diversos formatos: dados bancários, fotos, e-mail, raios-x. A figura “O que acontece na internet em um minuto?” exemplifica o volume do tráfego de dados na internet em apenas um minuto.

Figura 1 – O que acontece na internet em um minuto?

Fonte: EDiscoveryToday (2023)

Para que possamos entender melhor o que significa esse volume de dados, apresentamos, no quadro abaixo, uma analogia de bytes convertidos em grãos de arroz. Nessa analogia, um byte é equivalente a um grão de arroz.

Hadoop

Quadro 1 – Bytes e grãos de arroz

Fonte: Adaptado de WELLMAN (2013)

À medida que nossa capacidade de coletar dados cresceu, o mesmo ocorreu com a necessidade de analisá-los e interpretá-los.

O HADOOP deu origem à era do BIG DATA. O Hadoop surgiu de dois projetos escritos pela Google que descreviam um sistema completo de computação distribuída, porém foi o Yahoo que teve a maior contribuição no projeto que hoje conhecemos por Apache Hadoop. Apesar de computação e sistemas de bancos de dados não serem novidades, o Hadoop surgiu no momento em que o mercado procurava por uma plataforma que pudesse fazer análise de dados em escala e que também permitisse efetuar generalizações e *insigths* individuais (BENGFORT, 2016). Sendo um sistema distribuído, o Hadoop deve atender aos seguintes requisitos (BENGFORT, 2016):

- **Tolerância a falhas**: a falha de um componente não deve resultar na falha de todo o sistema; deve, simplesmente, sofrer uma redução de desempenho. Caso o componente que falhou volte a funcionar, deverá ser capaz de se agregar ao sistema novamente.

Hadoop

- **Capacidade de Recuperação**: nenhum dado deve ser perdido, caso ocorra uma falha.
- **Consistência**: a falha de uma tarefa não deve afetar o resultado final.
- **Escalabilidade**: o aumento de solicitações do sistema deve diminuir o desempenho do sistema e não uma falha. O aumento de recursos deve resultar em um aumento proporcional da capacidade.
### 1.1 O que é Hadoop?

Segundo (APACHE, 2018), “Hadoop é um storage confiável e um sistema analítico”. É um projeto de código aberto mantido pela APACHE FOUNDATION. Fornece uma implementação de código aberto do modelo de programação MAPREDUCE, de forma confiável e escalável. Algumas de suas características são (SOMASUNDARAM, 2011):

- **Suporta grande volume de dados**: os dados são distribuídos imediatamente, quando adicionados ao *cluster*, e são armazenados em vários nós. Nesse contexto, nó refere-se ao conjunto básico de *hardware* composto por CPU, disco rígido e memória, e *cluster* refere-se a um conjunto de nós interconectados pela rede. Um *cluster* pode ter de um até milhares de nós.
- **Armazenamento eficiente**: os dados são armazenados em blocos de tamanho fixo, denominados *chunks*. O tamanho padrão desses blocos é de 128 MB.
- **Boa solução de recuperação de dados**: os nós procuram processar os dados armazenados localmente, diminuindo, assim, o tráfego de rede. Um processamento é chamado de *job*. Um *job* é dividido em tarefas e cada nó executa a tarefa em um único *chunk.*
- **Simples para programadores e não programadores**: os *jobs* são escritos em alto nível, sem preocupação com rede, tempo ou infraestrutura de baixo nível. Dessa forma, os programadores podem se

Hadoop

concentrar nos dados e no processamento em vez de se preocuparem com os detalhes da programação distribuída. Projetado para ampliar o processamento de um único servidor em milhares de máquinas, sendo que cada uma das máquinas oferece poder de processamento e armazenamento local. Essa ferramenta é utilizada para processamento em *batch* de grandes volumes de dados, naquilo que, hoje em dia, é conhecido como *Big Data* (APACHE, 2018).

### 1.2 Arquitetura Hadoop

Para Somasundaram (2011), o HDFS (*Hadoop Distributed File System*) e o YARN (*Yet Another Resource Negotiator*) constituem os dois componentes principais que implementam os conceitos básicos de armazenamento e processamento distribuído do Hadoop.

- **HDFS**: sistema de arquivos distribuído e confiável, responsável pelo armazenamento dos dados.
- **YARN**: atua como gerenciador de recursos do *cluster*, alocando recursos computacionais para aplicações*.*

Hadoop

Figura 2 – Arquitetura Hadoop

Fonte: TUTORIALSPOINT (2023)

O HDFS e o YARN trabalham em conjunto para minimizar o volume de tráfego de rede no cluster, garantindo principalmente que os dados sejam locais ao processamento solicitado. A duplicação tanto de dados quanto de tarefas garante tolerância a falhas, capacidade de recuperação e consistência. Além do mais, o cluster é administrado de forma centralizada para oferecer escalabilidade e abstrair os detalhes de programação de baixo nível do *cluster*. Em conjunto, o HDFS e o YARN formam uma plataforma sobre a qual aplicações de big data são construídas; talvez mais que apenas uma plataforma, eles ofereçam um sistema operacional para Big Data (BENGFORT, 2016, p. 36). De acordo com Sadalage, (2013) existem seis tipos de serviços sendo executados em *background* no *cluster*. Nesse contexto, *background* refere-se aos programas executados em segundo plano e que não exigem entrada do usuário. “Os processos do *Hadoop* são serviços, o que significa que executam o tempo todo em um nó do *cluster*, aceitam entradas e entregam saídas por meio da rede, semelhante

Hadoop

à forma como um servidor HTTP funciona.” (BENGFORT, 2016, pg 38). Esses processos são executados em sua própria JVM (*Java Virtual Machine*), eles alocam recursos e são administrados de forma independente pelo sistema operacional. Os nós são identificados pelo tipo de processo ou processos que executam. São eles (APACHE, 2018):

MASTER NODE, ou nó mestre, é responsável por coordenar os nós SLAVE do Hadoop. Normalmente, o usuário acessa o sistema por meio desse nó. WORK NODE ou SLAVE NODE, ou nó trabalhador, representam a maioria dos nós do *cluster*. Executam os serviços enviados pelos MASTER NODE como, por exemplo, armazenar/recuperar dados ou executar uma aplicação. Tanto o YARN quanto o HDFS trabalham com serviços que coordenam a operação dos WORK NODES. Nas próximas seções, veremos um pouco sobre esses serviços.

### 1.3 HDFS

Para (APACHE, 2018), o *Hadoop Distributed File System* (HDFS) é um sistema de arquivos altamente tolerante a falhas, projetado para executar em hardware padrão de baixo custo. Estende a capacidade de armazenamento de uma única máquina, distribuindo os dados, de forma redundante, em um *cluster* de computadores de baixo custo. É possível imaginar o HDFS como uma camada de *software* sobre um sistema de arquivos nativos. Cabe ressaltar, no entanto, que, devido à natureza complexa de um sistema de arquivos distribuídos, o HDFS oferece complexidade maior do que sistemas de arquivos tradicionais. Para simplificar o seu uso, o Hadoop generaliza a camada de armazenagem, permitindo que interaja tanto com os sistemas locais quanto com outros tipos de armazenagem. O HDFS disponibiliza acesso de alto rendimento para os dados do aplicativo e é adequado para aplicativos com grandes conjuntos de dados. Algumas de suas características (BENGFORT, 2016):

Hadoop

- Pouco eficiente para acesso aleatório.
- Otimizado para leituras de grandes arquivos.
- É mais eficiente com um número reduzido de arquivos grandes do que com muitos arquivos pequenos.
- Implementa o padrão WORM (*Write Once, Read Many*), ou: escreva uma vez, leia várias vezes.
### 1.3.1 NameNode

Como dito anteriormente, o HDFS também trabalha com a arquitetura MASTER/SLAVE. Os serviços MASTER são denominados de *NameNode* (APACHE,

2018). Segundo Bengfort (2016), o acesso aos dados por uma aplicação sempre começa pelo acesso ao *NameNode*.
Figura 3 – Aplicação acessando NameNode

Fonte: Elaborado pelo autor (2018), baseado em descrição de APACHE (2023)
 O *NameNode* é o nó mestre. Nele são armazenados os metadados dos arquivos, a localização de cada arquivo no *cluster*, a estrutura da árvore de diretórios do sistema e o mapa dos *chunks* dos *DataNodes* (APACHE, 2018).

Hadoop

Para (APACHE, 2018), é responsabilidade do *NameNode* efetuar o rebalanceamento dos dados, caso algum dos nós apresente falha. A verificação dos nós é feita por meio de um mecanismo denominado *heartbeat* (batida do coração). O *heartbeat* nada mais é que um conjunto de dados contendo uma lista de todos os blocos de dados de um nó. Por padrão, a cada três segundos, os nós que contêm os dados enviam o *heartbeat* para o *NameNode,* caso algum dos nós falhe em enviar esse conjunto de dados por mais de dez (10) minutos, o *Master* indica que aquele nó está indisponível (*dead* ou morto) e bloqueia a réplica dos *chunks* de dados para ele; o *NameNode* agenda, então, a criação de uma réplica, em outro nó, dos dados que existiam no nó morto (APACHE, 2018). O arquivo de configuração core-site.xml fica disponível em todos os nós do *cluster*, permitindo que todos os nós saibam a localização do *NameNode*. Por padrão, esse arquivo é apenas para leitura e fica em conf/core-site.xml. A property fs.defaultFS especifica a localização (url) do *NameNode*. O código a seguir pode ser usado para exibir o conteúdo do arquivo.

cd $HADOOP_HOME/etc/hadoop cat core-site.xml Código-fonte 1 – Sequência de comandos de sistema para exibir o conteúdo do arquivo core- site.xml

Fonte: Elaborado pelo autor (2023)

A figura mostra uma imagem parcial do conteúdo do arquivo.

Figura 4 – Conteúdo parcial do arquivo core-site.xml

Fonte: Elaborado pelo autor (2023)

### 1.3.2 DataNode

Dentro da arquitetura MASTER/SLAVE, o serviço SLAVE é denominado *DataNode* (APACHE, 2018).

Hadoop

Segundo Bengfort (2016), os dados reais são armazenados no *DataNode*, seguindo as instruções do *NameNode*.

Figura 5 – NameNode acessando dados no DataNode

Fonte: Elaborado pelo autor (2018), baseado em descrição de APACHE (2023)

A aplicação cliente inicialmente requisita ao *NameNode* que localize os dados no disco. O *NameNode* informa à aplicação cliente uma lista de DataNodes que contém os dados, o cliente fará uma solicitação dos blocos de dados de que necessita ao *DataNote*. Para Apache (2018), é responsabilidade do *DataNode* gerenciar o armazenamento de dados do sistema. Ele executa a operação de leitura e gravação, conforme as instruções da aplicação cliente e bloqueia a criação, exclusão e replicação, conforme as instruções enviadas pelo *NameNode*. Também é sua responsabilidade enviar *heartbeats*, em intervalos predeterminados, para o *NameNode*.

O arquivo de configuração hdfs-site.xml possui a property dfs.data.dir, que especifica onde o *DataNode* pode armazenar arquivos e blocos localmente. O código a seguir pode ser usado para exibir o conteúdo do arquivo.

Hadoop

cd $HADOOP_HOME/etc/hadoop cat hdfs-site.xml Código-fonte 2 – Sequência de comandos de sistema para exibir o conteúdo do arquivo hdfs- site.xml

Fonte: Elaborado pelo autor (2023)

### 1.3.3 Chunks ou Blocos

Segundo Apache (2018), o HDFS divide grandes arquivos em pedaços menores, conhecidos como Blocos ou *Chunks*, que são a menor unidade de dados em um sistema de arquivos. Os arquivos são divididos em blocos que, normalmente, têm entre 64 MB e 128 MB, o tamanho dos blocos é configurável. Isso permite que arquivos grandes possam ser separados e distribuídos em diversas máquinas. Os blocos são replicados entre vários *DataNodes*, usando o fator de replicação três (3), isto é, os blocos são replicados em três *DataNodes* distintos, minimizando, assim, a possibilidade de perda de dados. O *NameNode* tem controle sobre quais são os blocos que compõem um arquivo e em quais *DataNodes* serão armazenados. O *NameNode* recebe relatório de bloco do *DataNode* periodicamente, para manter o fator de replicação. Se um bloco estiver super-replicado ou sub-replicado, o *NameNode* adiciona ou exclui as réplicas, conforme necessário.

### 1.4 Operações Básicas do HDFS

O HDFS possui o mesmo conjunto básico de instruções que qualquer outro sistema operacional. Com comandos *shell* podemos, por exemplo, mover um arquivo, criar um diretório, alterar permissões ou exibir o conteúdo de um arquivo presente em clusters HDFS.

Hadoop

Todos os comandos são invocados pelo *script* /bin/hdfs ou /bin/hadoop. Dessa forma, podemos usar os comandos *shell*, tanto com o comando hadoop quanto com o comando hdfs, ambos executam as mesmas operações. A sintaxe (hdfs) é específica para o sistema de arquivos do HDFS, enquanto a sintaxe (hadoop), mais genérica, permitindo o uso de outros sistemas de arquivos como, por exemplo, o sistema de arquivos local, WebHDFS, S3 FS e o próprio HDFS (APACHE, 2018).

O exemplo a seguir exibe a versão do HADOOP:

hadoop version Código-fonte 3 – Exemplo de uso do comando hadoop

Fonte: APACHE (2023)

A figura a seguir exibe a versão do HADOOP:

Figura 6 – Resultado do comando Hadoop version

Fonte: Elaborado pelo autor (2023)

Este outro exemplo também exibe a versão do HADOOP.

hdfs version Código-fonte 4 – Exemplo de uso do comando hdfs

Fonte: APACHE (2023)

Ambos os comandos produzem o mesmo resultado. A diferença entre eles é que o comando hadoop funciona com vários sistemas de arquivos, incluindo o HDFS, enquanto o comando hdfs funciona apenas com o HDFS.

Hadoop

### 1.4.1 Invocando o help

É possível chamar um arquivo de ajuda para os comandos do sistema operacional. A sintaxe geral é:

### hadoop fs –help <cmd>

ou hdfs dfs –help <cmd> Código-fonte 5 – Sintaxe geral do comando help

Fonte: APACHE (2018)

Em que: <cmd> é o comando do qual queremos obter ajuda. Exemplo:

### hadoop fs –help ls

ou hdfs dfs –help ls

Código-fonte 6 – Exemplo de uso do comando help

Fonte: APACHE (2018)

No exemplo, estamos mostrando como obter ajuda para o uso do comando ls. Mais adiante, veremos a função do comando ls.

Caso omitamos o <cmd> obteremos uma listagem completa do arquivo de ajuda.

### hadoop fs –help

ou hdfs dfs –help

Código-fonte 7 – Obtendo listagem completa do arquivo de ajuda

Fonte: APACHE (2023)

Hadoop

### 1.4.2 Listando arquivos

Os comandos devem iniciar por hadoop fs ou por hdfs dfs, seguido de um hífen (-) e do comando que desejamos executar. O significado de fs é *file system*, ou sistema de arquivos, o significado de dfs é *data file system*, ou sistema de arquivo de dados. É possível exibir uma lista do conteúdo de um diretório especificado no *path*. Para esse fim, usamos o comando ls. Esse comando apresenta o conteúdo do diretório especificado pelo caminho, mostrando os nomes, as permissões, dono, tamanho e data de modificação para cada entrada. Dentro desse contexto, *path*, ou caminho, é o caminho para acessar um arquivo ou diretório dentro do sistema de arquivos.

### hadoop fs –ls

ou hdfs dfs –ls Código-fonte 8 – Exemplo de uso do comando ls

Fonte: APACHE (2023)

O comando pode ser completado por parâmetros.

Hadoop

Quadro 2 – Parâmetros do comando ls

Fonte: APACHE (2023)

Exemplo:

### hadoop fs –ls –R

ou hdfs dfs –ls -R Código-fonte 9 – Exemplo de uso do comando ls com o parâmetro –R

Fonte: APACHE (2023)

Nesse exemplo, estamos mostrando como obter uma lista de arquivos e diretórios recursivamente.

### 1.4.5 Copiando arquivos do sistema de arquivos local para o HDFS

É possível copiar um arquivo do sistema de arquivos local para o HDFS, com o comando copyFromLocal.

Hadoop

### hadoop fs –copyFromLocal ~/dados.csv dados.csv

ou hdfs dfs –copyFromLocal ~/dados.csv dados.csv Código-fonte 10 – Exemplo de uso do comando copyFromLocal

Fonte: APACHE (2023)

Nesse exemplo, estamos copiando um arquivo de nome dados.csv, que está no caminho /home/dados do sistema de arquivos local, para um arquivo de mesmo nome no sistema de arquivos HDFS. Se ocorrer um erro por não existir o diretório conforme a seguir:

Figura 7 – Erro ao copiar arquivo

Fonte: Elaborado pelo autor (2023)

Deve-se criar o diretório com o comando mkdir conforme abaixo:

hadoop fs –mkdir -p /user/hadoop ou hdfs dfs –mkdir -p /user/hadoop

Código-fonte 11 – Exemplo de uso do comando mkdir

Fonte: APACHE (2023)

### 1.4.6 Copiando arquivos do HDFS para o sistema de arquivos local

É possível copiar um arquivo do sistema de arquivos HDFS para o sistema de arquivos local, com o comando copyToLocal.

Hadoop

hadoop fs –copyToLocal dados.csv ~/dados_v1.csv ou hdfs dfs –copyFromLocal dados.csv ~/dados_v1.csv

Código-fonte 12 – Exemplo de uso do comando copyToLocal

Fonte: APACHE (2023)

Nesse exemplo, estamos copiando um arquivo de nome dados.csv que está no sistema de arquivos HDFS para o caminho /home/dados do sistema de arquivos local em um arquivo de mesmo nome.

### 1.5 Copiando arquivos do HDFS para o HDFS

É possível copiar arquivos dentro do sistema de arquivos HDFS com o comando cp., que copia um arquivo ou diretório de uma origem identificada no comando para um destino identificado nele.

### hadoop fs –cp dados.csv dados_bkp.csv

ou hdfs dfs –cp dados.csv dados_bkp.csv

Código-fonte 13 – Exemplo de uso do comando cp

Fonte: APACHE (2023)

Nesse exemplo, estamos copiando um arquivo de nome dados.csv, que está no sistema de arquivos HDFS para o mesmo diretório do próprio sistema de arquivos HDFS, nesse caso e gravando com o nome de arquivo dados_bkp.csv

Hadoop

### 1.6 Movendo arquivos do HDFS para o HDFS

É possível mover arquivos dentro do sistema de arquivos HDFS com o comando mv. Esse comando move um arquivo ou diretório de uma origem identificada no comando para um destino nele identificado.

### hadoop fs –mv dados_bkp.csv dados_old.csv

ou hdfs dfs –mv dados_bkp.csv dados_old.csv

Código-fonte 14 – Exemplo de uso do comando mv

Fonte: APACHE (2023)

Nesse exemplo, estamos movendo um arquivo de nome dados.csv, que está no sistema de arquivos HDFS no diretório teste1 para o diretório teste2 do próprio sistema de arquivos HDFS, nesse caso, estamos mantendo o mesmo nome do arquivo.

### 1.6.1 Exibindo o conteúdo de um arquivo do HDFS

É possível exibir o conteúdo de um arquivo presente no sistema de arquivos HDFS com o comando cat. Esse comando exibe o conteúdo de um arquivo no console ou na stdout.

### hadoop fs –cat dados.csv

ou hdfs dfs –cat dados.csv

Código-fonte 15 – Exemplo de uso do comando cat

Fonte: APACHE (2023)

Nesse exemplo, estamos exibindo o conteúdo de um arquivo de nome dados.csv que está no sistema de arquivos HDFS no diretório teste2.

Hadoop

### 1.6.2 Criando diretórios em um sistema de arquivos HDFS

É possível criar diretórios no sistema de arquivos HDFS com o comando mkdir. Esse comando cria um diretório no caminho informado.

### hadoop fs –mkdir teste2

ou hdfs dfs –mkdir teste2

Código-fonte 16 – Exemplo de uso do comando mkdir

Fonte: APACHE (2023)

Nesse exemplo, estamos criando o diretório teste2.

### 1.6.3 Removendo diretórios ou arquivos em um sistema de arquivos HDFS

É possível remover arquivos ou diretórios do sistema de arquivos HDFS com o comando rm. Esse comando apaga um arquivo ou diretório no caminho informado.

### hadoop fs –rm dados_old.csv

ou hdfs dfs –rm dados_old.csv Código-fonte 17 – Exemplo de uso do comando rm

Fonte: APACHE (2023)

Nesse exemplo, estamos removendo o arquivo de nome dados.csv, que está no diretório teste2. Para remover um diretório, é necessário o uso do parâmetro –r, também.

Hadoop

### hadoop fs –rm –r teste2

ou hdfs dfs –rm –r teste2 Código-fonte 18 – Exemplo de uso do comando rm com o parâmetro –r

Fonte: APACHE (2023)

Nesse exemplo, estamos removendo o diretório teste2. Todo o conteúdo presente no diretório será removido, também.

Hadoop

### 2 MAPREDUCE

Para Hanson (2013), MapReduce é um “modelo de programação que permite o processamento de dados massivos em um algoritmo paralelo e distribuído, geralmente em um cluster de computadores”. O MapReduce foi proposto em um *paper* pela Google em 2004, como um modelo abstrato de programação, atualmente, é largamente usado dentro do modelo de processamento de dados distribuído. Segundo Bengfort (2016), o MapReduce (MR) foi o primeiro e principal *framework* computacional usado pelas aplicações para acesso ao Hadoop. É simples, eficaz, projetado a trabalhar em *cluster* e tolerante a falhas. Baseado nas operações de Map e Reduce de linguagens funcionais como o LISP, permite que várias tarefas independentes efetuem operações em parte dos dados locais, agregando-as após o processamento.

Em linguagens funcionais, os processamentos unitários são avaliados *stateless*, sendo assim, as funções dependem unicamente de suas entradas, são fechadas e não compartilham estados. A transferência dos dados é feita entre as funções, de forma que a saída de uma função é enviada para servir de entrada para outra, de maneira totalmente independente (APACHE, 2018). A operação de MapReduce é dividida em duas operações básicas (HANSON,

2013): Map e Reduce.
### 2.1 MAP

Para Apache (2018), os dados não são processados como listas ou coleções, a coordenação do processamento é feita com pares de chave-valor <*Key*/*Value*>. A função de MAP aceita a entrada de uma série de pares chave-valor <*Key*/*Value*> como entrada, processa cada par individualmente e gera um conjunto de pares chave-valor <*Key*/*Value*> intermediário. As solicitações de busca são encaminhadas para o *NameNode* do HADOOP, que inicia muitos processos de MAP e REDUCE. Uma vez que a operação MapReduce para uma chave de pesquisa específica é concluída, o NameNode retorna o valor de saída ao servidor que, por sua vez, o retorna ao cliente.

Hadoop

Normalmente é durante a operação de mapeamento que os dados são analisados. Isso ocorre nessa fase, porque a função MAP consegue ver cada elemento do conjunto de dados. Durante o processamento, os pares chave-valor <*Key*/*Value*> são testados, caso atendam à condição de busca, os pares são enviados para a saída da função, caso não atendam à condição de busca, os pares são ignorados (BENGFORT, 2016).

mapper (filename, file-contents): for each word in file-contents: emit (word, 1) Código-fonte 19 – Exemplo função MAP definida pelo usuário

Fonte: IBM (2013)

A função MAP do exemplo é parte de uma solução para contar cada palavra de um dado arquivo. Ela analisa todas as palavras de um conjunto e retorna o valor um

(1) para cada palavra encontrada.
### 2.2 REDUCE

Para Bengfort (2016), ao término da operação de MAP, os pares chave-valor <*Key*/*Value*> gerados são agrupados de acordo com a chave e enviados como entrada da função REDUCE de cada chave. A função REDUCE é aplicada à entrada de dados e gera um único valor agregado por par chave-valor <*Key*/*Value*>.

reducer (word, values): sum = 0 for each value in values: sum = sum + value emit (word, sum) Código-fonte 20 – Exemplo função REDUCE definida pelo usuário

Fonte: IBM (2013)

Hadoop

A função REDUCE do exemplo é parte de uma solução para contar cada palavra de um dado arquivo. Ela soma todas as contagens emitidas para uma palavra específica e devolve a soma para a aplicação.

### 2.3 Exemplo de MAPREDUCE EM MONGODB

Neste exemplo, criaremos uma coleção denominada BICHOS, usando o MongoDB. Usaremos uma operação de MapReduce para contar quantos animais de cada tipo existem em nossa coleção.

db.bichos.insert({_id:1,tags:['cao','gato']}); db.bichos.insert({_id:2,tags:['gato']}); db.bichos.insert({_id:3,tags:['rato','gato','cao']}); db.bichos.insert({_id:4,tags:['gato','rato','cao']}); db.bichos.insert({_id:5,tags:['cao','gato','cao']}); db.bichos.insert({_id:6,tags:['cao','gato','cao']}); db.bichos.insert({_id:7,tags:['zebra','macaco','galo']}); db.bichos.insert({_id:8,tags:['hipopotamo']}); db.bichos.insert({_id:9,tags:[]}) Código-fonte 21 – Criação da coleção BICHOS no MongoDB

Fonte: MongoDB (2023)

No exemplo, estamos criando a coleção BICHOS, com nove (9) entradas. As entradas podem ter de nenhum animal até três animais.

A função MAP irá ler os dados e retornar o valor um (1) para cada animal encontrado.

m = function(){ this.tags.forEach( function(z){ emit( z, { count : 1 } ); } ); }; Código-fonte 22 – Criação função MAP para a coleção BICHOS no MongoDB

Fonte: MongoDB (2023)

Hadoop

No exemplo, a função MAP (m) executa um laço e lê todos os dados da coleção. Cada palavra encontrada é transformada em um par chave-valor com a palavra encontrada e o valor um (1). Vejamos a função Reduce.

r = function( key, values ){ var total = 0; for ( var i=0; i<values.length; i++ ) total += values[i].count; return { count : total }; }; Código-fonte 23 – Criação função REDUCE para a coleção BICHOS no MongoDB

Fonte: MongoDB (2023)

No exemplo, a função REDUCE (r) varre os pares chave-valor gerados pela função MAP e soma os valores das chaves iguais.

Um formato mais simples para a função reduce pode ser vista no código abaixo, já que o que importa é a quantidade de itens por chave (bichos):

r = function( key, values ){ return values.length; }; Código-fonte 24 – Função reduce para a coleção BICHO no MongoDB simplificada

Fonte: Elaborado pelo autor (2023)

### Vamos executar as funções.

res = db.bichos.mapReduce(m, r, { out : "saida" } );

db.saida.find() Código-fonte 25 – Execução do MAPREDUCE para a coleção BICHOS no MongoDB

Fonte: MongoDB (2023)

No exemplo, executamos a função de MAP **m** e a função REDUCE **r**, o resultado é enviado para coleção SAÍDA. O conteúdo da coleção saída é exibido pela segunda linha de comandos do exemplo.

Hadoop

Se você tiver o MongoDB instalado verá algo como a figura a seguir:

Figura 8 – Execução MapReduce no MongoDB

Fonte: Elaborado pelo autor (2023)

### 2.4 Exemplo de MAPREDUCE EM JAVA

A mesma operação de contagem de palavras pode ser feita em diversas linguagens de programação. O exemplo em Java conta o número de palavras de um conjunto de dados fornecido. Efetua uma operação similar ao exemplo em MongoDB.

import java.io.IOException; import java.util.StringTokenizer;

import org.apache.hadoop.conf.Configuration; import org.apache.hadoop.fs.Path; import org.apache.hadoop.io.IntWritable; import org.apache.hadoop.io.Text; import org.apache.hadoop.mapreduce.Job; import org.apache.hadoop.mapreduce.Mapper; import org.apache.hadoop.mapreduce.Reducer; import org.apache.hadoop.mapreduce.lib.input.FileInputFormat; import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;

### public class WordCount {

public static class TokenizerMapper extends Mapper<Object, Text, Text, IntWritable>{

Hadoop

private final static IntWritable one = new IntWritable(1); private Text word = new Text();

public void map(Object key, Text value, Context context ) throws IOException, InterruptedException { StringTokenizer itr = new StringTokenizer(value.toString()); while (itr.hasMoreTokens()) { word.set(itr.nextToken()); context.write(word, one); } } }

public static class IntSumReducer extends Reducer<Text,IntWritable,Text,IntWritable> { private IntWritable result = new IntWritable();

public void reduce(Text key, Iterable<IntWritable> values, Context context ) throws IOException, InterruptedException { int sum = 0; for (IntWritable val : values) { sum += val.get(); } result.set(sum); context.write(key, result); } }

public static void main(String[] args) throws Exception { Configuration conf = new Configuration(); Job job = Job.getInstance(conf, "word count"); job.setJarByClass(WordCount.class); job.setMapperClass(TokenizerMapper.class); job.setCombinerClass(IntSumReducer.class); job.setReducerClass(IntSumReducer.class); job.setOutputKeyClass(Text.class); job.setOutputValueClass(IntWritable.class); FileInputFormat.addInputPath(job, new Path(args[0])); FileOutputFormat.setOutputPath(job, new Path(args[1])); System.exit(job.waitForCompletion(true) ? 0 : 1);

Hadoop

} } Código-fonte 26 – Exemplo função MAPREDUCE em JAVA

Fonte: APACHE (2023)

Para executar o código acima, primeiramente, temos que compilar o código com a JVM do HADOOP conforme abaixo:

### hadoop com.sun.tools.javac.Main WordCount.java

jar cf wc.jar WordCount*.class Código-fonte 27 – Comandos para gerar o arquivo JAR para execução no HADOOP

Fonte: APACHE (2023)

Coloque arquivos no diretório HDFS para realizar a contagem de palavras, conforme figura a seguir:

Figura 9 – Conteúdo no diretório para passar pelo processo de MapReduce

Fonte: Elaborado pelo autor (2023)

Para executar o código WordCount dentro da plataforma do Hadoop basta executar o comando abaixo:

hadoop jar wc.jar WordCount. ./output Código-fonte 28 – Comandos para executar o MapReduce utilizando o programa WordCount dentro da plataforma do HADOOP

Fonte: APACHE (2023)

Durante o processamento temos a saída abaixo:

Hadoop

Figura 10 – Log de execução do Map Reduce no Hadoop

Fonte: Elaborado pelo autor (2023)

Como resultado temos o seguinte conteúdo no diretório de saída output:

Figura 11 – Resultado do processo de MapReduce da aplicação WordCount

Fonte: Elaborado pelo autor (2023)

### 2.5 HIVE

Para Apache (2018), o APACHE HIVE é um *software* para *data warehouse* desenvolvido sobre o Apache Hadoop. Desenvolvido inicialmente pelo Facebook, foi encampado pela Fundação Apache com o nome de APACHE HIVE. Utilizado por várias empresas, incluindo a Netflix e a Amazon, no produto AMAZON ELASTIC MAPREDUCE. Usa uma interface similar ao SQL para consultar bancos de dados e arquivos integrados ao Hadoop. Fornece funções de consulta, aglutinação, agregação e análise, que permitem associar *schemas* estruturados a dados no HDFS. O Hive permite que desenvolvedores que dominem SQL usem o ambiente Hadoop sem que precisem trabalhar com Java ou com alguma outra API do MapReduce. Apesar de

Hadoop

usar SQL, o Hive é definido como uma camada de acesso a dados armazenados no HDFS e não é considerado um Sistema Gerenciador de Banco de Dados, ou SGBD (BENGFORT, 2016). O HIVE QUERY LANGUAGE, ou HQL, é o dialeto SQL oferecido pelo Hive. As instruções em HQL são transformadas, internamente, em tarefas, ou *jobs*, pelo *execution engine* e gerenciadas pelo YARN, evitando, assim, que o desenvolvedor tenha que criar *Jobs MapReduce* para acessar os dados do HDFS. Suporta instruções de (APACHE, 2018):

- DDL, ou *Data Definition Language*, aceitando comandos como CREATE DATABASE, CREATE SCHEMA e CREATE TABLE.
- DML, ou *Data Manipulation Language*, aceitando comandos como INSERT, UPDATE e LOAD.
- Consulta a dados com operações como o SELECT.
- Funções definidas pelo usuário.
### 2.5.1 CLI, ou Command Line Interface, do Hive

De acordo com Apache (2023), o Hive possui uma interface de linha de comando, ou *command line interface* (CLI), que acompanha a instalação do produto, mas deve ser instalada após a instalação do HADOOP. Para iniciar a CLI, basta abrir um terminal no qual o produto foi instalado e digitar:

hive Código-fonte 29 – Iniciando a CLI do HIVE

Fonte: APACHE (2023)

É possível listar o arquivo de ajuda do Hive digitando o comando a seguir no terminal:

Hadoop

hive -H Código-fonte 30 – Listando o arquivo de ajuda da CLI do HIVE

Fonte: APACHE (2023)

### 2.6 Create DATABASE

Segundo Apache (2023), a sintaxe para criação de um banco de dados ou de um *schema* no Hive é similar a da criação de bancos de dados ou *schema* do modelo relacional.

CREATE DATABASE banco;

ou CREATE SCHEMA banco;

Código-fonte 31 – Exemplo de criação de banco de dados no HIVE

Fonte: APACHE (2023)

No exemplo, está sendo criado um banco de dados de nome BANCO. Os metadados contendo a definição do banco de dados são armazenados em um repositório denominado *metastore*. Ocorrerá um erro caso exista um banco de dados com o mesmo nome do que está sendo criado, para evitar esse erro, é possível testar a existência do banco no momento da criação.

CREATE DATABASE IF NOT EXISTS banco; Código-fonte 32 – Exemplo de teste de existência do banco antes da criação no HIVE

Fonte: APACHE (2023)

É possível produzir uma lista com os nomes de todos os bancos criados até o momento.

Hadoop

SHOW DATABASES; Código-fonte 33 – Lista todos os bancos presentes no HIVE

Fonte: APACHE (2023)

O comando também pode ser executado por um programa, o exemplo seguinte mostra o uso de JDBC com o comando CREATE DATABASE.

import java.sql.SQLException; import java.sql.Connection; import java.sql.ResultSet; import java.sql.Statement; import java.sql.DriverManager;

public class HiveCreateDb { private static String driverName = "org.apache.hadoop.hive.jdbc.HiveDriver";

public static void main(String[] args) throws SQLException {

Class.forName(driverName);

Connection con = DriverManager.getConnection("jdbc:hive://localhost:10000/defa ult", "", ""); Statement stmt = con.createStatement();

stmt.executeQuery("CREATE DATABASE banco"); System.out.println(“Banco criado.”);

con.close(); } }

Código-fonte 34 – Criação de um banco HIVE com JDBC

Fonte: TUTORIALSPOINT (2013), adaptado FIAP (2023)

### 2.7 Drop DATABASE

Segundo Apache (2018), a sintaxe para eliminar um banco de dados ou um *schema* no Hive é similar a da remoção de bancos de dados ou *schema* do modelo relacional.

Hadoop

DROP DATABASE IF EXISTS banco; Código-fonte 35 – Remoção de um banco HIVE

Fonte: APACHE (2023), adaptado FIAP (2023)

A opção CASCADE pode ser utilizada para eliminar as tabelas existentes no banco de dados, caso elas existam, antes de apagá-lo.

DROP DATABASE IF EXISTS banco CASCADE; Código-fonte 36 – Remoção de um banco HIVE com a opção CASCADE

Fonte: APACHE (2023), adaptado FIAP (2023)

O banco de dados também pode ser removido por meio do uso da palavra- chave SCHEMA.

DROP SCHEMA banco; Código-fonte 37 – Remoção de um banco HIVE com DROP SCHEMA

Fonte: APACHE (2023), adaptado FIAP (2023)

O comando também pode ser executado por um programa, o exemplo a seguir mostra o uso de JDBC com o comando DROP DATABASE.

import java.sql.SQLException; import java.sql.Connection; import java.sql.ResultSet; import java.sql.Statement; import java.sql.DriverManager;

public class HiveDropDb { private static String driverName = "org.apache.hadoop.hive.jdbc.HiveDriver";

public static void main(String[] args) throws SQLException {

Class.forName(driverName);

Hadoop

Connection con = DriverManager.getConnection("jdbc:hive://localhost:10000/defa ult", "", ""); Statement stmt = con.createStatement(); stmt.executeQuery("DROP DATABASE banco");

System.out.println(“Banco Removido.”);

con.close(); } }

Código-fonte 38 – Remoção de um banco HIVE com JDBC

Fonte: TUTORIALSPOINT (2023), adaptado FIAP (2023)

### 2.8 Tipos de Dados

Segundo Apache (2018), os principais tipos de dados no HIVE são divididos em numéricos, texto, data, tempo e complexos. Entre os tipos de dados para armazenar valores numéricos, destacamos:

**TINYINT**: é um campo com 1 (um) byte, inteiro, com sinal. Pode ser usado para armazenar valores que vão de -128 até 127. **SMALLINT**: é um campo com 2 (dois) bytes, inteiro, com sinal. Pode ser usado para armazenar valores que vão de -32.768 até 32.767.

**INT**: é um campo com 4 (quatro) bytes, inteiro, com sinal. Pode ser usado para armazenar valores que vão de -2.147.483.648 até 2.147.483.647. **BIGINT**: é um campo com 8 (oito) bytes, inteiro, com sinal. Pode ser usado para armazenar valores que vão de-9.223.372.036.854.775.808 até

9.223.372.036.854.775.807. **FLOAT**: é um campo com 4 bytes, precisão simples, com ponto flutuante. **DOUBLE**: é um campo com 8-byte, precisão dupla, com ponto flutuante. **DECIMAL** (precisão, escala): por padrão, assume o valor 0 (zero), se a escala não for definida, e 10 (dez), se a precisão não for definida. Limitado a 38 dígitos. Entre os tipos de dados para armazenar tempo e data, destacamos:

Hadoop

**TIMESTAMP**: armazena datas no formato ANO-MÊS-DIA HORA:MINUTO:SEGUNDO:FRAÇÃODESEGUNDO (yyyy-mm-dd hh:mm:ss.fffffffff), com precisão de nove casas na fração de segundo. **DATE**: armazena datas no formato ANO-MÊS-DIA (yyyy-mm-dd). **INTERVA**L: armazena intervalos de tempo em segundo / minutos / dias / meses / anos. Entre os tipos de dados para armazenar texto, destacamos: **STRING**: usado para armazenar literais. Pode ser delimitado por aspas simples

(‘) ou aspas duplas (“). **VARCHAR**: texto de tamanho variável. Pode ter até 65.535 caracteres. **CHAR**: texto de tamanho fixo. Pode ter até 65.535 caracteres. Entre os tipos de dados complexos do HIVE, destacamos: **ARRAY**: usado para vetores de elementos do mesmo tipo. **MAP**: usado para coleções de chave-valor. **STRUCT**: usado para registros que encapsulam campos nomeados e qualquer tipo de dados primitivos. **UNIONTYPE**: usado para coleções de tipos de dados heterogêneos. Entre os outros tipos de dados do HIVE, destacamos: **BOOLEAN:** representa TRUE ou FALSE onde no armazenamento SQL 1 é TRUE e 0 é FALSE. **BINARY:** Armazenamento de caracteres varbinary onde se o tamanho não é especificado o tamanho definido é 32.672 caracteres.
### 2.8.1 Create TABLE

Segundo Apache (2023), o comando CREATE TABLE cria uma tabela com o nome fornecido. Ocorrerá um erro, caso exista uma tabela com o mesmo nome da que está sendo criada; para evitar esse erro, é possível testar a existência da tabela

Hadoop

no momento da criação, com o comando IF NOT EXISTS. Em sua forma mais simples, o comando CREATE TABLE aceita um nome para a tabela e a definição de suas colunas.

CREATE TABLE IF NOT EXISTS teste (CODIGO SMALLINT, ANO INT, UF CHAR(2), POPULACAO INT); Código-fonte 39 – Criação de uma tabela HIVE

Fonte: APACHE (2023), adaptado por FIAP (2023)

O exemplo cria a tabela de nome TESTE, caso ela ainda não exista no banco de dados. A tabela possui quatro colunas: CODIGO, ANO, UF e POPULACAO. Caso queira exibir o nome das tabelas existentes em seu banco de dados, use o comando SHOW TABLES.

SHOW TABLES; Código-fonte 40 – Exibindo as tabelas do banco de dados

Fonte: APACHE (2023), adaptado por FIAP (2023)

Os dados do HIVE são armazenados no sistema de arquivos HDFS, ou outro semelhante, sendo assim, o comando CREATE TABLE possui cláusulas opcionais, como a cláusula ROW FORMAT. ROW FORMAT informa ao HIVE como ler cada linha do arquivo e mapeá-la para nossas tabelas (BENGFORT, 2016).

CREATE TABLE IF NOT EXISTS TESTE (CODIGO SMALLINT, ANO INT, UF CHAR(2), POPULACAO INT) ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t'; Código-fonte 41 – Criação de uma tabela HIVE com ROW FORMAT

Hadoop

Fonte: APACHE (2023), adaptado por FIAP (2023)

No exemplo, estamos informando que os dados estão em um arquivo no qual os campos estão separados por um caractere de tabulação. Vejamos outro exemplo.

CREATE TABLE IF NOT EXISTS TESTE (CODIGO SMALLINT, ANO INT, UF CHAR(2), POPULACAO INT) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n' STORED AS TEXTFILE; Código-fonte 42 – Criação de uma tabela HIVE com ROW FORMAT e STORED AS

Fonte: APACHE (2023), adaptado por FIAP (2023)

No exemplo, estamos informando que os dados estão em um arquivo no qual os campos estão separados por uma vírgula, as linhas estão separadas por uma quebra de linha em um arquivo de texto simples.

### 2.9 Load DATA

Segundo Apache (2023), o Hive não verifica os dados para garantir que estejam compatíveis com a definição da tabela. Normalmente, retornam valores nulos para os campos ausentes ou que não tenham correspondência com os tipos de dados carregados. O comando de carga de dados é o LOAD DATA, permitindo carga massiva de dados em operações *batch*. O comando INSERT pode ser usado para incluir dados individuais.

Hadoop

INSERT INTO TABLE teste VALUES (1, 2010, 'SP', 41252160), (2, 2010, 'MG', 19595309); Código-fonte 43 – Exemplo de INSERT em tabela HIVE

Fonte: APACHE (2023), adaptado por FIAP (2023)

No exemplo, estamos inserindo dois registros na tabela teste. A sintaxe é bem similar a dos bancos de dados relacionais. O comando LOAD DATA é usado para carga de arquivos em lote.

LOAD DATA LOCAL INPATH '/tmp/censo.csv' OVERWRITE INTO TABLE teste; Código-fonte 44 – Exemplo de LOAD em tabela HIVE

Fonte: APACHE (2023), adaptado por FIAP (2023)

No exemplo, estamos lendo os dados presentes no arquivo CENSO.CSV e carregando-os na tabela TESTE. A opção OVERWRITE garante que todos os dados existentes na tabela serão apagados e substituídos pelo conteúdo do arquivo. Caso essa opção não seja usada, os dados serão adicionados à tabela.

### 2.10 SELECT

Segundo Apache (2023), o HIVE permite que analisemos os dados executando consultas HQL, eliminando boa parte do trabalho de criar uma função *mapper*, uma função *reducer* e configurar o *job* que o irá executar.

O HIVE permite operações de consulta, classificação, agrupamento, entre outras.

Hadoop

SELECT * FROM teste WHERE ano = 2010; Código-fonte 45 – Operação de consulta a tabela HIVE com filtro pelo ano

Fonte: APACHE (2023), adaptado por FIAP (2023)

No exemplo, consultamos todos os dados da tabela TESTE cujos dados sejam do ano de 2010, conforme a figura abaixo:

Figura 12 – Resultado de busca de dados usando o HIVE

Fonte: Elaborado pelo autor (2023)

SELECT ano, SUM (populacao) FROM teste GROUP BY ano; Código-fonte 46 – Operação de consulta a tabela HIVE agrupado pelo ano

Fonte: APACHE (2023), adaptado por FIAP (2023)

No exemplo, apresentamos a soma da população agrupada pelo ano, conforme figura a seguir:

Hadoop

Figura 13 – Resultado de busca de dados usando o HIVE com agrupamento

Fonte: Elaborado pelo autor (2023)

Hadoop

### 3 FERRAMENTAS DE MONITORAÇÃO

Para Apache (2023), o APACHE Hadoop possui algumas ferramentas de análise e acompanhamento de processamento já integradas no próprio processo de instalação, as quais permitem monitorar e acompanhar um cluster Hadoop e os processos de *MapReduce* executados e em execução. Como veremos a seguir, estas ferramentas facilitam o acompanhamento dos processos agendados e também a saúde do cluster existente. Por padrão temos a url [http://127.0.0.1:9870/](http://127.0.0.1:9870/) a qual mostra a saúde de um cluster Hadoop. Na figura a seguir podemos ver o status do *cluster*, quando ele foi inicializado, versão do Hadoop e itens de configuração, como por exemplo capacidade configurada de armazenamento, e capacidade usada de armazenamento.

Figura 14 – Status do *cluster* Hadoop e resumo (parcial)

Fonte: Elaborado pelo autor (2023)

Hadoop

Clicando em Datanodes é possível ver um histograma de uso e um resumo das capacidades utilizadas.

Figura 15 – Informação dos *Datanodes*

Fonte: Elaborado pelo autor (2023)

Uma outra tela muito interessante é a tela com o histórico do startup do cluster. Ao clicar em *Startup Progress* vemos todo o histórico da última inicialização vigente.

Figura 16 – Informação do *Startup Progress*

Fonte: Elaborado pelo autor (2023)

Hadoop

Clicando em Utilities temos várias outras possíveis opções, porém a mais importante é *Browse the file system*.

Figura 17 – Informação do menu Utilities

Fonte: Elaborado pelo autor (2023)

Esta opção permite navegar no sistema de arquivos do HDFS até chegar no nível de arquivo, possibilitando a abertura dos mesmos conforme as duas figuras a seguir.

Figura 18 – Informação da opção *Browse Directory* no nível de diretório

Fonte: Elaborado pelo autor (2023)

Hadoop

Figura 19 – Informação da opção *Browse Directory* no nível de arquivo

Fonte: Elaborado pelo autor (2023)

Uma segunda url que temos disponível para acompanhar um cluster Hadoop é [http://127.0.0.1:8088/](http://127.0.0.1:8088/) a qual mostra a situação dos *Nodes*, *Schedules*, itens de configuração, mas o mais importante é a exibição dos processos executados e em execução no cluster Hadoop. Na figura “Informação dos processos executados no Hadoop” vemos todos os processos que foram executados, processados e finalizados no cluster.

Figura 20 – Informação dos processos executados no Hadoop

Fonte: Elaborado pelo autor (2023)

Hadoop

Temos na imagem algumas colunas importantes para entender os processos que estão sendo monitorados:

- Name: Representa uma aplicação executada no cluster ou uma query aplicada no Hive.
- Start Time: Hora que o processo iniciou.
- Finish Time: Hora que o processo finalizou.
- State: Estado atual do processamento.
- Final Status: Status final do processamento. Na próxima figura, dentro do menu Applications, temos a possibilidade de filtrar
por State como por exemplo, NEW, SUBMITTED, ACCEPTED, FINISHED, FAILED, entre outros.

Figura 21 – Opções de filtros dos processos no Hadoop

Fonte: Elaborado pelo autor (2023)

Hadoop

### CONCLUSÃO

Quando o Ecossistema Hadoop foi desenvolvido, era muito comum as empresas implementarem e manterem estes serviços internamente em um ambiente on-premise. Com o avanço das tecnologias em Cloud este tipo de abordagem se tornou menos comum e até mesmo legado em alguns ambientes. Serviços como Amazon EMR abstraem a complexidade de manutenção destes ambientes facilitando o acesso às tecnologias de Big Data por empresas de qualquer porte sem a necessidade de um grande time dedicado para o suporte à plataforma. Outras tecnologias de processamento paralelo e distribuído surgiram e vêm dividindo espaço com o Hadoop, como o Apache Spark, para processamento de dados em memória, Data Warehouses colunares como o Redshift, que não dependem do Apache Hive, o conceito de Buckets, como o Amazon S3, para armazenamento de arquivos, dentre outros.

O mais importante, além de ferramentas individuais, é a compreensão dos conceitos utilizados pelo pioneiro Hadoop, pois a partir do armazenamento distribuído e o MapReduce para o processamento seguro e escalável em diversos nós, foi possível o desenvolvimento das demais tecnologias e grande parte delas contam com os mesmos conceitos iniciais, o que torna simples a navegação entre diferentes frameworks.

Hadoop

### REFERÊNCIAS

ADMINISTRANDO serviços do Network Performance Insight por meio Ambari. [s.d]. **IBM.** Disponível em: <[https://www.ibm.com/docs/pt-br/npi/1.3.0?topic=overview-](https://www.ibm.com/docs/pt-br/npi/1.3.0?topic=overview-) network-performance-insight-architecture>. Acesso em: 24 jun. 2025. APACHE Hadoop 2.9.1. **The Apache Software Fundation**. 2018. Disponível em: <[https://hadoop.apache.org/docs/stable/](https://hadoop.apache.org/docs/stable/)>. Acesso em: 24 jun. 2025. APACHE Hadoop. **Map Reduce Tutorial**. 2023. Disponível em: <[https://hadoop.apache.org/docs/stable/hadoop-mapreduce-client/hadoop-](https://hadoop.apache.org/docs/stable/hadoop-mapreduce-client/hadoop-) mapreduce-client-core/MapReduceTutorial.html> Acesso em: 24 jun. 2025. BENGFORT, B.; KIM, J. **Data Analytics with Hadoop: An Introduction for Data** **Scientists**. EUA: O'Reilly Media, 2016. eDiscovery Today and LTMG. **Internet Minute Infographic 2023.** Disponível em: <[https://ediscoverytoday.com/2023/04/20/2023-internet-minute-infographic-by-](https://ediscoverytoday.com/2023/04/20/2023-internet-minute-infographic-by-) ediscovery-today-and-ltmg-ediscovery-trends/> Acesso em: 24 jun. 2025. HADOOP – Introduction to Hadoop. **Tutorialspoint.** 2013. Disponível em: <[https://www.tutorialspoint.com/pg/hadoop/hadoop_introduction_to_hadoop.htm](https://www.tutorialspoint.com/pg/hadoop/hadoop_introduction_to_hadoop.htm)>. Acesso em: 24 jun. 2025. HOW to Process Data with Apache Hive. **HORTON**. 2013. Disponível em: <[https://hortonworks.com/tutorial/how-to-process-data-with-apache-hive/](https://hortonworks.com/tutorial/how-to-process-data-with-apache-hive/)>. Acesso em: 24 jun. 2025. PUGA, S.; FRANÇA, E.; GOYA, M. **Banco de Dados: Implementação PL/SQL e** **Oracle 11g**. São Paulo: Pearson, 2013. SADALAGE, P.; FOWLER, M. **NoSQL Essencial.** Brasil: Novatec, 2013. SOMASUNDARAM, G.; SHRIVASTAVA, A. **Armazenamento e Gerenciamento de** **Informações: Como armazenar, gerenciar e proteger informações digitais**. São Paulo: EMC Education Services, 2011. WELLMAN, D. **What is Big Data?**. 2013. Disponível em: <[https://www.slideshare.net/dwellman/what-is-big-data-24401517](https://www.slideshare.net/dwellman/what-is-big-data-24401517)>. Acesso em: 24 jun. 2025.