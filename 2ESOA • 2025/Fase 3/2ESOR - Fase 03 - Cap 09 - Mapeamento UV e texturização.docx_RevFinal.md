### Mapeamento UV e Texturização

## AGORA UM POUCO DE CIÊNCIA DE DADOS E MUITO CÓDIGO

# MAPEAMENTO UV E TEXTURIZAÇÃO

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – *Papercraft* do personagem Bulbassauro..................................................7

Figura 2 – À esquerda, uma UV de um cubo; à direita, um modelo de *papercraft*

desmontado...............................................................................................................8

Figura 3 – Coordenadas UV......................................................................................9

Figura 4 – UV da Terra.............................................................................................. 9

Figura 5 – Contexto *Modeling*...................................................................................10

Figura 6 – Acessando o UV Editor via menu............................................................. 10

Figura 7 – Ícone do UV Editor...................................................................................10

Figura 8 – Exemplo de disposição da interface.........................................................11

Figura 9 – Workspaces ............................................................................................. 11

Figura 10 – Aparência UV Workspace......................................................................11

Figura 11 – Eixos cartesianos da UV........................................................................12

Figura 12 – Exemplo de UDIM..................................................................................13

Figura 13 – UV de uma esfera..................................................................................13

Figura 14 – Checkers................................................................................................ 14

Figura 15 – Distorção................................................................................................ 14

Figura 16 – Projeções de UV....................................................................................15

Figura 17 – Cadeira sem projeção (à esquerda) e cadeira depois da projeção

automática (à direita).................................................................................................15

Figura 18 – Opção *Checker*......................................................................................16

Figura 19 – Projeções de UV automáticas................................................................ 16

Figura 20 – Resoluções de textura............................................................................17

Figura 21 – Resultado da UV depois de um pouco mais de organização.................19

Figura 22 – UV do Cilindro........................................................................................19

Figura 23 – UV da lateral do Cilindro........................................................................20

Figura 24 – Unfold e Layout......................................................................................21

Figura 25 – Mapeamento desdobrado ......................................................................21

Figura 26 – Mapeamento organizado........................................................................22

Figura 27 – Mapeamento organizado........................................................................23

Figura 28 – Chapéu de festa.....................................................................................23

Figura 29 – UV do cone pronta.................................................................................24

Figura 30 – Tools......................................................................................................24

Figura 31 – Brush......................................................................................................25

Figura 32 – Cortes de UV.......................................................................................... 25

Figura 33 – Checkers distorcidos..............................................................................26

Figura 34 – Cortes do cilindro...................................................................................26

Figura 35 – Resultado Unfold....................................................................................27

Figura 36 – Sew........................................................................................................27

Figura 37 – Modelo sem cortes.................................................................................27

Figura 38 – Modelo sem cortes.................................................................................28

Figura 39 – Corte 1...................................................................................................29

Figura 40 – Corte 1 continuação...............................................................................29

Figura 41 – Corte da Borda.......................................................................................30

Figura 42 – UV..........................................................................................................30

Figura 43 – UV Shell.................................................................................................31

Figura 44 – Seleção de UV Shell..............................................................................31

Figura 45 – Lateral pronta.........................................................................................32

Figura 46 – UV Shell da lateral..................................................................................32

Figura 47 – UV alça...................................................................................................33

Figura 48 – UV da Borda I.........................................................................................33

Figura 49 – UV da Borda II........................................................................................33

Figura 50 – UV interna.............................................................................................. 34

Figura 51 – UV final...................................................................................................34

Figura 52 – UV inicial................................................................................................ 35

Figura 53 – Sew........................................................................................................35

Figura 54 – Primeiro Corte........................................................................................36

Figura 55 – Corte vertical.......................................................................................... 36

Figura 56 – Corte em cima........................................................................................37

Figura 57 – Unfold do corpo do objeto......................................................................37

Figura 58 – Unfold do corpo do objeto......................................................................38

Figura 59 – UV aberta............................................................................................... 38

Figura 60 – Cortes.....................................................................................................39

Figura 61 – Unfold dos cortes...................................................................................39

Figura 62 – Novos cortes.......................................................................................... 39

Figura 63 – Topo pronto............................................................................................ 40

Figura 64 – Projeção cúbica automática...................................................................40

Figura 65 – UV pronta............................................................................................... 41

Figura 66 – Modelo inicial .........................................................................................41

Figura 67 – Seleção horizontal..................................................................................42

Figura 68 – Seleção 1............................................................................................... 42

Figura 69 – Seleção 2............................................................................................... 42

Figura 70 – Layout do pote .......................................................................................43

Figura 71 – 3D Cut and Sew UV Tool.......................................................................44

Figura 72 – Contexto Modeling.................................................................................44

Figura 73 – Brush......................................................................................................45

Figura 74 – Shortcuts................................................................................................ 45

Figura 75 – Cut and Sew........................................................................................... 46

Figura 76 – Corte 1...................................................................................................46

Figura 77 – Corte 1 aplicado.....................................................................................46

Figura 78 – Corte 2...................................................................................................47

Figura 79 – Retirar corte............................................................................................ 48

Figura 80 – Corte 3...................................................................................................48

Figura 81 – Component............................................................................................. 48

Figura 82 – UV Shell.................................................................................................49

Figura 83 – UV Unfold............................................................................................... 49

Figura 84 – Isolate Object.........................................................................................50

Figura 85 – Corte debaixo.........................................................................................50

