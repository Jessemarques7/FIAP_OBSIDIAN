Banco de dados e sua integridade referencial

## UTILIZANDO A PRÁTICA COM BASE NA TEORIA

# BANCO DE DADOS E SUA INTEGRIDADE

# REFERENCIAL

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Representação das linhas da tabela PESSOA........................................ 6

Figura 2 – Representação das linhas da tabela CLIENTE........................................ 6

Figura 3 – Mensagem de erro, devido a violação de restrição de integridade.......... 7

Figura 4 – Imagem ilustrativa da aplicação da cláusula SET NULL......................... 9

Figura 5 – Imagem ilustrativa da aplicação da cláusula SET DEFAULT.................. 10

Figura 6 – Modelo de Dados Físico ou Relacional, relação entre as tabelas Pessoa,

Pessoa_Fisica e Pessoa_Juridica............................................................................. 11

Figura 7 – Representação das linhas da tabela PESSOA........................................ 12

Figura 8 – Representação das linhas da tabela PESSOA_FISICA.......................... 12

Figura 9 – Representação das linhas da tabela PESSOA_JURIDICA..................... 12

Figura 10 – Mensagem de erro, devido a violação de restrição de integridade........ 13

Figura 11 – Modelo de Dados Físico ou Relacional, relação entre as tabelas

Departamento, Funcionário e Dependente............................................................... 14

Figura 12 – Representação das linhas da tabela DEPARTAMENTO....................... 14

Figura 13 – Representação das linhas da tabela FUNCIONARIO............................ 15

Figura 14 – Representação das linhas da tabela DEPENDENTE............................ 15

Figura 15 – Representação das linhas da tabela DEPARTAMENTO....................... 16

Figura 16 – Representação das linhas da tabela FUNCIONARIO............................ 16

Figura 17 – Representação das linhas da tabela DEPENDENTE............................ 16

Figura 18 – Modelo de Dados Físico ou Relacional, relação recursiva na tabela

Funcionario................................................................................................................ 18

Figura 19 – Representação das linhas da tabela FUNCIONARIO............................ 18

Figura 20 – Representação das linhas da tabela FUNCIONARIO............................ 19

### LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Exemplo de código-fonte SQL, para deleção de uma chave
primária ..................................................................................................................... 6
Código-fonte 2 – Exemplo de código-fonte SQL, para deleção de uma chave
primária, considerando a regra implicita NO ACTION .............................................. 13
Código-fonte 3 – Exemplo de código-fonte SQL, para deleção de uma chave
primária, utilizando a cláusula CASCADE................................................................. 15
Código-fonte 4 – Exemplo de código-fonte SQL, para criação de tabes e constraints,
considerando as ações referenciais.......................................................................... 17
Código-fonte 5 – Exemplo de código-fonte SQL, para deleção de uma chave
primária, utilizando a cláusula SET NULL................................................................. 19
Código-fonte 6 – Exemplo de código-fonte SQL, para criação de tabes e constraints,
considerando as ações referenciais.......................................................................... 20

### SUMÁRIO

1 BANCO DE DADOS E SUA INTEGRIDADE REFERENCIAL............................... 5

1.1 Restrições de integridade referencial.................................................................. 5
1.1.1 Exemplo de tentativa de exclusão de uma linha que possui uma chave primária
referenciada por outras linhas em tabelas relacionadas........................................... 5

1.1.2 Ações Referenciais-Cláusula CASCADE....................................................... 7
1.1.3 Ações Referenciais-Cláusula RESTRICT...................................................... 8
1.1.4 Ações Referenciais-Cláusula NO ACTION.................................................... 8
1.1.5 Ações Referenciais-Cláusula SET NULL....................................................... 9
1.1.6 Ações Referenciais-Cláusula SET DEFAULT................................................ 9
1.1.7 Exemplos da implementação de ações referenciais........................................ 11
1.1.7.1 Exemplo: NO ACTION .................................................................................. 11
1.1.7.2 Exemplo: CASCADE..................................................................................... 13
1.1.7.3 Exemplo: SET NULL..................................................................................... 17
CONCLUSÃO............................................................................................................ 21
REFERÊNCIAS......................................................................................................... 22
GLOSSÁRIO............................................................................................................. 23

