### Persistindo dados

## UTILIZANDO A PRÁTICA COM BASE NA TEORIA

# PERSISTINDO DADOS

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Computador desligado perdeu as informações da memória RAM.... 6

Figura 2 – Visão geral da interface JDBC e driver do banco de dados.............. 7

Figura 3 – Site para realizar o download do drive JDBC do Oracle.................... 8

Figura 4 – Wizard para criar o projeto Maven................................................... 10

Figura 5 – Estrutura inicial do projeto................................................................ 11

Figura 6 – Botão para atualizar as dependências do projeto Maven................ 16

Figura 7 – Driver do banco de dados Oracle no projeto................................... 17

Figura 8 – Versões do driver do banco de dados Oracle disponíveis............... 18

Figura 9 – Resultado de sucesso na execução do programa que obtém uma

conexão com o banco....................................................................................... 20

Figura 10 – Resultado de erro na execução do programa que obtém uma conexão

com o banco...................................................................................................... 20

Figura 11 – Tabela para armazenar produtos de um e-commerce................... 24

Figura 12 – Execução dos comandos para criar a tabela e sequence............. 26

Figura 13 – Dados gravados na tabela TB_PRODUTO.................................... 28

Figura 14 – Menu para interação com o usuário............................................... 54

### LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Configuração inicial do arquivo pom.xml............................... 13
Código-fonte 2 – Dependência do driver do Oracle.......................................... 14
Código-fonte 3 – Arquivo pom.xml completo.................................................... 15
Código-fonte 4 – Obtendo uma conexão com o banco de dados..................... 19
Código-fonte 5 – Implementação da ConnectionFactory.................................. 22
Código-fonte 6 – Utilizando a ConnectionFactory para obter uma conexão com o
banco de dados................................................................................................. 23
Código-fonte 7 – Comandos para gerar a tabela e sequência no banco de dados
.......................................................................................................................... 25
Código-fonte 8 – Comando SQL para inserir um produto na tabela................. 26
Código-fonte 9 – Classe que insere um registro na tabela de produtos no banco de
dados................................................................................................................. 27
Código-fonte 10 – Classe que representa um Produto no sistema................... 32
Código-fonte 11 – Classe ProdutoDao, com as assinaturas dos métodos....... 34
Código-fonte 12 – Implementação do método cadastrar do ProdutoDao......... 36
Código-fonte 13 – Ajuste na classe de teste para utilizar o ProdutoDao para realizar
o cadastro.......................................................................................................... 37
Código-fonte 14 – Ajuste no método de cadastro, para utilizar PreparedStatement
.......................................................................................................................... 38
Código-fonte 15 – Exception para quando não existir o registro no banco de dados
.......................................................................................................................... 40
Código-fonte 16 – Método de pesquisa de produto por código........................ 41
Código-fonte 17 – Classe de teste para a pesquisa de produto por código..... 42
Código-fonte 18 – Método para listar todos os produtos cadastrados.............. 43
Código-fonte 19 – Classe para testar o método de listagem de todos os produtos
cadastrados....................................................................................................... 45
Código-fonte 20 – Método que extrai os dados do ResultSet e retorna o objeto
Produto.............................................................................................................. 46
Código-fonte 21 – Métodos de pesquisas utilizando o novo método para extrair os
dados do ResultSet........................................................................................... 47
Código-fonte 22 – Método para atualizar o produto no banco de dados.......... 48
Código-fonte 23 – Classe para testar o método de atualização do produto no banco
de dados............................................................................................................ 50
Código-fonte 24 – Método de remoção de um produto pela chave primária.... 51
Código-fonte 25 – Classe de teste do método de remoção de um produto pela chave
primária ............................................................................................................. 52
Código-fonte 26 – Menu para interagir com o usuário e permitir o CRUD do produto
.......................................................................................................................... 61

### SUMÁRIO

1 PERSISTINDO DADOS..................................................................................... 5

1.1 É hora de armazenarmos dados!.................................................................... 5
1.2 Preparando o terreno...................................................................................... 6
1.3 Conectando no banco..................................................................................... 18
1.4 Preparando o terreno...................................................................................... 24
1.5 Inserindo dados no banco com o Java............................................................ 26
1.5 Evoluindo o projeto!......................................................................................... 28
1.5.1 Cadastrando um Produto............................................................................. 34
1.5.2 Pesquisando um Produto............................................................................. 39
1.5.3 Atualizando um Produto............................................................................... 47
1.5.4 Removendo um Produto.............................................................................. 50
2 AO INFINITO E ALÉM!....................................................................................... 54
REFERÊNCIAS..................................................................................................... 63

### 1 PERSISTINDO DADOS

Estamos quase lá! Já avançamos com a linguagem Java e orientação à objetos, passamos por todas as etapas para um bom Design de Software. Agora, para que tudo se conecte, é hora do café javanês consultar o oráculo. Pois bem, como fazer para o seu sistema, que foi desenvolvido armazenar para sempre as informações do seu usuário? É isso que veremos neste capítulo. Divirta-se!

### 1.1 É hora de armazenarmos dados!

“Como eu faço para o meu programa *guardar* os dados que o usuário digitar?” é a pergunta que todos aqueles que se envolvem com programação eventualmente fazem. Afinal de contas, a criação de variáveis ou mesmo a criação de *classes* não satisfaz essa necessidade. Veja: quando criamos um objeto de determinada classe e preenchemos os atributos desse objeto, todos esses dados ficam na memória RAM (que já sabemos que é volátil). Quando um computador está desligado, os dados que estavam na memória RAM são perdidos.

Figura 1 – Computador desligado perdeu as informações da memória RAM

Fonte: Gerado por IA (2024)

Para garantir a persistência das informações, é necessário armazená-las em um local acessível para recuperação posterior, como arquivos ou bancos de dados. O banco de dados é comumente empregado como principal meio de armazenamento das informações dos sistemas, possibilitando consultas futuras, a geração de relatórios e a modificação dos dados. Isso se deve à sua capacidade de manter as informações de forma organizada e pronta para serem acessadas quando necessário.

### 1.2 Preparando o terreno

Vamos estabelecer a conexão dos nossos sistemas com o banco de dados! Para isso, precisamos adicionar algumas classes no nosso projeto que simplificam esse processo. O JDBC (Java DataBase Connectivity) é a biblioteca que engloba essas classes, permitindo a persistência em bancos de dados relacionais na linguagem Java. No mercado, existem diversas opções de bancos de dados, como MySQL, PostgreSQL, Oracle, entre outros. Para evitar a necessidade de criar classes e

métodos específicos para cada banco de dados, o que poderia confundir os desenvolvedores, o JDBC estabelece um conjunto de interfaces bem definidas que os bancos de dados devem implementar. Isso significa que, independentemente do banco de dados escolhido para o projeto, as interfaces e métodos utilizados no desenvolvimento serão os mesmos.

Figura 2 – Visão geral da interface JDBC e driver do banco de dados

Fonte: Gerado por IA (2024)

