O tempo é relativo. E as datas?

## AGORA É HORA DE CONSOLIDAR OS CONHECIMENTOS

# O TEMPO É RELATIVO. E AS DATAS?

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Observando a posição do sol................................................................... 6

Figura 2 – Sistema solar ........................................................................................... 7

Figura 3 – Ano em que os países adotaram o calendário Gregoriano...................... 8

Figura 4 – Edição 9198 do The London Gazette...................................................... 9

Figura 5 – Mapa de TimeZone.................................................................................. 37

### LISTA DE TABELAS

Tabela 1 – Alguns ZoneIds....................................................................................... 38

### LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Duas maneiras de se criar um objeto do tipo Date........................ 12
Código-fonte 2 – Métodos úteis da classe java.util.Date.......................................... 13
Código-fonte 3 – Criando uma instância de Calendar.............................................. 14
Código-fonte 4 – Manipulando os valores de um objeto Calendar........................... 15
Código-fonte 5 – Duas maneiras de se criar um objeto do tipo LocalDate............... 18
Código-fonte 6 – Período decorrido entre duas datas.............................................. 18
Código-fonte 7 – Obtendo um período negativo....................................................... 19
Código-fonte 8 – Alguns métodos básicos da classe LocalDate.............................. 20
Código-fonte 9 – Fazendo diversos cálculos com a classe LocalDate..................... 21
Código-fonte 10 – Mais opções com TemporalAdjusters.......................................... 22
Código-fonte 11 – Sistema de planejador de viagem............................................... 24
Código-fonte 12 – Import das classes necessárias................................................... 25
Código-fonte 13 – Declaração e inicialização do Scanner........................................ 25
Código-fonte 14 – Lendo as datas da viagem........................................................... 26
Código-fonte 15 – Obtendo a data atual e realizando o cálculo dos períodos.......... 26
Código-fonte 16 – Exibindo os resultados para o usuário......................................... 26
Código-fonte 17 – Fechando o recurso aberto.......................................................... 26
Código-fonte 18 – Explorando os recursos da classe LocalTime............................. 29
Código-fonte 19 – Sistema de controle de acesso.................................................... 31
Código-fonte 20 – Trabalhando com LocalDateTime e seus métodos..................... 33
Código-fonte 21 – Sistema verificador de agendamento em dias úteis e horário
comercial................................................................................................................... 36
Código-fonte 22 – Obtendo a lista ordenada de ZoneIds disponíveis...................... 38
Código-fonte 23 – Dia e hora neste exato instante em diferentes países................. 40
Código-fonte 24 – Diferença de horário em diferentes fusos horários...................... 42
Código-fonte 25 – Sistema conversor de fuso horário.............................................. 43
Código-fonte 26 – Calculando o tempo para processamento de um programa........ 45
Código-fonte 27 – Calculando o tempo trabalhado................................................... 46
Código-fonte 28 – O exato intervalo entre duas datas.............................................. 47
Código-fonte 29 – Verificando se um ano é bissexto................................................ 48
Código-fonte 30 – Monitor de tempo de estudo........................................................ 50

### SUMÁRIO

1 O TEMPO É RELATIVO. E AS DATAS? ............................................................... 6

1.1 A necessidade de medir o tempo........................................................................ 6
1.2 O calendário........................................................................................................ 7
1.3 A adoção do Calendário Gregoriano pelos países.............................................. 8
2 DATAS EM JAVA................................................................................................... 11

2.1 A classe Date...................................................................................................... 12
2.2 A classe Calendar............................................................................................... 14
3 API DE DATAS JAVA 8.......................................................................................... 16

3.1 A classe LocalDate.............................................................................................. 17
3.2 A classe LocalTime............................................................................................. 27
3.3 A classe LocalDateTime...................................................................................... 32
3.4 ZonedDateTime................................................................................................... 37
3.5 A importância do tempo decorrido...................................................................... 44
REFERÊNCIAS......................................................................................................... 51

### 1 O TEMPO É RELATIVO. E AS DATAS?

### 1.1 A necessidade de medir o tempo

Ano Novo, Vida Nova! Momento de fazer planos, atualizar metas, o início à jornada de mais uma volta que a terra, e todos nós, fazemos em torno do Sol percorrendo uma órbita elíptica. A esse fenômeno da natureza damos o nome de Translação. Já à volta que a Terra dá em torno de si própria damos o nome de rotação. A Lua é o nosso satélite natural e ela gira em torno da Terra e em torno do Sol. Desde os primórdios da existência humana na terra até os dias atuais, as mais diversas comunidades espalhadas pelo globo observam esses fenômenos.

Figura 1 – Observando a posição do sol

Fonte: University of Nebraska Lincoln (2024)

O dia, definido pela alternância cíclica da luz solar e da escuridão da noite, é a mais antiga divisão do tempo, provavelmente anterior a 8000 a.C. Mais tarde surgiram os meses, definidos originalmente pelas fases da lua. Posteriormente foi introduzido o ano, baseado no movimento aparente do sol e no ciclo das estações. A divisão do

mês em 4 semanas de 7 dias, invenção babilônica baseada em conceitos astrológicos e desenvolvida no século VII a.C., foi adotada pelos romanos, provavelmente no século I d. C. (Ribeiro, 2012).

### 1.2 O calendário

Um calendário é um sistema para contagem e agrupamento de dias que visa a atender principalmente às necessidades civis e religiosas de uma cultura. Então desde os primórdios da humanidade a construção dos calendários levaram em conta questões religiosas, comerciais, observação dos corpos celestes, clima e política. O que os mais diferentes calendários têm em comum é que são cíclicos, porém determinar as regras variavam bastante e isso já causou muita confusão. A divisão da hora em 60 minutos e do minuto em 60 segundos é uma herança dos babilônios, cujo sistema de numeração era de base sessenta, acreditando que o número de dias referente ao período de um ano era 360.

Figura 2 – Sistema solar

Fonte: Bixabay (2024)

O movimento de translação é realizado em aproximadamente 365 dias, 5 horas e 48 minutos. A translação é realizada ao mesmo tempo que a rotação. Mas percebam que essa corrida em torno do sol se inicia no globo em locais diferentes ao se comparar dois pontos distintos do mundo. Por exemplo, quando é 12h00 do dia 31/12

em Brasília no Brasil, lá em Tóquio é dada a largada para um novo ano. Isso ocorre devido à rotação que a terra faz em torno de si mesma. Todas essas medidas de tempo que utilizei no parágrafo anterior tem como referência o calendário Gregoriano, o calendário mais utilizado no mundo atualmente. Este calendário foi o substituto ao calendário Juliano organizado pelo sábio Sosígenes de Alexandria em 46 a.C. Recebeu o nome de calendário Juliano para homenagear o conquistador romano Júlio César.

### 1.3 A adoção do Calendário Gregoriano pelos países

Na verdade, no mundo, mais de um calendário é utilizado até os tempos atuais. Entretanto devido às modernas relações comerciais foi necessário padronizar. Os países europeus e suas colônias, durante o processo de padronização, chegaram a utilizar mais de um calendário em seus territórios por um período.

Figura 3 – Ano em que os países adotaram o calendário Gregoriano

Fonte: Google Imagens (2024)

Em 1752, Na Inglaterra, País de Gales, Irlanda e colônias americanas da Grã- Bretanha, houve duas mudanças de calendário. Foi um ano de muita confusão para a população. A primeira mudança ajustou o início de um novo ano do Lady Day (25 de

março) para 1.º de janeiro (o que a Escócia havia feito a partir de 1600), enquanto a segunda descartou o calendário juliano em favor do calendário gregoriano, removendo 11 dias do calendário de setembro de 1752 para fazê-lo. Para acomodar as duas mudanças de calendário, os escritores usaram a datação dupla para identificar um determinado dia, dando sua data de acordo com os dois estilos de datação. Daí em diversos documentos da época podemos ver escrito Estilo Antigo (em inglês: Old Style, abreviado O.S.) e Estilo Novo (em inglês: New Style, abreviado N.S.)

