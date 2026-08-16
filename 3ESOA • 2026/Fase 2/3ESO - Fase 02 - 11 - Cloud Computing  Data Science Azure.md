## Cloud Computing & Data Science Azure

# CLOUD COMPUTING & DATA SCIENCE AZURE

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

## LISTA DE FIGURAS

Figura 1 – Computação em nuvem........................................................................... 5

Figura 2 – Computação em nuvem – Azure.............................................................. 7

Figura 3 – Serviços Azure – Computação................................................................. 10

Figura 4 – Serviços Azure – Rede ............................................................................ 11

Figura 5 – Serviços Azure – Armazenamento........................................................... 12

Figura 6 – Serviços Azure – Banco de Dados (1)..................................................... 13

Figura 7 – Serviços Azure – Banco de Dados (2)..................................................... 14

Figura 8 – Serviços Azure – Azure Synapse Analytics............................................. 15

Figura 9 – Serviços Azure – DevOps........................................................................ 18

Figura 10 – Serviços Azure – IoT.............................................................................. 18

Figura 11 – Serviços Azure – Big Data..................................................................... 19

Figura 12 – Serviços Azure – Inteligência Artificial................................................... 20

Figura 13 – Conexões API........................................................................................ 21

Figura 14 – Serviços Azure – API............................................................................. 22

Figura 15 – Criando conta......................................................................................... 24

Figura 16 – Inserindo e-mail...................................................................................... 24

Figura 17 – Inserindo senha...................................................................................... 25

Figura 18 – Verificando identidade............................................................................ 26

Figura 19 – Informando o código verificador............................................................. 26

Figura 20 – Informando perfil.................................................................................... 27

Figura 21 – Complementando perfil e aceite dos termos.......................................... 28

Figura 22 – Get started – Azure................................................................................ 28

Figura 23 – Portal inicial da Azure............................................................................ 29

Figura 24 – Serviços disponíveis no portal............................................................... 30

Figura 25 – Escolha da opção Máquinas Virtuais..................................................... 31

Figura 26 – Virtual Machine – Criação...................................................................... 31

Figura 27 – Definição da Máquina Virtual................................................................. 32

Figura 28 – Opções de disco.................................................................................... 34

Figura 29 – Opções de rede...................................................................................... 35

Figura 30 – Opções de gerenciamento..................................................................... 36

Figura 31 – Revisão das configurações da máquina virtual...................................... 37

Figura 32 – Acesso à máquina virtual....................................................................... 38

Figura 33 – Acesso à máquina virtual....................................................................... 38

Figura 34 – Informações para acesso à máquina virtual criada................................ 39

Figura 35 – Microsoft Remote Desktop..................................................................... 40

Figura 36 – Acesso ao Cloud Shell........................................................................... 41

Figura 37 – Terminal Bash – Cloud Shell.................................................................. 41

Figura 38 – Criação de um grupo.............................................................................. 42

Figura 39 – Conectando na instância criada............................................................. 42

Figura 40 – Finalização da máquina virtual............................................................... 44

Figura 41 – Validação da máquina virtual................................................................. 45

Figura 42 – Conexão da máquina virtual via SSH.................................................... 45

Figura 43 – Conexão da máquina virtual via SSH.................................................... 46

Figura 44 – Parando a máquina virtual..................................................................... 46

Figura 45 – Smart Cities............................................................................................ 47

Figura 46 – Vantagens.............................................................................................. 48

Figura 47 – Smart Cities for All ................................................................................. 51

## SUMÁRIO

1 CLOUD COMPUTING & DATA SCIENCE AZURE................................................ 4

1.1 Introdução ........................................................................................................... 4
1.2 O que é Azure?................................................................................................... 6
1.2.1 Definições......................................................................................................... 6
1.3 O que é a computação em nuvem?.................................................................... 7
1.3.1 Por que devo mudar para a nuvem?................................................................ 8
1.4 O que posso fazer na Azure?.............................................................................. 9
1.5 Serviços Azure.................................................................................................... 9
1.6 Serviços DevOps e Smart Cities......................................................................... 16
1.7 Application Programming Interface (API)............................................................ 20
2 CONSTRUINDO CLOUD COM AZURE ................................................................ 23

2.1 Configurando Conta Azure.................................................................................. 23
2.2 Subindo instâncias Microsoft Azure.................................................................... 29
2.3 Azure Cloud Shell................................................................................................ 40
2.4 Criando recursos no Azure.................................................................................. 41
2.5 Criando uma máquina virtual.............................................................................. 42
2.5.1 Validando funcionamento................................................................................. 44
2.6 Smart Cities conectadas ao Azure...................................................................... 47
2.6.1 Transporte e mobilidade................................................................................... 47
2.7 Smart Cities for All............................................................................................... 49
2.7.1 Kit de ferramentas............................................................................................ 49
REFERÊNCIAS......................................................................................................... 52

## 1 CLOUD COMPUTING & DATA SCIENCE AZURE

## 1.1 Introdução

Você já deve ter ouvido falar bastante sobre conceitos como "nuvem", "escalabilidade", "elasticidade" e "microsserviços". Talvez tenha observado outras empresas prosperando com a utilização da nuvem e se questionado sobre como esta tecnologia pode beneficiar seus objetivos empresariais ou potencializar sua trajetória profissional. Interessante ressaltar que mais de 90% das empresas listadas na Fortune 500 operam com o auxílio da Microsoft Cloud.

A nuvem desempenha um papel vital no nosso cotidiano, muitas vezes de maneiras que nem mesmo reconhecemos. Neste mundo interconectado, estamos convictos de que a tecnologia abre portas e cria oportunidades. Para se manter atualizado e relevante no dinâmico cenário digital de hoje, entender a tecnologia de nuvem é fundamental para se alinhar a essa revolução transformadora. Em um intervalo de tempo menor que o necessário para preparar uma refeição, você será capaz de criar sua primeira máquina virtual no Azure e configurá-la para hospedar um site simples. Esta é uma etapa básica e crucial para diversas iniciativas, desde a transformação digital até o lançamento da próxima grande startup. Neste capítulo, abordaremos o que é o Microsoft Azure e sua relação com a computação em nuvem. Além disso, guiaremos você na configuração de sua máquina virtual e no uso do Azure Cloud Shell para iniciar uma máquina virtual, seja ela baseada em Windows ou Linux.

Figura 1 – Computação em nuvem

Fonte: Microsoft Azure (2023)

