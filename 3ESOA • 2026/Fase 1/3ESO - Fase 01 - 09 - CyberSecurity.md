### CyberSecurity vs. Information Security

## PENSANDO APLICAÇÃO MOBILE

# CYBERSECURITY VS. INFORMATION SECURITY

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 - UAC solicitando permissão para a instalação de software....................... 6

Figura 2 - PDFBewerbungsmappe.exe: *dropper* do GoldenEye............................... 7

Figura 3 - Pilares básicos da Segurança da Informação.......................................... 10

Figura 4 - Curva de tolerância ao risco..................................................................... 13

Figura 5 - Defesa em profundidade........................................................................... 16

Figura 6 - Camadas da defesa em profundidade...................................................... 17

Figura 7 - Conceito da simplicidade.......................................................................... 20

### SUMÁRIO

1 CYBERSECURITY VS INFORMATION SECURITY.............................................. 4
2 PROTEGENDO A INFORMAÇÃO CONTRA AMEAÇAS...................................... 8

2.1 Definição de Segurança da Informação.............................................................. 8
3 INTRODUÇÃO AO ROSI (RETURN ON SECURITY INVESTMENT)................... 11
4 PRINCÍPIOS DA SEGURANÇA DA INFORMAÇÃO ............................................. 14

4.1 Privilégios mínimos (*Least Privilege*) .................................................................. 14
4.2 Defesa em profundidade (*Defense in depth*)...................................................... 15
4.3 Elo mais fraco...................................................................................................... 17
4.4 Ponto de verificação (*check point*)...................................................................... 18
4.5 Segurança por obscuridade (*security by obscurity*)............................................ 19
4.6 Princípio da simplicidade (KISS – Keep It Simple, Stupid)................................. 19
4.7 Segregação de funções (SoD – Separation of Duties)....................................... 21
CONCLUSÃO............................................................................................................ 22
REFERÊNCIAS......................................................................................................... 23

### 1 CYBERSECURITY VS INFORMATION SECURITY

Segurança da Informação e segurança cibernética são a mesma coisa? Em- bora frequentemente usadas como sinônimos, possuem diferenças distintas em seu escopo e enfoque. A **Segurança da Informação** é um conceito mais abrangente que se refere à proteção de todos os tipos de informações, sejam elas digitais, físicas ou em qualquer outro formato, contra acessos não autorizados, uso indevido, divulgação, destruição, modificação ou interrupção. Ela abrange aspectos como confidenciali- dade, integridade e disponibilidade da informação, e inclui medidas organizacionais, legais e técnicas. Em relação à **segurança cibernética,** ela é um subconjunto da segurança da informação, focada especificamente na proteção de sistemas, redes e dados digitais contra-ataques cibernéticos. Envolve práticas e tecnologias voltadas para a preven- ção, detecção e resposta a ameaças digitais, como *malware*, *phishing*, *hacking* e ou- tras formas de cybercrime. O conceito de cibersegurança é muito amplo, mas pode-se dizer que é relativo à preocupação com ferramentas, práticas, conceitos e políticas destinados à **proteção** **da informação** e à identificação e mitigação dos riscos aos quais essa informação possa vir a ser exposta – em última análise –, para que seja garantida a continuidade do negócio. Entretanto, o conceito de proteção, ou seja, de segurança dessa informação, pode não ser tão claro e intuitivo como inicialmente aparenta ser. É procedimento comum em pequenas e, por vezes, até em médias empresas, que a Segurança da Informação seja delegada aos profissionais de TI (em sentido amplo), que nem sempre possuem a visão e a especialização necessária ao trabalho relacionado à Segurança da Informação. Isso leva a resultados inferiores do esperado, a custos geralmente mais elevados do que o planejado e quase sempre com impacto indesejado sobre o negócio. É notório também que, quanto mais seguro for o ambiente, menos operacional – ou, como popularmente descrito, “mais engessado” – será. A Segurança da Infor- mação envolve, entre outros aspectos, a manutenção de **privilégios mínimos**, ou seja, a garantia de que um usuário comum não tenha privilégios suficientes, por

