## Automação de testes

# AUTOMAÇÃO DE TESTES

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

## LISTA DE FIGURAS

Figura 1 – Exemplo de cenário de requisição bem-sucedida................................... 11

Figura 2 – Exemplo de cenário de requisição falha.................................................. 11

Figura 3 – Docker images......................................................................................... 14

Figura 4 – Verificando status serviço........................................................................ 15

Figura 5 – Novo projeto............................................................................................. 16

Figura 6 – Sistema de construção............................................................................. 17

Figura 7 – Seleção JDK ............................................................................................ 17

Figura 8 – Informações do projeto............................................................................ 18

Figura 9 – Criando projeto......................................................................................... 18

Figura 10 – Settings Intellij........................................................................................ 19

Figura 11 – Plugin cucumber java Intellij................................................................... 19

Figura 12 – Plugin lombok Intellij.............................................................................. 20

Figura 13 – Aplicando plugins................................................................................... 20

Figura 14 – Editor inspections Intellij......................................................................... 21

Figura 15 – Proofreading typo Intellij......................................................................... 21

Figura 16 – Aplicando inspections............................................................................ 21

Figura 17 – Arquitetura automação........................................................................... 26

Figura 18 – Steps cadastro bem-sucedido................................................................ 28

Figura 19 – Configurando steps cadastro bem-sucedido.......................................... 29

Figura 20 – Steps cadastro bem-sucedido gerados.................................................. 29

Figura 21 – Executando teste cadastro bem-sucedido............................................. 41

Figura 22 – Cadastro bem-sucedido passou............................................................ 42

Figura 23 – Cadastro bem-sucedido com falha........................................................ 42

Figura 24 – Steps cadastro sem sucesso................................................................. 46

Figura 25 – Configurando steps cadastro sem sucesso........................................... 46

Figura 26 – Executando teste cadastro sem sucesso............................................... 49

Figura 27 – Cadastro sem sucesso passou.............................................................. 49

Figura 28 – Cadastro sem sucesso com falha.......................................................... 49

Figura 29 – Steps deletar uma entrega..................................................................... 52

Figura 30 – Configurando steps deletar uma entrega............................................... 53

Figura 31 – Executando teste para deletar uma entrega.......................................... 57

Figura 32 – Deletar uma entrega que passou........................................................... 57

Figura 33 – Gerador json schema............................................................................. 60

Figura 34 – Gerando arquivo json schema............................................................... 61

Figura 35 – Steps validação contrato........................................................................ 65

Figura 36 – Configurando steps validação contrato.................................................. 65

Figura 37 – Executando teste validação contrato..................................................... 71

Figura 38 – Teste validação contrato passou........................................................... 71

Figura 39 – Teste validação contrato com falha....................................................... 72

Figura 40 – Tag @regressivo.................................................................................... 74

Figura 41 – Tag @padrão......................................................................................... 74

Figura 42 – Classe TestRunner ................................................................................ 77

Figura 43 – Resultado TestRunner........................................................................... 77

Figura 44 – Relatório html......................................................................................... 78

Figura 45 – Resultado TestRunner com hook........................................................... 82

Figura 46 – Mvn clean test........................................................................................ 84

Figura 47 – Pasta workflow....................................................................................... 86

Figura 48 – Github actions sucesso.......................................................................... 89

Figura 49 – Github actions summary sucesso.......................................................... 89

Figura 50 – Github actions falha............................................................................... 90

Figura 51 – Github actions summary falha................................................................ 90

## LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Configurando arquivo pom.xml...................................................... 24
Código-fonte 2 – Cadastro bem-sucedido de entrega feature.................................. 27
Código-fonte 3 – Cadastro bem-sucedido de entrega steps..................................... 30
Código-fonte 4 – Modelo de entrega......................................................................... 32
Código-fonte 5 – Cadastro service variáveis iniciais................................................. 33
Código-fonte 6 – Cadastro service método setFieldsDelivery()................................ 34
Código-fonte 7 – Cadastro service método createDelivery().................................... 35
Código-fonte 8 – Cadastro service funcional............................................................ 37
Código-fonte 9 – Cadastro steps objeto cadastroEntregasService........................... 38
Código-fonte 10 – Cadastro steps chamando setFieldsDelivery()............................ 39
Código-fonte 11 – Cadastro steps chamando createDelivery()................................ 39
Código-fonte 12 – Cadastro steps validando status code......................................... 40
Código-fonte 13 – Cadastro steps funcional............................................................. 41
Código-fonte 14 – Resposta de erro ao passar dados inválidos............................... 44
Código-fonte 15 – Cadastro sem sucesso de entrega feature.................................. 44
Código-fonte 16 – Novo passo de validação de mensagem erro............................. 45
Código-fonte 17 – Código step de validação de mensagem de erro........................ 47
Código-fonte 18 – Ajuste no step de validação de mensagem de erro..................... 47
Código-fonte 19 – Modelo de mensagem de erro..................................................... 47
Código-fonte 20 – Código validação de mensagem de erro implementado............. 48
Código-fonte 21 – Adicionando cadastro bem-sucedido como contexto.................. 51
Código-fonte 22 – Novos passos de deleção de entrega feature............................. 51
Código-fonte 23 – Código steps de deleção de entrega........................................... 53
Código-fonte 24 – Ajuste no step de deleção de entrega......................................... 54
Código-fonte 25 – Cadastro service método retrieveIdDelivery()............................. 54
Código-fonte 26 – Cadastro service método deleteDelivery()................................... 55
Código-fonte 27 – Cadastro steps chamando retrieveIdDelivery()........................... 55
Código-fonte 28 – Cadastro steps chamando deleteDelivery()................................. 56
Código-fonte 29 – Atualizando pom.xml................................................................... 59
Código-fonte 30 – Base do contrato.......................................................................... 60
Código-fonte 31 – Contrato finalizado....................................................................... 62
Código-fonte 32 – Validar contrato cadastro bem-sucedido feature inicial............... 64
Código-fonte 33 – Novos passos validar contrato cadastro bem-sucedido feature.. 64
Código-fonte 34 – Código steps de validação de contrato........................................ 66
Código-fonte 35 – Ajuste no step validação de contrato........................................... 66
Código-fonte 36 – Cadastro service variáveis teste de contrato............................... 67
Código-fonte 37 – Cadastro service método loadJsonFromFile()............................. 67
Código-fonte 38 – Cadastro service método setContract()....................................... 68
Código-fonte 39 – Cadastro service método validateResponseAgainstSchema().... 69
Código-fonte 40 – Cadastro steps chamando setContract()..................................... 69
Código-fonte 41 – Cadastro steps chamando validateResponseAgainstSchema().. 70
Código-fonte 42 – Criando TestRunner.................................................................... 76
Código-fonte 43 – Criando hook............................................................................... 80
Código-fonte 44 – TestRunner com hook................................................................. 81
Código-fonte 45 – Build plugins pom.xml.................................................................. 83
Código-fonte 46 – Arquivo ci.yml .............................................................................. 87

## LISTA DE COMANDOS DE PROMPT DO SISTEMA OPERACIONAL

Comando de prompt 1 – Clonando o projeto............................................................ 14
Comando de prompt 2 – Acessando diretório........................................................... 14
Comando de prompt 3 – Construindo imagem docker.............................................. 14
Comando de prompt 4 – Listando as imagens docker.............................................. 14
Comando de prompt 5 – Executando container........................................................ 15
Comando de prompt 6 – Verificando execução........................................................ 15
Comando de prompt 7 – Acessando diretório testes automatizados........................ 83
Comando de prompt 8 – Mvn clean test................................................................... 83

## SUMÁRIO

1 AUTOMAÇÃO DE TESTES................................................................................... 7

1.1 O que é BDD (Gherkin)....................................................................................... 7
1.1.1 Como surgiu o BDD e seus frameworks.......................................................... 7
1.1.2 Documentação do framework BDD (Cucumber).............................................. 8
1.1.3 Entendendo as diferenças e vantagens do TDD e BDD (Gherkin).................. 9
1.2 Escrevendo casos de teste em BDD (Gherkin)................................................... 10
1.2.1 Como pensar nos cenários de teste BDD (Gherkin)........................................ 10
1.2.2 Como escrever os cenários de teste em BDD (Gherkin)................................. 11
1.2.3 Boas práticas nas escritas dos cenários de teste em BDD (Gherkin).............. 12
1.3 Configurando o ambiente.................................................................................... 13
1.3.1 Instalando e configurando a IDE (IntelliJ)........................................................ 16
1.3.2 Instalando dependências de teste e plugins.................................................... 18
1.4 Automatizando .................................................................................................... 24
1.4.1 Arquitetura da automação................................................................................ 25
1.4.2 Implementando o nosso primeiro cenário de teste.......................................... 26
1.4.3 Validação do corpo das respostas API de entregas........................................ 43
1.4.4 Usando contexto nos testes da API de entregas............................................. 50
1.4.5 Testes de contrato usando JSON Schema...................................................... 58
1.4.6 Usando tags nos testes.................................................................................... 72
1.4.7 Configurando a classe TestRunner para execução dos Testes....................... 75
1.4.8 Usando Hooks nos testes................................................................................ 78
1.4.9 Usando o maven para rodar os testes............................................................. 82
1.4.10 Executando os testes em uma pipeline devops............................................. 85
CONCLUSÃO............................................................................................................ 92
REFERÊNCIAS......................................................................................................... 94

## 1 AUTOMAÇÃO DE TESTES

## 1.1 O que é BDD (Gherkin)

Antes de mergulharmos na metodologia BDD, é essencial compreender os testes automatizados, que são a base do BDD. Os testes automatizados consistem em scripts que validam o comportamento de uma aplicação, assegurando que ela funcione conforme esperado. Esses testes substituem os testes manuais repetitivos, economizando tempo e recursos, além de reduzir a margem de erro humano. Eles são fundamentais para garantir que o código se mantenha estável após modificações, permitindo que desenvolvedores e equipes de Quality Assurance (QA) verifiquem rapidamente se novos recursos ou correções de bugs não introduziram novos problemas. Com essa compreensão dos testes automatizados, podemos agora explorar o Behavior-Driven Development (BDD) e a linguagem Gherkin. O BDD é uma metodologia que vai além do TDD, Test Driven Development (Desenvolvimento Orientado por Testes), focando no comportamento do software do ponto de vista do usuário. Utilizando a linguagem Gherkin, que permite a escrita de cenários de teste em linguagem natural, o BDD facilita a colaboração entre desenvolvedores, testadores e stakeholders não técnicos. Isso garante que todos compartilhem um entendimento comum do que o software deve fazer, resultando em uma aplicação tecnicamente sólida e alinhada às necessidades do usuário final.

## 1.1.1 Como surgiu o BDD e seus frameworks

O BDD nasceu como uma evolução do Test-Driven Development (TDD), criado por Dan North em 2003, com o objetivo de tornar os testes mais compreensíveis para todos os membros da equipe de desenvolvimento, incluindo aqueles sem conhecimento técnico. Ele propôs que os testes fossem escritos em uma linguagem natural, facilitando a comunicação entre desenvolvedores, testadores e stakeholders. Com o tempo, diversos frameworks foram desenvolvidos para suportar essa abordagem, sendo o Cucumber um dos mais populares, especialmente no

ecossistema Java. O Cucumber permite a escrita de cenários de teste usando a linguagem Gherkin, que é simples e intuitiva, transformando esses cenários em testes executáveis. Embora estejamos focando no Java Cucumber, é importante mencionar que existem outros frameworks, como o SpecFlow para .NET e o Behave para Python, que compartilham a mesma filosofia e funcionalidades, cada um adaptado para sua respectiva linguagem de programação. Esses frameworks surgiram para atender a diferentes necessidades tecnológicas, mas todos compartilham o objetivo de unir a equipe em torno de uma visão comum e clara do que o software deve fazer.

## 1.1.2 Documentação do framework BDD (Cucumber)

A documentação do Cucumber desempenha um papel fundamental na implementação bem-sucedida do Behavior-Driven Development (BDD). O Cucumber é projetado para ser intuitivo, mas sua documentação detalhada garante que as equipes possam tirar o máximo proveito de suas funcionalidades. Ela oferece guias abrangentes que cobrem desde a instalação e configuração inicial até o uso avançado de funcionalidades como a integração com outras ferramentas e frameworks. A documentação inclui exemplos práticos, melhores práticas e explicações claras sobre como escrever cenários de teste em Gherkin, como estruturar o código de suporte (step definitions) e como manter os testes organizados e eficazes. Além disso, a documentação é constantemente atualizada para refletir as mudanças e melhorias na ferramenta, garantindo que as equipes tenham acesso às informações mais recentes e relevantes. Isso não apenas facilita o aprendizado para novos usuários, mas também serve como uma referência valiosa para desenvolvedores experientes que buscam soluções para desafios específicos no uso do Cucumber.

**Dica:** Para aproveitar ao máximo as capacidades do Cucumber, é essencial explorar sua documentação detalhada. Acesse o site oficial do Cucumber em [https://cucumber.io/docs/cucumber/](https://cucumber.io/docs/cucumber/) para descobrir uma vasta gama de recursos que vão desde os fundamentos até aspectos mais avançados. Esta documentação é um guia indispensável para qualquer desenvolvedor que deseja aprimorar suas habilidades e entender melhor as práticas recomendadas em desenvolvimento guiado por comportamento (BDD).

## 1.1.3 Entendendo as diferenças e vantagens do TDD e BDD (Gherkin)

Agora que vimos os frameworks principais para BDD, é importante entender as diferenças entre TDD (Test-Driven Development) e BDD, além de explorar por que optar pelo BDD pode ser uma escolha estratégica. O TDD foca em garantir que o código funcione conforme esperado, começando com a criação de testes unitários antes mesmo do código funcional. É uma abordagem mais técnica e orientada ao desenvolvimento de pequenas partes do software de forma isolada. Já o BDD expande essa ideia ao envolver uma comunicação mais clara entre desenvolvedores e stakeholders, usando uma linguagem comum para especificar o comportamento esperado do software. Isso ajuda a alinhar expectativas e a criar um entendimento compartilhado do que está sendo construído. Optar por BDD não é apenas uma questão de testar o software, mas de garantir que o software atenda às necessidades do negócio de forma clara e compreensível para todos os envolvidos. BDD promove uma colaboração mais próxima entre as equipes e assegura que todos estejam na mesma página sobre os requisitos e funcionalidades, o que pode levar a um produto final mais alinhado com as expectativas dos usuários.

## 1.2 Escrevendo casos de teste em BDD (Gherkin)

Escrever casos de teste em BDD é um processo que requer uma compreensão clara do comportamento esperado do sistema e a capacidade de traduzir esse comportamento em cenários de teste compreensíveis por todos os membros da equipe. O BDD utiliza a linguagem Gherkin para descrever esses cenários de forma simples e estruturada, garantindo que as expectativas de comportamento sejam alinhadas entre desenvolvedores, testadores e stakeholders. Nesta seção, vamos explorar como pensar nos cenários de teste, como escrevê-los usando Gherkin, e as melhores práticas para garantir que os testes sejam eficazes e fáceis de manter. Esses aspectos são cruciais para que os casos de teste em BDD cumpram seu papel de validar o comportamento do software de forma eficiente e colaborativa.

## 1.2.1 Como pensar nos cenários de teste BDD (Gherkin)

Pensar nos cenários de teste em BDD requer uma abordagem orientada ao comportamento do sistema sob a perspectiva do usuário final. É importante focar nas funcionalidades principais e nas interações que os usuários terão com o sistema. Ao criar cenários de teste, considere tanto as situações em que tudo ocorre conforme o esperado quanto os casos em que problemas podem surgir. Dessa forma, você garante que todos os comportamentos relevantes sejam cobertos. Para começar, pergunte-se: "Quais são os principais comportamentos que o sistema deve exibir? E o que pode dar errado?". Isso ajuda a gerar uma lista abrangente de cenários que incluem tanto os casos em que tudo corre bem quanto aqueles em que o sistema lida com erros ou situações inesperadas. Essa abordagem garante uma cobertura mais completa e eficaz dos testes.

## 1.2.2 Como escrever os cenários de teste em BDD (Gherkin)

Gherkin é uma linguagem que facilita a escrita de cenários de teste de maneira clara e compreensível. A estrutura básica segue o formato "Dado-Quando-Então-E", que define o contexto inicial, a ação realizada pelo usuário, e o resultado esperado. Para ilustrar, vamos considerar exemplos de testes de API, abordando tanto um cenário onde tudo funciona corretamente e um cenário onde o sistema precisa lidar com um erro. Este é um exemplo de um "caminho ideal", onde o sistema responde corretamente a uma solicitação válida.

a) Requisição bem-sucedida para obter detalhes do usuário
Figura 1 – Exemplo de cenário de requisição bem-sucedida

