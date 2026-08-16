AGORA É HORA DE CONSOLIDAR OS CONHECIMENTOS 

# TEXTURA PROFISSIONAL 1

PDF exclusivo para Jessé Marques Mateus - rm559139 jessemateus919@gmail.com 

## 12

## LISTA DE FIGURAS

Figura 1 – Multiple UV Set ....6
Figura 2 – UV organizada ....7
Figura 3 – File ....8
Figura 4 – New Project ....9
Figura 5 – Template ....9
Figura 6 – Modelo ....10
Figura 7 – Document Resolution ....10
Figura 8 – Import Settings ....10
Figura 9 – Unwrap ....11
Figura 10 – Modelo ....12
Figura 11 – Adobe Community ....12
Figura 12 – Materiais ....13
Figura 13 – Plastic Base ....13
Figura 14 – Import Resources ....14
Figura 15 – Import Resources II ....14
Figura 16 – Plastic Base ....15
Figura 17 – Materiais ....15
Figura 18 – Tampa ....16
Figura 19 – Fill ....16
Figura 20 – Textura ....17
Figura 21 – Layers ....17
Figura 22 – Properties Paint ....18
Figura 23 – Alpha ....19
Figura 24 – Alpha II ....19
Figura 25 – Properties ....20
Figura 26 – Alpha III ....21
Figura 27 – Alpha IV ....21
Figura 28 – Layer Texto ....22
Figura 29 – Alpha Fonte ....22
Figura 30 – Configuração material ....23
Figura 31 – Creme ....23
Figura 32 – Material ....24
Figura 33 – Canal de Normal ....24
Figura 34 – Modelo com luz ajustada ....25
Figura 35 – Display Settings ....25
Figura 36 – Kakashi Fall Guys ....27
Figura 37 – Novo projeto ....28
Figura 38 – Novo Projeto - Configurações ....28
Figura 39 – Fonte ....29
Figura 40 – Cor da fonte ....29
Figura 41 – Teste Alpha ....30
Figura 42 – PNG ....31
Figura 43 – Import Resources ....31
Figura 44 – Add Resources ....32
Figura 45 – Tag ....32
Figura 46 – Project ....32
Figura 47 – Arquivo importado ....33 

Figura 48 – Alpha aplicado....33
Figura 49 – Export Textures....34
Figura 50 – Export Textures Janela....34
Figura 51 – Templates....35
Figura 52 – Extensões....35
Figura 53 – Tamanho das texturas....36
Figura 54 – Resolução....36
Figura 55 – Output templates....37
Figura 56 – Maps....37
Figura 57 – List of Exports....38
Figura 58 – List of Exports....38
Figura 59 – List of Exports....39
Figura 60 – Open output directory....39
Figura 61 – Arquivos exportados....39 

## SUMÁRIO

1 TEXTURA PROFISSIONAL 1 .... 5
1.1 Introdução .... 5
1.2 Checando o modelo .... 6
1.3 Criando a textura .... 8
1.4 Criando seu Alpha .... 26
1.5 Exportando as texturas .... 33
CONCLUSÃO .... 40
REFERÊNCIAS .... 41 

## 1 TEXTURA PROFISSIONAL 1

## 1.1 Introdução

Bem-vindo ao fascinante universo da texturização no Substance Painter! Nesta jornada criativa, mergulharemos nas profundezas desta poderosa ferramenta, explorando como ela revoluciona a maneira como artistas digitais e desenvolvedores concebem e aplicam texturas em modelos tridimensionais. A texturização desempenha um papel crucial na criação de ambientes virtuais convincentes e personagens cativantes, e o Substance Painter se destaca como uma plataforma inovadora que redefine os padrões de qualidade e eficiência. 

Nesta introdução, abordaremos desde os conceitos fundamentais até as técnicas avançadas de texturização. Vamos explorar a criação de materiais realistas, a manipulação de camadas, a pintura procedural e as estratégias para alcançar detalhes impressionantes. O Substance Painter oferece uma abordagem intuitiva, baseada em camadas, permitindo que artistas de todos os níveis de experiência expressem sua visão de maneira clara e eficaz. 