Figura 4 – Edição 9198 do The London Gazette

Fonte: London Gazette (9198): 1 de setembro de 1752

A Edição 9198 do The London Gazette, cobrindo a mudança de calendário na Grã-Bretanha. O cabeçalho da data diz: "De terça-feira, 1.º de setembro, O.S. a

sábado, 16 de setembro, N.S. 1752". A adoção ao calendário gregoriano trouxe problemas para o Reino da Grã-Bretanha, o Reino da Irlanda e o Império Britânico (incluindo grande parte do que é hoje a parte oriental dos Estados Unidos e Canadá), pois foi necessário corrigir em 11 dias. A quarta-feira, 2 de setembro de 1752, foi seguida pela quinta-feira, 14 de setembro de 1752. Reivindicações surgiram exigindo os 11 dias de diferença entre as datas. Manifestações entoavam o grito: "Dê-nos nossos onze dias".

### 2 DATAS EM JAVA

Como vimos, manipular datas e horas é uma tarefa fundamental na programação, essencial para o desenvolvimento de funcionalidades que vão desde agendamentos até registros de eventos em aplicações. Em Java, trabalhar com datas tem sido uma jornada evolutiva, marcada pela introdução e aprimoramento de diversas APIs ao longo das versões da linguagem. No início, Java oferecia a classe java.util.Date, introduzida no JDK 1.0. Esta classe representa instantes específicos no tempo, com precisão de milissegundos. Apesar de útil, Date logo mostrou suas limitações, principalmente por manipular datas e horas como um longo timestamp desde o "epoch" (1º de janeiro de 1970, 00:00:00 GMT), o que não era intuitivo para manipulação de componentes individuais de data como ano, mês e dia.

Para superar algumas dessas limitações, o JDK 1.1 introduziu a classe java.util.Calendar. Calendar ofereceu uma maneira mais flexível de manipular datas ao permitir ajustes em campos específicos como ANO, MÊS, DIA, HORA, entre outros. No entanto, Calendar ainda era complicado de usar devido à sua mutabilidade e à complexidade na manipulação de fuso horário. A necessidade de uma melhor abordagem levou ao desenvolvimento da API de Data e Hora do Java 8 (java.time), inspirada na biblioteca Joda-Time. Esta moderna API é não só imutável, o que ajuda a prevenir erros comuns em ambientes multi- thread, mas também mais intuitiva e poderosa em termos de manipulação de datas, horários, duração e períodos. Em qualquer aplicação moderna, a manipulação correta de datas e horas é crucial. Seja para calcular períodos de tempo, agendar eventos futuros, comparar datas para geração de relatórios ou registrar timestamps de atividades, uma compreensão sólida das ferramentas disponíveis para trabalhar com datas e horas é fundamental. Além disso, erros comuns como confusão de fuso horário, problemas de localidade (como começar a semana no domingo versus segunda-feira) ou até mesmo erros de cálculo de datas em anos bissextos podem causar falhas significativas em sistemas de produção. Portanto, entender como Java trata datas e usar corretamente

suas APIs não é apenas uma questão de conveniência, mas também de robustez e confiabilidade do software.

### 2.1 A classe Date

A classe java.util.Date representa um ponto específico no tempo, medido até o milissegundo. Inicialmente, foi a principal classe para a manipulação de datas e horas em Java, mas, ao longo do tempo, suas limitações levaram ao desenvolvimento de outras classes e APIs para complementá-la e, eventualmente, substituí-la. Criar uma instância de “Date” é simples e pode ser feito de várias maneiras.

import java.util.Date;