Figura 86 – Remesh..................................................................................................51

Figura 87 – Antes do Remesh...................................................................................51

Figura 88 – Remesh Options.....................................................................................51

Figura 89 – Após o Remesh......................................................................................52

Figura 90 – Retopologize Options.............................................................................53

Figura 91 – Retopologize feito...................................................................................53

Figura 92 – Processo repetido..................................................................................54

Figura 93 – Corte de UV 1.........................................................................................54

Figura 94 – Corte de UV 2.........................................................................................55

Figura 95 – Corte de UV 3.........................................................................................55

Figura 96 – UV Layout .............................................................................................. 56

Figura 97 – Corte de UV 4.........................................................................................56

Figura 98 – Corte de UV 5.........................................................................................57

Figura 99 – Corte de UV 6.........................................................................................57

Figura 100 – UV Desorganizada...............................................................................58

Figura 101 – UV com Layout.....................................................................................58

Figura 102 – Deletando histórico...............................................................................59

Figura 103 – Criando material...................................................................................60

Figura 104 – Nomeando material..............................................................................60

Figura 105 – Cor do material.....................................................................................61

Figura 106 – Objeto com material.............................................................................61

Figura 107 – Material da tampa.................................................................................62

Figura 108 – Objeto finalizado com material............................................................. 62

Figura 109 – Combine............................................................................................... 63

Figura 110 – Export Selection...................................................................................63

Figura 111 – FBX......................................................................................................63

Figura 112 – FBX exportado.....................................................................................64

### LISTA DE TABELAS

Tabela 1 – Resoluções de textura.............................................................................18

### SUMÁRIO

1 MAPEAMENTO UV E TEXTURIZAÇÃO................................................................ 7

1.1 Introdução...........................................................................................................7
1.2 Entendendo a UV................................................................................................ 8
1.3 Como abrir sua UV?............................................................................................ 15
1.3.1 Unfold e Layout................................................................................................ 19
1.3.2 Cut and Sew.....................................................................................................25
1.3.3 UVS dos modelos criados................................................................................34
1.4 Novas Técnicas...................................................................................................43
1.5 Criando materiais................................................................................................ 59
CONCLUSÃO............................................................................................................66
REFERÊNCIAS.........................................................................................................67

### 1 MAPEAMENTO UV E TEXTURIZAÇÃO

### 1.1 Introdução

Os modelos que criamos são tridimensionais, mas as texturas são bidimensionais. Então, como fazer uma textura que corresponda a um modelo? Como a textura saberá em que parte do modelo irá aparecer? A resposta é: por meio do mapeamento UV. UV é um método de exibir o formato do modelo 3D em uma imagem. Se parece bastante com a lógica do *papercraft*, aquelas estruturas de papel que se tornam tridimensionais.

Figura 1 – *Papercraft* do personagem Bulbassauro

Fonte: Google Imagens (2023)

É a partir dessa lógica que temos a UV, uma técnica que nos permite separar nosso modelo em partes 2D para que possamos criar a textura desejada. A semelhança de conceito entre as técnicas de papel e 3D é tão grande que um cubo de *papercraft* desmontado e uma UV de um cubo são idênticas (Figura “À esquerda, uma UV de um cubo; à direita, um modelo de *papercraft* desmontado”).

Figura 2 – À esquerda, uma UV de um cubo; à direita, um modelo de *papercraft* desmontado

Fonte: Google Imagens (2023)

### 1.2 Entendendo a UV

Segundo a própria Autodesk: UVs existem para definir um sistema de coordenadas de textura bidimensional, chamado espaço de textura UV. O espaço de textura UV usa as letras U e V para indicar os eixos em 2D. O espaço de textura UV facilita a colocação de mapas de textura de imagem em uma superfície 3D (Autodesk, 2022). Por já utilizarmos os eixos X e Y no espaço 3D, as letras U e V foram pensadas como substitutas. Todos os softwares usam a terminologia UV. Desta maneira, caso você fosse organizar a UV de um globo, ela se pareceria mais ou menos com a Figura “UV da Terra”.

Figura 3 – Coordenadas UV

Fonte: Google Imagens (2023)

Figura 4 – UV da Terra

Fonte: Google Imagens (2023)

Toda primitiva do Maya vem com o mapeamento UV, porém, quando transformamos uma primitiva em outros objetos, acabamos por deformar a UV, gerando a necessidade do processo de abertura e correção dela. Para ter acesso à UV, precisamos encontrar inicialmente seus ícones e menus na interface. É importante que você cheque no canto superior esquerdo se o software está no contexto de *Modeling*. Apenas assim o menu UV ficará habilitado em nossa interface (Figura “Contexto *Modeling”*).

Figura 5 – Contexto *Modeling*

Fonte: Elaborado pelo autor (2023)

Para localizar a tela de edição de UV, temos dois caminhos. O primeiro envolve ir ao menu UV (no topo da interface) e clicar em UV *Editor* (Figura “Acessando o UV Editor via menu”).

Figura 6 – Acessando o UV Editor via menu

Fonte: Elaborado pelo autor (2023)

A segunda solução tem potencial de ser mais prática, pois aproveita a barra de ícones de UV dispostos na interface padrão. O ícone correto é o marcado em vermelho, que possui um desenho quadrado (Figura “Ícone do UV Editor”).

Figura 7 – Ícone do UV Editor

Fonte: Elaborado pelo autor (2023)

