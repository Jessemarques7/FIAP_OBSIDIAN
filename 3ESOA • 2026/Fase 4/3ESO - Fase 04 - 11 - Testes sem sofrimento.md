### Testes sem sofrimento

# TESTES SEM SOFRIMENTO

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Especificação de um Caso de Teste........................................................ 6

Figura 2 – Exemplo de especificação de Caso de Teste Unitário de um Método de

Classe de um projeto de sistema Orientado a Objetos, a ser executado em modo
TRACE/DEBUG (navegando pelo código-fonte)....................................................... 7

Figura 3 – Exemplo de especificação de Caso de Teste de Sistema (avalia o

funcionamento de todas as Classes e Métodos de um Sistema construído sob o paradigma da Orientação a Objetos), para um programa ON-LINE, com execução
em modo USUÁRIO.................................................................................................. 8

Figura 4 – Exemplo de especificação de Caso de Teste de Sistema (avalia o

funcionamento de todas as Classes e Métodos de um Sistema construído sob o paradigma da Orientação a Objetos) para um programa BATCH com execução em
modo USUÁRIO........................................................................................................ 9

Figura 5 – Exemplo de especificação de Caso de Teste Não Funcional de Sistema

(avalia o funcionamento de todas as Classes e Métodos de um Sistema construído sob o paradigma da Orientação a Objetos) para um programa ON-LINE com
execução em modo USUÁRIO.................................................................................. 10

Figura 6 – Exemplo de teste sem massa controlada no critério de teste.................. 12

Figura 7 – Exemplo de teste com massa controlada no critério de teste.................. 13

Figura 8 – Exemplo de roteiro de teste..................................................................... 15

Figura 9 – Exemplo de plano de teste....................................................................... 16

Figura 10 – Exemplo de Grafo de Caminhos de um software.................................. 19

Figura 11 – Exemplo de Grafo de Caminhos de um software.................................. 20

Figura 12 – Exemplo de sugestão de Casos de Teste............................................. 21

Figura 13 – Estudo estrutural de Loop de aplicação................................................. 22

Figura 14 – Critério de definição de massa de dados para Teste de Enlace............ 23

Figura 15 – Critério de definição de massa de dados para Teste de Limites........... 25

Figura 16 – Definição das massas de dados controladas de entrada para realizar os

testes de limite .......................................................................................................... 25

Figura 17 – Definição das massas de dados controladas de entrada para realizar os

testes de Equivalência.............................................................................................. 27

Figura 18 - Diagrama e Descrição de Casos de Uso para elaborar testes............... 29

Figura 19 – Diagrama e Descrição de Casos de Uso para elaborar testes.............. 30

Figura 20 – Cenários de Uso para elaborar testes................................................... 31

Figura 21 – Caso de Teste elaborado com base em Caso de Uso.......................... 32

### SUMÁRIO

1 TESTES SEM SOFRIMENTO................................................................................ 4

1.1 Visão da aplicação de estratégia de teste........................................................... 4
1.2 Casos de Testes ................................................................................................. 4
1.2.1 Testes com Critérios Livres.............................................................................. 11
1.2.2 Testes com Critérios Dirigidos ......................................................................... 12
1.3 Organização para Executar Testes..................................................................... 13
1.4 Roteiros de Testes.............................................................................................. 14
1.4.1 Planos de Testes.............................................................................................. 15
1.5 Criação de Casos de Testes funcionais.............................................................. 16
1.6 Modelos para planejamento e especificação de testes unitários com base no
algoritmo do software................................................................................................ 17

1.6.1 Complexidade Ciclomática............................................................................... 18
1.6.2 Teste de Enlace............................................................................................... 21
1.6.3 Teste de Limites............................................................................................... 24
1.6.4 Partição/Condição e Equivalência.................................................................... 26 2 MODELOS PARA PLANEJAMENTO E ESPECIFICAÇÃO DE TESTES DE INTEGRAÇÃO COM BASE NA ESPECIFICAÇÃO DE ARQUITETURA E
ALGORITMOS .......................................................................................................... 28

2.1 Modelos para planejamento e especificação de testes finais de sistema........... 28
2.1.1 Teste com base em Casos de Uso.................................................................. 29
2.2 Teste Exploratório............................................................................................... 32
2.3 Criação de Casos de Testes não funcionais....................................................... 33
2.4 Conclusão sobre teste de software..................................................................... 34
REFERÊNCIAS......................................................................................................... 35

### 1 TESTES SEM SOFRIMENTO

### 1.1 Visão da aplicação de estratégia de teste