public class Main { public static void main(String[] args) { Date now = new Date(); // Captura a data e hora atual Date specificTime = new Date(1633035600000L); // Cria uma data usando um timestamp em milissegundos } }

Código-fonte 1 – Duas maneiras de se criar um objeto do tipo Date

Fonte: Elaborado pelo autor (2024)

Essas instâncias são úteis para capturar marcos temporais em aplicações, como o momento de criação de um objeto ou de realização de uma operação específica. A classe Date fornece vários métodos para comparar datas, verificar antes ou depois, e ajustar a data/hora. Alguns dos métodos mais utilizados incluem:

- boolean before(Date when) – Retorna true se o objeto Date for anterior ao Date especificado como argumento.
- boolean after(Date when) – Retorna true se o objeto Date for posterior ao Date especificado.
- int compareTo(Date anotherDate) – Compara duas datas, retornando 0 se forem iguais, um valor negativo se a Date atual for anterior à outra, e um valor positivo se for posterior. import java.util.Date; public class Main { public static void main(String[] args) {
Date date1 = new Date(); Date date2 = new Date(date1.getTime() + 10000); // 10 segundos depois System.out.println(date1.before(date2)); // true System.out.println(date1.compareTo(date2)); // negativo } }

Código-fonte 2 – Métodos úteis da classe java.util.Date

Fonte: Elaborado pelo autor (2024)

Ao longo do tempo, vários métodos de Date, como getDate(), getMonth(), e getYear(), foram depreciados devido à sua abordagem problemática e confusa em relação ao ajuste de datas. Esses métodos continuam na classe principalmente por motivos de compatibilidade com versões anteriores, mas seu uso é desencorajado em favor de classes mais robustas como Calendar ou a API java.time do Java 8. Dessa forma, não vamos nos aprofundar na classe Date.

### 2.2 A classe Calendar

Enquanto java.util.Date fornece uma representação básica de um instante específico no tempo, a classe java.util.Calendar oferece funcionalidades mais flexíveis para a manipulação detalhada de datas e horas, incluindo o suporte a fusos horários e localidades específicas. Calendar é uma classe abstrata que fornece métodos para converter entre datas e outros campos de tempo, como ANO, MÊS, DIA, HORA etc. A classe Calendar não pode ser instanciada diretamente, pois é abstrata. Em vez disso, é fornecida uma instância configurada com o fuso horário e a localidade padrão do sistema, ou configurada especificamente pelo desenvolvedor:

import java.util.Calendar; import java.util.TimeZone;

public class Main { public static void main(String[] args) { Calendar data = Calendar.getInstance(); // Usa o fuso horário e a localidade padrões Calendar dataSaoPaulo = Calendar.getInstance(TimeZone.getTimeZone("America/Sao_Paulo") ); // Especifica o fuso horário } }

Código-fonte 3 – Criando uma instância de Calendar

Fonte: Elaborado pelo autor (2024)

Esses objetos Calendar podem ser utilizados para manipular datas de forma mais precisa e conforme a localidade desejada. Calendar permite ajustes finos em campos específicos de data e hora, o que é uma vantagem significativa sobre Date. Você pode definir, adicionar ou subtrair valores em campos específicos:

Calendar cal = Calendar.getInstance(); cal.set(Calendar.YEAR, 2024); cal.add(Calendar.DAY_OF_MONTH, 5); // Adiciona 5 dias cal.roll(Calendar.HOUR, -2); // Retrocede 2 horas, sem alterar o dia

Código-fonte 4 – Manipulando os valores de um objeto Calendar

Fonte: Elaborado pelo autor (2024)

Embora Calendar seja mais poderoso que Date, ele vem com sua própria série de desafios:

- Complexidade e Performance: Calendar é notoriamente mais lento devido à sua complexidade. É importante usar Calendar apenas quando necessário.
- Imutabilidade: ao contrário das classes em java.time, Calendar é mutável, o que pode levar a bugs, especialmente em ambientes multi-thread. A classe java.util.Calendar representa um avanço em relação a Date devido à
sua capacidade de manipular campos específicos de data e hora de maneira flexível. No entanto, a complexidade e a mutabilidade de Calendar incentivam a transição para a API java.time, que será aprofundada a seguir. O entendimento de Calendar é essencial para desenvolvedores que trabalham em sistemas legados, que ainda o utilizam e não migraram para a nova API de Datas do Java.

### 3 API DE DATAS JAVA 8

Com a introdução do Java 8, uma nova e abrangente API de data e hora foi introduzida, conhecida como java.time. Inspirada pela biblioteca Joda-Time, essa API oferece uma abordagem robusta, imutável e fluída para trabalhar com datas, horários e fusos horários, superando muitas das deficiências e complexidades das classes mais antigas como java.util.Date e java.util.Calendar. A API java.time está baseada em quatro conceitos principais: imutabilidade, clareza, fluidez e segurança de fuso horário. Estas características tornam a API não só mais segura para uso em ambientes multithreading, mas também mais intuitiva e fácil de entender. Algumas das classes principais incluem:

- LocalDate: representa uma data sem hora ou fuso horário. É útil para quando você precisa manipular apenas aspectos relacionados à data (como aniversários ou datas especiais) sem se preocupar com as horas ou os fusos horários.
- LocalTime: representa uma hora sem data ou fuso horário. Ideal para quando o tempo é uma preocupação, mas a data específica não é relevante.
- LocalDateTime: combina data e hora, mas ainda sem fuso horário. É perfeito para quando você precisa de informações detalhadas sobre a data e a hora, mas sem a complexidade dos fusos horários.
- ZonedDateTime: oferece a funcionalidade completa com suporte a fuso horário. Esta classe é essencial para aplicativos que operam em múltiplos fusos horários e precisam de precisão no controle de data e hora conforme a localidade.
- Instant: representa um instante preciso no tempo, medido desde o início do Unix Time (1º de janeiro de 1970 à meia-noite GMT). Instant é útil para marcar eventos no tempo em uma escala global que é independente de fuso horário. Mas com tantas classes, qual escolher? Primeiro determine quais aspectos de data e hora você precisa, e então
selecione a classe, ou classes, que atendam a essas necessidades. Ao escolher uma

classe baseada no tempo, você primeiro decide se precisa representar o tempo humano ou o tempo de máquina. Em seguida, você identifica quais aspectos do tempo você precisa representar. Você precisa de um fuso horário? Data e hora? Apenas data? Se você precisa de uma data, você precisa de mês, dia e ano, ou de um subconjunto?

Por exemplo, você pode usar um objeto LocalDate para representar uma data de nascimento, porque a maioria das pessoas observa seu aniversário no mesmo dia, seja em sua cidade natal ou no outro lado do globo, do outro lado da linha internacional de datas. Se você estiver acompanhando a hora astrológica, então talvez queira usar um objeto LocalDateTime para representar a data e hora de nascimento, ou um ZonedDateTime, que também inclui o fuso horário.

### 3.1 A classe LocalDate

Um Objeto do tipo LocalDate pode armazenar datas sem fuso horário no sistema de calendário ISO-8601, tal como 03-12-2007. LocalDate é um objeto de data e hora imutável que representa uma data, muitas vezes vista como ano-mês-dia. Outros campos de data, tais como dia do ano, dia da semana e semana do ano, também podem ser acessados. Por exemplo, o valor "5 de outubro de 1988" pode ser armazenado em um LocalDate. import java.time.LocalDate; import java.time.Month;

### public class Main {

### public static void main(String[] args) {

LocalDate data = LocalDate.of(1988, 10, 05);

var outraData = LocalDate.of(1988, Month.OCTOBER, 5);

System.out.println(data);

System.out.println(outraData);

}

}

Código-fonte 5 – Duas maneiras de se criar um objeto do tipo LocalDate

Fonte: Elaborado pelo autor (2024)

Esta classe não armazena ou representa um horário ou fuso horário. Ao invés disso, é uma descrição da data, como usada para aniversários. Ela não pode representar um instante na linha do tempo sem informações adicionais, tais como uma compensação ou fuso horário. Para Esse fim existe a classe LocalDateTime que é muito familiar à LocalDate.

O dia 05/10/1988 foi a data a promulgação da Constituição da República Federativa do Brasil (CF/88). E se quiséssemos saber há quanto tempo utilizamos a CF/88? É simples, basta utilizar o método *between* da classe Period. Veja como:

import java.time.LocalDate; import java.time.Month; import java.time.Period;

### public class TesteCF {

### public static void main(String[] args) {

LocalDate cf = LocalDate.of(1988, Month.OCTOBER, 5);

LocalDate hoje = LocalDate.now();

//Sabendo o Período decorrido entre duas datas Period periodo = Period.between(cf, hoje);

System.out.println(periodo.getYears() + " Anos " + periodo.getMonths() + " Meses " + periodo.getDays() + " Dias");

} } Código-fonte 6 – Período decorrido entre duas datas

Fonte: Elaborado pelo autor (2024)

A classe java.time.Period por meio do método between, obtém um Período que consiste no número de anos, meses e dias entre duas datas. A data de início está incluída, mas a data final não está. O período é calculado retirando meses completos, depois calculando o número restante de dias, ajustando-

se para garantir que ambos tenham o mesmo sinal. O número de meses é então dividido em anos e meses, com base em um ano de 12 meses. Um mês é considerado se o fim do dia do mês for maior ou igual ao dia do início do mês. Por exemplo, de 2010-01-15 a 2011-03-18 é um ano, dois meses e três dias. O resultado deste método pode ser um período negativo se o final for antes do início. O sinal negativo será o mesmo em cada ano, mês e dia.

import java.time.LocalDate; import java.time.Month; import java.time.Period;

### public class TesteAnoNegativo {

### public static void main(String[] args) {

LocalDate hoje = LocalDate.of(2023, Month.JANUARY,

29);
LocalDate natal = LocalDate.of(2022, 12, 25);

//Sabendo o Período decorrido entre duas datas Period periodo = Period.between( hoje, natal);

System.out.println(periodo.getYears() + " Anos " + periodo.getMonths() + " Meses " + periodo.getDays() + " Dias");

} } Código-fonte 7 – Obtendo um período negativo

Fonte: Elaborado pelo autor (2024)

A classe LocalDate possui alguns métodos básicos para obtermos o conteúdo de uma determinada data. Como por exemplo, o mês, dia, ano. Também é possível obter a quantidade de dias que um mês possui, se o ano é bissexto entre outros. Vejamos:

import java.time.LocalDate;

### public class Main {

### public static void main(String[] args) {

LocalDate localDate = LocalDate.now();

System.out.println(localDate);

System.out.println("Dia da semana (nome): " + localDate.getDayOfWeek().name());

System.out.println("Dia da semana (ordinal): " + localDate.getDayOfWeek().ordinal());

System.out.println("Mes (nome): " + localDate.getMonthValue()); System.out.println("Mes (ordinal): " + localDate.getMonth().name()); System.out.println("Ano: " + localDate.getYear()); System.out.println("Ano bissexto: " + localDate.isLeapYear()); System.out.println("Número de dias do mês: " + localDate.lengthOfMonth()); System.out.println("Número de dias do ano: " + localDate.lengthOfYear());

}

}

Código-fonte 8 – Alguns métodos básicos da classe LocalDate

Fonte: Elaborado pelo autor (2024)

Também é possível fazer diversos cálculos com a classe LocalDate. Vamos exercitar.

import java.time.LocalDate; import java.time.temporal.TemporalAdjusters;

### public class Main {

### public static void main(String[] args) {

LocalDate hoje = LocalDate.now(); LocalDate ontem = hoje.minusDays(1); LocalDate amanha = hoje.plusDays(1); LocalDate mesQueVem = hoje.plusMonths(1); LocalDate anoQueVem = hoje.plusYears(1);

LocalDate ultimoDiaDesteMes = hoje .with(TemporalAdjusters.lastDayOfMonth());

LocalDate ultimoDiaDeDezembro = hoje .withMonth(12) .with(TemporalAdjusters.lastDayOfMonth());