Em outras palavras, as interfaces e métodos para realizar operações como obter uma conexão com o banco, executar uma query e trabalhar com transações são padronizados pelo JDBC. O que muda são as classes concretas que implementam essas interfaces e métodos, elas são as responsáveis por implementar a comunicação direta com o banco de dados. Esse conjunto de classes são conhecidas como drivers, e todos os principais bancos de dados do mercado disponibilizam seus próprios drivers JDBC. Assim, o passo inicial é incorporar o driver JDBC específico do banco de dados em nosso projeto. Utilizaremos o banco de dados Oracle, então é necessário adicionar o driver JDBC do Oracle ao nosso projeto. Podemos realizar esse processo acessando o site da Oracle ([https://www.oracle.com/br/database/technologies/appdev/jdbc-downloads.html](https://www.oracle.com/br/database/technologies/appdev/jdbc-downloads.html)),

onde podemos baixar o arquivo .jar que contém as classes necessárias. Em seguida, podemos adicioná-lo manualmente ao nosso projeto.

Figura 3 – Site para realizar o download do drive JDBC do Oracle

Fonte: Elaborado pelo autor (2024)

Em vez de realizar essa tarefa manualmente, podemos utilizar uma ferramenta chamada Maven. Ela simplifica esse processo, bastando adicionar uma dependência ao arquivo de configuração do projeto (pom.xml). Assim, o Maven irá baixar automaticamente o driver JDBC do Oracle e adicionará ao nosso projeto, durante o processo de construção e compilação. Isso torna a gestão de dependências mais eficiente e facilita a manutenção do projeto no longo prazo. O Maven é uma ferramenta de automação de construção de projetos Java que simplifica e gerencia tarefas como compilação, teste, empacotamento e distribuição, utilizando um arquivo de configuração chamado pom.xml para definir a estrutura do projeto, suas dependências e plugins, garantindo uma gestão eficiente de dependências e uma execução consistente de tarefas de construção em diferentes ambientes de desenvolvimento. O Maven se tornará extremamente útil quando começarmos a incorporar bibliotecas adicionais em nosso projeto.

Vamos criar o nosso primeiro projeto Maven! Primeiro, no IntelliJ IDEA, navegue até a opção para criar um projeto: File > New > Project. Do lado esquerdo, escolha a opção “Maven Archetype” para criar um projeto Maven. Depois preencha os campos:

- Name: nome do projeto.
- Location: diretório onde o projeto e os arquivos serão criados.
- JDK: versão do Java.
- Catalog: “Internal”, repositório que contém informações sobre plugins, arquétipos e outras extensões disponíveis.
- Archetype: “org.apache.maven.achetypes:maven-archetype-quickstart”, define a estrutura inicial do projeto, permitindo criar um projeto com uma configuração básica já estabelecida.
- Version: 1.1, especifica a versão do Maven que será utilizada para construir e gerenciar o projeto. Na área de Advanced Settings:
- GroupId: “br.com.fiap”, identifica unicamente o grupo ou organização do projeto.
- ArtifactId: “banco”, é o identificador único do artefato (projeto) dentro do grupo.
- Version: Especifica a versão atual do artefato (projeto) dentro do repositório Maven.

Figura 4 – Wizard para criar o projeto Maven

Fonte: Elaborado pelo autor (2024)
 Com todas as configurações feitas, é só clicar no botão "Criar" para iniciar o
projeto. Vamos examinar a estrutura do projeto criado.

Figura 5 – Estrutura inicial do projeto

Fonte: Elaborado pelo autor (2024)

O archetype "org.apache.maven.archetypes:maven-archetype-quickstart" cria uma estrutura inicial padrão para projetos Maven. A estrutura básica do projeto consiste em:

- src/main/java: diretório que contém o código-fonte principal do projeto Java. Já foi criado um pacote e uma classe com o método main.
- src/test/java: diretório que contém os arquivos de teste unitário para o código-fonte principal. Também possui um pacote e uma classe de exemplo de teste com JUnit.
- pom.xml: Este é o arquivo de configuração do projeto Maven, que define as dependências do projeto, configurações de compilação, plugins Maven, entre outros detalhes do projeto.

Sabemos onde vamos colocar o nosso código java! Dentro do diretório src/main/java. Por enquanto, não vamos utilizar o diretório de teste. Vamos ver o arquivo mais importante de um projeto Maven, o pom.xml.

<project xmlns="[http://maven.apache.org/POM/4.0.0"](http://maven.apache.org/POM/4.0.0") xmlns:xsi="[http://www.w3.org/2001/XMLSchema-instance"](http://www.w3.org/2001/XMLSchema-instance")

xsi:schemaLocation="[http://maven.apache.org/POM/4.0.0](http://maven.apache.org/POM/4.0.0) [http://maven.apache.org/xsd/maven-4.0.0.xsd"](http://maven.apache.org/xsd/maven-4.0.0.xsd")> <modelVersion>4.0.0</modelVersion>

<groupId>br.com.fiap</groupId> <artifactId>banco</artifactId> <version>1.0-SNAPSHOT</version> <packaging>jar</packaging>

<name>banco</name> <url>[http://maven.apache.org](http://maven.apache.org)</url>

<properties> <project.build.sourceEncoding>UTF- 8</project.build.sourceEncoding> </properties>

<dependencies> <dependency> <groupId>junit</groupId>

<artifactId>junit</artifactId> <version>3.8.1</version> <scope>test</scope> </dependency> </dependencies> </project> Código-fonte 1 – Configuração inicial do arquivo pom.xml

Fonte: Elaborado pelo autor (2024)

As principais seções desse arquivo são:

- modelVersion: Define a versão do modelo de projeto do Maven utilizado no arquivo. A versão 4.0.0 é a mais atual e comumente utilizada.
- groupId: Identifica unicamente o grupo ou organização do projeto.
- artifactId: É o identificador único do artefato (projeto) dentro do grupo.
- version: Especifica a versão atual do artefato (projeto) dentro do repositório Maven.
- packaging: Indica o tipo de empacotamento do projeto, como jar, war, ou pom.
- name: Nome do projeto.
- url: URL do projeto.
- properties: Define propriedades do projeto, como codificação de caracteres.
- dependencies: Lista as dependências do projeto, incluindo o groupId, artifactId e version das bibliotecas utilizadas. No projeto, está sendo adicionada a dependência do JUnit para testes unitários. Agora chegou a hora de ver a mágica acontecer! Vamos adicionar o driver do
banco de dados no nosso projeto! Para isso, dentro das tags <dependencies></dependencies>, adicione a dependência do driver do banco Oracle.

<dependency> <groupId>com.oracle.database.jdbc</groupId> <artifactId>ojdbc8</artifactId> <version>23.2.0.0</version> </dependency>

Código-fonte 2 – Dependência do driver do Oracle

Fonte: Elaborado pelo autor (2024)

O arquivo completo pode ser visto aqui.

<project xmlns="[http://maven.apache.org/POM/4.0.0"](http://maven.apache.org/POM/4.0.0") xmlns:xsi="[http://www.w3.org/2001/XMLSchema-instance"](http://www.w3.org/2001/XMLSchema-instance") xsi:schemaLocation="[http://maven.apache.org/POM/4.0.0](http://maven.apache.org/POM/4.0.0) [http://maven.apache.org/xsd/maven-4.0.0.xsd"](http://maven.apache.org/xsd/maven-4.0.0.xsd")> <modelVersion>4.0.0</modelVersion>

<groupId>br.com.fiap</groupId> <artifactId>banco</artifactId> <version>1.0-SNAPSHOT</version> <packaging>jar</packaging>

<name>banco</name> <url>[http://maven.apache.org](http://maven.apache.org)</url>

<properties>

<project.build.sourceEncoding>UTF- 8</project.build.sourceEncoding> </properties>

<dependencies> <dependency> <groupId>junit</groupId> <artifactId>junit</artifactId> <version>3.8.1</version> <scope>test</scope> </dependency> <dependency> <groupId>com.oracle.database.jdbc</groupId> <artifactId>ojdbc8</artifactId> <version>23.2.0.0</version> </dependency> </dependencies> </project>

Código-fonte 3 – Arquivo pom.xml completo

Fonte: Elaborado pelo autor (2024)

Após adicionar a dependência, salve o arquivo e clique no botão para atualizar as dependências, que está à direita no IntelliJ IDEA.

Figura 6 – Botão para atualizar as dependências do projeto Maven

Fonte: Elaborado pelo autor (2024)

Se tudo ocorrer conforme o esperado, será possível visualizar o driver do banco que o Maven baixou e adicionou ao projeto na seção "External Libraries".

Figura 7 – Driver do banco de dados Oracle no projeto

Fonte: Elaborado pelo autor (2024)

Maravilha! Agora estamos prontos para começar a desenvolver o projeto! Mas antes de começar, você pode estar se perguntando, onde posso encontrar as versões do driver Oracle? Dependendo da versão do Java e do banco de dados, pode ser necessário fazer ajustes no ArtifactId e na Version. Podemos verificar as opções disponíveis em [https://www.oracle.com/database/technologies/maven-](https://www.oracle.com/database/technologies/maven-) central-guide.html.

Figura 8 – Versões do driver do banco de dados Oracle disponíveis

Fonte: Elaborado pelo autor (2024)

### 1.3 Conectando no banco

O primeiro passo é realizar a conexão com o banco de dados utilizando o Java. Uma conexão aberta com o banco de dados é representada pela classe java.sql.Connection e é essencial para a execução de queries no banco de dados. Mas antes de realizar a conexão, precisamos de algumas informações, como a string de conexão com o banco de dados, usuário e senha para acessar o banco. Uma string de conexão é um texto formatado de maneira padronizada para um banco de dados específico, que contém informações como *tipo do banco de dados*, *local do servidor, número da porta* e, em alguns casos, *usuário* e *senha*. Para o banco de dados Oracle, a string de conexão necessária para estabelecer a conexão com o banco de dados segue esta sintaxe: jdbc:oracle:thin:@HOST:PORTA:SID.

Portanto, para acessar o banco de dados oracle da FIAP, a nossa string de conexão será: jdbc:oracle:thin:@oracle.fiap.com.br:1521:orcl.

A classe responsável por permitir o uso do driver para estabelecer a conexão é a classe DriverManager, que também faz parte do pacote java.sql. O método necessário para estabelecer a conexão é o getConnection. Este método solicita como argumentos uma string de conexão, seguida pelas credenciais, nome de usuário e senha do banco de dados. Vamos ao exemplo! Na classe que foi criada junto do projeto, “App.java”, dentro do método main, vamos obter uma conexão com o banco de dados. package br.com.fiap; import java.sql.Connection; import java.sql.DriverManager; import java.sql.SQLException; public class App { public static void main( String[] args ) { try { Connection conexao = DriverManager.getConnection("jdbc:oracle:thin:@oracle.fiap.co

m.br:1521:orcl", "usuario","senha");
System.out.println("Conexão realizada!"); } catch (SQLException e) { System.err.println(e.getMessage()); } } } Código-fonte 4 – Obtendo uma conexão com o banco de dados

Fonte: Elaborado pelo autor (2024)

Foi necessário implementar tratamento de exceções porque ao conectar-se a um banco de dados podem ocorrer várias situações imprevistas, como credenciais incorretas, servidor inacessível, ou problemas na própria string de conexão. Portanto, envolvemos a chamada do método getConnection com um bloco try-catch. No Java,

há uma classe específica para exceções relacionadas a operações SQL, chamada SQLException. Vamos ao teste!

Figura 9 – Resultado de sucesso na execução do programa que obtém uma conexão com o banco

Fonte: Elaborado pelo autor (2024)

Se ocorrer algum erro durante a tentativa de conexão, uma mensagem será exibida para informar sobre o problema. Neste exemplo, a mensagem indica que o nome de usuário ou a senha são inválidos. Neste caso, você deve corrigir o problema ajustando as credenciais de acesso.

Figura 10 – Resultado de erro na execução do programa que obtém uma conexão com o banco

Fonte: Elaborado pelo autor (2024)

Parabéns! Conseguimos conectar com o banco de dados!

Vamos dar um passo adiante na evolução do nosso sistema. Imagine todas as operações que nossa aplicação precisa realizar no banco de dados: cadastro, busca, atualização, exclusão, entre outras. Essas operações podem envolver diferentes entidades, como produtos, clientes, filmes, notas fiscais e assim por diante. Em todas essas situações, uma conexão com o banco de dados é essencial. No entanto, surge um problema: a duplicação de código. Cada vez que precisamos realizar uma operação no banco, acabamos repetindo o código de conexão, o que não é eficiente nem sustentável. Além disso, se por acaso alguma informação da conexão mudar, como a String de Conexão, enfrentaremos um grande desafio para localizar todos os pontos no código que precisam ser ajustados. Isso pode resultar em um trabalho árduo e propenso a erros. Por essa razão, vamos desenvolver uma classe que centralizará a obtenção de uma conexão com o banco de dados. Dessa forma, todas as outras classes que necessitarem de acesso ao banco de dados simplesmente solicitarão essa conexão a essa classe central. Daremos o nome dessa classe de “ConnectionFactory” (Fábrica de Conexões), que é um padrão de projeto frequentemente utilizado em aplicações que interagem com banco de dados. Essa classe será responsável por criar e gerenciar conexões com o banco de dados de forma eficiente e segura. Vamos criar essa classe dentro do pacote “br.com.fiap.factory”. Essa classe terá três constantes, que serão as informações da String de Conexão, usuário e senha, além do método getConnection() que retorna uma conexão.

package br.com.fiap.factory;

import java.sql.Connection; import java.sql.DriverManager; import java.sql.SQLException;

### public class ConnectionFactory {

private static final String URL = "jdbc:oracle:thin:@oracle.fiap.com.br:1521:orcl"; private static final String USUARIO = "usuario"; private static final String SENHA = "senha";

// Método para obter uma conexão com o banco de dados public static Connection getConnection() throws SQLException { return DriverManager.getConnection(URL, USUARIO, SENHA); }

}

Código-fonte 5 – Implementação da ConnectionFactory

Fonte: Elaborado pelo autor (2024)

No método getConnection(), existe uma palavra-chave diferente: static. Isso significa que o método é estático. Com isso, podemos chamá-lo diretamente usando o nome da classe ConnectionFactory, sem precisar criar um objeto dela. Isso simplifica a obtenção de uma conexão com o banco de dados em qualquer parte do código, pois

não precisamos criar uma instância da classe ConnectionFactory toda vez que quisermos uma conexão. Vamos ver isso na prática! Ajuste a classe App, para obter uma conexão através da fábrica de conexões.

package br.com.fiap;

import br.com.fiap.factory.ConnectionFactory; import java.sql.Connection; import java.sql.SQLException;

public class App { public static void main( String[] args ) { try { Connection conexao = ConnectionFactory.getConnection(); System.out.println("Conexão realizada!"); } catch (SQLException e) { System.err.println(e.getMessage()); } } }

Código-fonte 6 – Utilizando a ConnectionFactorypara obter uma conexão com o banco de dados

Fonte: Elaborado pelo autor (2024)

Perfeito! Agora em qualquer ponto do projeto que necessite de uma conexão com o banco de dados, basta chamar o método getConnection da classe ConnectionFactory.

### 1.4 Preparando o terreno

Agora que compreendemos como estabelecer a conexão entre o Java e o Banco de Dados Oracle, precisamos de uma tabela que possibilite a execução das operações do CRUD (Create, Read, Update e Delete), ou seja, cadastrar, pesquisar, atualizar e remover registros. A tabela de exemplo que iremos utilizar será uma tabela de produtos, denominada tb_produto, projetada para armazenar informações fundamentais sobre os produtos em um sistema de gerenciamento de comércio eletrônico. Cada entrada na tabela representa um produto individual, identificado pelo código cd_produto. Além disso, a tabela contém campos como nm_produto para o nome do produto, ds_produto para uma descrição detalhada, vl_produto para o preço do produto e nr_estoque para a quantidade disponível em estoque. O modelo relacional pode ser visto na figura a seguir.

Figura 11 – Tabela para armazenar produtos de um e-commerce

Fonte: Elaborado pelo autor (2024)

Para gerar os valores da chave primária, utilizaremos uma sequência (sequence). Abaixo apresentamos o comando DDL para criar a tabela e a sequência no banco de dados:

CREATE SEQUENCE seq_produto START WITH 1 INCREMENT BY 1;

CREATE TABLE tb_produto ( cd_produto NUMBER(5) PRIMARY KEY, nm_produto VARCHAR2(50) NOT NULL, ds_produto VARCHAR2(200), vl_produto NUMBER(10, 2), nr_estoque NUMBER(5) );

Código-fonte 7 – Comandos para gerar a tabela e sequência no banco de dados

Fonte: Elaborado pelo autor (2024)

Para configurar tudo, utilize o SQL Developer para executar os comandos necessários e preparar a tabela para ser manipulada pelo Java.

Figura 12 – Execução dos comandos para criar a tabela e sequence

Fonte: Elaborado pelo autor (2024)

### 1.5 Inserindo dados no banco com o Java

O JDBC, por meio da conexão estabelecida, é capaz de executar os comandos SQL comuns que conhecemos, tais como inserções (INSERT), seleções (SELECT), atualizações (UPDATE), exclusões (DELETE) e outros. Assim, o primeiro passo consiste em criar o comando SQL para inserir um produto na tabela do banco de dados.

INSERT INTO tb_produto (cd_produto, nm_produto, ds_produto, vl_produto, nr_estoque) VALUES (seq_produto.nextval, 'Camiseta Branca', 'Camiseta de Algodão', 10.99, 100) Código-fonte 8 – Comando SQL para inserir um produto na tabela

Fonte: Elaborado pelo autor (2024)

Inclusive, ao ser executado no SQLDeveloper, esse comando registrará os dados na tabela! Ou seja, todos os comandos que você aprendeu em banco de dados podem ser executados no Java com o JDBC. Agora, vamos criar uma classe no pacote "br.com.fiap.view" chamada "CadastroProdutoView", que deve conter o método principal (main) e será responsável por inserir um registro na tabela de produtos. Dentro do método main, iremos criar um objeto do tipo Statement utilizando a conexão com o banco de dados. Este objeto possui o método executeUpdate, o qual é capaz de executar comandos que alteram dados no banco de dados, como INSERT, UPDATE e DELETE.

package br.com.fiap.view; import br.com.fiap.factory.ConnectionFactory; import java.sql.Connection; import java.sql.SQLException; import java.sql.Statement; public class CadastroProdutoView { public static void main(String[] args) { try { Connection conexao = ConnectionFactory.getConnection(); Statement stm = conexao.createStatement(); stm.executeUpdate("INSERT INTO tb_produto (cd_produto, nm_produto, ds_produto, vl_produto, nr_estoque) VALUES (seq_produto.nextval, 'Camiseta Branca', 'Camiseta de Algodão', 10.99, 100)"); System.out.println("Produto cadastrado!"); stm.close(); conexao.close(); } catch (SQLException e) { System.err.println(e.getMessage()); } } } Código-fonte 9 – Classe que insere um registro na tabela de produtos no banco de dados

Fonte: Elaborado pelo autor (2024)

Ao final, perceba que utilizamos o método close para fechar os recursos abertos, tanto o objeto Statement quanto a conexão com o banco de dados. Bora testar! Depois que o programa é executado com sucesso, teremos o primeiro registro na tabela, inserido pelo Java!

Figura 13 – Dados gravados na tabela TB_PRODUTO

Fonte: Elaborado pelo autor (2024)

Vamos melhorar o nosso código! Implementamos o cadastro na classe main, mas precisamos evoluir o código, por enquanto, o nosso insert está cadastrando valores fixos e não é possível reaproveitar o código, caso seja necessário cadastrar outro produto.

### 1.5 Evoluindo o projeto!

Para aprimorar nosso projeto e enriquecer nosso conhecimento em desenvolvimento de sistemas, é fundamental conhecer os padrões de projeto. Design patterns, ou padrões de projeto, são soluções reutilizáveis para problemas comuns que surgem durante o desenvolvimento de software. Representando as melhores práticas desenvolvidas ao longo do tempo por desenvolvedores experientes, esses padrões oferecem uma abordagem sistemática para resolver desafios recorrentes de design de software. Essas soluções consolidadas permitem que os desenvolvedores lidem com uma variedade de problemas, desde a criação de interfaces de usuário intuitivas até o gerenciamento eficiente de dados e a organização do código de maneira modular e reutilizável. Em essência, padrões de projetos fornecem um conjunto de diretrizes

testadas e aprovadas, capacitando os desenvolvedores a criarem sistemas mais robustos, flexíveis e fáceis de manter. Nós já implementamos um padrão de projeto! Lembra da classe ConnectionFactory, que cria as conexões com o banco de dados? Uma Connection Factory é um padrão de projeto que cuida da criação de objetos de conexão com o banco de dados. Sua principal função é ocultar os detalhes complexos envolvidos na criação e configuração dessas conexões, oferecendo uma interface simplificada para o restante do código da aplicação solicitar e receber conexões sem precisar entender os detalhes específicos de implementação. Além disso, ela pode administrar vários aspectos da conexão com o banco de dados, como a URL de conexão, as credenciais de autenticação, as propriedades de conexão e até mesmo o pool de conexões, visando promover modularidade, reutilização de código e a manutenção mais fácil do sistema. O próximo padrão de projeto que vamos implementar para aprimorar nosso sistema é o DAO (Data Access Object). O padrão DAO é como um intermediário entre nossa aplicação e a fonte de dados, como um banco de dados. Ele ajuda a manter as coisas organizadas, isolando a lógica de acesso aos dados em classes separadas. Essas classes fornecem métodos simples para interagir com os dados, como adicionar, recuperar, atualizar ou excluir registros (CRUD). Basicamente, o DAO nos permite acessar os dados de maneira fácil e consistente em toda a aplicação. Isso significa que, se precisarmos mudar a forma como os dados são armazenados, como mudar de um banco de dados relacional para um banco de dados NoSQL, por exemplo, podemos fazer isso sem afetar o resto da nossa aplicação. O padrão DAO nos ajuda a manter nosso código organizado, modular e fácil de manter, separando as preocupações relacionadas ao acesso aos dados das preocupações relacionadas à lógica de negócios. Vamos criar um DAO para a tabela de Produtos. Normalmente, cada tabela tem sua própria classe DAO específica. A classe ProdutoDao conterá os métodos do CRUD, e os métodos para cadastrar e atualizar precisarão receber os dados do produto. Já o método de pesquisa precisa retornar os dados do produto. Para que isso

seja possível, vamos implementar uma classe Produto, com atributos para armazenar os valores dos campos da tabela de Produtos, facilitando assim esse processo. Para deixar o código organizado, vamos criar um novo pacote “br.com.fiap.model”. E dentro desse pacote, iremos implementar a classe Produto com todos os atributos, construtores e getters e setters.

package br.com.fiap.model;

public class Produto { private Long codigo; private String nome; private String descricao; private Double valor; private Integer estoque;

public Produto(Long codigo, String nome, String descricao, Double valor, Integer estoque) { this.codigo = codigo; this.nome = nome; this.descricao = descricao; this.valor = valor; this.estoque = estoque; }

public Produto(String nome, String descricao, Double valor, Integer estoque) { this.nome = nome;

this.descricao = descricao; this.valor = valor; this.estoque = estoque; }

public Produto() { }

public Long getCodigo() { return codigo; }

public void setCodigo(Long codigo) { this.codigo = codigo; }

public String getNome() { return nome; }

public void setNome(String nome) { this.nome = nome; }

public String getDescricao() { return descricao;

}

public void setDescricao(String descricao) { this.descricao = descricao; }

public Double getValor() { return valor; }

public void setValor(Double valor) { this.valor = valor; }

public Integer getEstoque() { return estoque; }

public void setEstoque(Integer estoque) { this.estoque = estoque; } }

Código-fonte 10 – Classe que representa um Produto no sistema

Fonte: Elaborado pelo autor (2024)

Foram implementados três construtores, o padrão, com todos os atributos, e um que possui todos os atributos menos o código, já que para cadastrar um produto o código não é necessário.

O próximo passo é criar a classe ProdutoDao, com os métodos do CRUD. Como vimos no exemplo do cadastro de produto, para realizar essa ação (ou qualquer outra) é necessário ter uma conexão com o banco de dados. Portanto, vamos definir um atributo na Dao para armazenar a conexão, permitindo que ela seja utilizada em todos os métodos da classe.

package br.com.fiap.dao;

import br.com.fiap.model.Produto; import java.sql.Connection; import java.util.List;

### public class ProdutoDao {

private Connection conexao;

### public void cadastrar(Produto produto){

}

public Produto pesquisar(long codigo){ return null; }

public List<Produto> listar(){ return null; }

### public void atualizar(Produto produto){

}

### public void remover(long codigo){

}

}

Código-fonte 11 – Classe ProdutoDao, com as assinaturas dos métodos

Fonte: Elaborado pelo autor (2024)

Por enquanto, apenas as assinaturas dos métodos foram definidas na classe, sem nenhuma implementação. Agora, vamos implementar um método de cada vez!

### 1.5.1 Cadastrando um Produto

Nós já fizemos isso anteriormente! Porém, os valores estavam fixos. Vamos ajustar o código para que os valores que serão inseridos no banco sejam os valores do objeto produto, que é recebido como parâmetro do método.

package br.com.fiap.dao;

import br.com.fiap.factory.ConnectionFactory; import br.com.fiap.model.Produto; import java.sql.Connection; import java.sql.SQLException; import java.sql.Statement; import java.util.List;

### public class ProdutoDao {

private Connection conexao;

public ProdutoDao() throws SQLException { conexao = ConnectionFactory.getConnection(); }

public void cadastrar(Produto produto) throws SQLException { Statement stm = conexao.createStatement(); stm.executeUpdate("INSERT INTO tb_produto (cd_produto, nm_produto, ds_produto, vl_produto, nr_estoque) VALUES (seq_produto.nextval,' " + produto.getNome() + " ', ' " + produto.getDescricao() + " ' ," + produto.getValor() + "," + produto.getValor() + ")"); }

public void fecharConexao() throws SQLException { conexao.close(); } //... }

Código-fonte 12 – Implementação do método cadastrar do ProdutoDao

Fonte: Elaborado pelo autor (2024)

Observe que, embora o atributo Connection esteja presente na classe, é necessário inicializar esse objeto para que ele possa ser utilizado. Podemos fazer isso dentro do método cadastrar, porém, como esse objeto será utilizado por todos os outros métodos, todos eles também precisariam instanciar a conexão. Então, para resolver isso, a conexão foi instanciada dentro do construtor da classe. Dessa forma, quando o objeto ProdutoDao for instanciado, a conexão também será. Na implementação do método cadastrar, o comando INSERT utilizou os dados do objeto produto, que foi concatenado na query. Outro detalhe importante é que, como estamos concatenando Strings para adicionar os parâmetros, foi necessário colocar aspas simples, para definir os textos que serão gravados na tabela. Como os métodos createStatement e executeUpdate podem lançar a exception SQLException, nós propagamos essa exceção, colocando throws na assinatura do método. Assim, quem chamar o método cadastrar poderá tratar essa exception da forma apropriada. No método cadastrar, não fechamos a conexão com o banco de dados. Isso ocorreu porque, se alguém usasse novamente o mesmo objeto para cadastrar ou realizar outra ação, isso resultaria em um erro devido à conexão com o banco estar fechada. Para evitar isso, implementamos um método adicional para fechar a conexão quando o Dao não for mais utilizado. Vamos ajustar a classe de teste, CadastroProdutoView para utilizar o ProdutoDao.

package br.com.fiap.view;

import br.com.fiap.dao.ProdutoDao; import br.com.fiap.model.Produto; import java.sql.SQLException;

### public class CadastroProdutoView {

public static void main(String[] args) { try { ProdutoDao dao = new ProdutoDao(); Produto produto = new Produto("Calça Jeans", "Calça Jeans azul", 50.0, 10); dao.cadastrar(produto); dao.fecharConexao(); System.out.println("Produto cadastrado!"); } catch (SQLException e) { System.err.println(e.getMessage()); } } }