Independentemente de qual caminho for feito, será aberta uma janela demonstrando seu modelo planificado, em 2D. Ela ficará como uma *pop up* na sua interface, podendo ser modificada e arrastada da melhor maneira possível (Figura “Exemplo de disposição da interface”).

Figura 8 – Exemplo de disposição da interface

Fonte: Elaborado pelo autor (2023)

Também podemos identificar a parte de Workspace, localizada no canto direito superior, e selecionar o template já preparado para abertura de UV (Figura “Workspaces”).

Figura 9 – Workspaces

Fonte: Elaborado pelo autor (2023)

Figura 10 – Aparência UV Workspace

Fonte: Elaborado pelo autor (2023)

Os comandos de Translação, Rotação e Escala funcionam normalmente nessa tela. Explore por alguns momentos, tentando mover e manipular a UV na tela nova. Caso você diminua um pouco o zoom com o botão do meio do mouse, perceberá que a interface forma um plano cartesiano. Apesar de haver uma área gigante para trabalhar, devemos usar o canto superior esquerdo para mexer em nossa UV. Portanto, o quadrante correto possui uma linha verde na vertical e uma vermelha na horizontal (Figura “Eixos cartesianos da UV”). Existe a obrigatoriedade de uso do quadrante correto pois, caso você coloque informação no lugar errado, ela simplesmente não será lida mais tarde, na hora de criar o mapa de textura.

Figura 11 – Eixos cartesianos da UV

Fonte: Elaborado pelo autor (2021)

É importante salientar que projetos maiores, como jogos Triple A e CGI usam bastante o conceito de vários mapas de UV, conceito chamado de UDIM.

Em sua essência, o UDIM é simplesmente um sistema automático de UV que atribui uma imagem a um bloco UV específico, o que permite usar vários mapas de textura de resolução mais baixa para superfícies vizinhas, produzindo um resultado de resolução mais alta sem ter que recorrer ao uso de uma única imagem de alta resolução. Para entender os benefícios do fluxo de trabalho UDIM, é melhor ter uma compreensão básica de como funciona o mapeamento UV (Foundry, 2022).

Figura 12 – Exemplo de UDIM

Fonte: Google Imagens (2023)

Voltando ao nosso aprendizado, antes de prosseguir, sugiro que crie outras primitivas, como cilindros e esferas, e analise a UV padrão que enxerga nelas. A ideia é que você se acostume com a representação 2D de um modelo 3D. Repare na Figura “UV de uma esfera”, em como as UVs têm representações diferentes dependendo do objeto.

Figura 13 – UV de uma esfera

Fonte: Elaborado pelo autor (2023)

Os modelos primitivos disponíveis no Maya possuem a UV correta ou próxima ao correto, mas como vocês podem imaginar, ao mexer em um modelo, sua UV começa a ficar distorcida. Segundo a própria Autodesk: Embora o Maya crie UVs por padrão para muitos tipos primitivos, você precisará reorganizar as UVs na maioria dos casos, porque o arranjo padrão geralmente não corresponderá a nenhuma edição subsequente ao modelo que você fizer. Além disso, a localização das coordenadas de textura UV não

é atualizada automaticamente quando você edita uma malha de superfície. (Autodesk, 2022). Mas como saber se ela está distorcida?

Figura 14 – Checkers

Fonte: Google Imagens (2023)

Para saber se uma UV está distorcida, temos o Checker, uma textura de quadrados brancos e pretos, que indica se a UV está distorcida ou não: quando está perfeitamente quadrada, significa que a textura irá ficar perfeitamente posicionada. O Checker já estará disponível dentro do Maya. A distorção pode aparecer de diversas maneiras, mas geralmente se caracteriza por retângulos, torções, entre outros, como na Figura “Distorção”.

**IMPORTANTE**: Uma UV distorcida irá gerar texturas deformadas posteriormente.

Figura 15 – Distorção

Fonte: Google Imagens (2023)

### 1.3 Como abrir sua UV?

Para entender de abertura de UV, o primeiro passo é compreender as projeções (Figura “Projeções de UV”). Elas nada mais são que ferramentas que aceleram nosso processo de abertura de UV com base em padrões de formas.

Figura 16 – Projeções de UV

Fonte: Elaborado pelo autor (2023)

Essas projeções podem ser encontradas no menu de UV e possuem vários tipos, como: cúbicas, planares, cilíndricas e esféricas. A lógica aqui é que você escolha a projeção que se assemelha mais a forma do seu objeto ou a parte dele que você está manipulando. Pegue uma de suas cadeiras modeladas e observe como a UV dela está no momento e depois pressione a projeção cúbica, chamada de *Automatic Mapping* (Figura “Cadeira sem projeção (à esquerda) e cadeira depois da projeção automática (à direita)”).

Figura 17 – Cadeira sem projeção (à esquerda) e cadeira depois da projeção automática (à direita)

Fonte: Elaborado pelo autor (2023)

Para enxergar efetivamente a diferença, utilizaremos o *Checker*. Para ter um acesso rápido ao *Checker*, basta clicar em seu ícone no UV Editor (Figura “Opção *Checker”*).

Figura 18 – Opção *Checker*

Fonte: Elaborado pelo autor (2023)

Aplique o *Checker* agora e veja como estava a cadeira antes e depois do *Automatic Mapping*. O *Automatic Mapping* melhorou bastante o resultado, mas se você observar a Figura “Projeções de UV automáticas”, perceberá que em ambos os casos existe espaço mal aproveitado dentro do quadrado da imagem da textura.