À medida que a "Internet das Coisas" (IoT, do inglês Internet of Things) integra- se cada vez mais em diversas esferas de nossas vidas, é esperado que ela comece a enriquecer as experiências nas áreas que muitos referem-se como "Cidades do Mundo" (World’s Cities). Independentemente de se tratar de uma grande metrópole ou de um pequeno município, as cidades estão posicionadas para se beneficiarem enormemente da IoT. A infraestrutura pública é repleta de potenciais pontos de instalação para sensores, que podem coletar dados sobre uma ampla gama de assuntos, desde a segurança dos pedestres até o gerenciamento eficaz do tráfego. Ao conectarem-se à Internet e ao empregarem ferramentas analíticas baseadas em nuvem, as administrações municipais têm a capacidade de transformar dados brutos e anônimos em percepções valiosas. Essas informações podem otimizar a forma como os serviços são oferecidos e a maneira como as emergências são atendidas, visando sempre elevar a qualidade de vida nos centros urbanos.

No entanto, antes que as cidades possam se integrar plenamente à IoT, é essencial que possuam um plano estratégico. "Uma abordagem proativa potencializará os benefícios de um investimento em IoT", afirma Peter O'Dell, CEO e

fundador da Swan Island Networks, uma plataforma de inteligência situacional que opera sobre o Microsoft Azure. O'Dell enxerga um futuro repleto de inovações, novos serviços e economias para as Cidades Inteligentes que se antecipam e planejam cuidadosamente. Embora a IoT esteja se tornando difundida e os custos venham diminuindo, o grau de complexidade em torno de coletar, gerenciar e compartilhar dados pode surpreender a mente. Um uso aparentemente simples da IoT, como colocar sensores para mostrar a localização de caminhões que transportam materiais perigosos, gera uma série de perguntas:

- Quais agências estão autorizadas a emitir sensores?
- Quem terá acesso aos dados?
- Como as cidades garantem a segurança de dados? No cenário atual, dispositivos e soluções de IoT têm sido implementados de
forma ampla e acelerada no setor privado. Em contrapartida, o setor público precisa estar apto para sua própria onda crescente de IoT, consolidando padrões e diretrizes que garantam a interoperabilidade dos dados e estabeleçam diretrizes claras sobre privacidade e acesso à informação.

## 1.2 O que é Azure?

## 1.2.1 Definições

O Microsoft Azure representa a plataforma de computação em nuvem da Microsoft. Trata-se de uma coleção em constante evolução de serviços de nuvem, projetada para auxiliar sua organização a enfrentar e superar os desafios empresariais de hoje e de amanhã. O Azure proporciona a flexibilidade de criar, administrar e lançar aplicativos em uma vasta rede global, permitindo que você utilize suas ferramentas e frameworks de preferência.

## 1.3 O que é a computação em nuvem?

Computação em nuvem é a distribuição de serviços de computação pela Internet, usando um **modelo de preço pago conforme o uso**. Em termos simples, trata-se de "alugar" capacidade computacional e espaço de armazenamento de um data center externo ao invés de possuir e manter esses recursos in-house.

Assim, ao invés de investir e gerenciar CPUs e armazenamento em seu próprio data center, você pode "alugá-los" pelo período que forem necessários. O fornecedor da solução em nuvem assume a responsabilidade de gerir e manter toda a infraestrutura subjacente, poupando-lhe dessas tarefas.

Figura 2 – Computação em nuvem – Azure

Fonte: Microsoft Azure (2023)

Os recursos da nuvem podem ser gerenciados e utilizados da mesma forma que você faria com os recursos em seu próprio data center. Quando não forem mais necessários, basta "desalocá-los". A cobrança será feita apenas com base no que efetivamente foi utilizado.

Porém, além dessa flexibilidade, o verdadeiro valor da computação em nuvem reside em sua capacidade de permitir que as organizações respondam prontamente a desafios empresariais complexos e entreguem soluções inovadoras e de alto padrão aos seus usuários.

## 1.3.1 Por que devo mudar para a nuvem?

A nuvem ajuda a avançar com mais rapidez e a inovar de maneiras que antes eram quase impossíveis. Em nosso mundo digital em constante mudança, surgem duas tendências:

- As equipes estão fornecendo novos recursos para seus usuários em tempo recorde.
- Os usuários finais esperam uma experiência cada vez mais sofisticada e envolvente com seus dispositivos e o software. Antes, os lançamentos de softwares eram agendados para ocorrer em meses
ou, até mesmo, anos. Atualmente, as equipes liberam recursos em lotes menores. Agora, as versões costumam ser agendadas para ocorrerem em dias ou semanas. Algumas equipes até mesmo fornecem atualizações de software continuamente – às vezes, com várias versões no mesmo dia. Pense em todas as maneiras pelas quais você interage com os dispositivos que não podia apenas há alguns anos. Muitos dispositivos podem reconhecer sua face e responder a comandos de voz. A realidade aumentada muda a forma como você interage com o mundo físico. Até mesmo os aparelhos domésticos estão começando a funcionar de modo inteligente. Esses são apenas alguns exemplos, muitos dos quais são ativados pela nuvem.

Para impulsionar seus serviços e fornecer experiências novas e inovadoras mais rapidamente, a nuvem fornece acesso sob demanda a:

- Um *pool* quase ilimitado de componentes brutos de rede, armazenamento e computação.
- Reconhecimento de fala e outros serviços cognitivos que ajudam a dar destaque ao seu aplicativo em meio a tantos outros.

- Serviços de análise que permitem que você compreenda os dados telemétricos recebidos do software e dos dispositivos.
## 1.4 O que posso fazer na Azure?

O Azure oferece uma vasta gama de mais de 100 serviços, possibilitando desde a execução de aplicativos tradicionais em máquinas virtuais até a incursão em novas fronteiras de software, como bots inteligentes e realidade combinada. Muitas equipes dão seus primeiros passos na nuvem transferindo seus aplicativos já existentes para máquinas virtuais hospedadas no Azure. Embora esta migração represente uma introdução valiosa ao universo da nuvem, é essencial compreender que a computação em nuvem vai além de um simples "novo ambiente para suas máquinas virtuais". O Azure, por exemplo, disponibiliza serviços avançados de Inteligência Artificial (IA) e aprendizado de máquina, permitindo interações naturais com os usuários por meio de recursos como reconhecimento visual, auditivo e vocal. Além disso, oferece soluções de armazenamento escaláveis, capazes de se adaptar e acomodar grandes volumes de dados. Em suma, os serviços proporcionados pelo Azure desbloqueiam capacidades e soluções que seriam impraticáveis sem a robustez da nuvem.