exemplo, para instalar um software, uma vez que esta é claramente uma tarefa admi- nistrativa e, portanto, restrita ao administrador do sistema. Garantindo assim a integri- dade do sistema, impossibilitando, por exemplo, do usuário instalar um software mal- intencionado na máquina corporativa que posteriormente entrará em contato com a rede empresarial, causando assim danos inimagináveis.

Diante disso, no entanto, alguns profissionais com conhecimento limitado em relação à Segurança da Informação poderão afirmar que essa prática produzirá um impacto negativo sobre o negócio. Ao limitar-se a execução até das tarefas mais trivi- ais ao administrador do sistema, a produtividade do usuário final será consideravel- mente prejudicada. O que levará o administrador a priorizar tarefas menores em de- trimento de afazeres mais relevantes a fim de minimizar essa perda de produtividade, conduta também considerada como inadequada. Considerando isso, os defensores de tal argumentação poderiam erronea- mente concluir que, “no fundo, este problema pode ser facilmente resolvido” confe- rindo-se ao usuário privilégios mais elevados (talvez até irrestritos) no sistema. Porém, na verdade, deve-se sempre ter em mente que não se trata simples- mente de conferir privilégios mais elevados ao usuário comum, mas sim de conscien- tizá-lo e impedi-lo de executar ações administrativas, ou quaisquer outras que venham a extrapolar suas reais atribuições – neste caso, a instalação de um software. Nesse contexto, utilizaremos como exemplo uma situação hipotética, porém muito comum: um usuário inicia a instalação de um software baixado da internet e, em determinado momento do processo de instalação, ele se depara com uma mensagem do sistema, semelhante à ilustrada pela figura “UAC solicitando permissão para insta- lação de software”.

Figura 1 - UAC solicitando permissão para a instalação de software

Fonte: Malwarebytes (2017)

Um usuário comum certamente não teria condições de avaliar adequadamente o risco inerente à instalação de um software desconhecido em seu sistema. Geral- mente, em função disso, o usuário autoriza a continuidade da tarefa, clicando no botão “Yes”. Vale ressaltar, também, o conhecido hábito dos usuários comuns de ignorar as mensagens dos sistemas (especialmente em outro idioma), conduta que pode agravar o risco. Neste caso específico do software “PDFBewerbungsmappe.exe” mostrado na figura “UAC solicitando permissão para instalação de software”, um profissional com um olhar mais aguçado em Segurança de Informação faria uma consulta a sites es- pecializados e concluiria que se trata do GoldenEye, *dropper* (inoculador) do Petya/Mischa apresentado na figura “PDFBewerbungsmappe.exe: *dropper* do Golde- nEye”.

Figura 2 - PDFBewerbungsmappe.exe: *dropper* do GoldenEye

Fonte: Malwr (2017)

Mas o que é um *dropper*, produção? Um *dropper* se trata de um software casca, ou seja, algo usado para ocultar o verdadeiro propósito do programa, facilitando assim a ofuscação, e causando confusão nos meios que os antivírus possuem para realizar a detecção de ameaças. Isso facilita o que chamamos de delivery, ou seja, a entrega do real software que queremos que seja instalado na máquina da vítima. Portanto, pode-se afirmar que o uso seguro de um sistema ou de uma rede computacional exige, também, a clara definição dos **papéis e responsabilidades** de seus usuários, em todos os níveis de utilização, e não apenas nos mais altos.

Atividades administrativas, em geral, não devem ser permitidas a usuários co- muns, pois exigem privilégios elevados. A concessão desses privilégios a quem não tem condições de como avaliar de maneira adequada e como utilizá-los de forma se- gura, certamente produzirá alguma situação grave.

### 2 PROTEGENDO A INFORMAÇÃO CONTRA AMEAÇAS

### 2.1 Definição de Segurança da Informação

É comum a equivocada ideia de que a Segurança da Informação se resume a equipamentos e tecnologias, como, por exemplo, *firewalls*, IPSs e proxies, entre ou- tros. E, é claro, falaremos mais sobre eles adiante. Contudo, a Segurança da Informa- ção vai muito além disso. O comportamento do usuário também determina a segu- rança do sistema, conforme estamos vendo em diversos exemplos.

