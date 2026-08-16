### Normalização de dados

## A UM PASSO DO TÃO SONHADO FULL STACK

# NORMALIZAÇÃO DE DADOS

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Objetivos da normalização de dados.......................................................5

Figura 2 – Exemplo de modelagem para normalização, primeira opção...................19

Figura 3 – Exemplo de modelagem para normalização, segunda opção..................20

Figura 4 – Exemplo de modelagem para normalização............................................21

Figura 5 – Exemplo de modelagem para normalização (2).......................................22

Figura 6 – Exemplo de modelagem para normalização, segunda opção (2) ............23

### LISTA DE TABELAS

Tabela 1 – Exemplos de ocorrências para dados de uma nota fiscal .......................6

Tabela 2 – Entidade nota fiscal.................................................................................9

Tabela 3 – Entidade nota fiscal após a aplicação da primeira forma normal ............10

Tabela 4 – Entidade produto.....................................................................................12

Tabela 5 – Entidade item_nf após a aplicação da segunda forma normal................13

Tabela 6 – Entidade nota fiscal.................................................................................14

Tabela 7 – Entidade cliente após a aplicação da terceira forma normal...................15

Tabela 8 – Entidade transportadora após a aplicação da terceira forma normal......15

### SUMÁRIO

1 NORMALIZAÇÃO DE DADOS...............................................................................5

1.1 Sobre as formas normais....................................................................................5
1.1.1 Origem das formas normais.............................................................................6
2 AS FORMAS NORMAIS......................................................................................... 8

2.1 Primeira Forma Normal (1FN).............................................................................8
2.2 Aplicando a 1FN no exemplo proposto ............................................................... 8
2.3 Segunda Forma Normal (2FN)............................................................................10
2.4 Aplicando a 2FN no exemplo proposto ............................................................... 10
2.5 Terceira Forma Normal (3FN).............................................................................13
2.6 Aplicando a 3FN no exemplo proposto ............................................................... 14
3 OUTROS NÍVEIS DA FORMA NORMAL............................................................... 16

3.1 Trabalhando com atributos..................................................................................16
3.2 Trabalhando com atributos compostos ............................................................... 16
3.3 Trabalhando com atributos multivalorados.......................................................... 17
4 SÍNTESE DA NORMALIZAÇÃO ............................................................................18

4.1 Benefícios da normalização................................................................................18
4.2 Exemplificando a normalização...........................................................................18
5 ROTEIRO DE APOIO PARA APLICAÇÃO DA NORMALIZAÇÃO......................... 24
CONCLUSÃO............................................................................................................25
REFERÊNCIAS.........................................................................................................26

### 1 NORMALIZAÇÃO DE DADOS

### 1.1 Sobre as formas normais

Normalização de dados é um instrumento para verificar a qualidade e simplicidade (redução da complexidade) dos nossos projetos de bancos de dados. Processo formal, passo a passo, que examina os atributos de uma entidade com o objetivo de evitar redundâncias e garantir a estabilidade do Modelo de Dados. São aplicações, ao projeto, de regras que irão garantir a eliminação de redundâncias e valores nulos, por consequência, provocando reduções de tempo e acesso ao disco, além da redução da complexidade de sua estrutura. Embora existam cinco Formas Normais, a aplicação da terceira regra já é o suficiente para garantir a estabilidade do modelo de dados e, por essa razão, concentraremos nossos estudos nas três primeiras e mais importantes regras.

Figura 1 – Objetivos da normalização de dados

Fonte: Elaborado pelo autor, adaptado por FIAP (2017)

NOTA à Redundância: Significa dados duplicados ou repetidos.

As formas normais são um conjunto de restrições (regras) às quais os dados devem satisfazer.

- Foi introduzido por Dr. Edgar F. Codd, em 1970.
- Apresenta técnicas para a retirada de “anomalias” do modelo relacional.