## 1.5 Serviços Azure

O Azure pode ajudá-lo a enfrentar esses difíceis desafios. Você traz seus requisitos, sua criatividade e suas ferramentas de desenvolvimento de software favoritas. O Azure oferece uma ampla infraestrutura global que está sempre disponível para que você possa criar aplicativos.

## Computação

Serviços de computação são, muitas vezes, um dos principais motivos pelos quais as empresas mudam para a plataforma do Azure. O Azure disponibiliza uma variedade de opções para hospedar aplicativos e serviços. Abaixo, veremos alguns exemplos de serviços de computação no Azure:

Figura 3 – Serviços Azure – Computação

Fonte: Microsoft Azure (2020)

## Rede

Vincular recursos de computação e fornecer acesso a aplicativos são as principais funções da rede do Azure. A funcionalidade de rede no Azure inclui uma variedade de opções para conectar o mundo exterior aos serviços e recursos nos Data Centers globais do Microsoft Azure.

Abaixo, temos alguns exemplos de serviços de computação no Azure:

Figura 4 – Serviços Azure – Rede

Fonte: Microsoft Azure (2020)

## Armazenamento

O Azure fornece quatro tipos principais de serviços de armazenamento. Todos esses serviços compartilham algumas características comuns:

- **Duráveis** e altamente disponíveis com redundância e replicação.
- **Seguros** por meio de criptografia automática e controle de acesso baseado em função.
- **Escalonáveis** com um armazenamento praticamente ilimitado.
- **Gerenciados**, cuidando da manutenção e de quaisquer eventuais problemas críticos para você.
- **Acessíveis** de qualquer lugar do mundo por HTTP ou HTTPS.
## Esses serviços são:

Figura 5 – Serviços Azure – Armazenamento

Fonte: Microsoft Azure (2020)

## Móvel

O Azure permite que os desenvolvedores criem serviços de back-end móveis para iOS, Android e Windows em aplicativos de maneira rápida e fácil. Agora é simples incluir recursos que costumavam levar tempo e aumentar o risco do projeto, como adicionar credenciais corporativas e, em seguida, conectar-se aos recursos locais, como SAP, Oracle, SQL Server e SharePoint.

## Outros recursos deste serviço incluem:

- Sincronização de dados offline.
- Conectividade para dados locais.
- Difusão de notificações por push.
- Dimensionamento automático para corresponder às necessidades de negócios.
## Banco de Dados

O Azure fornece vários serviços de banco de dados para armazenar uma ampla variedade de volumes e tipos de dados. E com a conectividade global, esses dados ficam disponíveis para os usuários instantaneamente. Abaixo, veremos alguns exemplos de serviços de computação no Azure:

Figura 6 – Serviços Azure – Banco de Dados (1)

Fonte: Microsoft Azure (2020)

**Web**

No mundo dos negócios atual, é essencial ter uma experiência de sucesso da Web. O Azure dispõe de suporte de primeira classe para criar e hospedar aplicativos Web e serviços Web baseados em HTTP. Os serviços do Azure voltados para hospedagem na Web incluem:

Figura 7 – Serviços Azure – Banco de Dados (2)

Fonte: Microsoft Azure (2020)

## Azure Synapse

O Azure Synapse atua como um canivete suíço para empresas em busca de analisar e compreender seus dados com maior eficiência. Vejamos essa ferramenta como um estojo multifuncional, reunindo em seu interior uma gama variada de instrumentos especializados.

- **Análise Empresarial**: Um serviço especialmente desenhado para empresas que buscam extrair insights valiosos de vastos volumes de dados em seu arsenal.
- **Data Warehouses**: Imagine estes como megaestores digitais onde as organizações armazenam seus preciosos dados. O Azure Synapse serve como uma chave mestra para decifrar os tesouros contidos nestes armazéns.
- **Big Data**: Representa conjuntos colossais de dados que, devido à sua complexidade, desafiam as análises convencionais. Mas, com o Azure Synapse, essa montanha se torna escalável.

- **SQL**: Trata-se de um idioma de programação específico para gerir e extrair informações de bancos de dados. Sua integração no Azure Synapse torna a ferramenta instantaneamente reconhecível para muitos profissionais de TI.
- **Spark**: Outra potente ferramenta frequentemente empregada no universo do Big Data.
- **Data Explorer**: Imagine como uma lente de aumento, permitindo um mergulho profundo em registros e séries de dados que evoluem ao longo do tempo.
- **Pipelines**: Visualize-os como correias transportadoras automatizadas, responsáveis por canalizar, ordenar e, quando necessário, metamorfosear dados. Eles são cruciais para fundir diversos datasets e alavancar sua utilidade.
- **Integração com o Ecossistema Azure**: O Azure Synapse foi projetado para operar em sintonia com outros pilares do universo Microsoft, como o Power BI (focado em visualizações de dados), o CosmosDB (um repositório de dados) e o AzureML (voltado ao aprendizado de máquina). Em suma, o Azure Synapse é uma orquestra sinfônica, habilmente conduzida,
para a análise de dados, dominando tanto a linguagem SQL quanto o Apache Spark. Um verdadeiro canivete suíço no mundo da ciência de dados!

Figura 8 – Serviços Azure – Azure Synapse Analytics

Fonte: Microsoft Azure (2022)

## 1.6 Serviços DevOps e Smart Cities

O termo "DevOps" é uma combinação das palavras "desenvolvimento" e "operações". Trata-se de uma abordagem na Engenharia de Software destinada a unir os mundos do desenvolvimento (Dev) e das operações (Ops) de software. A essência da filosofia DevOps reside na promoção intensiva da automação e do monitoramento em todas as etapas da criação de software. Isso abrange desde a integração, testes, liberação, implantação, até a gestão da infraestrutura. A visão de DevOps é proporcionar ciclos de desenvolvimento mais curtos, acelerar a frequência de implantações e assegurar lançamentos mais estáveis, tudo isso alinhado estreitamente com os objetivos estratégicos da empresa. Empresas que lançam atualizações de software regularmente podem se beneficiar imensamente da abordagem DevOps. Por exemplo, o Flickr adotou práticas de DevOps para atender a uma demanda específica: realizar até dez implantações diárias. Esse ritmo acelerado de implantações é ainda mais acentuado em organizações que desenvolvem aplicações diversificadas ou de múltiplas funcionalidades. Esse processo é denominado "integração contínua" (IC) ou "entrega contínua" (EC) e frequentemente se associa à metodologia Lean Startup. A discussão sobre DevOps tem crescido e se solidificado desde 2009, com a formação de grupos de trabalho, associações profissionais e uma vasta produção de conteúdo em blogs e fóruns especializados. A definição de DevOps como uma junção de desenvolvimento e operações sugere uma abordagem mais integrada na produção e entrega de software. Por meio desta união, o foco é não apenas criar software de alta qualidade, mas também garantir que ele seja entregue e mantido com eficiência, otimizando todo o ciclo de vida da aplicação.