### 1 BANCO DE DADOS E SUA INTEGRIDADE REFERENCIAL

Vamos iniciar o assunto que trata de comandos DDL – Integridade referencial, sim aqui você vai perceber por que a brincadeira com o título do capítulo, avance e descubra mais!

### 1.1 Restrições de integridade referencial

Um banco de dados impõe restrições referenciais para garantir a integridade dos dados quando as linhas de uma tabela são alteradas ou excluídas. Se as linhas dependentes nas tabelas referenciadas ainda existem, essas referências devem ser consideradas. O SQL:2003 especifica cinco diferentes ações referenciais que devem ter lugar em tais ocorrências, são elas:

- Cascade
- Restrict
- No Action
- Set Null
- Set Default Usando restrições de integridade referencial é possível definir as ações que o
SGBD toma quando o usuário tenta excluir ou atualizar uma chave para a qual apontam as chaves estrangeiras existentes.

### 1.1.1 Exemplo de tentativa de exclusão de uma linha que possui uma chave

### primária referenciada por outras linhas em tabelas relacionadas

O exemplo abaixo apresenta a relação entre a tabela “PESSOA” e a tabela “CLIENTE”. Observe o conteúdo da tabela “PESSOA”:

Figura 1 – Representação das linhas da tabela PESSOA

Fonte: Elaborado pelo autor (2016)

Observe o conteúdo da tabela “CLIENTE”:

Figura 2 – Representação das linhas da tabela CLIENTE

Fonte: Elaborado pelo autor (2016)

Veja que os clientes de código 4, 5 e 6 (representam chaves estrangeiras), referenciam as respectivas pessoas, com respectivos códigos 4, 5 e 6 (chaves primárias) na tabela PESSOA. Se tentarmos eliminar a chave primária de código igual a 4, na tabela PESSOA, nos depararemos com a seguinte mensagem de erro: Código-fonte:

**DELETE FROM** T_AM_PESSOA **WHERE** CD_PESSOA = 4;

Código-fonte 1 – Exemplo de código-fonte SQL, para deleção de uma chave primária

Fonte: Elaborado pelo autor (2016)

Mensagem de erro:

Figura 3 – Mensagem de erro, devido a violação de restrição de integridade

Fonte: Elaborado pelo autor (2016)

**IMPORTANTE**:

A mensagem de erro informa que ocorreu a violação de restrição de integridade “FK_AM_PESSOA_CLIENTE”, ou seja, o SGBD encontrou um ou mais registros associados a chave primária em questão. Quando isto ocorre, o SGBD não permite a deleção da chave primária. Caso a deleção fosse permitida, teríamos um registro apontando para uma chave primária inexistente, o que tornaria o banco de dados inconsistente.

### 1.1.2 Ações Referenciais-Cláusula CASCADE

Deve ser usada com muito critério quando construímos um banco de dados, pelos riscos de sua utilização, porém são de grande valia na garantia de integridade referencial no banco de dados.

A utilização da cláusula **ON DELETE CASCADE** especifica que se houver uma tentativa de apagar uma linha com uma chave primária referenciada por chaves estrangeiras em linhas existentes em outras tabelas, também serão apagadas todas as linhas que contêm essas chaves estrangeiras, como se fosse um efeito cascata.

A cláusula **ON UPDATE CASCADE** especifica que se uma tentativa for feita para atualização de um valor de chave em uma linha, na qual o valor de chave é referenciado pelas chaves estrangeiras em linhas existentes em outras tabelas, todos os valores que constituem a chave estrangeira serão igualmente atualizados no novo valor especificado para a chave.

Podem ser utilizadas as duas cláusulas juntas.

### 1.1.3 Ações Referenciais-Cláusula RESTRICT