Embora todas as pessoas saibam que realizar testes em produtos é fundamental para garantir a qualidade, sejam esses produtos de qualquer natureza, muitas empresas não dedicam tempo e recursos suficientes para a realização dessa atividade. Entre os desenvolvedores de software e em diversas empresas produtoras de software, existe o estigma de que testar software é uma atividade cara e que não agrega valor direto ao produto – o bom mesmo é entregar rápido o produto ao cliente, para implicar sua satisfação. A grande questão que parece ainda obscura na mente dos desenvolvedores de software é que o cliente não ficará satisfeito por ter que acionar a assistência ao produto logo após comprá-lo. O custo do desgaste de imagem e de perda de futuras oportunidades de negócio, que se fecharão, é sempre muito maior do que qualquer investimento para evitar que problemas cheguem ao cliente. Apesar desse raciocínio, os produtores de software nunca irão acreditar que investir dinheiro em testes seja tão relevante quanto investir o mesmo dinheiro na pesquisa e no desenvolvimento de um produto impactante. Em função desse cenário de realidade, faz-se necessário ser objetivo e econômico na hora de testar software. É com o objetivo de garantir essa produtividade que serão apresentados, neste capítulo, modelos para planejar, realizar e apontar resultados de testes de forma eficiente, cobrindo o software com um conjunto de testes mínimos que permitam avaliar a sua qualidade.

### 1.2 Casos de Testes

Os testes devem ser realizados, aplicando-se um conjunto de simulações de uso e operação sobre o software, conjunto esse chamado de Casos de Testes.

Cada Caso de Teste simula uma situação de uso do sistema sob determinada condição operacional de carga de dados, uso e consumo de recursos computacionais, comunicação integrada de componentes desenvolvidos etc. Não deve ser deixada à vontade do desenvolvedor e também do usuário e cliente a escolha de como testar e o que testar – os testes precisam ser planejados de antemão para cobrirem aquilo que é mais importante, sem incorrer em excesso de trabalho avaliativo, nem ocasionar prolongamento desnecessário de tempo para concluir se o software tem boa ou má qualidade. Os Casos de Testes vêm, então, definir o que testar e como testar, criando uma lista de situações de simulação de uso e operação na execução de programas de computador que permita investigar a presença de falhas. Esses Casos de Teste podem ser elaborados nas técnicas de:

- **Caixa Preta** – Descrevendo o que deve ser alimentado como dado de entrada do programa de computador e detalhando o que se espera como saída, sem entrar no mérito de como o programa foi desenvolvido.
- **Caixa Branca** – Descrevendo o que deve ser alimentado como dado de entrada do programa de computador e detalhando o que se espera como saída, sendo essas entradas e saídas definidas em função da lógica interna no programa, a qual foi estudada pelo analista responsável por definir os testes. Os Casos de Testes podem ser elaborados para atender aos diversos níveis
de testes que foram estudados:

- **Casos de Testes Unitários** – Para avaliar o funcionamento de um programa de computador de forma isolada.
- **Casos de Testes de Integração** – Garantem que a comunicação entre o programa testado e os demais programas que se utilizam dele seja avaliada em conjunto.
- **Casos de Testes de Sistema** – Permitem simular operações completas de negócio, baseadas em domínios de assuntos a tratar (recebimento de mercadorias, vendas, estoques, folha de pagamento etc.).

- **Casos de Testes de Aceitação** – Assim como nos testes de sistema, envolvem a simulação de operações do domínio de negócio, adicionando- se a possibilidade de realização de testes livres de exploração pelo usuário (teste exploratório sem controle prévio de entrada de dados). Os Casos de Testes terão por objetivo realizar:
- **Teste POSITIVO**, que avalia se o software funciona, caso sejam seguidos os passos corretos de utilização.
- **Teste NEGATIVO**, que avalia o quanto o software tolera e trata as tentativas de uso indevido que deveriam ocasionar falhas. Recomenda-se que um Caso de Teste contenha as seguintes informações, em
caso de teste unitário de um programa:

Figura 1 – Especificação de um Caso de Teste

Fonte: Elaborado pelo autor (2017)

Resumidamente, o Caso de Teste deve ter informações sobre:

- O que está testando (objeto).
- Qual a preparação a ser feita para que o teste possa ser aplicado (alimentação
prévia de tabelas de bancos de dados).

As figuras a seguir exemplificam o preenchimento de Casos de Teste para atender aos diversos níveis e tipos de testes, todos eles elaborados a partir de análise de Caixa Preta (dados de entrada e saída esperada):

Figura 2 – Exemplo de especificação de Caso de Teste Unitário de um Método de Classe de um

projeto de sistema Orientado a Objetos, a ser executado em modo TRACE/DEBUG (navegando pelo código-fonte)

Fonte: Elaborado pelo autor (2017)

Figura 3 – Exemplo de especificação de Caso de Teste de Sistema (avalia o funcionamento de todas

as Classes e Métodos de um Sistema construído sob o paradigma da Orientação a Objetos), para um programa ON-LINE, com execução em modo USUÁRIO

Fonte: Elaborado pelo autor (2017)

Figura 4 – Exemplo de especificação de Caso de Teste de Sistema (avalia o funcionamento de todas

as Classes e Métodos de um Sistema construído sob o paradigma da Orientação a Objetos) para um programa BATCH com execução em modo USUÁRIO

Fonte: Elaborado pelo autor (2017)

Figura 5 – Exemplo de especificação de Caso de Teste Não Funcional de Sistema (avalia o

funcionamento de todas as Classes e Métodos de um Sistema construído sob o paradigma da Orientação a Objetos) para um programa ON-LINE com execução em modo USUÁRIO