Prepare-se para desvendar as possibilidades infinitas que o Substance Painter oferece, capacitando você a transformar sua imaginação em texturas envolventes e visualmente impactantes. Ao longo desta jornada, você descobrirá que esse software se tornou uma ferramenta indispensável no arsenal de qualquer profissional que busque criar experiências visuais memoráveis no vasto campo da arte digital tridimensional. Vamos começar a explorar o emocionante mundo da texturização no Substance Painter! 


Figura 1 – Multiple UV Set Fonte: Elaborado pelo autor (2024)


## 1.2 Checando o modelo

Antes de ir para o Substance Painter com seu próprio modelo, é de extrema importância garantir que algumas coisas estejam certas. 

Primeiro, tudo deve estar dentro de um mesmo “quadrado” de UV, caso contrário, algumas partes do modelo simplesmente não terão textura. Você pode organizar as ilhas de UV manualmente ou utilizar o comando Layout disponível dentro do submenu Modify do UV Editor. 

Lembrando que em alguns contextos temos o conceito do Multiple UV Set, que utiliza múltiplos “espaços” de UV (Figura – Multiple UV Set) para aumentar a resolução do projeto, no entanto, para projetos mais simples como este, não há necessidade. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/ba83e76d4c1dadf0d54bcf88048342f81546b3289490d7ab0c07093d89a620e0.jpg)


Também é relevante que os materiais estejam separados, logo, um material para o “corpo” do creme e outro para a tampa. Essas configurações são essenciais para que o processo no Substance ocorra bem, pois não existe como dividir os materiais dentro da ferramenta, o que implicaria na volta do modelo para o Autodesk Maya e um retrabalho do processo, gerando atrasos e maior investimento de tempo. 

Evite a sobreposição de UVs! Quando uma UV está acima da outra, isso quer dizer que ambas as partes terão a mesma textura, dando um efeito indesejado. UVs sobrepostas passam a impressão de amadorismo e descuido com o processo. 

A densidade de textels em UVs desempenha um papel crucial na criação eficiente de texturas para objetos 3D. A textel density refere-se à distribuição de pixels da textura ao longo das coordenadas UV da malha tridimensional. Manter uma densidade de textels consistente é vital para garantir que a textura seja aplicada de maneira uniforme e detalhada em todo o modelo. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/4f1ef9e6446e1db9e7fdea02c8c9827267b675237922c5007d0ca7a220c791e8.jpg)



Figura 2 – UV organizada Fonte: Elaborado pelo autor (2024)


Ao criar UVs para um objeto 3D, os artistas precisam equilibrar a distribuição de pixels nas áreas do modelo que requerem maior detalhe ou ênfase visual. Isso significa que partes do objeto que exigem mais detalhes, como o rosto de um personagem ou as características importantes de um ambiente, devem ter uma maior densidade de textels nas UVs. Por outro lado, áreas menos importantes ou que não necessitam de muitos detalhes podem ter uma densidade menor. 

Manter uma textel density adequada não apenas assegura uma representação visual equilibrada e precisa, mas também otimiza o uso de recursos, já que áreas menos detalhadas não consomem uma quantidade desnecessária de espaço de textura. Além disso, uma distribuição equitativa de textels contribui para evitar distorções ou problemas de mapeamento de textura, garantindo uma aplicação consistente da textura sobre a superfície do objeto 3D. 

Em resumo, manter os objetos com tamanhos de Checkers (quadrados) parecidos assegura uma boa textel density. 

## 1.3 Criando a textura

Caso os elementos supracitados estejam corretos, você pode ir ao Substance Painter e realizar a criação de um novo arquivo. Vá em File > New. Uma nova janela será aberta e poderemos configurar o nosso projeto. Não utilize a opção File > Open, Substance Painter, o .spp. 

Podemos visualizar uma aba de Template, em que desde o início é possível escolher que tipo de projeto será configurado e exportado. Por exemplo, temos template para Unreal Engine, Unity e o renderizador Arnold, do Autodesk Maya. 

Uma das grandes vantagens e inovações relativas ao Substance Painter é o fato de uma mesma base poder ser utilizada com tantos templates distintos e exportadas como outros tipos de mapas. 


Adobe Substance 3D Painter


![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/d6f34f621d5740726383b840f5fb6cc757525af2e522b4aa15acbf8425de84c8.jpg)



Figura 3 – File



Fonte: Elaborado pelo autor (2024)