“If you think **technology** can solve your **security problems**, then you don’t un- derstand the problems and you don’t understand the technology.”

### BRUCE SCHNEIER

Entretanto, de acordo com Bruce Schneier, renomado criptógrafo, especialista em Segurança da Informação e autor de várias obras neste segmento, se você pensa que a tecnologia pode resolver seus problemas de segurança, é porque, na verdade, você não entende nem os problemas nem a tecnologia.

Segundo Nakamura e Geus (2002, p. 9, grifos nossos), “[...] a informação é um **ativo que, como qualquer outro ativo importante**, **é essencial para os negócios** **de uma organização** e, consequentemente, necessita ser adequadamente prote- gida”.

Não obstante, ainda é notório que a informação pode existir sob diversas for- mas, como, por exemplo, impressa ou escrita em papel, armazenada eletronicamente e falada. Segundo a norma NBR ISO/IEC 27002 (2005, *apud* Dantas, 2011, p.11), “É a proteção da informação quanto a vários tipos de ameaças, de modo a garantir a con- tinuidade do negócio, minimizar o risco para o negócio, maximizar o retorno sobre o investimento e as oportunidades de negócios”.

A ABNT (2006, grifos nossos) menciona que a segurança da informação é ca- racterizada pela preservação da **disponibilidade**, **integridade** e **confidencialidade** da informação, além de outras propriedades como autenticidade, confiabilidade, não repúdio e responsabilidade sobre a informação. **Confidencialidade da informação significa que esta deverá ser revelada**, ou estar acessível, unicamente aos que tiverem autorização para isso. A **integridade é a propriedade que garante a exatidão e a plenitude da in-** **formação**. Entretanto, não significa que a informação não possa sofrer alterações ao longo de seu ciclo de vida, mas sim que tais alterações devem ser legítimas.

A **disponibilidade é a propriedade da informação de estar disponível e** **acessível, quando necessário**, aos que tiverem a devida autorização para isso. Essa tríade representa os pilares básicos da Segurança da Informação, sendo referenciada, em geral, simplesmente como **CID** (ilustrado na figura “Pilares básicos da Segurança da Informação”). É recorrente em ambientes com baixa maturidade corporativa, carentes de pro- cessos e controles adequados, e repletos de interpretações inadequadas da CID. Considerando, por exemplo, um servidor em que o serviço de compartilha- mento de arquivos (ou qualquer outro) seja mantido em produção em período integral (24x7), independentemente de ser, ou não, requisitado por seus usuários. A princípio, talvez alguns possam acreditar que esse é o conceito de disponibi- lidade, entretanto, observando-se o disposto pela ABNT (2016), conclui-se que, na verdade, a disponibilidade de qualquer serviço só é computada e justificável durante o período em que seus usuários legítimos o requisitarem em conformidade com as Políticas de Segurança da Informação (PSI) da organização. Desse modo, a Segurança da Informação será maior se os serviços forem man- tidos em produção de forma adequada, evitando que sejam desnecessariamente ex- postos (mesmo que somente na rede local). Isso pode ser efetivado, por exemplo, por intermédio de *scripts* que automatizam a inicialização e a parada seletiva de cada serviço, em conformidade com as PSI.

Figura 3 - Pilares básicos da Segurança da Informação

Fonte: Adaptado por Fiap (2020)

A **autenticidade** tem como objetivo determinar a validade da transmissão, da mensagem e de seu remetente, com objetivo de permitir ao destinatário comprovar a origem e a autoria de um documento. O **não repúdio**, por sua vez, visa assegurar que o autor não possa negar a criação e a assinatura do documento eletrônico. Essas propriedades têm se tornando cada vez mais relevantes e evidentes, sendo implementadas por meio de técnicas de certificação e assinatura digitais, além da protocolização eletrônica de documentos.

De maneira simplificada, o certificado digital é a identidade digital da pessoa física ou jurídica no meio eletrônico, tendo como função garantir a **autenticidade**, **confidencialidade**, **integridade** e **não repúdio** das operações realizadas por seu in- termédio. Além disso, assegura a validade jurídica e permite que diversos serviços sejam realizados sem a necessidade da presença física – dessa forma, agilizando processos e reduzindo custos.