Fonte: Elaborada pelo autor (2024)

Agora, vamos pensar em um exemplo de um "caminho alternativo", onde o sistema precisa lidar com uma solicitação que não pode ser atendida devido a um erro, como um ID inválido.

b) Requisição falha para obter detalhes do usuário com ID inválido
Figura 2 – Exemplo de cenário de requisição falha

Fonte: Elaborada pelo autor (2024)

Esses cenários em Gherkin são simples e diretos, descrevendo tanto o caso em que a API responde corretamente quando requisitada com um ID válido, quanto o caso em que um ID inválido resulta em um erro apropriado. Essa abordagem permite que todos os stakeholders compreendam facilmente o que está sendo testado e qual é o comportamento esperado, garantindo que o sistema funcione conforme o esperado, mesmo em situações não ideais.

## 1.2.3 Boas práticas nas escritas dos cenários de teste em BDD (Gherkin)

Seguir boas práticas na escrita dos cenários de teste é fundamental para garantir que os testes sejam eficazes e fáceis de manter. Uma das principais práticas é evitar o excesso de detalhes técnicos nos cenários e manter o foco em uma única funcionalidade ou comportamento por cenário. Isso torna os testes mais legíveis e compreensíveis para todos os membros da equipe, independentemente de seu nível de conhecimento técnico.

Outra prática importante é utilizar uma linguagem consistente e evitar ambiguidades, o que é essencial para que todos os membros da equipe entendam claramente o que está sendo testado. O uso da linguagem Gherkin, em particular, facilita o reaproveitamento de passos em diferentes cenários, o que contribui para a eficiência e manutenção dos testes. Ao escrever passos que podem ser reutilizados, você simplifica a criação de novos cenários e mantém a consistência na execução dos testes. Revisar e refatorar os cenários de teste regularmente também é crucial. À medida que o sistema evolui, alguns cenários podem precisar ser atualizados para refletir mudanças na API ou no comportamento esperado. Manter os cenários de teste atualizados garante que eles continuem a ser úteis na detecção de problemas, contribuindo para a qualidade geral do software. Além disso, é recomendável escrever cenários que sejam independentes uns dos outros, para que possam ser executados em qualquer ordem. Isso aumenta a robustez dos testes e facilita a identificação de problemas específicos quando um teste falha. Ao seguir essas boas práticas, os cenários de teste se tornam uma

ferramenta poderosa para assegurar a qualidade do software e a satisfação dos usuários finais.

## 1.3 Configurando o ambiente

Antes de começarmos a construção dos testes automatizados, é essencial preparar o ambiente onde esses testes serão executados. Neste caso, vamos configurar e subir um projeto dentro de um contêiner Docker, representando nossa API de entregas. O projeto base já está pronto e oferece funcionalidades fundamentais para gerenciar entregas, incluindo:

- **Criar Entregas:** Permite adicionar novas entregas ao sistema.
- **Deletar Entregas:** Possibilita a remoção de entregas existentes.
- **Atualizar Entregas:** Permite editar informações de entregas já cadastradas.
- **Buscar Entregas:** Facilita a recuperação de detalhes de entregas específicas ou de todas as entregas registradas. Após seguirmos os passos de configuração, poderemos acessar a
documentação da API através do Swagger.

Nossos testes serão desenvolvidos em um projeto separado, apontando diretamente para esse ambiente Docker. A ideia é simular um cenário real, como se estivéssemos fazendo requisições para uma API já em funcionamento em um servidor.

Essa abordagem facilita a manutenção e a escalabilidade dos testes, garantindo que eles sejam executados em um ambiente controlado e isolado, replicando de forma precisa as condições de produção. Durante o processo, será necessário ter o Docker instalado na máquina e seguir alguns passos específicos no terminal para garantir que tudo esteja configurado corretamente e que o contêiner esteja pronto para receber as requisições dos testes. Seguem os passos:

1) Abrir um terminal (prompt de comando) e clonar o repositório do projeto que será executado em Docker. Isso pode ser feito com o comando:
**git clone [https://github.com/proflealvjo/ON_TDS_JAVA_ADVANCED_MICROSSERVICES_ENTRE**](https://github.com/proflealvjo/ON_TDS_JAVA_ADVANCED_MICROSSERVICES_ENTRE**) **GAS.git** Comando de prompt 1 – Clonando o projeto

Fonte: Elaborado pelo autor (2024)

2) Depois de clonar o projeto, navegue até o diretório que contém o **Dockerfile**:
**cd c:\pasta- projeto\ON_TDS_JAVA_ADVANCED_MICROSSERVICES_ENTREGAS**

Comando de prompt 2 – Acessando diretório

Fonte: Elaborado pelo autor (2024)

3) Com o Docker já instalado no sistema, você pode construir a imagem do projeto: **docker build -t api-entregas-image .**
Comando de prompt 3 – Construindo imagem docker

Fonte: Elaborado pelo Autor (2024)

4) Para garantir que a imagem foi construída com sucesso, liste as imagens Docker disponíveis:
**docker images**

Comando de prompt 4 – Listando as imagens docker

Fonte: Elaborado pelo Autor (2024)

Figura 3 – Docker images

Fonte: Elaborada pelo autor (2024)

5) Agora, execute o contêiner a partir da imagem criada, mapeando a porta 8080 para acessar a aplicação:

**docker run -d --name my-app-entregas -p 8080:8080 api- entregas-image**

Comando de prompt 5 – Executando container

Fonte: Elaborado pelo autor (2024)

6) Por fim, certifique-se de que o contêiner está em execução:
**docker ps** Comando de prompt 6 – Verificando execução

Fonte: Elaborado pelo autor (2024)

Para validar se o serviço está de pé e se nossas configurações foi toda efetuada com sucesso, acesse a URL /health no seu navegador em ([http://localhost:8080/entregas/health](http://localhost:8080/entregas/health)). Se tudo estiver funcionando corretamente, você verá a mensagem "O serviço está UP!" na tela, confirmando que a aplicação está rodando conforme esperado.

Figura 4 – Verificando status serviço

Fonte: Elaborada pelo autor (2024)

Seguindo esses passos, você terá a aplicação rodando em um contêiner Docker, pronta para ser testada de forma automatizada.

**IMPORTANTE:** Documentação da api de entregas pode ser acessada em [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

## 1.3.1 Instalando e configurando a IDE (IntelliJ)

Agora que subimos a aplicação que será testada em um contêiner Docker, vamos iniciar a criação da nossa automação de testes. Caso você não tenha a ferramenta IntelliJ IDEA Community, o primeiro passo é baixar e instalar a IntelliJ IDEA Community Edition em ([https://www.jetbrains.com/idea/](https://www.jetbrains.com/idea/)) na sua máquina. Essa IDE será a principal ferramenta para desenvolvermos nossos testes automatizados, proporcionando um ambiente completo e integrado para codificação, execução e depuração. Após a instalação ou configuração do IntelliJ, o próximo passo é criar o projeto onde desenvolveremos os testes automatizados. Para isso, utilizaremos o Java Maven, uma ferramenta poderosa para gerenciamento de dependências e automação do build. Siga os passos abaixo para criar o seu projeto Maven:

1) Após a instalação, abra a IDE. Na tela inicial, selecione a opção **"New** **Project"** para criar um novo projeto.
Figura 5 – Novo projeto

Fonte: Elaborada pelo autor (2024)

2) Na janela que se abre clique na opção Java e escolha **"Maven"** como o tipo de projeto. O Maven já deve estar integrado ao IntelliJ, facilitando a configuração inicial.

Figura 6 – Sistema de construção

Fonte: Elaborada pelo autor (2024)

3) Na mesma janela, você deve selecionar a JDK que será utilizada no projeto. Certifique-se de escolher uma versão compatível (como JDK 17 ou superior).
Figura 7 – Seleção JDK

Fonte: Elaborada pelo autor (2024)

4) Em seguida, você precisará configurar as informações do projeto **GroupId** **e ArtifactId**:

Figura 8 – Informações do projeto

Fonte: Elaborada pelo autor (2024)

5) Clique em **"Create"** para concluir a criação do projeto. O IntelliJ IDEA irá automaticamente configurar o projeto e baixar as dependências necessárias definidas no arquivo pom.xml.
Figura 9 – Criando projeto

Fonte: Elaborada pelo autor (2024)

## 1.3.2 Instalando dependências de teste e plugins

Após criar o projeto, será necessário configurar o IntelliJ IDEA para o desenvolvimento dos testes automatizados instalando plugins específicos. Os plugins **Cucumber for Java** e **Lombok** são essenciais para facilitar a escrita e a gestão dos testes. Vamos seguir alguns passos para a instalação.

1) No menu superior do projeto, clique em "File" e depois em "Settings".

Figura 10 – Settings Intellij

Fonte: Elaborada pelo autor (2024)

2) No painel esquerdo, selecione "Plugins". Em seguida, na barra de pesquisa do painel de plugins, digite "Cucumber for Java" e clique no botão "Install" ao lado do plugin correspondente. Após a instalação, reinicie o IntelliJ IDEA quando solicitado.
Figura 11 – Plugin cucumber java Intellij

Fonte: Elaborada pelo autor (2024)

3) Repita o procedimento de busca, desta vez digitando "Lombok" na barra de pesquisa e clicando no botão "Install" ao lado do plugin Lombok. Após a instalação, reinicie o IntelliJ IDEA quando solicitado.

Figura 12 – Plugin lombok Intellij

Fonte: Elaborada pelo autor (2024)

4) No final, clique em "Apply" e depois em "OK" para salvar as configurações.
Figura 13 – Aplicando plugins

Fonte: Elaborada pelo autor (2024)
 O próximo passo é ajustar a configuração de idioma da IDE. Para escrever
nossos testes em português (PT-BR), você deve desativar a verificação automática de erros gramaticais e ortográficos para inglês. Caso contrário, a IDE pode interpretar palavras em português como erros e isso pode atrapalhar o desenvolvimento.

1) Ainda na tela de "Settings" vamos até a opção editor e inspections.

Figura 14 – Editor inspections Intellij

Fonte: Elaborada pelo autor (2024)

2) Na tela de “inspections” vamos procurar pela opção typo e desligar a opção Proofreading typo.
Figura 15 – Proofreading typo Intellij

Fonte: Elaborada pelo autor (2024)

3) No final, clique em "Apply" e depois em "OK" para salvar as configurações.
Figura 16 – Aplicando inspections

Fonte: Elaborada pelo autor (2024)

Após instalar os plugins e desabilitar o proofreading typo, para terminar de preparar seu projeto Maven para a automação de testes, você precisará adicionar algumas dependências essenciais no arquivo pom.xml. Essas dependências são bibliotecas e ferramentas que facilitam a escrita e execução de testes automatizados e a manipulação de dados. Abaixo está uma explicação de cada uma das dependências listadas.

- **Cucumber Java** é a ferramenta que suporta Behavior-Driven Development (BDD), permitindo que você escreva testes automatizados em uma linguagem natural, chamada Gherkin. Utilizando a dependência cucumber- java, você pode criar cenários de teste em arquivos .feature e definir a lógica desses testes em classes Java. O Cucumber executa os testes e verifica se o comportamento da aplicação corresponde às expectativas descritas nos cenários.
- **Cucumber JUnit** é uma dependência que integra o Cucumber com o framework de testes JUnit. Ela permite executar os cenários de teste escritos em Gherkin utilizando o JUnit, facilitando a incorporação dos testes de BDD na sua suíte de testes automatizados. Com o cucumber-junit, você pode rodar os testes diretamente do IDE ou da linha de comando, aproveitando todas as funcionalidades de relatórios e integração contínua que o JUnit oferece.
- **Lombok** é a biblioteca que ajuda a reduzir o código boilerplate em suas classes Java, como getters, setters, construtores e métodos toString(). A dependência lombok fornece anotações que são processadas pelo compilador para gerar automaticamente esse código. Isso melhora a legibilidade do código e reduz a necessidade de escrever código repetitivo.
- **Rest Assured** é a biblioteca para testes de APIs REST. Ela simplifica a realização de requisições HTTP e a validação das respostas, tornando mais fácil testar APIs. Com a dependência rest-assured, você pode escrever testes que enviam requisições para sua API, validam as respostas e verificam se a API está funcionando corretamente.
- **Google Gson** é a biblioteca para converter objetos Java para JSON e vice- versa. A dependência gson permite manipular dados JSON de forma

eficiente, facilitando a serialização e deserialização de objetos em seus testes. Para incluir essas dependências no seu projeto Maven, adicione o seguinte bloco de código ao seu arquivo pom.xml:

<?xml version="1.0" encoding="UTF-8"?> <project xmlns="[http://maven.apache.org/POM/4.0.0"](http://maven.apache.org/POM/4.0.0") xmlns:xsi="[http://www.w3.org/2001/XMLSchema-](http://www.w3.org/2001/XMLSchema-) instance"

xsi:schemaLocation="[http://maven.apache.org/POM/4.0.0](http://maven.apache.org/POM/4.0.0) [http://maven.apache.org/xsd/maven-4.0.0.xsd"](http://maven.apache.org/xsd/maven-4.0.0.xsd")> <modelVersion>4.0.0</modelVersion>

<groupId>org.example</groupId> <artifactId>testes-automatizados</artifactId> <version>1.0-SNAPSHOT</version>

<properties> **<maven.compiler.source>21</maven.compiler.source>** **<maven.compiler.target>21</maven.compiler.target>** <project.build.sourceEncoding>UTF- 8</project.build.sourceEncoding> </properties>

<dependencies> **<!--Cucumber Java -->** **<dependency>** **<groupId>io.cucumber</groupId>** **<artifactId>cucumber-java</artifactId>** **<version>7.18.1</version>** **<scope>test</scope>** **</dependency>** **<!--Lombok -->** **<dependency>** **<groupId>org.projectlombok</groupId>** **<artifactId>lombok</artifactId>** **<version>1.18.34</version>** **<scope>provided</scope>** **</dependency>** **<!--Rest Assured -->** **<dependency>** **<groupId>io.rest-assured</groupId>** **<artifactId>rest-assured</artifactId>** **<version>5.5.0</version>** **<scope>test</scope>** **</dependency>**

## <!--Google Gson -->

**<dependency>** **<groupId>com.google.code.gson</groupId>** **<artifactId>gson</artifactId>** **<version>2.11.0</version>** **</dependency>** **<!--Cucumber Junit -->** **<dependency>** **<groupId>io.cucumber</groupId>** **<artifactId>cucumber-junit</artifactId>** **<version>7.18.1</version>** **<scope>test</scope>** **</dependency>** </dependencies> </project> Código-fonte 1 – Configurando arquivo pom.xml

Fonte: Elaborado pelo Autor (2024)

Após adicionar essas dependências, atualize seu projeto Maven para garantir que todas as bibliotecas sejam baixadas e configuradas corretamente. Esse passo é essencial para garantir que você possa desenvolver, rodar e depurar seus testes automatizados com sucesso.

**IMPORTANTE:** Para garantir a compatibilidade com o Cucumber, é necessário colocar a versão 21 do Java a ser usada durante a compilação, pois a versão 22 ainda não é totalmente suportada pela biblioteca. No arquivo pom.xml do projeto, definimos a versão 21 como o alvo de compilação, utilizando as propriedades **maven.compiler.source** e **maven.compiler.target**

## 1.4 Automatizando

Agora que o ambiente está preparado, iniciaremos o desenvolvimento do projeto automatizado de testes para a API de entregas que subimos no docker. Durante este processo, abordaremos diferentes cenários de testes, incluindo aqueles que verificam o comportamento esperado da API (caminho feliz) e aqueles que validam como a API lida com situações inesperadas ou entradas inválidas (caminho não favorável).

Além disso, validaremos os testes de contrato, que são essenciais para garantir que a comunicação entre serviços mantenha o formato, estrutura e dados esperados. Os testes de contrato verificam se o contrato entre o cliente (consumidor) e o servidor (provedor) é respeitado, garantindo que ambos os lados mantenham consistência na troca de informações.

## 1.4.1 Arquitetura da automação

Nesta etapa, definiremos a arquitetura do projeto de automação. Toda a estrutura de testes estará contida dentro da pasta padrão **src/test** do projeto Maven, garantindo a organização e fácil manutenção dos testes automatizados.

Dentro da estrutura de automação, teremos uma série de pacotes organizados para facilitar a manutenção e o entendimento dos testes, agora que entendemos isso vamos preparar a arquitetura do projeto. Crie uma pasta **features**, localizada dentro do diretório **src/test/resources**, lá estarão os arquivos de testes iniciais escritos em linguagem natural, utilizando o formato Gherkin. Esses arquivos especificam os cenários de teste de forma descritiva, permitindo que qualquer membro da equipe, mesmo sem conhecimentos técnicos profundos, entenda o comportamento esperado da aplicação.

Após isso crie um pacote **steps** dentro da pasta **src/test/java,** ele será responsável pelas definições de passos que executarão as ações descritas nos arquivos de feature. Aqui, os métodos traduzirão as etapas escritas em Gherkin para código Java, conectando os cenários de teste diretamente à lógica real da aplicação. Outro o pacote importante que devemos criar e o **services** também dentro da pasta **src/test/java**, ele conterá classes que representam serviços ou operações reutilizáveis dentro dos testes, como as chamadas HTTP para APIs, utilizando o Rest Assured. Centralizando todas as interações com serviços externos ou internos, promovemos a reutilização de código e reduzimos duplicações.

Por fim, crie um pacote **model** dentro da pasta **src/test/java**, nele manteremos as classes de modelo e objetos de transferência de dados (DTOs). Eles serão usados para representar dados durante as requisições e validações dos testes, facilitando a

conversão entre diferentes formatos, como JSON e objetos Java, com a ajuda da biblioteca Google Gson.

Figura 17 – Arquitetura automação

Fonte: Elaborada pelo autor (2024)

Essa organização clara permite que cada parte do teste automatizado tenha um lugar definido, tornando o projeto mais modular e fácil de escalar.

## 1.4.2 Implementando o nosso primeiro cenário de teste

Agora que preparamos toda a arquitetura do projeto de automação, vamos começar a escrever nossos primeiros cenários de teste automatizados. O primeiro passo será criar um teste focado na validação dos códigos de status da API, garantindo que cada endpoint retorne o código de resposta HTTP esperado.

A validação de status code é um tipo de verificação essencial para determinar se a API está respondendo corretamente aos diferentes tipos de requisições. Essa abordagem consiste em enviar uma requisição HTTP para um endpoint específico e verificar se o código de status retornado está de acordo com o comportamento esperado. O primeiro teste será para validar o processo de cadastro de uma nova entrega através da API de entregas. Nosso objetivo é garantir que, quando enviarmos uma requisição POST com os dados da entrega, a API retorne o status code 201 (Created) e o corpo da resposta

confirme que a entrega foi registrada corretamente. Este tipo de teste é crucial para assegurar que a funcionalidade de criação de novos registros de entrega esteja funcionando conforme esperado. Primeiramente, vamos criar um arquivo chamado CadastroEntregas.feature dentro da pasta features, que está localizada em **src/test/resources/features** no projeto Maven. Esse arquivo servirá como o ponto inicial para definir nossos testes automatizados. Após criar o arquivo CadastroEntregas.feature, vamos escrever o seguinte teste. # language: pt

Funcionalidade: Cadastro de nova entrega Como usuário da API Quero cadastrar uma nova entrega Para que o registro seja salvo corretamente no sistema

**Cenário**: Cadastro bem-sucedido de entrega **Dado** que eu tenha os seguintes dados da entrega: | campo | valor | | numeroPedido | 1 | | nomeEntregador | Ana Silva | | statusEntrega | EM_SEPARACAO | | dataEntrega | 2024-08-22 | **Quando** eu enviar a requisição para o endpoint "/entregas" de cadastro de entregas **Então** o status code da resposta deve ser 201

Código-fonte 2 – Cadastro bem-sucedido de entrega feature

Fonte: Elaborado pelo autor (2024)

No Gherkin, ao escrever dados em tabelas, você pode utilizar aspas ("") para denotar valores que devem ser tratados como strings, mesmo que eles não contenham espaços ou caracteres especiais. No entanto, quando você está passando números inteiros, não é necessário usar aspas, pois o Gherkin reconhece automaticamente que esses valores são números e não strings. Outro ponto impotente e que no Gherkin, o pipe (|) é utilizado para definir as colunas e separar os valores em tabelas, conhecido como **dataTables**. Ele ajuda a

organizar e visualizar os dados de maneira clara e estruturada. Ao usá-los, você pode facilmente definir e manipular os dados necessários para os testes.

**DICA:** A linha # language: pt é usada para definir a linguagem em que o arquivo de feature será escrito. Nesse caso, indicamos que o arquivo estará em português, permitindo que as palavras-chave do Gherkin (Funcionalidade, Cenário, Dado, Quando, E, Então) sejam reconhecidas no idioma escolhido.

Agora que já escrevemos nosso primeiro teste “Cadastro bem-sucedido de entrega” em linguagem natural utilizando Gherkin, podemos continuar criando o arquivo de *steps*. Esse arquivo será responsável por definir a camada intermediária entre os cenários de teste e a implementação do código de automação. Os *steps* traduzem cada linha do cenário para comandos em Java, que irão executar as ações descritas, como enviar uma requisição ou verificar o retorno da API. Para gerar o arquivo de steps, vamos fazer os seguintes passos. No arquivo de **CadastroEntrega.feature**, clique na lâmpada amarela de sugestão ao lado de qualquer passo destacado no arquivo de feature. Normalmente, esses passos estão sublinhados em amarelo. Alternativamente, você pode pressionar Alt + Enter para abrir as opções. Em seguida, selecione a opção "Create all step definitions".

Figura 18 – Steps cadastro bem-sucedido

Fonte: Elaborada pelo autor (2024)

Após selecionar a opção "Create all step definition" na caixa de sugestões, na janela que aparece, preencha os campos da seguinte forma: no campo "File Name", insira CadastroEntregasSteps; no campo "File Type", selecione a opção Java; e no campo "File Location", selecione **src/test/java/steps** e click em “OK”.

Figura 19 – Configurando steps cadastro bem-sucedido

Fonte: Elaborada pelo autor (2024)

Após isso, um arquivo será gerado contendo as definições dos passos em Gherkin no formato Java. Esse arquivo estará vinculado ao arquivo feature e permitirá que os testes sejam executados de acordo com os cenários descritos.

Figura 20 – Steps cadastro bem-sucedido gerados

Fonte: Elaborada pelo autor (2024)

Agora que o step CadastroEntregasSteps foi gerado, é recomendável modificar o código para tornar os parâmetros mais compreensíveis. Os parâmetros arg0, arg1 etc., podem ser muito abstratos. Renomeie para algo mais significativo de acordo com o contexto do teste, o que facilitará a leitura e a manutenção do código.

package steps;

import io.cucumber.java.pt.Dado; import io.cucumber.java.pt.Então; import io.cucumber.java.pt.Quando;

## public class CadastroEntregasSteps {

@Dado("que eu tenha os seguintes dados da entrega:") public void queEuTenhaOsSeguintesDadosDaEntrega() { }

@Quando("eu enviar a requisição para o endpoint {string} de cadastro de entregas") public void euEnviarARequisiçãoParaOEndpointDeCadastroDeEntregas(**String** **endPoint**) { }

@Então("o status code da resposta deve ser {int}") public void oStatusCodeDaRespostaDeveSer(**int** **statusCode**) { }

} Código-fonte 3 – Cadastro bem-sucedido de entrega steps

Fonte: Elaborado pelo Autor (2024)

Após o ajuste dos steps, vamos criar uma classe de modelo EntregaModel dentro da pasta **src/teste/java/model**. Este arquivo representará a entidade de criação de entrega e incluirá campos que correspondem ao corpo de uma requisição para cadastro de entregas. Os atributos principais do modelo serão **numeroPedido**, **nomeEntregador**, **statusEntrega** e **dataEntrega**. Além dos campos que representam os dados da entrega, o modelo também incluirá um campo adicional chamado **numeroEntrega**. Este campo servirá como um identificador único da entrega, que poderá ser útil caso você precise recuperar o identificador da entrega em testes futuros, como em operações de exclusão ou para buscar informações específicas. Para evitar que o campo **numeroEntrega** seja incluído ao enviar a requisição de cadastro, mas ainda permitir que ele seja usado ao receber a resposta da API, usaremos a anotação **@Expose(serialize = false)**. Isso faz com que o campo

**numeroEntrega** seja excluído do processo de serialização (quando o objeto Java é convertido para JSON), mas ainda esteja disponível para desserialização (quando o JSON é convertido de volta para o objeto Java). Assim, o objetivo é ter o numeroEntrega apenas para recuperar o ID de uma entrega após a criação ou para testes futuros, sem enviá-lo desnecessariamente na requisição inicial. Ao marcar os outros campos com **@Expose**, estamos especificando que esses campos sempre devem ser considerados durante os processos de conversão entre o objeto Java e o JSON. Isso é especialmente útil quando se deseja ter controle total sobre quais campos serão expostos ou ocultados durante a serialização ou desserialização.

Usaremos também a anotação **@Data** do Lombok na classe EntregaModel. A anotação @Data fornece automaticamente implementações para métodos comuns de uma classe de modelo, economizando tempo e reduzindo a quantidade de código que você precisa escrever. Especificamente, @Data gera os métodos getters e setters para todos os campos da classe, cria uma implementação do método toString() que retorna uma representação legível dos atributos da classe, e implementa os métodos equals() e hashCode() com base nos campos da classe, permitindo comparações e uso da classe em coleções baseadas em hash. Além disso, @Data cria um construtor que inicializa todos os campos da classe, facilitando a criação de objetos com todos os atributos definidos. Assim, ao usar @Data, você mantém o código da classe EntregaModel limpo e conciso, enquanto ainda aproveita todas essas funcionalidades automaticamente.

package model;

import com.google.gson.annotations.Expose; import lombok.Data;

@Data public class EntregaModel { @Expose(serialize = false) private int numeroEntrega; @Expose private int numeroPedido; @Expose private String nomeEntregador; @Expose private String statusEntrega; @Expose private String dataEntrega; } Código-fonte 4 – Modelo de entrega

Fonte: Elaborado pelo Autor (2024)

O objetivo do arquivo de modelo é garantir que os dados possam ser corretamente serializados e desserializados quando enviados ou recebidos pela API. Isso facilita a integração entre o cliente e o servidor, assegurando que os dados estejam no formato correto durante o processo de comunicação. Agora, vamos criar o arquivo **CadastroEntregasService** dentro da pasta **src/teste/java/services**. Este arquivo será responsável por encapsular a lógica de negócios relacionada ao cadastro de entregas. Ele atuará como uma camada final entre a lógica de teste e o código da aplicação, facilitando a execução dos testes de forma organizada e eficiente. O CadastroEntregasService deve incluir métodos que interajam com a API ou o sistema a ser testado, possibilitando a realização das operações necessárias para validar os cenários definidos nos testes. Com a classe criada, passamos para a definição das variáveis e dependências necessárias. Incluiremos uma instância do modelo EntregaModel, uma instância do Gson para manipulação de JSON, uma variável **response** para armazenar a resposta da API e por fim a variável **baseUrl** para ser a URL base da API.

import com.google.gson.Gson; import com.google.gson.GsonBuilder; import io.restassured.response.Response;

## public class CadastroEntregasService {