![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/3946892161720b955afedbe92590ebfa6c6004a505923dad0569cb3cede60100.jpg)


![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/7811b66c37094a01afd1507275b4f193670081f7595e2e0a9d25ca66af7c6a1f.jpg)



Logo em seguida, no campo File, podemos selecionar o arquivo que será importado. Lembrando que o arquivo deve obrigatoriamente ter a extensão .fbx. ou .obj.


Figura 6 – Modelo Fonte: Elaborado pelo autor (2024) 

Em Document Resolution, podemos escolher em qual resolução o arquivo será trabalhado. Essa informação pode ser mudada a qualquer momento do trabalho, então não se preocupe muito com qual resolução está sendo utilizada nas configurações iniciais. 

Apesar de ser um dado mutável, caso o hardware do seu computador apresente dificuldades em rodar o Substance em resoluções como 2048 ou acima, é sugerido o uso do software na resolução 1024 ou inferior. Hardwares mais modestos podem apenas rodar o Substance em 512 ou menos. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/fb9437f7694bfd31500c93ef599c0e3739b36365fa0b01e923629cae2abe76dc.jpg)



Figura 7 – Document Resolution Fonte: Elaborado pelo autor (2024)


Como uma boa parte dos materiais do Substance trabalham a partir de parâmetros, é possível trabalhar em uma resolução como 1024 e posteriormente exportar a uma resolução de até 4096. 

Import Settings 

Import Cameras 

Auto-unwrap 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/746ac6d5a3435487e627b8c6c8eab65f0d2e0097a8ddbd243825c80d422b4708.jpg)



Figura 8 – Import Settings Fonte: Elaborado pelo autor (2024)


Desmarque as opções de Import Cameras e Auto-unwrap. O Auto-unwrap é uma ferramenta em desenvolvimento que permite a realização de aberturas de UV automáticas, pode ser uma boa maneira de trabalhar com testes de texturas em modelos, mas o resultado ainda não é profissional. Em Options, é possível controlar algumas configurações. 

No momento, nada substitui uma boa abertura de UV realizada previamente no software 3D, mas sugiro que acompanhe as atualizações do Auto-Unwrap nos próximos anos, pois as ferramentas estão dando saltos gigantescos de uma versão para a outra. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/9eda306188fdd95eaa64f8f5ae8ca996a3d9d874c2ea8a15f390c4386bf01f86.jpg)



Figura 9 – Unwrap Fonte: Elaborado pelo autor (2024)


Finalizada as configurações, podemos pressionar Ok e abrir o arquivo para realizar a texturização. 

Por padrão, o Substance não possui muitos materiais plásticos, o que é um convite para buscarmos outros tipos de materiais disponíveis na internet. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/d7ad2c015eece045413abcda826c3cb0c8389efc36eea7aa916de0715c43d443.jpg)



Figura 10 – Modelo Fonte: Elaborado pelo autor (2024)



Para este projeto, iremos acessar o site do Adobe Community a fim de procurarmos novos materiais.


![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/45d2f95a9bca5828b5574aa3bb87fea4d1d89671dff05586cd0bf1765365e179.jpg)



Figura 11 – Adobe Community Fonte: Elaborado pelo autor (2024)


Filtre pelo termo Plastic, você encontrará uma série de materiais de plástico. Sinta-se livre para escolher os materiais que desejar, só mantenha em mente que estamos fazendo a texturização de um produto. 

Por se tratar de um site atualizado pela comunidade, pode ser que alguns materiais não sejam compatíveis ou funcionem plenamente, analise caso a caso. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/8aba4101031fd2b9138f6b45643f1f13b84530f0cd950fec76b3ec4d76005ddc.jpg)



Figura 12 – Materiais Fonte: Elaborado pelo autor (2024)



No meu modelo, vou utilizar o arquivo Plastic Base, então vou baixá-lo.


![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/d535e410863ce98c34015a98878dc2fc6d24240bfc909be60ab06c5866ee3ce7.jpg)



Figura 13 – Plastic Base Fonte: Elaborado pelo autor (2024)


Para importar o recurso, você pode arrastá-lo ou mesmo ir em File > Import Resources. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/955351f0bfdbb748424176bceb955e06c27821102cf107abe543dd26c1a66365.jpg)