System.out.println("Hoje: " + hoje); System.out.println("Ontem: " + ontem); System.out.println("Amanhã: " + amanha); System.out.println("Mes que vem: " + mesQueVem); System.out.println("Ano que vem: " + anoQueVem); System.out.println("Último dia do mês atual: " + ultimoDiaDesteMes); System.out.println("Último dia de dezembro: " + ultimoDiaDeDezembro);

} }

Código-fonte 9 – Fazendo diversos cálculos com a classe LocalDate

Fonte: Elaborado pelo autor (2024)

Reparem que no código acima utilizamos uma nova classe do pacote java.time. trata-se da classe TemporalAdjusters. Com ela é possível, como o próprio nome induz, realizar alguns ajustes para facilitar a manipulação de uma determinada data. Vamos exercitar mais um pouco o uso da classe TemporalAdjusters.

import java.time.LocalDate; import java.time.format.DateTimeFormatter; import java.time.temporal.TemporalAdjusters;

public class Main { public static void main(String[] args) {

System.out.println("Última data do mês atual: " + LocalDate.now() .with(TemporalAdjusters.lastDayOfMonth())

.format(DateTimeFormatter.ofPattern("dd/MM/yyyy")));

System.out.println("Última data de fevereiro: " + LocalDate.now() .withMonth(2) .with(TemporalAdjusters.lastDayOfMonth())

.format(DateTimeFormatter.ofPattern("dd/MM/yyyy")));

System.out.println("Última data do ano atual: " + LocalDate.now() .with(TemporalAdjusters.lastDayOfYear())

.format(DateTimeFormatter.ofPattern("dd/MM/yyyy")));

System.out.println("O Natal de " + LocalDate.now().getYear() + " será em " + LocalDate.now() .withMonth(12) .withDayOfMonth(25) .getDayOfWeek() .name() ); } } Código-fonte 10 – Mais opções com TemporalAdjusters

Fonte: Elaborado pelo autor (2024)

Se você for uma pessoa atenta percebeu que no código acima a data foi formatada para o padrão que estamos acostumados no brasil que é dd/mm/yyyy. Isso aconteceu pois utilizamos DateTimeFormatter.*ofPattern*("dd/MM/yyyy"))). A classe DateTimeFormatter também faz parte do pacote java.time e é muito utilizada.

Chegou a hora de praticar! Imagine que você é um desenvolvedor de software contratado por uma agência de viagens para criar um pequeno aplicativo que ajuda os viajantes a planejarem suas viagens com antecedência. A agência quer um sistema que permita aos usuários calcularem o número de dias que faltam até a data de início de sua viagem, além de determinar quantos dias de viagem eles têm planejados. O Objetivo é desenvolver um programa que solicite ao usuário a data de início e a data de término de sua viagem. O aplicativo deve então calcular e exibir quantos dias faltam até a viagem começar e quantos dias de viagem estão planejados. Bora lá! A seguir, apresentamos uma solução possível.

import java.time.LocalDate; import java.time.Period; import java.util.Scanner;

public class PlanejadorViagem { public static void main(String[] args) { Scanner scanner = new Scanner(System.in);

System.out.println("Informe a data de início da viagem (formato yyyy-MM-dd):"); String startDateInput = scanner.nextLine(); LocalDate startDate = LocalDate.parse(startDateInput);

System.out.println("Informe a data de término da viagem (formato yyyy-MM-dd):"); String endDateInput = scanner.nextLine(); LocalDate endDate = LocalDate.parse(endDateInput);

LocalDate today = LocalDate.now(); Period untilStart = Period.between(today, startDate); Period tripDuration = Period.between(startDate, endDate);

System.out.println("Faltam " + untilStart.getDays() + " dias, " + untilStart.getMonths() + " meses, e " + untilStart.getYears() + " anos para sua viagem começar."); System.out.println("Sua viagem terá uma duração de " + tripDuration.getDays() + " dias, " + tripDuration.getMonths() + " meses, e " + tripDuration.getYears() + " anos.");

scanner.close(); } }

Código-fonte 11 – Sistema de planejador de viagem

Fonte: Elaborado pelo autor (2024)

Vamos ver o passo a passo da implementação:

1. Importe as classes LocalDate, Period e Scanner da biblioteca Java. Você pode fazer isso de forma automática, quando utilizar as classes na implementação.

import java.time.LocalDate; import java.time.Period; import java.util.Scanner;

Código-fonte 12 – Import das classes necessárias

Fonte: Elaborado pelo autor (2024)

2. Configurar o Scanner para capturar as entradas do console, dentro do método main. Scanner scanner = new Scanner(System.in);
Código-fonte 13 – Declaração e inicialização do Scanner

Fonte: Elaborado pelo autor (2024)

3. Solicitar a data de início e término da viagem, diga o formato desejado. Primeiro recebemos a data no formato String e depois utilizamos o método parse para transformar em um objeto LocalDate.
System.out.println("Informe a data de início da viagem (formato yyyy-MM-dd):"); String entradaDataInicio = scanner.nextLine(); LocalDate dataInicio = LocalDate.parse(entradaDataInicio);

System.out.println("Informe a data de término da viagem (formato yyyy-MM-dd):"); String entradaDataTermino = scanner.nextLine(); LocalDate dataTermino = LocalDate.parse(entradaDataTermino);

Código-fonte 14 – Lendo as datas da viagem

Fonte: Elaborado pelo autor (2024)

4. Calcular o período até a viagem e duração, utilizando a classe Period, calculamos a quantidade de tempo até o início da viagem e a duração total, para isso, também é preciso de um objeto LocalDate com a data atual.
LocalDate hoje = LocalDate.now(); Period periodoAteInicio = Period.between(hoje, dataInicio); Period duracaoViagem = Period.between(dataInicio, dataTermino);

Código-fonte 15 – Obtendo a data atual e realizando o cálculo dos períodos

Fonte: Elaborado pelo autor (2024)

5. Exibir os resultados de maneira clara e amigável para o usuário.
System.out.println("Faltam " + periodoAteInicio.getDays() + " dias, " + periodoAteInicio.getMonths() + " meses, e " + periodoAteInicio.getYears() + " anos para sua viagem começar."); System.out.println("Sua viagem terá uma duração de " + duracaoViagem.getDays() + " dias, " + duracaoViagem.getMonths() + " meses, e " + duracaoViagem.getYears() + " anos.");

Código-fonte 16 – Exibindo os resultados para o usuário

Fonte: Elaborado pelo autor (2024)

6. Fechar o scanner, para evitar vazamentos de recursos. scanner.close();
Código-fonte 17 – Fechando o recurso aberto

Fonte: Elaborado pelo autor (2024)

### 3.2 A classe LocalTime

A classe LocalTime foi projetada especificamente para manipular horas independentemente de datas ou fusos horários. Esta classe é útil em contextos em que apenas o tempo é relevante, sem a necessidade de informações de data. LocalTime representa um horário do dia, com precisão de nanossegundos, e fornece uma gama de métodos para lidar com horários de maneira precisa. Essa classe é imutável e thread-safe, características que oferecem segurança e simplicidade no uso em ambientes multithreaded, evitando problemas comuns de sincronização e mutabilidade.

Vamos explorar essa classe com o código a seguir.

import java.time.LocalTime; import java.time.format.DateTimeFormatter;