Esta opção **não** permite a exclusão/alteração na tabela pai de um registro cuja chave primária exista em alguma tabela filha. A verificação é feita antes de executar a instrução de exclusão/alteração.

### Importante:

**Na alteração** – Se qualquer linha em uma tabela dependente violar a restrição de chave estrangeira, a transação será revertida.

**Na deleção** – Se qualquer linha em uma tabela dependente violar a restrição de chave estrangeira, a transação será revertida.

### 1.1.4 Ações Referenciais-Cláusula NO ACTION

Esta opção **não** permite a exclusão/alteração na tabela pai de um registro cuja chave primária exista em alguma tabela filha, NO ACTION é a regra de atualização implícita. A verificação é feita após a execução da instrução de exclusão/alteração. Se a regra de atualização for NO ACTION, serão verificadas as tabelas dependentes com relação às restrições de chave estrangeira após todas as exclusões terem sido executadas, mas antes dos gatilhos serem executados. Se alguma linha de tabela dependente violar a restrição de chave estrangeira, a instrução será rejeitada.

### Importante:

**Na alteração** – NO ACTION é a regra de atualização implícita.

NO ACTION significa que, se uma chave estrangeira é atualizada com um valor não nulo, o valor de atualização deve corresponder a um valor na chave primária da tabela pai, quando a instrução de atualização for concluída.

Se a atualização não corresponde a um valor na chave primária da tabela pai, a declaração é rejeitada.

### 1.1.5 Ações Referenciais-Cláusula SET NULL

Altera o conteúdo da coluna (chave estrangeira) para nulo, perdendo a referência, sem deixar valores inconsistentes, caso a coluna correspondente à chave estrangeira permita nulos.

Figura 4 – Imagem ilustrativa da aplicação da cláusula SET NULL

Fonte: Elaborado pelo autor (2016)

**IMPORTANTE:** é necessário que as chaves estrangeiras estejam definidas com a restrição NULL para que a ação referencial possa ser realizada.

### 1.1.6 Ações Referenciais-Cláusula SET DEFAULT

Altera o conteúdo da coluna (chave estrangeira) para o valor especificado na cláusula default, se houver.

Figura 5 – Imagem ilustrativa da aplicação da cláusula SET DEFAULT

Fonte: Elaborado pelo autor (2016)

A cláusula SET DEFAULT especifica que se uma tentativa for feita para exclusão de uma linha com uma chave referenciada por chaves estrangeiras em linhas existentes de outras tabelas, todos os valores que constituem a chave estrangeira nas linhas referenciadas serão definidos como seus valores padrão. Todas as colunas de chave estrangeira precisam ter uma definição padrão para que essa restrição seja executada. Se a coluna for anulável e não houver nenhum valor padrão explícito definido, NULL se tornará o valor padrão implícito para a coluna. Todos os valores não nulos definidos por ON DELETE SET DEFAULT ou ON UPDATE SET DEFAULT precisam conter valores correspondentes na tabela primária para poder manter a validade da chave estrangeira.

### 1.1.7 Exemplos da implementação de ações referenciais

### 1.1.7.1 Exemplo: NO ACTION

O modelo de dados físico ou relacional, abaixo, apresenta o relacionamento entre as tabelas “PESSOA”, “PESSOA_FISICA” e “PESSOA_JURIDICA”. Como estamos apresentando uma herança, as tabelas “PESSOA_FISICA” e “PESSOA_JURIDICA” são extensões da tabela “PESSOA”, ou seja, tanto “PESSOA_FISICA” quanto “PESSOA_JURIDICA” herdam os atributos de “PESSOA”. Portanto, em cada uma das relações apresentadas, cada ocorrência das entidades “PESSOA_FISICA” e “PESSOA_JURIDICA” está associada à “PESSOA” obrigatoriamente. Observe que existe dependência em cada uma destas relações.

Figura 6 – Modelo de Dados Físico ou Relacional, relação entre as tabelas Pessoa, Pessoa_Fisica e

Pessoa_Juridica

Fonte: Elaborado pelo autor (2017)