Fonte: Elaborado pelo autor (2017)

**Concluindo:** cada situação de avaliação necessária deve ser alvo da descrição de um Caso de Teste, o qual poderá ser lido e aplicado por um membro da equipe de programação, projetista, arquiteto ou usuário final, dependendo do nível de teste envolvido. Os Casos de Testes devem ser desenvolvidos com base no conhecimento que se tem de como os programas de computador devem operar, portanto, para desenvolver alguns testes, será necessário realizar avaliações Caixa Branca para conhecer o software e sua arquitetura e, depois, elaborar Casos de Testes que poderão ser executados em modo Caixa Preta (sem necessidade de depurar código

durante a execução de testes) ou Caixa Branca (com depuração do código durante os testes). Outros Casos de Testes serão elaborados com técnica de Caixa Preta, tomando como base aquilo que se pretende alimentar para o sistema (dados de entrada) e receber do sistema (dados de saída), não interessando a lógica e a construção interna da aplicação, podendo esses testes também ser executados com ou sem depuração.

### 1.2.1 Testes com Critérios Livres

Os Casos de Testes livres são aqueles em que não são previstos de antemão os dados a serem alimentados no software e as saídas previstas (resultados) em função do processamento pelo programa de computador daqueles dados informados na entrada. Os testes livres são fáceis de especificar; mas difíceis de limitar em termos de quantidade para garantir a máxima identificação de falhas.

Nos testes livres, o testador (pessoa responsável pelos testes) executa o programa de computador, alimentando, à sua vontade, os dados de entrada e essa mesma pessoa avalia o resultado (saída do processamento) por julgamento. Exemplificando: quando dizemos que o testador deverá alimentar um nome e um CPF de um cliente para cadastro, usando uma tela do sistema, dependendo do CPF, caso o cliente conste na lista de inadimplência financeira de um órgão de avaliação de crédito, seu cadastro será gravado com o status de mau pagador, deixamos a critério do testador a escolha do CPF e Nome, portanto, também ao seu critério e observação, o resultado esperado. Um Caso de Teste escrito dessa forma não consegue conduzir o testador por um caminho desejado e exige dele que aplique seu raciocínio para completar o Caso de Teste com dados de simulação. No Quadro “Exemplo de teste sem massa controlada no critério de teste” vemos um exemplo da especificação de um teste livre, sem massa controlada, no critério de teste.

Figura 6 – Exemplo de teste sem massa controlada no critério de teste

Fonte: Elaborado pelo autor (2017)

### 1.2.2 Testes com Critérios Dirigidos

Nos Testes com Critérios Dirigidos, o analista responsável por produzir o Caso de Teste escolhe os dados de entrada e define a situação de ambiente e arquivos de dados em que o sistema deve se encontrar, de forma a garantir que, se seguidos os passos do teste, um resultado específico seja obtido. Os passos para realizar o teste são descritos nos mínimos detalhes, como exemplificado na figura “Exemplo de teste com massa controlada no critério de teste” a seguir.

Figura 7 – Exemplo de teste com massa controlada no critério de teste

Fonte: Elaborado pelo autor (2017)

### 1.3 Organização para Executar Testes

A atividade de testes é realizada, em partes, pelos próprios desenvolvedores e, em partes, por outras pessoas conhecidas como testadores. Esses testadores podem ser arquitetos de solução, analistas de sistemas, usuários e programadores que não sejam donos do produto em teste, para manter a isenção na avaliação. Existem situações em que empresas contratam e capacitam um grupo especial de profissionais para planejar, aplicar e controlar testes. A sofisticação na composição da equipe pode chegar a criar perfis como:

- Engenheiro de testes, que propõe as ferramentas, técnicas e passos para produzir e aplicar testes.

- Arquitetos de testes, que preparam ambientes, modularizam e roteirizam testes, aproveitando características de integração de componentes do produto de software.
- Analistas de testes, que definem os casos de testes.
- Testadores, que aplicam os casos de testes e apontam resultados alcançados.
- Gerentes de testes, que criam planos com recursos e cronograma de aplicação de roteiros e casos de testes, distribuem tarefas de testes, acompanham o ritmo dos trabalhos e os resultados alcançados, bem como reportam esses resultados aos patrocinadores e interessados. Os testes precisam ser organizados de forma que sejam distribuídos na equipe
responsável pela realização. Surgem, então, os roteiros e os planos de testes, que se somam aos Casos de Testes para completar o ciclo de planejamento daquilo que será avaliado e para permitir que sejam apontadas as evoluções da aplicação dos testes. Em projetos ágeis de software, em que a segregação de funções é mínima, o próprio time de projeto deve se organizar para garantir a avaliação do desenvolvimento em pares, fazendo com que aquele que testa não seja contaminado pelos interesses daquele que construiu a aplicação, evitando esconder falhas para garantir premiações e promoção de imagem do programador e projetistas do software.

### 1.4 Roteiros de Testes