Código-fonte 13 – Ajuste na classe de teste para utilizar o ProdutoDao para realizar o cadastro

Fonte: Elaborado pelo autor (2024)

Se você está empolgado porque tudo está funcionando, tenho uma notícia não muito agradável: estamos fazendo da maneira errada!

“Por que está errado se funciona?”, alguém poderia se perguntar. Porque, dentre outras coisas, o uso de Statements dá margem para um dos ataques mais visto no ambiente cibernético: o SQL Injection. O SQL Injection basicamente consiste na digitação de códigos maliciosos em campos desprotegidos, fazendo o banco de dados executar tarefas tão graves quanto um select que retorne os dados de todos os usuários ou um drop que acabe com os dados da empresa. Para evitar esse ataque, vamos substituir o uso de Statements pelo uso da classe PreparedStatement, que fornece uma maneira mais segura e eficiente de executar consultas parametrizadas em bancos de dados. Enquanto Statement é usado para consultas estáticas, PreparedStatement é pré-compilado, permitindo a execução rápida de consultas repetidas e protegendo contra injeção de SQL, assim vamos aumentar o desempenho e segurança do nosso projeto.

public void cadastrar(Produto produto) throws SQLException { PreparedStatement stm = conexao.prepareStatement("INSERT INTO tb_produto (cd_produto, nm_produto, ds_produto, vl_produto, nr_estoque) VALUES (seq_produto.nextval, ?, ?, ?, ?)"); stm.setString(1, produto.getNome()); stm.setString(2, produto.getDescricao()); stm.setDouble(3, produto.getValor()); stm.setInt(4, produto.getEstoque()); stm.executeUpdate(); }

