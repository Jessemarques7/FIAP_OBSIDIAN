## Conceitos de Serviços, SOA, microsserviços, MSA

# CONCEITOS DE SERVIÇOS, SOA, MICROSSERVIÇOS,

**MSA**

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

## LISTA DE FIGURAS

Figura 1 – Responsabilidades do ESB em SOA........................................................7

Figura 2 – Componentes da SOA..............................................................................8

Figura 3 – Arquitetura monolítica.............................................................................10

Figura 4 **–** Arquitetura monolítica x Microsserviços..................................................11

Figura 5 – Exemplo de e-commerce em SOA..........................................................12

Figura 6 – Exemplo de e-commerce em MSA .........................................................12

Figura 7 – Exemplo de funcionamento de Microsserviços.......................................14

Figura 8 – Definição de Microsserviços ...................................................................15

Figura 9 – Custo x benefício de implementar a MSA...............................................17

Figura 10 – Estrutura da equipe por projeto.............................................................18

Figura 11 – Benefícios da MSA................................................................................19

Figura 12 – SOA no mundo – período: de 2004 a 2023..........................................20

Figura 13 – Microservices no mundo – período: de 2004 a 2023............................20

Figura 14 – Linha do Tempo SOA x MSA................................................................21

Figura 15 – Definições SOA x MSA.........................................................................22

## SUMÁRIO

1 CONCEITOS DE SERVIÇOS, SOA, MICROSSERVIÇOS, MSA...................... 4

1.1 Arquitetura Orientada a Serviços.................................................................... 4
1.2 O que a SOA não é......................................................................................... 6
1.3 Funcionamento da SOA.................................................................................. 6
1.4 Como surgiu a Arquitetura de Microsserviços?............................................... 9
1.5 Por que escolher implantação com MSA?...................................................... 13
1.6 MSA e Microsserviços: o que são?................................................................. 14
1.7 Custo x benefício de implantar a MSA............................................................ 16
1.8 SOA x MSA..................................................................................................... 19
Considerações finais............................................................................................. 23
REFERÊNCIAS..................................................................................................... 24
LISTA DE ABREVIATURAS.................................................................................. 25

## 1 CONCEITOS DE SERVIÇOS, SOA, MICROSSERVIÇOS, MSA

Nesse capítulo vamos conhecer a Arquitetura Orientada a Serviços e a sua aplicação em microsserviços.

## 1.1 Arquitetura Orientada a Serviços

Como o próprio nome diz, Service-Oriented Architecture **(SOA) ou** Arquitetura Orientada a Serviços é um estilo de arquitetura de software que tem como princípio fundamental disponibilizar as funcionalidades de um sistema como um **serviço**. Essas funcionalidades podem ser compartilhadas e reutilizadas por diversas aplicações. **Serviços** são componentes de software desenvolvidos de tal forma que possam ser facilmente vinculados a outros componentes de software. Para elucidar alguns conceitos sobre serviços, Erl (2009) elaborou oito princípios para canalizar as diretrizes e estratégias que envolvem o desenvolvimento de sistemas em SOA:

## 1) Serviços são REUTILIZÁVEIS

O serviço deve ser o mais genérico possível para aumentar a probabilidade de reutilização. Um serviço não é propriedade de uma equipe de desenvolvimento, é um ativo da empresa.

## 2) Serviços compartilham um CONTRATO FORMAL

A comunicação entre requisitante e provedor funciona por meio de um “contrato” que especifica a funcionalidade do serviço, assim como quais são os parâmetros de entrega e recebimento para uma comunicação bem-sucedida.

## 3) Serviços possuem BAIXO ACOPLAMENTO

Baixo acoplamento significa baixa dependência, ou seja, os consumidores do serviço não devem ser afetados em caso de descontinuidade, substituição, modificação ou evolução de um serviço específico.

## 4) Serviços ABSTRAEM A LÓGICA