Cada Roteiro corresponde a um conjunto (bloco / agrupamento) de Casos de Testes a serem aplicados em uma sequência determinada por um responsável específico.

Figura 8 – Exemplo de roteiro de teste

Fonte: Elaborado pelo autor (2017)

Criando um Roteiro, aproveitamos as saídas de um Caso de Teste com entrada de um Teste seguinte, ganhando eficiência!

Para ficar mais clara essa eficiência, imagine que precisemos testar a inclusão, alteração e exclusão de Clientes em um cadastro do sistema. Criamos, então, os Casos de Testes T1-Exclusão; T2-Inclusão; T3-Alteração de cliente. Se aplicarmos os testes aleatoriamente, podemos ter problemas de produtividade. Por exemplo, imagine que o testador queira executar primeiro o teste de exclusão – nesse caso, ele precisará pedir a um administrador de banco de dados para inserir dados do cliente no banco, forçosamente, via SQL, para que ele possa excluir depois. Se o testador tivesse roteirizado os testes para primeiro testar a inclusão e depois testar a exclusão, esse procedimento de carga manual de dados no banco para posterior exclusão não seria necessário. No nosso exemplo, o ideal seria roteirizar a execução dos testes, iniciando pelo T2, executando depois o T3 e, por fim, o T1.

### 1.4.1 Planos de Testes

Planos de testes dão uma visão geral de todos os roteiros de testes que serão aplicados pelos diversos testadores ao longo do tempo, criando um cronograma

gerenciável, ao qual é associado um orçamento de testes (previsão e gastos com os testes, incluindo as horas de trabalho de elaboração e aplicação, mais os gastos com compra ou locação de infraestrutura e software de apoio aos trabalhos). Os roteiros que foram explicados anteriormente serão objeto do plano completo de testes, que os coloca numa perspectiva de datas previstas de execução e responsáveis pela atividade.

Figura 9 – Exemplo de plano de teste

Fonte: Elaborado pelo autor (2017)

O plano de teste sintetiza a visão gerencial sobre as atividades avaliativas de software e permite criar uma perspectiva quanto à sua liberação para uso.

### 1.5 Criação de Casos de Testes funcionais

Serão explorados, a seguir, métodos que orientam a definição dos testes a serem planejados, executados e controlados quanto à aplicação. Esses modelos tornam produtiva e objetiva a atividade de testar.

### 1.6 Modelos para planejamento e especificação de testes unitários com base no algoritmo do software

Planejar testes não deve ser uma atividade ao sabor do julgamento de uma ou mais pessoas. Quais testes fazer e quantos realizar para aprovar um software não podem ser decisões tomadas de forma empírica.

A falta de padrões na hora de definir os testes a serem feitos sobre um produto é a principal causa de excesso de tempo e gasto de recursos na atividade de testar, o que a torna estigmatizada. Serão apresentados, a seguir, os principais modelos que orientam quais os testes mínimos a fazer, de forma que se avalie a maior parte dos riscos de falha com os mínimos esforços. Alguns desses modelos baseiam-se na análise estrutural da aplicação e utilizam o conhecimento sobre a lógica interna, sentenças de decisão, variáveis operadas e outras informações internas de algoritmo ou código-fonte em uma linguagem de programação, para definir como testar, quais dados informar como entrada e quais dados esperar após a execução de aplicações de software, usando, portanto, a técnica de Caixa Branca na elaboração do Caso de Teste. Outros modelos simplesmente partem da avaliação daquilo que se espera fornecer como entrada e receber como saída de processamentos, utilizando, portanto, a técnica de Caixa Preta para a sua construção. Com exceção dos Testes Exploratórios, aqueles nos quais o usuário da aplicação brinca com o software, inventando entradas ou realizando simulações das suas atividades diárias à sua vontade e julgamento; os demais testes, de caráter mais técnico, devem ser guiados por procedimentos e previsão de dados de entrada e saída. Testes Exploratórios são fundamentalmente aplicados com usuários finais (embora possam ser feitos também por membros técnicos das equipes de desenvolvimento de software), enquanto os testes guiados com critério definido são aplicáveis nas avaliações feitas com a equipe de TI.

### 1.6.1 Complexidade Ciclomática