Código-fonte 14 – Ajuste no método de cadastro, para utilizar PreparedStatement

Fonte: Elaborado pelo autor (2024)

Através da conexão, obtemos um objeto do tipo PreparedStatement, e diferente do Statement, esse método recebe a query. Essa é uma instrução SQL parametrizada, no qual os valores dos parâmetros são representados por pontos de interrogação (?). Para inserir valores nos parâmetros da query, utilizamos os métodos setX(posição, valor), no qual X é o tipo de dado do parâmetro, a posição é a posição da interrogação na query e o valor é o dado que será inserido no comando SQL. No exemplo, os valores do objeto produto são atribuídos aos parâmetros da instrução SQL usando os métodos setString(), setDouble() e setInt(), que correspondem aos tipos de dados dos campos na tabela do banco de dados. Finamente, depois da query estiver totalmente pronta, chamamos o método executeUpdate() para executar a query no banco de dados. Teste novamente o cadastro! Agora sim, sucesso total.

### 1.5.2 Pesquisando um Produto

Continuando o CRUD, vamos implementar o R, que representa a leitura. Vamos criar um método para pesquisar um produto pelo código. Este método, além de lançar a exceção SQLException, semelhante ao método de cadastro, pode ter uma lógica para lançar uma exceção específica quando um código inexistente do produto for informado. Isso permite que quem chamou o método possa lidar com a situação adequadamente e exibir uma mensagem apropriada. Vamos criar uma exceção denominada "EntidadeNaoEncontradaException" para lidar com essa situação. Essa exceção poderá ser utilizada em outras classes DAOs, como ClienteDao, PedidoDao, entre outras. Por isso que possui um nome genérico, ao invés de ser “ProdutoNaoEncontradoException”.

