### Estudo de API

## AGORA SIM, UM FULL STACK

# ESTUDO DE API

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Botão para atualizar as dependências do projeto Maven........................ 10

Figura 2 – Novas dependências adicionadas ao projeto.......................................... 11

Figura 3 – Tabela para armazenar produtos de um e-commerce............................. 13

Figura 4 – Execução dos comandos para criar a tabela e sequence....................... 14

Figura 5 – Estrutura do projeto com a camada de acesso a dados implementada.. 23

Figura 6 – Estrutura do projeto atualizada................................................................ 27

Figura 7 – Requisição para cadastrar um Produto.................................................... 32

Figura 8 – Resposta enviada pela API após o cadastro........................................... 33

Figura 9 – Cabeçalho da resposta............................................................................ 33

Figura 10 – Requisição para listar todos os produtos............................................... 34

Figura 11 – Resposta da listagem de produtos......................................................... 35

Figura 12 – Requisição para pesquisar um produto pelo código.............................. 37

Figura 13 – Resposta da pesquisa, quando o código existe..................................... 37

Figura 14 – Request e Response da pesquisa, quando o código não existe........... 38

Figura 15 – Request para atualizar um produto de código 43.................................. 42

Figura 16– Resposta da atualização realizada com sucesso................................... 42

Figura 17 – Tentativa de atualização de um produto que não existe no banco de

dados......................................................................................................................... 43

Figura 18 – Requisição para remover um produto.................................................... 44

Figura 19 – Resposta após a remoção do produto ter sido realizada com sucesso. 45

Figura 20 – Pesquisando o produto para validar a sua remoção.............................. 45

Figura 21 – Tentativa de remoção de um produto que não existe no banco de dados

.................................................................................................................................. 45

Figura 22 – Requisição para atualizar a descrição e estoque de um produto.......... 48

Figura 23 – Resposta após atualizar o produto de forma parcial.............................. 48

Figura 24 – Requisição para atualizar parte do produto com o método PUT........... 49

Figura 25 – Log de erro na atualização do produto.................................................. 49

Figura 26 – Requisição para pesquisar um produto por parte do nome................... 52

Figura 27 – Resposta da pesquisa por parte do nome do produto........................... 52

### LISTA DE CÓDIGOS-FONTE

Código-fonte 1 - Arquivo pom.xml, com as dependências do banco e json............. 10
Código-fonte 2 – Classe responsável por obter conexões com o banco de dados.. 12 Código-fonte 3 – Comandos para gerar a tabela e sequência no banco de dados.. 14
Código-fonte 4 – Classe Produto.............................................................................. 17
Código-fonte 5 – Classe ProdutoDao........................................................................ 22
Código-fonte 6 – Classe EntidadeNaoEncontradaException.................................... 22
Código-fonte 7 – Classe Main configurada para scanear o pacote
br.com.fiap.resource.................................................................................................. 26
Código-fonte 8 – Estrutura inicial da classe ProdutoResource................................. 28
Código-fonte 9 – Exemplo de um JSON que representa um Produto...................... 30
Código-fonte 10 – Endpoint POST, para cadastrar um produto............................... 31
Código-fonte 11 – Exemplo de um JSON para cadastrar um Produto..................... 32
Código-fonte 12 – Endpoint para listar todos os produtos........................................ 34
Código-fonte 13 – Endpoint para pesquisar um produto pelo código....................... 36
Código-fonte 14 – Implementação completa do ProdutoResource até o momento.. 40
Código-fonte 15 – Implementação do método PUT.................................................. 41
Código-fonte 16 – Implementação do método DELETE........................................... 43
Código-fonte 17 – Implementação do método PATCH............................................. 47
Código-fonte 18 – Implementação da pesquisa por parte do nome do Produto....... 50
Código-fonte 19 – Implementação do endpoint de pesquisa por parte do nome do
Produto...................................................................................................................... 51
Código-fonte 20 – Implementação da classe CadastroProdutoDto.......................... 56
Código-fonte 21 – Ajuste no endpoint de cadastro do produto................................. 57
Código-fonte 22 – Dependência do ModelMapper.................................................... 58
Código-fonte 23 – Endpoint de cadastro com DTO.................................................. 59
Código-fonte 24 – Classe DetalhesProdutoDto........................................................ 61
Código-fonte 25 – Ajuste no endpoint para retornar o DTO ao invés do produto..... 62
Código-fonte 26 – Classe DTO que define os atributos do Produto que podem ser
atualizados................................................................................................................ 64
Código-fonte 27 – Endpoints de atualização utilizando os DTOs............................. 66
Código-fonte 28 – Pesquisa por id retornando o DTO.............................................. 67
Código-fonte 29 – Listagem e pesquisa por nome retornando uma lista de DTO.... 68
Código-fonte 30 – Código completo da classe ProdutoResouce.............................. 74

### SUMÁRIO

1 ESTUDO DE API.................................................................................................... 5

1.1 Configurando o projeto........................................................................................ 5
1.2 Implementando o acesso ao banco de dados..................................................... 11
2 IMPLEMENTAÇÃO DOS ENDPOINTS DA API..................................................... 24
3 PADRÃO DE PROJETO DTO................................................................................ 54
REFERÊNCIAS......................................................................................................... 76

### 1 ESTUDO DE API

O que é uma API RESTful? Uma API (Application Programming Interface) RESTful é um serviço web que utiliza os princípios REST (Representational State Transfer) para permitir a comunicação entre sistemas de forma simples e escalável. REST é uma arquitetura que se baseia em um conjunto de restrições que, quando aplicadas corretamente, oferecem vários benefícios, como:

- Simplicidade: uso de métodos HTTP padrão, como GET, POST, PUT e DELETE;
- Escalabilidade: a arquitetura é desenhada para operar eficientemente em uma grande rede, como a Internet;
- Independência: a interface é independente da linguagem de implementação e da plataforma. Visão Geral do JAX-RS e Jersey JAX-RS (Java API for RESTful Web Services) é uma especificação Java que
fornece suporte para a criação de serviços RESTful. Ele simplifica o desenvolvimento de APIs ao permitir o uso de anotações para expor métodos Java como recursos web. Jersey é uma implementação de referência da especificação JAX-RS. Ele facilita a criação de serviços RESTful, oferecendo uma série de funcionalidades adicionais e integração com outras tecnologias do ecossistema Java.

### 1.1 Configurando o projeto

Demos os primeiros passos para criar nosso projeto utilizando o IntelliJ IDEA com o Maven, para gerenciar nossas dependências, o Jersey como implementação da especificação JAX-RS e o Grizzly como servidor embutido. Analisamos detalhadamente cada componente do projeto, compreendendo a função de cada biblioteca e como elas se integram para formar a base da nossa API RESTful.

