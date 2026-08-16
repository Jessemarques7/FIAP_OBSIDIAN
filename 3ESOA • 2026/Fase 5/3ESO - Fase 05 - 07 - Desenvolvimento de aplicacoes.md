## Desenvolvimento de aplicações

# DESENVOLVIMENTO DE APLICAÇÕES

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

## LISTA DE FIGURAS

Figura 1 – Arduino UNO............................................................................................ 6

Figura 2 – Tweet-a-Pot.............................................................................................. 7

Figura 3 – Aplicação simples em jardins................................................................... 8

Figura 4 – Representação de um drone com Arduino.............................................. 9

Figura 5 – Modelo Raspberry-Pi 4B.......................................................................... 10

Figura 6 – Plataforma on-line Tinkercad................................................................... 12

Figura 7 – Plataforma SimulIDE................................................................................ 12

Figura 8 – Plataforma Wokwi.................................................................................... 13

Figura 9 – Plataforma on-line Tinkercad................................................................... 14

Figura 10 – Passos para a criação de conta............................................................. 14

Figura 11 – Passos para a criação de conta............................................................. 15

Figura 12 – Criação de novos circuitos..................................................................... 16

Figura 13 – Área “Aprenda” do Tinkercad................................................................. 17

Figura 14 – Circuito elétrico *versus* circuito hidráulico.............................................. 18

Figura 15 – Exemplo de protoboard.......................................................................... 20

Figura 16 – Controle de luz com potenciômetro....................................................... 23

Figura 17 – Simulação do controle de luz com potenciômetro................................. 26

Figura 18 – Controle de semáforo............................................................................. 27

Figura 19 – Alarme com sensor ultrassônico............................................................ 30

Figura 20 – Programação por blocos........................................................................ 31

Figura 21 – Simulação do alarme com sensor ultrassônico...................................... 33

Figura 22 – Inclusão do gateway IoT........................................................................ 41

Figura 23 – Tela inicial do Arduino IDE..................................................................... 43

Figura 24 – Diagrama para o pisca LED................................................................... 44

Figura 25 – Circuito real para o pisca LED............................................................... 45

Figura 26 – Código para o pisca LED....................................................................... 46

Figura 27 – Escolha da placa e porta........................................................................ 47

Figura 28 – Acesso ao monitor serial........................................................................ 49

Figura 29 – Acionamento do LED via serial.............................................................. 51

Figura 30 – Logo Node-RED..................................................................................... 53

Figura 31 – Subindo o serviço do Node-Red............................................................ 54

Figura 32 – Tela inicial do Node-Red........................................................................ 55

Figura 33 – Interface Node-Red................................................................................ 55

Figura 34 – Configuração da porta serial no Node-Red............................................ 59

Figura 35 – Exemplo de fluxo usando Node-Red..................................................... 59

Figura 36 – Detalhamento do nó inject do Node-Red............................................... 60

Figura 37 – Recebimento de dados da placa via Node-Red..................................... 60

Figura 38 – Subindo localmente o MQTT broker Mosquitto...................................... 61

Figura 39 – Fluxo Node-Red mostrando os tópicos.................................................. 62

Figura 40 – Configuração dos nodes MQTT via Node-Red...................................... 62

Figura 41 – Fluxo para teste do Gateway via Node-Red.......................................... 63

Figura 42 – Aba “debug” do editor de fluxo do Node-Red........................................ 63

## LISTA DE TABELAS

Tabela 1 – Componentes do projeto 1...................................................................... 24

Tabela 2 – Componentes do projeto 2...................................................................... 29

Tabela 3 – Componentes do projeto 3...................................................................... 33

## LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Exemplo de código-fonte Arduino.................................................. 25
Código-fonte 2 – Controle de luz com potenciômetro............................................... 25
Código-fonte 3 – Controle de semáforo.................................................................... 28
Código-fonte 4 – Alarme com sensor ultrassônico.................................................... 32
Código-fonte 5 – Temperatura e umidade................................................................ 48
Código-fonte 6 – Pisca LED...................................................................................... 50
Código-fonte 7 – Uso de JSON via porta Serial........................................................ 52
Código-fonte 8 – Conversão de um timestamp em uma data pré-formatada........... 56
Código-fonte 9 – Controle de led e luminosidade via Node-Red.............................. 58

## SUMÁRIO

1 DESENVOLVIMENTO DE APLICAÇÕES ............................................................. 6

1.1 Algumas aplicações com Arduino....................................................................... 7
1.2 Arduino *versus* Raspberry-Pi .............................................................................. 10
1.3 Alguns pré-requisitos........................................................................................... 11
1.4 Efetuando o cadastro no Tinkercad.................................................................... 13
1.5 Treinar é preciso ................................................................................................. 16
1.6 Circuitos elétricos................................................................................................ 17
1.7 Placa protoboard, matriz de contato ou breadboard........................................... 19
1.8 Os sensores........................................................................................................ 20
1.9 Desenvolvimento de projetos.............................................................................. 21
1.9.1 Projeto 1 – Controle de luz com potenciômetro............................................... 21
1.9.2 Projeto 2 – Controle de semáforo.................................................................... 27
1.9.3 Projeto 3 – Alarme com sensor ultrassônico.................................................... 29
1.10 Construção do gateway com o MQTT............................................................... 34
1.10.1 Sobre o MQTT................................................................................................ 34
1.10.2 Sobre o CoAP................................................................................................ 38
1.10.3 Construção do gateway.................................................................................. 40
1.10.4 Arduino IDE.................................................................................................... 42
1.10.5 Compilando o primeiro programa................................................................... 44
1.10.5.1 Inserindo uma nova biblioteca..................................................................... 47
1.10.5.2 Enviando os dados via serial....................................................................... 49
1.10.5.3 Uso de JSON .............................................................................................. 51
1.10.6 Apresentação do Gateway............................................................................. 53
1.10.6.1 Sobre os nós do Node-Red......................................................................... 56
1.10.6.2 Comunicação com o Node-Red.................................................................. 56
1.10.6.3 Usando o broker MQTT............................................................................... 61
1.11 Concatenando as ideias apresentadas............................................................. 63
REFERÊNCIAS......................................................................................................... 65

## 1 DESENVOLVIMENTO DE APLICAÇÕES

O Arduino foi criado em 2005 por um grupo de pesquisadores italianos do *Interaction Design Institute of Ivrea* a partir da necessidade de se obter um microcontrolador acessível aos alunos para a utilização em projetos de robótica, dados a dificuldade e o alto custo para trabalhar com as soluções existentes até então. O Arduino UNO nada mais é do que a junção de um hardware – a placa-mãe, um microcontrolador Microchip AVR – com um software IDE (*Integrated Development* *Environment*, ou Ambiente de Desenvolvimento Integrado) implementado para ajudar de forma simples na prototipação eletrônica de sistemas interativos. De forma simplificada, o seu funcionamento é como o de um computador que armazena entradas e saídas de dados para criar sistemas automatizados. Baseadas no conceito *open source*, as placas Arduino possuem sensores que são vendidos em módulos, permitindo uma fácil prototipação e a customização da solução para cada tipo de projeto.

Figura 1 – Arduino UNO

Fonte: Arduino (2023)

Atualmente, o Arduino é uma plataforma completa para a construção de um sistema automatizado eletrônico, com hardware e software integrados e fáceis de

usar, o que permite a pessoas sem conhecimento técnico criarem suas próprias soluções.

## 1.1 Algumas aplicações com Arduino

Para ilustrar os níveis e os tipos de aplicações em que o Arduino está presente, apresentamos o Tweet-a-Pot, que pode ser observado na figura abaixo, em que um tweet enviado usando uma hashtag específica dá o comando para que uma cafeteira programada faça o seu café.

Figura 2 – Tweet-a-Pot

Fonte: Tweet-a-Pot (2020)

Mudando um “pouquinho os ares” e aproveitando esse trocadilho, outra aplicação interessante está no setor de irrigação de plantas acionado por um circuito que mede a temperatura e o grau de intensidade de luz, que passou a ser chamado de Garduino (a junção das palavras Garden e Arduino) e que pode ser observado na

Figura “Aplicação simples em jardins” abaixo.

Figura 3 – Aplicação simples em jardins

Fonte: Garduino (2020)

Agora veja como fica um drone montado utilizando Arduino. Nesse caso, utilizamos um Arduino embarcado no drone e outro no controle de velocidade dos motores, além de um no controle da estabilidade do drone no ar.

Figura 4 – Representação de um drone com Arduino

Fonte: Hackaday (2022)

É só deixar a imaginação te levar pelas inúmeras possibilidades de projetos que podem ser realizados nas mais diversas áreas. A comunidade open source que utiliza Arduino é muito grande e ativa, muitos desses projetos são compartilhados na internet, onde é possível acessar os detalhes de montagem mecânica, eletrônica e de software desses projetos; por serem open source, podemos replicar, contribuir e aprender muito com eles.