- O processo de normalização baseia-se no conceito de Forma Normal, que é uma regra que deve ser obedecida por uma tabela (entidade) para que essa seja considerada bem projetada.
As formas normais são as técnicas que evitam a redundância dos dados.

### 1.1.1 Origem das formas normais

Consideremos a estrutura apresentada na Tabela “Exemplos de ocorrências para dados de uma nota fiscal”, em termos de ocorrências, está desnormalizada. Percebemos que há muitas informações repetidas, por exemplo: número da nota fiscal, data de emissão, código do cliente, endereço, transportadora.

|Nota Nº|Data|CNPJ|Nome Client|Endereço|Produto|IPI Preço|Quanti|Transporta|ICMS|Total da|
|---|---|---|---|---|---|---|---|---|---|---|
|Fiscal|Emissão|Cliente|e|Cliente||Unitário|dade|dora||Nota|
|||||Rua|||||||
|45678|10/09/2010|111111|Pedro|Serafim de|Refrigera|8 R$|2|Rio|25%|R$|
|9||1|Luis|Gusmão,|dor|% 1.200,00||Grandense||3.290,00|
|||||34|||||||
|||||Rua|||||||
|45678|10/09/2010|111111|Pedro|Serafim de|Televisão|8 R$|1|Rio|25%|R$|
|9||1|Luis|Gusmão,||% 890,00||Grandense||3.290,00|
|||||34|||||||
|12345|12/09/2010|222222|Amaro|Av. Rudge,|Aqueced|8 R$|1|Rio|25%|R$|
|6||2|Godoi|345|or a gás|% 550,00||Grandense||4.650,00|
|65432|13/09/2010|333333|Celso|Av. Sto|Aqueced|8 R$|3|Rio|25%|R$|
|1||3|Araujo|Amaro, 321|or a gás|% 550,00||Grandense||4.050,00|
|65432|14/09/2010|555555|Paula|Rua Frei|Televisão|8 R$|2|Rio|25%|R$|
|2||5|Maria|João, 42||% 890,00||Grandense||1780,00|
|12345|12/09/2010|222222|Amaro|Av. Rudge,|Refrigera|8 R$|2|Rio|25%|R$|
|6||2|Godoi|345|dor|% 1.200,00||Grandense||4.650,00|
|21213|16/09/2010|333333|Celso|Av. Sto|Televisão|8 R$|4|Entrega|25%|R$|
|5||3|Araujo Joaqui|Amaro, 321||% 890,00||Expressa||3.560,00|
|63524|17/09/2010|444444|na|Rua Frei|Aqueced|8 R$|1|Entrega|25%|R$|
|1||4|Ramal|João, 42|or a gás|% 550,00||Expressa||550,00|
||||ho||||||||
|12345|12/09/2010|222222|Amaro|Av. Rudge,|Computa|8 R$|2|Entrega|25%|R$|
|6||2|Godoi|345|dor|% 1.350,00||Expressa||4.650,00|
|84322|19/09/2010|222222|Amaro|Av. Rudge,|Freezer|8 R$|3|Entrega|25%|R$|
|1||2|Godoi|345||% 1.560,00||Expressa||4.680,00|
|65432|13/09/2010|333333|Celso|Av. Sto|Refrigera|8 R$|2|Entrega|25%|R$|
|1||3 Tabela 1 – Exemplos de ocorrências para dados de uma nota fiscal|Araujo Fonte: Elaborado pelo autor, adaptado por FIAP (2017)|Amaro, 321|dor|% 1.200,00||Expressa||4.050,00|

### Podemos, rapidamente, perceber alguns problemas, como:

- Para saber quais clientes compraram “Refrigerador”, teríamos que ler linha a linha (ocorrências da entidade) da tabela.

- Para atualizar o endereço de um cliente, teríamos que ler linha a linha da tabela e realizar a alteração em todos os registros associados ao cliente em questão.
- Se deletarmos o pedido da “Joaquina Ramalho”, perderemos as informações referentes ao endereço (há apenas um registro para a Joaquina Ramalho). **Anomalias (anormalidade/irregularidades) de uma estrutura**
### desnormalizada, considerando o exemplo proposto:

### I. Durante a INSERÇÃO de dados

- Quando um item de uma nota fiscal for inserido, será preciso informar os dados da transportadora, mesmo que eles já estejam cadastrados.
- Não será possível inserir um produto vendido (item) sem inserir também uma transportadora.
- Não é possível inserir um novo produto, sem que tenha sido vendido.
- Só é possível cadastrar um cliente, se uma venda for realizada. **II. Durante a EXCLUSÃO de dados**
- Quando um item (produto) de uma nota fiscal for excluído (ou uma nota fiscal), se esse for um único pedido associado à transportadora, perderemos os dados da transportadora, pois terão que ser excluídos juntamente com os itens (produtos vendidos) da nota fiscal.
### III. Durante a ATUALIZAÇÃO de dados

- Caso seja necessário alterar os dados de uma transportadora, será preciso atualizá-los em todas as ocorrências que estejam referenciando essa transportadora.
- O mesmo vale para o cliente, caso um cliente mude de endereço, será preciso atualizar todas as ocorrências em que ele está associado a uma nota fiscal.

### 2 AS FORMAS NORMAIS

### 2.1 Primeira Forma Normal (1FN)

Uma entidade está na primeira forma normal quando nenhum de seus atributos (na estrutura) possuir repetições. **Solução:** Separar a informação que se repete em uma nova entidade.

- Levar a chave primária da entidade original para a nova entidade.
- Podemos localizar um atributo que, unido à chave primária, formará a chave da nova entidade, ou criamos um atributo identificador para essa nova entidade.
### 2.2 Aplicando a 1FN no exemplo proposto

Em nosso exemplo, observamos uma série de informações que se repetem, podemos destacar:

- Há vários produtos em uma mesma nota fiscal, portanto esses elementos precisam ser tirados da estrutura. O que está provocando a repetição? Cada um dos produtos vendidos em uma
nota fiscal. Se forem vendidos três produtos, teremos três ocorrências (linhas) de nota fiscal, na estrutura desnormalizada. Aplicando a primeira forma normal, podemos criar dois grupos:

### ✓ Tabelas Nota_Fiscal e Itens_Nota_Fiscal

Podemos destacar o campo “Número da Nota Fiscal” como chave primária do grupo original (NOTA FISCAL). Estamos separando os itens vendidos (produtos) da Nota Fiscal. Quando isso é feito, levamos o campo “Número da Nota Fiscal” para o grupo denominado “Itens Nota Fiscal”.

Isso é necessário para que saibamos quais produtos vendidos estão associados a quais notas fiscais, ou seja, precisamos saber os produtos vendidos em cada nota fiscal. A separação desses elementos não pode resultar em uma inconsistência, por exemplo: ter um produto órfão (perdido), desassociado da nota fiscal, na qual a venda foi registrada.

Entidades “NOTA FISCAL” e “ITENS NOTA FISCAL”, após a aplicação da 1FN

Entidade “NOTA_FISCAL” – Elementos (atributos) que compõem a estrutura original, excluindo os elementos repetidos. Visualizando as ocorrências:

Tabela 2 – Entidade nota fiscal

Fonte: Elaborado pela autora (2017)