Essa fundação sólida nos preparou para avançar na implementação dos recursos REST, garantindo um entendimento completo do ambiente e das ferramentas que estamos utilizando. Agora, vamos prosseguir com a configuração do nosso projeto. Para que nossa aplicação possa acessar o banco de dados, precisamos adicionar o driver correspondente. Nesse caso, usaremos o banco de dados Oracle. Para isso, vamos editar o arquivo pom.xml, que é o principal arquivo de configuração do Maven, e adicionar a dependência do driver JDBC do Oracle. Além disso, vamos aproveitar para ativar a dependência jersey-media-json-binding, que permite que nossa aplicação converta automaticamente objetos Java para JSON e vice-versa. Isso é essencial para que as respostas das nossas APIs sejam formatadas em JSON e para que possamos processar requisições JSON com facilidade. Adicione dependência do driver do banco de dados e retire o comentário que envolve a dependência do jersey-media-json-binding, isso dentro da tag <dependencies>: <project xmlns="[http://maven.apache.org/POM/4.0.0"](http://maven.apache.org/POM/4.0.0") xmlns:xsi="[http://www.w3.org/2001/XMLSchema-instance"](http://www.w3.org/2001/XMLSchema-instance") xsi:schemaLocation="[http://maven.apache.org/POM/4.0.0](http://maven.apache.org/POM/4.0.0) [http://maven.apache.org/maven-v4_0_0.xsd"](http://maven.apache.org/maven-v4_0_0.xsd")>

<modelVersion>4.0.0</modelVersion>

<groupId>org.example</groupId> <artifactId>fiap-api</artifactId> <packaging>jar</packaging> <version>1.0-SNAPSHOT</version> <name>fiap-api</name>

<dependencyManagement>

<dependencies> <dependency> <groupId>org.glassfish.jersey</groupId> <artifactId>jersey-bom</artifactId> <version>${jersey.version}</version> <type>pom</type> <scope>import</scope> </dependency> </dependencies> </dependencyManagement>

<dependencies> <dependency> <groupId>org.glassfish.jersey.containers</groupId> <artifactId>jersey-container-grizzly2-http</artifactId> </dependency> <dependency> <groupId>org.glassfish.jersey.inject</groupId> <artifactId>jersey-hk2</artifactId> </dependency>

<dependency> <groupId>org.glassfish.jersey.media</groupId> <artifactId>jersey-media-json-binding</artifactId> </dependency>

<dependency> <groupId>com.oracle.database.jdbc</groupId> <artifactId>ojdbc8</artifactId> <version>23.2.0.0</version> </dependency>

<dependency> <groupId>org.junit.jupiter</groupId> <artifactId>junit-jupiter</artifactId> <version>${junit-jupiter.version}</version> <scope>test</scope> </dependency> </dependencies>

<build> <plugins> <plugin> <groupId>org.apache.maven.plugins</groupId> <artifactId>maven-compiler-plugin</artifactId> <version>3.8.1</version> <inherited>true</inherited> <configuration> <source>1.8</source> <target>1.8</target> </configuration> </plugin>

<plugin> <groupId>org.codehaus.mojo</groupId> <artifactId>exec-maven-plugin</artifactId> <version>1.2.1</version> <executions> <execution> <goals> <goal>java</goal> </goals> </execution> </executions> <configuration> <mainClass>org.example.Main</mainClass> </configuration> </plugin> <plugin> <!-- Surefire support for JUnit-5 --> <groupId>org.apache.maven.plugins</groupId> <artifactId>maven-surefire-plugin</artifactId> <version>3.2.1</version> </plugin> </plugins> </build>

<properties> <jersey.version>4.0.0-M1</jersey.version>

<junit-jupiter.version>5.10.1</junit-jupiter.version> <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding> <surefire.mvn.plugin.version>3.2.1</surefire.mvn.plugin.version> </properties> </project> Código-fonte 1 - Arquivo pom.xml, com as dependências do banco e json.

Fonte: Elaborado pelo Autor (2024)

Após ajustar as dependências do projeto, clique no botão para atualizar o projeto Maven (M com símbolo de atualizar, presente no canto superior direito do pom.xml). Isso fará com que o Maven baixe e configure as novas dependências.

Figura 1 – Botão para atualizar as dependências do projeto Maven.

Fonte: Elaborado pelo Autor (2024)

Se tudo correu bem, as novas dependências foram adicionadas ao projeto. Você pode verificar isso em "External Libraries", onde devem aparecer as dependências do driver do banco de dados e do JSON, conforme ilustrado abaixo:

Figura 2 – Novas dependências adicionadas ao projeto.

Fonte: Elaborado pelo Autor (2024)

### 1.2 Implementando o acesso ao banco de dados

Para que nossa API funcione corretamente, precisamos, primeiramente, implementar a camada de acesso ao banco de dados. Essa camada é crucial, pois os endpoints da API dependem diretamente dela para cadastrar, remover, consultar e atualizar dados no banco de dados. O primeiro passo será implementar a classe responsável por obter uma conexão com o banco de dados. Vamos desenvolver a fábrica de conexões,

conhecida como Connection Factory. Essa classe será implementada dentro do pacote br.com.fiap.factory.

package br.com.fiap.factory;

import java.sql.Connection; import java.sql.DriverManager; import java.sql.SQLException;

### public class ConnectionFactory {

private static final String URL = "jdbc:oracle:thin:@oracle.fiap.com.br:1521:orcl"; private static final String USUARIO = "usuario"; private static final String SENHA = "senha";

// Método para obter uma conexão com o banco de dados public static Connection getConnection() throws SQLException { return DriverManager.getConnection(URL, USUARIO, SENHA); }

} Código-fonte 2 – Classe responsável por obter conexões com o banco de dados.

Fonte: Elaborado pelo Autor (2024)

Para que a classe funcione corretamente, você deve ajustar as constantes “USUARIO” e “SENHA” de acordo com suas credenciais de acesso ao banco de

dados Oracle. Se estiver utilizando seu próprio banco de dados em vez do banco da FIAP, também será necessário ajustar a URL de conexão. Para exemplificar a criação da nossa API, utilizaremos uma tabela de produtos. Imagine que estamos desenvolvendo um e-commerce ou loja virtual onde empresas podem cadastrar seus produtos para venda. Cada produto terá atributos como identificador, nome, descrição, valor e quantidade em estoque. Essa tabela de produtos será essencial para gerenciar o catálogo de itens disponíveis, permitindo que os clientes visualizem os produtos, façam compras e que os administradores mantenham o inventário atualizado. O modelo relacional pode ser visto na figura a seguir:

Figura 3 – Tabela para armazenar produtos de um e-commerce.

Fonte: Elaborado pelo Autor (2024)

Para gerar os valores da chave primária, utilizaremos uma sequência (sequence). Abaixo, apresentamos o comando DDL para criar a tabela e a sequência no banco de dados: CREATE SEQUENCE seq_produto START WITH 1 INCREMENT BY 1;

CREATE TABLE tb_produto ( cd_produto NUMBER(5) PRIMARY KEY, nm_produto VARCHAR2(50) NOT NULL, ds_produto VARCHAR2(200),

vl_produto NUMBER(10, 2), nr_estoque NUMBER(5) ); Código-fonte 3 – Comandos para gerar a tabela e sequência no banco de dados.

Fonte: Elaborado pelo autor (2024)

Para configurar tudo, utilize o SQL Developer para executar os comandos necessários e preparar a tabela para ser manipulada pelo Java.

Figura 4 – Execução dos comandos para criar a tabela e sequence.

Fonte: Elaborado pelo autor (2024)

Agora que temos a tabela de produtos, precisamos criar a classe Produto para representar um produto dessa tabela em nosso código. A classe Produto será responsável por encapsular todos os atributos de um produto, como identificador, nome, descrição, valor e quantidade em estoque. Essa classe atuará como uma entidade que espelha a estrutura da tabela no banco de dados, facilitando a

manipulação e o transporte dos dados entre a camada de acesso ao banco e os endpoints da API. Dentro do pacote “br.com.fiap.model”, implemente a classe Produto, conforme o código a seguir:

package br.com.fiap.model;

public class Produto { private Long codigo; private String nome; private String descricao; private Double valor; private Integer estoque;

public Produto(Long codigo, String nome, String descricao, Double valor, Integer estoque) { this.codigo = codigo; this.nome = nome; this.descricao = descricao; this.valor = valor; this.estoque = estoque; }

public Produto(String nome, String descricao, Double valor, Integer estoque) { this.nome = nome; this.descricao = descricao;

this.valor = valor; this.estoque = estoque; }

public Produto() { }

public Long getCodigo() { return codigo; }

public void setCodigo(Long codigo) { this.codigo = codigo; }

public String getNome() { return nome; }

public void setNome(String nome) { this.nome = nome; }

public String getDescricao() { return descricao; }

public void setDescricao(String descricao) { this.descricao = descricao; }

public Double getValor() { return valor; }

public void setValor(Double valor) { this.valor = valor; }

public Integer getEstoque() { return estoque; }

public void setEstoque(Integer estoque) { this.estoque = estoque; } } Código-fonte 4 – Classe Produto.

Fonte: Elaborado pelo autor (2024)

A camada de acesso ao banco de dados, muitas vezes chamada de DAO (Data Access Object), é responsável por encapsular toda a lógica de interação com o banco de dados. Isso inclui operações como inserções, atualizações, exclusões e

consultas. Ao centralizar essa lógica em uma camada separada, conseguimos um código mais organizado e fácil de manter. Para implementar essa camada, começamos criando classes e métodos que representem as operações necessárias no banco de dados. Essas classes irão utilizar o driver JDBC do banco de dados Oracle que configuramos anteriormente. Cada método na classe DAO será responsável por uma operação específica, como recuperar todos os registros de uma tabela, buscar um registro por ID, ou inserir um novo registro. Crie um pacote chamado “br.com.fiap.dao” e adicione a classe ProdutoDao. Dentro dessa classe, vamos implementar os métodos do CRUD.

package br.com.fiap.dao;

import br.com.fiap.exception.EntidadeNaoEcontradaException; import br.com.fiap.factory.ConnectionFactory; import br.com.fiap.model.Produto;

import java.sql.Connection; import java.sql.PreparedStatement; import java.sql.ResultSet; import java.sql.SQLException; import java.util.ArrayList; import java.util.List;

### public class ProdutoDao {

private Connection conexao;

public ProdutoDao() throws SQLException { conexao = ConnectionFactory.getConnection(); }