Será aberta uma janela que irá permitir a importação do material. No caso do projeto, marquei como “basematerial” e pedi para que os recursos fossem importados para o arquivo do projeto. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/fe2b142e9cef4292f08ed6e20a46f67ea0004e8459350f63a724c463e42d3f25.jpg)


Você irá encontrar o material Plastic Base na parte de materiais do projeto. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/45d5ea764c17862dda71c2432a4999994ae22b6e5c9889a62bb40db5fea16953.jpg)



Figura 16 – Plastic Base Fonte: Elaborado pelo autor (2024)


Este material, em específico, tem como parâmetros de edição a Seed, que origina variações do objeto, a cor do plástico, o roughness, além de configurações de imperfeições, grânulos e sujeira. Sugiro a exploração dessas propriedades para ver os resultados que elas podem gerar no modelo. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/fcba12c53866fd8ae46ef243810d403dc2ba29a2a4d1a747f117997e40b4bb04.jpg)



Figura 17 – Materiais



Fonte: Elaborado pelo autor (2024)


De maneira geral, a texturização e render de modelos de produtos preza por uma limpeza e perfeição, evitando falhas, cortes, sujeiras, amassados e qualquer outro efeito de textura que em outros contextos faça mais sentido. 

Para a tampa, escolhi uma cor próxima ao preto e deixei um pouco de granulado (Plastic Grain e Surface Imperfections) para dar textura ao objeto. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/601bdd32d108457a3866ed625e4c886370394f489781ab841e580650f9011ff4.jpg)



Figura 18 – Tampa



Fonte: Elaborado pelo autor (2024)


Já para a embalagem do creme, usaremos um material básico de plástico disponível no próprio Substance. Utilizei um tom suave de bege para a embalagem. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/ad6e59ba6c6653483beef4966f037adfce74f0b14859d1c7d0038feb8263733e.jpg)



Figura 19 – Fill



Fonte: Elaborado pelo autor (2024)


Você terá um resultado como a Figura “Textura”. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/dde87aece1bb0dba8f06b7d1a9e4e372df4eff56055f2f37f016937d1d1ff4e6.jpg)



Figura 20 – Textura Fonte: Elaborado pelo autor (2024)


Geralmente existe uma Layer na área de Layers, garanta que ela está posicionada acima do material, caso contrário, o resultado não irá aparecer. Para alterar a posição basta clicar e arrastar. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/ff9b6d8ee438513197f059e47b9a5eb1e3d147f5372095b0a0c8a7f07db550a3.jpg)



Figura 21 – Layers Fonte: Elaborado pelo autor (2024)



Vá em Properties – Paint e localize a área de Alpha.


![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/7e54404953aa5cfd144ebc2e4b2ebac59b12e62d1c3c46f15598e867b30da2fc.jpg)


Ao clicar em Alpha, será aberta uma seleção com centenas de alphas disponíveis para serem aplicados na Brush e criarmos um decalque com eles. Para o primeiro teste, escolha qualquer um deles. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/1904e392aae036dc8c3102e8d9939386f285fc03ed2ba01511856d5f7e0cb341.jpg)



Figura 23 – Alpha Fonte: Elaborado pelo autor (2024)


Ao selecionar um Alpha, sua brush terá o formato dele. Você pode aumentar o tamanho através dos atalhos de colchetes do teclado. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/eccaeb8b7cf51cda07a1b10d2feca2d1e89ec7574428ccea6bf35e4bb606d229.jpg)



Figura 24 – Alpha II Fonte: Elaborado pelo autor (2024)



Vá até a área do Material, nela iremos configurar as informações que serão pintadas no objeto.


![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/9347d7a64df9a261b2f0b0c6aa66661ae005400b9e97ec6cd9cf92475de1500c.jpg)


Para este primeiro teste, use as configurações da Figura – Configurações, principalmente a configuração de Height em 1, ela garantirá que a brush faça um relevo no objeto. O valor positivo em Height cria a impressão de um relevo saindo do objeto, enquanto o valor negativo dá a impressão contrária. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/bce52b17eaca754f5b8d6e25591342c908cb6daaeead8451e8caf0a234900828.jpg)



Figura 26 – Alpha III Fonte: Elaborado pelo autor (2024)


Teste mais algumas brushes e configurações, a ideia aqui é gerar conforto com a ferramenta e entender que é possível fazer uma série de detalhes diferentes com a embalagem. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/46efc3b57ea6f34b945d3d58f0688e8c46fbcd778930b6e049cf8ac5ec5b2419.jpg)