**Depois da aplicação da Primeira Forma Normal**, teremos o grupo **“NOTA** **FISCAL”**, contendo os atributos: **(#Número Nota Fiscal**, data da emissão, CNPJ do cliente, nome do cliente, endereço do cliente, transportadora, ICMS e total da nota). Entidade“ITEM_NF” – Temos os dados (atributos) que compõem os elementos repetidos da estrutura original.

**Depois da aplicação da Primeira Forma Normal**, teremos o grupo **“ITEM_NF”,** contendo: **(#Número Nota Fiscal**, **#Código do Produto**, descrição do produto, valor do IPI, preço unitário do produto e quantidade vendida). Chave primária: Os campos (atributos) “Nr. Nota Fiscal” e o “Código do Produto”. Visualizando as ocorrências:

Tabela 3 – Entidade nota fiscal após a aplicação da primeira forma normal

Fonte: Elaborado pelo autora (2016)

### 2.3 Segunda Forma Normal (2FN)

Uma entidade está na segunda forma normal, se estiver na 1FN e quando todos os seus atributos não chave (atributos descritores) dependerem unicamente da chave. **Solução**: Separar os atributos repetidos que não fazem parte (dependência parcial) exclusivamente da chave primária e criar uma nova entidade.

### 2.4 Aplicando a 2FN no exemplo proposto

Observamos em nosso exemplo que o atributo “Descrição do Produto”, não depende da chave “Nr. Nota Fiscal e Código do Produto”. A descrição do produto depende apenas do “CÓDIGO DO PRODUTO”.

Já o atributo “QUANTIDADE VENDIDA” depende de forma total da chave primária “Nr. Nota Fiscal e Código do Produto”, pois a quantidade vendida só existe, quando item (Produto) for vendido. Percebemos, ainda, que a descrição do produto pode ser escrita de forma diferente em cada ocorrência nessa entidade (exemplo original).

NOTA: Essa técnica é utilizada em entidades que contêm mais de um atributo compondo a chave primária.

### Observamos outros problemas no modelo original:

- Só poderemos inserir detalhes sobre um “PRODUTO”, “CLIENTE” ou “TRANSPORTADORA” apenas quando uma “VENDA” (Nota Fiscal) for realizada.
- Quando uma “VENDA” (Nota Fiscal) for eliminada do cadastro, serão eliminados os dados do Cliente, Produto e Transportadora.
- Para atualizar os dados (características) do “CLIENTE”, teremos que pesquisar todas as ocorrências da “VENDA” (Nota Fiscal) e atualizá-los, um a um. Para um cliente com muitas vendas, serão necessárias várias atualizações redundantes.
**Entidade “PRODUTO”** – Contém os atributos que dependem do “CÓDIGO PRODUTO”.

### Visualizando as ocorrências:

Tabela 4 – Entidade produto

Fonte: Elaborado pela autora (2016)

Depois da aplicação da Segunda Forma Normal, teremos o grupo **“PRODUTO”** contendo os atributos: (**#Código do produto**, descrição do produto, valor do IPI e preço unitário do produto).

NOTA: Caso exista a necessidade de armazenar o valor unitário do produto como histórico de vendas, pode-se replicar o atributo “PRECO UNITARIO” na entidade “ITEM_NF” (Desnormalização), ou implementar uma entidade responsável por manter o preço unitário do produto historicamente.

**Entidade “ITEM_NF”** – Contém os elementos (atributos) originais, excluídos os atributos que são dependentes apenas do “PRODUTO”. A chave primária será o atributo participante da chave primária da tabela origem, nesse caso, os atributos “Nr. NOTA FISCAL“ e “CÓDIGO PRODUTO”. Visualizando as ocorrências:

Tabela 5 – Entidade item_nf após a aplicação da segunda forma normal

Fonte: Elaborado pela autora (2016)

NOTA: caso exista a necessidade de armazenar o valor unitário do produto como histórico de vendas, pode-se duplicar o atributo “PRECO UNITARIO” na entidade “ITEM_NF”.

### 2.5 Terceira Forma Normal (3FN)

Uma entidade está na terceira forma normal, se estiver na 2FN e quando todos os seus atributos não chave não dependem de nenhum outro atributo não chave. Em outras palavras, um atributo não deve depender de outro atributo (dependência transitiva). Isso ocorre normalmente em cálculos e em atributos “perdidos” na entidade errada. **Solução**: Devemos realizar a seguinte análise – se o atributo for resultado de um cálculo matemático, devemos simplesmente excluir esse atributo, uma vez que ele não acrescenta nada ao modelo de dados. Se for um grupo de informações

relacionadas, devemos aplicar a segunda forma normal. Se for um atributo “perdido”, devemos reconduzi-lo à entidade da qual depende.

NOTA: Muitas vezes, mantemos alguns atributos resultantes de cálculos, a fim de ter melhores resultados no momento da pesquisa dessas informações dentro da estrutura de armazenamento.

### 2.6 Aplicando a 3FN no exemplo proposto

Observamos, no nosso exemplo, que os dados do “CLIENTE” (CNPJ, nome, endereço) dependem funcionalmente do atributo “CNPJ”, o qual não faz parte da chave primária dessa entidade “NOTA FISCAL”. O mesmo ocorre com os dados da “TRANSPORTADORA”. **Entidade “NOTA_FISCAL”** – Contém os elementos (atributos) associados à chave primária “Nr. Nota fiscal”. O atributo “TOTAL DA NOTA” também foi retirado, por se tratar de um cálculo baseado nos atributos “QUANTIDADE VENDIDA” E “PREÇO UNITÁRIO”, existentes na entidade “ITEM_NF”. Visualizando as ocorrências:

Tabela 6 – Entidade nota fiscal

Fonte: Elaborado pela autora (2017)

**Entidades “TRANSPORTADORA” e “CLIENTE”** – Contêm os elementos (atributos) não dependentes da chave primária “Nr. Nota Fiscal”. Visualizando as ocorrências:

Tabela 7 – Entidade cliente após a aplicação da terceira forma normal

Fonte: Elaborado pela autora (2017)

Tabela 8 – Entidade transportadora após a aplicação da terceira forma normal

Fonte: Elaborado pela autora (2017)

### 3 OUTROS NÍVEIS DA FORMA NORMAL

Geralmente no modelo de dados aplica-se até a 3FN, porém pode ainda existir algum tipo de redundância e para isso tem a quarta Forma Normal (4FN), quinta Forma Normal (5FN) e Forma Normal de Boyce-Codd (FNBC). A Forma Normal de Boyce-Codd FNBC foi desenvolvida em 1975 por Raymond

F. Boyce e Edgar F. Codd para tratar determinados tipos de anomalias que não são tratadas pela 3FN como originalmente definido. Na 4FN é a ausência de dependências multivaloradas que ocorre quando um atributo não chave contém diversos valores para uma mesma chave, isso é chamado de dependência multivalorada. Ou seja, ocorre quando há a repetição de dois ou mais atributos não chave. Raramente restam redundâncias após a 4FN, quando então aplica-se a 5FN, quando se divide uma entidade em duas ou mais entidades para solucionar as redundâncias.
### 3.1 Trabalhando com atributos

### 3.2 Trabalhando com atributos compostos

Neste ponto da modelagem de dados, se faz necessário decompor atributos compostos em atributos “Atômicos” (únicos). Exemplo:

- Atributo composto “TELEFONE”, podemos decompor em: DDI + DDD + Nr. Telefone + Ramal.
- Atributo composto “ENDEREÇO”, podemos decompor em: Tipo de Logradouro, Nome do Logradouro, Número, complemento, Cep, Cidade, Estado, Bairro e País.

- Atributo composto “CNPJ”, podemos decompor em: Número do CNPJ, Número da filial CNPJ e o dígito verificador do CNPJ.
### 3.3 Trabalhando com atributos multivalorados

Neste ponto da modelagem de dados, os atributos multivalorados são transformados em entidades. Aplicando assim, a Primeira Forma Normal, na qual geramos novas entidades para os atributos que se repetem dentro da estrutura. Exemplo: Atributo multivalorado “ENDEREÇO”, podemos gerar as entidades:

- Estado.
- Cidade.
- Bairro.
- Endereço (logradouro).
- Tipo de Logradouro.

### 4 SÍNTESE DA NORMALIZAÇÃO

### 4.1 Benefícios da normalização

Obtém-se um nível maior de simplificação, reorganizando o conteúdo, removendo grupos repetitivos. Facilita a compreensão dos registros de dados e torna a aplicação de mudanças bem mais fácil do que nos casos em que os dados estão organizados em formas menos precisas. Reduz redundância de dados, tornando mais fácil manter as informações consistentes e seguras, diminuindo o total de espaço requerido para armazenar os dados.

### 4.2 Exemplificando a normalização

A figura “Exemplo de modelagem para normalização, primeira opção” apresenta o modelo lógico de dados, após a passagem das três formas normais, discorridas neste capítulo. Apresentamos também a decomposição do endereço e telefone. Na opção 1, o telefone foi implementado a partir da situação de m:n. Geramos uma entidade associativa, em que é possível compartilhar o mesmo telefone para pessoas diferentes. Observamos essa necessidade em empresas, por exemplo, onde várias pessoas compartilham o mesmo telefone, ou ainda em residências onde uma família possui um mesmo telefone fixo. Na entidade associativa, foi inserido o atributo ramal (opcional), caso estejamos falando do telefone de uma empresa, essa necessidade se aplica. SQL Developer Data Modeler: Engenharia da Informação.

### Opção 1:

Figura 2 – Exemplo de modelagem para normalização, primeira opção

Fonte: Elaborado pela autora (2016)

Na opção 2, temos a relação 1:n, entre cliente e telefone, ou seja, um cliente pode possuir vários telefones. Nessa implementação, se tivermos pessoas que trabalham na mesma empresa, compartilhando o mesmo fone, teremos o telefone cadastrado individualmente para cada pessoa. O ramal é mantido como um atributo opcional, uma vez que não se aplica a todas as situações. SQL Developer Data Modeler: Engenharia da Informação.

### Opção 2:

Figura 3 – Exemplo de modelagem para normalização, segunda opção

Fonte: Elaborado pela autora (2016)

. SQL Developer Data Modeler: Engenharia da Informação **Exemplo: Normalização do Endereço** Na Figura “Exemplo de modelagem para normalização”, decompomos o endereço em várias tabelas e campos. O nível de decomposição sempre está associado à necessidade de negócio. Portanto, poderemos nos deparar com diferentes modelos de dados, representando a fragmentação do endereço. Na decomposição, criamos as tabelas:

- “Estado” – Representa todos os estados da Federação brasileira.
- “Cidade” – Representa todas as cidades existentes em cada estado.
- “Bairro” – Representa todos os bairros existentes em cada cidade.
- “Endereço” – Representa o nome do logradouro, existente em cada bairro.

- “Tipo_Logradouro” – Representa o tipo de logradouro, exemplo: rua, avenida, praça, travessa etc.
- “Cliente_Endereco”-Representa a entidade associativa que permite compartilhar um mesmo endereço para várias pessoas, e representar a necessidade de uma pessoa possuir vários endereços, por exemplo: residencial, comercial, entrega, correspondência. Nesta tabela, foi inserido o campo complemento, permitindo o preenchimento
desse dado, quando se aplicar.

Figura 4 – Exemplo de modelagem para normalização

Fonte: Elaborado pela autora (2016)

SQL Developer Data Modeler: Engenharia da Informação **Exemplo: Normalização do Telefone** Na figura “Exemplo de modelagem para normalização (2)”, decompomos o telefone, e criamos as tabelas:

- “TIPO_FONE” – Representa o tipo de telefone, exemplo: residencial, comercial, recados, celular.

- “TELEFONE” – Representa todos os telefones cadastrados, pertencentes a uma ou mais pessoas.
- “CLIENTE_FONE” – Representa a entidade associativa, que permite compartilhar um mesmo telefone para várias pessoas, e representar a necessidade de uma pessoa possuir vários telefones, por exemplo: residencial, comercial, celular, recados. Nesta tabela, foi inserido o campo ramal, permitindo o preenchimento desse
dado, onde isso se aplicar. **Opção 1:**

Figura 5 – Exemplo de modelagem para normalização (2)

Fonte: Elaborado pela autora (2016), adaptado por FIAP (2017)

SQL Developer Data Modeler: Engenharia da Informação Exemplo: Normalização do Telefone Na Figura “Exemplo de modelagem para normalização, segunda opção (2)”, decompomos o telefone e criamos as tabelas:

- “TIPO_FONE” – Representa o tipo de telefone, exemplo: residencial, comercial, recados, celular.
- “TELEFONE” – Representa todos os telefones cadastrados, pertencentes a um único cliente. Nesse caso, o telefone é cadastrado individualmente para cada pessoa. Nesta tabela foi inserido o campo ramal, permitindo o preenchimento desse
dado, quando isso se aplicar. **Opção 2:**

Figura 6 – Exemplo de modelagem para normalização, segunda opção (2)

Fonte: Elaborado pela autora (2016)

**ATENÇÃO**: a normalização pode ser feita de formas diferentes, de acordo com as necessidades de negócio.

### 5 ROTEIRO DE APOIO PARA APLICAÇÃO DA NORMALIZAÇÃO

- Decompor a entidade em uma ou mais entidades, sem grupos repetitivos.
- Destacar um ou mais atributos como chave primária da(s) nova(s) entidade(s), e esse será concatenado com a chave primária da
**1FN** entidade original.

- Estabelecer o relacionamento e a cardinalidade entre a(s) nova(s) entidade(s) gerada(s) e a entidade geradora.
- Criar relacionamentos 1:N entre a entidade original e a entidade criada.
- Para entidades que contenham chaves primárias concatenadas, destacar os atributos que tenham dependência parcial em relação à chave primária concatenada.
- Criar uma entidade que conterá esses atributos, e que terá como chave primária o(s) atributo(s) do(s) qual(quais) se tenha dependência
**2FN** parcial.

- Serão criadas tantas entidades quantos forem os atributos da chave primária concatenada, que gerem dependência parcial.
- Estabelecer o relacionamento e a cardinalidade entre a(s) nova(s) entidade(s) gerada(s) e a entidade geradora.
- Verificar se existem atributos que sejam dependentes transitivos de outros que não pertencem à chave primária, sendo ela concatenada ou não, bem como atributos que sejam dependentes de cálculo realizado a partir de outros atributos.
**3FN**

- Destacar os atributos com dependência transitiva, gerando uma nova entidade com esse atributo, cuja chave primária seja o atributo que originou a dependência.
- Eliminar os atributos obtidos por cálculos realizados a partir de outros atributos.

### CONCLUSÃO

Com os conceitos apresentados juntamente com a aplicação das três Formas Normais, seu modelo de dados já tem a estabilidade garantida, recordando tudo que vimos até agora, o MER permite a descrição dos elementos como entidades, atributos, identificadores únicos, relacionamentos, cardinalidade e normalização, concluído essa etapa, ou seja, o modelo conceitual. A próxima etapa é o modelo lógico, não daremos spoiler, está curioso para descobrir para que serve o modelo lógico relacional? Avance para o próximo capítulo!

### REFERÊNCIAS

ELMASRI, R.; NAVATHE, S. B. **Sistemas de Banco de Dados**: Fundamentos e Aplicações. 6. ed. São Paulo: Pearson Addison Wesley, 2011. HEUSER, C. A. **Projeto de Banco de Dados**. 6. ed. Rio Grande do Sul: Bookman,

2009. v. 4. (Série Livros Didáticos) MACHADO, Felipe Nery R. **Banco de Dados**: Projeto e Implementação. 2. ed. São Paulo: Érica, 2008. PUGA, S.; FRANÇA, E.; GOYA, M. **Banco de Dados**: Implementação em SQL, PL/SQL e Oracle 11g. 1. ed. São Paulo: Pearson Education do Brasil, 2013. SILBERSCHATZ, A.; KORTH, H. F.; SUDARSHAN, S. **Sistema de Banco de Dados**.
4. ed. Rio de Janeiro: Campus, 2006.