public void cadastrar(Produto produto) throws SQLException { PreparedStatement stm = conexao.prepareStatement("INSERT INTO tb_produto (cd_produto, nm_produto, ds_produto, vl_produto, nr_estoque) VALUES (seq_produto.nextval, ?, ?, ?, ?)", new String[] {"cd_produto"}); stm.setString(1, produto.getNome()); stm.setString(2, produto.getDescricao()); stm.setDouble(3, produto.getValor()); stm.setInt(4, produto.getEstoque()); stm.executeUpdate();

ResultSet generatedKeys = stm.getGeneratedKeys(); if (generatedKeys.next()) produto.setCodigo(generatedKeys.getLong(1));

}

public void fecharConexao() throws SQLException { conexao.close(); }

public Produto pesquisar(long codigo) throws SQLException, EntidadeNaoEcontradaException {

PreparedStatement stm = conexao.prepareStatement("SELECT * FROM tb_produto WHERE cd_produto = ?"); stm.setLong(1, codigo); ResultSet result = stm.executeQuery(); if (!result.next()) throw new EntidadeNaoEcontradaException("Produto não encontrado"); Long id = result.getLong("cd_produto"); String nome = result.getString("nm_produto"); String descricao = result.getString("ds_produto"); double valor = result.getDouble("vl_produto"); int estoque = result.getInt("nr_estoque"); return new Produto(id, nome, descricao, valor, estoque); }

public List<Produto> listar() throws SQLException { PreparedStatement stm = conexao.prepareStatement("SELECT * FROM tb_produto"); ResultSet result = stm.executeQuery(); List<Produto> lista = new ArrayList<>(); while (result.next()){ Long id = result.getLong("cd_produto"); String nome = result.getString("nm_produto"); String descricao = result.getString("ds_produto"); double valor = result.getDouble("vl_produto"); int estoque = result.getInt("nr_estoque");

lista.add(new Produto(id, nome, descricao, valor, estoque)); } return lista; }

public void atualizar(Produto produto) throws SQLException, EntidadeNaoEcontradaException { PreparedStatement stm = conexao.prepareStatement("UPDATE tb_produto SET nm_produto = ?, ds_produto = ?, vl_produto = ?, nr_estoque = ? where cd_produto = ?"); stm.setString(1, produto.getNome()); stm.setString(2, produto.getDescricao()); stm.setDouble(3, produto.getValor()); stm.setInt(4, produto.getEstoque()); stm.setLong(5, produto.getCodigo()); int linha = stm.executeUpdate(); if (linha == 0) throw new EntidadeNaoEcontradaException("Produto não encontrado para ser atualizado"); }

public void remover(long codigo) throws SQLException, EntidadeNaoEcontradaException { PreparedStatement stm = conexao.prepareStatement("DELETE from tb_produto where cd_produto = ?"); stm.setLong(1, codigo);

int linha = stm.executeUpdate(); if (linha == 0) throw new EntidadeNaoEcontradaException("Produto não encontrado para ser removido"); }

} Código-fonte 5 – Classe ProdutoDao.

Fonte: Elaborado pelo autor (2024)

As operações de consulta por ID, atualização e remoção podem lançar uma exceção caso o ID informado não exista no banco de dados. Portanto, precisamos implementar a classe EntidadeNaoEncontradaException dentro do pacote br.com.fiap.exception. package br.com.fiap.exception;

### public class EntidadeNaoEcontradaException extends Exception{

public EntidadeNaoEcontradaException() { }

public EntidadeNaoEcontradaException(String message) { super(message); } } Código-fonte 6 – Classe EntidadeNaoEncontradaException.

Fonte: Elaborado pelo autor (2024)

Com isso, concluímos a camada de acesso a dados da nossa aplicação e estamos prontos para começar a implementar os endpoints da nossa API. A estrutura do projeto deve estar conforme imagem a seguir:

Figura 5 – Estrutura do projeto com a camada de acesso a dados implementada.

Fonte: Elaborado pelo autor (2024)

### 2 IMPLEMENTAÇÃO DOS ENDPOINTS DA API

Agora que concluímos a camada de acesso a dados, podemos começar a implementar os endpoints da nossa API. Esses endpoints são responsáveis por receber as requisições HTTP, interagir com a camada de acesso a dados e retornar as respostas apropriadas aos clientes. Vamos implementar o resource para a entidade Produto. Primeiro, crie um novo pacote chamado br.com.fiap.resource, onde iremos colocar nossos recursos RESTful. Dentro do pacote br.com.fiap.resource, crie uma classe chamada ProdutoResource. Essa classe será responsável por expor os endpoints para manipulação dos produtos. Antes de continuar, precisamos realizar um pequeno ajuste no projeto, especificamente na classe Main que foi criada junto com o projeto. Dentro dessa classe, existe o método startServer() com o seguinte trecho de código: final ResourceConfig rc = new ResourceConfig().packages("org.example");. Esse código configura o Jersey para escanear o pacote especificado em busca de classes anotadas como recursos RESTful. Como vamos utilizar o pacote br.com.fiap.resource para definir as classes que expõem os endpoints, precisamos ajustar a configuração para incluir esse pacote. Já que não utilizaremos o pacote org.example, podemos substituí-lo pelo pacote correto e mover a classe Main para o pacote br.com.fiap. A outra classe criada junto com o projeto, MyResource.java, pode ser excluída. Implementação da classe Main:

package org.example;

import org.glassfish.grizzly.http.server.HttpServer; import org.glassfish.jersey.grizzly2.httpserver.GrizzlyHttpServerFactory; import org.glassfish.jersey.server.ResourceConfig;

import java.io.IOException; import java.net.URI;