**IMPORTANTE:** Todo pedaço de UV deve estar dentro de um quadrante, caso contrário, o mapa não será exportado corretamente. As texturas são quadradas, independentemente de sua resolução.

Figura 19 – Projeções de UV automáticas

Fonte: Elaborado pelo autor (2023)

Caso use um mapa de textura que tenha 1024 x 1024 pixels de resolução, nenhum dos dois métodos utilizados aproveita o espaço do melhor modo. Para isso, é importante organizar cada pedaço da imagem para que ocupe o maior espaço possível, desde que fiquem proporcionais.

Figura 20 – Resoluções de textura

Fonte: Elaborado pelo autor (2023)

É relevante comentar que o tipo de projeto irá dizer a escala da textura a ser utilizada. Aplicações de realidade aumentada, por exemplo, privilegiam mapas de 512x512 para menos, assim como em um CGI é possível encontrar mapas de 8K (resolução 4 vezes maior que 4096x4096).

Essas questões se misturam inclusive aos tamanhos de arquivos gerados caso o processo ocorra em tempo real (jogos, sites, realidade aumentada e virtual). Maxwell (2013) calculou uma média de 3 mapas de textura por modelo, e estimou a média que estes arquivos ocupam em espaço. Observe a Tabela “Tamanho dos arquivos”.

A diferença é tão grande que é bom entender muito bem que resolução será usada, além de aproveitar da melhor maneira possível o espaço da UV.

|Resolução|Tamanho do arquivo|
|---|---|
|128×128|59.1KB|
|256×256|196 KB|
|512×512|654 KB|
|1024×1024|2.17 MB|
|2048×2048|7.43 MB|
|4096×4096|24.82 MB|
|8192×8192|83.39 MB|

Tabela 1 – Resoluções de textura

Fonte: Adaptado pelo autor de informações do site CGObsession (2023)

**DICA:** Lembre-se de que os comandos de movimentação, escala e rotação funcionam no Editor de UV.

Com um pouco de trabalho de Escalonamento (R) e Movimentação (W), é possível organizar melhor a UV (Figura “Resultado da UV depois de um pouco mais de organização”). A técnica mais correta de UV é unir esses pedaços pequenos em peças maiores e mais compreensíveis, porém, para o nosso exemplo introdutório, podemos nos contentar com essa aplicação.

Figura 21 – Resultado da UV depois de um pouco mais de organização

Fonte: Elaborado pelo autor (2023)

### 1.3.1 Unfold e Layout

Nem só de projeções automáticas é feita uma UV. Estes métodos têm um limite de eficiência, e o ideal é aprender mais ferramentas de UV para conseguir lidar com UVs cada vez mais complexas.

Figura 22 – UV do Cilindro

Fonte: Elaborado pelo autor (2023)

Nesse âmbito, o Unfold e Layout são dois grandes amigos do modelador, pois através deles podemos “relaxar e desdobrar” uma UV (Unfold) e organizá-la no quadrante (Layout). Como exemplo, pegue um Cilindro primitivo do Maya. Repare que a UV da lateral do objeto está totalmente comprimida, ou seja, qualquer textura aplicada naquela região ficaria muito distorcida.

Figura 23 – UV da lateral do Cilindro

Fonte: Elaborado pelo autor (2023)

Porém, é possível analisar que as UVs já foram cortadas anteriormente, separadas em pedaços e que o defeito da UV da lateral é algo simples de resolver, precisamos apenas desdobrar a forma e para isso temos o Unfold.

Figura 24 – Unfold e Layout

Fonte: Elaborado pelo autor (2023)

Dentro do menu de UV, procure por Modify e vá até a última opção chamada Unfold, ou simplesmente com a UV selecionada pressione Ctrl+U. Em um passe de mágica essa UV vai se desdobrar e nosso mapeamento ficará ótimo!

Figura 25 – Mapeamento desdobrado

Fonte: Elaborado pelo autor (2023)

Porém, do modo que está organizada, temos muito espaço livre. Imagine que você esteja usando um mapa de textura de 1024 x 1024 pixels, ou seja, menos da

metade dele estaria sendo utilizado, o que é um grande desperdício e indica amadorismo na criação de uma UV. Para arrumar isto e deixar a UV pronta para textura, basta ir no Menu > Modify e clicar em Layout, ou simplesmente pressionar Ctrl + L. A UV irá se distribuir da melhor maneira possível, ficando proporcional entre seus elementos.

Figura 26 – Mapeamento organizado

Fonte: Elaborado pelo autor (2023)

Observe que os *Checkers* preto e branco ficaram menores, isso indica maior resolução também. Criar um cone é outra primitiva do Maya que já possui os cortes dividindo as UVs. Assim como cilindro, o cone está com a UV bastante comprimida. Você já viu um chapéu de festa desmontado? Ele não se parece nada com o formato da UV no Editor.

Figura 27 – Mapeamento organizado

Fonte: Elaborado pelo autor (2023)

Figura 28 – Chapéu de festa

Fonte: Google Imagens (2023)

Para resolver este problema iremos aplicar a mesma solução feita anteriormente, pressionar Ctrl + U para Unfold e Ctrl+ L para o Layout. Assim, você terá um resultado como o da Figura “UV do Cone pronta”.