package br.com.fiap.exception;

public class EntidadeNaoEcontradaException extends Exception{

public EntidadeNaoEcontradaException() { }

public EntidadeNaoEcontradaException(String message) { super(message); } }

Código-fonte 15 – Exception para quando não existir o registro no banco de dados

Fonte: Elaborado pelo autor (2024)

Com a exceção pronta, é hora de implementar o método. Para isso, vamos criar um PreparedStatement com o comando SQL de pesquisa. Depois de configurar o PreparedStatement com o código do produto a ser pesquisado, iremos utilizar o método executeQuery, que executa a consulta de pesquisa e retorna um objeto do tipo ResultSet. O ResultSet é responsável por representar o conjunto de resultados de uma consulta SQL, possibilitando a iteração sobre esses resultados e a recuperação dos dados. Ao manter um cursor que percorre as linhas retornadas pela consulta, ele oferece métodos como getString(), getInt(), getDouble(), entre outros, para acessar os valores das colunas. Para avançar para a próxima linha de resultados, é necessário chamar o método next(), que move o cursor para a próxima linha do ResultSet e retorna um valor booleano indicando se há ou não mais registros disponíveis.

public Produto pesquisar(long codigo) throws SQLException, EntidadeNaoEcontradaException { PreparedStatement stm = conexao.prepareStatement("SELECT * FROM tb_produto WHERE cd_produto = ?"); stm.setLong(1, codigo); ResultSet result = stm.executeQuery(); if (!result.next()) throw new EntidadeNaoEcontradaException("Produto não encontrado"); Long id = result.getLong("cd_produto"); String nome = result.getString("nm_produto"); String descricao = result.getString("ds_produto"); double valor = result.getDouble("vl_produto"); int estoque = result.getInt("nr_estoque"); return new Produto(id, nome, descricao, valor, estoque); } Código-fonte 16 – Método de pesquisa de produto por código