public class Main { public static void main(String[] args) { // Criação de instâncias de LocalTime LocalTime agora = LocalTime.now(); LocalTime meiaNoite = LocalTime.of(0, 0); LocalTime quaseMeiaNoite = LocalTime.of(23, 59, 59); LocalTime horaAlmoco = LocalTime.parse("12:00");

// Exibindo as horas criadas System.out.println("Hora atual: " + agora); System.out.println("Meia-noite: " + meiaNoite); System.out.println("Quase meia-noite: " + quaseMeiaNoite); System.out.println("Hora do almoço: " + horaAlmoco);

// Manipulação de LocalTime LocalTime umaHoraMaisTarde = agora.plusHours(1); LocalTime dezMinutosAtras = agora.minusMinutes(10); LocalTime horaComSegundoZero = agora.withSecond(0);

// Exibindo as horas manipuladas System.out.println("Uma hora mais tarde: " + umaHoraMaisTarde); System.out.println("Dez minutos atrás: " + dezMinutosAtras); System.out.println("Hora com segundo zero: " + horaComSegundoZero);

// Comparação de horários boolean isBefore = LocalTime.of(9,

0).isBefore(horaAlmoco);
boolean isAfter = LocalTime.of(15,

0).isAfter(horaAlmoco);
// Exibindo resultados de comparações System.out.println("9h é antes do almoço? " + isBefore); System.out.println("15h é depois do almoço? " + isAfter);

// Formatação de LocalTime DateTimeFormatter formatter = DateTimeFormatter.ofPattern("HH:mm:ss");

String horarioFormatado = horaAlmoco.format(formatter);

// Exibindo a hora formatada System.out.println("Hora do almoço formatada: " + horarioFormatado); } }

Código-fonte 18 – Explorando os recursos da classe LocalTime

Fonte: Elaborado pelo autor (2024)

O código cria quatro instâncias de LocalTime: a hora atual é capturada usando o método now(), enquanto as instâncias de meia-noite e quase meia-noite são estabelecidas com o método of(), especificando as horas e minutos correspondentes. Uma quarta hora, correspondente à hora do almoço, é gerada a partir de uma string formatada por meio do método parse().

A seguir demonstramos como manipular os objetos LocalTime. Primeiro adicionamos uma hora à hora atual utilizando plusHours(1), subtraímos dez minutos com minusMinutes(10) e ajustamos o segundo para zero com withSecond(0). Essas operações exemplificam como os horários podem ser ajustados de acordo com as necessidades específicas, sem alterar a originalidade do objeto devido à imutabilidade da classe. Comparamos diferentes instâncias de LocalTime para verificar relações temporais, como se um horário ocorre antes ou depois de outro. Essas verificações são realizadas através dos métodos isBefore() e isAfter(), que são extremamente úteis em lógicas condicionais dentro de aplicações, como verificar a validade de um horário de entrada ou a ordem de eventos programados. Finalmente, formatamos um objeto LocalTime usando DateTimeFormatter. Este utilitário permite converter LocalTime em uma string de acordo com um padrão definido, neste caso "HH:mm:ss", que é prático para a representação legível de horários.

Agora o seu desafio é implementar um sistema de controle de acesso baseado em horários. O sistema permitirá que o usuário defina horários de acesso permitidos e, em seguida, verifique se uma tentativa de acesso está dentro do horário permitido. Requisitos:

1. Permitir que o usuário configure horários de acesso permitidos.
2. Solicitar ao usuário que insira um horário de tentativa de acesso.
3. Verificar se a tentativa está dentro dos horários permitidos e informar o resultado. Pense no passo-a-passo da lógica da implementação, desenvolva o programa
e realize os testes! É dessa forma que evoluímos na programação. Vamos ver uma solução possível! Mas antes, tente implementar a sua solução.

import java.time.LocalTime; import java.util.Scanner;

public class SistemaControleAcesso { public static void main(String[] args) { Scanner scanner = new Scanner(System.in);

// Configuração dos horários de acesso permitido System.out.println("Defina o horário de início do acesso permitido (HH:mm):"); String horarioInicioInput = scanner.nextLine(); LocalTime horarioInicio = LocalTime.parse(horarioInicioInput);

System.out.println("Defina o horário de término do acesso permitido (HH:mm):");

String horarioFimInput = scanner.nextLine(); LocalTime horarioFim = LocalTime.parse(horarioFimInput);

// Solicitação do horário de tentativa de acesso System.out.println("Insira o horário da tentativa de acesso (HH:mm):"); String tentativaAcessoInput = scanner.nextLine(); LocalTime tentativaAcesso = LocalTime.parse(tentativaAcessoInput);

// Verificação e informação do resultado if (!tentativaAcesso.isBefore(horarioInicio) && !tentativaAcesso.isAfter(horarioFim)) { System.out.println("Acesso Permitido."); } else { System.out.println("Acesso Negado."); }

// Encerramento do programa scanner.close(); } }

Código-fonte 19 – Sistema de controle de acesso

Fonte: Elaborado pelo autor (2024)

Vamos explorar detalhadamente cada etapa do sistema:

- **Importação de Classes:** o código inicia importando as classes necessárias da biblioteca java.time e java.util, que são LocalTime para manipulação de horários e Scanner para entrada de dados do usuário.
- **Configuração dos Horários Permitidos:** o programa solicita ao usuário para definir os horários de início e término em que o acesso é permitido. Esses horários são capturados como strings e convertidos para o tipo LocalTime.
- **Solicitação de Tentativa de Acesso:** em seguida, o programa pede ao usuário para inserir o horário da tentativa de acesso, que também é capturado como string e convertido para LocalTime.
- **Verificação de Acesso:** o horário da tentativa de acesso é comparado com os horários de início e término permitidos. Se a tentativa de acesso ocorrer dentro do intervalo permitido, o programa exibe "Acesso Permitido". Caso contrário, exibe "Acesso Negado".
- **Encerramento:** por fim, o programa encerra a entrada de dados fechando o scanner, liberando os recursos utilizados. Agora pense em outras aplicações que podem ser criadas utilizando horários!
### 3.3 A classe LocalDateTime

Quando precisamos de precisão sobre a ocorrência de um evento específico, saber o momento exato em que aconteceu é essencial. Para trabalhar com datas e horários, Java disponibiliza a classe LocalDateTime.

import java.time.LocalDateTime; import java.time.Month; import java.time.format.DateTimeFormatter;

public class Main { public static void main(String[] args) { // Criação de instâncias de LocalDateTime LocalDateTime agora = LocalDateTime.now(); LocalDateTime dataEspecifica = LocalDateTime.of(2024, Month.JANUARY, 29, 15, 30);

LocalDateTime dataDeString = LocalDateTime.parse("2024-01-29T15:30:00");

// Exibindo as datas criadas System.out.println("Data e hora atual: " + agora); System.out.println("Data e hora específica: " + dataEspecifica); System.out.println("Data e hora de uma string: " + dataDeString);

// Manipulação de datas LocalDateTime amanha = agora.plusDays(1); LocalDateTime semanaPassada = agora.minusWeeks(1); LocalDateTime meiaNoite = agora.withHour(0).withMinute(0);

// Exibindo as datas manipuladas System.out.println("Amanhã: " + amanha); System.out.println("Semana passada: " + semanaPassada); System.out.println("Hoje à meia-noite: " + meiaNoite);

// Comparação de instâncias de LocalDateTime boolean isFuture = agora.isBefore(dataEspecifica); boolean sameMoment = agora.isEqual(dataDeString);

// Exibindo resultados de comparações System.out.println("Agora é antes da data específica? " + isFuture); System.out.println("Agora é o mesmo momento que 'dataDeString'? " + sameMoment);

// Formatação e análise DateTimeFormatter formatador = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm:ss"); String dataFormatada = agora.format(formatador); LocalDateTime dataAnalisada = LocalDateTime.parse(dataFormatada, formatador);

// Exibindo a data formatada e reanalisada System.out.println("Data formatada: " + dataFormatada); System.out.println("Data analisada: " + dataAnalisada); } } Código-fonte 20 – Trabalhando com LocalDateTime e seus métodos

Fonte: Elaborado pelo autor (2024)

A classe LocalDateTime é rica em métodos que facilitam a manipulação de datas e horas de forma eficiente e intuitiva. O exemplo demonstra alguns dos principais métodos que essa classe oferece, começando pela criação de instâncias. O método now() é frequentemente usado para obter a data e hora atuais do sistema, enquanto o método of() permite a criação de uma instância específica fornecendo ano, mês, dia, hora e minuto, o que é extremamente útil para testes ou definição de eventos futuros programados. Além desses, o método parse(), que lê uma string formatada em uma data e hora, é crucial para aplicações que recebem datas como texto e precisam convertê-las em tipos manipuláveis.

Uma vez criada uma instância de LocalDateTime, vários métodos auxiliam na sua manipulação. Métodos como plusDays(), minusWeeks(), ou plusMonths() são exemplos de como adicionar ou subtrair períodos de tempo a uma instância, permitindo cálculos de datas futuras ou passadas de maneira simples. Para ajustes mais específicos, métodos como withHour() ou withMinute() são disponibilizados, permitindo que se ajuste diretamente um componente específico da data ou hora, como definir a hora para meia-noite ou ajustar os minutos para um valor específico, sem alterar os outros componentes.

A comparação de instâncias de LocalDateTime também é uma operação comum e essencial. Métodos como isBefore() e isAfter() ajudam a determinar a ordem cronológica entre duas datas, sendo úteis para verificar prazos ou a ordem de eventos. O método isEqual(), por sua vez, verifica se duas instâncias representam exatamente o mesmo momento, independentemente de serem a mesma instância de objeto, o que é útil para comparações diretas de igualdade de datas. Finalmente, a formatação de datas é outra característica poderosa de LocalDateTime, utilizando a classe DateTimeFormatter. Com isso, é possível criar formatos de data personalizados que podem ser usados tanto para converter uma LocalDateTime em uma string formatada quanto para analisar uma string e criar uma instância de LocalDateTime. Isso é particularmente valioso em contextos em que a data e a hora precisam ser apresentadas de maneira legível para o usuário ou enviadas em um formato específico para outras partes de um sistema ou uma interface externa. Vamos implementar um programa verificador de agendamento em dias úteis e horário comercial. O sistema deve permitir ao usuário inserir uma data e hora para o

agendamento e, em seguida, verificar se essa data é um dia da semana (de segunda a sexta) e se a hora está dentro do horário comercial (por exemplo, das 09:00 às 17:00). Bora lá! É a hora da ação!

import java.time.LocalDateTime; import java.time.LocalTime; import java.time.format.DateTimeFormatter; import java.util.Scanner;

public class VerificadorAgendamento { public static void main(String[] args) { Scanner scanner = new Scanner(System.in); System.out.println("Digite a data e hora do agendamento (dd/MM/yyyy HH:mm):"); String entradaDataHora = scanner.nextLine(); formatador

||DateTimeFormatter|||=|
|---|---|---|---|---|
|DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm"); LocalDateTime.parse(entradaDataHora, formatador);|LocalDateTime boolean|dataHoraAgendamento|diaUtil|= =|
|dataHoraAgendamento.getDayOfWeek().getValue() dataHoraAgendamento.getDayOfWeek().getValue() <= 5;|boolean|horarioComercial||&& =|

### >= 1

!dataHoraAgendamento.toLocalTime().isBefore(LocalTime.of(9, 0)) && !dataHoraAgendamento.toLocalTime().isAfter(LocalTime.of(17,

0));
### if (diaUtil && horarioComercial) {

System.out.println("O agendamento é válido e está dentro do horário comercial e em dia útil."); } else { System.out.println("Agendamento inválido. Por favor, escolha um horário comercial de segunda a sexta, das 09:00 às 17:00."); }

scanner.close(); } }

Código-fonte 21 – Sistema verificador de agendamento em dias úteis e horário comercial

Fonte: Elaborado pelo autor (2024)

### Vamos analisar o nosso sistema.

Utilizamos LocalDateTime para manipular datas e horas, LocalTime para especificar horas específicas do dia, e DateTimeFormatter para formatar e analisar strings de datas e horas. Scanner é usado para capturar a entrada do usuário. Pedimos para o usuário inserir a data e a hora do agendamento em um formato específico (dd/MM/yyyy HH:mm). Recebemos essa entrada como uma string, que é convertida para LocalDateTime usando DateTimeFormatter. Depois, verificamos se o dia da semana da data de agendamento está entre segunda-feira (valor 1) e sexta-feira (valor 5). Em seguida, validamos se a hora do agendamento está dentro do intervalo das 9h às 17h. Ambas as verificações são feitas usando lógica condicional. Baseado nas verificações, informamos ao usuário se o agendamento é válido ou não. Se o agendamento cair em um dia útil e dentro do horário comercial, ele é considerado válido; caso contrário, o usuário é informado de que o agendamento é inválido e é solicitado a escolher outro horário. Após fornecer o resultado, o programa fecha o Scanner para liberar recursos.

Mas e agora em Tokyo, em Amsterdã, ou em Dublin? Lá com certeza o horário será outro neste exato instante de tempo. Pode, inclusive ser outro dia no calendário lá.

### 3.4 ZonedDateTime

Uma ZonedDateTime é uma DateTime que leva em consideração uma Zone Id. Mas o que vem a ser uma Zone id? Quais são as Zone Ids disponíveis para eu utilizar?

Figura 5 – Mapa de TimeZone

Fonte: Time and date (2024)

O código-fonte a seguir traz a lista ordenada de ZoneIds disponíveis.

import java.time.ZoneId; import java.util.List;

### public class ZoneIds {

### public static void main(String[] args) {

//Obtendo as Zone Ids de forma ordenada List<String> zonas = ZoneId.getAvailableZoneIds()

.stream() .sorted() .toList();

for (String zone: zonas) { System.out.println(zone); } } } Código-fonte 22 – Obtendo a lista ordenada de ZoneIds disponíveis

Fonte: Elaborado pelo autor (2024)

Por meio do código “Obtendo a lista ordenada de ZoneIds disponívei” eu consegui ter acesso ao ZoneId dos países que desejo saber o horário neste exato instante.

**LOCAL ZONEID** São Paulo / Brasil America/Sao_Paulo Tokyo / Japão Asia/Tokyo Amsterdam / Holanda Europe/Amsterdam Dublin / Irlanda Europe/Dublin

Tabela 1 – Alguns ZoneIds

Fonte: Elaborado pelo autor (2024)

Então, vamos agora obter as datas e comparar em qual zona do tempo elas estão.

import java.time.LocalDateTime; import java.time.ZoneId; import java.time.format.DateTimeFormatter;

### public class ZoneIds {

### public static void main(String[] args) {

var agora = LocalDateTime.now(ZoneId.of("America/Sao_Paulo"));

var agoraEmTokyo = LocalDateTime.now(ZoneId.of("Asia/Tokyo"));

var agoraEmNY = LocalDateTime.now(ZoneId.of("America/New_York"));

var agoraEmLosAngeles = LocalDateTime.now(ZoneId.of("America/Los_Angeles"));

var agoraEmAmsterdam = LocalDateTime.now(ZoneId.of("Europe/Amsterdam"));

var agoraEmDublin = LocalDateTime.now(ZoneId.of("Europe/Dublin"));

var formato = "dd/MM/yyyy HH:m";

### System.out.println("São Paulo: " +

agora.format(DateTimeFormatter.ofPattern(formato)) );

### System.out.println("Tokyo: " +

agoraEmTokyo.format(DateTimeFormatter.ofPattern(formato)) );