### 3 INTRODUÇÃO AO ROSI (RETURN ON SECURITY INVE STMENT)

O conceito de Retorno sobre o Investimento (ROI) aplica-se a todos os investi- mentos, não sendo exceção a Segurança da Informação. De acordo com o programa de trabalho da European Union Agency for Cyber- security (ENISA) em 2012, para estimar quanto deverá ser investido em segurança, os executivos precisam saber quanto a falta dela poderá custar ao negócio, e quais soluções são mais economicamente viáveis e satisfatórias. Nesse contexto, existe o **ROSI (Retorno sobre o Investimento em Segurança** **da Informação)**, cujo cálculo poderá responder a questões financeiras essenciais, como: A organização está pagando excessivamente por segurança? Quanto a falta de segurança poderá impactar (financeiramente) a produtividade? Quando os investi- mentos em segurança são suficientes? Essa prática ou esse dispositivo de segurança traz, efetivamente, benefícios? Entretanto, é necessário ressaltar que a abordagem financeira tradicional apli- cável ao cálculo do ROI não é apropriada para avaliar iniciativas relacionadas à Se- gurança da Informação, uma vez que **investimentos realizados em Segurança da** **Informação geralmente não têm como resultado ou objetivo a obtenção de lucro,** **estando mais relacionados à prevenção de perdas**. É por essa razão que a importância de tais investimentos, por vezes, não é percebida e devidamente mensurada. Investimentos em Segurança da Informação são como investir em boas rodas e pastilhas de freio para um automóvel: em condi- ções normais, as vantagens são imperceptíveis, mas, no caso de um incidente, sua ausência certamente será percebida. Em outras palavras, é esperado que os investimentos direcionados à Segu- rança da Informação minimizem os riscos aos quais os ativos da organização possam vir a ser expostos, e não a obtenção de benefícios particularmente financeiros, ou seja, nesses termos, a avaliação quantitativa do ROSI é feita calculando quanto de perda para o negócio tais investimentos poderão evitar.

Para entendermos melhor essa comparação, imagine um bom sistema de an- tivírus, firewall, VPN e qualquer outro dispositivo que uma empresa possa implementar para melhorar a segurança em seu ambiente de trabalho, sem todas essas

ferramentas, João, nosso colaborador fictício, conseguiria entregar suas tarefas no mesmo tempo que faz possuindo todas elas, porém sem as ferramentas e sob ataque, nosso colaborador João seria diretamente impactado, perdendo o relatório de vendas mensal por completo pois a máquina foi sequestrada digitalmente. Nessas situações hipotéticas, podemos perceber a real necessidade do inves- timento. Como comentado anteriormente, em dias normais, não notaríamos as ferra- mentas, mas em sua falta, com todo o trabalho do mês perdido, percebemos o real investimento necessário. A figura “Curva de tolerância ao risco” representa a curva característica (gené- rica) de mitigação dos riscos relacionados à Segurança da Informação em razão dos investimentos recebidos. Com base no perfil dessa curva, é possível observar que investimentos reduzi- dos em Segurança da Informação agravam consideravelmente o risco, podendo tam- bém potencializar o impacto sobre o negócio produzido por eventuais incidentes de segurança. É importante salientar que esse impacto, normalmente, vai além das perdas financeiras diretas, ocasionando também desgaste da imagem corporativa e da repu- tação da empresa. Observando o outro extremo da curva, é possível notar que, a partir de deter- minado ponto, os riscos não poderão mais ser mitigados, independentemente dos in- vestimentos realizados em Segurança da Informação. Isso torna evidente a necessi- dade de determinação do ponto de equilíbrio entre risco e investimento (em Segu- rança da Informação), tendo como referência as necessidades e os objetivos de ne- gócio.

Figura 4 - Curva de tolerância ao risco

Fonte: Elaborado pelo autor (2017)

### 4 PRINCÍPIOS DA SEGURANÇA DA INFORMAÇÃO

Diferentes técnicas e princípios deverão ser combinados para compor soluções adequadas e abrangentes, capazes de mitigar riscos e reforçar a Segurança da Infor- mação.