Figura 27 – Alpha IV Fonte: Elaborado pelo autor (2024)


Como estamos trabalhando com Layers, nosso trabalho permite alterações e exclusões de maneiras simples. Indo no ícone de “olho”, é possível simplesmente desabilitar os elementos que acabamos de desenhar no produto. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/86965625e7465547f82920b1982e6a19f3c8387d2cd65a76859e7971943a70af.jpg)



Figura 28 – Layer Texto



Fonte: Elaborado pelo autor (2024)


Para um fluxo de trabalho competente, considere isolar cada detalhe em uma Layer diferente, conseguindo, assim, habilitar e desabilitar individualmente cada um dos elementos. 

Imagine que um cliente ou coordenador pediu uma alteração no modelo, mas você não dividiu o trabalho em camadas, o nível de retrabalho para promover estas alterações pode ser gigante. 

Lembre-se sempre de salvar o projeto enquanto estiver trabalhando. O atalho Ctrl + S é universal. 

Em uma nova Layer, procure algum Alpha com uma fonte que tem interesse. Essa fonte vai permitir que você escreva um texto personalizado e o tipo do texto, se a fonte ficará normal ou em negrito. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/0bfd40ed9ff9e58712e703a7bc69fefa2d43e60d0b932bb8bb50a53af9a4ad7f.jpg)



Figura 29 – Alpha Fonte



Fonte: Elaborado pelo autor (2024)


No meu caso, coloquei a Base Color como preta, o Height positivo em 1 e deixei a fonte Metálica em 1. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/a62eb1184c8d447bce2c385792be86817cd5b67f154f5883e2b1d2443f7ad665.jpg)



Figura 30 – Configuração material Fonte: Elaborado pelo autor (2024)



Observe um teste na Figura – Creme Genérico.


![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/350f7c87bcdc39ca678f13bb0813809bf5289167053bea9193df707732ce6a3d.jpg)



Figura 31 – Creme Fonte: Elaborado pelo autor (2024)


Algo muito interessante do Substance Painter é que você pode passear pelos canais de textura tanto pelo menu disponível quanto pelo atalho C. Com ele você visualiza cada um dos mapas, e, para voltar ao padrão, basta pressionar a tecla M. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/95c3a062fe3e7d69a377dd4b7cc48003f2e38cd664c8188c22eaf8883ba2c68f.jpg)



Figura 33 – Canal de Normal Fonte: Elaborado pelo autor (2024)


Um comando interessante que passa desapercebido por muitos artistas é o atalho para rotacionar a iluminação do ambiente, que pode ser realizado através do Shift + Botão direito do mouse. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/5f6c0d4e6b659668686cd5a550c94ed4d2ed399c0f03a4fad4e5e0d4e81874c9.jpg)



Figura 34 – Modelo com luz ajustada Fonte: Elaborado pelo autor (2024)


No canto superior direito, no ícone de tela, é possível trocar o ambiente que está iluminando a cena, alterando como o objeto está reagindo a luz. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/404adbd652b3a6d194df9b16c7a118cb5d40a13aa13b8113b32842aff4036e6d.jpg)



Figura 35 – Display Settings Fonte: Elaborado pelo autor (2024)


## 1.4 Criando seu Alpha

Antes de qualquer passo, é importante entender o que é um Alpha. O conceito de alpha na texturização 3D é uma peça-chave na caixa de ferramentas dos artistas digitais, oferecendo uma maneira flexível e poderosa de controlar a opacidade e transparência de elementos em uma cena. Este componente, representado geralmente por um canal adicional em uma textura, traz consigo uma riqueza de tridimensionais. 

O canal alpha, muitas vezes, é representado por uma textura em escala de cinza, em que tons mais claros indicam opacidade total e tons mais escuros indicam transparência. A utilização desse canal permite que os artistas criem texturas complexas e detalhadas, mantendo áreas específicas transparentes. Isso é particularmente valioso em contextos como a representação de folhagens em árvores, cabelos em personagens ou rendas em roupas, em que a transparência é essencial para uma integração realista no ambiente tridimensional. 