O conceito de Complexidade Ciclomática trabalha com a ideia de que a dificuldade de uma programação e testes associados está relacionada às decisões lógicas previstas no código da aplicação. Quanto mais sentenças “Se” (*IF*), “Enquanto...Faça” (*Do while*) ou outras que impliquem possibilidades de desvios no encaminhamento da execução do código, mais complexo fica o programa de aplicação. O modelo de avaliação de Complexidade Ciclomática, desenvolvido por Thomas McCabe, é baseado na identificação do número de pontos de decisão que o software possui em sua lógica para definir o número de testes a serem aplicados, os quais percorrerão trechos independentes do código-fonte. A proposta é que, por meio das avaliações de complexidade de ciclo de código, seja garantido, com os testes, que cada trecho da aplicação tenha sido percorrido uma vez (método de caminho mínimo ou básico). A Complexidade Ciclomática, conhecida como Teste de Caminho Básico, é uma métrica de avaliação estrutural que emprega técnica de Caixa Branca para a sua elaboração. Ela consiste em calcular o número de pontos de decisão de uma aplicação, baseando-se em um grafo de caminhos com nós, que apontam os tais pontos de decisão. É um modelo aplicável nos testes unitários e avalia os pontos em que o software pode desviar seu caminho, passando por trechos de programa diferentes, dependendo das condições das variáveis no momento. Como todo teste de software, é recomendado que não sejam criados Casos de Testes com base no código pronto em uma linguagem de programação, pois, se você constrói um teste com base naquilo que está escrito no código, a tendência é que tudo funcione. Em geral, quando elaboramos testes unitários e de integração de componentes, observamos algoritmos e especificações de engenharia que nos apontam o que o software deveria fazer para que, uma vez aplicados os testes, seja conformado se o código faz o que deveria fazer. Para detalhar o mecanismo de elaboração de testes com base na regra de caminho básico, primeiro avaliamos o grafo de caminhos do algoritmo/programa de computador.

## R1 R2/R3

## R3 R2

Figura 10 – Exemplo de Grafo de Caminhos de um software

Fonte: Elaborado pelo autor (2024)

Na Figura “Exemplo de Grafo de Caminhos de um software”, cada nó (bolinha) simboliza uma linha de ação do programa ou algoritmo; os nós que bifurcam (bolinha em amarelo) representam pontos de decisão (sentença IF, CASE etc.); cada fluxo (linha com indicação de sentido) representa um trecho do código a ser percorrido.

A complexidade de uma aplicação (Complexidade Ciclomática) é calculada pela soma dos nós de decisão + 1 e indica o número de Casos de Teste que deverão ser produzidos para garantir que cada trecho do código de programa seja executado ao menos uma vez. Quanto maior a Complexidade Ciclomática, mais difícil é concluir os testes da aplicação. No exemplo de grafo que foi apresentado na Figura “Exemplo de Grafo de Caminhos de um software” temos dois nós de decisão, portanto, precisamos de três testes para percorrer ao menos uma vez cada trecho do código (percorrer uma vez o R1, uma vez o R2 e uma vez o R3). A figura “Exemplo de Grafo de Caminhos de um software” demonstra o cálculo da Complexidade Ciclomática com base em um algoritmo:

Início

SE x = False ENTÃO y = y + 1 SENÃO y = y - 1 SE w + z >= 72 ENTÃO y = y + 2 SENÃO y = y - 2 FIM-SE FIM-SE

Complexidade Ciclomática = 2 + 1 = 3 testes a serem produzidos Fim

Figura 11 – Exemplo de Grafo de Caminhos de um software

Fonte: Elaborado pelo autor (2024)

Os Casos de Testes que produziríamos deveriam ser conforme indicado na

Figura “Exemplo de sugestão de Casos de Teste”.

Nossos casos de teste mínimos para garantir que todos os trechos do código foram executados ao menos uma vez, poderiam ser:

ENTRADA: X = False, ENTRADA: X = True, ENTRADA: X = True,

|Y = 1;a|W = 50, Z = 50, Y = 1;|W = 2, Z = 1, Y = 1;|
|---|---|---|
|SAÍDA: X = False,|SAÍDA: X = True,|SAÍDA: X = True,|
|Y = 2|Y = 2, W = 50, Z = 50|W = 2, Z = 1, Y = -2|

Y = 1;a W = 50, Z = 50, Y = 1; W = 2, Z = 1, Y = 1;

Figura 12 – Exemplo de sugestão de Casos de Teste

Fonte: Elaborado pelo autor (2024)

Perceba que você deve definir os valores de entrada das variáveis, criando uma obrigação de que determinado caminho do programa seja executado ao menos uma vez. Os valores de saída também devem ser previstos mediante as entradas informadas, para poderem ser conferidos, confirmando que a lógica do programa (trecho da aplicação) tenha funcionado adequadamente.

Os dados de Entrada e Saída previstos, preparação e passos de execução devem ser colocados em uma Especificação de Caso de Teste (a exemplo do que foi apresentado anteriormente), que será aplicada quando o programa estiver pronto (código-fonte em uma linguagem de programação, que tenha sido finalizado e esteja pronto para validação). Resumidamente, com o modelo de McCabe, podemos:

- Avaliar o nível de complexidade de um programa construído ou algoritmo definido com base na sua análise estrutural.
- Criar Casos de Testes que permitam passar ao menos uma vez em cada trecho de código. Os Casos de Testes elaborados pelo modelo de McCabe são construídos com
base em análise de Caixa Branca e, em geral, aplicados com o auxílio de um software de depuração que permita visualizar os trechos de código executados.

O critério de McCabe garante os testes mínimos sobre a aplicação de software, validando ao menos uma vez cada operação lógica, porém, existem situações nas quais outros testes são recomendados para dar mais segurança às avaliações de qualidade. Exemplos de outros critérios populares de definição de testes são apresentados a seguir.

### 1.6.2 Teste de Enlace