Fonte: Elaborado pelo autor (2024)

Observe que o if tenta avançar o cursor do ResultSet para o próximo registro. Caso não haja registro no retorno da consulta, a exceção EntidadeNaoEncontradaException será lançada, encerrando o método. Se houver um próximo registro, recuperamos os dados de cada coluna da tabela usando métodos como getX(coluna), onde X é o tipo de dado e "coluna" é o nome da coluna na tabela. Por fim, um objeto do tipo Produto é instanciado com os dados recuperados e retornado. Vamos implementar uma nova classe de teste, a “PesquisaProdutoPorIdView”, que será criada dentro do pacote br.com.fiap.view package br.com.fiap.view;

import br.com.fiap.dao.ProdutoDao; import br.com.fiap.exception.EntidadeNaoEcontradaException; import br.com.fiap.model.Produto; import java.sql.SQLException;

### public class PesquisaProdutoPorIdView {

public static void main(String[] args) { try { ProdutoDao dao = new ProdutoDao(); Produto produto = dao.pesquisar(1); System.out.println(produto.getCodigo()+ " " + produto.getNome() + ", " + produto.getDescricao()); System.out.println("R$ " + produto.getValor() + ", " + produto.getEstoque()); dao.fecharConexao(); } catch (SQLException e) { System.err.println(e.getMessage()); } catch (EntidadeNaoEcontradaException e) { System.err.println("Codigo não existe na tabela"); } } }

Código-fonte 17 – Classe de teste para a pesquisa de produto por código

Fonte: Elaborado pelo autor (2024)

O código inicia criando uma instância da classe ProdutoDao, que serve como ponte para a interação com o banco de dados. Com essa instância, ele executa o método pesquisar, passando 1 como parâmetro, que representa o identificador único (PK) de um produto no banco de dados. Caso esse produto exista, seus detalhes — como código, nome, descrição, preço e estoque — são exibidos no console. Após a operação, é feita a chamada ao método fecharConexao() para terminar a conexão com o banco. Para lidar com erros, o código utiliza um bloco try-catch que captura

duas exceções específicas: SQLException, indicando falhas na comunicação com o banco, e EntidadeNaoEcontradaException, indicando que o produto buscado não foi encontrado. Ambas as situações resultam na exibição de mensagens de erro apropriadas. Agora iremos implementar a listagem de todos os produtos cadastrados no banco de dados.

public List<Produto> listar() throws SQLException { PreparedStatement stm = conexao.prepareStatement("SELECT * FROM tb_produto"); ResultSet result = stm.executeQuery(); List<Produto> lista = new ArrayList<>(); while (result.next()){ Long id = result.getLong("cd_produto"); String nome = result.getString("nm_produto"); String descricao = result.getString("ds_produto"); double valor = result.getDouble("vl_produto"); int estoque = result.getInt("nr_estoque"); lista.add(new Produto(id, nome, descricao, valor, estoque)); } return lista; }

Código-fonte 18 – Método para listar todos os produtos cadastrados

Fonte: Elaborado pelo autor (2024)

Analisando o método, primeiro, criamos um PreparedStatement para executar uma consulta SQL que seleciona todas as colunas da tabela tb_produto. Ao executar essa consulta, obtemos um ResultSet, que é um conjunto de resultados contendo os dados de cada produto. Em seguida, enquanto houver produtos no ResultSet (isto é, enquanto result.next() for verdadeiro), o método lê os dados de cada produto (como ID, nome, descrição, valor e quantidade em estoque) e cria um novo objeto Produto com esses dados. Esse objeto é adicionado a uma lista de produtos. Ao final do processo, a lista completa de produtos é retornada. Agora só falta a classe para testar o método de listagem, completando assim cinquenta porcento (50%) do CRUD. package br.com.fiap.view;

import br.com.fiap.dao.ProdutoDao; import br.com.fiap.model.Produto; import java.sql.SQLException; import java.util.List;

### public class PesquisaProdutoPorIdView {

public static void main(String[] args) { try { ProdutoDao dao = new ProdutoDao(); List<Produto> produtos = dao.listar(); for (Produto produto : produtos) { System.out.println(produto.getCodigo() + " " + produto.getNome() + ", " + produto.getDescricao() + ", R$ " + produto.getValor() + ", " + produto.getEstoque());

} dao.fecharConexao(); } catch (SQLException e) { System.err.println(e.getMessage()); } }

}

Código-fonte 19 – Classe para testar o método de listagem de todos os produtos cadastrados

Fonte: Elaborado pelo autor (2024)

Primeiro, criamos uma instância de ProdutoDao e invocamos o método listar, para retornar uma lista de Produto contendo informações de todos os produtos no banco de dados. Em seguida, percorremos essa lista (foreach), imprimindo detalhes de cada produto, como código, nome, descrição, valor e estoque, na saída padrão (console). Após listar todos os produtos, fechamos a conexão com o banco de dados. Se ocorrer um erro de SQL durante esse processo, o programa captura a exceção SQLException e imprime a mensagem de erro no console. O nosso código funciona perfeitamente! Mas como um desenvolvedor experiente que você já é, provavelmente notou que há duplicidade no trecho de código responsável por extrair dados do ResultSet e montar o objeto Produto, tanto no método de busca por código quanto no de listagem. Para otimizar nosso código e eliminar essa redundância, a proposta é implementar um método privado que processe o ResultSet, extraindo os dados necessários e construindo o objeto Produto. Dessa forma, simplificamos a manutenção do código ao centralizar a lógica de criação do objeto Produto em um único local. Vamos implementar o método parseProduto, que recebe como argumento o ResultSet e retorna um objeto do tipo Produto.

private Produto parseProduto(ResultSet result) throws SQLException { Long id = result.getLong("cd_produto"); String nome = result.getString("nm_produto"); String descricao = result.getString("ds_produto"); double valor = result.getDouble("vl_produto"); int estoque = result.getInt("nr_estoque"); return new Produto(id, nome, descricao, valor, estoque); }

Código-fonte 20 – Método que extrai os dados do ResultSet e retorna o objeto Produto

Fonte: Elaborado pelo autor (2024)

Agora, para finalizar, vamos ajustar os métodos para utilizarem o novo método. Veja como o código ficou mais limpo e elegante.

public Produto pesquisar(long codigo) throws SQLException, EntidadeNaoEcontradaException { PreparedStatement stm = conexao.prepareStatement("SELECT * FROM tb_produto WHERE cd_produto = ?"); stm.setLong(1, codigo); ResultSet result = stm.executeQuery(); if (!result.next()) throw new EntidadeNaoEcontradaException("Produto não encontrado");

return parseProduto(result); }

public List<Produto> listar() throws SQLException { PreparedStatement stm = conexao.prepareStatement("SELECT * FROM tb_produto"); ResultSet result = stm.executeQuery(); List<Produto> lista = new ArrayList<>(); while (result.next()){ lista.add(parseProduto(result)); } return lista; }

Código-fonte 21 – Métodos de pesquisas utilizando o novo método para extrair os dados do ResultSet

Fonte: Elaborado pelo autor (2024)