### System.out.println("NY: " +

agoraEmNY.format(DateTimeFormatter.ofPattern(formato)) );

### System.out.println("Los Angeles: " +

agoraEmLosAngeles.format(DateTimeFormatter.ofPattern(formato) ) );

### System.out.println("Amsterdam : " +

agoraEmAmsterdam.format(DateTimeFormatter.ofPattern(formato)) );

### System.out.println("Dublin : " +

agoraEmDublin.format(DateTimeFormatter.ofPattern(formato)) ); } }

Código-fonte 23 – Dia e hora neste exato instante em diferentes países

Fonte: Elaborado pelo autor (2024)

Mas se desejarmos saber a diferença para agora em São Paulo – Brasil?

import java.time.*; import java.time.format.DateTimeFormatter;

### public class ZoneIds {

public static long getDiferencaParaAgoraEmSaoPaulo(Instant fim) { var agora = LocalDateTime.now(ZoneId.of("America/Sao_Paulo")); Instant inicio = agora.toInstant(ZoneOffset.ofTotalSeconds(0)); Duration duracao = Duration.between(inicio, fim); return duracao.toHours(); }

### public static void main(String[] args) {

var agora = LocalDateTime.now(ZoneId.of("America/Sao_Paulo"));

var agoraEmTokyo = LocalDateTime.now(ZoneId.of("Asia/Tokyo"));