O Azure DevOps Services é uma plataforma que encapsula essa visão, fornecendo uma série de ferramentas e serviços para auxiliar equipes de desenvolvimento nesta jornada. Abaixo, alguns pontos-chave:

- **Pipelines**: Estes são fluxos de trabalho automatizados que permitem a integração e entrega contínua (CI/CD). Com eles, as equipes podem automatizar testes e implantações, garantindo que o código seja de alta qualidade e entregue rapidamente.
- **Repositórios e Testes**: Ao integrar os repositórios de código e as ferramentas de teste, é possível garantir que cada commit ou mudança no código seja automaticamente testada. Isso minimiza os bugs que chegam à produção.
- **Monitoramento de Aplicativos**: Ao manter uma vigilância constante sobre como um aplicativo está performando, é mais fácil identificar e resolver problemas antes que eles afetem os usuários.
- **Artefatos de Compilação**: Estes são basicamente os "produtos" do processo de compilação. Eles podem ser armazenados, versionados e implantados conforme necessário.
- **Backlog do Produto**: Este é o lugar onde a equipe pode rastrear e priorizar os itens de trabalho, garantindo que todos estejam alinhados com os objetivos do projeto.
- **Automação e Integração**: Uma das grandes vantagens do Azure DevOps é a capacidade de integrar uma variedade de ferramentas, tanto da Microsoft quanto de terceiros. Isso significa que as equipes não estão presas a uma única solução e podem escolher as ferramentas que melhor atendem às suas necessidades.
- **Integração Nativa com o Azure**: O fato de o Azure DevOps estar fortemente integrado ao Azure significa que as equipes podem aproveitar todos os serviços e recursos do Azure, tornando as implantações mais consistentes e escaláveis. Resumindo, o Azure DevOps Services é mais do que apenas uma ferramenta
- é uma solução completa que aborda os desafios modernos de desenvolvimento de software, permitindo que as equipes trabalhem de maneira mais eficiente e eficaz.

Alguns dos principais serviços do DevOps disponíveis com o Azure são **Azure** **DevOps Services** e **Azure DevTest Labs**.

Figura 9 – Serviços Azure – DevOps

Fonte: Microsoft Azure (2020)

## IOT – Internet das Coisas

As pessoas são capazes de acessar mais informações do que em qualquer momento da história anterior. Começou com PDAs (assistentes digitais pessoais) e, então, se transformou em smartphones. Agora, há relógios inteligentes, termostatos inteligentes e até mesmo refrigeradores inteligentes. Computadores pessoais costumavam ser a regra. Agora, a Internet permite que qualquer item que tenha funcionalidade online acesse informações valiosas. Essa capacidade dos dispositivos de coletar e retransmitir informações para análise de dados é conhecida como a IoT (Internet das Coisas). Há vários serviços que podem auxiliar e conduzir soluções de ponta a ponta para IoT no Azure.

Figura 10 – Serviços Azure – IoT

Fonte: Microsoft Azure (2020)

## Big Data

Os dados vêm em todos os formatos e tamanhos. Quando falamos sobre Big Data, estamos nos referindo a grandes volumes de dados. Dados de sistemas de clima, sistemas de comunicação, pesquisa genômica, plataformas de geração de imagens e muitos outros cenários produzem centenas de *gigabytes* de dados.

Essa quantidade de dados torna difícil analisar e tomar decisões. O volume, geralmente, é tão grande que formas tradicionais de processamento e análise não são mais apropriadas. Tecnologias de cluster de software livre foram desenvolvidas para lidar com esses grandes conjuntos de dados. O Microsoft Azure dá suporte a uma ampla gama de tecnologias e serviços para fornecer soluções de análises e Big Data.

Figura 11 – Serviços Azure – Big Data

Fonte: Microsoft Azure (2020)

## Inteligência Artificial

No contexto de computação em nuvem, baseia-se em uma ampla gama de serviços, cujo núcleo é o **Machine Learning**. Machine Learning é uma técnica de Ciência de Dados que permite que os computadores usem os dados existentes para prever futuros comportamentos, resultados e tendências. Usando o aprendizado de máquina, os computadores aprendem sem serem explicitamente programados. As estimativas ou previsões de aprendizado de máquina podem tornar aplicativos e dispositivos mais inteligentes. Por exemplo, quando você faz compras online, o aprendizado de máquina ajuda a recomendar outros produtos que podem lhe

agradar com base no que você já comprou. Ou, ao passar seu cartão de crédito, o aprendizado de máquina compara a transação com um banco de dados de transações e ajuda a detectar fraudes. E, quando o aspirador de pó robô aspira uma sala, o aprendizado de máquina ajuda a decidir se o trabalho está concluído. Estes são alguns dos tipos de serviço do **Machine Learning** e de **Inteligência** **Artificial** mais comuns no Azure:

Figura 12 – Serviços Azure – Inteligência Artificial

Fonte: Microsoft Azure (2020)

## 1.7 Application Programming Interface (API)

**API** corresponde às palavras em inglês “***Application Programming* Interface**”. No português, “Interface de Programação de Aplicações”. APIs são uma forma de **integrar sistemas,** possibilitando benefícios, como a segurança dos dados, facilidade no intercâmbio entre informações com diferentes linguagens de programação e a monetização de acessos. Vamos nos aprofundar mais para entendermos melhor **o** **que é API**. Falaremos sobre os benefícios e os exemplos de aplicação e contaremos uma breve história do nascimento desta tecnologia.

As APIs são um tipo de “**ponte**” que conecta aplicações, podendo ser utilizadas para os mais variados tipos de negócio, por empresas de diversos nichos de mercado ou tamanho, conforme veremos melhor ao longo de nosso post. A maioria das pessoas não sabe **o que é uma API,** porque elas são invisíveis ao usuário comum, que enxerga apenas a interface dos softwares e aplicativos. No entanto, os profissionais de programação conhecem por dentro essa tecnologia que é resultado da evolução de diversos sistemas e ferramentas. Aplicativos e softwares de