Serviços devem ser como “caixas pretas”, no sentido de encapsulamento da lógica de negócio, o que simplifica o contrato formal, pois permite futuras evoluções na lógica sem necessidade de alteração do contrato.

## 5) Serviços são CAPAZES DE SE COMPOR

Compor é uma maneira de reutilizar, ou seja, é possível ter uma solução composta por diversas partes que trabalham em conjunto, minimizando a necessidade de reescrever funcionalidades em diversas partes do sistema.

## 6) Serviços são AUTÔNOMOS

Um serviço autônomo é capaz de se autogerir e é independente de elementos externos para executar sua lógica.

## 7) Serviços evitam ALOCAÇÃO DE RECURSOS por longos períodos

Para garantir a disponibilidade do serviço, é preciso evitar informação de estado. Essa medida também possibilita a reutilização do serviço pelo fato de não onerar a infraestrutura com diversas instâncias.

## 8) Serviços devem possuir a CAPACIDADE DE SEREM DESCOBERTOS

Serviços devem ser descobertos por meio de mecanismos que a arquitetura deve prover, como diretórios e registros, que usam tecnologias *Universal Description,* *Discovery and Integration* (UDDI) e *electronic business XML* (ebXML). A padronização do contrato formal evita redundância de serviços.

Para melhor atender às necessidades do mercado, a SOA surgiu, basicamente, com o objetivo de ser mais flexível, mais ágil e para prover redução de custos na reutilização de serviços.

## 1.2 O que a SOA não é

Para evitar algumas confusões existentes no mercado de trabalho, a SOA **não** é:

- Um produto.
- Um software.
- Uma metodologia.
- Um framework.
- Um serviço.
- Um Web Service.
- Um middleware.
- Um padrão.
- Uma norma. Portanto:
SOA ! = WebServices ! = XML ! = BPM

A SOA possui um belo pacote de atributos, não é mesmo? Então, agora que você já conhece as principais características da arquitetura, vamos entender como ela funciona.

## 1.3 Funcionamento da SOA

Os serviços do sistema são disponibilizados para usuários e outras aplicações por meio de um dos componentes mais importantes da SOA, o *Enterprise Service Bus* (ESB). Estamos falando de um barramento de serviços corporativos, que acelera os processos de integração e tem como principais funcionalidades:

- Expor e invocar serviços dos sistemas integrados.
- Implementar funções genéricas como autenticação, autorização e *logging*. O ESB ajuda a monitorar, manter e garantir a disponibilidade das aplicações,
oferecendo como vantagens:

- Integração.
- Monitoramento.
- Conversão de protocolos.
- Segurança.
- Roteamento e mediação de mensagens. A Figura "Responsabilidades do ESB em SOA" ilustra as responsabilidades do
ESB em SOA.

Figura 1 – Responsabilidades do ESB em SOA

Fonte: Google Imagens, adaptado por FIAP (2019)

Porém, a SOA é muito maior que o ESB, pois envolve vários componentes que devem ser capazes de se relacionar com intuito de prover o melhor resultado para o negócio. A figura a seguir elucida os Componentes da SOA.

Figura 2 – Componentes da SOA

Fonte: Google Imagens, adaptado por FIAP (2019)

Para obter sucesso na implementação da SOA, é necessário ter infraestrutura bem desenvolvida, arquitetura de referência consolidada e política de governança capaz de orquestrar os trabalhos. A SOA atingiu seu ápice sofrendo com diversos pontos de implementação, tais como:

- **Complexidade**: grande quantidade de serviços que precisa ser gerenciada.
- **Performance**: dependência do servidor que está alocado e da rede.
- **Robustez**: não há como reverter o processo em caso de exceção.
- **Disponibilidade**: todos os serviços ficam indisponíveis se a rede ou o servidor caírem.