var agoraEmNY = LocalDateTime.now(ZoneId.of("America/New_York"));

var agoraEmLosAngeles = LocalDateTime.now(ZoneId.of("America/Los_Angeles"));

var agoraEmAmsterdam = LocalDateTime.now(ZoneId.of("Europe/Amsterdam"));

var agoraEmDublin = LocalDateTime.now(ZoneId.of("Europe/Dublin"));

var formato = "dd/MM/yyyy HH:m";

### System.out.println("São Paulo: " +

agora.format(DateTimeFormatter.ofPattern(formato)) + " -Diferença: " + getDiferencaParaAgoraEmSaoPaulo(agora.toInstant(ZoneOffset.of TotalSeconds(0))) + " horas." );

### System.out.println("Tokyo: " +

agoraEmTokyo.format(DateTimeFormatter.ofPattern(formato)) + " -Diferença: " + getDiferencaParaAgoraEmSaoPaulo(agoraEmTokyo.toInstant(ZoneOf fset.ofTotalSeconds(0))) + " horas." );

### System.out.println("NY: " +

agoraEmNY.format(DateTimeFormatter.ofPattern(formato)) + " -Diferença: " + getDiferencaParaAgoraEmSaoPaulo(agoraEmNY.toInstant(ZoneOffse

t.ofTotalSeconds(0)))
+ " horas." );

### System.out.println("Los Angeles: " +

agoraEmLosAngeles.format(DateTimeFormatter.ofPattern(formato) ) + " -Diferença: " + getDiferencaParaAgoraEmSaoPaulo(agoraEmLosAngeles.toInstant(Z oneOffset.ofTotalSeconds(0))) + " horas." );

### System.out.println("Amsterdam : " +

agoraEmAmsterdam.format(DateTimeFormatter.ofPattern(formato)) + " -Diferença: " + getDiferencaParaAgoraEmSaoPaulo(agoraEmAmsterdam.toInstant(Zo neOffset.ofTotalSeconds(0))) + " horas." );

### System.out.println("Dublin : " +

agoraEmDublin.format(DateTimeFormatter.ofPattern(formato)) + " -Diferença: " + getDiferencaParaAgoraEmSaoPaulo(agoraEmDublin.toInstant(ZoneO ffset.ofTotalSeconds(0))) + " horas." );

}

}

Código-fonte 24 – Diferença de horário em diferentes fusos horários

Fonte: Elaborado pelo autor (2024)

Agora, vamos criar um Conversor de Fuso Horário, o sistema deve permitir ao usuário inserir uma data e hora em um fuso horário específico e, em seguida, especificar outro fuso horário para o qual deseja converter essa data e hora.

Requisitos:

1. Exibir todos os fusos horários disponíveis para o usuário.
2. Solicitar ao usuário que insira uma data, hora e fuso horário de origem.
3. Permitir que o usuário escolha um fuso horário de destino para a conversão.
4. Exibir a data e hora convertidas no novo fuso horário. import java.time.ZonedDateTime; import java.time.ZoneId; import java.time.LocalDateTime; import java.time.format.DateTimeFormatter; import java.util.Scanner; public class ConversorFusoHorario { public static void main(String[] args) {

Scanner scanner = new Scanner(System.in); System.out.println("Digite a data e hora do agendamento (dd/MM/yyyy HH:mm):"); String entradaDataHora = scanner.nextLine(); System.out.println("Digite o fuso horário de origem (ex: America/Sao_Paulo):"); String fusoOrigem = scanner.nextLine();

DateTimeFormatter formatador = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm"); ZonedDateTime horarioOrigem = ZonedDateTime.of(LocalDateTime.parse(entradaDataHora, formatador), ZoneId.of(fusoOrigem));

System.out.println("Digite o fuso horário de destino (ex: Europe/Paris):"); String fusoDestino = scanner.nextLine(); ZonedDateTime horarioDestino = horarioOrigem.withZoneSameInstant(ZoneId.of(fusoDestino));

System.out.println("Horário convertido: " + horarioDestino.format(formatador) + " no fuso horário " + fusoDestino);

scanner.close(); } }

Código-fonte 25 – Sistema conversor de fuso horário

Fonte: Elaborado pelo autor (2024)

Primeiro listamos todos os fusos horários disponíveis, fornecidos pela classe ZoneId. Esta lista é obtida e ordenada alfabeticamente, depois impressa na tela, permitindo ao usuário visualizar e escolher o fuso horário correto para a conversão. Após a exibição dos fusos horários, pedimos para o usuário inserir uma data e hora no formato específico "dd/MM/yyyy HH:mm". O usuário também deve fornecer o fuso horário de origem, digitando uma string correspondente, como "America/Sao_Paulo". Essas informações são capturadas e usadas para criar um objeto ZonedDateTime chamado horarioOrigem, que representa o momento específico no fuso horário de origem.

Em seguida, solicitamos o fuso horário de destino. Após a entrada desse fuso horário, o programa cria um objeto ZonedDateTime chamado horarioDestino. Esse objeto é derivado do horarioOrigem, utilizando o método withZoneSameInstant para ajustar a hora original ao novo fuso horário sem alterar o instante absoluto no tempo.

Finalmente, o horarioDestino é formatado de volta para uma representação de string usando o mesmo DateTimeFormatter usado anteriormente e é exibido junto com o fuso horário de destino. Isso permite ao usuário ver a hora convertida no fuso horário escolhido. Para finalizar, fechamos o scanner para liberar recursos, encerrando a interação com o usuário.

### 3.5 A importância do tempo decorrido

Quando é importante determinar o tempo decorrido, podemos utilizar a classe Instant e a classe Duration ambas do pacote java.time.

Podemos por exemplo calcular o tempo decorrido para a execução de alguma função. No código abaixo, vou parar a Thread por 60 segundos e calcular o tempo decorrido. O tempo decorrido não será exatamente 60 segundos, pois acrescido a este tempo tem o tempo de processamento também. Então o valor será um pouco maior (na casa dos milissegundos).

import java.time.Duration; import java.time.Instant;

### public class Main {

public static void main(String[] args) throws InterruptedException {

// comparação entre diferentes instantes de tempo Instant inicio = Instant.now();

//O programa ficará parado por 60 segundos. Thread.sleep(60000);

Instant fim = Instant.now();

Duration duracao = Duration.between(inicio, fim);

System.out.println("Duração em nanossegundos: " + duracao.toNanos()); System.out.println("Duração em milissegundos: " + duracao.toMillis()); System.out.println("Duração em segundos: " + duracao.toSeconds()); System.out.println("Duração em minutos: " + duracao.toMinutes()); System.out.println("Duração em horas: " + duracao.toHours()); System.out.println("Duração em dias: " + duracao.toDays());

} }

Código-fonte 26 – Calculando o tempo para processamento de um programa

Fonte: Elaborado pelo autor (2024)

Podemos também calcular o período trabalhado de um colaborador. Digamos que um determinado colaborador iniciou uma tarefa em 29/01/2023 às 15:30 e a concluiu em 30/01/2023 às 01:19 qual foi o tempo total trabalhado? Para calcular tempo trabalhado menor do que 24 horas, o código “Calculando o tempo trabalhado” é suficiente.

import java.time.*;

### public class Main {