A partir desta situação, se utilizarmos a cláusula NO ACTION (regra implicita para exclusões e alterações), quando ocorrer deleções ou alterações, a ação de

deleção ou alteração será efetivada, caso não ocorra violação de integridade, ou seja, somente será possível eliminar uma pessoa caso não exista uma pessoa física ou jurídica associada a ela. Somente será possível alterar uma chave estrangeira para um valor válido de chave. Observe o conteúdo de cada tabela **antes** de realizar a deleção utilizando a regra implicita **NO ACTION**:

- **Tabela “PESSOA”:**
Figura 7 – Representação das linhas da tabela PESSOA

Fonte: Elaborado pelo autor (2017)

- **Tabela “PESSOA_FISICA”**
Figura 8 – Representação das linhas da tabela PESSOA_FISICA

Fonte: Elaborado pelo autor (2017)

- **Tabela “PESSOA_JURIDICA”**
Figura 9 – Representação das linhas da tabela PESSOA_JURIDICA

Fonte: Elaborado pelo autor (2017)
 O código abaixo realizará a deleção considerando a regra implícita **NO**
**ACTION**.

Código-fonte:

**DELETE FROM** T_PESSOA **WHERE** CD_PESSOA = 1**;**

Código-fonte 2 – Exemplo de código-fonte SQL, para deleção de uma chave primária, considerando a regra implicita NO ACTION

Fonte: Elaborado pelo autor (2017)

Utilizando a regra implícita NO ACTION, observamos que ao executar a linha de comando acima, nos deparamos com um erro relativo à violação de integridade referencial. Mensagem de erro:

Figura 10 – Mensagem de erro, devido a violação de restrição de integridade

Fonte: Elaborado pelo autor (2017)

A mensagem de erro informa que ocorreu a violação de restrição de integridade “FK_PESSOA_FISICA”, ou seja, o SGBD encontrou um ou mais registros associados à chave primária em questão.

Para o uso da opção implícita **NO ACTION**, não é necessário inserir nenhum código adicional no momento da criação das tabelas.

### 1.1.7.2 Exemplo: CASCADE

O modelo de dados físico ou relacional abaixo, apresenta o relacionamento entre as tabelas “DEPARTAMENTO” e “FUNCIONÁRIO” e entre as tabelas “FUNCIONARIO” e “DEPENDENTE”. Na relação entre “DEPARTAMENTO” e “FUNCIONARIO”, cada um dos funcionários está associado a um departamento obrigatoriamente, o que também ocorre na relação entre “FUNCIONARIO” e “DEPENDENTE”, cada dependente está associado a um funcionário obrigatoriamente. Observe que existe dependência em cada uma destas relações.

Figura 11 – Modelo de Dados Físico ou Relacional, relação entre as tabelas Departamento,

Funcionário e Dependente

Fonte: Elaborado pelo autor (2017)

Observe que cada um dos funcionários está associado a um departamento obrigatoriamente, portanto, se utilizarmos a cláusula cascade, quando ocorrer a deleção de um departamento, todos os funcionários associados a este departamento serão excluídos.

Por analogia, ocorrerá o mesmo entre a tabela funcionário e dependente, cada um dos dependentes está associado a um funcionário obrigatoriamente, se utilizarmos a cláusula cascade, quando um funcionário for deletado, todos os dependentes associados a estes funcionários serão excluídos.

Observe o conteúdo de cada tabela **antes de realizar a deleção em cascata**:

- **Tabela “DEPARTAMENTO”**
Figura 12 – Representação das linhas da tabela DEPARTAMENTO

Fonte: Elaborado pelo autor (2017)

- **Tabela “FUNCIONARIO”**

Figura 13 – Representação das linhas da tabela FUNCIONARIO

Fonte: Elaborado pelo autor (2017)

- **Tabela “DEPENDENTE”**
Figura 14 – Representação das linhas da tabela DEPENDENTE

Fonte: Elaborado pelo autor (2017)
 O código abaixo realizará a deleção em cascata em função das ações