/**

* Main class. * */ public class Main { // Base URI the Grizzly HTTP server will listen on public static final String BASE_URI = "[http://localhost:8080/"](http://localhost:8080/"); /**
* Starts Grizzly HTTP server exposing JAX-RS resources defined in this
application.

* @return Grizzly HTTP server. */ public static HttpServer startServer() { // create a resource config that scans for JAX-RS resources and providers // in org.example package final ResourceConfig rc = new
ResourceConfig().packages("br.com.fiap.resource");

// create and start a new instance of grizzly http server // exposing the Jersey application at BASE_URI return GrizzlyHttpServerFactory.createHttpServer(URI.create(BASE_URI), rc); }

/**

* Main method.
* @param args
* @throws IOException */ public static void main(String[] args) throws IOException { final HttpServer server = startServer(); System.out.println(String.format("Jersey app started with endpoints available at
" + "%s%nHit Ctrl-C to stop it...", BASE_URI)); System.in.read(); server.stop(); } } Código-fonte 7 – Classe Main configurada para scanear o pacote br.com.fiap.resource.

Fonte: Elaborado pelo autor (2024)

### A estrutura atualizada do projeto será:

Figura 6 – Estrutura do projeto atualizada.

Fonte: Elaborado pelo autor (2024)

### 2.1 ProdutoResource

Vamos implementar a classe responsável pelos endpoints. Começaremos pela estrutura base:

package br.com.fiap.resource; import br.com.fiap.dao.ProdutoDao; import jakarta.ws.rs.*;

import jakarta.ws.rs.core.*; import java.sql.SQLException;

@Path("produtos") @Consumes(MediaType.APPLICATION_JSON) @Produces(MediaType.APPLICATION_JSON) public class ProdutoResource {

private ProdutoDao produtoDao;

public ProdutoResource() throws SQLException { produtoDao = new ProdutoDao(); } } Código-fonte 8 – Estrutura inicial da classe ProdutoResource.

Fonte: Elaborado pelo autor (2024)

A anotação @Path("produtos") indica que essa classe é um recurso RESTful e define a URI base para todos os endpoints definidos nessa classe. Isso significa que qualquer requisição para a URI /produtos será tratada por essa classe. As anotações @Consumes(MediaType.APPLICATION_JSON) e @Produces(MediaType.APPLICATION_JSON) especificam que os métodos dessa classe consomem e produzem JSON. Em outras palavras, esaa classe pode receber dados em formato JSON e retornará respostas em formato JSON. Essas anotações

são importantes para garantir que a comunicação entre o cliente e o servidor esteja no formato esperado. Dentro da classe ProdutoResource, há uma declaração de um objeto ProdutoDao. Esse objeto é responsável por realizar operações de acesso ao banco de dados relacionadas aos produtos. A utilização do DAO (Data Access Object) ajuda a manter a lógica de acesso a dados separada da lógica de negócios, promovendo uma melhor organização e manutenção do código. O construtor public ProdutoResource() throws SQLException é chamado quando uma instância da classe ProdutoResource é criada. Dentro desse construtor, uma nova instância de ProdutoDao é inicializada. A cláusula throws SQLException indica que esse construtor pode lançar uma exceção do tipo SQLException, que deve ser tratada pelo código que cria instâncias de ProdutoResource. Essa abordagem garante que qualquer problema ao inicializar a conexão com o banco de dados seja tratado adequadamente. Mencionamos que nossa API consome e produz JSON, mas o que isso significa exatamente? JSON (JavaScript Object Notation) é um formato amplamente utilizado para a troca de dados. É fácil de ler e escrever para humanos, além de ser fácil de analisar e gerar para máquinas. Simples e leve, JSON utiliza uma estrutura de chave-valor para representar dados. Cada par chave-valor é separado por dois pontos (:) e os diferentes pares são separados por vírgulas. Essa simplicidade facilita tanto a leitura quanto a escrita. Objetos são representados por chaves ({}), onde cada chave é uma string e está associada a um valor. Os valores podem ser strings, números, booleanos, arrays ou outros objetos. Já os Arrays são representados por colchetes ([]) e contêm uma lista de valores que podem ser de qualquer tipo permitido pelo JSON (strings, números, booleanos, objetos ou outros arrays). JSON suporta os seguintes tipos de dados:

- Strings: sequências de caracteres, escritas entre aspas duplas;
- Números: incluem inteiros e decimais;

- Booleanos: true ou false;
- Null: representa um valor nulo;
- Objetos: estruturas de chave-valor;
- Arrays: listas ordenadas de valores.
Embora JSON seja derivado da linguagem JavaScript, ele é independente de linguagem e pode ser usado com praticamente qualquer linguagem de programação moderna, incluindo Java, Python, C# e muitas outras. Isso é excelente, pois as APIs, que conectam diferentes sistemas, podem se comunicar independentemente da linguagem em que foram criadas. Vamos para um exemplo: { "id": 1, "nome": "Produto ABC", "descricao": "Descrição do Produto ABC", "preco": 19.99, "quantidadeEmEstoque": 50 } Código-fonte 9 – Exemplo de um JSON que representa um Produto.

Fonte: Elaborado pelo autor (2024)

Nesse exemplo, temos um objeto com cinco pares chave-valor, onde as chaves são id, nome, descricao, preco, e quantidadeEmEstoque, cada uma associada ao seu respectivo valor. Em resumo, JSON é uma forma eficiente e simples de representar e trocar dados entre sistemas, facilitando a comunicação em aplicações web e serviços de API.

### 2.1.1 POST

Agora que entendemos o que é o JSON, vamos implementar o primeiro endpoint, ou seja, um método que atende a uma requisição. O método de cadastro será o primeiro:

@POST public Response cadastrar(Produto produto, @Context UriInfo uriInfo) throws SQLException { produtoDao.cadastrar(produto); UriBuilder uri = uriInfo.getAbsolutePathBuilder(); uri.path(String.valueOf(produto.getCodigo())); return Response.created(uri.build()).entity(produto).build(); } Código-fonte 10 – Endpoint POST, para cadastrar um produto.

Fonte: Elaborado pelo autor (2024)

O método cadastrar é anotado com @POST, indicando que responde a requisições HTTP POST, usadas geralmente para criar recursos. Esse método aceita dois parâmetros: um objeto Produto, que representa os dados do produto a ser cadastrado, e um objeto UriInfo injetado com a anotação @Context, que fornece informações sobre a URI da requisição. Para enviar uma requisição POST, você deve enviar um JSON com os dados do produto no corpo da requisição, as chaves do json são iguais ao nome dos atributos da classe Produto. Por exemplo: { "descricao": "Camiseta Time", "estoque": 10, "nome": "Camiseta Time Futebol", "valor": 350.0 }

Código-fonte 11 – Exemplo de um JSON para cadastrar um Produto.

Fonte: Elaborado pelo autor (2024)

Perceba que o código do produto não precisa ser enviado para o cadastro, pois ele será gerado automaticamente pela sequence no banco de dados. Dentro do método, produtoDao.cadastrar(produto) é chamado para persistir o novo produto no banco de dados. Em seguida, a URI do novo recurso é construída utilizando UriBuilder, obtido a partir de uriInfo.getAbsolutePathBuilder(), e acrescentando ao caminho o código do produto recém-criado. Finalmente, o método retorna uma resposta HTTP 201 (Created) utilizando Response.created(uri.build()), que inclui a URI do novo recurso no cabeçalho Location e o objeto produto no corpo da resposta. Isso significa que a resposta incluirá tanto os dados do produto recém-criado quanto o link para acessar esse recurso, seguindo as boas práticas de APIs RESTful. Vamos testar! Com o insomnia ou outra ferramenta, configure a requisição com o verbo POST, a URI correta e os dados do produto no formato JSON, conforme a imagem a seguir:

Figura 7 – Requisição para cadastrar um Produto

Fonte: Elaborado pelo autor (2024)

Após enviar a requisição, clicando no botão send, podemos ver a resposta, com o status code 201 e os valores cadastrados, inclusive o código gerado pelo banco.

Figura 8 – Resposta enviada pela API após o cadastro

Fonte: Elaborado pelo autor (2024)

É possível ver no cabeçalho da resposta o link para acessar o produto cadastrado:

Figura 9 – Cabeçalho da resposta

Fonte: Elaborado pelo autor (2024)

No entanto, o endpoint de pesquisa por ID ainda não foi implementado. Vamos trabalhar nisso agora!

### 2.1.2 GET

Vamos implementar os métodos GET para recuperar os produtos. Teremos dois métodos GET: um para listar todos os produtos e outro para obter um produto específico pelo seu código.

Primeiro, vamos criar um método para listar todos os produtos cadastrados.

@GET public List<Produto> listar() throws SQLException { return produtoDao.listar(); } Código-fonte 12 – Endpoint para listar todos os produtos.

Fonte: Elaborado pelo autor (2024)

O método listar é anotado com @GET, indicando que responde a requisições HTTP GET na URI /produtos. Quando esse endpoint é acessado, o método chama produtoDao.listar() para recuperar uma lista de todos os produtos cadastrados no banco de dados. Em seguida, ele retorna essa lista como uma resposta JSON. Esse método é crucial para fornecer uma visão geral de todos os produtos disponíveis, permitindo que os clientes visualizem todo o catálogo de produtos da aplicação. A anotação @Produces(MediaType.APPLICATION_JSON), que está acima da classe, garante que os dados são enviados no formato JSON. Vamos testar! No insomnia, crie uma nova request com o verbo GET e a url [http://localhost:8080/produtos](http://localhost:8080/produtos).

Figura 10 – Requisição para listar todos os produtos.

Fonte: Elaborado pelo autor (2024)

A resposta será de acordo com os produtos cadastrados em seu banco de dados:

Figura 11 – Resposta da listagem de produtos

Fonte: Elaborado pelo autor (2024)

O Status Code retornado é 200 OK, acompanhado de um array em JSON que representa cada um dos produtos cadastrados no banco de dados. Agora, vamos criar um método para obter os detalhes de um produto específico utilizando seu código.

@GET @Path("{id}") public Response buscarPorId(@PathParam("id") Long id) throws SQLException { try { Produto produto = produtoDao.pesquisar(id); return Response.ok(produto).build(); } catch (EntidadeNaoEcontradaException e) { return Response.status(Response.Status.NOT_FOUND).build(); } } Código-fonte 13 – Endpoint para pesquisar um produto pelo código.

Fonte: Elaborado pelo autor (2024)

O método buscarPorId é anotado com @GET e @Path("{id}"), indicando que responde a requisições HTTP GET na URI /produtos/{id}, onde {id} é um parâmetro que representa o identificador do produto. O parâmetro id é extraído da URI utilizando a anotação @PathParam. Quando esse endpoint é acessado, o método chama produtoDao.pesquisar(id) para buscar o produto com o ID fornecido no banco de dados. Se o produto for encontrado, ele é retornado com o Status Code 200 OK utilizando Response.ok(produto).build(). Se o produto não for encontrado, uma exceção EntidadeNaoEncontradaException é lançada e o método retorna um Status Code 404 Not Found para indicar que o produto não existe. Para testar, acrescente o id no final da URI.

Figura 12 – Requisição para pesquisar um produto pelo código

Fonte: Elaborado pelo autor (2024)

Se o produto existir, o Status Code 200 OK será retornado junto com os dados do produto.

Figura 13 – Resposta da pesquisa, quando o código existe.

Fonte: Elaborado pelo autor (2024)

Se a pesquisa for feita com um código que não existe no banco, o Status 404 Not Found será retornado.

Figura 14 – Request e Response da pesquisa, quando o código não existe

Fonte: Elaborado pelo autor (2024)

Aqui, temos o código completo, com os endpoints de cadastro, listagem e pesquisa por id. package br.com.fiap.resource;

import br.com.fiap.dao.ProdutoDao; import br.com.fiap.exception.EntidadeNaoEcontradaException; import br.com.fiap.model.Produto; import jakarta.ws.rs.*; import jakarta.ws.rs.core.*; import java.sql.SQLException; import java.util.List;

@Path("produtos") @Consumes(MediaType.APPLICATION_JSON) @Produces(MediaType.APPLICATION_JSON) public class ProdutoResource {

private ProdutoDao produtoDao;

public ProdutoResource() throws SQLException { produtoDao = new ProdutoDao(); }

@GET public List<Produto> listar() throws SQLException { return produtoDao.listar(); }

@GET @Path("{id}") public Response buscarPorId(@PathParam("id") Long id) throws SQLException { try { Produto produto = produtoDao.pesquisar(id); return Response.ok(produto).build(); } catch (EntidadeNaoEcontradaException e) { return Response.status(Response.Status.NOT_FOUND).build(); } }

@POST public Response cadastrar(Produto produto, @Context UriInfo uriInfo) throws SQLException { produtoDao.cadastrar(produto); UriBuilder uri = uriInfo.getAbsolutePathBuilder(); uri.path(String.valueOf(produto.getCodigo())); return Response.created(uri.build()).entity(produto).build(); }

} Código-fonte 14 – Implementação completa do ProdutoResource até o momento.

Fonte: Elaborado pelo autor (2024)

Faltam apenas dois métodos para finalizarmos o CRUD: atualização e remoção!

### 2.1.3 PUT

A implementação do método PUT permite a atualização de um produto existente no banco de dados. Esse método recebe o ID do produto pela URI e, no corpo da requisição, um JSON com os dados do produto que serão modificados. Segue a implementação: @PUT @Path("{id}")

public Response atualizar(@PathParam("id") Long id, Produto produto) throws SQLException { produto.setCodigo(id); try { produtoDao.atualizar(produto); } catch (EntidadeNaoEcontradaException e) { return Response.status(Response.Status.NOT_FOUND).build(); } return Response.ok().entity(produto).build(); } Código-fonte 15 – Implementação do método PUT.

Fonte: Elaborado pelo autor (2024)

O método atualizar é anotado com @PUT e @Path("{id}"), indicando que ele responde a requisições HTTP PUT na URI /produtos/{id}, onde {id} representa o identificador do produto a ser atualizado. O parâmetro id é extraído da URI utilizando a anotação @PathParam, enquanto o objeto Produto é recebido no corpo da requisição. Dentro do método, o ID do produto é definido no objeto Produto com produto.setCodigo(id), para garantir que ele possui o identificador correto. Em seguida, o método tenta atualizar o produto no banco de dados chamando produtoDao.atualizar(produto). Se o produto não for encontrado, uma exceção EntidadeNaoEncontradaException é lançada e o método retorna um Status Code 404 Not Found, indicando que o produto não existe. Se a atualização for bem- sucedida, o método retorna um Status Code 200 OK, incluindo os dados atualizados do produto no corpo da resposta. Isso garante que o cliente receba confirmação de que a atualização foi realizada com sucesso, juntamente com as informações atualizadas do produto. Para testar, adicione o id no final da URI e as informações do produto no corpo da requisição:

Figura 15 – Request para atualizar um produto de código 43

Fonte: Elaborado pelo autor (2024)

Após enviar os dados para a API, se o produto existir, vamos obter uma resposta como essa:

Figura 16– Resposta da atualização realizada com sucesso

Fonte: Elaborado pelo autor (2024)

A resposta será com o Status Code 200 OK, junto com os dados atualizados, indicando que a atualização foi realizada com sucesso. Caso o código do produto não exista, a API retornará o status code 404 Not Found:

Figura 17 – Tentativa de atualização de um produto que não existe no banco de dados

Fonte: Elaborado pelo autor (2024)

### 2.1.4 DELETE

O último endpoint necessário para completar o CRUD é o de remoção de produtos, utilizando o método HTTP DELETE. Esse endpoint permitirá que um produto seja removido do banco de dados com base no seu identificador. @DELETE @Path("{id}") public Response remover(@PathParam("id") Long id) throws SQLException { try { produtoDao.remover(id); return Response.noContent().build(); } catch (EntidadeNaoEcontradaException e) { return Response.status(Response.Status.NOT_FOUND).build(); } } Código-fonte 16 – Implementação do método DELETE.

Fonte: Elaborado pelo autor (2024)

O método remover é anotado com @DELETE e @Path("{id}"), o que indica que ele responde a requisições HTTP DELETE na URI /produtos/{id}, onde {id} é o identificador do produto a ser removido. O parâmetro id é extraído da URI utilizando a anotação @PathParam, permitindo que o método saiba qual produto deve ser excluído. Dentro do método, produtoDao.remover(id) é chamado para tentar remover o produto do banco de dados. Se o produto for encontrado e removido com sucesso, o método retorna uma resposta com Status Code 204 No Content, indicando que a operação foi bem-sucedida e não há conteúdo adicional a ser enviado no corpo da resposta. Se o produto não for encontrado, uma exceção EntidadeNaoEncontradaException é lançada. Nesse caso, o método retorna uma resposta com Status Code 404 Not Found, indicando que o produto com o ID especificado não existe no banco de dados. Isso informa ao cliente que a operação de remoção não pôde ser realizada porque o produto não foi encontrado. Vamos realizar o teste! No insomnia, crie uma requisição do tipo DELETE e informe um código de produto válido.

Figura 18 – Requisição para remover um produto

Fonte: Elaborado pelo autor (2024)

Como o código 23 existe no banco de dados, a resposta será com o Status Code 204 No Content, indicando que o produto foi removido com sucesso.

Figura 19 – Resposta após a remoção do produto ter sido realizada com sucesso

Fonte: Elaborado pelo autor (2024)

Agora, você pode confirmar se tudo ocorreu corretamente acessando o banco de dados ou pesquisando o produto por meio da API.

Figura 20 – Pesquisando o produto para validar a sua remoção

Fonte: Elaborado pelo autor (2024)

Faça um último teste tentando remover um produto que não existe no banco de dados. Você pode usar o mesmo código anterior, já que o produto não está mais no banco de dados.

Figura 21 – Tentativa de remoção de um produto que não existe no banco de dados

Fonte: Elaborado pelo autor (2024)

O Status Code da resposta não será 204, mas sim 404, indicando que o produto não foi encontrado para ser removido.

### 2.1.5 PATCH

Embora tenhamos finalizado todas as operações básicas do CRUD, ainda podemos implementar outros serviços úteis, como o PATCH. Esse método permite que você modifique apenas alguns atributos de um produto sem precisar enviar o objeto completo. O método PUT, que implementamos anteriormente, também atualiza um produto. No entanto, se você não enviar todas as informações do produto, os atributos não enviados poderão ser atualizados para valores vazios. O PATCH é mais flexível porque só altera os atributos que você especificar, mantendo o restante inalterado. Vamos à implementação! @PATCH @Path("{id}") public Response atualizarParcial(@PathParam("id") Long id, Produto produtoParcial) throws SQLException { try { Produto produtoExistente = produtoDao.pesquisar(id); if (produtoParcial.getNome() != null) { produtoExistente.setNome(produtoParcial.getNome()); } if (produtoParcial.getDescricao() != null) { produtoExistente.setDescricao(produtoParcial.getDescricao()); } if (produtoParcial.getValor() != null) { produtoExistente.setValor(produtoParcial.getValor());

} if (produtoParcial.getEstoque() != null) { produtoExistente.setEstoque(produtoParcial.getEstoque()); } produtoDao.atualizar(produtoExistente); return Response.ok(produtoExistente).build(); } catch (EntidadeNaoEcontradaException e) { return Response.status(Response.Status.NOT_FOUND).build(); } } Código-fonte 17 – Implementação do método PATCH.

Fonte: Elaborado pelo autor (2024)

O método atualizarParcial usa a anotação @PATCH para responder a requisições HTTP PATCH na URI /produtos/{id}, onde {id} é o identificador do produto a ser atualizado. Ele recebe o ID do produto na URL e um objeto Produto com os novos dados no corpo da requisição. Primeiro, ele busca o produto existente no banco de dados usando produtoDao.pesquisar(id). Se o produto for encontrado, ele verifica cada atributo do objeto produtoParcial, que foi enviado pelo cliente. Se um atributo não for nulo, ele atualiza o produto existente com o novo valor. Por exemplo, se produtoParcial.getNome() não for nulo, ele atualiza o nome do produto. Depois de atualizar os atributos necessários, ele salva as mudanças no banco de dados com produtoDao.atualizar(produtoExistente). Se a atualização for bem- sucedida, o método retorna uma resposta 200 OK com o produto atualizado. Se o produto não for encontrado, ele lança uma exceção EntidadeNaoEncontradaException e retorna uma resposta 404 Not Found, indicando que o produto não existe no banco de dados. Bora para o teste! Utilize um código que existe e altere somente alguns atributos do produto:

Figura 22 – Requisição para atualizar a descrição e estoque de um produto

Fonte: Elaborado pelo autor (2024)

A resposta será com o status 200 OK e os valores do produto. Note que a descrição e o estoque foram atualizados, enquanto os outros valores permaneceram os mesmos.

Figura 23 – Resposta após atualizar o produto de forma parcial

Fonte: Elaborado pelo autor (2024)

Para ficar claro a diferença para o PUT, faça a mesma requisição, mas com o verbo PUT.

Figura 24 – Requisição para atualizar parte do produto com o método PUT

Fonte: Elaborado pelo autor (2024)

A aplicação apresentou um erro! Isso ocorreu porque os valores não enviados (nome e valor) ficaram nulos, e a nossa aplicação não suporta esses valores nulos. Você pode observar o erro no console do IntelliJ IDEA. Sempre que ocorrer um erro, o primeiro passo é avaliar o log de erro no console.

Figura 25 – Log de erro na atualização do produto

Fonte: Elaborado pelo autor (2024)

Para evitar esse erro, precisamos implementar a validação dos dados antes de cadastrar ou atualizar um produto. Vamos abordar isso em breve.

### 2.1.6 MAIS PESQUISAS

Já desenvolvemos duas formas de pesquisa na API: uma por código e outra listando todos os produtos. No entanto, a aplicação pode precisar de mais funcionalidades de pesquisa. Por exemplo, o cliente pode querer buscar um produto

pelo nome ou descrição. Além disso, pode ser útil saber quais produtos estão com estoque baixo ou identificar os produtos com os maiores preços. Dessa forma, vamos implementar a funcionalidade de pesquisar produtos por parte do nome. O primeiro passo é desenvolver essa funcionalidade na camada de acesso a dados, especificamente na classe ProdutoDao.

public List<Produto> pesquisarPorNome(String nomeBusca) throws SQLException { PreparedStatement stm = conexao.prepareStatement("SELECT * FROM tb_produto where nm_produto like ?"); stm.setString(1, "%"+nomeBusca+"%"); ResultSet result = stm.executeQuery(); List<Produto> lista = new ArrayList<>(); while (result.next()){ Long id = result.getLong("cd_produto"); String nome = result.getString("nm_produto"); String descricao = result.getString("ds_produto"); double valor = result.getDouble("vl_produto"); int estoque = result.getInt("nr_estoque"); lista.add(new Produto(id, nome, descricao, valor, estoque)); } return lista; } Código-fonte 18 – Implementação da pesquisa por parte do nome do Produto.

Fonte: Elaborado pelo autor (2024)

O método pesquisarPorNome busca produtos no banco de dados que contenham a string fornecida (nomeBusca) no nome. Ele prepara uma instrução

SQL utilizando LIKE para permitir a busca parcial. O método define o parâmetro da consulta com a string de busca, executa a consulta e processa os resultados. Para cada produto encontrado, cria um objeto Produto com os dados recuperados e o adiciona a uma lista. Por fim, retorna essa lista de produtos encontrados. Agora podemos implementar o endpoint! Crie um método na classe ProdutoResource que atende ao método GET e recebe o nome para a pesquisa. @GET @Path("busca") public List<Produto> listar(@QueryParam("nome") String nome) throws SQLException { return produtoDao.pesquisarPorNome(nome); } Código-fonte 19 – Implementação do endpoint de pesquisa por parte do nome do Produto.

Fonte: Elaborado pelo autor (2024)

O método está anotado com @GET e @Path("busca"), define um endpoint que responde a requisições HTTP GET na URI /produtos/busca. Precisamos de uma nova URI para o GET, pois “/produtos” já existe, o que causaria um problema na API. O método aceita um parâmetro de consulta chamado nome, que é extraído da URL usando a anotação @QueryParam. Essa anotação é usada para injetar o valor de um parâmetro de consulta de uma URL diretamente em um método do recurso. Um parâmetro de consulta é a parte da URL que vem após o ponto de interrogação (?), e é utilizado para passar dados para o servidor. Então, para acessar o endpoint, a URL deve ser: [http://localhost:8080/produtos/busca?nome=abc](http://localhost:8080/produtos/busca?nome=abc). Vamos testar!

Figura 26 – Requisição para pesquisar um produto por parte do nome

Fonte: Elaborado pelo autor (2024)

Observe que o parâmetro "Camiseta" está com a primeira letra em maiúscula, isso ocorre porque o sistema diferencia letras maiúsculas de minúsculas. O resultado da requisição pode ser observado na imagem a seguir.

Figura 27 – Resposta da pesquisa por parte do nome do produto

Fonte: Elaborado pelo autor (2024)

Agora que você aprendeu a implementar a pesquisa por nome, está preparado para expandir ainda mais a funcionalidade da sua API. Pense nas necessidades dos usuários e nos diferentes cenários de uso que podem surgir. Por exemplo, você pode implementar métodos de pesquisa por descrição, permitindo que os clientes encontrem produtos com base em palavras-chave. Também pode ser útil criar métodos para buscar produtos com estoque baixo, o que pode ajudar na gestão de inventário, ou para listar produtos com os maiores preços, possibilitando promoções e estratégias de marketing. Ao adicionar esses métodos de pesquisa adicionais, você tornará sua API mais robusta e flexível, atendendo melhor às diversas necessidades dos clientes. Use sua criatividade e o conhecimento adquirido para continuar aprimorando sua aplicação. O processo de implementação é semelhante ao que você já fez para a pesquisa por nome, então, você está mais do que capaz de realizar essas melhorias!

### 3 PADRÃO DE PROJETO DTO

Padrões de projetos são soluções comprovadas para problemas comuns no desenvolvimento de software, que ajudam a tornar o código mais organizado e fácil de manter. Pense neles como receitas criadas por desenvolvedores experientes para resolver problemas frequentes. Um desses padrões é o DTO (Data Transfer Object), usado para enviar dados entre diferentes partes de uma aplicação. Usando DTOs, garantimos que apenas as informações necessárias sejam transferidas, tornando a comunicação mais eficiente e segura. Na nossa API, o padrão DTO oferece vários benefícios, melhorando a eficiência, a segurança e a manutenção do sistema. Implementar DTOs significa criar objetos simples que contêm apenas os dados necessários para a transferência entre o servidor e o cliente, sem incluir lógica de negócios. Benefícios do Padrão DTO na API:

- Desacoplamento: o uso de DTOs separa a lógica de negócios da camada de apresentação. Isso significa que as mudanças internas nas entidades do domínio não afetam os dados expostos aos clientes. Por exemplo, se alterarmos a estrutura da classe Produto no banco de dados, não precisamos alterar a interface pública da API;
- Segurança: com DTOs, controlamos exatamente quais dados são expostos aos clientes. Isso evita a exposição acidental de informações sensíveis ou desnecessárias. Por exemplo, podemos omitir campos confidenciais, como preços de custo ou dados internos de controle;
- Eficiência: DTOs permitem que nossa API envie apenas os dados necessários, reduzindo o tamanho das mensagens transferidas pela rede. Isso é particularmente útil em aplicações com muitas requisições ou que operam em redes lentas;
- Facilidade de Manutenção: ao usar DTOs, o código da API se torna mais organizado e fácil de manter. Cada mudança na estrutura de dados interna do sistema pode ser gerida sem impactar os clientes que utilizam a API.

Isso facilita a implementação de novas funcionalidades e a correção de bugs.

Vamos evoluir nosso projeto adicionando o padrão DTO. O primeiro passo será ajustar o cadastro. Para definir os dados que serão recebidos pela API, vamos criar uma classe DTO que contém apenas as informações necessárias para cadastrar o produto, como nome, descrição, valor e estoque. O código do produto não será necessário, pois é gerado pelo banco de dados. Crie o pacote “br.com.fiap.dto” e a classe “CadastroProdutoDto”, na classe, adicione os atributos e crie os métodos getters e setters.

package br.com.fiap.dto;

### public class CadastroProdutoDto {

private String nome; private String descricao; private Double valor; private Integer estoque;

public String getNome() { return nome; }

public void setNome(String nome) { this.nome = nome; }

public String getDescricao() { return descricao; }

public void setDescricao(String descricao) { this.descricao = descricao; }

public Double getValor() { return valor; }

public void setValor(Double valor) { this.valor = valor; }

public Integer getEstoque() { return estoque; }

public void setEstoque(Integer estoque) { this.estoque = estoque; } } Código-fonte 20 – Implementação da classe CadastroProdutoDto.

Fonte: Elaborado pelo autor (2024)

A classe DTO é simples, com apenas os atributos necessários para cadastrar o produto, junto com seus getters e setters. Agora, vamos modificar o endpoint para que ele receba o DTO em vez da entidade Produto.

@POST public Response cadastrar(CadastroProdutoDto produto, @Context UriInfo uriInfo) throws SQLException { produtoDao.cadastrar(produto); UriBuilder uri = uriInfo.getAbsolutePathBuilder(); uri.path(String.valueOf(produto.getCodigo())); return Response.created(uri.build()).entity(produto).build(); } Código-fonte 21 – Ajuste no endpoint de cadastro do produto.

Fonte: Elaborado pelo autor (2024)

Observe que, ao mudar o parâmetro do método de Produto para CadastroProdutoDto, causamos um erro de compilação. Isso acontece porque o dao espera um objeto do tipo Produto para o cadastro, e não um CadastroProdutoDto. Além disso, o DTO não possui o código do produto. Para corrigir esse erro, precisamos criar um objeto do tipo Produto com os dados do DTO para cadastrar no banco de dados e recuperar o ID gerado. Podemos realizar esse processo manualmente, ou seja, instanciando o objeto Produto e atribuindo os valores de todos os atributos do DTO a ele. No entanto, como essa prática é comum no desenvolvimento de APIs, existem bibliotecas que facilitam esse processo. O ModelMapper é uma biblioteca Java que ajuda a converter dados de um objeto para outro, como transformar uma entidade de banco de dados em um objeto DTO. Ele simplifica o código necessário para copiar dados entre esses objetos, fazendo isso de forma automática para propriedades com nomes semelhantes. Isso

torna o desenvolvimento de APIs mais rápido e fácil, reduzindo erros e facilitando a manutenção do código. Para usar essa biblioteca em nosso projeto, vamos adicionar a dependência no arquivo pom.xml. <dependency> <groupId>org.modelmapper</groupId> <artifactId>modelmapper</artifactId> <version>3.0.0</version> </dependency> Código-fonte 22 – Dependência do ModelMapper.

Fonte: Elaborado pelo autor (2024)

A dependência deve ser colocada dentro da tag <dependencies> no pom.xml. Após atualizar o arquivo, clique no botão para atualizar as dependências do projeto Maven. Para usar o ModelMapper, basta instanciá-lo e utilizar o método map, fornecendo o objeto com os dados e a classe de destino. O método map do ModelMapper converte um objeto de um tipo para outro, mapeando automaticamente as propriedades entre eles. Vamos ver a implementação completa do endpoint. @POST public Response cadastrar(CadastroProdutoDto produtoDto, @Context UriInfo uriInfo) throws SQLException { ModelMapper mapper = new ModelMapper(); Produto produto = mapper.map(produtoDto, Produto.class); produtoDao.cadastrar(produto); UriBuilder uri = uriInfo.getAbsolutePathBuilder();

uri.path(String.valueOf(produto.getCodigo())); return Response.created(uri.build()).entity(produto).build(); } Código-fonte 23 – Endpoint de cadastro com DTO.

Fonte: Elaborado pelo autor (2024)

Criamos uma instância do ModelMapper e utilizamos o método map para obter um objeto do tipo Produto com todos os dados do DTO recebidos como parâmetro. Observe que o nome do parâmetro foi alterado de produto para produtoDto para evitar problemas no método. Outro ajuste necessário é no produto enviado na resposta da requisição. Atualmente, estamos retornando a própria entidade Produto. Vamos criar um DTO para definir os atributos do produto que queremos retornar. Crie uma classe chamada “DetalhesProdutoDto” e adicione os atributos e getters e setters. package br.com.fiap.dto;

### public class DetalhesProdutoDto {

private Long codigo; private String nome; private String descricao; private Double valor; private Integer estoque;

public Long getCodigo() { return codigo; }

public void setCodigo(Long codigo) { this.codigo = codigo; }

public String getNome() { return nome; }

public void setNome(String nome) { this.nome = nome; }

public String getDescricao() { return descricao; }

### public void setDescricao(String descricao) {

this.descricao = descricao; }

public Double getValor() { return valor; }

public void setValor(Double valor) { this.valor = valor; }

public Integer getEstoque() { return estoque; }

public void setEstoque(Integer estoque) { this.estoque = estoque; } } Código-fonte 24 – Classe DetalhesProdutoDto.

Fonte: Elaborado pelo autor (2024)

Agora precisamos ajustar o endpoint para retornar o DTO em vez do Produto. Dessa forma, podemos controlar exatamente o que será retornado pela API, sem impactar a entidade Produto que representa a tabela no banco de dados. @POST public Response cadastrar(CadastroProdutoDto produtoDto, @Context UriInfo uriInfo) throws SQLException { ModelMapper mapper = new ModelMapper(); Produto produto = mapper.map(produtoDto, Produto.class); produtoDao.cadastrar(produto); UriBuilder uri = uriInfo.getAbsolutePathBuilder(); uri.path(String.valueOf(produto.getCodigo())); return Response.created(uri.build()).entity(mapper.map(produto, DetalhesProdutoDto.class)).build(); } Código-fonte 25 – Ajuste no endpoint para retornar o DTO ao invés do produto.

Fonte: Elaborado pelo autor (2024)

Realize o teste e verifique se tudo continua funcionando corretamente! Vamos evoluir os métodos de atualização, tanto o PUT quanto o PATCH. Crie uma classe DTO específica para a atualização. Isso permitirá que as informações necessárias para cadastrar e atualizar sejam definidas separadamente. Por exemplo, se não for permitido atualizar um campo específico, basta retirar o atributo do DTO de atualização, sem impactar a funcionalidade de cadastro. Bora implementar essa classe! package br.com.fiap.dto;

public class AtualizacaoProdutoDto { private String nome; private String descricao; private Double valor; private Integer estoque;

public String getNome() { return nome; }

public void setNome(String nome) { this.nome = nome; }

public String getDescricao() { return descricao; }

public void setDescricao(String descricao) { this.descricao = descricao;

}

public Double getValor() { return valor; }

public void setValor(Double valor) { this.valor = valor; }

public Integer getEstoque() { return estoque; }

public void setEstoque(Integer estoque) { this.estoque = estoque; } } Código-fonte 26 – Classe DTO que define os atributos do Produto que podem ser atualizados.

Fonte: Elaborado pelo autor (2024)

Com a classe DTO pronta, vamos ajustar os métodos PUT e PATCH para receberem o DTO da API e retornarem o DTO correspondente.

Podemos ver os endoints ajustados a seguir: @PUT @Path("{id}") public Response atualizar(@PathParam("id") Long id, AtualizacaoProdutoDto produtoDto) throws SQLException { ModelMapper mapper = new ModelMapper(); Produto produto = mapper.map(produtoDto, Produto.class); produto.setCodigo(id); try { produtoDao.atualizar(produto); } catch (EntidadeNaoEcontradaException e) { return Response.status(Response.Status.NOT_FOUND).build(); } return Response.ok(mapper.map(produto, DetalhesProdutoDto.class)).build(); } @PATCH @Path("{id}") public Response atualizarParcial(@PathParam("id") Long id, AtualizacaoProdutoDto produtoParcialDto) throws SQLException { try { Produto produtoExistente = produtoDao.pesquisar(id); if (produtoParcialDto.getNome() != null) {

produtoExistente.setNome(produtoParcialDto.getNome()); } if (produtoParcialDto.getDescricao() != null) { produtoExistente.setDescricao(produtoParcialDto.getDescricao()); } if (produtoParcialDto.getValor() != null) { produtoExistente.setValor(produtoParcialDto.getValor()); } if (produtoParcialDto.getEstoque() != null) { produtoExistente.setEstoque(produtoParcialDto.getEstoque()); } produtoDao.atualizar(produtoExistente); ModelMapper mapper = new ModelMapper(); return Response.ok(mapper.map(produtoExistente, DetalhesProdutoDto.class)).build(); } catch (EntidadeNaoEcontradaException e) { return Response.status(Response.Status.NOT_FOUND).build(); } } Código-fonte 27 – Endpoints de atualização utilizando os DTOs.

Fonte: Elaborado pelo autor (2024)

Sempre que fazemos mudanças no código, como ajustar os endpoints para usar DTOs, é importante testar novamente. Isso garante que tudo continua funcionando corretamente e que as alterações não causaram novos problemas. Bora testar! Para finalizar, precisamos refatorar as pesquisas para utilizarem os DTOs. A remoção não precisará de ajustes, pois ela não envolve envio ou recebimento de dados no formato JSON. A pesquisa por ID retorna um produto, vamos modificar para que retorne um DetalhesProdutoDto. @GET @Path("{id}") public Response buscarPorId(@PathParam("id") Long id) throws SQLException { try { Produto produto = produtoDao.pesquisar(id); ModelMapper mapper = new ModelMapper(); return Response.ok(mapper.map(produto, DetalhesProdutoDto.class)).build(); } catch (EntidadeNaoEcontradaException e) { return Response.status(Response.Status.NOT_FOUND).build(); } } Código-fonte 28 – Pesquisa por id retornando o DTO.

Fonte: Elaborado pelo autor (2024)

Para a listagem e pesquisa por parte do nome do produto, vamos utilizar streams de collections para transformar cada Produto retornado pelo banco de dados em um objeto do tipo DetalhesProdutoDto.

@GET public List<DetalhesProdutoDto> listar() throws SQLException { ModelMapper mapper = new ModelMapper(); return produtoDao.listar().stream().map(m-> mapper.map(m, DetalhesProdutoDto.class)).collect(Collectors.toList()); }

@GET @Path("busca") public List<DetalhesProdutoDto> listar(@QueryParam("nome") String nome) throws SQLException { ModelMapper mapper = new ModelMapper(); return produtoDao.pesquisarPorNome(nome).stream().map(m-> mapper.map(m, DetalhesProdutoDto.class)).collect(Collectors.toList()); } Código-fonte 29 – Listagem e pesquisa por nome retornando uma lista de DTO.

Fonte: Elaborado pelo autor (2024)

O código produtoDao.listar().stream().map(m-> mapper.map(m, DetalhesProdutoDto.class)).collect(Collectors.toList()) realiza a conversão de uma lista de objetos Produto para uma lista de objetos DetalhesProdutoDto. Ele começa

chamando o método listar do produtoDao para obter a lista de produtos. Em seguida, essa lista é convertida em um stream, onde cada objeto Produto é mapeado para um objeto DetalhesProdutoDto usando o mapper.map(m, DetalhesProdutoDto.class). Finalmente, o stream resultante é coletado de volta em uma lista usando collect(Collectors.toList()), resultando em uma lista de DetalhesProdutoDto que pode ser facilmente retornada pela API. O mesmo processo é realizado na pesquisa por nome, onde o resultado é transformado em uma lista de DTOs usando o mesmo método. Agora é hora de validar se todos os endpoints continuam funcionando corretamente! Podemos ver todo o código dos endpoints abaixo: package br.com.fiap.resource;

import br.com.fiap.dao.ProdutoDao; import br.com.fiap.dto.AtualizacaoProdutoDto; import br.com.fiap.dto.CadastroProdutoDto; import br.com.fiap.dto.DetalhesProdutoDto; import br.com.fiap.exception.EntidadeNaoEcontradaException; import br.com.fiap.model.Produto; import jakarta.ws.rs.*; import jakarta.ws.rs.core.*; import org.modelmapper.ModelMapper;

import java.sql.SQLException; import java.util.List;

import java.util.stream.Collectors;

@Path("produtos") @Consumes(MediaType.APPLICATION_JSON) @Produces(MediaType.APPLICATION_JSON) public class ProdutoResource {

private ProdutoDao produtoDao;

public ProdutoResource() throws SQLException { produtoDao = new ProdutoDao(); }

@GET public List<DetalhesProdutoDto> listar() throws SQLException { ModelMapper mapper = new ModelMapper(); return produtoDao.listar().stream().map(m-> mapper.map(m, DetalhesProdutoDto.class)).collect(Collectors.toList()); }

@GET @Path("busca")

public List<DetalhesProdutoDto> listar(@QueryParam("nome") String nome) throws SQLException { ModelMapper mapper = new ModelMapper(); return produtoDao.pesquisarPorNome(nome).stream().map(m-> mapper.map(m, DetalhesProdutoDto.class)).collect(Collectors.toList()); }

@GET @Path("{id}") public Response buscarPorId(@PathParam("id") Long id) throws SQLException { try { Produto produto = produtoDao.pesquisar(id); ModelMapper mapper = new ModelMapper(); return Response.ok(mapper.map(produto, DetalhesProdutoDto.class)).build(); } catch (EntidadeNaoEcontradaException e) { return Response.status(Response.Status.NOT_FOUND).build(); } }

@POST

public Response cadastrar(CadastroProdutoDto produtoDto, @Context UriInfo uriInfo) throws SQLException { ModelMapper mapper = new ModelMapper(); Produto produto = mapper.map(produtoDto, Produto.class); produtoDao.cadastrar(produto); UriBuilder uri = uriInfo.getAbsolutePathBuilder(); uri.path(String.valueOf(produto.getCodigo())); return Response.created(uri.build()).entity(mapper.map(produto, DetalhesProdutoDto.class)).build(); }

@PUT @Path("{id}") public Response atualizar(@PathParam("id") Long id, AtualizacaoProdutoDto produtoDto) throws SQLException { ModelMapper mapper = new ModelMapper(); Produto produto = mapper.map(produtoDto, Produto.class); produto.setCodigo(id); try { produtoDao.atualizar(produto); } catch (EntidadeNaoEcontradaException e) { return Response.status(Response.Status.NOT_FOUND).build(); }

return Response.ok(mapper.map(produto, DetalhesProdutoDto.class)).build(); }

@DELETE @Path("{id}") public Response remover(@PathParam("id") Long id) throws SQLException { try { produtoDao.remover(id); return Response.noContent().build(); } catch (EntidadeNaoEcontradaException e) { return Response.status(Response.Status.NOT_FOUND).build(); } }

@PATCH @Path("{id}") public Response atualizarParcial(@PathParam("id") Long id, AtualizacaoProdutoDto produtoParcialDto) throws SQLException { try { Produto produtoExistente = produtoDao.pesquisar(id); if (produtoParcialDto.getNome() != null) {

produtoExistente.setNome(produtoParcialDto.getNome()); } if (produtoParcialDto.getDescricao() != null) { produtoExistente.setDescricao(produtoParcialDto.getDescricao()); } if (produtoParcialDto.getValor() != null) { produtoExistente.setValor(produtoParcialDto.getValor()); } if (produtoParcialDto.getEstoque() != null) { produtoExistente.setEstoque(produtoParcialDto.getEstoque()); } produtoDao.atualizar(produtoExistente); ModelMapper mapper = new ModelMapper(); return Response.ok(mapper.map(produtoExistente, DetalhesProdutoDto.class)).build(); } catch (EntidadeNaoEcontradaException e) { return Response.status(Response.Status.NOT_FOUND).build(); } } } Código-fonte 30 – Código completo da classe ProdutoResouce.

Fonte: Elaborado pelo autor (2024)

Parabéns! Você chegou ao fim deste capítulo, onde aprendemos a criar endpoints completos utilizando o padrão de projetos DTOs. Agora que você domina essas técnicas, é hora de praticar e reforçar seu conhecimento. Experimente implementar novos endpoints para pesquisa de produtos e também para outras tabelas, como clientes, pedidos ou qualquer outra entidade que sua aplicação precise. Criar endpoints para essas tabelas, definindo DTOs adequados para cada um, vai ajudá-lo a consolidar o que aprendeu e a desenvolver APIs ainda mais robustas e eficientes. Continue explorando, praticando e aprimorando suas habilidades. Boa sorte e bons estudos!

### REFERÊNCIAS

ANICHE, Mauricio. **Orientação a Objetos e SOLID para Ninjas:** Projetando Classes Flexíveis. São Paulo: Casa do Código, 2018. BLOCH, Joshua. **Java Efetivo:** As Melhores Práticas Para a Plataforma Java. São Paulo: Pearson, 2019. COLHO, Alex. **Java com Orientação a Objetos**. Rio de Janeiro: Ciência Moderna,

2012. DEITEL P, DEITEL H. **Java Como Programar**, 10ª ed. Pearson, 2016. HORSTMANN, Cay; CORNELL, Gary. **Core Java**. Volume I - Fundamentos. 8.ed. São Paulo: Pearson 2009. LEITE, Thiago; **Orientação a Objetos:** Aprenda seus Conceitos e suas Aplicabilidades de Forma Efetiva. São Paulo: Casa do Código, 2020. SIERRA, Kathy; BATES, Bert. **Use a cabeça! Java**. Rio de Janeiro: Alta Books, 2010 SCHILDT, Herbert. **Java:** A Referência Completa. São Paulo: Pearson, 2019. TURINI, Rodrigo. **Java 9 Interativo, Reativo e Modularizado**. São Paulo: Casa do Código, 2017.