final EntregaModel entregaModel = new EntregaModel(); public final Gson gson = new GsonBuilder() .excludeFieldsWithoutExposeAnnotation() .create(); public Response response; String baseUrl = "[http://localhost:8080"](http://localhost:8080"); } Código-fonte 5 – Cadastro service variáveis iniciais

Fonte: Elaborado pelo autor (2024)

A variável **entregaModel** é uma instância do modelo que representa uma entrega. Ela será utilizada para criar e manipular os dados da entrega durante os testes. A variável **gson** é uma instância da biblioteca Gson, que facilita a serialização e desserialização de objetos Java em JSON e vice-versa. A configuração **excludeFieldsWithoutExposeAnnotation** garante que apenas os campos anotados com @Expose sejam incluídos na conversão JSON, oferecendo um controle mais preciso sobre os dados manipulados.

A variável **response** servirá para armazenar a resposta das requisições feitas à API, permitindo a análise e validação dos resultados durante os testes. Por fim, a variável **baseUrl** armazenará a URL base da API, que será usada para compor as URLs das requisições feitas durante os testes. Neste exemplo, estamos utilizando **[http://localhost:8080**](http://localhost:8080**), que é a URL local onde a API está sendo executada. Com a estrutura básica da classe CadastroEntregasService e a definição das variáveis essenciais já estabelecidas, vamos agora focar na implementação do método **setFieldsDelivery()**. Este método permitirá a configuração dinâmica dos campos do modelo **EntregaModel**, facilitando a preparação de dados para os testes. O método **setFieldsDelivery()** é projetado para ajustar os campos do objeto entregaModel com base nos parâmetros fornecidos.

public void setFieldsDelivery(String field, String value) { switch (field) {

||case|"numeroPedido"|->|
|---|---|---|---|
|entregaModel.setNumeroPedido(Integer.parseInt(value)); entregaModel.setNomeEntregador(value); entregaModel.setStatusEntrega(value); entregaModel.setDataEntrega(value);|case case case default|"nomeEntregador" "statusEntrega" "dataEntrega" ->|-> -> -> new|

throw IllegalStateException("Unexpected feld" + field); } } Código-fonte 6 – Cadastro service método setFieldsDelivery()

Fonte: Elaborado pelo Autor (2024)

O método **setFieldsDelivery()** aceita dois parâmetros: field, que é uma string representando o nome do campo a ser ajustado, e value, que é o valor a ser atribuído a esse campo. Dependendo do valor de field, o método utiliza um bloco switch para determinar qual setter do entregaModel deve ser chamado.

Se o valor de **field** não corresponder a nenhum dos casos esperados, o método lança uma exceção **IllegalStateException**, indicando que um campo inesperado foi fornecido. Após configurarmos os campos da entrega com o método **setFieldsDelivery()**, o próximo passo é implementar o método **createDelivery()**. Este método é responsável por enviar uma requisição **POST** para a API, criando uma entrega com base nos dados passados para a variável **entregaModel**.

public void createDelivery(String endPoint) { String url = baseUrl + endPoint; String bodyToSend = gson.toJson(entregaModel); response = given() .contentType(ContentType.JSON) .accept(ContentType.JSON) .body(bodyToSend) .when() .post(url) .then() .extract() .response(); } Código-fonte 7 – Cadastro service método createDelivery()

Fonte: Elaborado pelo Autor (2024)

O método **createDelivery()** é responsável por enviar uma requisição POST para a API com o intuito de criar uma nova entrega. Para isso, o método inicia construindo a URL completa necessária para a requisição. Essa URL é formada pela combinação da URL base (baseUrl) com o endpoint (endPoint) fornecido como parâmetro, permitindo especificar diferentes endpoints conforme o tipo de requisição que se deseja realizar. Em seguida, o método serializa a variável entregaModel para uma representação JSON utilizando a instância do Gson. Esse processo de serialização é feito através do método **gson.toJson()**, que converte o objeto entregaModel em uma string JSON chamada **bodyToSend**, contendo todos os dados da entrega que serão enviados na requisição.

Depois de preparar o corpo da requisição, o método configura e envia a requisição POST utilizando a biblioteca Rest Assured. A biblioteca Rest Assured é amplamente usada para realizar testes automatizados de APIs em Java e permite uma abordagem fluente e legível para a construção de requisições e validação de respostas. Para configurar e enviar a requisição POST, utilizamos a abordagem fluente da Rest Assured, que é composta pelos métodos given(), when(), then(), e outros. Vamos detalhar cada um desses componentes:

a) O **given()** é utilizado para configurar a requisição. Nele, você define os parâmetros e os dados que serão enviados com a requisição. No caso do

método createDelivery, utilizamos given() para definir o tipo de conteúdo da requisição e o corpo da requisição. Especificamente, contentType(ContentType.JSON) indica que o tipo de conteúdo da requisição é JSON, e body(bodyToSend) define o corpo da requisição, que é a string JSON contendo os dados da entrega. Também configuramos accept(ContentType.JSON) para indicar que esperamos uma resposta no formato JSON.

b) O método **when()** é utilizado para definir a ação que será realizada, como POST, GET, PUT e DELETE, que são os métodos HTTP mais comuns. Neste caso específico, estamos utilizando o método POST. Portanto, implementamos a requisição da seguinte forma: **when().post(url)**, que especifica que uma requisição POST será enviada para a URL construída. A URL é a combinação da URL base e do endpoint fornecido, para onde os dados da entrega serão enviados.
c) O método **then()** é utilizado para definir as etapas de validação da resposta. Ele é responsável por especificar as expectativas para a resposta da API. No exemplo, then() prepara o pipeline para extrair e analisar a resposta retornada pela API.
d) O método **extract()** extrai a resposta da requisição, e response() retorna o objeto Response que contém todos os detalhes da resposta, como o status code, o corpo da resposta, e os headers. Esta resposta é então armazenada na variável response, permitindo que você a análise e valide em testes subsequentes. Em resumo, o método **createDelivery()** configura e envia uma requisição
POST para a API, definindo o tipo de conteúdo e o corpo da requisição com a biblioteca Rest Assured. Após enviar a requisição, a resposta é extraída e armazenada para que possa ser validada, assegurando que a operação de criação de entrega foi bem-sucedida e que a API está funcionando conforme o esperado. Após a implementação de todos os métodos descritos, a classe **CadastroEntregasService()** final será estruturada da seguinte maneira:

package services;

import com.google.gson.Gson; import com.google.gson.GsonBuilder; import io.restassured.http.ContentType; import io.restassured.response.Response; import model.EntregaModel;

import static io.restassured.RestAssured.given;

## public class CadastroEntregasService {

final EntregaModel entregaModel = new EntregaModel(); public final Gson gson = new GsonBuilder() .excludeFieldsWithoutExposeAnnotation() .create(); public Response response; String baseUrl = "[http://localhost:8080"](http://localhost:8080");

public void setFieldsDelivery(String field, String value) { switch (field) {

||case|"numeroPedido"|->|
|---|---|---|---|
|entregaModel.setNumeroPedido(Integer.parseInt(value)); entregaModel.setNomeEntregador(value); entregaModel.setStatusEntrega(value); entregaModel.setDataEntrega(value);|case case case default|"nomeEntregador" "statusEntrega" "dataEntrega" ->|-> -> -> new|

throw IllegalStateException("Unexpected feld" + field); } }

public void createDelivery(String endPoint) { String url = baseUrl + endPoint; String bodyToSend = gson.toJson(entregaModel); response = given() .contentType(ContentType.JSON) .accept(ContentType.JSON) .body(bodyToSend) .when() .post(url) .then() .extract() .response(); } } Código-fonte 8 – Cadastro service funcional

Fonte: Elaborado pelo Autor (2024)

Com o **CadastroEntregasService** configurado e pronto para ser usado, o próximo passo é voltarmos e integrar esse serviço na classe de passos **CadastroEntregasSteps** que será responsável pelas interações com a API e pela serialização dos objetos durante os testes.

Primeiramente, precisamos garantir que a classe CadastroEntregasSteps inclua uma instância do CadastroEntregasService. Isso permitirá que os métodos da classe de passos façam uso do serviço para realizar operações de criação de entregas e outras ações necessárias para os testes então vamos criar o seguinte objeto **cadastroEntregasService**. package steps;

import io.cucumber.java.pt.Dado; import io.cucumber.java.pt.Então; import io.cucumber.java.pt.Quando; import services.CadastroEntregasService;

## public class CadastroEntregasSteps {

CadastroEntregasService cadastroEntregasService = new CadastroEntregasService(); } Código-fonte 9 – Cadastro steps objeto cadastroEntregasService

Fonte: Elaborado pelo Autor (2024)

Com o objeto cadastroEntregasService instanciado, podemos agora passar para a implementação do código Java do primeiro passo. Esse passo será responsável por configurar os dados da entrega a partir de uma lista de mapas fornecida no cenário de teste.

O método anotado com **@Dado("que eu tenha os seguintes dados da** **entrega:")** precisa ser implementado para ler os dados da entrega e configurar o modelo usando o serviço. No método que antes estava vazio, vamos adicionar o código para iterar sobre a lista de mapas que vem como DataTable fornecido pelo cenário de teste no arquivo CadastroEntrega.feature. e usar o **setFieldsDelivery()** para definir os valores dos campos da entrega.

@Dado("que eu tenha os seguintes dados da entrega:") public void queEuTenhaOsSeguintesDadosDaEntrega(List<Map<String, String>> rows) { for(Map<String, String> columns : rows) {

cadastroEntregasService.setFieldsDelivery(columns.get("campo"), columns.get("valor")); } } Código-fonte 10 – Cadastro steps chamando setFieldsDelivery()

Fonte: Elaborado pelo Autor (2024)

Nesse código, o método recebe uma lista de mapas, onde cada mapa representa um conjunto de dados para a entrega. O método itera sobre cada mapa e utiliza o método **setFieldsDelivery()** do objeto **cadastroEntregasService** para configurar os campos com os valores fornecidos. Feito isso o próximo passo é a implementação do código Java no método anotado com **@Quando("eu enviar a requisição para o endpoint {string} de** **cadastro de entregas")**, que antes estava vazio. Esse método será responsável por enviar a requisição para o endpoint de cadastro de entregas. @Quando("eu enviar a requisição para o endpoint {string} de cadastro de entregas") public void euEnviarARequisiçãoParaOEndpointDeCadastroDeEntregas(String endPoint) { cadastroEntregasService.createDelivery(endPoint); } Código-fonte 11 – Cadastro steps chamando createDelivery()

Fonte: Elaborado pelo autor (2024)

Dentro do método chamamos o método **createDelivery()** do **cadastroEntregasService**, passando o endPoint fornecido pelo cenário de teste no arquivo CadastroEntrega.feature. O método **createDelivery()** constrói a URL completa para a requisição POST combinando a URL base com o endpoint fornecido. Além disso, ele serializa o objeto entregaModel para JSON e envia a requisição POST para a URL construída. Com esses passos já preparados, o último passo é adicionar a implementação do código Java no método anotado com **@Então("o status code da resposta deve** **ser {int}")**, que antes estava vazio.

O método é utilizado para verificar se o código de status da resposta da API corresponde ao valor esperado fornecido pelo cenário de teste no arquivo CadastroEntrega.feature. @Então("o status code da resposta deve ser {int}") public void oStatusDaRespostaDeveSer(int statusCode) { Assert.assertEquals(statusCode, cadastroEntregasService.response.statusCode()); }

Código-fonte 12 – Cadastro steps validando status code

Fonte: Elaborado pelo Autor (2024)

Neste método, o parâmetro {int} é utilizado para receber o código de status esperado da resposta. Este valor é fornecido como um inteiro no cenário de teste no arquivo CadastroEntrega.feature. e representa o código de status HTTP que a resposta da API deve retornar.

O método compara o código de status esperado com o código de status da resposta obtida pela requisição. A comparação é feita utilizando o método **Assert.assertEquals()**, que verifica se o código de status da resposta cadastroEntregasService.response.statusCode() é igual ao código esperado fornecido no parâmetro.

A classe **CadastroEntregasSteps** final, após a inclusão de todos os métodos, ficará assim: package steps; import io.cucumber.java.pt.Dado; import io.cucumber.java.pt.Então; import io.cucumber.java.pt.Quando; import org.junit.Assert; import services.CadastroEntregasService; import java.util.List; import java.util.Map; public class CadastroEntregasSteps { CadastroEntregasService cadastroEntregasService = new CadastroEntregasService(); @Dado("que eu tenha os seguintes dados da entrega:") public void queEuTenhaOsSeguintesDadosDaEntrega(List<Map<String, String>> rows) { for(Map<String, String> columns : rows) {

cadastroEntregasService.setFieldsDelivery(columns.get("campo"), columns.get("valor")); } } @Quando("eu enviar a requisição para o endpoint {string} de cadastro de entregas") public void euEnviarARequisiçãoParaOEndpointDeCadastroDeEntregas(String endPoint) { cadastroEntregasService.createDelivery(endPoint); } @Então("o status code da resposta deve ser {int}") public void oStatusDaRespostaDeveSer(int statusCode) { Assert.assertEquals(statusCode, cadastroEntregasService.response.statusCode()); } } Código-fonte 13 – Cadastro steps funcional

Fonte: Elaborado pelo autor (2024)

Após seguirmos esses passos nosso primeiro teste, está pronto para ser executado. Para isso, voltamos ao arquivo **CadastroEntregas.feature**, onde temos o cenário escrito para o cadastro bem-sucedido de entrega. No ambiente de desenvolvimento Intellij onde o Cucumber está integrado, você encontrará um botão verde, geralmente simbolizando a execução dos testes, que pode ser identificado como um botão "Play" ou similar.

Figura 21 – Executando teste cadastro bem-sucedido

Fonte: Elaborada pelo autor (2024)

Ao clicar no botão verde o Cucumber irá executar o cenário de teste definido no arquivo **CadastroEntregas.feature**. O Cucumber começará lendo o arquivo e identificando o cenário de teste, preparando o ambiente necessário para a execução. Em seguida, ele executará os métodos anotados com **@Dado**, **@Quando** e **@Então** na classe **CadastroEntregasSteps**, seguindo a ordem estabelecida no cenário. Isso envolve preencher os dados da entrega, enviar a requisição para o endpoint e validar o código de status da resposta. Após a execução, um relatório será gerado, mostrando quais cenários passaram ou falharam, permitindo uma análise detalhada dos resultados dos testes.

1) Testes executados com sucesso:
Figura 22 – Cadastro bem-sucedido passou

Fonte: Elaborada pelo autor (2024)

2) Testes executados com falha:
Figura 23 – Cadastro bem-sucedido com falha

Fonte: Elaborada pelo autor (2024)

**IMPORTANTE:** Certifique-se de que o ambiente esteja corretamente configurado como mostrado no capítulo “configurando o ambiente” e que todos os serviços necessários estejam em funcionamento para garantir uma execução de teste bem-sucedida.

Se o teste passar, isso confirmará que a automação está funcionando conforme o esperado, validando que o processo de cadastro de entrega está operando corretamente.