- **Testabilidade**: dificuldade para realizar debug no serviço.
- **Segurança**: os dados são trafegados pela rede e podem ser interceptados, além disso, qualquer aplicação pode consumir um serviço que está disponível na rede. Como todas as tecnologias, metodologias e arquiteturas passam por constante
evolução, surgiu a Arquitetura de Microsserviços, com uma proposta diferenciada da SOA. É o que você vai aprender a partir de agora.

## 1.4 Como surgiu a Arquitetura de Microsserviços?

Microservices Architecture (MSA), ou Arquitetura de Microsserviços, na sua essência, não é diferente da SOA. Foi até definida como uma abordagem refinada de SOA, por possuir as mesmas metas e objetivos. Porém, possui algumas características importantes que diferenciam o desenvolvimento de aplicações e que nos levam a visualizar a MSA como uma arquitetura escalável. Na maioria dos casos, serviços desenvolvidos para a estratégia arquitetural SOA são independentes uns dos outros e implementados em uma mesma instância do servidor, compartilhando o mesmo tempo de execução com todos os outros serviços. Assim como as aplicações de software monolíticas, os serviços vão sendo incrementados com o tempo e acumulam funcionalidades diversas. Com o passar do tempo, as aplicações da SOA vão se transformando em blocos monolíticos, o que não as difere das aplicações monolíticas convencionais, por exemplo: sistema Enterprise Resource Planning (ERP) ou, traduzindo para o português, Planejamento dos recursos empresariais. Veja, a seguir, algumas características de aplicações baseadas na arquitetura monolítica, incluindo SOA:

- Aplicações monolíticas são projetadas, desenvolvidas e implantadas como uma única unidade.
- São muito complexas, o que leva a um aumento de gastos e de tempo com atualização, manutenção e implementação de novos recursos.
- Dificultam a prática de metodologias ágeis de desenvolvimento e entrega (como Agile e DevOps – que enfatizam a velocidade).

- Para atualizar uma parte da aplicação, é necessário reimplantar todo o pacote (por exemplo, aplicações com arquivos WAR de 2 GB) e testá-lo completamente.
- Difícil de escalar, por ser dimensionada como uma única aplicação, com requisitos de recursos conflitantes (por exemplo, um serviço exige mais memória, enquanto outro exige mais CPU).
- Em caso de instabilidade de um serviço, toda a aplicação pode ser “derrubada”, afetando a confiabilidade.
- Difícil praticar inovação, visto que todas as funcionalidades são construídas com base em tecnologias ou frameworks homogêneos. A Figura " Arquitetura monolítica" ilustra uma arquitetura monolítica.
Figura 3 – Arquitetura monolítica

Fonte: Google Imagens, adaptado por FIAP (2019)
 Diante desse cenário, surgiu a MSA, que foi projetada para superar algumas
das limitações mencionadas, introduzindo o conceito de “microsserviço”. A base da MSA promove o desenvolvimento de uma única aplicação, composta por um conjunto

de serviços pequenos e independentes, que são executados em sua própria instância, bem como são desenvolvidos e implantados de forma independente. A Figura "Arquitetura monolítica x Microsserviços" mostra a diferença entre as arquiteturas Monolítica e de Microsserviços.

Figura 4 **–** Arquitetura monolítica x Microsserviços

Fonte: Lewis e Fowler (2014)

As Figuras “Exemplo de e-commerce em SOA” e “Exemplo de e-commerce em MAS” mostram exemplos de e-commerce implantados em MSA e em SOA.

Figura 5 – Exemplo de e-commerce em SOA

Fonte: Elaborado pela autora (2019)

Figura 6 – Exemplo de e-commerce em MSA

Fonte: Elaborada pela autora (2019)

## 1.5 Por que escolher implantação com MSA?