diversos tipos são apenas passíveis de construção por meio dos padrões e especificações disponibilizados pelas APIs. As APIs integram sistemas que possuem linguagens totalmente distintas de maneira ágil e segura. Em outras formas de integração de sistemas, o profissional que realiza o trabalho precisa, muitas vezes, instalar recursos compatíveis com o sistema no qual se busca efetuar a integração, gerando um grande trabalho e, consequentemente, atraso na geração de negócios e processos produtivos de uma companhia.

Figura 13 – Conexões API

Fonte: Vertigo (2020)

O uso das APIs proporciona aos desenvolvedores de softwares e aplicativos conectar tecnologias heterogêneas, como diferentes bancos de dados, por exemplo. Além disso, é possível fazer com que funcionalidades e ferramentas específicas de determinados aplicativos sejam utilizadas em outros, sem que isso cause qualquer dificuldade, conforme veremos no tópico a seguir.

Os *serviços cognitivos* são um conjunto de produtos fortemente relacionados. São APIs pré-criadas que você pode usar em seus aplicativos para resolver problemas complexos.

Figura 14 – Serviços Azure – API

Fonte: Microsoft Azure (2020)

## 2 CONSTRUINDO CLOUD COM AZURE

Como profissional de tecnologia, provavelmente, você tem experiência em uma área específica. Talvez você seja administrador de armazenamento, especialista em virtualização ou esteja concentrado nas mais recentes práticas de segurança. Se você é aluno, talvez ainda esteja explorando o que mais lhe interessa. Independentemente da função, a maioria das pessoas começa a usar a nuvem criando uma máquina virtual. Aqui, você vai implantar uma máquina virtual. Há muitas maneiras de criar uma máquina virtual no Azure. Aqui, você vai criar uma máquina virtual do Windows ou Linux usando um terminal interativo chamado Cloud Shell. Se você trabalha no terminal diariamente, sabe que esta, geralmente, é a maneira mais rápida de fazer o trabalho.

## 2.1 Configurando Conta Azure