O modelo de avaliação de Enlace é aplicado em testes unitários funcionais e foca a execução dos Loops (instruções de repetição) de um programa de aplicação.

Quando temos um Loop dentro de um programa, não queremos passar apenas uma vez no trecho de código envolvido; mas, sim, reexecutar esse trecho ao menos mais uma vez para garantir que o Loop funcione adequadamente. Quando testamos um Loop, precisamos confirmar o funcionamento das possibilidades:

- De não entrar no Loop.
- De entrar no Loop e sair na primeira vez (sem reexecutar o trecho dentro da instrução de Loop).
- De entrar no Loop e rodar ao menos uma vez o enlace (reexecutar o trecho dentro da instrução de Loop). Cada ponto de decisão que controla o funcionamento do Loop terá de ser
avaliado, ao menos, sob essas três circunstâncias. Para desenvolver os Casos de Testes, deve-se pensar nos dados de entrada que permitirão avaliar, na sequência, do Loop mais interno até o Loop mais externo. Na Figura vemos um exemplo de um estudo estrutural de um Loop:

1º) Criam-se testes para o Loop mais Interno 2º) Criam-se teste para o Loop externo imediatamente superior 3º) Procede-se com o passo 2 até o último nível de loop (mais externo)

Figura 13 – Estudo estrutural de Loop de aplicação

Fonte: Elaborado pelo autor (2024)

Os valores das variáveis devem ser controlados na massa de entrada, de forma que se garanta a execução dos cenários de Loop.

Os Loops podem ser testados individualmente, controlando-se manualmente as variáveis de influência. Atentar que se a condição vem antes da sentença a ser executada, temos 3 testes mínimos, caso contrário, teremos 2 testes.

REPETIR x = x + 1 REPETIR y = y + 1 z = z + 100 1º) Caso de teste da condição/loop 1

* Testar pelo menos 2 casos (faz sem sair e faz e sai)
ATÉ y > 20 2º) Caso de teste da condição/loop 2 ENQUANTO w < 50

* Testar pelo menos 3 casos (nem entra, faz e sai
w = w + 1 ou faz e não sai) FIM-ENQUANTO 3º) Caso de teste da condição/loop 3 ATÉ x >= 100 * Testar pelo menos 2 casos (faz sem sair e faz e sai)

Figura 14 – Critério de definição de massa de dados para Teste de Enlace

Fonte: Elaborado pelo autor (2017)

Para o exemplo ilustrado na figura “Critério de definição de massa de dados para Teste de Enlace” teríamos que criar Casos de Testes como estes:

1º) Para testar o Loop mais interno:

a. Fornecer as entradas: X=99; Y=20; Z=1; W=49 =>. Isso garante que W=W+1 será executado e depois vai sair com W=50.
b. Fornecer as entradas: X=99; Y=20; Z=1; W=48 =>. Isso garante que W=W+1 será executado duas vezes e depois vai sair com W=50.
c. Fornecer as entradas: X=99; Y=20; Z=1; W=50 =>. Isso garante que W=W+1 não será executado e a saída será W=50. 2º) Para testar os demais Loops, procede-se da mesma forma, controlando as
variáveis para garantir as validações das múltiplas execuções de trechos de código. Em geral, os testes de enlace são planejados em modo Caixa Branca e executados também em Caixa Branca com *trace*, em que o testador visualiza a

execução de cada linha de código por meio de um programa de depuração (*debugger*). Mais uma vez, os Casos de Testes são elaborados observando o Algoritmo de especificação do programa e aplicados assim que o código-fonte fica pronto.

### 1.6.3 Teste de Limites

Também conhecido como modelo de Myers, o Teste de Limites trabalha sobre um nó de decisão da aplicação, validando os valores-limite que fazem com que o trecho de código que vem a seguir da decisão seja executado ou não. Os Casos de Testes elaborados sob o modelo de Limites podem fazer com que um caminho lógico do Grafo de McCabe ou do Ciclo de Enlace seja executado mais de uma vez. Por essa razão, concluímos que o Teste de Limites incrementa os Casos de Testes mínimos de McCabe, criando um novo conjunto de testes que ajudam a cercar defeitos no software.

Os testes vão focar somente a entrada de dados próximos ao limite, sendo os demais testes irrelevantes, conforme demonstrado na figura “Critério de definição de massa de dados para Teste de Limites”.

**LIMITE 2** Data de emissão Intervalo válido de uma NF a ser incluída no sistema

**LIMITE 1** Data corrente Data corrente

- 30 dias
Figura 15 – Critério de definição de massa de dados para Teste de Limites

Fonte: Elaborado pelo autor (2024)

A Figura “Definição das massas de dados controladas de entrada para realizar os testes de limite” demonstra a definição das massas de dados de critérios controlados para garantir a avaliação de cada limite de valor implicado nas condições de decisão.

Figura 16 – Definição das massas de dados controladas de entrada para realizar os testes de limite

Fonte: Elaborado pelo autor (2017)

O critério de Limites é unitário, funcional e construído e executado com a técnica de Caixa Branca.

### 1.6.4 Partição/Condição e Equivalência