Figura 29 – UV do cone pronta

Fonte: Elaborado pelo autor (2023)

Além de usar o Unfold automático, é possível ir no menu Tools e utilizar o Unfold como Brush (pincel), onde ele desdobrará apenas nas regiões pintadas, oferecendo maior controle em alguns casos mais específicos.

Figura 30 – Tools

Fonte: Elaborado pelo autor (2023)

Delete e crie outro cone. Use a brush (Figura “Brush”) para desdobrar a forma e repare como você tem o mesmo resultado, porém com processos distintos.

Figura 31 – Brush

Fonte: Elaborado pelo autor (2023)

### 1.3.2 Cut and Sew

Com a melhoria de suas habilidades de modelagem, as UVs naturalmente ficarão mais complexas de serem abertas, e isso faz parte do processo de todo modelador 3D. A dica é pensar sempre que um objeto complexo é feito por dezenas de formas mais simples. Para conseguir abrir estas UVs, precisamos do conceito de Cut (cortar) e Sew (costurar), que basicamente permite que cortemos pedaços de UV, assim como costurá-los depois. Observe que quando criamos um cubo ou cilindro e abrimos o UV Editor, alguns cortes brancos no objeto já existiam. Foi isso que permitiu que a UV fosse aberta apenas com Unfold e Layout

Figura 32 – Cortes de UV

Fonte: Elaborado pelo autor (2023)

Pegue a xícara/caneca que você modelou. Ao abrir o UV Editor, é visível que ela ainda mantém o formato do primitivo cilindro, e os *checkers* estão extremamente distorcidos.

Figura 33 – Checkers distorcidos

Fonte: Elaborado pelo autor (2023)

Troque para o modo objeto e veja que ela manteve os cortes do cilindro, porém estes cortes não nos servem agora. Por teste, faça um Unfold e veja como o resultado não fica bom.

Figura 34 – Cortes do cilindro

Fonte: Elaborado pelo autor (2023)

Figura 35 – Resultado Unfold

Fonte: Elaborado pelo autor (2023)

A Figura “Resultado Unfold” deixa bem claro como o resultado fica abaixo das expectativas, e é a partir deste resultado que iremos aprender a lidar com o Cut and Sew.

Figura 36 – Sew

Fonte: Elaborado pelo autor (2023)

Neste momento, queremos nos livrar dos cortes errados. Para isso, iremos no UV Editor > Cut/Sew e pressionar Sew, que também possui o atalho Shift + S, enquanto estamos no Editor de UV.

Figura 37 – Modelo sem cortes

Fonte: Elaborado pelo autor (2023)

O primeiro passo será dividir a parte debaixo do resto do modelo. Para isso, dê dois cliques para selecionar todo edge loop e pressione Cut ou aperte Shift + X (o atalho funciona apenas na tela do UV Editor).

Figura 38 – Modelo sem cortes

Fonte: Elaborado pelo autor (2023)

A lógica dos cortes de uma UV deve ser tentar escondê-los ao máximo, pois quando a textura for aplicada, pode ser que na área do corte ela não fique 100% contínua, sendo assim, vou optar por fazer o corte vertical que irá abrir a lateral na linha da alça. Como a própria alça representa uma forma bastante diferente, ela deve ser cortada junto a este corte vertical. Observe as Figuras “Corte 1” e “Corte 1 continuação”.

Figura 39 – Corte 1

Fonte: Elaborado pelo autor (2023)

Figura 40 – Corte 1 continuação

Fonte: Elaborado pelo autor (2023)

Com essa seleção feita, faça o Cut. Selecione um edge loop da borda superior da caneca e realize o corte também (Figura “Corte da Borda”).

Figura 41 – Corte da Borda

Fonte: Elaborado pelo autor (2023)

Neste momento temos o suficiente para desdobrar (Unfold) toda lateral do objeto, pois foi feito um corte na parte debaixo, um corte na vertical e um corte em cima. Para facilitar a seleção, o Maya permite que façamos uma seleção por ilhas de UV (UV Shell). Para acessar essa opção, clique no modelo, pressione o botão direito e vá em UV.

Figura 42 – UV

Fonte: Elaborado pelo autor (2023)

Um novo menu flutuante irá se abrir. Depois desse processo, selecione a opção UV Shell (Figura “UV Shell”).

Figura 43 – UV Shell

Fonte: Elaborado pelo autor (2023)

Agora será possível, sem dificuldade, simplesmente clicar em um pedaço de UV e ele todo será selecionado, o que é muito mais rápido que a seleção individual de faces (Figura “Seleção de UV Shell”). Agora que cuidamos desta parte, basta usar os comandos de Unfold e Layout e essa peça de UV ficará perfeita (Figura “Lateral pronta”).

Figura 44 – Seleção de UV Shell

Fonte: Elaborado pelo autor (2023)

Figura 45 – Lateral pronta

Fonte: Elaborado pelo autor (2023)

Agora iremos cuidar da alça da xícara. Repare que ela tem o formato cilíndrico assim como a lateral, e que tanto seu topo quanto a parte debaixo já receberam o corte, então precisamos de apenas um corte vertical para finalizar esta parte. Faça o corte, selecione a UV Shell da alça e use os comandos de Unfold e Layout. Você deve ter algo como a Figura “UV alça”.

Figura 46 – UV Shell da lateral

Fonte: Elaborado pelo autor (2023)

Figura 47 – UV alça