Ao texturizar modelos de árvores, por exemplo, o canal alpha pode ser empregado para representar as folhas de maneira minuciosa, enquanto as áreas vazias permanecem transparentes. Isso resulta em uma representação visual autêntica, em que a folhagem parece naturalmente integrada ao ambiente circundante, respondendo adequadamente à iluminação e à sombra. 

Na texturização de personagens, o canal alpha é frequentemente usado para tais como cabelos, por exemplo, de maneira eficiente. Em vez de adicionar geometria extra à malha tridimensional para representar cada fio de cabelo, o canal alpha permite que a textura sugira esses detalhes sem aumentar a carga computacional, garantindo uma renderização mais eficiente, sem comprometer a qualidade visual. 

Em ambientes virtuais, jogos e efeitos visuais, o uso inteligente do canal alpha é essencial. Ele permite criar ilusões de profundidade, complexidade e realismo visual sem sobrecarregar o sistema com excesso de polígonos ou demanda computacional. A transparência proporcionada pelo canal alpha é frequentemente empregada em efeitos especiais, como: vidros, líquidos e superfícies translúcidas, contribuindo para uma representação visual mais fiel. 

Para que o Substance entenda a imagem como Alpha, você deve manter o fundo dela com a cor preta, totalmente preta, para que dentro do Substance ele consiga extrair apenas a parte em branco. 

Para a criação do desenho do logo da Vila da Folha do modelo do Kakashi Fall Guys, utilizei uma imagem do desenho do logo em branco, em um fundo totalmente preto, facilitando o trabalho que seria desenhar o elemento à mão. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/d8118d83c0fe4823c73f2f17783981cfbff58c8890074029c000c8e80e1a8512.jpg)



Figura 36 – Kakashi Fall Guys Fonte: Elaborado pelo autor (2024)


Para criar este Alpha, você pode utilizar o Photoshop ou qualquer solução parecida, no caso usarei o Photopea, que funciona do navegador e é gratuito. Ao abrir o site, clique em Novo Projeto. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/eda9b5478d76b349904758e4bf06a1c7567934d21bf5a9ebb7ebbec4ee803d5e.jpg)



Figura 37 – Novo projeto Fonte: Elaborado pelo autor (2024)


Na janela que irá abrir, deixe um tamanho como 512x512 e o plano de fundo preto. Lembre-se que o valor precisa ser o preto absoluto! 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/257d14976bbed8ad1a10eb211ce1d28b7cc7b4f6a1740ef261cc86743a04f436.jpg)



Figura 38 – Novo Projeto - Configurações



Fonte: Elaborado pelo autor (2024)


Para este exemplo, usarei algo simples, como uma fonte digitada em branco, como na Figura “Fonte”. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/28f93c836bd3200eda0986a3d584b0d9aefc38d79bc745c3b35617da0c8ae533.jpg)



Figura 39 – Fonte Fonte: Elaborado pelo autor (2024)


Clique na ferramenta de texto, mude o tamanho da fonte e a cor em branco para contrastar com o fundo e fazer o Alpha funcionar. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/bd360d448f37a65283659e39a1742efaf2414ee40763f8cf0b8bc0ae4fc9d702.jpg)



Figura 40 – Cor da fonte Fonte: Elaborado pelo autor (2024)


Escreva alguma informação, no caso do exemplo usei a mensagem “Teste Alpha”, observe na Figura “Teste Alpha”. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/bcf8a652248a6345eabe5d521f5eecef09d24decc650ae197a1637cd517e85f9.jpg)


TESTE ALPHA 

Figura 41 – Teste Alpha Fonte: Elaborado pelo autor (2024) 

Ao finalizar a imagem, você pode fazer a exportação em Arquivo > Exportar como e PNG. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/407f75002dee4e1ca0a58c8bb69e06d09601208da8bcee4a50b8e12669fa6d01.jpg)


![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/0509fd29a0a756e66eed2e0c12f0db8176505f3ce2c45f41008e3d4dae3a7a42.jpg)



Figura 42 – PNG



Fonte: Elaborado pelo autor (2024)


Para importar, você pode simplesmente arrastar o arquivo para área de materiais ou seguir o caminho File > Import Resources e será aberta uma janela de diálogo. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/8d7ddb8bfc3326f990839de308add274496c73821c302594f9d51a6a21d605f9.jpg)