Como modificamos o código, precisamos testar novamente as duas funções de pesquisa. Bora!

### 1.5.3 Atualizando um Produto

Se você entendeu o processo até agora, fazer a atualização será simples, pois é praticamente a mesma abordagem dos outros comandos SQL que já executamos. Primeiro, vamos criar a consulta de atualização e, em seguida, definir os parâmetros na consulta com os valores contidos no objeto Produto. Por fim, basta executar o comando no banco de dados.

public void atualizar(Produto produto) throws SQLException { PreparedStatement stm = conexao.prepareStatement("UPDATE tb_produto SET nm_produto = ?, ds_produto = ?, vl_produto = ?, nr_estoque = ? where cd_produto = ?"); stm.setString(1, produto.getNome()); stm.setString(2, produto.getDescricao()); stm.setDouble(3, produto.getValor()); stm.setInt(4, produto.getEstoque()); stm.setLong(5, produto.getCodigo()); stm.executeUpdate(); }

Código-fonte 22 – Método para atualizar o produto no banco de dados Elaborado pelo autor (2024)

Este método atualizar recebe um objeto Produto como parâmetro e executa uma operação de atualização no banco de dados. Primeiro, é preparada uma instrução SQL de atualização com o comando UPDATE, especificando as colunas que serão modificadas e os parâmetros que serão atualizados, não podemos esquecer de adicionar a clausura Where para identificar o produto que será modificado. Em seguida, os valores do objeto Produto são definidos como parâmetros na instrução usando os métodos setX(posição, valor), onde X é o tipo de dado do parâmetro, “posição” é a posição da interrogação (?) no comando e o “valor” é o valor que o parâmetro terá. Por fim, o método executeUpdate() é chamado para executar a atualização no banco de dados. Vamos criar uma classe para testar o método de atualização.

package br.com.fiap.view;

import br.com.fiap.dao.ProdutoDao; import br.com.fiap.exception.EntidadeNaoEcontradaException; import br.com.fiap.model.Produto; import java.sql.SQLException;

### public class AtualizacaoProdutoView {

public static void main(String[] args) { try { ProdutoDao dao = new ProdutoDao(); Produto produto = dao.pesquisar(1); produto.setNome("Camisa Polo"); produto.setDescricao("Camisa Polo Azul"); produto.setEstoque(10); produto.setValor(50.0); dao.atualizar(produto); dao.fecharConexao(); System.out.println("Produto atualizado!"); } catch (SQLException e) { System.err.println(e.getMessage()); } catch (EntidadeNaoEcontradaException e) { System.err.println("Produto não encontrado");

} } }

Código-fonte 23 – Classe para testar o método de atualização do produto no banco de dados

Fonte: Elaborado pelo autor (2024)

Dentro do método main, criamos uma instância do ProdutoDao. Em seguida, realizamos uma pesquisa no banco de dados para encontrar um produto com o código 1, armazenando o resultado na variável "produto". Após isso, atualizamos os atributos do objeto "produto" com novos valores, como nome, descrição, estoque e valor. Então, chamamos o método de atualização do ProdutoDao, passando o objeto "produto" como parâmetro para realizar a atualização no banco de dados. Se a operação for bem-sucedida, uma mensagem de "Produto atualizado!" é exibida. No caso de uma SQLException ou se o produto não for encontrado, as exceções são tratadas e mensagens de erro apropriadas são exibidas. Por fim, a conexão com o banco de dados é fechada Fácil! Bora para o último método do CRUD, a remoção do produto.

### 1.5.4 Removendo um Produto

Vamos implementar a remoção de um produto através da chave primária. public void remover(long codigo) throws SQLException, EntidadeNaoEcontradaException { PreparedStatement stm = conexao.prepareStatement("DELETE from tb_produto where cd_produto = ?"); stm.setLong(1, codigo); int linha = stm.executeUpdate(); if (linha == 0)

throw new EntidadeNaoEcontradaException("Produto não encontrado para ser removido"); }

Código-fonte 24 – Método de remoção de um produto pela chave primária

Fonte: Elaborado pelo autor (2024)

O método remover recebe como parâmetro o código do produto a ser removido para executar uma operação de exclusão no banco de dados. Primeiro, é preparada uma instrução SQL de remoção com o comando DELETE, especificando a tabela e o parâmetro que será utilizado na cláusula WHERE, para identificar o produto a ser removido. Nunca faça um DELETE sem o WHERE! O valor do código do produto é definido como parâmetro na instrução usando o método setLong(). Em seguida, o método executeUpdate() é chamado para executar a exclusão no banco de dados, esse método retorna o número de linhas afetadas. Se nenhuma linha for removida (linha == 0), significa que o produto não foi encontrado no banco de dados e, portanto, uma exceção EntidadeNaoEncontradaException é lançada com uma mensagem indicando que o produto não foi encontrado para ser removido. Para finalizar o nosso CRUD, iremos implementar a classe de teste.

package br.com.fiap.view;

import br.com.fiap.dao.ProdutoDao; import br.com.fiap.exception.EntidadeNaoEcontradaException; import br.com.fiap.model.Produto;

import java.sql.SQLException;

### public class RemocaoProdutoView {

public static void main(String[] args) { try { ProdutoDao dao = new ProdutoDao(); dao.remover(1); dao.fecharConexao(); System.out.println("Produto Removido!"); } catch (SQLException e) { System.err.println(e.getMessage()); } catch (EntidadeNaoEcontradaException e) { System.err.println("Produto não encontrado"); } } }

Código-fonte 25 – Classe de teste do método de remoção de um produto pela chave primária

Fonte: Elaborado pelo autor (2024)

Esta classe de teste possui o método main, e dentro desse método instanciamos um ProdutoDao. Em seguida, chamamos o método de remoção do ProdutoDao, informando o código do produto a ser removido. Se a operação for bem-sucedida, uma mensagem de "Produto Removido!" é exibida. Caso contrário, se ocorrer uma SQLException ou se o produto não for encontrado, as exceções são tratadas e as mensagens de erro apropriadas seráo exibidas. Para finalizar, fechamos a conexão com o banco de dados. Sucesso total! Finalizamos o CRUD para o Produto.

Você deve ter notado que a classe ProdutoDao possui uma estrutura básica implementada para executar as operações do CRUD. Se precisarmos criar outro Dao para uma nova tabela, como ClienteDao ou PedidoDao, podemos reutilizar essa mesma estrutura, fazendo ajustes nos objetos passados como argumento dos métodos, nos comandos SQL e nos parâmetros desses comandos.

### 2 AO INFINITO E ALÉM!

Nosso estudo de Java passou por muitas etapas diferentes, e agora temos condições de reunir tudo o que aprendemos em um só projeto! Vamos melhorar nossa experiência de CRUD (Create, Read, Update, Delete) com Java e Oracle ao criarmos uma interface texto que nos permita explorar tudo o que criamos. O objetivo é permitir que o usuário possa escolher as opções do CRUD e inserir as informações no banco de dados. A interface será como na figura:

Figura 14 – Menu para interação com o usuário

Fonte: Elaborado pelo autor (2024)

### Vamos ao código!

package br.com.fiap.view;

import br.com.fiap.dao.ProdutoDao; import br.com.fiap.exception.EntidadeNaoEcontradaException; import br.com.fiap.model.Produto;

import java.sql.SQLException; import java.util.List; import java.util.Scanner;

### public class ProdutoView {

public static void main(String[] args) { Scanner scanner = new Scanner(System.in); ProdutoDao dao; System.out.println("Bem vindo ao FIAP Store!"); try { dao = new ProdutoDao(); int escolha; do { System.out.println("Escolha uma opção: \n1-Cadastrar \n2-Pesquisar por Código \n3-Listar \n4- Atualizar \n5-Remover \n0-Sair"); escolha = scanner.nextInt();

### switch (escolha) {

case 1: cadastrar(scanner, dao); break; case 2: pesquisarProduto(scanner, dao); break; case 3: listar(dao); break; case 4: atualizar(scanner, dao); break; case 5: removerProduto(scanner, dao); break; case 0: System.out.println("Saindo..."); break; default: System.out.println("Opção inválida! Tente novamente."); } } while (escolha != 0); dao.fecharConexao(); } catch (SQLException e) {

System.err.println("Erro ao conectar ao banco de dados: " + e.getMessage()); } }