Uma assinatura fornece acesso autenticado e autorizado aos produtos e serviços do Azure. Temos várias opções para assinar com a Microsoft Azure: assinatura com o pagamento conforme o uso, avaliação gratuita etc. Para se registrar, inicialmente, acesse o link para a página inicial do Azure <[https://azure.microsoft.com/pt-br/free/students](https://azure.microsoft.com/pt-br/free/students)> e clique no botão Início gratuito.

Figura 15 – Criando conta

Fonte: Microsoft Azure (2022)

Em parceira com a Microsoft, o aluno FIAP On consegue criar uma conta de estudante por um período de 1 ano com um saldo inicial de US$ 100. Além disso, não é necessário informar um cartão de crédito. De posse desta conta e do saldo, uma assinatura é criada, sendo possível usufruir de centenas de produtos oferecidos no portal do Azure. Insira seu e-mail da FIAP e pressione o botão Avançar.

Figura 16 – Inserindo e-mail

Fonte: Elaborado pelo autor (2022)

O próximo passo será informar a sua senha-padrão de acesso aos serviços oferecidos pela FIAP (Teams, FIAP etc.). Insira a mesma senha e pressione o botão Entrar.

Figura 17 – Inserindo senha

Fonte: Elaborado pelo autor (2022)

Com o usuário FIAP e a senha validados, a plataforma solicitará a autenticidade desta conexão que será feita na plataforma. Informe o País e o número completo com DDD de seu celular. Depois, pressione o botão Enviar SMS para mim. Caso sua opção seja Telefonar para mim, siga os procedimentos conforme solicitado. Em nosso exemplo prático, solicitamos receber um SMS com o código de verificação.

Figura 18 – Verificando identidade

Fonte: Elaborado pelo autor (2022)

De posse do código de verificação, informe seu número de telefone + DDD e também inclua o código de verificação. Em nosso exemplo, o número gerado foi 2702841. Após realizar o preenchimento, pressione o botão Verificar código.

Figura 19 – Informando o código verificador

Fonte: Elaborado pelo autor (2022)

Além das informações fornecidas, é necessário detalhar um pouco mais a origem e o contato desta nova conta. Outras informações, como País, primeiro nome, sobrenome, e-mail, telefone + DDD, são requisitados. Preencha estas informações.

Figura 20 – Informando perfil

Fonte: Elaborado pelo autor (2022)

Complementando as informações fornecidas, informe o seu endereço completo (Estado, Cidade, Bairro e Logradouro) e o número do CEP. Essas informações são importantes e devem ser digitadas de forma fidedigna. Conclua o cadastro aceitando sob os Termos do Contrato do Cliente e da Política de Privacidade. Depois, pressione o botão Inscreva-se.

Figura 21 – Complementando perfil e aceite dos termos

Fonte: Elaborado pelo autor (2022)

Agora temos um usuário com senha de acesso na plataforma em nuvem Microsoft Azure. Veja que a imagem abaixo apresenta a tela de Get started da ferramenta. A sugestão que damos a você é que invista algumas horas de seu precioso tempo para compreender como criar e disponibilizar serviços de negócio utilizando tecnologia, com as boas práticas. Seja bem-vindo(a) ao Mundo da Cloud Computing!

Figura 22 – Get started – Azure

Fonte: Microsoft Azure (2022)

Para acessar o Portal do Azure, clique no link **Página Inicial** no canto superior esquerdo da tela.

Figura 23 – Portal inicial da Azure

Fonte: Microsoft Azure (2022)

## 2.2 Subindo instâncias Microsoft Azure

Atualmente, a Microsoft Azure possui um nível gratuito de serviços que permite obter experiência prática com a plataforma, os produtos e os serviços da Azure. Depois de acessar o site da Microsoft Azure e realizar o cadastro de sua conta, vamos criar instâncias e mostrar as possíveis configurações que podemos fazer.

Ö Se preferir, use esse endereço: [https://portal.azure.com](https://portal.azure.com).

Figura 24 – Serviços disponíveis no portal

Fonte: Elaborado pelo autor (2021)

Logo em seguida, clique na opção Máquinas Virtuais, como mostrado na figura a seguir:

Figura 25 – Escolha da opção Máquinas Virtuais

Fonte: Elaborado pelo autor (2021)

Em seguida, selecione a opção **+Criar** e, depois, em **Máquina virtual do** **Azure**, como exibido na figura, e siga as próximas etapas.

Figura 26 – Virtual Machine – Criação

Fonte: Elaborado pelo autor (2022)

Após isso, você pode criar sua máquina virtual e definir os valores em destaque, como ilustrado na figura e explicado na sequência. Na aba Básico: informe as propriedades a seguir.

Figura 27 – Definição da Máquina Virtual

Fonte: Elaborado pelo autor (2021)

Detalhes de definição do projeto da Máquina Virtual:

1. Crie um novo grupo de recursos para que seja possível definir um conjunto
de recursos que compartilham, por exemplo, políticas em comum. Para executar esta tarefa, clique na opção: **Criar novo**.

2. Defina o nome da máquina virtual, ou seja, sua identificação.
3. Selecione a localização para sua máquina virtual (Data Center físico).
4. Escolha a opção de redundância da infra necessária.
5. Escolha o tipo de segurança que será aplicada à sua VM.
6. Escolha a imagem da sua VM, isto é, aplicações e sistema operacional da
sua máquina virtual.

7. Selecione o tamanho da sua máquina virtual. Lembre-se que esse tamanho
deve suportar a carga de trabalho quando em execução e que influencia diretamente no preço.

8. Defina o nome do usuário administrador da VM e crie uma senha forte.
9. Deixe a porta 3389 aberta, padrão do protocolo RDP do Windows (sistema
operacional escolhido para este exemplo).

## Na aba Discos:

As máquinas virtuais do Azure têm um disco de sistema operacional e um disco temporário para armazenamento de curto prazo. É possível anexar mais discos de dados. O tamanho da VM determina o tipo de armazenamento que pode ser usado e o número de discos de dados permitidos. Deixe o tipo de disco como **HDD Standard** e, se desejar incluir mais discos, clique em **Criar e anexar um novo disco.**

Figura 28 – Opções de disco

Fonte: Elaborado pelo autor (2022)

## Na aba Rede:

Uma rede virtual funciona da mesma forma que uma rede física. Defina a conectividade de rede da Máquina Virtual determinando as configurações do adaptador de rede. Você pode controlar as portas e a conectividade de entrada e saída com as regras de grupo de segurança ou usar uma solução de balanceamento de carga existente.

Figura 29 – Opções de rede

Fonte: Elaborado pelo autor (2022)

## Na aba Gerenciamento:

Nesta parte, você pode configurar as opções de gerenciamento e monitoramento da VM. O Microsoft Defender for Cloud oferece um gerenciamento de segurança unificado e proteção avançada contra ameaças em cargas de trabalho de nuvem híbrida. Dentre as opções, destaco a boa prática de deixar o desligamento automático da VM, assim garantimos a economia dos nossos créditos caso esqueça de desligá-la.

Figura 30 – Opções de gerenciamento

Fonte: Elaborado pelo autor (2022)

Clique na opção **Revisar + criar**, como mostrado na figura a seguir, na qual serão apresentados os Detalhes do produto. Leia os termos e, em seguida, faça a revisão. Estando tudo OK, clique no botão Criar.

Figura 31 – Revisão das configurações da máquina virtual

Fonte: Elaborado pelo autor (2022)

Aguarde alguns instantes para que a implantação seja finalizada. Depois de criada toda a estrutura, chegou a hora de acessarmos nossa máquina virtual:

Ö Vá até o Azure Portal, como ilustrado na figura a seguir e clique no nome **Microsoft Azure**, no topo da página. Em seguida, visualize os recursos recentes, como também ilustrado, item 2. Clique no nome do seu servidor.

Figura 32 – Acesso à máquina virtual

Fonte: Elaborado pelo autor (2022)

Sua máquina virtual pode ser acessada, como mostrado na figura a seguir, por meio das opções: **Conectar** e, em seguida, **RDP**.

Figura 33 – Acesso à máquina virtual

Fonte: Elaborado pelo autor (2021)

Após realizar estas etapas, você, finalmente, estará pronto para acessar diretamente sua máquina via RDP, com os acessos exatamente como foram criados por você por meio dos serviços de Microsoft Azure.

Figura 34 – Informações para acesso à máquina virtual criada

Fonte: Elaborado pelo autor (2022)

A partir deste momento, baixe o arquivo RDP (Remote Desktop Protocol) e execute-o de seu computador (duplo clique no arquivo baixado). Quando solicitado, insira as credenciais definidas anteriormente.

Caso tenha Mac, você poderá executar este arquivo através do App: Microsoft Remote Desktop, gratuito e baixado pela App Store.

Figura 35 – Microsoft Remote Desktop

Fonte: Elaborado pelo autor (2022)

## 2.3 Azure Cloud Shell

O Azure Cloud Shell é uma experiência de linha de comando baseada em navegador para gerenciamento e desenvolvimento de recursos do Azure. Pense no Cloud Shell como um console interativo que é executado na nuvem. O Cloud Shell fornece duas experiências para escolher: Bash e PowerShell. Ambos incluem acesso à CLI do Azure, a interface da linha de comando do Azure.

Você pode usar qualquer interface de gerenciamento do Azure, incluindo o portal do Azure, a CLI do Azure e o Azure PowerShell, para gerenciar qualquer tipo de recurso. Para fins de aprendizado, aqui você usará a CLI do Azure para criar e gerenciar uma VM do Linux.

Você vai precisar criar uma conta de armazenamento para seus acessos neste ambiente ou usar uma existente. Como mostrado na figura a seguir, a opção Cloud Shell está na barra de ferramentas no topo da página. Clique no ícone da Cloud Shell e crie sua conta de armazenamento.

Figura 36 – Acesso ao Cloud Shell

Fonte: Elaborado pelo autor (2022)

Escolha o interpretador Bash para realizar os procedimentos a seguir.

Figura 37 – Terminal Bash – Cloud Shell

Fonte: Elaborado pelo autor (2022)

## 2.4 Criando recursos no Azure

Normalmente, a primeira coisa a fazer é criar um ***grupo de recursos*** para armazenar tudo o que precisamos criar para poder administrar todas as VMs, discos, adaptadores de rede e outros elementos que compõem a solução como uma unidade. Podemos usar a **CLI** do Azure para criar um grupo de recursos com o comando **az group create**. É necessário um**--name** para fornecer a ele um nome exclusivo

em nossa assinatura e um**--location** para informar ao Azure em qual área do mundo desejamos que os recursos estejam localizados por padrão. A linha de comando utilizada é:

az group create --name vm-grupo --location brazilsouth

Figura 38 – Criação de um grupo

Fonte: Elaborado pelo autor (2021)

Neste exemplo, criamos um grupo chamado vm-grupo com localização no Brasil. Opção: **brazilsouth**, para o Brasil.

## 2.5 Criando uma máquina virtual

Crie uma máquina virtual usando o comando **az vm create**. O exemplo mostrado na figura a seguir cria uma VM chamada **LinuxVM**. O exemplo usa **adminfiap** como nome de usuário com nível de administrador e **Adminfiap@123** como senha de administrador. **Importante:** altere esses valores para algo apropriado e seguro para o seu ambiente de trabalho.

Figura 39 – Conectando na instância criada

Fonte: Elaborado pelo autor (2021)

## Os comandos utilizados são:

az vm create \ --resource-group "vm-grupo" \ --name "LinuxVM" \ --image "UbuntuLTS" \ --admin-username "adminfiap" \ --admin-password "AdminFiap@123" \ --location brazilsouth

Aguarde até que a máquina virtual seja finalizada. Fique certo que levará menos de 5 minutos. Compare isso com o tempo necessário para comprar, montar, colocar no rack e configurar um sistema em seu Data Center. É uma grande diferença. Enquanto você aguarda, vamos examinar o comando que acabou de ser executado.

- A VM é chamada **LinuxVM**. Este nome identifica a máquina virtual **no Azure** e se torna o **nome do host** ou o **nome do computador interno da** **máquina virtual**.
- O grupo de recursos ou o contêiner lógico da VM é **vm-grupo**.
- **UbuntuLTS** especifica a imagem da **máquina virtual** da distribuição Linux utilizada.
- O nome de usuário e a senha permitem que você se conecte à máquina virtual posteriormente.

Figura 40 – Finalização da máquina virtual

Fonte: Elaborado pelo autor (2021)
 Por padrão, o Azure atribui um endereço IP público à sua máquina virtual. Você
pode configurar uma máquina virtual para ser acessível pela Internet ou somente pela rede interna.

**DICA:** Embora você tenha tudo o que precisa para se conectar diretamente à sua máquina virtual, não faça isso ainda. Na próxima unidade, você verá uma maneira de se conectar à máquina virtual para fazer alterações em sua configuração.

## 2.5.1 Validando funcionamento

O comando **az vm create** teve êxito, mas vamos verificar se sua máquina virtual está em execução. Execute o seguinte comando **az vm get-instance-view** para verificar se a máquina virtual foi criada com êxito e está em execução.

az vm get-instance-view --name "LinuxVM" --resource-group "vm-grupo" -- output table.

Figura 41 – Validação da máquina virtual

Fonte: Elaborado pelo autor (2021)

Com base no IP público de sua VM, utilize o protocolo **ssh** em seu terminal para realizar a conexão com sua máquina virtual.

Sintaxe:

ssh <usuário>@<ip>

Em nosso exemplo: ssh adminfiap@20.226.83.38

* Verifique o IP da sua VM com o comando: az vm list-ip-addresses --resource-group "vm-grupo" --name "LinuxVM"
Figura 42 – Conexão da máquina virtual via SSH

Fonte: Elaborado pelo autor (2022)

Figura 43 – Conexão da máquina virtual via SSH

Fonte: Elaborado pelo autor (2022)
 Para finalizar, você pode parar sua máquina virtual (não irá desligar). Para isso,
utilize a seguinte linha de comando, conforme ilustrado na figura a seguir: az vm stop -g vm-grupo -n LinuxVM

Figura 44 – Parando a máquina virtual

Fonte: Elaborado pelo autor (2021)

Para desalocar sua VM, isto é, desligá-la: az vm **deallocate**-g vm-grupo -n LinuxVM

## 2.6 Smart Cities conectadas ao Azure

## 2.6.1 Transporte e mobilidade

Aplique a IoT a cenários que vão desde a energia e a agricultura até o fornecimento de eficiência e transmissões de energia mais verde com preços mais baixos para os clientes. Conecte infraestruturas para controlar melhor o tráfego, tornar os sistemas de emergência mais eficientes e reduzir os tempos de resposta da Polícia e das equipes de emergências médicas. Melhore a eficiência dos serviços públicos, de reparos na iluminação de rua e manutenção de semáforos e otimização das rotas de caminhões de lixo. Conecte dispositivos e sistemas prediais para proporcionar operação e controle mais eficientes aos proprietários, operadores e moradores de edifícios.

Figura 45 – Smart Cities

Fonte: Elaborado pelo autor (2021)

Uma das vantagens de trabalhar com Azure é que o usuário recebe ao menos quatro vantagens criando edifícios inteligentes usando Microsoft IoT.

## Melhore a eficiência de sistema em todos os edifícios

Reduza custos administrativos, de manutenção e de serviços públicos conhecendo os dados que você coleta para criar novas eficiências, por exemplo, com o desligamento automático do aquecimento em salas não utilizadas. **Aumente a produtividade e a satisfação dos ocupantes**

Personalize e automatize os recursos do seu edifício, como iluminação, aquecimento e refrigeração, utilização de salas e outros, para criar um ambiente de trabalho mais confortável e produtivo. **Obtenha *insights* práticos e mais controle**

Conecte e integre sistemas distintos e informações de uso em uma exibição central para melhorar a visibilidade de pontos ineficientes e problemas, e para obter *insights* que possibilitem o nível máximo de otimização. **Cause um impacto positivo sobre o planeta**

Promova a eficiência ambiental e retornos maiores, otimizando o uso de recursos como aquecimento e refrigeração, eletricidade, água e outros serviços públicos e sistemas para reduzir o consumo de energia e os custos.

Figura 46 – Vantagens

Fonte: Elaborado pelo autor (2021)

## 2.7 Smart Cities for All

A iniciativa Smart Cities for All foi criada pela G3ict e o World Enabled para tratar da acessibilidade às Tecnologias de Informação e Comunicação (TICs) em Cidades Inteligentes de todo o mundo. Seu propósito é eliminar a divisão digital para pessoas com deficiência e idosos e, para isso, associa-se a organizações e empresas líderes para criar e implantar ferramentas e estratégias necessárias para construir Cidades Inteligentes mais inclusivas. O apoio da **Microsoft** à iniciativa Smart Cities for All se dá em meio a esse contexto e ao objetivo da empresa de fazer com que a tecnologia empodere pessoas com deficiência a conquistar mais no espaço onde vivem e trabalham. O kit de ferramentas contém quatro itens para ajudar as Cidades Inteligentes em todo o mundo a concentrarem-se na acessibilidade às TICs e na inclusão digital de pessoas com deficiência e idosos. Cada uma delas aborda um desafio prioritário identificado por especialistas globais como uma barreira para a inclusão digital deste público-alvo. Uma nova ferramenta – Modelo de Maturidade da Inclusão Digital em Cidades Inteligentes – está em desenvolvimento e vai ajudar as cidades a avaliar o progresso feito da acessibilidade das TICs e inclusão digital numa ampla variedade de funções das cidades. Uma versão Alfa desta ferramenta foi disponibilizada em julho de 2017.

## 2.7.1 Kit de ferramentas

Este kit de ferramentas contém recursos para ajudar Cidades Inteligentes de todo o mundo, dando foco na acessibilidade às TICs e na inclusão digital de pessoas com deficiência e idosos. O kit de ferramentas abrange uma série de organizações e funções relacionadas com Cidades Inteligentes, incluindo gerentes de programas, criadores de políticas, CIOs (Diretores de TI), profissionais de TI, acadêmicos, profissionais de compras, especialistas em acessibilidade, fornecedores de tecnologia para Cidades Inteligentes, desenvolvedores que criam aplicativos e soluções para Cidades Inteligentes, organizações de deficientes e advogados.

## Cidades Inteligentes para todos: divulgando casos para um maior

## comprometimento das cidades com a inclusão digital

Um dos maiores desafios para a criação de Cidades Inteligentes mais inclusivas é conscientizar sobre as deficiências e a acessibilidade às TICs. Esta ferramenta é projetada para ajudar a informar de forma eficaz as vantagens de incorporar acessibilidade às TICs aos serviços digitais de uma cidade. Ela fornece os aspectos comerciais, questões de direitos humanos e os argumentos técnicos para um maior comprometimento com a inclusão digital de pessoas com deficiências. Pode auxiliar na propagação da ideia de que uma Cidade Inteligente deve ser também uma cidade acessível para vários interessados. **Cidades Inteligentes para todos: guia para a implementação de padrões** **prioritários de acessibilidade às TICs** Padrões acessíveis de Tecnologias da Informação e Comunicação (TIC) são a chave para desenvolver uma abordagem mais inclusiva para Cidades Inteligentes. Este guia fornece uma relação dos três principais padrões que definem os critérios de acessibilidade das TICs e apresenta uma lista de verificação, passo a passo, das ações impactantes que as lideranças podem realizar para garantir que a sua cidade esteja consciente desses padrões e efetivamente os utilize. **Cidades Inteligentes para todos: guia para adotar uma política de** **acessibilidade para compra de TICs** Cidades Inteligentes do mundo inteiro têm o privilégio de utilizar o seu considerável poder de compra, de TICs inclusive, para promover os direitos e a inclusão digital de pessoas com deficiências e idosos. Este guia ajuda as cidades a adotarem uma política que exige que as compras de qualquer TIC sejam acessíveis a pessoas com deficiências e idosos. E apresenta um modelo de política de compras e fornece uma lista de verificação, passo a passo, para a sua adoção.

## Cidades Inteligentes para todos: banco de dados de soluções (versão

## Alpha)

Cidades Inteligentes que incorporam a acessibilidade às TICs em seus programas e soluções podem trazer enormes benefícios para os cidadãos com deficiências, idosos e a população como um todo. Esta ferramenta está sendo

desenvolvida para mostrar que os produtos e as soluções existentes podem ser implantados por Cidades Inteligentes para impactar positivamente cidadãos em áreas críticas, como maior autonomia, segurança pública, transporte, emprego, serviços públicos on-line etc. O banco de dados está sendo lançado na versão Alpha, incluindo uma nota de prova de conceito, um roteiro para testes e exemplos das mais de 350 soluções atualmente no BD. Além de um pedido para continuar alimentando o banco de dados à medida que seguimos para a versão Beta.

Figura 47 – Smart Cities for All

Fonte: Smartcities4all.org (2020)

## REFERÊNCIAS

MICROSOFT AZURE. **IoT for Smart Cities:** new partnerships for Azure Maps and Azure Digital Twins. Disponível em: [https://azure.microsoft.com/pt-br/blog/iot-for-](https://azure.microsoft.com/pt-br/blog/iot-for-) smart-cities-new-partnerships-for-azure-maps-and-azure-digital-twins//. Acesso em: 14 ago. 2025. MICROSOFT AZURE. **Introdução ao Azure**. Disponível em: [https://docs.microsoft.com/pt-br/learn/azure/](https://docs.microsoft.com/pt-br/learn/azure/). Acesso em: [https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/using-network-](https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/using-network-) security.html 14 ago. 2025. MICROSOFT AZURE. **Serviços de nuvem principais – Introdução ao Azure**. Disponível em: [https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/using-](https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/using-) network-security.html. Acesso em: 14 ago. 2025. MICROSOFT AZURE. **Smart City**. Disponível em: [https://www.microsoft.com/pt-](https://www.microsoft.com/pt-) br/internet-of-things/smart-city. Acesso em: 14 ago. 2025. MICROSOFT AZURE. **Documentação da CLI (Interface de Linha de Comando) do** **Azure.** Disponível em: [https://docs.microsoft.com/pt-br/cli/azure/](https://docs.microsoft.com/pt-br/cli/azure/). Acesso em: 14 ago.

2025. SMART CITIES FOR ALL. **SC4A Tools overview**. Disponível em: [https://smartcities4all.org/SC4A-Tools-Overview-Portuguese-XT.php](https://smartcities4all.org/SC4A-Tools-Overview-Portuguese-XT.php). Acesso em: 14 ago. 2025. SMART CITIES FOR ALL. **Kit de Ferramentas de Cidades Inteligentes para Todos.** Disponível em: [https://smartcities4all.org/ferramentas-em-portugues/](https://smartcities4all.org/ferramentas-em-portugues/). Acesso em: 14 ago. 2025. VAQUERO, L. M.; RODERO-MERINO, L.; CACERES, J.; LINDNER, M. A. Break in the Clouds: Towards a Cloud Definition. **SIGCOMM Comput. Commun.**, v. 39, n.1, p. 50-55, 2009. VELTE, A. T.; VELTE, J. T.; ELSENPETER, R. **Cloud Computing:** a practical approach. EUA: McGraw-Hill, 2010.