O Sistema de Administração dos Recursos de Tecnologia da Informação (SISP), do Poder Executivo Federal, entre outras reconhecidas instituições, coloca como estratégias fundamentais para a proteção da Segurança da Informação:

### 4.1 Privilégios mínimos (Least Privilege)

Os usuários deverão ter seus privilégios para uso dos recursos informáticos limitados ao mínimo necessário para o pleno desempenho de suas funções, evitando, dessa maneira, uma exposição desnecessária a riscos, como, por exemplo, a instala- ção de códigos maliciosos, conforme anteriormente discutido. Simplificadamente, privilégios remetem às ações que o usuário pode executar em um sistema, como, por exemplo, ajustar o horário, configurar a placa de rede ou instalar/desinstalar um aplicativo. Não deve ser confundido com permissões, as quais referem-se ao tipo de acesso ao recurso, como, por exemplo, permissão para abertura de um arquivo para leitura, abertura de um arquivo para escrita (edição) ou, ainda, a criação de um arquivo em um diretório. O US-CERT acrescenta que a concessão de privilégios excessivos a um usu- ário pode permitir que ele obtenha ou altere informações de maneira indesejada, mesmo que seja de modo involuntário. Logo, a cuidadosa delegação de privilégios poderá contribuir expressivamente para impedir que condutas impróprias ou inade- quadas venham a comprometer algum dos pilares da Segurança da Informação e, ainda, para a redução dos riscos para o negócio.

### 4.2 Defesa em profundidade (Defense in depth)

A defesa em profundidade pode ser entendida como a implementação de um sistema defensivo **na forma de camadas**, no qual diferentes mecanismos de proteção se complementam, ampliando a abrangência e a efetividade desse sistema como um todo.

Considere como exemplo de defesa em profundidade a topologia ilustrada na figura “Defesa em profundidade”, em que um Gerenciamento Unificado de Ameaças (UTM, do inglês Unified Threat Management) é empregado para a proteção da borda entre a rede confiável (LAN) e a rede não confiável (internet).

Apesar de ele ser capaz de inspecionar e disciplinar adequadamente o tráfego entre as duas redes, não é capaz de detectar ou proteger os *hosts* da rede local contra um ataque interno, como, por exemplo, um ataque de força bruta desferido por um usuário mal-intencionado contra um servidor interno.

Diversos ataques mais modernos são pensados justamente de dentro para fora, assim o atacante pode evitar ferramentas que filtram como o UTM, evitando o ataque. Porém, quando os computadores são colocados na rede interna, eles são frequentemente considerados seguros para a infraestrutura, e isso significa que as ferramentas podem não estar preparadas para lidar com ameaças internas.

Figura 5 - Defesa em profundidade

Fonte: Elaborado pelo autor (2017)

Talvez você tenha pensado que proteger a infraestrutura de ataques internos é uma medida desnecessária, pois é mais intuitivo pensar que os atacantes mal-inten- cionados são externos e estão na internet organizados em grupos extremistas. Mas saiba que o número de ataques oriundos de *hosts* internos é grande e está crescendo. O estudo “*The Ponemon Institute 2018 Cost of Insider Threats*” indica que os inciden- tes gerados em razão de um colaborador desavisado – que comete um erro humano – ou de um descontente com a empresa – que deseja realmente provocar danos – geram um custo médio de US$ 513 mil, podendo causar à empresa prejuízos de US$ 8,76 milhões ao ano (EKRAN, 2019). É importante ressaltar que esses números po- dem ser subestimados, visto que a maioria dos ataques internos não são reportados, pois são vistos como má publicidade para a organização.

Sabemos que alguns pensadores do meio da mídia não acreditam em má pu- blicidade, mas se tratando de um banco ou qualquer empresa que detém dinheiro ou dados pessoais, divulgar um ataque interno abala a reputação perante o mercado e seus consumidores.

Ainda na figura “Defesa em profundidade”, é possível observar que o UTM constitui a segunda linha de defesa do perímetro, sendo a primeira consistida pelo *choke router*, que tem como função promover a filtragem inicial dos pacotes que en- tram e/ou saem da rede. O UTM complementa com uma inspeção mais profunda que amplia a superfície de proteção geral do sistema, implementando mecanismos de de- fesa adicionais, como sistemas de prevenção de intrusão (IPS), filtragem de conteúdo, entre outros. A figura “Camadas da defesa em profundidade” representa o modelo conceitual da defesa em profundidade e suas camadas.