Figura 43 – Import Resources Fonte: Elaborado pelo autor (2024)



Na janela aberta, vá em Add Resources (Figura “Add Resources”).


![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/3e12a91aeb8b1c4a4a016851ade584eae3ff96f8cc3883bb690176cf89718f39.jpg)



Figura 44 – Add Resources Fonte: Elaborado pelo autor (2024)


Depois, selecione o arquivo baixado e quando ele for importado, marque-o com a tag “Alpha”. Isto vai garantir que a imagem vá para o local certo. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/604e0bb4005e6e31b44e4b8284b867dc08bed51419c903d2ff63f48e1cd41b76.jpg)



Figura 45 – Tag Fonte: Elaborado pelo autor (2024)


O próximo passo é escolher como será salvo o recurso, como ele faz sentido no contexto deste projeto. Selecionei a opção project. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/50a4c7e787d5ab357b6d1a9c915b7b47feabecc7ea7a2c1d72219a61bd735f7b.jpg)



Figura 46 – Project



Fonte: Elaborado pelo autor (2024)


Pressione Import e você irá localizar o arquivo dentro da aba de Alpha do Substance. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/76c8fe849b3bd786a404403f4cdf6c9bff19d76547d825a47624b14a7e4b3012.jpg)



Figura 47 – Arquivo importado Fonte: Elaborado pelo autor (2024)



Agora você pode aplicar essa alpha em uma brush e utilizar o Alpha em seu projeto!


![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/5a8a78121e6624d8225989add195cba6ce1f058ef4db0c75b63f2ab6b31c8197.jpg)



Figura 48 – Alpha aplicado Fonte: Elaborado pelo autor (2024)


## 1.5 Exportando as texturas

Apesar de ser possível fazer a renderização pelo Substance Painter, muitos projetos dependem de renderizadores externos, por exemplo, o Arnold. Sendo assim, vamos entender o funcionamento da exportação das texturas. 

Primeiro de tudo, localize o menu File e vá em Export Textures. Uma nova janela irá abrir. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/25f587b6981e3f79ad4514ff561fddbc3ceef1f2d5202bb0a8dd4bbb1d89d48f.jpg)



Fonte: Elaborado pelo autor (2024)


A aba de Settings cuida de configurações gerais sobre a exportação. É possível desmarcando as caixinhas. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/64e395fae8126dc7416d14037c24c435159b5272ec1ef1f634a5f0f8edb805fd.jpg)



Figura 50 – Export Textures Janela Fonte: Elaborado pelo autor (2024)


Na lógica que o Substance Painter trabalha, cada material gera texturas diferentes, então se o template de exportação tem 5 mapas de textura por material, caso você tenha 10 materiais no projeto, serão 50 texturas diferentes. 

Uma das coisas que torna o Substance incrível é o fato de ele criar os mapas dependendo do contexto, nos Output templates veremos dezenas de opções diferentes, sendo que, neste momento, o template Arnold (AiStandard) é o que nos interessa. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/28373b035c6195795a8ec1b44f16567e6e2af0161c4c506750dbb3be16b43e00.jpg)



Figura 51 – Templates



Fonte: Elaborado pelo autor (2024)


Em relação às extensões, existe uma série de formatos, mas geralmente utilizaremos o PNG por sua versatilidade. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/e11810a5e0a90f2199a5a521cddceecd4f42562001a17c510e8a7c690baf8f3d.jpg)



Figura 52 – Extensões



Fonte: Elaborado pelo autor (2024)


Em relação ao tamanho das texturas, é possível ir desde 128x128 até 4096x4096. Sendo importante destacar que quanto maior a textura, mais “pesados” seus arquivos serão. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/586c1324f120a6dfdfa08c58c2b102e05f5ec7a0d176ef5b9774ac794d79e3b6.jpg)



Figura 53 – Tamanho das texturas Fonte: Elaborado pelo autor (2024)


Cada vez que dobramos o valor de uma textura, na realidade ela aumenta quatro vezes sua resolução, como podemos observar na Figura “Resolução”. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/a8dbea50109aea6ac7da8dc78d571507e5ce8c74e6a006731f3c77ce35a77add.jpg)



Figura 54 – Resolução Fonte: Elaborado pelo autor (2024)


Na aba Output templates, temos acesso a todos os templates disponíveis e quais mapas os formam, sendo possível renomear, retirar e adicionar mapas diferentes. 