Devemos ser realistas e entender que microsserviços não vão resolver todos os problemas de TI da empresa, principalmente se for implementada uma adaptação cega dos conceitos da MSA. A resposta pode ser encontrada por meio da análise das necessidades da aplicação a ser desenvolvida. Se essa aplicação necessita de escalabilidade, como uma aplicação web voltada para o consumidor ou aplicação Software as a Service (SaaS), provavelmente a escolha certa é implementar com MSA. Em razão dessas e de outras necessidades, empresas de grande porte com aplicações complexas, tais como eBay, Netflix, Amazon, LinkedIn e Groupon, já adotaram a MSA, sendo que a Netflix foi a pioneira na implementação dessa arquitetura. Algumas das diversas vantagens que uma arquitetura de microsserviços pode oferecer são:

- Baixo acoplamento.
- Reusabilidade.
- Aplicações distribuídas na nuvem.
- Agilidade para o negócio. Também é importante citar os pontos de atenção ao optar pela MSA:
- Aplicações são mais complexas e constituídas por mais elementos.
- Exigência de um alto nível de automação, como um *Platform as a Service* (PaaS).
- Apresenta complexidade no gerenciamento de dados distribuídos. Vamos, então, compreender os conceitos de Microsserviços e da Arquitetura
de Microsserviços (MSA).

## 1.6 MSA e Microsserviços: o que são?

De acordo com Kim e Baek (2019), o estilo da MSA é uma abordagem para desenvolver uma única aplicação como um conjunto de pequenos serviços, cada um rodando em seu próprio processo e comunicando-se com mecanismos leves, geralmente uma Application Programming Interface (API) de recursos HTTP. A Figura “Exemplo de funcionamento de Microsserviços” esclarece o funcionamento de Microsserviços:

Figura 7 – Exemplo de funcionamento de Microsserviços

Fonte: Lewis e Fowler (2014), adaptado por FIAP (2019)

Nas palavras de Newman (2015), Microsserviços não significam poucas linhas de código, significam “pequenos serviços que funcionam de forma independente e que trabalham juntos”. Desenvolver um microsserviço requer a construção de partes/funcionalidades específicas para a aplicação. Indo mais a fundo, as características e as habilidades que um microsserviço deve ter podem ser visualizados na Figura “Definição de Microsserviços”.

Figura 8 – Definição de Microsserviços

Fonte: Adaptado por FIAP (2019)

Esse é o pacote de funcionalidades que possibilitou a ascensão desse tipo de desenvolvimento de aplicações nas empresas, o desenvolvimento baseado em microsserviços. Em resumo, microsserviços devem ser:

- **stronger**: “mais fortes”, porque promovem um escalonamento independente.
- **simple**: pequenos conjuntos de responsabilidades.
- **faster**: rápidos para executar.
- **smaller**: possuírem serviços ou funções pequenas.
- **easy to write**: apresentarem facilidade de escrever e alterar.
- **easy to test**: apresentarem facilidade para testar de forma independente.

- **independent**: possuírem sua própria fonte de dados, seu próprio processo de *deploy* e sua própria máquina (ou *container*). Porém, custos e benefícios devem ser considerados na tomada de decisão
sobre mudar os rumos “tecnológicos” da empresa e adotar ou não uma nova arquitetura, qualquer que seja. Esses são os pontos importantes que vamos abordar em seguida.

## 1.7 Custo x benefício de implantar a MSA

É importante ter em mente que a implantação da MSA não difere de outras arquiteturas, tecnologias ou metodologias de software relativamente novas. Se a empresa for criar uma MSA ou implantar microsserviços, com certeza os custos iniciais serão mais altos, visto que é necessário ter ambiente adequado e equipe devidamente treinada. Ao se pensar em microsserviços, devemos frisar que essa arquitetura vem com o propósito de reduzir tempo de desenvolvimento e dinheiro gastos com a manutenção de aplicações, e uma forma de conseguir atingir esse objetivo é pensar numa arquitetura que faça uso de APIs simples, e desenvolva sistemas com a menor quantidade possível de dependências de aplicações. Porém, é importante destacar que, à medida que as organizações crescem, elas precisam estar atentas ao custo fixo de cada serviço. A Figura “Custo x benefício de implementar a MAS” mostra a relação entre custo e benefício de se implantar a MSA.