Fonte: Elaborado pelo autor (2023)

Vamos agora para a borda da UV. Criaremos um corte na parte interna na borda, como na Figura “UV da Borda I”. Após isso, selecione a UV Shell da borda e dê Unfold (Figura “UV Borda II”).

Figura 48 – UV da Borda I

Fonte: Elaborado pelo autor (2023)

Figura 49 – UV da Borda II

Fonte: Elaborado pelo autor (2023)

Faça um corte que atravesse os dois lados da parte interna e pressione Unfold para a abertura (Figura “UV interna”). No fim, selecione todas as ilhas de UV e faça um Layout com tudo. Pronto! Finalizamos esta UV!

Figura 50 – UV interna

Fonte: Elaborado pelo autor (2023)

Figura 51 – UV final

Fonte: Elaborado pelo autor (2023)

### 1.3.3 UVS dos modelos criados

Depois de abrir a UV da xícara, vamos para um novo desafio, abrir a UV da saboneteira modelada. Todos os conceitos de Cut, Sew, Unfold e Layout se aplicam neste modelo, porém com leves diferenças. Vamos nessa!

Figura 52 – UV inicial

Fonte: Elaborado pelo autor (2023)

Com o Combine que demos anteriormente, os objetos estarão em UVs diferentes. Sendo assim, juntaremos ambas no final quando fizermos o Layout. Para iniciar o projeto, clique no corpo da saboneteira e pressione Sew, que vai limpar de qualquer corte o objeto.

Figura 53 – Sew

Fonte: Elaborado pelo autor (2023)

Prossiga criando um corte abaixo do corpo da saboneteira, dividindo a UV debaixo da UV lateral (Figura “Primeiro corte”).

Figura 54 – Primeiro Corte

Fonte: Elaborado pelo autor (2023)

Faça um corte vertical na UV, que vá desde o corte debaixo até o começo do gargalo do objeto (Figura “Corte vertical”).

Figura 55 – Corte vertical

Fonte: Elaborado pelo autor (2023)

Faça um corte na área inferior do gargalo do objeto, isso irá permitir o corte de toda lateral do objeto já que temos um corte embaixo, um em cima e um corte vertical que liga ambos.

Figura 56 – Corte em cima

Fonte: Elaborado pelo autor (2023)

Com isto feito, basta selecionar com o botão direito > UV > UV Shell e selecionar a ilha de UV do corpo da saboneteira e aplicar o Unfold. Essa parte se abrirá perfeitamente e os checkers ficarão ótimos!

Figura 57 – Unfold do corpo do objeto

Fonte: Elaborado pelo autor (2023)

Repita o mesmo processo na área do gargalo: corte horizontal embaixo e em cima, com um corte vertical ligando ambos. Uma dica é tentar alinhar os cortes verticais um com o outro para esconder melhor o corte.

Figura 58 – Unfold do corpo do objeto

Fonte: Elaborado pelo autor (2023)

Repita o processo de Unfold selecionando a nova UV Shell e você terá uma UV bem aberta igual da Figura “UV aberta”.

Figura 59 – UV aberta

Fonte: Elaborado pelo autor (2023)

Repita o processo na próxima parte. Podemos ver os cortes na Figura “Cortes” e o Unfold na Figura “Unfold dos cortes”.

Figura 60 – Cortes

Fonte: Elaborado pelo autor (2023)

Figura 61 – Unfold dos cortes

Fonte: Elaborado pelo autor (2023)

Na próxima região, como a parte de cima não aparece nunca, é possível deletar suas faces sem prejuízo algum. Portanto, faça cortes horizontais e verticais (Figura “Novos cortes”).

Figura 62 – Novos cortes

Fonte: Elaborado pelo autor (2023)

Para o topo do objeto usaremos as mesmas estratégias: cortes horizontais com um corte vertical, deixando o modelo pronto para um Unfold.

Figura 63 – Topo pronto

Fonte: Elaborado pelo autor (2023)

Como a última parte é retangular, é possível aproveitar e usar a projeção automática de cubos, deixando a UV pronta em um simples clique.

Figura 64 – Projeção cúbica automática.

Fonte: Elaborado pelo autor (2023)

Ao final do processo, use o comando Layout e organize tudo em uma mesma UV (Figura “UV pronta”).

Figura 65 – UV pronta

Fonte: Elaborado pelo autor (2023)

Para o objeto do pote de creme, podemos iniciar selecionando todo objeto e pressionando Cut\Sew e Sew no menu do UV Editor (Figura “Modelo inicial”).

Figura 66 – Modelo inicial

Fonte: Elaborado pelo autor (2023)

Continuaremos com a mesma lógica de outros modelos. Faça a seleção horizontal sempre que exista uma quebra de formato do objeto (Figura “Seleção horizontal”). Também crie cortes verticais para que o modelo se desdobre (Figuras “Seleção 1” e “Seleção 2”).

Figura 67 – Seleção horizontal

Fonte: Elaborado pelo autor (2023)

Figura 68 – Seleção 1

Fonte: Elaborado pelo autor (2023)

Figura 69 – Seleção 2

Fonte: Elaborado pelo autor (2023)

Ao final do processo, use o comando de Layout e você terá algo como a Figura “Layout do pote”.

Figura 70 – Layout do pote

Fonte: Elaborado pelo autor (2023)

### 1.4 Novas Técnicas