referenciais. Código-fonte:

**DELETE FROM** T_DEPTO **WHERE** CD_DEPTO=1**;**

Código-fonte 3 – Exemplo de código-fonte SQL, para deleção de uma chave primária, utilizando a cláusula CASCADE

Observe o conteúdo de cada tabela **depois** de realizar a deleção em cascata: Na tabela “DEPARTAMENTO”, não há mais o registro referente ao departamento de código igual a 1.

Figura 15 – Representação das linhas da tabela DEPARTAMENTO

Fonte: Elaborado pelo autor (2017)

Na tabela “FUNCIONARIO”, os funcionários (Maria Antonia e Joaquina Ramalho) associados ao departamento de código igual a 1, também foram excluídos.

Figura 16 – Representação das linhas da tabela FUNCIONARIO

Fonte: Elaborado pelo autor (2017)

Na tabela “DEPENDENTE”, os dependentes (Joãozinho, Mariazinha e Manoel) associados aos funcionários que eram do departamento de código igual a 1, também foram excluídos.

Figura 17 – Representação das linhas da tabela DEPENDENTE

Fonte: Elaborado pelo autor (2017)

Abaixo demonstramos o código-fonte, na linguagem SQL, necessário para implementação, utilizando a cláusula CASCADE.

**CREATE TABLE** T_DEPTO **(** cd_depto NUMBER(3) NOT NULL, ds_depto VARCHAR2(30) NOT NULL **);**

**ALTER TABLE** T_DEPTO **ADD CONSTRAINT** PK_DEPTO **PRIMARY KEY (**cd_depto**);**

### CREATE TABLE T_FUNCIONARIO

**(** nr_matricula NUMBER(4) NOT NULL, cd_depto NUMBER(3) NOT NULL, nm_func VARCHAR2(60) NOT NULL, dt_nasc DATE NOT NULL, dt_admissao DATE NOT NULL, vl_salario NUMBER(7,2) NOT NULL **);**

**ALTER TABLE** T_FUNCIONARIO **ADD CONSTRAINT** PK_FUNC **PRIMARY KEY (**nr_matricula**);**

### CREATE TABLE T_DEPENDENTE

**(** cd_dependente NUMBER(3) NOT NULL, nr_matricula NUMBER(4) NOT NULL, nm_dependente VARCHAR2(60) NOT NULL, dt_nascimento DATE NOT NULL **);**

**ALTER TABLE** T_DEPENDENTE **ADD CONSTRAINT** PK_DEPENDENTE **PRIMARY KEY (**nr_matricula, cd_dependente**);**

**ALTER TABLE** T_FUNCIONARIO **ADD CONSTRAINT** FK_DEPTO_FUNC **FOREIGN KEY (**cd_depto**)** **REFERENCES** T_DEPTO (cd_depto) **ON DELETE CASCADE;**

**ALTER TABLE** T_DEPENDENTE **ADD CONSTRAINT** FK_FUNC_DEP **FOREIGN KEY (**nr_matricula**)** **REFERENCES** T_FUNCIONARIO (nr_matricula) **ON DELETE CASCADE**;

Código-fonte 4 – Exemplo de código-fonte SQL, para criação de tabes e constraints, considerando as ações referenciais

Fonte: Elaborado pelo autor (2017)

### 1.1.7.3 Exemplo: SET NULL

O modelo de dados físico ou relacional abaixo, apresenta o relacionamento recursivo na tabela “FUNCIONARIO”.

Nesta situação apresentada, temos funcionários associados obrigatoriamente a outros funcionários que desempenham papel de gerência em uma determinada empresa.

Figura 18 – Modelo de Dados Físico ou Relacional, relação recursiva na tabela Funcionario

Fonte: Elaborado pelo autor (2017)

A partir desta situação, se utilizarmos a cláusula SET NULL, quando ocorrer a deleção ou alteração de uma chave primária, que possui ocorrências associadas a ela, a chave estrangeira correspondente será preenchida com o valor NULO, desta forma, a ocorrência anteriormente associada perderá a referência, mas não teremos valores inconsistentes.