Figura 6 - Camadas da defesa em profundidade

Fonte: ISSA Brasil – CNASI (2013)

### 4.3 Elo mais fraco

Os profissionais de Segurança da Informação geralmente a consideram como um encadeamento de estratégias e, por isso, tão forte quanto seu elo mais fraco. Uma vez que atacantes certamente procurarão identificar e explorar os pontos mais vulne- ráveis dos sistemas de proteção, a fim de superá-los.

Trazendo novamente como referência a topologia representada na figura “De- fesa em profundidade”, considere agora que o servidor interno precisa ser acessado com segurança também a partir da rede não confiável (internet). Entre outras soluções possíveis, uma das mais simples e econômicas recai so- bre a implementação de uma VPN, que é também uma funcionalidade do próprio UTM, com mecanismos de autenticação adequados, como, por exemplo, o uso de creden- cial forte, na qual nem o nome de usuário nem a respectiva senha sejam de fácil de- dução. Aliando-se a uma credencial forte mecanismos de defesa complementares, como, por exemplo, o bloqueio da credencial utilizada após um determinado número de tentativas de acesso malsucedido, é mais provável que, para a obtenção das cre- denciais do usuário, um atacante venha a recorrer a técnicas de Engenharia Social, ao invés de ataques diretos ao serviço (por exemplo, dicionário ou força bruta).

Mas calma, você ainda não entendeu o que é uma VPN? Uma VPN é um sof- tware que estabelece uma conexão segura entre um cliente e um servidor, permitindo que qualquer usuário, independentemente de sua localização, acesse o servidor da empresa de maneira segura e criptografada. Esse processo é conhecido como tune- lamento de rede. Posteriormente, vamos aprofundar no assunto.

### 4.4 Ponto de verificação (check point)

Observando-se a topologia apresentada na figura “Defesa em profundidade”, percebe-se que o conjunto <*choke-router* + UTM> constitui o único ponto para a troca de tráfego entre a rede confiável (LAN) e a rede não confiável (internet). Desse modo, tal conjunto configura o chamado ponto de verificação (*check* *point*), por meio do qual todo o tráfego que adentra ou deixa a rede confiável (LAN), poderá ser adequadamente inspecionado e submetido às políticas de segurança con- figuradas, minimizando a possibilidade de comprometimento de algum dos pilares da Segurança da Informação.

### 4.5 Segurança por obscuridade (security by obscurity)

A segurança por obscuridade remete à dependência do segredo do projeto ou implementação, como forma de garantir sua segurança. De modo geral, isso significa que, mesmo que um sistema ou um de seus com- ponentes apresente vulnerabilidades, sua segurança ainda poderá ser (suposta- mente) mantida, enquanto tais vulnerabilidades não se tornarem conhecidas por ter- ceiros. O OWASP (Open Web Application Security Project) avalia que a defesa por obscuridade é um controle de segurança frágil, e que, na maior parte das vezes, falha quando é o único controle. Isso não ocorre devido ao fato de que manter segredos seja uma má ideia, mas sim porque a segurança de um sistema importante não deve depender da ocultação de seus detalhes, por exemplo, a segurança de um aplicativo não deve recair sobre o segredo de seu código-fonte.

Considerando o sistema operacional Linux que, via de regra, é um *software* *livre* cujo **código-fonte é aberto** e amplamente disponibilizado, entretanto, quando configurado de maneira adequada, é um dos sistemas operacionais mais seguros e robustos disponíveis no mercado. Sua segurança reside no fato de que, se por um lado, vários indivíduos maliciosos terão acesso às fraquezas do software e saberão como explorá-las, por outro, uma quantidade equivalente de profissionais bem-inten- cionados terá acesso às mesmas fraquezas e alertará os desenvolvedores, que as corrigirão, ou ainda, eles mesmos o farão. Viva o código-fonte aberto!