O modelo de testes de Partição ou Condição e Equivalência tem foco na avaliação funcional e unitária de aplicações, baseando-se na técnica de Caixa Branca. Esse modelo avalia grupos de valores que implicam nas mesmas decisões e, assim como o estudo de Limites, ajuda a definir quais os valores a serem informados para provocar os desvios no programa de aplicação. A diferença para a abordagem de Limites é que, na regra de Partição de Equivalência, podemos trabalhar com valores não numéricos! Os critérios de teste definidos pelo modelo de Condição e Equivalência podem fazer com que um caminho lógico do Grafo de McCabe ou do Ciclo de Enlace seja executado mais de uma vez, ampliando as possibilidades que o Teste de Limites atende. Por essa razão, concluímos que esse modelo-teste incrementa os testes desenvolvidos pelos outros modelos vistos anteriormente. Para definir as massas de dados dos critérios de entrada, as quais direcionarão a execução do programa, devem ser observados os conjuntos de dados que implicam a execução e não execução de cada trecho de código:

- Devem ser observados quais os conjuntos de dados que levam ao mesmo encaminhamento.
- Devemos testar pelo menos um elemento de cada conjunto distinto, sendo ideal testar todos os elementos do conjunto válido. Exemplo: se a especificação do software trata a validade código de Estado da
Federação Brasileira, considerando como válidos BA, SP, SC e RS, identificamos:

- Conjunto válido: qualquer valor entre BA, SP, SC e RS.
- Conjunto inválido: qualquer um que não seja BA, SP, SC ou RS.

Devem ser construídos Casos de Teste que amostram valores do conjunto válido e do inválido para checar os efeitos no encaminhamento da execução do programa-fonte da aplicação de software. A figura “Definição das massas de dados controladas de entrada para realizar os testes de Equivalência” ilustra a elaboração de Casos de Testes com base no modelo de Condição e Equivalência:

SE Serie_Nota_Fiscal = “U” OU “U1” Partição inválida ISS := “Isento” SENÃO ISS := “ Tributado” FIM-SE

Testar todos valores do conjunto válido e apenas um do conjunto inválido: Exemplo: Teste 1 => Serie_Nota_Fiscal = “U” Teste 2 => Serie_Nota_Fiscal = “W12” Com isso percorreríamos todos os trechos da aplicação! Partição válida

Figura 17 – Definição das massas de dados controladas de entrada para realizar os testes de

Equivalência

Fonte: Elaborado pelo autor (2024)

### 2 MODELOS PARA PLANEJAMENTO E ESPECIFICAÇÃO DE TESTES

### DE INTEGRAÇÃO COM BASE NA ESPECIFICAÇÃO DE

### ARQUITETURA E ALGORITMOS

Os testes de Nível de Integração entre componentes geralmente são feitos por técnica de Caixa Branca, sendo do tipo funcional.

O objetivo desses testes é avaliar a troca de mensagens (parâmetros) entre um componente do software e outro componente que se comunica com o componente alvo dos testes. Exemplificando: se criamos um método DEMONSTRATIVO.GERAR_DECLARACAO_RECEITA_FEDERAL(), o qual é chamado pelo método CLIENTE.REGISTRO_MOVIMENTO_TRIBUTADO(), precisaremos testar o método criado e aquele que o chama (os dois que foram citados no caso).

Nos testes de Unitários, devemos mascarar as linhas de comando de uma *procedure,* função ou método de Classe de objetos, simulando o retorno da função chamada com retornos corretos, de forma que permita a avaliação da aplicação desenvolvida sem a contaminação dos resultados das rotinas externas acionadas. Já nos Testes de Integração, tiramos essas máscaras e deixamos que as chamadas de métodos ocorram, passando e recebendo os parâmetros reais. Resumindo, quando precisamos fazer **Testes de Integração**, devemos ir retirando os comentários dos acionamentos das rotinas externas, um após o outro, de forma que valide isoladamente os retornos de cada rotina, facilitando a detecção de falhas.

### 2.1 Modelos para planejamento e especificação de testes finais de sistema

Os testes de nível de Sistema e de Aceitação/Homologação são realizados sem entrar nos detalhes dos programas-fonte, ou seja, são testes fundamentalmente elaborados com o objetivo de avaliar aspectos do tipo Funcionais e Não funcionais do software, aplicando técnica de Caixa Preta.

### 2.1.1 Teste com base em Casos de Uso

Os testes de nível de Sistema devem ser desenvolvidos com base nos Casos de Uso descritos na fase de Modelagem funcional. Nesse modelo, parte-se dos Cenários de Uso que foram desenhados a partir da interpretação dos Documentos de Caso de Uso, criando-se, para cada Cenário de Uso, um Caso de Teste que faça a sua simulação. O objetivo é compreender como o sistema como um todo (conjunto dos seus componentes se comunicando) se comporta para resolver uma situação operacional do negócio.

Para facilitar o entendimento, considere a documentação de Caso de Uso apresentada na Figura “Diagrama e Descrição de Casos de Uso para elaborar testes”.