Observe o conteúdo de cada tabela **antes de realizar a deleção utilizando a** **cláusula SET NULL**:

- **Tabela “FUNCIONARIO”**
Figura 19 – Representação das linhas da tabela FUNCIONARIO

Fonte: Elaborado pelo autor (2017)

O código abaixo realizará a deleção considerando a cláusula SET NULL, durante a aplicação das ações referenciais. Código-fonte:

**DELETE FROM** T_FUNCIONARIO **WHERE** nr_matricula = 3**;**

Código-fonte 5 – Exemplo de código-fonte SQL, para deleção de uma chave primária, utilizando a cláusula SET NULL

Fonte: Elaborado pelo autor (2016)

Observe o conteúdo de cada tabela **depois** de realizar a deleção utilizando a cláusula SET NULL: Na tabela “FUNCIONARIO”, não há mais o registro referente ao número de matrícula igual a 3. Todos os funcionários que estavam associados ao gerente (número de matrícula do gerente), igual a 3, tiveram seu conteúdo alterado para o valor igual a NULL.

Figura 20 – Representação das linhas da tabela FUNCIONARIO

Fonte: Elaborado pelo autor (2017)

Abaixo, demonstramos o código-fonte na linguagem SQL, necessário para implementação, utilizando a cláusula SET NULL.

**CREATE TABLE** T_FUNCIONARIO **(** nr_matricula NUMBER (5) NOT NULL, cd_depto NUMBER (4) NOT NULL, cd_cargo NUMBER (4) NOT NULL, nr_matricula_gerente NUMBER (5) NULL, nm_funcionario VARCHAR2 (60) NOT NULL, nr_cpf NUMBER (11) NOT NULL, nr_rg CHAR (10) NOT NULL **) ;**

**ALTER TABLE** T_FUNCIONARIO **ADD CONSTRAINT** PK__FUNCIONARIO **PRIMARY KEY (** nr_matricula **) ;**

**ALTER TABLE** T_FUNCIONARIO **ADD CONSTRAINT** FK_FUNC_GERENTE **FOREIGN KEY (** nr_matricula_gerente **)** **REFERENCES** T_FUNCIONARIO ( nr_matricula ) **ON DELETE SET NULL ;**

Código-fonte 6 – Exemplo de código-fonte SQL, para criação de tabes e constraints, considerando as ações referenciais

Fonte: Elaborado pelo autor (2017)

### CONCLUSÃO

Agora que a essa altura você já sabe a importância de manter a integridade referencial de seu banco de dados, se você precisar gerar valores autonuméricos, ou seja, sequências, e mais, se precisar excluí-las ou alterá-las o próximo conteúdo irá ajudá-lo nessa demanda. Descubra muito mais avançando para o próximo capítulo.

### REFERÊNCIAS

ELMASRI, R.; NAVATHE, S.B. **Sistemas de Banco de Dados**: Fundamentos e Aplicações. 6. ed. São Paulo: Pearson Addison Wesley, 2011. HEUSER, C.A. **Projeto de Banco de Dados. Série Livros Didáticos**. v. 4. 6. ed. Rio Grande do Sul: Bookman, 2009. MACHADO, Felipe Nery R. **Banco de Dados-Projeto e Implementação**. 2. ed. São Paulo: Érica, 2004. PRICE, J. **Oracle Database 11g SQL**. São Paulo: Bookman, 2009. PUGA, S.; FRANÇA, E.; GOYA, M. **Banco de Dados**: Implementação em SQL, PL/SQL e Oracle 11g. São Paulo: Pearson Education do Brasil, 2013. SILBERSCHATZ, A; KORTH, H. F.; SUDARSHAN, S. **Sistema de Banco de Dados**.

5. ed. Rio de Janeiro: Campus, 2006.

### GLOSSÁRIO

Comando da linguagem SQL, responsável por DELETE eliminar registros ou linhas das tabelas.