private static void cadastrar(Scanner scanner, ProdutoDao dao) { System.out.println("Digite o nome do produto:"); String nome = scanner.next() + scanner.nextLine(); System.out.println("Digite a descrição do produto:"); String descricao = scanner.next() + scanner.nextLine(); System.out.println("Digite o valor do produto:"); double valor = scanner.nextDouble(); System.out.println("Digite o estoque do produto:"); int estoque = scanner.nextInt();

Produto novoProduto = new Produto(nome, descricao, valor, estoque); try { dao.cadastrar(novoProduto); System.out.println("Produto cadastrado com sucesso!"); } catch (SQLException e) {

System.err.println("Erro ao cadastrar produto: " + e.getMessage()); } }

private static void pesquisarProduto(Scanner scanner, ProdutoDao dao) { System.out.println("Digite o código do produto:"); long codigo = scanner.nextLong();

try { Produto produto = dao.pesquisar(codigo); System.out.println("Produto encontrado:"); System.out.println(produto.getCodigo() + " - " + produto.getNome() + ", " + produto.getDescricao() + ", R$" + produto.getValor() + " -Estoque: " + produto.getEstoque() ); } catch (SQLException | EntidadeNaoEcontradaException e) { System.err.println("Erro ao pesquisar produto: " + e.getMessage()); } }

private static void listar(ProdutoDao dao) { try { List<Produto> produtos = dao.listar();

System.out.println("Lista de produtos:"); for (Produto produto : produtos) { System.out.println(produto.getCodigo() + " -" + produto.getNome() + ", " + produto.getDescricao() + ", R$" + produto.getValor() + "-Estoque: " + produto.getEstoque() ); } } catch (SQLException e) { System.err.println("Erro ao listar produtos: " + e.getMessage()); } }

private static void atualizar(Scanner scanner, ProdutoDao dao) { System.out.println("Digite o código do produto que deseja atualizar:"); long codigo = scanner.nextLong(); try { Produto produto = dao.pesquisar(codigo); System.out.println("Digite o novo nome do produto:"); String nome = scanner.next() + scanner.nextLine(); System.out.println("Digite a nova descrição do produto:"); String descricao = scanner.next() + scanner.nextLine();

System.out.println("Digite o novo valor do produto:"); double valor = scanner.nextDouble(); System.out.println("Digite o novo estoque do produto:"); int estoque = scanner.nextInt();

produto.setNome(nome); produto.setDescricao(descricao); produto.setValor(valor); produto.setEstoque(estoque);

dao.atualizar(produto); System.out.println("Produto atualizado com sucesso!"); } catch (SQLException | EntidadeNaoEcontradaException e) { System.err.println("Erro ao atualizar produto: " + e.getMessage()); } }

private static void removerProduto(Scanner scanner, ProdutoDao dao) { System.out.println("Digite o código do produto que deseja remover:"); long codigo = scanner.nextLong();

try { dao.remover(codigo); System.out.println("Produto removido com sucesso!"); } catch (SQLException | EntidadeNaoEcontradaException e) { System.err.println("Erro ao remover produto: " + e.getMessage()); } } }

Código-fonte 26 – Menu para interagir com o usuário e permitir o CRUD do produto

Fonte: Elaborado pelo autor (2024)

O código é um pouco extenso, mas se olhar com cuidado, poderá ver que existe um método main e outros métodos que são chamados no método main, para separar e deixar organizado o nosso código. Vamos ver cada método da classe “ProdutoView” em detalhes. O método main inicia a execução do programa. Começa instanciando um objeto Scanner para receber entrada do usuário. Em seguida, instancia um objeto ProdutoDao dentro de um bloco try-catch para lidar com possíveis exceções de conexão com o banco de dados. Dentro de um loop do-while, o programa exibe o menu de opções para o usuário escolher. Dependendo da escolha do usuário, o programa chama um dos métodos de operação do CRUD ou sai do programa. Após o término do loop, o programa fecha a conexão com o banco de dados. O método cadastrar permite ao usuário cadastrar um novo produto. Primeiro solicita ao usuário que insira o nome, descrição, valor e estoque do produto, e em seguida, cria um objeto Produto com as informações fornecidas pelo usuário e chama o método cadastrar do ProdutoDao, para registrar o produto no banco de dados. Se ocorrer uma exceção durante o cadastro, uma mensagem de erro é exibida.

Pesquisar por código, este método permite ao usuário pesquisar um produto pelo seu código. Primeiro solicita ao usuário que insira o código do produto e, em seguida, chama o método pesquisar do ProdutoDao para obter as informações do produto com o código fornecido. Se o produto for encontrado, exibe suas informações. Se não for encontrado ou ocorrer uma exceção, exibe uma mensagem de erro. O método listar, exibe todos os produtos cadastrados no banco de dados. Chamando o método listar do ProdutoDao para obter uma lista de todos os produtos. Em seguida, percorre a lista e exibe as informações de cada produto. Caso ocorra uma exceção durante a listagem, uma mensagem de erro é exibida. O método atualizar permite ao usuário atualizar as informações de um produto existente. Solicita ao usuário o código do produto a ser atualizado e chama o método pesquisar do ProdutoDao, para obter as informações do produto com o código fornecido. Pede ao usuário que insira as novas informações para o produto (nome, descrição, valor e estoque), atualiza as informações do produto no objeto Produto e chama o método atualizar do ProdutoDao, para atualizar o produto no banco de dados. Se ocorrer uma exceção durante a atualização, exibe uma mensagem de erro. O método remover permite ao usuário remover um produto pelo seu código. Solicita ao usuário que insira o código do produto a ser removido e chama o método remover do ProdutoDao para remover o produto do banco de dados. Se o produto não for encontrado ou ocorrer uma exceção durante a remoção, exibe uma mensagem de erro. Esses métodos trabalham juntos para fornecer uma interface interativa para o usuário gerenciar produtos no banco de dados. Cada método executa uma operação específica do CRUD e lida com exceções de forma apropriada para garantir uma boa experiência ao usuário. Concluímos a implementação básica da aplicação! No entanto, há muitas maneiras de aprimorá-la. Você pode adicionar mais funcionalidades ao ProdutoDao, como pesquisar produtos por diferentes campos, como preço ou nome. Além disso, seria útil implementar tratamentos de erro para lidar com entradas inválidas do usuário. Continue praticando e expanda a aplicação criando classes para manipular dados em outras tabelas no Java. Quanto mais você pratica, mais habilidades desenvolve!

### REFERÊNCIAS

ANICHE, Mauricio. **Orientação a Objetos e SOLID para Ninjas: Projetando Classes** **Flexíveis**. São Paulo: Casa do Código, 2018. BLOCH, Joshua. **Java Efetivo: As Melhores Práticas Para a Plataforma Java**. São Paulo: Pearson, 2019. COLHO, Alex. **Java com Orientação a Objetos**. Rio de Janeiro: Ciência Moderna,

2012. DEITEL P, DEITEL H. **Java Como Programar.** 10ª ed. Pearson, 2016. HORSTMANN, Cay; CORNELL, Gary. Core **Java. Volume I-Fundamentos. 8.ed.** São Paulo: Pearson 2009. LEITE, Thiago; **Orientação a Objetos: Aprenda seus Conceitos e suas** **Aplicabilidades de Forma Efetiva.** São Paulo: Casa do Código, 2020. SIERRA, Kathy; BATES, Bert. **Use a cabeça! Java**. Rio de Janeiro: Alta Books, 2010 SCHILDT, Herbert. **Java: A Referência Completa**. São Paulo: Pearson, 2019. TURINI, Rodrigo. **Java 9 Interativo, Reativo e Modularizado**. São Paulo: Casa do Código, 2017.