**IMPORTANTE:** Link da solução implementada até o momento para download no GITHUB: [https://github.com/proflealvjo/testes-automatizados/tree/3.4-primeiro-](https://github.com/proflealvjo/testes-automatizados/tree/3.4-primeiro-) cenario

## 1.4.3 Validação do corpo das respostas API de entregas

Agora que já criamos nosso primeiro cenário de teste, cujo foco é validar o status code da resposta, podemos evoluir esse teste para torná-lo ainda mais robusto. Além de validar o código de status, é importante considerar que, em muitos casos, também precisamos validar o corpo da resposta do endpoint, verificando se mensagens de erro, sucesso, ou outros detalhes específicos estão presentes. Esse tipo de validação adicional permite que o teste seja mais completo, garantindo não apenas que a API responde, mas que ela responde de maneira correta e esperada em todos os aspectos. Conforme já temos o nosso cenário de sucesso "Cadastro bem-sucedido de entrega" implementado, vamos criar um cenário no arquivo CadastroEntregas.feature para cobrir uma situação em que o cadastro da entrega não seja realizado com sucesso. Este novo cenário será chamado de "**Cadastro de entrega sem sucesso** **ao passar o campo statusEntrega inválido**" e deverá seguir alguns passos adicionais escritos em Gherkin para simular uma condição em que a requisição falha, como quando há dados inválidos ou ausentes. Neste novo cenário, vamos testar o comportamento da endpoint da API quando o campo **statusEntrega** recebe um valor inválido. Neste caso ao tentar cadastrar uma

entrega ela só aceita três valores específicos: **EM_SEPARACAO**, **EM_TRANSPORTE** e **ENTREGUE**. Qualquer valor fora desses três será considerado inválido e resultará em um erro de validação. Ao enviar o valor diferente "**EM_ROTA**", esperamos que o endpoint da API retorne um código de status 400, indicando que a requisição é inválida. Além disso vai fornecer uma mensagem clara no corpo da resposta explicando o motivo da falha, como: { "message": "Dados fornecidos estão em formato inválido." } Código-fonte 14 – Resposta de erro ao passar dados inválidos

Fonte: Elaborado pelo autor (2024)

Vamos escrever o novo cenário logo abaixo do cenário de sucesso, para simular esse comportamento de falha da requisição: Cenário: Cadastro de entrega sem sucesso ao passar o campo statusEntrega inválido **Dado** que eu tenha os seguintes dados da entrega: | campo | valor | | numeroPedido | 1 | | nomeEntregador | Ana Silva | | statusEntrega | EM_ROTA | | dataEntrega | 2024-08-22 | **Quando** eu enviar a requisição para o endpoint "/entregas" de cadastro de entregas **Então** o status code da resposta deve ser 400 Código-fonte 15 – Cadastro sem sucesso de entrega feature

Fonte: Elaborado pelo autor (2024)

Ainda assim, mesmo com o cenário **"Cadastro de entrega sem sucesso ao** **passar o campo statusEntrega inválido"** escrito dessa forma, ele não está totalmente preparado para validar o corpo de resposta da requisição, que é o nosso objetivo neste momento. Atualmente, o cenário apenas verifica se o status code retornado é **400**, mas não garante que a mensagem de erro correta seja exibida no corpo da resposta.

Para alcançar essa validação mais completa, precisamos incluir um novo passo no Gherkin chamado **"E"** e que assegure que a mensagem de erro retornada pela API

corresponda exatamente ao esperado. Esse novo passo irá verificar se o corpo da resposta contém a mensagem específica "Dados fornecidos estão em formato inválido." O cenário atualizado, com a verificação adicional, ficará assim: Cenário: Cadastro de entrega sem sucesso ao passar o campo statusEntrega inválido **Dado** que eu tenha os seguintes dados da entrega: | campo | valor | | numeroPedido | 1 | | nomeEntregador | Ana Silva | | statusEntrega | EM_ROTA | | dataEntrega | 2024-08-22 | **Quando** eu enviar a requisição para o endpoint "/entregas" de cadastro de entregas **Então** o status code da resposta deve ser 400 **E** o corpo de resposta de erro da api deve retornar a mensagem "Dados fornecidos estão em formato inválido." Código-fonte 16 – Novo passo de validação de mensagem erro

Fonte: Elaborado pelo autor (2024)

Com este novo passo adicionado **E o corpo de resposta de erro da api deve** **retornar a mensagem "Dados fornecidos estão em formato inválido.**", garantimos que, além de verificar o código de status, o teste também valida se a mensagem de erro esperada é realmente retornada pela API, proporcionando um nível de verificação mais robusto para o cenário de falha. Ao adotar essa abordagem, conseguimos reaproveitar os passos já escritos, uma das principais vantagens do Gherkin. Dessa forma, foi necessário escrever apenas um novo passo para validar a mensagem de retorno de erro, o que irá nos permitir implementar o mínimo de código adicional necessário para as novas validações de cadastro de entregas. Agora que escrevemos esse novo passo, vamos implementá-lo na nossa classe de **CadastroEntregasSteps** e prosseguir com as implementações necessárias em Java para garantir que a validação desse passo seja realizada com sucesso. No arquivo de CadastroEntrega.feature, clique na lâmpada amarela de sugestão ao lado do novo passo destacado no arquivo. Esse novo passo, estará

sublinhados em amarelo. Alternativamente, você pode pressionar Alt + Enter para abrir as opções. Em seguida, selecione a opção "Create step definition".

Figura 24 – Steps cadastro sem sucesso

Fonte: Elaborada pelo autor (2024)

Na janela que se abre, iremos selecionar o arquivo CadastroEntregasSteps já existente para criar a definição do passo.

Figura 25 – Configurando steps cadastro sem sucesso

Fonte: Elaborada pelo autor (2024)

Após selecionar o arquivo CadastroEntregasSteps, será criado um novo passo no arquivo com a seguinte definição. @E("o corpo de resposta de erro da api deve retornar a mensagem {string}") public void oCorpoDeRespostaDeErroDaApiDeveRetornarAMensagem(String arg0) { }

Código-fonte 17 – Código step de validação de mensagem de erro

Fonte: Elaborado pelo autor (2024)

Por boas práticas, devemos renomear o argumento arg0 para algo mais significativo e alinhado com o contexto do passo. No caso, o argumento pode ser renomeado para message, que representará a mensagem de erro a ser validada. @E("o corpo de resposta de erro da api deve retornar a mensagem {string}") public void oCorpoDeRespostaDeErroDaApiDeveRetornarAMensagem(String message) { } Código-fonte 18 – Ajuste no step de validação demensagem de erro

Fonte: Elaborado pelo autor (2024)

O próximo passo é criar o modelo que represente a resposta de erro. Isso nos permitirá deserializar o JSON para objeto Java e acessar a mensagem de erro. Para isso, criaremos um novo modelo dentro do pacote **src/test/java/model** chamado **ErrorMessageMode**l. A classe ErrorMessageModel será responsável por mapear a estrutura da resposta de erro e facilitar a manipulação dos dados em nossos testes. package model; *import com.google.gson.annotations.Expose;* *import lombok.Data;*

*@Data* *public class ErrorMessageModel {* *@Expose* private String message; } Código-fonte 19 – Modelo de mensagem de erro

Fonte: Elaborado pelo autor (2024)

Após criar o modelo ErrorMessageModel, o próximo passo é voltar ao arquivo de CadastroEntregasSteps e concluir a implementação do código java no passo **"@E("o corpo de resposta de erro da api deve retornar a mensagem {string}")"** que estava vazio. @E("o corpo de resposta de erro da api deve retornar a mensagem {string}") public void oCorpoDeRespostaDeErroDaApiDeveRetornarAMensagem(String message) { ErrorMessageModel errorMessageModel = cadastroEntregasService.gson.fromJson( cadastroEntregasService.response.jsonPath().prettify(), ErrorMessageModel.class); Assert.assertEquals(message, errorMessageModel.getMessage()); } Código-fonte 20 – Código validação de mensagem de erro implementado

Fonte: Elaborado pelo autor (2024)

Primeiro, usamos o método fromJson do gson, acessado através do objeto cadastroEntregasService, para converter a resposta da API em um objeto da classe ErrorMessageModel. A resposta da API, armazenada em cadastroEntregasService.response, é convertida para uma string formatada em JSON usando jsonPath().prettify(). Em seguida, fromJson transforma essa string JSON em um objeto da classe ErrorMessageModel. Com o objeto **errorMessageModel** criado, acessamos a mensagem de erro com o método **getMessage()**. Comparamos essa mensagem com a mensagem esperada, fornecida pelo cenário de teste no arquivo CadastroEntrega.feature. para o método, utilizando Assert.assertEquals. Essa asserção garante que a mensagem retornada pela API corresponde à mensagem esperada. Se a comparação falhar, o teste indicará que houve um problema com a mensagem de erro retornada pela API. Agora que implementamos a validação e entendemos o que o código faz, podemos executar o teste. Para isso, voltamos ao arquivo CadastroEntrega.feature, localizamos o cenário **"Cadastro de entrega sem sucesso ao passar o campo** **statusEntrega inválido"**, e clicamos no ícone de execução (play). Em seguida, selecionamos a opção "Run" para executar o teste e verificar se tudo está funcionando corretamente.

Figura 26 – Executando teste cadastro sem sucesso

Fonte: Elaborada pelo autor (2024)

Se o teste for bem-sucedido, você verá uma mensagem no terminal indicando que os testes foram executados com sucesso, confirmando que a validação da mensagem de erro está funcionando conforme esperado.

Figura 27 – Cadastro sem sucesso passou

Fonte: Elaborada pelo autor (2024)

Caso a mensagem de erro retornada pela API seja diferente da mensagem esperada, a asserção falhará e o terminal exibirá uma mensagem de erro, indicando que houve uma discrepância e o teste não passou. Isso ajudará a identificar se houve alterações inesperadas na resposta da API.

Figura 28 – Cadastro sem sucesso com falha

Fonte: Elaborada pelo autor (2024)

Com isso, conseguimos simular um cenário de erro e focar na validação do corpo da resposta do endpoint na API de entregas. Também criamos modelos para representar os objetos de resposta, permitindo a deserialização e manipulação desses objetos conforme necessário, o que é essencial para garantir que a API se comporte conforme o esperado em diferentes situações.

**IMPORTANTE:** Link da solução implementada até o momento para download no GITHUB: [https://github.com/proflealvjo/testes-automatizados/tree/3.4.3-validando-](https://github.com/proflealvjo/testes-automatizados/tree/3.4.3-validando-) response

## 1.4.4 Usando contexto nos testes da API de entregas

Agora que já vimos como validar o corpo das respostas, outro ponto muito importante no desenvolvimento de testes com Gherkin é o uso de **contexto**. O contexto no Gherkin permite definir condições ou estados iniciais que precisam estar presentes antes da execução de um cenário. Isso ajuda a preparar o ambiente de teste e a garantir que os testes sejam executados de maneira consistente, independentemente da ordem ou da combinação de cenários. Ele é fundamental para garantir que todos os cenários sejam reproduzidos sob as mesmas condições, aumentando a confiabilidade e a reprodutibilidade dos testes automatizados. Imagine que queremos criar um cenário para deletar uma entrega. Esse cenário deve ser autossuficiente, ou seja, não podemos usar um ID fixo para a entrega a ser deletada, pois isso faria o teste falhar caso não houvesse dados no banco. O que devemos fazer, então, é sempre criar uma entrega antes de tentar deletá-la. Após criar a entrega, recuperamos o ID gerado para então realizar a deleção. Isso garante um ciclo de teste ponta a ponta, onde o estado inicial é configurado dinamicamente, aumentando a robustez e a precisão dos nossos testes. Agora que entendemos a parte teórica sobre o uso de contexto no Gherkin, vamos colocar esse conhecimento em prática e criar um cenário de deleção de entrega utilizando o conceito de contexto. Para isso, primeiramente, vamos criar um novo arquivo de feature dentro da pasta **src/test/resources** chamado **ExemploContexto.feature.**

Após criar o arquivo ExemploContexto.feature, vamos escrever a parte de contexto necessária para o nosso cenário de deleção de entrega. Como já temos a parte de criação de entregas pronta, não será necessário criar novos steps podemos simplesmente reaproveitar os já existentes para criar o contexto adequado. # language: pt

Funcionalidade: Deletar uma entrega Como usuário da API Quero conseguir deletar uma entrega Para que o registro seja apagado corretamente no sistema

## Contexto: Cadastro bem-sucedido de entrega

Dado que eu tenha os seguintes dados da entrega: | campo | valor | | numeroPedido | 1 | | nomeEntregador | Ana Silva | | statusEntrega | EM_SEPARACAO | | dataEntrega | 2024-08-22 | Quando eu enviar a requisição para o endpoint "/entregas" de cadastro de entregas Então o status code da resposta deve ser 201 Código-fonte 21 – Adicionando cadastro bem-sucedido como contexto

Fonte: Elaborado pelo autor (2024)

Neste arquivo ExemploContexto.feature, pegamos o cenário de criação bem- sucedida de entrega e o colocamos no topo como um **contexto**. Isso indica ao Gherkin que esses passos devem ser executados antes de cada cenário definido no arquivo. Agora que já estruturamos o **contexto** para garantir que uma entrega seja criada antes de qualquer operação, vamos escrever nosso primeiro cenário de deleção. Para incluir este cenário, ele deve ser escrito logo abaixo do **contexto** definido. Cenário: Deve ser possível deletar uma entrega Dado que eu recupere o ID da entrega criada no contexto Quando eu enviar a requisição com o ID para o endpoint "/entregas" de deleção de entrega Então o status code da resposta deve ser 204

Código-fonte 22 – Novos passos de deleção de entrega feature

Fonte: Elaborado pelo autor (2024)

Neste cenário, reutilizamos o passo já existente para validar que o status code da resposta que é para a deleção realizada com sucesso. Além disso, implementamos dois novos passos. O primeiro passo é **recuperar o ID da entrega** **criada no contexto**. Isso é essencial para que possamos buscar o ID da entrega que foi criada durante a execução do contexto, garantindo que o ID correto seja passado na requisição de deleção. O segundo passo é **enviar a requisição de deleção** **utilizando o ID recuperado**. Esse passo irá executar a requisição HTTP de deleção, empregando o ID obtido anteriormente para direcionar a requisição ao recurso específico que deve ser deletado.

Agora que escrevemos esses novos passos, vamos implementá-lo na nossa classe de CadastroEntregasSteps e prosseguir com as implementações necessárias em Java para garantir que a validação desses passos seja realizada com sucesso. No arquivo de ExemploContexto.feature, clique na lâmpada amarela de sugestão ao lado de um dos novos passos destacados no arquivo de feature. Esses novos passos, estarão sublinhados em amarelo. Alternativamente, você pode pressionar Alt + Enter para abrir as opções. Em seguida, selecione a opção "Create all step definitions".

Figura 29 – Steps deletar uma entrega

Fonte: Elaborada pelo autor (2024)

Na janela que se abre, iremos selecionar o arquivo CadastroEntregasSteps já existente para criar a definição dos passos.

Figura 30 – Configurando steps deletar uma entrega

Fonte: Elaborada pelo autor (2024)

Após selecionar o arquivo CadastroEntregasSteps, serão criados dois novos passos no arquivo com a seguinte definição.

@Dado("que eu recupere o ID da entrega criada no contexto") public void queEuRecupereOIDDaEntregaCriadaNoContexto() { }

@Quando("eu enviar a requisição com o ID para o endpoint {string} de deleção de entrega") public void euEnviarARequisiçãoComOIDParaOEndpointDeDeleçãoDeEntrega(String arg0) { } Código-fonte 23 – Código steps de deleção de entrega

Fonte: Elaborado pelo autor (2024)

Por boas práticas, devemos renomear o argumento arg0 para algo mais significativo e alinhado com o contexto do passo. No caso, o argumento pode ser renomeado para endPoint.

@Quando("eu enviar a requisição com o ID para o endpoint {string} de deleção de entrega") public void euEnviarARequisiçãoComOIDParaOEndpointDeDeleçãoDeEntrega(String endPoint) { } Código-fonte 24 – Ajuste no step de deleção de entrega

Fonte: Elaborado pelo autor (2024)

Agora que geramos os steps, eles ainda estão vazios, sem nenhuma validação de lógica. Precisamos adicionar a lógica correspondente na classe **CadastroEntregasService**, localizada em **src/test/java/service**. Primeiramente, vamos criar um método para recuperar o ID. Para isso, vamos definir a variável **String** **idDelivery** na classe, ela será responsável por armazenar o ID que vamos recuperar. Após isso vamos criar um método chamado **retrieveIdDelivery()** ele será responsável por recuperar o ID a ser delatado.

public void retrieveIdDelivery() { idDelivery = String.valueOf(gson.fromJson(response.jsonPath().prettify(), EntregaModel.class).getNumeroEntrega()); }

Código-fonte 25 – Cadastro service método retrieveIdDelivery()

Fonte: Elaborado pelo autor (2024)

Nesse método o **response** representa a criação de delivery realizada no contexto do arquivo de ExemploContexto.feature, portanto, armazena o ID que precisamos deletar. O método irá converter a resposta JSON em um objeto da classe EntregaModel, extrair o campo numeroEntrega que nesse contexto e o ID que precisamos e armazená-lo na variável idDelivery. Depois de definir o método **retrieveIdDelivery()**, podemos avançar para a requisição de deleção. Diferente do método createDelivery(), que utiliza o método POST, para a deleção usamos o método DELETE. Com isso em mente vamos criar um novo método chamado **deleteDelivery()**.

No método **deleteDelivery()**, a requisição não possui um corpo (body) e o delivery a ser deletado é especificado como um parâmetro na URL. A URL é construída concatenando o baseUrl, o endPoint e o idDelivery, que é o ID do delivery a ser deletado utilizando o método **when().delete(url)**. E o response da requisição é extraído e armazenado para futuras validações. public void deleteDelivery(String endPoint) { String url = String.format("%s%s/%s", baseUrl, endPoint, idDelivery); response = given() .accept(ContentType.JSON) .when() .delete(url) .then() .extract() .response(); } Código-fonte 26 – Cadastro service método deleteDelivery()

Fonte: Elaborado pelo autor (2024)

Com as implementações dos métodos **retrieveIdDelivery()** e **deleteDelivery()** podemos agora passar para a implementação do código Java nos steps na classe CadastroEntregasSteps que estão vazios.

O método anotado com **@Dado("que eu recupere o ID da entrega criada no** **contexto")** precisa ser implementado o código Java para recuperação do ID ser deletado. @Dado("que eu recupere o ID da entrega criada no contexto") public void queEuRecupereOIDDaEntregaCriadaNoContexto() { cadastroEntregasService.retrieveIdDelivery(); }

Código-fonte 27 – Cadastro steps chamando retrieveIdDelivery()

Fonte: Elaborado pelo autor (2024)

Nesse código, o método é responsável por recuperar o ID da entrega criada no contexto do teste usando o método **retrieveIdDelivery()** da instância cadastroEntregasService.

Feito isso o próximo passo é a implementação do código Java no método anotado com **@Quando("eu enviar a requisição com o ID para o endpoint {string}** **de deleção de entrega").** Esse método será responsável por enviar a requisição para o endpoint de deleção de entregas. @Quando("eu enviar a requisição com o ID para o endpoint {string} de deleção de entrega") public void euEnviarARequisiçãoComOIDParaOEndpointDeDeleçãoDeEntrega(String endPoint) { cadastroEntregasService.deleteDelivery(endPoint); } Código-fonte 28 – Cadastro steps chamando deleteDelivery()

Fonte: Elaborado pelo autor (2024)

Nesse código, o método é responsável por enviar uma requisição de deleção para o endpoint especificado com o ID da entrega recuperado anteriormente. O método **deleteDelivery** da instância cadastroEntregasService é chamado, recebendo o endPoint fornecida pelo cenário de teste no arquivo ExemploContexto.feature. Ao chamar deleteDelivery(endPoint), a requisição DELETE é enviada para o endpoint fornecido, permitindo assim a remoção da entrega do sistema. Agora que implementamos as validações e entendemos o que o código faz, podemos executar o teste. Para isso, voltamos ao arquivo ExemploContexto.feature, localizamos o cenário **"Deve ser possível deletar uma entrega"**, e clicamos no ícone de execução (play). Em seguida, selecionamos a opção "Run" para executar o teste e verificar se tudo está funcionando corretamente.

Figura 31 – Executando teste para deletar uma entrega

Fonte: Elaborada pelo autor (2024)

Se o teste for bem-sucedido, você verá uma mensagem no terminal indicando que os testes foram executados com sucesso e que rodou um total de 6 steps ao invés de 4 porque ele considerou o contexto cirando uma entrega para após isso deletar ela, confirmando que a validação da mensagem de erro está funcionando conforme esperado.

Figura 32 – Deletar uma entrega que passou

Fonte: Elaborada pelo autor (2024)

Com isso, conseguimos aplicar o uso de contextos nos testes para definir condições que devem ser atendidas antes da execução de um cenário. Essa abordagem permite reaproveitar passos já existentes, otimizando a criação de cenários de teste e garantindo que todas as condições necessárias sejam configuradas corretamente antes da execução dos testes específicos.

**IMPORTANTE:** Link da solução implementada até o momento para download no GITHUB: [https://github.com/proflealvjo/testes-automatizados/tree/3.4.4-usando-](https://github.com/proflealvjo/testes-automatizados/tree/3.4.4-usando-) contexto

## 1.4.5 Testes de contrato usando JSON Schema

Agora que entendemos o uso de contextos no Gherkin e como aplicar testes em diferentes abordagens, é importante explorar uma metodologia adicional para garantir a qualidade das APIs: os testes de contrato usando JSON Schema. Testes de contrato são uma técnica fundamental no desenvolvimento de APIs que visa assegurar que a comunicação entre o cliente e o servidor esteja em conformidade com um "contrato" previamente definido. Esse contrato especifica a estrutura e os requisitos dos dados trocados entre os sistemas, garantindo que qualquer mudança no sistema não quebre a integração com outros serviços. Um contrato de API tipicamente inclui detalhes sobre os formatos dos dados, as estruturas esperadas e os valores permitidos. Validar o contrato ajuda a identificar discrepâncias e problemas antes que eles afetem o funcionamento de sistemas dependentes. JSON Schema é uma ferramenta usada para definir e validar a estrutura dos dados JSON, permitindo descrever o formato, os tipos e as restrições dos dados. Com JSON Schema, podemos definir as estruturas esperadas dos dados, validar se os dados recebidos ou enviados estão de acordo com o esquema definido e até gerar documentação para outros desenvolvedores entenderem a estrutura esperada dos dados. Para implementar testes de contrato usando JSON Schema, é necessário seguir alguns passos. Primeiro, criamos um arquivo de esquema JSON que descreva a estrutura esperada da resposta da API. Esse arquivo servirá como referência para validação. Em seguida, utilizamos uma ferramenta de teste de APIs, Rest Assured, para fazer requisições à API e obter as respostas. Com o JSON Schema, validamos as respostas da API contra o esquema definido, garantindo que a resposta esteja em conformidade com o contrato. Finalmente, analisamos os resultados da validação para identificar quaisquer erros ou discrepâncias e, se houver problemas, eles devem ser corrigidos para garantir a conformidade.

Agora que entendemos a teoria dos testes de contrato usando JSON Schema, vamos aplicar esses conceitos ao nosso projeto de testes. Para isso, primeiro devemos preparar o ambiente de desenvolvimento incluindo mais duas bibliotecas necessárias no arquivo pom.xml do nosso projeto. <!--Json Schema Validator --> <dependency> <groupId>com.networknt</groupId> <artifactId>json-schema-validator</artifactId> <version>1.5.1</version> </dependency> <!--Json --> <dependency> <groupId>org.json</groupId> <artifactId>json</artifactId> <version>20240303</version> </dependency> Código-fonte 29 – Atualizando pom.xml

Fonte: Elaborado pelo autor (2024)

A biblioteca **json-schema-validator** é usada para validar dados JSON contra um esquema definido, garantindo que eles estejam em conformidade com a versão 4 do JSON Schema. Isso é crucial para assegurar que as respostas da API correspondam à estrutura esperada e identificar quaisquer inconsistências. Já a biblioteca **org.json**, fornece ferramentas para criar, manipular e consultar objetos JSON em Java. Ela facilita a conversão da resposta da API para um formato que pode ser validado contra o esquema e permite integrar o esquema JSON com a resposta para realizar a validação. Feito isso, a resposta da API será baseada em um teste já escrito chamado "Cadastro bem-sucedido de entrega" do arquivo CadastroEntregas.feature. Escolhemos esse teste porque, quando ele nos devolve o status 201, também retorna um corpo como resposta, tornando-o ideal para basear nosso contrato. A ideia é garantir que a resposta esteja de acordo com o esperado, caso contrário, quem consome essa API poderia ter problemas de integração.

O contrato vai ser baseado nessa resposta:

{ "numeroEntrega": 1, "numeroPedido": 2, "nomeEntregador": "Ana Silva", "statusEntrega": "EM_SEPARACAO", "dataEntrega": "2024-08-22" } Código-fonte 30 – Base do contrato

Fonte: Elaborado pelo autor (2024)

Agora, o próximo passo é criar a pasta onde os arquivos de esquema serão armazenados. Crie a pasta **schemas** em **src/test/resources** para organizar os arquivos de esquema JSON necessários para a validação.

Com isso, o próximo passo é gerar o nosso contrato. Embora existam várias ferramentas online que ajudam a converter JSON em JSON Schema, utilizaremos o site ([https://extendsclass.com/json-schema-validator.html](https://extendsclass.com/json-schema-validator.html) ). Neste site, basta colar o JSON no campo fornecido e clicar em “Generate Schema From JSON”. O Json Schema correspondente será gerado automaticamente, fornecendo a estrutura necessária para validar nossas respostas da API.

Figura 33 – Gerador json schema

Fonte: Elaborada pelo autor (2024)

Após gerar o Json Schema no site, o próximo passo é copiar o esquema gerado e criar um arquivo chamado **cadastro-bem-sucedido-de-entrega.json** na pasta **src/test/resources/schemas**. Cole o Json Schema copiado dentro desse arquivo e salve-o.

Figura 34 – Gerando arquivo json schema

Fonte: Elaborada pelo autor (2024)

Agora, é importante entender a estrutura do arquivo schema.json que criamos. { "definitions": {}, "$schema": "[http://json-schema.org/draft-07/schema#"](http://json-schema.org/draft-07/schema#"), "$id": "[https://example.com/object1725559416.json"](https://example.com/object1725559416.json"), "title": "Root", "type": "object", "required": [ "numeroEntrega", "numeroPedido", "nomeEntregador", "statusEntrega", "dataEntrega"], "properties": { "numeroEntrega": { "$id": "#root/numeroEntrega", "title": "Numeroentrega", "type": "integer", "examples": [ 1], "default": 0 }, "numeroPedido": { "$id": "#root/numeroPedido", "title": "Numeropedido", "type": "integer", "examples": [ 2], "default": 0 }, "nomeEntregador": {

"$id": "#root/nomeEntregador", "title": "Nomeentregador", "type": "string", "default": "", "examples": [ "Ana Silva"], "pattern": "^.*$" }, "statusEntrega": { "$id": "#root/statusEntrega", "title": "Statusentrega", "type": "string", "default": "", "examples": [ "EM_SEPARACAO"], "pattern": "^.*$" }, "dataEntrega": { "$id": "#root/dataEntrega", "title": "Dataentrega", "type": "string", "default": "", "examples": [ "2024-08-22"], "pattern": "^.*$" } } } Código-fonte 31 – Contrato finalizado

Fonte: Elaborado pelo autor (2024)

Este esquema define a estrutura esperada para a resposta da API ao cadastrar uma entrega com sucesso. Vamos detalhar os principais elementos:

- **$schema:** Especifica a versão do JSON Schema usada.
- **$id:** Um identificador único para o esquema.
- **title:** Um título descritivo para o esquema.
- **type:** Define que o objeto esperado é um "object".
- **required:** Lista dos campos que são obrigatórios na resposta. Aqui, numeroEntrega, numeroPedido, nomeEntregador, statusEntrega, e dataEntrega são obrigatórios.

- **properties:** Define as propriedades do objeto esperado, incluindo seus tipos e valores padrão. Por exemplo, numeroEntrega e numeroPedido devem ser inteiros, enquanto nomeEntregador, statusEntrega e dataEntrega devem ser strings. Cada propriedade do esquema Json Schema é detalhada com um título (title),
um tipo (type), um valor padrão (default), e exemplos (examples). Alguns campos também possuem um padrão de expressão regular (pattern), que define as regras que o valor da string deve seguir. O contrato é totalmente personalizável, permitindo que você inclua as modificações necessárias para validar os aspectos específicos que deseja garantir. Agora com isso em mente, vamos criar o teste de contrato propriamente dito. Para manter a estrutura clara e facilitar o entendimento, separaremos os testes de contrato criando um novo arquivo **ExemploContrato.feature** dentro da pasta **“src/test/resources/features”**. O próximo passo é escrever o teste no arquivo ExemploContrato.feature. Como o teste de contrato será baseado no teste existente de "Cadastro bem-sucedido de entrega", podemos reaproveitar esse teste e adicionar apenas os passos necessários para validar o contrato. Inicialmente, o arquivo ficará estruturado da seguinte forma:

## # language: pt

Funcionalidade: Validar o contrato ao realizar um cadastro bem-sucedido de entrega Como usuário da API Quero cadastrar uma nova entrega bem-sucedido Para que eu cosniga validar se o contrato esta conforme o esperado

Cenario: Validar contrato do cadastro bem-sucedido de entrega Dado que eu tenha os seguintes dados da entrega: | campo | valor | | numeroPedido | 1 | | nomeEntregador | Ana Silva | | statusEntrega | EM_SEPARACAO | | dataEntrega | 2024-08-22 | Quando eu enviar a requisição para o endpoint "/entregas" de cadastro de entregas Então o status code da resposta deve ser 201 Código-fonte 32 – Validar contrato cadastro bem-sucedido feature inicial

Fonte: Elaborado pelo autor (2024)

Vamos incluir dois novos passos no cenário **“Validar contrato do cadastro** **bem-sucedido de entrega”**. O primeiro passo especificará o arquivo de contrato que o teste deve usar como referência. O segundo passo será responsável por validar a resposta da API em conformidade com o contrato definido. Esses passos serão adicionados logo abaixo do passo **“Então o status code da resposta deve ser 201”**.

E que o arquivo de contrato esperado é o "Cadastro bem- sucedido de entrega" Então a resposta da requisição deve estar em conformidade com o contrato selecionado Código-fonte 33 – Novos passos validar contrato cadastro bem-sucedido feature

Fonte: Elaborado pelo autor (2024)

Agora que escrevemos esses novos passos, vamos implementá-lo na nossa classe de CadastroEntregasSteps e prosseguir com as implementações necessárias em Java para garantir que a validação desses passos seja realizada com sucesso. No arquivo de ExemploContrato.feature, clique na lâmpada amarela de sugestão ao lado de um dos novos passos destacados no arquivo de feature. Esses novos passos, estarão sublinhados em amarelo. Alternativamente, você pode

pressionar Alt + Enter para abrir as opções. Em seguida, selecione a opção "Create all step definitions".

Figura 35 – Steps validação contrato

Fonte: Elaborada pelo autor (2024)

Na janela que se abre, iremos selecionar o arquivo CadastroEntregasSteps já existente para criar a definição dos passos.

Figura 36 – Configurando steps validação contrato

Fonte: Elaborada pelo autor (2024)

Após selecionar o arquivo CadastroEntregasSteps, serão criados dois novos passos no arquivo com a seguinte definição.

@E("que o arquivo de contrato esperado é o {string}") public void queOArquivoDeContratoEsperadoÉO(String arg0) { }

@Então("a resposta da requisição deve estar em conformidade com o contrato selecionado") public void aRespostaDaRequisiçãoDeveEstarEmConformidadeComOContratoSelecionado() { } Código-fonte 34 – Código steps de validação de contrato

Fonte: Elaborado pelo autor (2024)

Por boas práticas, devemos renomear o argumento arg0 para algo mais significativo e alinhado com o contexto do passo. No caso, o argumento pode ser renomeado para contract.

@E("que o arquivo de contrato esperado é o {string}") public void queOArquivoDeContratoEsperadoÉO(String contract) { }

Código-fonte 35 – Ajuste no step validação de contrato

Fonte: Elaborado pelo autor (2024)

Agora que geramos os steps, eles ainda estão vazios, sem nenhuma validação de lógica. Precisamos adicionar a lógica correspondente na classe CadastroEntregasService, localizada em **“src/test/java/service”**. Primeiramente, definiremos três variáveis essenciais para trabalhar com o Json Schema. A variável **schemasPath**, do tipo **String**, armazenará o caminho do diretório onde os arquivos de esquema estão localizados, que é **"src/test/resources/schemas/"**. Esse caminho facilita o acesso aos arquivos de esquema durante a execução dos testes. A variável **jsonSchema**, do tipo **JSONObject**, será utilizada para carregar e manipular o esquema JSON a partir do

arquivo, permitindo validar se a resposta da API está em conformidade com o contrato definido. Por último, a variável **mapper**, do tipo **ObjectMapper**, que é uma instância da classe ObjectMapper da biblioteca Jackson. O ObjectMapper é fundamental para converter o corpo da resposta da API de Json para JsonNode, uma estrutura que facilita a comparação com o Json Schema. Com essa variável, conseguimos transformar o Json da resposta em um formato que pode ser validado contra o Json Schema definido.

String schemasPath = "src/test/resources/schemas/"; JSONObject jsonSchema; private final ObjectMapper mapper = new ObjectMapper(); Código-fonte 36 – Cadastro service variáveis teste de contrato

Fonte: Elaborado pelo autor (2024)

Após isso, criaremos o método **loadJsonFromFile()**. Esse método é responsável por carregar o Json Schema a partir de um arquivo especificado pelo filePath. Ele utiliza a classe Files para abrir um fluxo de entrada (InputStream) do arquivo, e o JSONTokener para converter esse fluxo em um JSONObject. private JSONObject loadJsonFromFile(String filePath) throws IOException { try (InputStream inputStream = Files.newInputStream(Paths.get(filePath))) { JSONTokener tokener = new JSONTokener(inputStream); return new JSONObject(tokener); } } Código-fonte 37 – Cadastro service método loadJsonFromFile()

Fonte: Elaborado pelo autor (2024)

Além disso, será criado o método **setContract().** Esse método define qual contrato deve ser utilizado para a validação. Dependendo do valor do parâmetro contract, o método carrega o Json Schema correspondente usando o método **loadJsonFromFile()**. Por exemplo, para o contrato "Cadastro bem-sucedido de entrega", ele carrega o arquivo cadastro-bem-sucedido-de-entrega.json localizado no diretório especificado por schemasPath. Caso o contrato não esteja previsto, o método lança uma exceção IllegalStateException, indicando que o contrato fornecido não é

esperado. O método é preparado para lidar com a adição de novos contratos: se houver mais arquivos de contrato na pasta schemas, basta adicionar um novo case no switch para carregar o Json Schema correspondente. Dessa forma, o método assegura que o esquema arquivo correto seja carregado para validação com base no contrato selecionado.

public void setContract(String contract) throws IOException { switch (contract) { case "Cadastro bem-sucedido de entrega"-> jsonSchema = loadJsonFromFile(schemasPath + "cadastro-bem- sucedido-de-entrega.json"); default-> throw new IllegalStateException("Unexpected contract" + contract); } } Código-fonte 38 – Cadastro service método setContract()

Fonte: Elaborado pelo autor (2024)

Por último, vamos implementar o método **validateResponseAgainstSchema()**. Esse método valida a resposta da API contra o esquema JSON previamente setado pelo método **setContract()**. Primeiro, ele obtém o corpo da resposta como uma String e o converte para um JSONObject. Em seguida, usa o esquema JSON carregado através da variável jsonSchema que foi definida pelo método **setContract()** para configurar o JsonSchemaFactory e criar um JsonSchema. O corpo da resposta é então convertido para um JsonNode usando o ObjectMapper. O método valida o JsonNode da resposta contra o JsonSchema e retorna um conjunto de ValidationMessage contendo quaisquer erros de validação encontrados. Isso permite verificar se a resposta da API está em conformidade com o contrato esperado e é essencial para garantir a integridade das respostas da API.

public Set<ValidationMessage> validateResponseAgainstSchema() throws IOException {

JSONObject jsonResponse = new JSONObject(response.getBody().asString());

|JsonSchemaFactory|||schemaFactory|=|
|---|---|---|---|---|
|JsonSchemaFactory.getInstance(SpecVersion.VersionFlag.V4);|||||
|JsonSchema JsonNode jsonResponseNode = mapper.readTree(jsonResponse.toString());||= schemaFactory.getSchema(jsonSchema.toString());|||
|Set<ValidationMessage> schema.validate(jsonResponseNode); return }|Código-fonte 39 – Cadastro service método validateResponseAgainstSchema()|Fonte: Elaborado pelo autor (2024)|schemaValidationErrors|=|

schema

schemaValidationErrors;

Para finalizar o entendimento, a validação do contrato ocorre da seguinte forma. O contrato Json especificado é utilizado para verificar se os campos da resposta da API estão em conformidade com o esquema definido. Isso inclui a verificação de tipos de dados (por exemplo, se um campo deve ser uma string, um número inteiro ou uma lista), a presença de campos obrigatórios, e outras restrições especificadas no esquema. Com as implementações dos métodos **setContract()** e **validateResponseAgainstSchema()** podemos agora passar para a implementação do código Java nos steps na classe CadastroEntregasSteps que estão vazios. O método anotado com **@E("que o arquivo de contrato esperado é o** **{string}")** precisa ser implementado o código Java para selecionar o contrato esperado. @E("que o arquivo de contrato esperado é o {string}") public void queOArquivoDeContratoEsperadoÉO(String contract) throws IOException { cadastroEntregasService.setContract(contract); }

Código-fonte 40 – Cadastro steps chamando setContract()

Fonte: Elaborado pelo autor (2024)

Este método é responsável por definir qual Json Schema será usado para a validação, utilizando o método setContract da instância cadastroEntregasService. O parâmetro contract recebe o nome do contrato esperado, conforme fornecido no cenário de teste no arquivo ExemploContrato.feature. O método setContract() carrega o esquema JSON correspondente a partir do arquivo especificado.

Feito isso o próximo passo é a implementação do código Java no método anotado com **@Então("a resposta da requisição deve estar em conformidade** **com o contrato selecionado").** Esse método será responsável por validar o contrato como esperado.

@Então("a resposta da requisição deve estar em conformidade com o contrato selecionado") public void aRespostaDaRequisiçãoDeveEstarEmConformidadeComOContratoSelecionado() throws IOException { Set<ValidationMessage> validateResponse = cadastroEntregasService.validateResponseAgainstSchema(); Assert.assertTrue("O contrato está inválido. Erros encontrados: " + validateResponse, validateResponse.isEmpty()); } Código-fonte 41 – Cadastro steps chamando validateResponseAgainstSchema()

Fonte: Elaborado pelo autor (2024)

Nesse código, o método é responsável por verificar se a resposta da requisição está em conformidade com o Json Schema selecionado. O processo ocorre da seguinte forma: o método validateResponseAgainstSchema() é chamado na instância cadastroEntregasService. Este método realiza a validação da resposta da API contra o Json Schema que foi carregado e definido anteriormente por meio do método setContract(). O resultado é um Set<ValidationMessage>, que contém quaisquer erros de validação encontrados. Para garantir que a validação do contrato seja bem-sucedida, usamos a asserção Assert.assertTrue(). A condição validateResponse.isEmpty() deve ser true para indicar que não há erros. Se validateResponse.isEmpty() for false, a mensagem de erro incluirá todos os detalhes dos erros encontrados, ajudando na identificação e correção de problemas e garantindo que a resposta da API esteja conforme o contrato definido.

Agora que implementamos as validações e entendemos o que o código faz, podemos executar o teste. Para isso, voltamos ao arquivo ExemploContrato.feature, localizamos o cenário **"Validar contrato do cadastro bem-sucedido de entrega"**, e clicamos no ícone de execução (play). Em seguida, selecionamos a opção "Run" para executar o teste e verificar se tudo está funcionando corretamente.

Figura 37 – Executando teste validação contrato

Fonte: Elaborada pelo autor (2024)

Se o teste for bem-sucedido, você verá uma mensagem no terminal indicando que os testes foram executados com sucesso, confirmando que a validação do contrato **“Cadastro bem-sucedido de entrega”** está conforme esperado.

Figura 38 – Teste validação contrato passou

Fonte: Elaborada pelo autor (2024)

Caso a resposta seja diferente do contrato **“Cadastro bem-sucedido de** **entrega”**, a asserção falhará e o terminal exibirá uma todos erros que o contrato encontrou, indicando que houve uma discrepância e o teste não passou. Isso ajudará a identificar se houve alterações inesperadas na resposta da API.

Figura 39 – Teste validação contrato com falha

Fonte: Elaborada pelo autor (2024)

Com isso, conseguimos simular cenários e focar na validação das respostas em relação aos contratos esperados. Utilizamos Json Schema para definir e verificar a estrutura das respostas, garantindo que a API esteja em conformidade com os contratos estabelecidos. Isso assegura que possíveis integrações sejam garantidas, evitando que os consumidores da API sejam prejudicados por respostas inesperadas.

**IMPORTANTE:** Link da solução implementada até o momento para download no GITHUB: [https://github.com/proflealvjo/testes-automatizados/tree/3.4.5-usando-](https://github.com/proflealvjo/testes-automatizados/tree/3.4.5-usando-) contrato

## 1.4.6 Usando tags nos testes

Agora que entendemos como realizar testes de contrato automatizados utilizando Json Schema, vamos explorar um conceito básico do Gherkin: as tags nos arquivos de feature. As tags, que são precedidas pelo símbolo **@**, são uma ferramenta poderosa para categorizar, organizar e gerenciar os testes de maneira eficiente.

As tags são anotações que você pode adicionar aos cenários de teste para agrupá-los de acordo com diferentes critérios. Elas ajudam a controlar a execução dos testes, facilitam a organização e permitem a filtragem dos testes com base em suas características específicas.

Aqui estão algumas das principais formas de usar tags:

- **@regressivo**: Esta tag é utilizada para marcar testes que garantem que mudanças recentes no código não introduziram novos erros e que as funcionalidades existentes continuam funcionando como esperado. Esses testes são essenciais para manter a integridade da aplicação ao longo do tempo.
- **@smoke:** Utilizada para marcar testes rápidos que verificam as principais funcionalidades da aplicação, assegurando que o sistema está operando de forma básica e aceitável.
- **@funcional:** Designa testes que validam funcionalidades específicas da aplicação, garantindo que essas funcionalidades atendam aos requisitos estabelecidos.
- **@desempenho:** Usada para testes que avaliam o desempenho da aplicação, como tempos de resposta e eficiência sob carga, assegurando que a aplicação atende às expectativas de desempenho.
- **@padrão:** Marca testes que devem ser executados regularmente, geralmente como parte de um processo de integração contínua, para garantir a estabilidade das funcionalidades essenciais. Você pode aplicar as tags tanto a nível de **funcionalidade**, onde elas são
usadas para executar todos os cenários dentro do arquivo feature que possuem a tag específica. Por exemplo, ao aplicar uma tag como **@regressivo** em uma feature, todos os cenários dessa feature com a mesma tag serão executados, permitindo verificar a integridade geral das funcionalidades relacionadas.

Figura 40 – Tag @regressivo

Fonte: Elaborada pelo autor (2024)

Além disso, as tags podem ser aplicadas a nível de **cenário**, afetando apenas os cenários que estão marcados com a tag específica. Isso é útil para executar ou pular cenários específicos conforme necessário. Por exemplo, você pode marcar um cenário específico com **@padrão** e executá-lo separadamente para validar funcionalidades básicas, sem executar todos os outros testes.

Figura 41 – Tag @padrão

Fonte: Elaborada pelo autor (2024)

As tags permitem uma gestão mais eficiente dos testes, ajudando a manter a qualidade da aplicação e a garantir que todos os aspectos importantes sejam verificados em diferentes situações e configurações. Agora que entendemos o uso das tags, vamos aplicá-las para organizar e gerenciar nossos testes. Vamos adicionar a tag @regressivo em nível de funcionalidade nos arquivos de feature do projeto. Especificamente, aplicaremos a tag @regressivo nos arquivos ExemploContrato.feature, ExemploContexto.feature e CadastroEntregas.feature.

Ao fazer isso, estaremos preparando nosso projeto para executar todos os testes em qualquer funcionalidade onde a tag @regressivo estiver presente. Isso permitirá que rodemos de maneira eficiente todos os cenários que estão marcados como regressivos, garantindo que qualquer funcionalidade abrangida por essas tags seja testada conforme o esperado.

**IMPORTANTE**: Link da solução implementada até o momento para download no GITHUB: [https://github.com/proflealvjo/testes-automatizados/tree/3.4.6-usando-](https://github.com/proflealvjo/testes-automatizados/tree/3.4.6-usando-) anotacoes

## 1.4.7 Configurando a classe TestRunner para execução dos Testes

Agora que entendemos como as tags funcionam, o próximo passo é preparar o **TestRunner** para a execução dos testes. O propósito do **TestRunner** é configurar e gerenciar a execução dos testes de aceitação escritos em Gherkin, garantindo que eles sejam executados corretamente e que os resultados sejam relatados de forma apropriada. O **TestRunner** é responsável por integrar o framework de teste, como o Cucumber, com a nossa suíte de testes automatizados. Ele utiliza as tags definidas nos arquivos de feature para filtrar e executar apenas os cenários desejados. Dessa forma, podemos controlar quais testes devem ser executados em diferentes

contextos, como testes de regressão, testes de funcionalidade ou qualquer outra categoria definida por tags. Vamos criar um pacote na pasta **“src/test/java/”** chamado **runner** e, dentro dele, criar uma classe chamada **TestRunner**. Nessa classe, prepararemos o seguinte código. package runner;

import org.junit.runner.RunWith; import io.cucumber.junit.Cucumber; import io.cucumber.junit.CucumberOptions;

@RunWith(Cucumber.class) @CucumberOptions( features = "src/test/resources/features", glue = "steps", tags = "@regressivo", plugin = {"html:target/cucumber-reports.html"} ) public class TestRunner { } Código-fonte 42 – Criando TestRunner

Fonte: Elaborado pelo autor (2024)

Neste código, estamos configurando o TestRunner para executar os testes definidos nas funcionalidades e cenários que possuem a tag @regressivo. A opção features especifica o local onde os arquivos .feature estão localizados, enquanto glue indica o pacote onde os passos (steps) estão definidos. A opção plugin é utilizada para gerar um relatório em formato HTML, que será salvo no diretório target como cucumber-reports.html. Isso ajuda a obter uma visualização clara dos resultados dos testes. Com essa configuração concluída, podemos executar o TestRunner de maneira simples. No ambiente de desenvolvimento, localize a classe TestRunner e clique no botão de execução (geralmente representado por um ícone de play). Em seguida, selecione a opção "Run 'TestRunner'".

Figura 42 – Classe TestRunner

Fonte: Elaborada pelo autor (2024)

Esse processo iniciará a execução de todos os testes marcados com a tag @regressivo. O terminal exibirá um relatório detalhado dos resultados, mostrando quais testes passaram e quais falharam, juntamente com informações adicionais que ajudam na análise dos resultados.

Figura 43 – Resultado TestRunner

Fonte: Elaborada pelo autor (2024)

Além disso, um relatório de execução será gerado em formato HTML na pasta target chamado cucumber-reports.html. Esse arquivo HTML fornece uma visão geral dos resultados dos testes de forma visual e acessível, permitindo a análise detalhada do desempenho dos testes e facilitando a comunicação dos resultados para a equipe.

Figura 44 – Relatório html

Fonte: Elaborada pelo autor (2024)

Além desse TestRunner, você pode criar quantos Runners personalizados desejar dentro do pacote runner. Isso permite configurar diferentes critérios de execução e relatórios para atender às necessidades específicas do projeto, como diferentes conjuntos de tags ou configurações de ambiente.

**IMPORTANTE:** Link da solução implementada até o momento para download no GITHUB: [https://github.com/proflealvjo/testes-automatizados/tree/3.4.7-usando-](https://github.com/proflealvjo/testes-automatizados/tree/3.4.7-usando-) test-runner

## 1.4.8 Usando Hooks nos testes

Após entendermos como funciona o TestRunner, o próximo passo para tornar nossa automação de testes mais completa e robusta é a utilização de **Hooks**. Hooks são métodos especiais que permitem executar código específico antes e depois dos testes. Eles são úteis para configurar o ambiente de teste, limpar dados, iniciar ou parar serviços, entre outras tarefas essenciais. Para configurar Hooks, criamos um pacote chamado hook dentro de **“src/test/java”** e, em seguida, criamos uma classe chamada Hook. Nessa classe,

você pode definir os Hooks usando as anotações **@Before**, **@After**, **@BeforeAll**, e **@AfterAll**. Por exemplo, suponha que você precise realizar uma configuração global, como inicializar uma base de dados antes da execução de todos os testes e limpá-la após a execução. Embora, neste caso, não tenhamos uma base de dados real para gerenciar, vamos simular essas ações usando mensagens de impressão. package hook;

import io.cucumber.java.After; import io.cucumber.java.AfterAll; import io.cucumber.java.Before; import io.cucumber.java.BeforeAll;

## public class Hook {

@BeforeAll public static void setUpBeforeClass() { // Simulação de configuração global antes da execução de todos os testes System.out.println("Configuração global antes de todos os testes."); inicializarAmbiente(); }

@AfterAll public static void tearDownAfterClass() { // Simulação de limpeza global após a execução de todos os testes System.out.println("Limpeza global após todos os testes."); limparAmbiente(); }

@Before public void setUp() { // Simulação de configuração antes da execução de cada cenário System.out.println("Iniciando um novo cenário de teste..."); prepararDadosParaTeste(); }

@After public void tearDown() { // Simulação de limpeza após a execução de cada cenário

System.out.println("Finalizando o cenário de teste..."); limparDadosDepoisDoTeste(); }

private static void inicializarAmbiente() { // Simulação de inicialização do ambiente System.out.println("Ambiente inicializado."); }

private static void limparAmbiente() { // Simulação de limpeza do ambiente System.out.println("Ambiente limpo."); }

private void prepararDadosParaTeste() { // Simulação de preparação de dados para o teste System.out.println("Dados preparados para o cenário de teste."); }

private void limparDadosDepoisDoTeste() { // Simulação de limpeza de dados após o teste System.out.println("Dados limpos após o cenário de teste."); } }

Código-fonte 43 – Criando hook

Fonte: Elaborado pelo autor (2024)

## Vamos entender as anotações no código.

- **@BeforeAll** é usado para preparar o ambiente global antes da execução de todos os testes. No nosso caso, simulamos isso com uma mensagem de impressão.
- **@AfterAll** é utilizado para limpar o ambiente global após a execução de todos os testes.
- **@Before** é chamado antes de cada cenário para preparar o ambiente específico para o teste.
- **@After** é chamado após cada cenário para limpar ou reverter as mudanças feitas durante o teste.

Como estamos simulando a limpeza e configuração sem uma base de dados real, usamos mensagens de impressão para ilustrar o processo. Esses Hooks garantem que o ambiente de teste esteja corretamente configurado e limpo, ajudando a manter a integridade e a confiabilidade dos testes. Para que o TestRunner reconheça e utilize os Hooks ao rodar os testes, você precisa ajustar a configuração do TestRunner para incluir o pacote onde os Hooks estão localizados. Você deve modificar a configuração do CucumberOptions para adicionar o pacote hook no parâmetro glue.

package runner;

import org.junit.runner.RunWith; import io.cucumber.junit.Cucumber; import io.cucumber.junit.CucumberOptions;

@RunWith(Cucumber.class) @CucumberOptions( features = "src/test/resources/features", glue = {"steps", "hook"}, // Inclua o pacote de hooks aqui tags = "@regressivo", plugin = {"html:target/cucumber-reports.html"} ) public class TestRunner { } Código-fonte 44 – TestRunner com hook

Fonte: Elaborado pelo autor (2024)

Após configurar os Hooks e ajustar o TestRunner para incluir o pacote de hooks, você pode executar o TestRunner novamente. Ao executar o TestRunner, no terminal, você verá as mensagens de impressão (prints) que foram configuradas nos métodos dos Hooks. Essas mensagens irão confirmar que os Hooks estão sendo executados conforme esperado antes e depois de cada cenário, bem como antes e depois da execução de todos os testes.

Figura 45 – Resultado TestRunner com hook

Fonte: Elaborada pelo autor (2024)

Essas mensagens ajudarão a verificar se a configuração e limpeza do ambiente de teste estão ocorrendo corretamente e fornecerão visibilidade adicional sobre o fluxo de execução dos seus testes. Mesmo que, no nosso caso, tenhamos simulado a funcionalidade dos Hooks com mensagens de impressão, é possível entender que seu conceito é extremamente útil. Os hooks permitem que você execute código específico antes e depois de cada cenário, ou antes e depois de todos os testes, o que é fundamental para preparar e limpar o ambiente de teste. Essa capacidade de personalizar e gerenciar o ambiente de teste de forma eficaz é um grande diferencial para tornar a automação de testes mais robusta e confiável.

**IMPORTANTE:** Link da solução implementada até o momento para download no GITHUB: [https://github.com/proflealvjo/testes-automatizados/tree/3.4.8-usando-](https://github.com/proflealvjo/testes-automatizados/tree/3.4.8-usando-) hook

## 1.4.9 Usando o maven para rodar os testes

Agora que configuramos nosso projeto por completo, é hora de considerar como executar os testes fora da IDE. Para isso, não precisamos escrever nenhum

código adicional; basta informar ao Maven que, quando quisermos rodar os testes, devemos direcioná-lo para nossa classe TestRunner. Para fazer isso, vamos ao arquivo pom.xml e incluir a configuração na seção **<build>** e **<plugins>**, logo abaixo da última dependência. Precisamos especificar quais testes devem ser executados. Aqui está um exemplo de como fazer isso: <build> <plugins> <plugin> <groupId>org.apache.maven.plugins</groupId> <artifactId>maven-surefire-plugin</artifactId> <version>3.0.0-M5</version> <configuration> <includes> <include>**/TestRunner.java</include> </includes> </configuration> </plugin> </plugins> </build>

Código-fonte 45 – Build plugins pom.xml

Fonte: Elaborado pelo autor (2024)

Com isso configurado, o próximo passo é abrir um terminal na sua máquina e navegar até a pasta onde seu projeto está localizado. Por exemplo, você pode abrir o terminal e usar o seguinte comando para acessar o diretório:

**cd C:\pasta-projeto\testes-automatizados**

Comando de prompt 7 – Acessando diretório testes automatizados

Fonte: Elaborado pelo autor (2024)

Depois de estar na pasta correta, você pode executar os testes com o seguinte comando:

**mvn clean test** Comando de prompt 8 – Mvn clean test

Fonte: Elaborado pelo autor (2024)

O comando mvn clean test é utilizado para executar os testes em um projeto Maven. O **mvn** é a ferramenta do Maven, que serve para automação de construção e gerenciamento de projetos Java. O objetivo **clean** remove todos os arquivos gerados pela construção anterior, garantindo que você comece uma nova execução de teste em um ambiente limpo. O objetivo **test** instrui o Maven a rodar os testes definidos no projeto. Com a configuração que fizemos anteriormente, o Maven utilizará o maven- surefire-plugin para executar a classe TestRunner.java, onde estão localizados nossos testes automatizados.

Figura 46 – Mvn clean test

Fonte: Elaborada pelo autor (2024)

Com essa configuração, quando você rodar os testes usando o Maven, ele irá focar na classe TestRunner.java para a execução dos testes. Isso facilita a automação e a integração contínua, permitindo que você teste seu código de forma eficaz fora da IDE.

**IMPORTANTE**: Link da solução implementada até o momento para download no GITHUB: [https://github.com/proflealvjo/testes-automatizados/tree/3.4.9-mvn-](https://github.com/proflealvjo/testes-automatizados/tree/3.4.9-mvn-) clean-test

## 1.4.10 Executando os testes em uma pipeline devops

Agora que configuramos nosso projeto para rodar os testes usando o Maven, podemos integrá-los em uma pipeline de CI/CD, simulando um ambiente produtivo. Dentro dessa pipeline, a intenção é executar nossos testes automatizados. Se os testes passarem, o processo seguirá para o deploy. No entanto, se os testes falharem, o pipeline será interrompido, impedindo que o projeto seja implantado em produção com bugs. Essa abordagem garante a qualidade do código e a estabilidade do ambiente de produção, permitindo que apenas versões testadas e aprovadas sejam liberadas. Agora, vamos focar na configuração do CI usando o **GitHub Actions**. Cada ferramenta de CI tem sua própria abordagem, mas a lógica de construção da pipeline permanece a mesma. Por exemplo, no **GitLab**, o processo seria um pouco diferente, assim como no **Jenkins**. No entanto, todas essas ferramentas seguem a mesma lógica de executar testes automatizados antes de permitir um deploy. Seguem os passos. Primeiramente, criaremos uma pasta chamada **.github** na raiz do nosso repositório. Dentro dela, criaremos outra pasta chamada **workflows**. Essa estrutura é onde armazenaremos nossas definições de pipeline.

Figura 47 – Pasta workflow

Fonte: Elaborada pelo autor (2024)

Com essas pastas configuradas, estaremos prontos para adicionar nosso arquivo de configuração da pipeline. Vamos criar um arquivo dentro da pasta workflows chamado **ci.yml**. Esse arquivo será a configuração da nossa pipeline de CI/CD no GitHub Actions.

name: Continuous Integration on: pull_request: # Aciona para pull requests push: # Aciona para pushs branches: -'*' # Isso significa qualquer branch jobs: continuous-integration: runs-on: ubuntu-latest steps: -name: Checkout code uses: actions/checkout@v3 -name: Set up JDK uses: actions/setup-java@v2 with: java-version: '22' distribution: 'adopt' -name: Build and test run: mvn clean test #Esse comando vai rodar os testes deploy: runs-on: ubuntu-latest needs: continuous-integration # Esse job depende do anterior if: success() # Esse job só será executado se o job anterior for bem-sucedido steps: -name: Deploy application run: | echo "Deploying application..." # Adicione aqui seu comando de deploy Código-fonte 46 – Arquivo ci.yml

Fonte: Elaborado pelo autor (2024)

O arquivo começa com **name:** Continuous Integration, que define o nome da pipeline que será exibido no GitHub Actions. A seção **on:** especifica os eventos que acionam a execução da pipeline. Neste caso, a pipeline é acionada tanto para pull requests quanto para pushes em qualquer branch, indicado por branches: - '*'.

A seguir, temos **jobs:**, que define os trabalhos que serão executados na pipeline. O job continuous-integration executa as etapas necessárias para compilar o código e rodar os testes. O comando **runs-on:** ubuntu-latest especifica o ambiente onde o job será executado. A seção **steps** contém as etapas a serem executadas,

começando com Checkout code, que faz o checkout do código do repositório. Em seguida, Set up JDK configura o ambiente Java, especificando a versão 22. O passo Build and test executa o comando mvn clean test, que compila o projeto e executa os testes. O próximo job, **deploy**, é responsável pelo deploy da aplicação. A instrução **needs:** continuous-integration indica que este job depende do job anterior, ou seja, só será executado se o job de integração contínua for bem-sucedido. A condição **if:** **success()** garante que o deploy só ocorra se os testes passarem. As steps para o deploy incluem uma mensagem inicial de deploy.

Com esse arquivo configurado, a pipeline está pronta para ser acionada. Assim que um **pull request** for criado ou um **push** for realizado, os testes serão executados e, se forem bem-sucedidos, o deploy será realizado.

**IMPORTANTE:** Para integrar nossos testes a uma pipeline, é fundamental que nosso projeto de testes automatizados esteja hospedado no GitHub. Essa etapa é essencial, pois permite que utilizemos ferramentas de CI/CD, como o GitHub Actions, para automatizar a execução dos testes sempre que ocorrerem alterações no código.

Agora que entendemos o arquivo e como ele está configurado, podemos observar que toda vez que fizermos um push para o repositório Git, todos os testes serão executados. No entanto, essa configuração é totalmente personalizável. Por exemplo, é possível configurar a pipeline para rodar os testes apenas quando houver um merge na branch principal, como a master ou main. Com isso em mente, vamos observar como a pipeline se comporta ao subir uma alteração no projeto de testes automatizados, por exemplo incluir mais cenários de teste. Quando você faz um **push** de uma alteração no repositório, o GitHub Actions detecta esse evento e inicia a execução da pipeline conforme configurado no arquivo ci.yml. Agora podemos acessar o nosso repositório e ir até a aba "**Actions**". Nessa seção, você encontrará uma lista de todas as pipelines executadas, juntamente com seus respectivos status.

Figura 48 – Github actions sucesso

Fonte: Elaborada pelo autor (2024)

Cada execução da pipeline será exibida com informações sobre se os testes foram bem-sucedidos ou se houve falhas. Você pode clicar em cada execução para obter detalhes sobre os logs, etapas executadas e resultados dos testes. Essa visualização é extremamente útil para monitorar o desempenho do seu código e identificar rapidamente problemas que precisam ser corrigidos.

Figura 49 – Github actions summary sucesso

Fonte: Elaborada pelo autor (2024)

Caso os testes não passem, a pipeline seguirá a mesma lógica, mas não permitirá que avance para a fase de deploy, conforme configuramos no nosso arquivo ci.yml. Quando um teste falha, a execução da pipeline é interrompida, e o job de deploy não será acionado. Isso garante que nenhuma alteração com problemas seja promovida para produção, mantendo a qualidade do código e a estabilidade do sistema.

Figura 50 – Github actions falha

Fonte: Elaborada pelo autor (2024)

Figura 51 – Github actions summary falha

Fonte: Elaborada pelo autor (2024)

Dessa forma, é possível identificar e corrigir os erros antes que qualquer novo código seja implantado, evitando possíveis bugs em produção. Esse mecanismo de verificação ajuda a manter um fluxo de desenvolvimento mais seguro e confiável.

**IMPORTANTE:** Link da solução implementada até o momento para download no GITHUB: [https://github.com/proflealvjo/testes-automatizados/tree/3.4.10-ci-test](https://github.com/proflealvjo/testes-automatizados/tree/3.4.10-ci-test)

## CONCLUSÃO

Exploramos a automação de testes e sua importância no desenvolvimento de software, utilizando o método BDD (Behavior-Driven Development) e ferramentas como o Cucumber. Começamos entendendo o conceito de BDD, que surgiu para criar uma ponte entre a linguagem técnica dos desenvolvedores e o entendimento não técnico dos stakeholders. Isso nos permitiu escrever cenários de teste claros e compreensíveis em Gherkin, servindo como base sólida para a automação. Configuramos o ambiente de testes, desde a instalação da IDE IntelliJ até a integração das dependências necessárias. Esse preparo foi essencial para garantir que nosso ambiente estivesse pronto para a execução eficiente dos testes. Avançamos para a validação das APIs, abordando tanto os status de resposta quanto o conteúdo das respostas. Utilizamos o JSON Schema para assegurar que as respostas das APIs estivessem em conformidade com o que foi definido previamente, garantindo que a API se comportasse como esperado. Exploramos o uso das tags no Gherkin, que permitiram gerenciar a execução dos testes de maneira eficiente. As tags possibilitaram a execução de conjuntos específicos de testes, o que foi especialmente útil para rodar testes de regressão ou focar em diferentes fases do desenvolvimento. Configuramos o TestRunner para gerenciar a execução dos testes e discutimos a importância dos Hooks. Embora tenhamos simulado a limpeza de dados com prints para ilustrar o conceito, os Hooks se mostraram extremamente úteis para realizar tarefas automatizadas antes e depois dos testes, como a configuração de ambientes e a limpeza de dados. Além disso, conseguimos configurar o Maven para rodar os testes fora da IDE, o que nos permitiu integrá-los em uma pipeline CI/CD. Essa integração garante que nossos testes sejam executados automaticamente em um ambiente controlado, aumentando a eficiência e a confiabilidade do nosso processo de desenvolvimento. Com essa abordagem, asseguramos que cada alteração no código seja testada de forma rigorosa antes de ser promovida à produção, contribuindo para a qualidade geral do software.

Os testes automatizados se revelam como um pilar essencial no desenvolvimento de software moderno. Eles ajudam a detectar e corrigir problemas rapidamente, evitam a introdução de novos bugs e garantem que as alterações no código não quebrem funcionalidades existentes. Automatizando os testes, economizamos tempo e esforço, além de assegurar uma maior qualidade e estabilidade no software final. Com tudo que aprendemos, implementamos uma suíte de testes automatizados que não só valida a funcionalidade das APIs, mas também contribui para um processo de desenvolvimento mais eficiente e confiável.

## REFERÊNCIAS

CUCUMBER**. Cucumber Documentation.** Disponível em: <[https://cucumber.io/docs/cucumber/](https://cucumber.io/docs/cucumber/)>. Acesso em: 27 nov. 2025. COODESH. **O que é Cucumber?** Disponível em: <[https://coodesh.com/blog/dicionario/o-que-e-cucumber/](https://coodesh.com/blog/dicionario/o-que-e-cucumber/)>. Acesso em: 27 nov. 2025. REIS, Carlos Henrique. **Teste integrados com Cucumber e Java JUnit. Medium,**

2021. Disponível em: <[https://carloshenriquereis-17318.medium.com/teste-](https://carloshenriquereis-17318.medium.com/teste-) integrados-com-cucumber-e-java-junit-f2e51e750923>. Acesso em: 27 nov. 2025. SOFTDESIGN. **RestAssured: o que é e como usar**. Disponível em: <[https://softdesign.com.br/blog/restassured-o-que-e-e-como-usar/#h-como-testar-](https://softdesign.com.br/blog/restassured-o-que-e-e-como-usar/#h-como-testar-) api-com-java-confira-o-tutorial-para-sair-do-zero-e-fazer-seu-primeiro-teste>. Acesso em: 27 nov. 2025.