A ferramenta "3D Cut and Sew UV" do Autodesk Maya é uma ferramenta avançada e poderosa, projetada para simplificar o processo de criação e edição de mapeamento UV em modelos 3D. Mapeamento UV é uma parte fundamental do processo de modelagem, pois permite que os artistas de CGI apliquem texturas e materiais com precisão aos objetos 3D, criando assim detalhes visuais realistas e atraentes em suas criações. A funcionalidade "Cut and Sew UV" é especialmente valiosa para profissionais de modelagem 3D, pois torna o processo de criação de mapas UV mais intuitivo e eficiente. Ela permite que os artistas dividam automaticamente as superfícies complexas dos modelos em partes menores e mais gerenciáveis, facilitando a aplicação de texturas detalhadas. Além disso, a ferramenta também oferece a capacidade de costurar (ou "sew") as bordas das partes UV, garantindo que as texturas sejam perfeitamente contínuas e sem costuras visíveis. A grande vantagem da "3D Cut and Sew UV Tool" é sua capacidade de economizar tempo significativo. Em vez de gastar horas a fio ajustando manualmente as coordenadas UV para se encaixarem perfeitamente em um modelo 3D complexo,

os artistas podem agora automatizar grande parte desse processo. Isso libera mais tempo para se concentrar na criatividade e na qualidade do trabalho final.

Figura 71 – 3D Cut and Sew UV Tool

Fonte: Elaborado pelo autor (2023)

Para encontrar a ferramenta, vá em UV > 3D Cut and Sew UV Tool, clique na caixinha branca ao lado e um menu se abrirá com uma série de opções. É válido citar que para o menu UV aparecer, o contexto deve estar em Modeling.

Figura 72 – Contexto Modeling

Fonte: Elaborado pelo autor (2023)

A primeira aba é sobre as brushes de seleção, tendo a opção Steady Stroke que traz uma “lentidão” para o mouse, tornando a seleção mais fácil. Também é possível colocar Simetria nos cortes de UV, além de definir a velocidade da seleção.

Figura 73 – Brush

Fonte: Elaborado pelo autor (2023)

Dentro da aba Keyboard/Mouse Shortcuts é possível identificar todos os atalhos da ferramenta, além de um pequeno texto explicativo. Não há necessidade de decorar todos estes atalhos, pois alguns poucos já permitem a criação de um ótimo fluxo de trabalho.

Figura 74 – Shortcuts

Fonte: Elaborado pelo autor (2023)

Primeiro de tudo, dentro do UV Editor, vá em Cut/Sew e Sew e todos os cortes serão desfeitos.

Figura 75 – Cut and Sew

Fonte: Elaborado pelo autor (2023)

Com a nova ferramenta, apenas o clique do Tab mais o clique do botão esquerdo do mouse selecionará todo o Loop de edges e já o cortará automaticamente (Figura “Corte 1” e “Corte 1 aplicado”).

Figura 76 – Corte 1

Fonte: Elaborado pelo autor (2023)

Figura 77 – Corte 1 aplicado

Fonte: Elaborado pelo autor (2023)

O comando Tab também é responsável por fazer a seleção completa entre dois cortes. Então caso possua um corte na parte debaixo, ele vai selecionar as exatas edges da lateral que precisamos (Figura “Corte 2”).

Figura 78 – Corte 2

Fonte: Elaborado pelo autor (2023)

Aprendemos a adicionar os cortes! Para retirar basta utilizar a tecla Ctrl pressionada, clicar e arrastar. Neste caso, havia um corte na parte superior, mas a partir do Ctrl + Mouse o corte foi retirado (Figura “Retirar corte”).

Figura 79 – Retirar corte

Fonte: Elaborado pelo autor (2023)

Faça um corte também na parte superior, lembrando que clicar e arrastar também funciona nesse caso (Figura “Corte 3”).

Figura 80 – Corte 3

Fonte: Elaborado pelo autor (2023)

Para selecionar um pedaço de UV, um UV Shell, basta usar o botão direito, ir em Componente e depois em UV Shell (Figuras “Component” e “UV Shell”).

Figura 81 – Component

Fonte: Elaborado pelo autor (2023)

Figura 82 – UV Shell

Fonte: Elaborado pelo autor (2023)

Selecione a UV Shell que você preferir e pressione a tecla D. Ela irá realizar o Unfold e o Layout automaticamente.

Figura 83 – UV Unfold

Fonte: Elaborado pelo autor (2023)

Para enxergar melhor, clique no botão Isolate Object e o objeto deixará outros elementos escondidos. Isso irá facilitar a realização dos cortes da parte debaixo.

Figura 84 – Isolate Object

Fonte: Elaborado pelo autor (2023)

Figura 85 – Corte debaixo

Fonte: Elaborado pelo autor (2023)

A parte da tampa possui algumas faces com mais de 4 lados, o que prejudica o modelo e seu entendimento. Essas faces se chamam N-gons e podem gerar uma série de problemas no processo do 3D:

- **Compatibilidade**: Nem todos os motores de renderização e programas de modelagem 3D suportam n-gons de maneira eficiente. Alguns podem converter automaticamente n-gons em triângulos ou quadriláteros ao renderizar, o que pode afetar a qualidade visual.
- **Problemas de Topologia**: Modelos 3D com muitos n-gons podem ter problemas de topologia, como faces não planares ou bordas afiadas. Isso pode dificultar o processo de animação e deformação do modelo.
- **Subdivisão de Superfície**: Alguns algoritmos de subdivisão de superfície funcionam melhor com triângulos ou quadriláteros. Nesses casos, os n-gons podem não se comportar conforme o esperado.