Figura 9 – Custo x benefício de implementar a MSA

Fonte: Elaborado pela autora (2019)

Para se obter maior desempenho e melhor administração da arquitetura, o ideal é estruturar equipes pequenas e multifuncionais com organização flexível para trabalhar em projetos independentes, provendo condições para que os desenvolvedores aumentem a velocidade de desenvolvimento, sempre prezando pela qualidade. Werner Vogels, CTO da Amazon, descreveu essa situação com a frase “você constrói, você o executa”. Pensando em adotar o modelo arquitetural de microsserviços, é preciso quebrar alguns paradigmas dentro da estrutura e da cultura da empresa. A Lei de Conway (1968) diz que “qualquer organização que projete um sistema (definido de maneira ampla) produzirá um design cuja estrutura é uma cópia da estrutura de comunicação da organização”. A empresa deve se reconfigurar em torno de serviços compartilhados.

As equipes devem ser totalmente service based (baseada em serviços). Uma arquitetura de microsserviços bem definida complementa uma estrutura Agile ou DevOps.

O microsserviço deve ser desenhado para ser uma engrenagem de uma máquina gigante, conforme mostrado na Figura “Estrutura da equipe por projeto”.

**IMPORTANTE:** É preciso quebrar alguns paradigmas dentro da estrutura e da cultura da empresa.

Figura 10 – Estrutura da equipe por projeto

Fonte: Lewis e Fowler (2014), adaptado por FIAP (2019)

Seguindo essas orientações, os benefícios serão significativos, pois os custos iniciais serão pagos em poucos anos, retornando, então, grandes quantidades de negócios e valor técnico para a empresa, além de alcançar vantagem competitiva, com a capacidade para refinar uma aplicação de maneira mais rápida do que outras empresas que ainda não implantaram este tipo de estratégia. Estima-se um aumento de 90% em serviços entregues por ano ou a capacidade de implantar 20 novos serviços a cada cinco semanas (Figura “Benefícios da MAS”).

Figura 11 – Benefícios da MSA

Fonte: Elaborado pela autora (2019)

Agora que você já conhece todas as características das arquiteturas MSA, vamos apenas sintetizar o seu ciclo de vida a fim de entender como está se comportando no mercado.

## 1.8 SOA x MSA

A Arquitetura de Microsserviços está em uma crescente de utilização desde 2014, ano em que começou a ganhar popularidade. As Figuras “SOA no mundo – período: de 2004 a 2023” e “microservices no mundo – período: de 2004 a 2023” mostram o interesse por SOA e MSA, desde 2004.

Figura 12 – SOA no mundo – período: de 2004 a 2023

Fonte: Google Trends (julho/2023)

Figura 13 – Microservices no mundo – período: de 2004 a 2023

Fonte: Google Trends (julho/2023)

Por meio de uma linha do tempo, é possível visualizar a jornada de ambas as arquiteturas (Figura “Linha do Tempo SOA x MAS”):

Figura 14 – Linha do Tempo SOA x MSA

Fonte: Elaborado pela autora (2019)

Podemos entender a SOA em uma perspectiva estratégica, considerando que os princípios, os padrões, a análise e o design do paradigma são orientados a serviços e toda a inteligência fica no barramento, enquanto a MSA está mais voltada para uma perspectiva tática, considerando que as práticas se aproximam da implantação de serviços, e a inteligência está dentro do serviço em si, os “endpoints inteligentes”. O resultado desses gráficos pode ser explicado pela principal diferença que fez a MSA ganhar mercado, o desacoplamento entre áreas e sistemas. Como Ian Robinson (apud STOPFORD, 2018) disse, “Seja da web, não por trás da web”. Essa foi uma grande mudança na forma como as pessoas construíam aplicações anteriormente, em que a comunicação entre sistemas era baseada em equipes altamente dependentes.