public static void main(String[] args) throws InterruptedException {

LocalDateTime inicio = LocalDateTime.of(LocalDate.of(2023, Month.JANUARY, 29), LocalTime.of(15, 30));

LocalDateTime fim = LocalDateTime.of(LocalDate.of(2023, Month.JANUARY, 30), LocalTime.of(1, 19));

//E o período decorrido? Duration duracao = Duration.between(inicio, fim); System.out.println("Horas trabalhados: " + duracao.toHoursPart()); System.out.println("Minutos trabalhados: " + duracao.toMinutesPart());

String tempoTotal = String.format("%02d:%02d", duracao.toHoursPart(), duracao.toMinutesPart());

### System.out.println(tempoTotal); // 09:49

}

} Código-fonte 27 – Calculando o tempo trabalhado

Fonte: Elaborando pelo autor (2024)

É fácil descobrir o intervalo entre uma data e outra de uma forma bem simples, utilizando a enumeração ChronoUnit:

import java.time.*; import java.time.temporal.ChronoUnit;

### public class Main {

public static void main(String[] args) throws InterruptedException {

### LocalDateTime inicio =

LocalDateTime.of(LocalDate.of(2023, Month.JANUARY, 1), LocalTime.of(0, 0, 0));

LocalDateTime fim = LocalDateTime.now();

var dias = ChronoUnit.DAYS.between(inicio, fim); var horas = ChronoUnit.HOURS.between(inicio, fim); var minutos = ChronoUnit.MINUTES.between(inicio, fim); var segundos = ChronoUnit.SECONDS.between(inicio, fim);

Duration duracao = Duration.between(inicio, fim);

System.out.println("Duração em dias: " + dias);

System.out.println("Duração em horas: " + horas %

24);
System.out.println("Duração em minutos: " + minutos %

60);
System.out.println("Duração em segundos: " + segundos % 60);

} }

Código-fonte 28 – O exato intervalo entre duas datas

Fonte: Elaborando pelo autor (2024)

Uma funcionalidade interessante é saber se um ano é bissexto ou não. Para isso a Enumeração Year provê o método isLeap. Vejamos quais dos últimos 23 anos são bissextos:

import java.time.Year;

### public class Main {

public static void main(String[] args) throws InterruptedException {

for (int i = 0; i <= 23; i++) { System.out.println((2000 + i) + ": " +

Year.isLeap(2020 + i)); }

}

}

Código-fonte 29 – Verificando se um ano é bissexto

Fonte: Elaborado pelo autor (2024)

Vamos para um último desafio, um monitor de tempo de estudo. O sistema deve permitir ao usuário iniciar e terminar uma sessão de estudo, calculando e exibindo o tempo total dedicado. Requisitos:

- Permitir que o usuário inicie e termine múltiplas sessões de estudo.
- Calcular o tempo total gasto estudando ao longo de todas as sessões.
- Exibir o tempo total de estudo ao usuário.
Quando estiver implementando o sistema de monitoramento do tempo de estudo, uma estratégia eficiente é utilizar um laço de repetição para gerenciar as sessões de estudo. Este laço permitirá ao usuário decidir repetidamente se deseja iniciar uma nova sessão de estudo ou encerrar as atividades. A cada iteração do laço, o sistema deve perguntar ao usuário se ele deseja começar a estudar. Se a resposta for afirmativa, o sistema registra o horário de início e aguarda até que o usuário indique que a sessão terminou para registrar o horário de término. A lógica dentro do laço de repetição deve ser capaz de calcular a duração de cada sessão individualmente assim que ela é concluída. Essas durações devem ser acumuladas para manter um registro do tempo total de estudo. Quando o usuário decidir não iniciar mais uma sessão, indicando que suas atividades de estudo terminaram, o laço deve ser interrompido. Nesse momento, o sistema calcula e exibe o tempo total de todas as sessões de estudo, fornecendo uma visão geral do tempo dedicado. Vamos ao código final!

import java.time.LocalTime; import java.time.Duration; import java.util.Scanner;

public class MonitorEstudo { public static void main(String[] args) { Scanner scanner = new Scanner(System.in); Duration tempoTotal = Duration.ZERO; boolean continuar = true;

while (continuar) { System.out.println("Iniciar sessão de estudo? (sim/não):"); if (!scanner.nextLine().trim().equalsIgnoreCase("sim")) { continuar = false; continue; }

LocalTime inicioSessao = LocalTime.now(); System.out.println("Sessão iniciada. Pressione enter para terminar..."); scanner.nextLine();

LocalTime fimSessao = LocalTime.now(); Duration duracaoSessao = Duration.between(inicioSessao, fimSessao);

tempoTotal = tempoTotal.plus(duracaoSessao);

System.out.println("Sessão encerrada. Tempo desta sessão: " + duracaoSessao.toMinutes() + " minutos."); }

System.out.println("Tempo total de estudo: " + tempoTotal.toHours() + " horas e " + (tempoTotal.toMinutes() %

60) + " minutos.");
scanner.close(); } }

Código-fonte 30 – Monitor de tempo de estudo

Fonte: Elaborado pelo autor (2024)

Utilizando as classes LocalTime para registrar os horários de início e término de cada sessão e Duration para calcular a duração de cada sessão, o programa opera em um laço de repetição controlado pela variável continuar. Dentro do laço, o usuário é questionado se deseja iniciar uma sessão de estudo; se responder "sim", a sessão começa, e o momento exato é capturado. O usuário então pode terminar a sessão pressionando enter, momento no qual o horário de término é registrado e a duração é calculada. Essa duração é então acumulada ao tempo total de estudo, que é continuamente atualizado a cada sessão. Se o usuário escolher não continuar, o laço é encerrado e o tempo total de estudo é exibido em horas e minutos, e o scanner é fechado para liberar recursos.

### REFERÊNCIAS

ANICHE, Mauricio. **Orientação a Objetos e SOLID para Ninjas: Projetando Classes** **Flexíveis**. São Paulo: Casa do Código, 2018. BEDE. The Venerable (1999), Lunar Epacts, The Reckoning of Time, Translated Texts for Historians, vol. 29, translated by Wallis, Faith, Liverpool: Liverpool University Press,

p. 131, ISBN 0-85323-693-3, The epacts noted in the 19-year cycle specifically stand for the age of the moon on the 11th kalends of April [22 March], the beginning of the Paschal feast. BLOCH, Joshua. **Java Efetivo: As Melhores Práticas Para a Plataforma Java**. São Paulo: Pearson, 2019. COLHO, Alex. **Java com Orientação a Objetos**. Rio de Janeiro: Ciência Moderna,
2012. DEITEL P, DEITEL H. **Java Como Programar.**10ª ed. Pearson, 2016. EPACT**.** (s.d.). **The epact.** Wikipédia: a enciclopédia livre. Disponível em: <[http://en.wikipedia.org/wiki/Epact](http://en.wikipedia.org/wiki/Epact)>. Acesso em: 18 jun. 2024. HORSTMANN, Cay; CORNELL, Gary. **Core Java. Volume I-Fundamentos**. 8.ed. São Paulo: Pearson 2009. LEITE, Thiago. **Orientação a Objetos: Aprenda seus Conceitos e suas** **Aplicabilidades de Forma Efetiva**. São Paulo: Casa do Código, 2020. MOSSHAMMER, A. A. (s.d.). **The Easter Computus and the Origins of the** **Christian Era**. Oxford University Press. NAAP. **Motions of the Sun Simulator**. University of Nebraska-Lincoln. 24 set 2010. Disponível em: <[http://astro.unl.edu/naap/motion3/animations/sunmotions.html](http://astro.unl.edu/naap/motion3/animations/sunmotions.html)>. Acesso em: 18 jun. 2024. SIERRA, Kathy; BATES, Bert. **Use a cabeça!** Java. Rio de Janeiro: Alta Books, 2010 SCHILDT, Herbert. **Java: A Referência Completa.** São Paulo: Pearson, 2019. TURINI, Rodrigo. **Java 9 Interativo, Reativo e Modularizado**. São Paulo: Casa do Código, 2017.