Para fazer este processo de modo mais automático, vá em Mesh e selecione a opção Remesh.

Figura 86 – Remesh

Fonte: Elaborado pelo autor (2023)

Figura 87 – Antes do Remesh

Fonte: Elaborado pelo autor (2023)

Figura 88 – Remesh Options

Fonte: Elaborado pelo autor (2023)

Dentro das opções é essencial zerar a opção Collapse Threshold, caso contrário o Remesh irá deformar as formas do objeto. O resultado do Remesh será como a Figura “Após o Remesh”, em que temos uma malha densa e com uma série de triângulos.

Figura 89 – Após o Remesh

Fonte: Elaborado pelo autor (2023)

Para deixar as faces com 4 lados novamente, vamos em Mesh > Retopologize. Coloque as opções como da Figura “Retopologize Options”.

Figura 90 – Retopologize Options

Fonte: Elaborado pelo autor (2023)

Assim que o Retopologize for aplicado, você verá uma malha mais leve e muito mais bonita.

Figura 91 – Retopologize feito

Fonte: Elaborado pelo autor (2023)

Aplique o mesmo processo na parte debaixo, e após isso, podemos partir para a abertura da UV.

Figura 92 – Processo repetido

Fonte: Elaborado pelo autor (2023)

Usaremos aqui a mesma ideia dos objetos anteriores. Vamos procurar loops de edges estratégicos e realizar alguns cortes, como visto nas Figuras “Corte de UV 1”, “Corte de UV 2” e “Corte de UV 3”.

Figura 93 – Corte de UV 1

Fonte: Elaborado pelo autor (2023)

Figura 94 – Corte de UV 2

Fonte: Elaborado pelo autor (2023)

Figura 95 – Corte de UV 3

Fonte: Elaborado pelo autor (2023)

No fim, basta realizar o Unfold e o Layout.

Figura 96 – UV Layout

Fonte: Elaborado pelo autor (2023)

Repita o mesmo processo na parte debaixo. Observe as Figuras “Corte de UV 4”, “Corte de UV 5” e “Corte de UV 6”.

Figura 97 – Corte de UV 4

Fonte: Elaborado pelo autor (2023)

Figura 98 – Corte de UV 5

Fonte: Elaborado pelo autor (2023)

Figura 99 – Corte de UV 6

Fonte: Elaborado pelo autor (2023)

Ao finalizar, selecione os 3 objetos e aplique Unfold e Layout para organizar a UV.

Figura 100 – UV Desorganizada

Fonte: Elaborado pelo autor (2023)

Figura 101 – UV com Layout

Fonte: Elaborado pelo autor (2023)

### 1.5 Criando materiais

Os materiais são essenciais para criar uma cena 3D realista e são usados em conjunto com as luzes e câmeras para criar imagens ou animações finais. No Maya, os materiais são aplicados aos objetos usando o Hypershade, que é um editor gráfico de materiais e texturas, onde você pode criar, ajustar e conectar diferentes tipos de materiais aos seus objetos 3D. Essa flexibilidade permite que os artistas controlem a aparência de seus modelos 3D de maneira detalhada e precisa.

Para criar um material, antes precisamos deletar o histórico do objeto. Vá em Edit > Delete by Type > History.

Figura 102 – Deletando histórico

Fonte: Elaborado pelo autor (2023)

Para criar o material vá em Assign Favorite Material e clique em Lambert (Figura “Criando Material”).

Figura 103 – Criando material

Fonte: Elaborado pelo autor (2023)

No Attribute Editor teremos o menu de edição do Material, onde é possível logo no começo dar um nome melhor ao material.

Figura 104 – Nomeando material

Fonte: Elaborado pelo autor (2023)

Clique na opção Color e altere para alguma cor que você goste. No exemplo, irei usar o amarelo.

Figura 105 – Cor do material

Fonte: Elaborado pelo autor (2023)

Figura 106 – Objeto com material

Fonte: Elaborado pelo autor (2023)

Repita o processo na tampa do objeto. No exemplo, criei um material branco.

Figura 107 – Material da tampa

Fonte: Elaborado pelo autor (2023)

Figura 108 – Objeto finalizado com material

Fonte: Elaborado pelo autor (2023)

Para finalizar o projeto, vamos em Mesh > Combine.

Figura 109 – Combine

Fonte: Elaborado pelo autor (2023)

Para exportar o arquivo para texturização, selecione o objeto, vá em File > Export Selection e uma janela se abrirá.

Figura 110 – Export Selection

Fonte: Elaborado pelo autor (2023)

Nomeie o seu arquivo e garanta que ele está no formato .FBX.

Figura 111 – FBX

Fonte: Elaborado pelo autor (2023)

Por fim, seu arquivo será exportado e estará disponível.

Figura 112 – FBX exportado

Fonte: Elaborado pelo autor (2023)

### CONCLUSÃO

A UV é um processo essencial que se posiciona como a ponte entre a modelagem e a texturização.

### REFERÊNCIAS

AUTODESK MAYA. **Autodesk Documentation**. 2024. Disponível em: <[https://help.autodesk.com/view/MAYAUL/2024/ENU/](https://help.autodesk.com/view/MAYAUL/2024/ENU/)>. Acesso em: 30 set. 2024.