**SAIBA MAIS:** Para conhecer mais, acesse os sites: [https://hackaday.io/discover](https://hackaday.io/discover) [https://create.arduino.cc/projecthub](https://create.arduino.cc/projecthub) [https://learn.adafruit.com/](https://learn.adafruit.com/) [https://learn.sparkfun.com/tutorials](https://learn.sparkfun.com/tutorials)

## 1.2 Arduino versus Raspberry-Pi

Criado em 2012 pela Raspberry-Pi Foundation para estimular o estudo de Ciências da Computação em escolas, o Raspberry-Pi é um microprocessador para auxiliar no desenvolvimento de softwares, protótipos e experimentos. Sua estrutura é pequena, do tamanho de um cartão de crédito, mas é um computador completo com porta ethernet, Wi-Fi, áudio, vídeo, USB, cartão micro SD e muito mais. O caráter aberto da plataforma, também em um conceito de hardware livre, não impõe limites em usos e aplicações. Para efeito de ilustração, observe abaixo o modelo:

Figura 5 – Modelo Raspberry-Pi 4B

Fonte: Raspberry (2023)

Ao contrário do Raspberry-Pi, as placas do Arduino são microcontroladores, não computadores completos. Eles não executam um sistema operacional, e simplesmente executam códigos interpretados pelo seu *firmware*. Você perde o acesso às ferramentas básicas que um sistema operacional fornece, mas, por outro lado, a execução direta de código simples é mais fácil e é realizada sem sobrecarga do sistema operacional, uma das vantagens dos microcontroladores. O principal objetivo das placas Arduino é a interface simples com sensores e outros dispositivos, por isso torna-se uma boa opção para projetos de hardware em

que seja necessário que as “coisas” respondam a várias leituras de sensores ou outros dispositivos. Isso pode não parecer algo substancial, mas na verdade é um sistema muito sofisticado, que permite gerenciar melhor seus dispositivos. É também adequado para a interface entre outros dispositivos e atuadores, em que um sistema operacional completo seria algo exagerado para lidar com ações simples de leitura e resposta.

## 1.3 Alguns pré-requisitos

Com o crescimento exponencial de aplicações web, em específico no ecossistema da IoT, a comunidade começou com um movimento colaborativo para compartilhar o conhecimento e, nesse sentido, surgiram boas opções de aprendizagem sem ter real necessidade da aquisição do conjunto de hardware (Arduino + sensores + atuadores), e tem-se observado que não ter acesso ao hardware é a primeira barreira encontrada para aprender a programar.

Nada melhor do que utilizar uma plataforma on-line que literalmente simula um circuito real e incorpora a programação também de acordo com o microcontrolador. Uma ferramenta de simulação amplamente utilizada, é a plataforma chamada **Tinkercad**, aplicada tanto ao design de modelos 3D em CAD, quanto para a simulação de circuitos elétricos analógicos e digitais, incluindo Arduino, desenvolvida pela empresa Autodesk. Seu uso é gratuito e fácil de usar, sendo uma das opções recomendadas para o aprendizado de Programação Embarcada por meio da linguagem C e do Arduino.

Figura 6 – Plataforma on-line Tinkercad

Fonte: Tinkercad (2020)

Outros simuladores de Arduino são SimulIDE, que, além de gratuito, pode ser utilizado off-line, ou seja, não é necessário ter conexão com a internet para conseguir utilizar esse simulador. Outra vantagem é que ele permite a comunicação do Arduino com um emulador de porta COM Virtual, dessa forma é possível realizar a comunicação do simulador com outras aplicações, como, por exemplo, outro circuito Arduino, um fluxo em Node-Red ou um script em Python.

Figura 7 – Plataforma SimulIDE

Fonte: SimuIIDE (2023)

O Wokwi é uma plataforma online de simulação que tem se destacado no cenário de ensino e desenvolvimento de eletrônica. Ele não apenas oferece simulação de placas Arduino, mas também uma variedade de componentes eletrônicos, desde os mais básicos, como LEDs e resistores, até módulos mais complexos, como displays OLED e módulos de rádio como Wi-fi.

Figura 8 – Plataforma Wokwi

Fonte: Wokwi(2023)

**SAIBA MAIS:** Para conhecer melhor esses e outros simuladores, acesse: [https://www.simulide.com/p/home.html](https://www.simulide.com/p/home.html)

[https://www.tinkercad.com/](https://www.tinkercad.com/) [https://wokwi.com/](https://wokwi.com/) [https://learn.sparkfun.com/tutorials](https://learn.sparkfun.com/tutorials)

## 1.4 Efetuando o cadastro no Tinkercad

Para acessar o Tinkercad, primeiramente você deve criar uma conta.

- Acesse o site <www.tinkercad.com>.

- Clique em “Inscrever-se” no canto superior direito da página inicial, conforme pode ser observado na figura abaixo.
Figura 9 – Plataforma on-line Tinkercad

Fonte: Tinkercad (2023)
 A partir deste ponto, é necessário seguir os passos representados na Figura
“Passos para a criação de conta” para criar sua conta, de modo simples e rápido:

Figura 10 – Passos para a criação de conta

Fonte: Tinkercad (2020)

Ao concluir o cadastro, você verá um tutorial de como funciona a ferramenta, facilitando ainda mais a criação de novos projetos, conforme é possível observar na figura a seguir.

Figura 11 – Passos para a criação de conta

Fonte: Elaborado pelo autor (2020)

O tutorial está disponível na seção “Aprenda” do website, dividido em duas categorias: 3D Design e Circuitos, com o passo a passo de como fazer os movimentos, projetos para treino e vídeos demonstrativos.

Depois de aprender como usar a ferramenta, você está pronto para começar um projeto. Ao acessar a página “Desenhos”, você terá a lista dos seus projetos – desenhos e circuitos e o botão para criar um projeto, ou, nesse caso, um novo circuito, que pode ser observado na Figura “Criação de novos circuitos”.

Observe também, na figura abaixo, que, se já existirem circuitos criados, eles aparecerão na tela principal e, além disso, é possível compartilhar o circuito e torná- lo público, com o objetivo de aumentar a comunidade de usuários e facilitar a disseminação do conhecimento.

Figura 12 – Criação de novos circuitos

Fonte: Elaborado pelo autor (2020)

## 1.5 Treinar é preciso

Embora a curiosidade para a modelagem 3D seja grande, é fundamental que o foco esteja direcionado ao aprendizado de novos circuitos eletrônicos utilizando o Arduino. E sempre que é apresentada uma nova plataforma, tudo parece bastante complexo, por esse motivo, a recomendação antes de desenvolver os projetos é de utilizar a área “Aprenda”, mais especificamente os “circuits” (circuitos). Na área “Aprenda”, existe uma divisão que apresenta aspectos básicos (componentes eletrônicos e uso do simulador), descrição dos circuitos elétricos (noção de circuitos e lei de ohm) e os projetos desenvolvidos utilizando o Arduino. A Figura “Área ‘Aprenda’ do Tinkercad” mostra o local exato em que as categorias mencionadas estão, e em cada uma delas as opções dos roteiros para que você conheça um pouco melhor a plataforma.

Figura 13 – Área “Aprenda” do Tinkercad

Fonte: Tinkercad (2020)

## 1.6 Circuitos elétricos

Ao trabalhar com o Arduino UNO, é essencial compreender conceitos básicos de eletrônica, como tensão e corrente elétrica. O Arduino UNO opera com uma lógica de 5 volts, e suas portas de saída são capazes de fornecer uma corrente máxima de 40 mA. Para uma compreensão mais profunda e informações detalhadas sobre suas especificações, é aconselhável consultar as folhas de dados fornecidas pelo fabricante do microcontrolador.

A energia elétrica flui através do movimento dos elétrons livres, presentes nos materiais condutores elétricos, e provocada por uma elevação do potencial elétrico em um ponto desse condutor. A diferença no potencial elétrico de um ponto a outro chamamos diferença de potencial ou tensão elétrica. Já a vazão de cargas elétricas, que se movimentam dentro do condutor em um certo ponto, chama-se corrente elétrica.

Para que a energia elétrica seja utilizada, é preciso criar uma diferença de potencial, que por sua vez imporá uma corrente elétrica a um material condutor. E a energia elétrica é usada por meio de um circuito elétrico; nele, a corrente elétrica está sempre circulando em razão de um fornecimento ininterrupto de tensão elétrica.

Figura 14 – Circuito elétrico *versus* circuito hidráulico

Fonte: Ponto Ciência (2020)

A Figura “Circuito elétrico *versus* circuito hidráulico” apresenta uma analogia bem interessante entre um circuito elétrico e um circuito hidráulico, e de acordo com ela, no circuito hidráulico, a energia hidráulica transformada em outras formas de energia pelos moinhos dependerá da diferença de potencial gravitacional entre os reservatórios. Já no circuito elétrico, a energia elétrica transformada em calor e luz por uma lâmpada dependerá da diferença de potencial elétrico entre os terminais de cada lâmpada.

## 1.7 Placa protoboard, matriz de contato ou breadboard

Protoboard consiste em uma placa didática composta de uma matriz de contatos, que permite a construção de circuitos sem a necessidade de efetuar a solda dos componentes. Tal fato permite que seja efetuada uma série de experimentos com os mesmos componentes, como se fosse um quebra-cabeça que pode ser montado e desmontado com rapidez e segurança. Observe atentamente a Figura “Exemplo de protoboard” abaixo e veja que cada fileira de 5 orifícios na coluna central forma uma trilha conectada e isolada das demais trilhas, e cada coluna de orifícios nas trilhas laterais forma uma trilha de alimentação, e está toda conectada. Geralmente, elas são ligadas à tensão de alimentação (5V) ou ao terra (GND ou 0V). As seguintes “regras de ouro” são muito importantes quando o assunto é a montagem de circuitos em protoboard:

- Dois terminais de componentes plugados à mesma trilha estão eletricamente conectados.
- Nunca conectar dois terminais de um mesmo dispositivo na mesma trilha, pois assim eles estarão em curto-circuito.

Figura 15 – Exemplo de protoboard

Fonte: Dreaminc (2020)

## 1.8 Os sensores

Os sensores ou transdutores são elementos que “percebem” o ambiente à sua volta, essa percepção ocorre porque os sensores são capazes de converter energia de uma natureza em outra, ou seja, um sensor consegue converter o valor de uma grandeza química, mecânica e biológica, dentre outras, em valores de grandeza elétrica. A grandeza física convertida em energia elétrica dos sensores pode ser classificada em dois tipos: sensores analógicos ou sensores digitais. Os sensores analógicos conseguem capturar um fenômeno físico e transformá- lo em um sinal elétrico (tensão ou corrente), que varia de forma análoga ao fenômeno.

Em geral, esses sensores não geram sua própria fonte de alimentação, por isso dependem do fornecimento externo de tensão para alimentação da energia do sensor, que varia de acordo com o fenômeno que está sendo medido. Por exemplo, um microfone é um transdutor eletroacústico, pois transforma a variação da pressão atmosférica em uma corrente elétrica que varia da mesma forma. E, para capturar a medida do sensor, os circuitos digitais como o Arduino precisam medir o valor analógico da amplitude da energia elétrica e processar de forma digital,

esse processo se chama conversor analógico para digital ou ADC (Analog to Digital Converter). Os sensores digitais, por sua vez, produzem sinais discretos – ou seja, podem assumir dois valores em seu sinal de saída ao longo do tempo –, que podem ser interpretados como 0 ou 1 pelos circuitos digitais como o Arduino. Sensores simples como um sensor de presença, sensor fim de curso ou botão enviam informações de status 0 ou 1. Outros sensores que convertem informações mais complexas como temperatura, umidade, acelerômetro, giroscópio, medidor de CO e de gás butano, dentre outros, enviam as informações em um protocolo de comunicação, que pode ser serial, I2C, SPI, entre outros.

## 1.9 Desenvolvimento de projetos

A partir do conhecimento inicial da plataforma Tinkercad e da criação de uma conta de usuário, é chegado o momento de desenvolver alguns projetos, que de forma linear são apresentados e descritos ao longo do texto, assim como o aumento do nível de complexidade computacional e de arquitetura de hardware (sensores e atuadores). Nos próximos tópicos, serão apresentados respectivamente cada um dos projetos e seus respectivos códigos-fontes, seguidos de uma demonstração dos resultados dentro da plataforma.

## 1.9.1 Projeto 1 – Controle de luz com potenciômetro

Dando início ao processo de montagem do circuito e simulação, tem-se o projeto envolvendo o controle de luz (LED) por meio de um potenciômetro (componente eletrônico que possui resistência elétrica ajustável por meio de um botão do tipo sintonizador). Antes de descrever o circuito, neste primeiro projeto é fundamental apontar as regiões da plataforma responsáveis por algumas funcionalidades que estão presentes na imagem abaixo (Figura 16 – Controle de luz com potenciômetro”):

- ***Circuit view*** (visualização do circuito): região demarcada com a cor vermelha, essa funcionalidade retorna para o visual do circuito.

- ***Components list*** (lista dos componentes): região demarcada com a cor verde. Quando acionada, mostra a lista dos componentes utilizados no projeto, algo bem útil e que orienta a compra dos elementos eletrônicos para um projeto no mundo real.
- ***Code*** (código): esta região, demarcada com a cor marrom, é fundamental para a interface entre o Arduino e os sensores e atuadores, e nela será inserido o código desenvolvido usando um conjunto de funções C / C ++ que podem ser utilizadas.
- ***Start Simulation*** (iniciar a simulação): região demarcada com a cor amarela, é responsável pela simulação em tempo real do projeto, e quando acionada, apresenta dinamicamente os estados dos sensores e atuadores, além de seus efeitos visuais. Siga o modelo apresentado pela Figura “Controle de luz com potenciômetro”
para que o circuito esteja em conformidade. É importante observar que, ao lado direito da figura, estão visíveis alguns componentes utilizados, como o Arduino UNO, o potenciômetro, o LED e o resistor, além da protoboard, é claro. Toda construção é baseada na escolha dos componentes por meio do *drag and* *drop* (ou clicar e arrastar) do mouse, bastando posicioná-los na protoboard; se por um acaso errar a escolha, basta utilizar a tecla ESC para deixar de selecionar o respectivo componente. O formato visual dos cabos coloridos (ou jumpers macho-macho) é obtido dando-se um duplo clique no mouse para possibilitar seus desvios da protoboard e do Arduino.

Figura 16 – Controle de luz com potenciômetro

Fonte: Elaborado pelo autor (2020)

Ainda usando o circuito acima, é importante notar que o cabo de cor preta representa o “terra” (GND), o cabo de cor vermelha representa o VCC (5V) e o cabo de cor verde representa o valor analógico de 0 a 1023 que é enviado para o Arduino (entrada analógica A0). O resistor em série com o LED servirá para impedir a sua sobrecarga, evitando que ele queime; e o LED, por sua vez, está conectado na porta digital ~D10. E o fato de ligar em uma porta digital com o símbolo ~ é porque as portas digitais (GPIO) marcadas com um ~ (til) possuem a capacidade de servir de saída do tipo PWM – Pulse-Width Modulation. Uma saída PWM alterna automaticamente períodos em que ela está ligada (HIGH) e em que está desligada (LOW). A proporção do tempo em que a saída está ligada em relação ao tempo total do ciclo é chamada de *Duty Cycle*, e varia de 0 a 100%, ou, no caso, de 0 a 255.

Retomando a composição do circuito e aproveitando-se da funcionalidade “Components list”, a tabela abaixo reúne todos para facilitar a identificação e a futura aquisição dos componentes.

Tabela 1 – Componentes do projeto 1

Fonte: Elaborada pelo autor (2020)

O próximo passo, após o desenho do circuito, é o de desenvolver o código responsável pelo envio e recebimento dos dados pelo Arduino e a atuação de acordo com a necessidade do projeto. Antes de implementar o código, é importante mostrar a estrutura mínima para o funcionamento. No caso do Arduino, são essenciais:

- **Função void setup():** chamada no início da execução do programa, deve configurar os dispositivos a serem usados.
- **Função void loop():** executada dentro do laço principal de execução, é chamada enquanto a placa estiver ligada.
- **Classe Serial:** representa a classe que se comunica com o computador hospedeiro por meio da porta USB/serial.
- **Função delay(milissegundos):** pausa a execução por X milissegundos. Observe, pelo código-fonte a seguir, como está representada a estrutura básica
para o funcionamento do Arduino:

void setup() { Serial.begin(9600); } void loop() { Serial.println("Hello, World!"); delay(1000); } Código-fonte 1 – Exemplo de código-fonte Arduino

Fonte: Elaborado pelo autor (2020)

Após as explicações sobre os elementos do circuito, é chegado o momento de efetuar a simulação, e para tal é preciso antes clicar em “Code”, copiar e colar o seguinte código: float entrada; int led=10; float saida;

void setup() { Serial.begin(9600); pinMode(led,OUTPUT); }

void loop() { entrada=analogRead(A0); saida=map(entrada,0,1023,0,255); analogWrite(led,saida); Serial.print("Entrada : "); Serial.print(entrada ); Serial.print("Saida : "); Serial.println(saida); delay(1000);

} Código-fonte 2 – Controle de luz com potenciômetro

Fonte: Elaborado pelo autor (2020)

O código-fonte acima demonstra como declarar e inicializar variáveis, como é o caso da variável LED, que recebe o valor 10 (indicando a porta digital ~D10), e a variável entrada (porta analógica A0), que recebe os valores vindos do potenciômetro.

Figura 17 – Simulação do controle de luz com potenciômetro

Fonte: Elaborado pelo autor (2020)

A função analogWrite() envia para a porta ~D10 o valor mapeado de 0 até 1023 para 0 até 255, o final do código efetua a exibição dos valores na saída pela porta serial com o comando Serial.print(saída), seguido de um intervalo de 1 segundo delay(1000), repetindo o processo enquanto o dispositivo estiver ligado. Chegando quase ao fim da execução do projeto, é preciso clicar em Start Simulation, e em Serial Monitor (na parte inferior, logo abaixo do código) para visualizar o resultado final, representado pela figura, por meio de um corte especial mostrando somente o código-fonte e a saída serial. Com o processo de simulação acontecendo, você pode “brincar” e alterar os valores do potenciômetro, fazendo o movimento circular para aumentar e diminuir os valores, fazendo com que o resultado apresentado na saída serial seja consequentemente alterado.

## 1.9.2 Projeto 2 – Controle de semáforo

Neste projeto, será mostrado o princípio de funcionamento do controle semafórico, usando-se LEDs das cores amarela, verde e vermelha, bem como resistores, para que os respectivos LEDs associados não queimem.

Figura 18 – Controle de semáforo

Fonte: Elaborado pelo autor (2020)

O código utilizado com a exemplificação de um semáforo pode ser obtido no código-fonte a seguir:

//** Definições **// int vermelho=7; //definição da porta para o led vermelho int amarelo=4; //definição da porta para o led amarelo int verde=2; //definição da porta para o led verde //** Programa **// void setup() { pinMode(verde,OUTPUT); //direcionar a porta verde pinMode(amarelo,OUTPUT); //direcionar a porta amarela pinMode(vermelho,OUTPUT); //direcionar a porta vermelha }

void loop() { digitalWrite(verde,HIGH); //acender o led verde delay(5000); //esperar 5 segundos digitalWrite(verde,LOW); //apagar o led verde delay(500); digitalWrite(verde,HIGH); //acender o led verde delay(500); //esperar meio segundo digitalWrite(verde,LOW); //apagar o led verde delay(500); //aguardar meio segundo digitalWrite(verde,HIGH); //acender o led verde delay(500); //esperar meio segundo digitalWrite(verde,LOW); //apagar o led verde delay(500); //esperar meio segundo

digitalWrite(amarelo,HIGH); //acender o led amarelo delay(500); //esperar meio segundo digitalWrite(amarelo,LOW); //apagar o led amarelo delay(500); //aguardar meio segundo digitalWrite(amarelo,HIGH); //acender o led amarelo delay(500); //aguardar meio segundo digitalWrite(amarelo,LOW); //apagar o led amarelo delay(500); //aguardar meio segundo digitalWrite(amarelo,HIGH); //acender o led amarelo delay(500); digitalWrite(amarelo,LOW); //apagar o led amarelo delay(500); //aguardar meio segundo

digitalWrite(vermelho,HIGH);//acender o led vermelho delay(5000); //esperar 5 segundos digitalWrite(vermelho,LOW); //apagar o led vermelho delay(500); //aguardar meio segundo } Código-fonte 3 – Controle de semáforo

Fonte: Elaborado pelo autor (2020)

O princípio de funcionamento do programa leva em consideração o acendimento do LED por meio da função digitalWrite() nas portas digitais 2, 4 e 7,

cada uma delas representando uma cor. E o acendimento do LED é seguido de uma função que o mantém acesso por alguns segundos, de acordo com a necessidade de espera do motorista para seguir viagem ou aguardar a sua vez. É importante lembrar que, para visualizar alguma saída, é preciso gerar a impressão para a interface serial, caso contrário, é difícil identificar algum problema quanto aos valores recebidos por meio dos sensores. Novamente, no sentido de oferecer uma lista com os elementos utilizados, e também pelo fato de o circuito ser bastante simples, utilizando a funcionalidade “Components List”, é possível gerar a tabela a seguir:

Tabela 2 – Componentes do projeto 2

Fonte: Elaborada pelo autor (2020)

## 1.9.3 Projeto 3 – Alarme com sensor ultrassônico

Este projeto leva em consideração um sensor de distância usando ultrassom, e que, de acordo com a distância do objeto, dispara um sinal sonoro enquanto o objeto estiver em um perímetro de alcance. De um modo geral, é bastante simples e será dada ênfase a não somente encaminhar a programação usando texto, como também utilizar o conceito de programação em blocos, típico do aplicativo Scratch do MIT. Observe a Figura “Alarme com sensor ultrassônico” a seguir, que mostra o circuito utilizado para a execução do projeto.

Figura 19 – Alarme com sensor ultrassônico

Fonte: Elaborado pelo autor (2020)

Quanto ao desenvolvimento do código, a plataforma não somente permite a inserção usando texto, pois, além do texto, é possível usar a notação de programação em blocos, facilitando o desenvolvimento para aqueles que ainda estão começando com a parte de programação. Portanto, vale a pena apresentar essa funcionalidade. Clicando-se na funcionalidade Code, são permitidas três opções, usar código, blocos, ou simultaneamente os dois, porém não é permitido alterar de um para o outro sem que ocorra a perda do que já existe, portanto é fundamental seguir uma linha no desenvolvimento. Caso seja escolhida a opção Blocks, a seguinte estrutura será oferecida para você, e que pode ser explorada de acordo com os itens: *Output, Input, Control, Math,* *Notation* e *Variables*. Elementos estes que estão presentes quando o código é criado manualmente. A utilização da programação em blocos já faz a geração do código para ser executado no Arduino, portanto não é possível fazer alterações nele, e isso faz com que todos os comentários e a estrutura estejam sempre na língua inglesa, o que, por sinal, não é um impedimento para a aprendizagem. Com o intuito de mostrar o modo de programação por blocos, a Figura “Programação por blocos”, abaixo, ilustra como seria a organização visual e sequencial para a execução do projeto.

Figura 20 – Programação por blocos

Fonte: Elaborado pelo autor (2020)

Tratando-se do código-fonte a seguir, gerado pela programação por blocos, é possível notar que o acionamento do “*buzzer*” (elemento sonoro) acontece quando a distância de algum objeto é menor do que 15 centímetros e dura enquanto o objeto estiver nesse perímetro.

O projeto assemelha-se a um sistema de detecção de obstáculos inserido nas extremidades dos carros para indicar ao motorista que algo se aproxima quando a manobra acontece.

long readUltrasonicDistance(int pin) { pinMode(pin, OUTPUT); // limpa o trigger, pin como saida digitalWrite(pin, LOW); // pin em nivel lógico baixo (LOW) delayMicroseconds(2); //delay de 2 micro seg. // coloca pin em nivel lógico Alto (HIGH) digitalWrite(pin, HIGH); delayMicroseconds(10); // delay de 10micro seg. digitalWrite(pin, LOW); //pin em nivel lógico baixo (LOW) pinMode(pin, INPUT); //configura o pin como entrada. // Lê o pino e retorna com o tempo de duração do pulso return pulseIn(pin, HIGH); }

void setup() { pinMode(3, INPUT); pinMode(5, OUTPUT); }

void loop() { if (15 > 0.01723 * readUltrasonicDistance(3)) { tone(5, 523, 1000); // toca a nota dó (C5 = 523 Hz) delay(1000); // delay de 1seg } } Código-fonte 4 – Alarme com sensor ultrassônico

Fonte: Elaborado pelo autor (2022)

E quanto ao resultado visual? Como fazer para ter a percepção de que um objeto se aproxima? Nesse caso, é interessante mostrar que, ao clicar no componente PING1 (sensor ultrassônico), é possível aproximar e distanciar um objeto para que a condição prevista no código aconteça, proporcionando testes extremamente próximos ao mundo real. Observe, na Figura “Simulação do alarme com sensor ultrassônico” a seguir, o resultado visual e sensorial em um determinado momento, quando a condição de acionamento do alarme acontece.

Figura 21 – Simulação do alarme com sensor ultrassônico

Fonte: Elaborado pelo autor (2020)

E para finalizar a apresentação do projeto, segue a lista com os componentes utilizados para realizá-lo, a partir da tabela:

Tabela 3 – Componentes do projeto 3

Fonte: Elaborada pelo autor (2020)

## 1.10 Construção do gateway com o MQTT

Antes de implementar a solução que enviará os dados para uma plataforma na nuvem, é preciso apresentar alguns protocolos responsáveis pelas trocas de mensagens entre dispositivos **IoT** e a Internet. Em particular, são detalhados dois protocolos de mensagens que atendem as necessidades dos dispositivos **IoT**. O primeiro deles, denominado *Message Queuing* *Telemetry Transport* (MQTT), é antigo para os padrões de hoje, e teve sua origem em

1999. E o segundo, o de aplicação restrita (CoAP ou *Constrained Application* *Protocol*), é relativamente novo e está ganhando notoriedade atualmente. E se de um lado existem os protocolos, de outro deve haver um conjunto de regras que norteiam o formato das mensagens trocadas pelos respectivos protocolos, e nesse sentido é importante introduzir o papel dos servidores de rede. Os servidores da rede podem se comunicar com os dispositivos ou as aplicações conectadas por diversos protocolos de mensagens que funcionam bem para comandos simples. Dentro do conceito de simplicidade, são necessários protocolos novos, mais leves e que não exijam grande quantidade de recursos, como é o caso dos protocolos MQTT e CoAP, que atendem essas necessidades por meio de tamanhos reduzidos no formato e no gerenciamento das mensagens, além da menor sobrecarga. Em termos de formato, as mensagens trocadas nesse contexto, em geral, são estruturadas de acordo com regras que permitem o uso de interpretadores padrão:
- **XML**: campos do documento definidos por meio de markups.
- **HTML**: subconjunto do XML usado para páginas web.
- **JSON**: documento definido como um objeto JavaScript.
## 1.10.1 Sobre o MQTT

A IBM criou o protocolo MQTT (*Message Queue Telemetry Transport*, ou Fila de Mensagem para Transporte de Telemetria) para comunicações via satélite com

equipamentos de campo de petróleo. O MQTT tinha confiabilidade e baixa potência em seu núcleo e, portanto, fazia todo o sentido ser aplicado às redes de **IoT**. O protocolo MQTT é muito simples para publicação e recebimento de mensagens, e bastante apropriado para dispositivos com alta latência e baixa largura de banda de comunicação, o que significa que “algo” publica mensagens em algum lugar e outro “algo” subscreve, recebendo as mensagens publicadas. Nesse tipo de protocolo, não há comunicação direta entre o emissor e o receptor da mensagem, ou seja, a comunicação não é ponto a ponto. A leveza do protocolo, que usa cabeçalhos de poucos bytes, torna-o adequado para a comunicação de objetos no cenário da Internet das Coisas. O processo de comunicação é feito com um servidor, representado por um aplicativo que recebe as mensagens publicadas e as entrega aos subscritores correspondentes. Tal servidor é chamado de *broker* (intermediário ou corretor, em português). Os clientes MQTT são as pontas da comunicação, podendo enviar ou receber mensagens por meio das operações:

- **Publish**: um cliente MQTT publica uma mensagem com determinado tópico.
- **Subscribe**: um cliente se cadastra no servidor para receber cópias de mensagens com determinado tópico. Em linhas gerais, o protocolo MQTT apresenta uma série de pontos fortes,
entre eles:

- **Modelo publicar / assinar modelo**: o modelo “pub / sub” do MQTT tem bom escalonamento e pode ser eficiente em termos de energia. Os nós da rede publicam dados e outros assinam de acordo com o conteúdo, tipo ou assunto da mensagem. Geralmente, o *broker* assina todas as mensagens e, em seguida, gerencia o fluxo de informações para seus nós.
- **Desacoplamento do espaço**: embora o nó e o intermediário precisem ter o endereço IP um do outro, os nós podem publicar informações e assinar as informações publicadas de outros nós sem nenhum conhecimento um do outro, já que tudo passa pelo intermediário central. Isso reduz a sobrecarga

que pode acompanhar as sessões e portas TCP e permite que os nós finais operem independentemente uns dos outros.

- **Desacoplamento do tempo**: um nó pode publicar suas informações, independentemente dos estados de outros nós. Outros nós podem, então, receber os dados publicados do intermediário quando eles estiverem ativos. Isso permite que os nós permaneçam em stand by, mesmo quando outros nós estiverem publicando mensagens diretamente relevantes para eles.
- **Desacoplamento de sincronização**: um nó que está no meio de uma operação não é interrompido para receber uma mensagem publicada para a qual está inscrito. A mensagem é enfileirada pelo intermediário até que o nó receptor seja concluído com sua operação existente. Isso economiza corrente de operação e reduz operações repetidas, evitando interrupções de operações em andamento ou “estados sonolentos”.
- **Segurança**: o MQTT usa TCP não criptografado e não é seguro para uso imediato, no entanto, como usa o TCP, ele pode e deve usar a segurança de Internet TLS / SSL. O TLS é um método muito seguro para criptografar o tráfego, mas também é intensivo em recursos para clientes leves em razão do handshake necessário e do aumento da sobrecarga de pacotes. Para redes nas quais a energia é uma prioridade muito alta e a segurança é muito menor, criptografar apenas a carga útil do pacote pode ser suficiente.
- **Níveis de Qualidade de Serviço (QoS) MQTT**: o termo “QoS” significa outras coisas fora do MQTT. No MQTT, os níveis 0, 1 e 2 de “QoS” descrevem níveis crescentes de entrega garantida de mensagens.
- **MQTT QoS Nível 0 (no máximo uma vez)**: comumente conhecido como “Disparar e esquecer”, trata-se de um único estouro de transmissão sem garantia de chegada de mensagem. Pode ser usado para mensagens altamente repetitivas ou mensagens que não são de missão crítica.
- **MQTT QoS Nível 1 (pelo menos uma vez)**: este nível tenta garantir que uma mensagem seja recebida pelo menos uma vez pelo destinatário pretendido. Quando uma mensagem publicada é recebida e entendida pelo destinatário pretendido, ela reconhece a mensagem com uma mensagem de confirmação (PUBACK) endereçada ao nó de publicação. Até o PUBACK

ser recebido pelo publicador, ele armazena a mensagem e a retransmite periodicamente. Esse tipo de mensagem pode ser útil para um desligamento de nó não crítico.

- **MQTT QoS Nível 2 (exatamente uma vez)**: este nível tenta garantir que a mensagem seja recebida e decodificada pelo destinatário pretendido. É o nível de QoS mais seguro e confiável do MQTT. O editor envia uma mensagem anunciando que tem uma mensagem de nível 2 de QoS. O destinatário pretendido reúne o anúncio, decodifica-o e indica que está pronto para recebê-la. O editor retransmite sua mensagem. Depois que o destinatário a entende, ela conclui a transação com uma confirmação. Esse tipo de mensagem pode ser útil para ligar ou desligar luzes ou alarmes em uma casa. Do mesmo modo que os pontos fortes são citados, é imprescindível saber que
existem gargalos ou pontos fracos no que se refere ao uso do protocolo MQTT, e, entre eles, tem-se:

- **Broker central**: o uso de um intermediário central pode ser uma desvantagem para sistemas **IoT** distribuídos. Por exemplo, um sistema pode começar pequeno com um controle remoto e o fechamento de uma janela com persianas, não necessitando, portanto, de um intermediário central. Então, à medida que o sistema cresce, por exemplo adicionando sensores de segurança, lâmpadas ou outras persianas, a rede naturalmente cresce e se expande, e pode ter necessidade de um intermediário central. No entanto, nenhum dos nós individuais deseja assumir o custo e a responsabilidade, pois exige recursos, software e complexidade que não são essenciais para a função do nó final.
- **TCP**: o TCP foi originalmente projetado para dispositivos com mais recursos de memória e processamento, que podem estar disponíveis em uma rede leve, como é o caso da **IoT**. Por exemplo, o protocolo TCP exige que as conexões sejam estabelecidas em um processo de *handshake* de várias etapas antes que as mensagens sejam trocadas. Isso aumenta o tempo de ativação e de comunicação e reduz a vida útil da bateria em longo prazo.

Além disso, no TCP, é ideal para dois nós de comunicação manterem seus soquetes TCP abertos um para o outro continuamente com uma sessão persistente, o que pode ser difícil com dispositivos com restrição de energia e recursos.

## 1.10.2 Sobre o CoAP

Conforme definido pelo IETF, o CoAP é para “uso com nós restritos e redes restritas (por exemplo, baixa potência, com perdas)”. A comunidade ***Eclipse*** também suporta CoAP como um padrão aberto e, assim como o MQTT, o CoAP é comercialmente suportado e cresce rapidamente entre provedores de **IoT**.

O CoAP é um protocolo cliente/servidor e fornece um modelo de interação “solicitação/relatório” individual, e ao contrário do MQTT, que foi adaptado às necessidades de **IoT**, o IETF especificou o CoAP desde o início para oferecer suporte a **IoT** com mensagens leves para dispositivos restritos operando em um ambiente restrito. O CoAP é projetado para interoperar com o HTTP e a Web RESTful por meio de proxies simples, tornando-o compatível com a Internet. E novamente, assim que um protocolo é apresentado, é importante citar os pontos fortes e fracos.

## Pontos fortes:

- **UDP nativo**: o CoAP é executado sobre o UDP (*User Datagram Protocol*, ou Protocolo de Datagrama de Usuário), que é inerentemente e intencionalmente menos confiável do que o TCP, dependendo das mensagens repetitivas para confiabilidade em vez de conexões consistentes. Por exemplo, um sensor de temperatura pode enviar uma atualização a cada poucos segundos, mesmo que nada tenha mudado de uma transmissão para a próxima. Se um nó receptor perder uma atualização, a próxima chegará em poucos segundos e, provavelmente, não será muito diferente da primeira.
- **Suporte multicast**: uma rede CoAP é inerentemente um para um, no entanto ela suporta requisitos multicast de um para muitos ou de muitos

para muitos. Isso é inerente ao CoAP porque é construído sobre o IPv6, que permite o endereçamento multicast para dispositivos além dos endereços IPv6 normais.

- **Segurança**: CoAP usa o DTLS sobre o protocolo de transporte UDP. Como o TCP, o UDP não é criptografado, mas pode e deve ser aumentado com o DTLS.
- **Descoberta de recursos/serviços**: o CoAP usa URI para fornecer uma apresentação padrão e expectativas de interação para os nós da rede. Isso permite um grau de autonomia nos pacotes de mensagens, uma vez que os recursos do nó de destino são parcialmente compreendidos por seus detalhes de URI. Em outras palavras, um nó sensor alimentado por bateria pode ter um tipo de URI, enquanto um atuador de controle de fluxo alimentado por linha pode ter outro. Os nós que se comunicam com o nó do sensor alimentado por bateria podem ser programados para esperar tempos de resposta mais longos, informações mais repetitivas e tipos de mensagem limitados. Os nós que se comunicam com o atuador de controle de fluxo acionado por linha podem ser programados para esperar mensagens ricas e detalhadas em um ritmo muito rápido.
- **Comunicação assíncrona**: dentro do protocolo CoAP, a maioria das mensagens é enviada e recebida usando o modelo request/report; no entanto, outros modos de operação permitem que os nós sejam um pouco desacoplados. Por exemplo, o CoAP tem um mecanismo de “observação” simplificado semelhante ao pub/sub do MQTT, que permite que os nós observem outros sem ativá-los ativamente. Como não existem somente pontos fortes em todo e qualquer protocolo, é
chegado o momento de mostrar os pontos fracos do protocolo CoAP. **Pontos fracos:**

- **Maturidade padrão**: o MQTT é atualmente um padrão mais maduro e estável do que o CoAP. Para muitos desenvolvedores de **IoT**, é mais fácil colocar uma rede MQTT em funcionamento muito rapidamente do que uma rede semelhante usando o CoAP. Por esse motivo, o CoAP tem um tremendo momento de mercado e está evoluindo rapidamente para fornecer

uma base padronizada. É provável que a CoAP atinja um nível de estabilidade e maturidade similar ao do MQTT no curto prazo.

- **Confiabilidade e previsibilidade da mensagem (nível de QoS)**: a “confiabilidade” do CoAP é a QoS do MQTT. Ele fornece um método muito simples de fornecer uma mensagem “confirmable” e uma mensagem “non- confirmable”. A primeira é confirmada com uma mensagem (ACK) do destinatário pretendido. Ou seja, confirma que a mensagem foi recebida, mas não confirma que o seu conteúdo foi decodificado corretamente ou de forma alguma. Uma mensagem não confirmada é “disparar e esquecer”.
## 1.10.3 Construção do gateway

Conforme citado anteriormente, um gateway **IoT** é um dispositivo intermediário entre sensores e dispositivos e os aplicativos que criam valor a partir de seus dados e acesso. O gateway permite coletar e transportar, com segurança, dados dos dispositivos, usuários remotos e aplicativos para atender a uma necessidade específica. Como é de conhecimento comum, o ecossistema **IoT** é formado por muitos componentes ou camadas. A camada inferior contém os sensores e os dispositivos usados para medir o mundo e efetuar mudanças. O gateway atua como um intermediário seguro entre esses sensores e dispositivos e a nuvem (por meio de redes e, eventualmente, persistência em um sistema de armazenamento). A camada superior lida com o monitoramento e o gerenciamento geral do ecossistema da **IoT**, com análises dos dados coletados e persistentes, incluindo aplicativos e o valor que o ecossistema da **IoT** expõe. Observe a Figura “Inclusão do gateway IoT” a seguir, que ilustra o posicionamento do que é conhecido como gateway **IoT**:

Figura 22 – Inclusão do gateway IoT

Fonte: IOT Learners (2020)

A partir deste momento, para a construção de um gateway será necessário não somente conhecer a parte de programação para o Arduino, mas também saber um pouco da linguagem de programação JavaScript. A importância disso reside no fato de que o envio dos dados será feito usando a interface serial do computador em que o Arduino está acoplado para um servidor Node.js, isto é, um ambiente de execução em tempo real para a linguagem JavaScript, com foco na execução de programas no lado do servidor. A sequência didática obedecerá a um processo de recapitular os elementos do Arduino, mas dessa vez não por meio da plataforma Tinkercad, e sim utilizando uma IDE (*Integrated Development Environment*, ou Ambiente de Desenvolvimento Integrado) chamada Arduino IDE, que pode ser obtida em: <[https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software)>. Depois de apresentar um pouco sobre o ambiente de desenvolvimento, será preciso conhecer alguns conceitos a respeito da linguagem JavaScript e como habilitar um servidor Node.js para que o Node-Red seja utilizado como parte da estruturação do gateway.

É importante lembrar também do papel do gateway na **IoT**: prover, de modo simples e eficiente, com alta disponibilidade, serviços que demandem pouco esforço computacional.

## 1.10.4 Arduino IDE

Para exercitar os conceitos estudados utilizando uma placa física de Arduino, é preciso instalar uma IDE adequada. Ainda que você não possua a placa ou não tenha interesse em eletrônica, aproveite as próximas páginas deste conteúdo para se familiarizar com as abordagens apresentadas. O Arduino IDE é uma aplicação multiplataforma escrita em Java e derivada dos projetos Processing e Wiring, inclui um editor de código com recursos de realce de sintaxe e capaz de compilar e carregar programas para a placa de forma rápida e transparente. Assim que o editor Arduino IDE estiver instalado, é importante ter um primeiro contato com a interface, pois, mesmo simples, suas funcionalidades devem ser bem conhecidas. Ao iniciar o aplicativo, a tela que será visualizada pode ser comparada com a Figura “Tela inicial do Arduino IDE” a seguir.

Figura 23 – Tela inicial do Arduino IDE

Fonte: Elaborado pelo autor (2020)

De um modo abrangente, as funcionalidades presentes no Arduino IDE são:

- **Arquivo**: item que reúne as possibilidades de criar, salvar, abrir exemplos existentes, definir algumas preferências do editor e imprimir o código atual.
- **Editar**: neste item é possível atuar diretamente na edição do código, aumentando ou diminuindo a fonte, localizando caracteres e melhorando a exibição do código por meio de indentação.
- **Sketch**: é uma espécie de parte central da IDE, pois neste item é possível compilar, incluir bibliotecas e carregar o código diretamente no Arduino.
- **Ferramentas**: neste item é possível escolher a placa pelo gerenciador de placas, usar o monitor serial para verificar os dados enviados pela serial, fazer a atualização de *firmware* da placa e identificar qual porta serial está sendo utilizada pela placa.
- **Ajuda**: trata-se de um tutorial elaborado em html com uma vasta e detalhada explicação sobre a IDE, somada aos conceitos de programação para o Arduino.

## 1.10.5 Compilando o primeiro programa

Para que seja possível executar todos os procedimentos contidos no texto, é preciso ter “em mãos” alguns dispositivos e componentes eletrônicos, dentre eles um Arduino UNO, resistores e sensores. O primeiro exemplo, somente para ilustrar, está relacionado com o acendimento de um LED, e pela Figura “Diagrama para o pisca-LED” a seguir, tem-se uma exemplificação de como ele precisa ser montado.

Figura 24 – Diagrama para o pisca LED

Fonte: Elaborado pelo autor (2020)

Para que o circuito funcione, é necessário ligar o Arduino na interface USB do microcomputador, e já ter a montagem em que o LED fica inserido em série com o resistor (330 ohms).

**DICA:** O papel do resistor é evitar a sobrecarga de tensão no LED, impedindo que queime; com relação ao LED, o seu polo positivo ou Anodo deve ser ligado à porta controladora, enquanto o Catodo ou polo negativo, deve ser ligado ao GND (*ground*, ou terra).

Observe, na Figura “Circuito real para o pisca-LED” a seguir, a montagem final do circuito, faltando apenas o código que enviará os comandos do Arduino para o acionamento do LED.

Figura 25 – Circuito real para o pisca LED

Fonte: Elaborado pelo autor (2020)

Para finalizar e fazer efetivamente o LED piscar, é preciso ter o código escrito em C para ser enviado ao Arduino, e nada mais adequado neste momento do que utilizar o próprio editor do Arduino IDE, conforme pode ser visto adiante.

Figura 26 – Código para o pisca LED

Fonte: Elaborado pelo autor (2020)

Antes de enviar o código, é preciso acessar a funcionalidade “Ferramentas”, conforme a exemplificamos na Figura “Escolha da placa e porta” a seguir, e selecionar a placa e a porta corretamente, pois, caso isso não seja feito, haverá um erro e o código não será enviado para o Arduino.

Figura 27 – Escolha da placa e porta

Fonte: Elaborado pelo autor (2020)

Depois de ter escolhido a placa e a porta corretamente, é preciso carregar o código por meio da funcionalidade Sketch e da opção carregar. Quando a mensagem indicar “carregado”, significa que o código foi gravado no Arduino e que ele passa a cumprir o que estiver determinado; no caso, o LED vermelho acenderá por 1 segundo e apagará por 1 segundo, criando o efeito de piscar enquanto o Arduino estiver ligado e enquanto um novo código não for inserido na placa.

## 1.10.5.1 Inserindo uma nova biblioteca

De acordo com o sensor que precisa ser utilizado no projeto, é necessário incluir uma biblioteca para seu pleno funcionamento. E como fator motivador para entender tal necessidade, será introduzido um novo projeto que utilizará o sensor de umidade e temperatura DHT, cuja biblioteca pode ser obtida em: <[http://hobbyist.co.nz/sites/default/files/WeatherStation/DHT.zip](http://hobbyist.co.nz/sites/default/files/WeatherStation/DHT.zip)>. Após descompactar o arquivo na pasta “libraries”, que, por sua vez, encontra- se na pasta Arduino, geralmente no diretório Documentos, é preciso reiniciar o Arduino IDE para que seja colocado o seguinte código-fonte:

//Sensor de umidade e temperatura DHT11 #include <dht.h> #define dht_dpin A1 //Pino DATA do Sensor ligado na porta Analogica A1

## dht DHT; //Inicializa o sensor

void setup() { Serial.begin(9600); delay(1000);//Aguarda 1 seg antes de acessar as informações do sensor }

void loop() { DHT.read11(dht_dpin); //Lê as informações do sensor Serial.print("Umidade = "); Serial.print(DHT.humidity); Serial.print(" % "); Serial.print("Temperatura = "); Serial.print(DHT.temperature); Serial.println(" Celsius ");

//Efetuar a leitura a cada 2 segundos delay(2000); } Código-fonte 5 – Temperatura e umidade

Fonte: Elaborado pelo autor (2020)

Observe que, na segunda linha do código, é feito o uso de uma diretiva *include* <dth.h>, que tem o papel de literalmente incluir todo o conteúdo do arquivo em questão, fazendo com que, a partir desse momento, o acesso ao sensor fique transparente e aconteça por meio de funções, como DHT.read11(dht_dpin), a qual efetua a leitura da umidade e da temperatura, para que, em seguida, sejam impressas por DHT.temperature e DHT.humidity.

Para visualizar a saída pela interface da IDE, é preciso clicar em “Ferramentas”, e depois acessar “Monitor serial”, conforme a Figura “Acesso ao Monitor serial” a seguir.

Figura 28 – Acesso ao monitor serial

Fonte: Elaborado pelo autor (2020)

## 1.10.5.2 Enviando os dados via serial

A API do Arduino possui algumas funções que efetuam a leitura dos caracteres disponíveis na porta serial de acordo com alguma regra, dentre elas, as funções Serial.parseInt() e Serial.parseFloat()leem a porta serial em busca de um número inteiro ou ponto flutuante, e caso caracteres não numéricos sejam encontrados, eles são pulados. Tais funções aguardam por um tempo pré-especificado (1 segundo por padrão) por mais caracteres até retornarem o valor definitivo, mas que pode ser alterado pela função Serial.setTimeout(int milisseg), e caso não seja possível decodificar um número, o resultado é 0 (zero), o que pode gerar confusões no programa. Já a função Serial.readBytesUntil() lê caracteres provenientes da porta serial, escrevendo em um vetor de caracteres, e termina quando o caractere de terminação for detectado, o tamanho máximo for lido ou o tempo de espera por mais texto acabar. Tal função na íntegra pode ser vista desta forma: Serial.readBytesUntil(char terminador, char buffer[], int tamanho).

Para testar o envio de dados ao Arduino via serial, o circuito representado na

Figura “Circuito real para o pisca LED” receberá um novo código, o Código-fonte

“Pisca LED” abaixo, desta vez fazendo o acionamento do LED pelo Monitor serial. const int LED = 3; char nextChar = 0; void setup() { Serial.begin(9600); pinMode(LED,OUTPUT); } void loop() { if (Serial.available() > 0) { // lê o byte disponível na porta serial: nextChar = Serial.read(); if(nextChar == 'P') { //Lê o próximo inteiro vindo da serial int valor = Serial.parseInt(); //Atenção: em caso de erro o valor lido será 0 analogWrite(LED,valor); Serial.println(String("Potencia do LED: ") + valor); } } } Código-fonte 6 – Pisca LED

Fonte: Elaborado pelo autor (2020)

Ainda considerando o Código-fonte “Pisca LED”, observe que somente o valor enviado pela serial deverá receber inicialmente um caractere P, seguido de um número inteiro entre 0 e 255, sendo 0 para o LED desligado e 255 para o LED com toda a intensidade. Qualquer valor intermediário deixará o LED parcialmente aceso, com uma intensidade proporcional. Depois de carregar o código no Arduino, é possível fazer o acionamento do LED segundo a imagem abaixo, que, no caso, faz o acionamento com a potência máxima do LED, ao inserir o valor “P255” seguido do acionamento da tecla ENTER.

Figura 29 – Acionamento do LED via serial

Fonte: Elaborado pelo autor (2020)

## 1.10.5.3 Uso de JSON

Ao invés de modificar o comportamento de um atuador usando a porta serial, o mais recomendável seria ter um programa no computador que se comunicasse com o Arduino também via porta serial e que, além disso, fornecesse um serviço para que o próprio Arduino pudesse ser controlado remotamente, por algum protocolo para a troca de dados de sensores e comandos para os atuadores.

Para formatar as mensagens e garantir que uma ampla gama de programas consiga se comunicar com o Arduino, o formato JSON, ou *JavaScript Object Notation*, entra de forma bem apropriada. De um modo geral, JSON é um formato leve de troca de dados (serialização), de fácil leitura e escrita por humanos e máquinas, e parte da especificação de 1999 do JavaScript, que codifica e decodifica JSON nativamente, somado ao fato de ser um formato de texto completamente independente de linguagem. Na linguagem de programação C (utilizada para o Arduino), existem várias bibliotecas para a codificação e a decodificação de JSON, porém nem todas são otimizadas para rodar no Arduino. A biblioteca que será utilizada para a construção do gateway é a Arduino JSON (JSON Arduino, 2020), que relaciona objetos JSON com a estrutura de dados de

dicionário do C, que, por sua vez, relaciona uma chave (ou índice) a um rótulo, acrescentando dinamicamente elementos, como:

- meuDic["nome"] = "Reinaldo Belizario"; //Acrescenta um elemento.
- long valor = meuDic["idade"]; // Lê o elemento idade. Para usar a API, a primeira providência é importar o seu cabeçalho no código,
trazendo na primeira linha do programa: #include <ArduinoJson.h>. É importante verificar se no diretório *libraries* existe também um diretório ArduinoJson contendo o arquivo ArduinoJson.h, senão o código abaixo não será carregado. #include <ArduinoJson.h> const int LED = 3; const int LUZ = A1; const int TAMANHO = 200; //define buffer de 200bytes void setup() { Serial.begin(9600); Serial.setTimeout(10); //1000ms é muito tempo pinMode(LED,OUTPUT); } void loop() { if (Serial.available() > 0) { //Lê o texto disponível na porta serial: char texto[TAMANHO]; char nextChar = 0; nextChar = Serial.read(); if(nextChar == 'P') { //Lê o próximo inteiro vindo da serial int valor = Serial.parseInt(); analogWrite(LED,valor); } Serial.readBytesUntil('\n', texto, TAMANHO); //Grava o texto recebido como JSON StaticJsonBuffer<TAMANHO> jsonBuffer; JsonObject& json = jsonBuffer.parseObject(texto); if(json.success() && json.containsKey("led")) { analogWrite(LED, json["led"]); } } StaticJsonBuffer<TAMANHO> jsonBuffer; JsonObject& json = jsonBuffer.createObject(); json["luz"] = analogRead(LUZ); json.printTo(Serial); Serial.println(); delay(1000); } Código-fonte 7 – Uso de JSON via porta Serial

Fonte: Elaborado pelo autor (2020)

O código acima exibirá no Monitor serial o formato JSON do valor lido por meio do sensor de luminosidade, e se no próprio Monitor serial for inserido P200 seguido do acionamento da tecla ENTER, o LED receberá o valor 200 e terá a intensidade respectiva, chegando ao máximo de 255.

## 1.10.6 Apresentação do Gateway

O Node-RED, originalmente desenvolvido pela IBM e agora mantido pela JS Foundation, é uma ferramenta poderosa e amplamente utilizada para criar aplicações de Internet das Coisas, conectando dispositivos, APIs e serviços. Sua popularidade deve-se à sua abordagem visual de programação, permitindo que as aplicações sejam estruturadas como fluxos de dados, e sua versatilidade, operando localmente, na nuvem ou em dispositivos como Raspberry Pi, BeagleBone e Android.

Figura 30 – Logo Node-RED

Fonte: Node-RED (2023)

A instalação é simples, mas antes de realizar a instalação do Node-Red é necessário realizar a instalação do NodeJS, recomendo instalar a versão LTS mais recente, diretamente do site oficial ([https://nodejs.org/en/](https://nodejs.org/en/)). De forma bem simplificada, o Node-Red tem uma ferramenta para edição dos fluxos que roda no próprio browser, sendo possível exportar e importar fluxos no formato JSON usando o menu de opções. E para instalá-lo, é preciso, dentro do prompt de comando digitar: npm install -g --unsafe-perm node-red, e para subir o serviço na sequência é preciso digitar node-red.

Se tudo estiver correto, o resultado apresentado será equivalente ao reportado pela Figura “Subindo o serviço do Node-Red” a seguir.

Figura 31 – Subindo o serviço do Node-Red

Fonte: Elaborado pelo autor (2020)

Todo o procedimento, a partir do momento que o servidor Node-Red estiver funcionando, será realizado pelo navegador, então o endereço <[http://localhost:1880](http://localhost:1880)> significa atingir o resultado visual como da imagem abaixo.

Figura 32 – Tela inicial do Node-Red

Fonte: Elaborado pelo autor (2020)

O Node-Red é baseado em uma programação visual para montar fluxos de processamento de ligando os nós.

Figura 33 – Interface Node-Red

Fonte: Node-Red (2023)

A “aba de nós” é a nossa caixa de ferramentas, onde encontramos os `nodes` que temos à disposição para realizar nossos “fluxos”. Podemos arrastar os nós da aba de nós para o ambiente de desenvolvimento, é desta forma que montamos os “fluxos”.

## 1.10.6.1 Sobre os nós do Node-Red

De um modo geral, existem basicamente três tipos de “nodes”:

- **Entrada**: que emite mensagens a partir de eventos de entrada.
- **Processamento**: que converte mensagens de entrada em mensagens de saída.
- **Saída**: que envia a mensagem de entrada para ser consumida em algum lugar. Dentre os nós de processamento, podemos também criar funções JavaScript
genéricas que podem manipular os campos da mensagem como se desejar, como a conversão de um timestamp em uma data pré-formatada:

function(msg) { msg.payload = new Date(msg.payload).toString(); return msg; } Código-fonte 8 – Conversão de um timestamp em uma data pré-formatada

Fonte: Elaborado pelo autor (2020)

## 1.10.6.2 Comunicação com o Node-Red

Podemos utilizar o Node-Red para comunicação com outros dispositivos de forma simples e prática, para realizar uma comunicação com a porta serial, é necessário instalar o pacote chamado **node-red-node-serialport.** Existem 2 formas de realizar a instalação de pacotes. Por linha de comando: npm install -g --unsafe-perm node-red- node-serialport.

Interface gráfica: abrir o menu do Node-RED clicando no botão superior direito que são três traços ≡ e em ‘*Manage Palette*’, isso irá abrir uma aba onde você

verá todos os nós instalados, na aba ‘*Nodes*’, e poderá instalar novos nós pela aba ‘*Install*’. Clicando na aba ‘*Install*’, digite ‘arduino’, para buscar pelos nós de Arduino. Na lista abaixo, selecione o ‘node-red-node-serialport’ clicando no botão ‘*install*’. Um pop- up irá abrir, pressione ‘*Install*’ novamente para instalar e aguarde sua conclusão. A captura da porta serial completa a leitura quando:

- recebe um caractere de terminação (default: '\n'), ou
- estoura o tempo limite (timeout) para novos caracteres, ou
- estoura o número máximo de caracteres que podem ser lidos. O node de saída para a porta serial envia apenas o campo **msg.payload**,
podendo ser configurado um caractere de terminação, e quando o Arduino é a fonte de dados, é representado no Node-Red como um *node* de **entrada** do tipo *serial port* (a **saída** de dados do Arduino é usada como **entrada** de dados pelo Node-Red). Na configuração da porta serial, fundamentalmente, alguns itens devem ser considerados:

- O nome da porta serial deve ser o mesmo do local onde o Arduino está conectado.
- A velocidade de comunicação deve ser a mesma velocidade do Arduino, geralmente 9600 *baud*.
- Caso o Arduino envie quebras de linhas após cada dado enviado, podemos deixar que a porta serial dispare a cada vez que encontrar o caractere \n. Os próximos exemplos serão viáveis quando o código-fonte abaixo for
carregado no Arduino. Observe que há muita proximidade com o código visto anteriormente.

#include <ArduinoJson.h> const int LED = 3; const int LUZ = A1; const int TAMANHO = 200; void setup() { Serial.begin(9600); Serial.setTimeout(10); //1000ms é muito tempo pinMode(LED,OUTPUT); } void loop() { if (Serial.available() > 0) { //Lê o texto disponível na porta serial: char texto[TAMANHO]; char nextChar = 0; nextChar = Serial.read(); if(nextChar == 'P') { //Lê o próximo inteiro vindo da serial int valor = Serial.parseInt(); analogWrite(LED,valor); } Serial.readBytesUntil('\n', texto, TAMANHO); //Grava o texto recebido como JSON StaticJsonBuffer<TAMANHO> jsonBuffer; JsonObject& json = jsonBuffer.parseObject(texto); if(json.success() && json.containsKey("led")) { analogWrite(LED, json["led"]); } } StaticJsonBuffer<TAMANHO> jsonBuffer; JsonObject& json = jsonBuffer.createObject(); json["luz"] = analogRead(LUZ); json.printTo(Serial); Serial.println(); delay(1000); } Código-fonte 9 – Controle de led e luminosidade via Node-Red

Fonte: Elaborado pelo autor (2020)

Novamente citando o detalhamento do node serial, é possível visualizar pela

Figura “Configuração da porta serial no Node-Red”, a seguir, quais as opções viáveis

pelo Node-Red:

Figura 34 – Configuração da porta serial no Node-Red

Fonte: Elaborado pelo autor (2020)

E como ficam as trocas de dados com o Arduino? A forma mais simples de comunicação do Node-Red com o Arduino é injetando diretamente os comandos JSON através do node “inject” e verificar diretamente a saída com o node “debug”, como mostramos a seguir:

Figura 35 – Exemplo de fluxo usando Node-Red

Fonte: Elaborado pelo autor (2020)

Com o objetivo de deixar mais claro como é feito o controle de um led da placa, pode ser visto por meio da imagem que se segue, na qual o node do tipo `inject`` é detalhado, mostrando como o valor no formato JSON deve ser inserido.

Figura 36 – Detalhamento do nó inject do Node-Red

Fonte: Elaborado pelo autor (2020)

Se por um lado o envio de dados para a placa está ilustrado, de outro a figura a seguir explicita o modo como os dados são recebidos por ela, e através de um *node* *debug* o valor pode ser exibido no lado direito do navegador, ao deixar o *módulo debug* *habilitado.*

Figura 37 – Recebimento de dados da placa via Node-Red

Fonte: Elaborado pelo autor (2020)

## 1.10.6.3 Usando o broker MQTT

O objetivo neste ponto é mostrar como implementar a troca de mensagens usando o protocolo MQTT, e para isso, é importante ter um *broker* ou MQTT server. O Mosquitto é um Broker MQTT que roda localmente e para utilizá-lo, é preciso fazer o download do arquivo em <[http://www.steves-internet-guide.com/wp-](http://www.steves-internet-guide.com/wp-) content/uploads/mos1.14.7z> e descompactar o arquivo no diretório c:\mosquitto. Usando o prompt de comando do MSDOS e acessando a pasta c:\mosquitto, é fácil rodar o serviço, digitando: mosquito -v, de acordo com a imagem abaixo.

Figura 38 – Subindo localmente o MQTT broker Mosquitto

Fonte: Elaborado pelo autor (2020)

O ponto final para este conteúdo é mostrar como fazer a troca de mensagens usando o *broker,* que por sinal utiliza a porta 1883, o que também pode ser observado na figura acima. Podemos utilizar um Broker MQTT remoto que opera em nuvem pública ou privada. Como exemplo, HiveMQ, RabittMQ dentre outros. E como criar o fluxo relativo ao gateway? Por meio de dois tópicos envolvendo a publicação e a subscrição:

- Publica as leituras do sensor de luminosidade na forma numérica (0 a 1023): fiap/mqtt/luz.
- Subscreve comandos numéricos para definir o brilho do LED (0 a 255): fiap/mqtt/led.

O fluxo Node-Red relativo ao gateway pode ser observado na Figura “Fluxo Node-Red mostrando os tópicos”, a seguir, com o status “connected” indicando que o servidor MQTT está funcionando corretamente.

Figura 39 – Fluxo Node-Red mostrando os tópicos

Fonte: Elaborado pelo autor (2020)

E quanto aos nodes do tipo MQTT, como configurar? Nesse caso, é bastante simples, e pode ser observado em conjunto na Figura “Configuração dos nodes MQTT via Node-Red” abaixo, já com as configurações locais do Mosquitto Broker.

Figura 40 – Configuração dos nodes MQTT via Node-Red

Fonte: Elaborado pelo autor (2020)

E agora, como é possível testar o fluxo? Também é bastante simples, e para isso é necessário um fluxo novo, como pode ser observado abaixo.

Figura 41 – Fluxo para teste do Gateway via Node-Red

Fonte: Elaborado pelo autor (2020)

Por meio da utilização da aba “*debug*” do editor de fluxo do Node-Red, é possível exibir os envios realizados pelo PUBLISHER e, ao mesmo tempo, é possível acionar o acendimento do LED por meio do SUBSCRIBER. A parte do PUBLISHER é materializada de acordo com a Figura “Aba ‘debug’ do editor de fluxo do Node-Red”, a seguir.

Figura 42 – Aba “debug” do editor de fluxo do Node-Red

Fonte: Elaborado pelo autor (2020)

## 1.11 Concatenando as ideias apresentadas

Diante de uma avalanche de informações, foi possível mostrar como todo o processo de envio e recebimento de dados envolvendo “dispositivos conectados” funciona, desde a programação no Arduino, utilização da porta serial até a criação de

um gateway para tornar o processo mais automatizado e não dependente somente da máquina em que o Arduino está diretamente conectado. Que venha o próximo desafio, o de utilizar uma plataforma corporativa para compreender que, até o momento, foi possível construir algo artesanal, com restrições no escalonamento, na alta disponibilidade e na confiabilidade, quesitos presentes em soluções comerciais.

## REFERÊNCIAS

APLICAÇÃO simples em jardins. **Ponto Ciência**, 2020. Disponível em: <[http://pontociencia.org.br/galeria/?content%2FFisica%2FEletromagnetismo%2FAna](http://pontociencia.org.br/galeria/?content%2FFisica%2FEletromagnetismo%2FAna) logia+Eletrico-hidraulica_2_Em+serie.jpg>. Acesso em: 27 nov. 2025. ARDUINO. **Arduino UNO REV3**. [s.d.]. Disponível em: <[https://store.arduino.cc/products/arduino-uno-rev3](https://store.arduino.cc/products/arduino-uno-rev3)>. Acesso em: 27 nov. 2025. ARDUINO IDE. **Download Arduino IDE**. [s.d.]. Disponível em: <[https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software)>. Acesso em: 27 nov. 2025. DHT. **Download da biblioteca DHT**. 2020. Disponível em: <[http://hobbyist.co.nz/sites/default/files/WeatherStation/DHT.zip](http://hobbyist.co.nz/sites/default/files/WeatherStation/DHT.zip)>. Acesso em: 27 nov. 2025. DREAMINC. P**rotoboard**. [s.d.]. Disponível em: <[http://www.dreaminc.com.br/sala_de_aula/protoboard/](http://www.dreaminc.com.br/sala_de_aula/protoboard/)>. Acesso em: 27 nov. 2025. FARINARO, R. **Allarme laser fai da te con Arduino**. 2020. Disponível em: <[https://fisicisenzapalestra.com/allarme-laser-fai-da-te-con-arduino.html](https://fisicisenzapalestra.com/allarme-laser-fai-da-te-con-arduino.html)>. Acesso em: 27 nov. 2025. GITHUB. **ArduinoJSON**. 2020. Disponível em: <[https://github.com/bblanchon/ArduinoJson](https://github.com/bblanchon/ArduinoJson)>. Acesso em: 27 nov. 2025. HACKADAY: DIY Arduino based Quadcopter Drone, 2022. Disponível em: <[https://hackaday.io/project/181354-diy-arduino-based-quadcopter-drone](https://hackaday.io/project/181354-diy-arduino-based-quadcopter-drone)>. Acesso em: 27 nov. 2025. LISEMAN. **Aplicação simples em jardins**. [s.d.]. Disponível em: <[http://www.instructables.com/id/Garduino-Gardening-Arduino](http://www.instructables.com/id/Garduino-Gardening-Arduino)>. Acesso em: 27 nov.

2025. MOSQUITTO. **Instalador automático do Mosquitto Broker**. 2020. Disponível em: <[http://www.steves-internet-guide.com/wp-content/uploads/mos1.14.7z](http://www.steves-internet-guide.com/wp-content/uploads/mos1.14.7z)>. Acesso em: 27 nov. 2025. NODE-RED. **Node-Red**. 2023. Disponível em: <[http://www.nodered.org](http://www.nodered.org)>. Acesso em: 27 nov. 2025. RASPBERRY. **Modelo Raspberry-Pi B+**. 2020. Disponível em: <[https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus)>. Acesso em: 27 nov. 2025. TWEET-A-POT: Twitter enabled by a coffee pot. **Instructables**, 2020. Disponível em: <[http://www.instructables.com/id/Tweet-a-Pot-Twitter-Enabled-Coffee-Pot](http://www.instructables.com/id/Tweet-a-Pot-Twitter-Enabled-Coffee-Pot)>. Acesso em: 27 nov. 2025.