Pela Figura “Output template”, podemos notar que, ao utilizar o template do Arnold, até seis mapas serão criados por material. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/03e1b808f708d994bfae4a40bf82b5ee16972530386dfffa1fe681723ee8b23a.jpg)



Figura 55 – Output templates Fonte: Elaborado pelo autor (2024)


No canto direito, podemos observar uma série de tipos de texturas, que podem ser utilizados para criar um template novo ou personalizar os já existentes. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/661bff766bae01cc02da5115e8d83de6d784d1c515dea841fe3f77590f6b2922.jpg)



Figura 56 – Maps



Fonte: Elaborado pelo autor (2024)


E na última aba, List of Exports, podemos ver as texturas que serão exportadas efetivamente, é como se fosse um log do que está sendo exportado para o controle do artista. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/07541823b032a298e581b2f0d10d5d5c5edfa2b2c01ede0888c8aedcf630221a.jpg)


No caso do pote de creme que criamos, serão exportados 2 materiais, que irão resultar em 12 texturas diferentes. 

O template Arnold irá exportar um mapa de Cor, Emissive, Height, Normal, Metalness e Roughness. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/4490715db4d3ba1defc09702b14b286dfaa073269a3dabad1d7cdbdba88e1c37.jpg)


Figura 58 – List of Exports Fonte: Elaborado pelo autor (2024) 

Ao pressionar Export, no canto direito do Export Settings, é possível checar se a exportação deu certo e quais mapas efetivamente foram exportados. 

Export successfully finished Successfully exported: Creme_Corpo_do_Creme_BaseColor.png Creme_Corpo_do_Creme_Metalness.png Creme_Corpo_do_Creme_Roughness.png Creme_Corpo_do_Creme_Normal.png Creme_Corpo_do_Creme_Height.png Creme_Corpo_do_Creme_Emissive.png Creme_Tampa_BaseColor.png Creme_Tampa_Metalness.png Creme_Tampa_Roughness.png Creme_Tampa_Normal.png Creme_Tampa_Height.png Creme_Tampa_Emissive.png Figura 59 – List of Exports Fonte: Elaborado pelo autor (2024) 

Para alcançar rápido seus arquivos, basta clicar em Open output directory, que fica no canto superior direito da tela. 

## Open output directory

Figura 60 – Open output directory Fonte: Elaborado pelo autor (2024) 

Você poderá ver seus arquivos exportados na pasta. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/cc1ec091e47c310d64a786cdc322545f07f1a39dd6f96f3c14a05bed66ba4363.jpg)



Figura 61 – Arquivos exportados Fonte: Elaborado pelo autor (2024)


## CONCLUSÃO

Ao longo dessas páginas, exploramos minuciosamente, desde os conceitos básicos até as técnicas avançadas, proporcionando uma compreensão abrangente das ferramentas e estratégias que tornam o Substance Painter uma ferramenta indispensável para artistas digitais que buscam criar ambientes visuais envolventes e personagens cativantes. 

Aprofundamo-nos na essência da criação de materiais, mergulhando nas nuances da pintura procedural, explorando a complexidade da manipulação de camadas e entendendo a importância da integração de mapas específicos para alcançar resultados realistas no contexto do Physically Based Rendering (PBR). Cada conceito foi acompanhado por exemplos práticos e exercícios, permitindo aos leitores 

Destacamos a versatilidade do Substance Painter em criar texturas PBR de alta qualidade, proporcionando uma compreensão aprofundada sobre como reproduzir fisicamente materiais diversos, desde metais reflexivos até superfícies opacas e orgânicas. A aplicação de técnicas como o controle do canal alpha foi enfatizada como uma ferramenta essencial para criar transparências e detalhes realistas em objetos 3D. 

## REFERÊNCIAS

Maya 3D Coordinates. Autodesk Maya. Disponível em <https://help.autodesk.com/view/MAYAUL/2024/ENU/?guid=GUID-FDC58F4E-63B9- 4012-B232-5F2FBAC5EAC9 > Acesso em: 10 fev. 2025. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-08-10/00c9057a-54c5-4339-bd53-ed170ee27ca4/c723a8893acb6bb1a36fffed326bfad9b8be3bfa8d476364802f87b3895f27ae.jpg)