### 4.6 Princípio da simplicidade (KISS – Keep It Simple, Stupid)

O princípio da simplicidade é, por vezes, também referenciado como o “princí- pio do beijo” (KISS). Segundo o OWASP, a superfície de ataque e a simplicidade são intimamente relacionadas, acrescentando ainda que certas práticas da engenharia de software privilegiam abordagens excessivamente complexas, em detrimento do que poderia ser um código relativamente mais simples e direto.

O problema decorre do fato de que a complexidade de um código dificulta seu pleno entendimento e, portanto, ao longo do processo de desenvolvimento, isso po- derá torná-lo vulnerável. Considere, por exemplo, o *script* de um *firewall* (UTM) composto por centenas de linhas. E que um administrador ainda pouco familiarizado com esse *script* precise adicionar regras específicas que permitam uma nova aplicação entrar em produção o mais rapidamente possível. Considerando a complexidade do *script* (também em decorrência de sua exten- são), associada ao tempo insuficiente para seu pleno entendimento, é provável que esse administrador comece a inserir e testar novas regras sem o devido critério, até obter o resultado desejado. Esse comportamento que, embora inicialmente aparente ter resolvido a demanda de maneira adequada, pode, na verdade, estar criando vul- nerabilidades que impactarão os mecanismos de defesa implementados por esse *fire-* *wall* (UTM).

Figura 7 - Conceito da simplicidade

Fonte: Google Imagens (2017)

### 4.7 Segregação de funções (SoD – Separation of Duties)

A **SoD** é um controle clássico para a resolução de conflitos de interesse e pre- venção a fraudes, basicamente, mediante a restrição dos poderes de cada indivíduo e a criação de barreiras, fazendo com que mais de uma pessoa seja necessária para a conclusão de uma tarefa.

O **COBIT4.1** recomenda, no item PO4.11 Segregação de Funções, implemen- tar uma separação de papéis e responsabilidades que reduza a possibilidade de um único indivíduo subverter um processo crítico. A gerência também deve se certificar de que o pessoal esteja executando apenas tarefas autorizadas relevantes aos seus respectivos cargos e posições. Não obstante, também a ISO/IEC 27001:2005 recomenda a segregação de fun- ções (objetivo de controle A.10.1.3), a fim de garantir a operação correta e segura de instalações para o processamento da informação. E como forma de reduzir o risco de acessos não autorizados a um ativo ou, ainda, alguma modificação ou mau uso não intencional. O **OWASP** cita, como exemplo, que um administrador deve ser capaz de inici- alizar e desligar um sistema, ou de implementar uma política de senhas, mas não deve ser capaz de fazer *logon* no sistema como um usuário superprivilegiado e executar ações em nome de outros usuários. Além dos princípios citados, o OWASP oferece ainda outras recomendações, como, por exemplo, a **Redução da Superfície de Ataques**, o que significa que cada funcionalidade adicionada a uma aplicação acrescenta também certo risco à aplicação como um todo, como exemplo, considere que uma determinada aplicação *web* imple- mente um *help online* com função de busca, essa função poderá ser vulnerável a ata- ques de SQL Injection, tornando assim o restante da aplicação que era segura, agora vulnerável.

### CONCLUSÃO

Como aprendemos ao longo do capítulo, a Segurança da Informação vai muito além de equipamentos e tecnologia: **é um conjunto de princípios que deve guiar** **as estratégias corretas** e, por sua vez, a tecnologia deverá dar suporte a tais estra- tégias. Além disso, a Segurança da Informação não se restringe ao Departamento de TI da empresa, ela deve ser um princípio organizacional e uma responsabilidade de todos. Grandes problemas são evitados quando a gestão acompanha de perto o uso das tecnologias e realmente compreende o ROSI. Uma empresa cresce ao entender que um investimento hoje, poderá garantir o seu sucesso amanhã.

### REFERÊNCIAS

ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. NBR ISO/IEC 27001 **Tecnologia da informação-Técnicas de segurança-Requisitos**. Rio de Janeiro,