Figura 18 - Diagrama e Descrição de Casos de Uso para elaborar testes

Fonte: Elaborado pelo autor (2024)

Figura 19 – Diagrama e Descrição de Casos de Uso para elaborar testes

Fonte: Elaborado pelo autor (2017)

Casos de Teste a desenvolver: 1 (um) para cada Cenário de Uso (sequência de passos possíveis na execução do Caso de Uso).

Figura 20 – Cenários de Uso para elaborar testes

Fonte: Elaborado pelo autor (2017)

Na figura “Caso de Teste elaborado com base em Caso de Uso” vemos um exemplo de um dos Casos de Testes que poderiam ser elaborados e que confirmariam a execução do Cenário 2, apresentado na figura “Cenários de Uso para elaborar testes”.

Figura 21 – Caso de Teste elaborado com base em Caso de Uso

Fonte: Elaborado pelo autor (2017)

### 2.2 Teste Exploratório

O Teste Exploratório é um modelo no qual o testador fica livre para explorar a aplicação da forma que desejar, aplicado, em especial, na Aceitação/Homologação do sistema (nível de teste de Aceitação). Seu propósito é permitir a exploração do uso do sistema de forma livre, mas sempre considerando o Escopo definido na Lista de Requisitos do sistema.

A ideia principal é que o usuário final leia cada linha da lista de requisitos e execute o teste que considerar necessário para homologar o requisito, procedendo a formalização do aceite ao final dos trabalhos de teste (aceite por requisito).

O Teste Exploratório orientado pela lista de requisitos faz com que não se perca o foco daquilo que foi combinado como propósito do sistema e obriga que sejam executadas todas as operações de negócio que o usuário determinou para serem contempladas nas funcionalidades do software e em seus requisitos não funcionais. Esses testes aplicam técnica de Caixa Preta, do tipo Funcional e Não Funcional.

### 2.3 Criação de Casos de Testes não funcionais

Assim como nos Testes Funcionais, os Testes Não Funcionais devem ser alvo de especificação de Casos de Testes que simulem as situações avaliativas desejadas (exemplo de ficha de descrição de Caso de Teste não funcional foi apresentado anteriormente, neste capítulo). Os Casos de Testes Não Funcionais deverão objetivar a avaliação das seguintes situações no uso da aplicação:

-**Tempo de resposta das transações:** demora no retorno de informações nas telas, tempo de execução de um *job batch.* -**Facilidade de aprendizado:** tempo que uma pessoa que desconhece o sistema leva para aprender sozinha a usar o software.

-**Facilidade de uso e operação:** tempo necessário para o usuário encontrar a operação que quer fazer no software. -**Tolerância a falhas:** simular a perda de conexão da aplicação com bancos de dados, redes, desligamento de computadores de forma forçada, para verificar se os dados permanecem consistentes (funcionamento de *roll back* e *commit)*.

-**Carga e estresse de aplicação:** simular diversas conexões simultâneas, solicitando o mesmo serviço ao software para avaliar o consumo de hardware e software e a proteção contra *dead lock* (bloqueio de registros em bancos de dados que façam com que a aplicação pare de operar).

-**Segurança:** para confirmar que existem filtros na visualização de telas da aplicação e bloqueios na execução de programas, conforme o perfil do usuário.

-**Teste de Portabilidade e Interoperabilidade:** permite verificar como o software se comporta nas diversas plataformas de sistema operacional e bancos de dados para as quais foi desenvolvido.

### 2.4 Conclusão sobre teste de software

Com o aumento da complexidade do software em função da maior capacidade de hardware e os adventos da IoT (Internet of Things, em português: Internet das Coisas), Mobilidade, Computação em nuvem, testes de software têm recebido cada vez mais atenção da comunidade produtora de sistemas de aplicação e desenvolvedores de sistemas de apoio à engenharia e produção de software.

Testar o software desenvolvido, cumprindo com avaliações durante a especificação e pós-construção, é condição de sobrevivência para qualquer desenvolvedor que precise manter a sua boa imagem e a boa imagem dos seus produtos. Isso em razão de um mundo conectado por redes sociais e sistemas de meios de comunicação instantânea, onde trocas de informações sobre recomendações e reclamações ocorrem em velocidade “*terabaitica”*. A aplicação das estratégias aqui estudadas auxilia a planejar exatamente o que precisa ser testado sem despender esforços com testes repetitivos e desfocados dos objetivos de avaliação. O que melhora a eficiência de tempo e custo na execução dessa atividade tão nobre que é testar produtos para garantir a qualidade ao cliente e o desenvolvimento permanente da efetividade dos desenvolvedores, que receberão capacitação para corrigirem seus erros.

### REFERÊNCIAS

DELAMARO, M. E.; MALDONADO, J. C.; JINO, M. **Introdução ao teste de software**.

2. ed. Rio de Janeiro: Elsevier, 2016. KOSCIANSKI, A.; SOARES, M.S. **Qualidade de software**. São Paulo: Novatec, 2007. SOMMERVILLE, I. **Engenharia de software**. 10. ed. São Paulo: Prentice Hall, 2019.