*Endpoints são pontos de entrada ou saída de uma aplicação, ou seja, onde se* *inicia ou termina a troca de informações.*

Podemos visualizar um resumo de SOA e MSA na Figura “Definições SOA x MAS”.

Figura 15 – Definições SOA x MSA

Fonte: Lewis e Fowler (2014), adaptado por FIAP (2019)

Em suma, a MSA trouxe a necessidade de quebrar alguns paradigmas dentro da estrutura e da cultura da empresa e foi percebida com “bons olhos” no mercado, levando ao sucesso na utilização desse modelo arquitetural, que se mantém em foco na resolução de problemas de performance e agilidade para as empresas.

## Considerações finais

SOA e MSA são modelos arquiteturais para sistemas de software. SOA baseia- se em disponibilizar componentes como serviços independentes, que se comunicam por interfaces definidas. Pode ser interessante em sistemas menores e que não demandam muita escalabilidade. Já MSA desmembra um sistema em microsserviços autônomos e pequenos, que se comunicam por APIs, permitindo flexibilidade e escalabilidade. A Arquitetura de Microsserviços agiliza a implantação das aplicações por usar uma abordagem em que o desenvolvimento de software consiste em considerar pequenos serviços, que sejam independentes e consigam se comunicar usando APIs. Ambos visam melhorar a flexibilidade e a capacidade de gerenciamento de aplicações.

## REFERÊNCIAS

CONWAY, M. E. **How do committees invent?** Datamation. apr. 1968. Disponível em: [http://www.melconway.com/Home/pdf/committees.pdf](http://www.melconway.com/Home/pdf/committees.pdf). Acesso em: 26 nov. 2025. ERL, T. **SOA**: Princípios do Design de Serviços. Nova Jersey: Prentice Hall, 2009. LEWIS, J.; FOWLER, M. **Microservices.** 2014. Disponível em [https://martinfowler.com/articles/microservices.html](https://martinfowler.com/articles/microservices.html). Acesso em: 26 nov. 2025. KIM, K. J.; BAEK, N. **Information Science and Applications 2018.** ICISA 2018. Singapura: Springer, 2019. NEWMAN, S. **Building Microservices**. Sebastopol: O’Reilly Media, 2015. OPENAPI INITIATIVE. **Openapi Website**. [s.d.]. Disponível em: [http://www.openapis.org](http://www.openapis.org). Acesso em: 26 nov. 2025. RAML. **Raml Website.** [s.d.]. Disponível em: [http://www.raml.org](http://www.raml.org). Acesso em: 26 nov.

2025. STOPFORD, B. **Designing Event-Driven Systems**. Sebastopol, CA: O'Reilly Media, Inc., 2018. SWAGGER. **Swagger Website**. [s.d.]. Disponível em: [https://swagger.io](https://swagger.io). Acesso em: 26 nov. 2025.

## LISTA DE ABREVIATURAS

|API|Application Programming Interface|
|---|---|
|BPM|Business Process Management|
|DDD|Domain-Driven Design|
|EAI|Enterprise Application Integration|
|ebXML|electronic business XML|
|HTTP|HiperText Transfer Protocol|
|IDE|Integrated Development Environment|
|Java EE|Java Enterprise Edition|
|P&D|Pesquisa e Desenvolvimento|
|PaaS|Platform as a Service|
|REST|Representational State Transfer|
|RPC|Remote Procedure Call|
|SOA|Service Oriented Architecture|
|SOAP|Simple Object Access Protocol|
|TI|Tecnologia da Informação|
|UDDI|Universal Description, Discovery and Integration|
|URI|Uniform Resource Identifiers|
|URL|Uniform Resource Locators|
|WSDL|Web Service Description Language|
|XML|Extensible Markup Language|