2006. BRASIL. Tribunal de Contas da União, 4ª edição. Boas práticas em segurança da informação. **Planalto.gov**, 2014. Disponível em: <[http://www4.planalto.gov.br/cgd/assuntos/publicacoes/2511466.pdf](http://www4.planalto.gov.br/cgd/assuntos/publicacoes/2511466.pdf)>. Acesso em: 17 jun. 2025. CERTSIGN. **O que é certificado digital.** Disponível em: <[https://www.certisign.com.br/certificado-digital/o-que-e-certificado-digital](https://www.certisign.com.br/certificado-digital/o-que-e-certificado-digital)>. Acesso em: 17 jun. 2025. DANTAS, Marcus Leal. Segurança da Informação: uma abordagem focada em gestão de Riscos. **Olinda**, 2011. FERNANDES, J. H. C. Gestão da segurança da informação e comunicações. **Planalto.gov**, 2010. Disponível em: <[https://dsic.planalto.gov.br/legislacao/3_Livro_GSIC_UNB.pdf/@@download/file/3_](https://dsic.planalto.gov.br/legislacao/3_Livro_GSIC_UNB.pdf/@@download/file/3_) Livro_GSIC_UNB.pdf>. Acesso em: 17 jun. 2025. INTRODUCTION to return on security investment – helping CERTs assessing the cost of (lack of) security. **Enisa – European Network and Information Security Agency**, dezembro de 2012. Disponível em: <[https://www.enisa.europa.eu/publications/introduction-to-return-on-security-](https://www.enisa.europa.eu/publications/introduction-to-return-on-security-) investment/at_download/fullReport>. Acesso em: 17 jun. 2025. MAGNUSSON, C.; MOLVIDSSON, J.; ZETTERQVIST, S. Value creation and Return On Security Investments (ROSI). **Springer**, 2007. Disponível em: <[https://link.springer.com/content/pdf/10.1007%2F978-0-387-72367-9_3.pdf](https://link.springer.com/content/pdf/10.1007%2F978-0-387-72367-9_3.pdf)>. Acesso em: 17 jun. 2025. MCGUINESS, Todd. Defense in depth. **Sans**, 11 de novembro de 2001. Disponível em: <[https://www.sans.org/reading-room/whitepapers/basics/defense-in-depth-525](https://www.sans.org/reading-room/whitepapers/basics/defense-in-depth-525)>. Acesso em: 17 jun. 2025. MSKRUEGER, Tania. Segurança de informação. **E-gov**, 14 de junho de 2013. Disponível em: <[http://www.egov.ufsc.br/portal/conteudo/segurança-de-informação](http://www.egov.ufsc.br/portal/conteudo/segurança-de-informação)>. Acesso em: 17 jun. 2025. NAKAMURA, E.; GEUS, P. **Segurança de redes em ambientes corporativos**. São Paulo: Berkeley Brasil, 2002. SECURITY by design principles. **Owasp**, 3 de agosto de 2016. Disponível em: <[https://www.owasp.org/index.php/Security_by_Design_Principles](https://www.owasp.org/index.php/Security_by_Design_Principles)>. Acesso em: 17 jun. 2025.

SISP-Segurança da informação e comunicações. **Governo Digital**, [*s.d*.]. Disponível em: <[https://www.gov.br/governodigital/pt-br/sisp](https://www.gov.br/governodigital/pt-br/sisp)>. Acesso em: 17 jun. 2025. SEGURANÇA de informação. **Tjal.jus**. Disponível em: <[http://www4.tjal.jus.br/WebHelp/id_seguranca_da_informacao.htm](http://www4.tjal.jus.br/WebHelp/id_seguranca_da_informacao.htm)>. Acesso em: 17 jun. 2025. SONNENREICH, Wes; ALBANESE, Jason; STOUT, Bruce. Return on security investment (ROSI)-a practical quantitative model. **Journal of Research and practice** **in Information Technology**, v. 38, n. 1, p. 45-56, 2006. STORCHAK, Yana. Insider threat statistics for 2019: facts and figures. **Ekran**, 2019. Disponível em: <[https://www.ekransystem.com/en/blog/insider-threat-statistics-facts-](https://www.ekransystem.com/en/blog/insider-threat-statistics-facts-) and-figures>. Acesso em: 17 jun. 2025.