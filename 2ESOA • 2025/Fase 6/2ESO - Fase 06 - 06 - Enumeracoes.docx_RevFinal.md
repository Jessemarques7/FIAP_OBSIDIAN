Enumerações

## AGORA É HORA DE CONSOLIDAR OS CONHECIMENTOS

# ENUMERAÇÕES

**PDF exclusivo para Jessé Marques Mateus-rm559139 jessemateus919@gmail.com**

### LISTA DE FIGURAS

Figura 1 – Ilustração de um calendário com os dias da semana.............................. 5

Figura 2 – Wizard para criar um enumerador ........................................................... 6

Figura 3 – Resultado da execução do programa...................................................... 19

### LISTA DE CÓDIGOS-FONTE

Código-fonte 1 – Enumerador que define os dias das semanas.............................. 7
Código-fonte 2 – Utilizando o enumerados para definir o dia da semana como
SEGUNDA................................................................................................................. 8
Código-fonte 3 – Exemplo da utilização dos métodos do enum............................... 10
Código-fonte 4 – Adicionando um método customizado no enumerador................. 12
Código-fonte 5 – Testando o método customizado do enumerador......................... 12
Código-fonte 6 – Adicionando um campo, construtor e método ao enumerador...... 13
Código-fonte 7 – Exibindo o número do dia da semana........................................... 14
Código-fonte 8 – Adicionando o campo de label no enumerador............................. 16
Código-fonte 9 – Exibindo textos mais amigáveis..................................................... 17
Código-fonte 10 – Sobrescrevendo o método toString()........................................... 18
Código-fonte 11 – Implementação da Prioridade da tarefa....................................... 20
Código-fonte 12 – Implementação da classe Tarefa................................................. 22
Código-fonte 13 – Classe principal para manipular as tarefas e suas prioridades... 23
Código-fonte 14 – Método ajustado para permitir a iteração com o usuário............. 27

### SUMÁRIO

1 ENUMERAÇÕES................................................................................................... 5

1.1 Como criar um enumerador ................................................................................ 5
1.2 Características e benefícios dos enumeradores................................................. 10
1.3 Evoluindo os enumeradores................................................................................ 11
REFERÊNCIAS......................................................................................................... 28

### 1 ENUMERAÇÕES

Você já se perguntou como podemos representar um conjunto fixo de constantes de forma clara e segura em Java? Imagine que você está desenvolvendo um sistema onde precisa lidar com os dias da semana. Uma abordagem ingênua seria usar strings ou inteiros para representar esses dias. No entanto, essa prática pode levar a erros sutis e difíceis de detectar, como digitar "Terca" em vez de "terca" ou usar um valor inteiro fora do intervalo esperado. É aí que entram os enumeradores, ou enums, como uma solução elegante e segura. Vamos explorar o que são os enumeradores, como usá-los e por que eles são uma ferramenta essencial no arsenal de qualquer programador Java.

Figura 1 – Ilustração de um calendário com os dias da semana

Fonte: Pexels (2024)

### 1.1 Como criar um enumerador

Os enumeradores são definidos usando a palavra-chave enum, ao invés de class, como estamos habituados. É um arquivo com extensão .java.

Para começar a trabalhar com enumeradores crie um projeto Java no IntelliJ IDEA ou outra IDE de sua preferência. No IntelliJ IDEA, selecione "Create New Project", escolha "Java" como o tipo de projeto e prossiga. Configure o SDK (Java Development Kit) desejado e avance para a próxima etapa. Dê um nome ao seu projeto, escolha o local onde ele será salvo e finalize a criação. Com o projeto criado, defina um pacote para organizar suas classes. No painel esquerdo, navegue até a pasta src (source folder) do seu projeto, clique com o botão direito e selecione "New" -> "Package". Digite o nome do pacote, como br.com.fiap.enuns, e pressione "Enter". Agora, vamos criar um enum. No pacote que você acabou de criar, clique com o botão direito, selecione "New" -> "Java Class". No diálogo que aparece, insira o nome do seu enum, por exemplo, DiaDaSemana. No campo "Kind" ou "Type" (dependendo da versão do IntelliJ IDEA), selecione "Enum" em vez de "Class" e clique em "OK".

Figura 2 – Wizard para criar um enumerador

Fonte: Elaborado pelo autor (2024)

Dentro do arquivo, defina os valores do enum conforme necessário. Por exemplo, para definir os dias da semana, escreva o seguinte código:

package br.com.fiap.enuns;

### public enum DiaDaSemana {

SEGUNDA, TERCA, QUARTA, QUINTA, SEXTA, SABADO, DOMINGO;

} Código-fonte 1 – Enumerador que define os dias das semanas

Fonte: Elaborado pelo autor (2024)

Observe que, após o modificador de acesso, a palavra reservada utilizada é enum para definir um conjunto de constantes. Cada termo dentro do enum é uma constante e, em Java, convencionamos definir constantes utilizando letras maiúsculas. Caso a constante seja formada por duas palavras, utilizamos um underline _ para separá-las. Por exemplo, a constante para representar segunda- feira seria escrita como SEGUNDA_FEIRA. Com esse enumerador, podemos definir os dias da semana de uma forma muito mais clara e segura. Por exemplo, para definir que hoje é segunda-feira, podemos criar na classe Main uma variável do tipo do enumerador e atribuir um valor possível:

import br.com.fiap.enuns.DiasDaSemana;

public class Main { public static void main(String[] args) {

DiasDaSemana hoje = DiasDaSemana.SEGUNDA;

} } Código-fonte 2 – Utilizando o enumerados para definir o dia da semana como SEGUNDA

Fonte: Elaborado pelo autor (2024)

Agora o compilador Java vai garantir que não vamos cometer erros de digitação ou atribuir valores inválidos à variável, pois ela não irá aceitar uma String, número ou um valor fora do domínio definido. Além disso, podemos utilizar dois métodos fornecidos automaticamente pelo enum para trabalhar com esses valores de maneira eficiente:

- values(): retorna um array contendo todas as constantes do enum na ordem em que foram declaradas.
- valueOf(String nome): retorna a constante do enum cujo nome corresponde exatamente ao argumento fornecido, uma exception, caso o parâmetro não corresponda a nenhuma constante definida pelo enum. Vamos evoluir o nosso exemplo!

import br.com.fiap.enuns.DiasDaSemana;

public class Main { public static void main(String[] args) {

DiasDaSemana hoje = DiasDaSemana.SEGUNDA;

//Percorrendo e exibindo todas as constantes definidas pelo enum for (DiasDaSemana dia : DiasDaSemana.values()){ System.out.println(dia); }

//Transformando uma String em um valor do enum DiasDaSemana sexta = DiasDaSemana.valueOf("SEXTA"); System.out.println(sexta);

//Erro! Não existe "sabado" no enumerador, somente "SABADO" DiasDaSemana sabado = DiasDaSemana.valueOf("sabado"); System.out.println(sabado);

}

} Código-fonte 3 – Exemplo da utilização dos métodos do enum

Fonte: Elaborado pelo autor (2024)

Utilizamos um laço for para percorrer todas as constantes definidas pelo enum DiasDaSemana. O método DiasDaSemana.values() retorna um array com todas as constantes do enum, e para cada constante, imprimimos seu valor no console com System.out.println(dia). Em seguida, demonstramos como converter uma string em um valor do enum usando o método valueOf(String name). Aqui, a string "SEXTA" é convertida para a constante DiasDaSemana.SEXTA, e seu valor é impresso no console com System.out.println(sexta). Finalmente, o código tenta converter a string "sabado" para um valor do enum DiasDaSemana usando o mesmo método valueOf(String name). No entanto, isso resulta em um erro porque o enum DiasDaSemana não possui uma constante chamada "sabado" (com letras minúsculas). O correto seria "SABADO" (com letras maiúsculas). Esse erro gera uma exceção IllegalArgumentException, interrompendo o programa antes que ele possa imprimir qualquer coisa.

### 1.2 Características e benefícios dos enumeradores

Os enumeradores oferecem várias vantagens em relação ao uso de constantes simples, como inteiros ou strings. Vamos explorar algumas dessas características e entender por que os enums são tão poderosos. Segurança de Tipos: uma das maiores vantagens dos enumeradores é a segurança de tipos. Isso significa que só podemos atribuir valores válidos a variáveis de tipo enum. Por exemplo, você não pode atribuir um valor inválido a uma variável do tipo DiaDaSemana, como você poderia fazer com uma string ou um inteiro. Isso ajuda a evitar erros comuns de programação e torna seu código mais robusto. Legibilidade: o código que utiliza enums é geralmente mais fácil de ler e entender. Quando você vê DiaDaSemana.SEGUNDA, é imediatamente claro que essa variável representa um dia da semana específico. Comparado a usar inteiros ou strings, os enums tornam seu código mais expressivo e autodocumentado.

Organização: os enums permitem que você agrupe valores relacionados de uma maneira lógica e estruturada. Em vez de ter várias constantes espalhadas pelo seu código, você pode centralizar esses valores em um enum, tornando seu código mais organizado e fácil de manter.

### 1.3 Evoluindo os enumeradores

Os enumeradores não são apenas listas de constantes. Eles podem ter métodos, construtores e campos, permitindo que você use funcionalidades adicionais e faça seus enums trabalharem para você de maneiras mais sofisticadas. Como mencionamos anteriormente, cada enum tem os métodos values() e valueOf(String name), que são extremamente úteis para iterar sobre os valores do enum e para converter strings em valores enum. Porém, você também pode adicionar métodos personalizados aos seus enums. Por exemplo, vamos adicionar um método ao nosso enum DiaDaSemana que retorna se um dia é um dia útil ou um fim de semana.

package br.com.fiap.enuns;

### public enum DiasDaSemana {

SEGUNDA, TERCA, QUARTA, QUINTA, SEXTA, SABADO, DOMINGO;

public boolean isDiaUtil() { return this != SABADO && this != DOMINGO; }

}

Código-fonte 4 – Adicionando um método customizado no enumerador

Fonte: Elaborado pelo autor (2024)

Agora você pode usar este método em qualquer instância do enum DiaDaSemana:

import br.com.fiap.enuns.DiasDaSemana;

public class Main { public static void main(String[] args) {

DiasDaSemana hoje = DiasDaSemana.SEGUNDA;

//Percorrendo e exibindo todas as constantes definidas pelo enum for (DiasDaSemana dia : DiasDaSemana.values()){ System.out.println(dia + ". é dia útil? " + dia.isDiaUtil()); }

} } Código-fonte 5 – Testando o método customizado do enumerador

Fonte: Elaborado pelo autor (2024)

Neste código percorremos todos as constantes definidas pelo enumerador e imprimimos se é ou não um dia útil. Além de métodos customizados, os enumeradores podem ter campos e construtores, permitindo que você adicione informações e outros comportamentos às

suas constantes. Vamos modificar nosso enum para incluir um campo que representa o número do dia e um construtor que inicializa esse campo:

package br.com.fiap.enuns;

### public enum DiasDaSemana {

SEGUNDA(1), TERCA(2), QUARTA(3), QUINTA(4), SEXTA(5), SABADO(6), DOMINGO(7);

private int numero;

DiasDaSemana(int numero){ this.numero = numero; }

public int getNumero(){ return numero; }

public boolean isDiaUtil() { return this != SABADO && this != DOMINGO; }

} Código-fonte 6 – Adicionando um campo, construtor e método ao enumerador

Fonte: Elaborado pelo autor (2024)

Agora cada constante do enum DiaDaSemana tem um campo número associado a ela, e podemos acessar esse campo usando um método getter:

import br.com.fiap.enuns.DiasDaSemana;

public class Main { public static void main(String[] args) {

DiasDaSemana hoje = DiasDaSemana.SEGUNDA;

//Percorrendo e exibindo todas as constantes definidas pelo enum for (DiasDaSemana dia : DiasDaSemana.values()){ System.out.println(dia + ". é dia útil? " + dia.isDiaUtil() + ", número do dia: " + dia.getNumero()); }

} } Código-fonte 7 – Exibindo o número do dia da semana

Fonte: Elaborado pelo autor (2024)

Podemos adicionar mais de um campo no enumerador. Por exemplo, você pode adicionar um campo para definir o texto que o usuário irá receber, para deixar mais amigável:

package br.com.fiap.enuns;

### public enum DiasDaSemana {

SEGUNDA(1, "Segunda-Feira"), TERCA(2, "Terça-Feira"), QUARTA(3, "Quarta-feira"), QUINTA(4,"Quinta-Feira"), SEXTA(5, "Sexta-Feira"), SABADO(6, "Sábado"), DOMINGO(7, "Domingo");

private int numero; private String label;

DiasDaSemana(int numero, String label){ this.numero = numero; this.label = label; }

public String getLabel(){ return label; }

public int getNumero(){ return numero; }

### public boolean isDiaUtil() {

return this != SABADO && this != DOMINGO; }

} Código-fonte 8 – Adicionando o campo de label no enumerador

Fonte: Elaborado pelo autor (2024)

Assim, em vez de exibir o texto da constante diretamente, podemos mostrar uma string mais amigável:

import br.com.fiap.enuns.DiasDaSemana;

public class Main { public static void main(String[] args) {

DiasDaSemana hoje = DiasDaSemana.SEGUNDA;

//Percorrendo e exibindo todas as constantes definidas pelo enum for (DiasDaSemana dia : DiasDaSemana.values()){ System.out.println(dia + ". é dia útil? " + dia.isDiaUtil() + ", número do dia: " + dia.getNumero() + ", label: " + dia.getLabel()); }

} }

Código-fonte 9 – Exibindo textos mais amigáveis

Fonte: Elaborado pelo autor (2024)

Também é possível sobrescrever o método toString(), como fazemos nas classes. Dessa forma, quando imprimir a constante, podemos definir que será impresso o texto amigável.

package br.com.fiap.enuns;

### public enum DiasDaSemana {

SEGUNDA(1, "Segunda-Feira"), TERCA(2, "Terça-Feira"), QUARTA(3, "Quarta-feira"), QUINTA(4,"Quinta-Feira"), SEXTA(5, "Sexta-Feira"), SABADO(6, "Sábado"), DOMINGO(7, "Domingo");

private int numero; private String label;

DiasDaSemana(int numero, String label){ this.numero = numero; this.label = label; }

@Override public String toString() { return label; }

public String getLabel(){ return label; }

public int getNumero(){ return numero; }

public boolean isDiaUtil() { return this != SABADO && this != DOMINGO; }

} Código-fonte 10 – Sobrescrevendo o método toString()

Fonte: Elaborado pelo autor (2024)

Teste novamente o programa. Observe que agora o texto da constante ficou diferente:

Figura 3 – Resultado da execução do programa

Fonte: Elaborado pelo autor (2024)

Vamos praticar desenvolvendo um programa para gerenciar tarefas com diferentes níveis de prioridade. Primeiro, você definirá um enum chamado Prioridade, que inclui três níveis de prioridade (ALTA, MEDIA, BAIXA), cada um com uma mensagem amigável associada. Em seguida, você criará a classe Tarefa, que terá atributos para a descrição da tarefa e sua prioridade, juntamente com os métodos necessários para acessar e modificar esses atributos. Na classe principal, você inicializará uma lista de tarefas com diferentes prioridades e exibirá suas descrições e mensagens amigáveis. Além disso, implementará uma função para buscar e exibir todas as tarefas de uma prioridade específica, aprimorando o sistema para filtrar e gerenciar tarefas. Vamos primeiro implementar o enumerador para definir a prioridade da tarefa:

package br.com.fiap.enuns;

### public enum Prioridade {

|ALTA("Alta prioridade -|ação imediata necessária"),|
|---|---|
|MEDIA("Média prioridade -|ação necessária em breve"),|
|BAIXA("Baixa prioridade -|pode esperar");|

private String mensagem;

Prioridade(String mensagem) { this.mensagem = mensagem; }

public String getMensagem() { return mensagem; } } Código-fonte 11 – Implementação da Prioridade da tarefa

Fonte: Elaborado pelo autor (2024)

Agora chegou a hora de desenvolver a classe para representar uma tarefa, que possui uma descrição e a prioridade.

package br.com.fiap.model;

import br.com.fiap.enuns.Prioridade;

public class Tarefa { private String descricao; private Prioridade prioridade;

public Tarefa(String descricao, Prioridade prioridade) { this.descricao = descricao; this.prioridade = prioridade; }

public String getDescricao() { return descricao; }

public void setDescricao(String descricao) { this.descricao = descricao; }

public Prioridade getPrioridade() { return prioridade; }

public void setPrioridade(Prioridade prioridade) { this.prioridade = prioridade; } } Código-fonte 12 – Implementação da classe Tarefa

Fonte: Elaborado pelo autor (2024)

Por fim, vamos implementar o método main para instanciar uma lista de tarefas, adicionar algumas tarefas na lista e exibir as tarefas. Depois, vamos desenvolver um método para exibir as tarefas de uma prioridade específica e testá- la.

import br.com.fiap.enuns.DiasDaSemana; import br.com.fiap.enuns.Prioridade; import br.com.fiap.model.Tarefa;

import java.util.ArrayList; import java.util.List;

public class Main { public static void main(String[] args) { List<Tarefa> tarefas = new ArrayList<>();

tarefas.add(new Tarefa("Finalizar relatório", Prioridade.ALTA)); tarefas.add(new Tarefa("Responder emails", Prioridade.MEDIA)); tarefas.add(new Tarefa("Organizar mesa", Prioridade.BAIXA));

for (Tarefa tarefa : tarefas) { System.out.println("Tarefa: " + tarefa.getDescricao() + "-" + tarefa.getPrioridade().getMensagem()); }

buscarTarefasPorPrioridade(tarefas, Prioridade.ALTA); }

public static void buscarTarefasPorPrioridade(List<Tarefa> tarefas, Prioridade prioridade) { System.out.println("Tarefas com prioridade: " + prioridade); for (Tarefa tarefa : tarefas) { if (tarefa.getPrioridade() == prioridade) { System.out.println("Tarefa: " + tarefa.getDescricao() + "-" + tarefa.getPrioridade().getMensagem()); } } } } Código-fonte 13 – Classe principal para manipular as tarefas e suas prioridades

Fonte: Elaborado pelo autor (2024)

Para finalizar, vamos ajustar o método main para permitir que o usuário adicione quantas tarefas quiser na lista e depois, pesquise por todas as tarefas de uma prioridade específica. Bora!

import br.com.fiap.enuns.Prioridade; import br.com.fiap.model.Tarefa;

import java.util.ArrayList; import java.util.List; import java.util.Scanner;

public class Main { public static void main(String[] args) { List<Tarefa> tarefas = new ArrayList<>();

// Adicionando algumas tarefas iniciais tarefas.add(new Tarefa("Finalizar relatório", Prioridade.ALTA)); tarefas.add(new Tarefa("Responder emails", Prioridade.MEDIA)); tarefas.add(new Tarefa("Organizar mesa", Prioridade.BAIXA));

Scanner scanner = new Scanner(System.in); String continuar;

// Loop para permitir ao usuário adicionar novas tarefas

do { System.out.println("Digite a descrição da tarefa:"); String descricao = scanner.nextLine();

System.out.println("Digite a prioridade da tarefa (ALTA, MEDIA, BAIXA):"); String prioridadeStr = scanner.nextLine().toUpperCase();

try { Prioridade prioridade = Prioridade.valueOf(prioridadeStr); Tarefa novaTarefa = new Tarefa(descricao, prioridade); tarefas.add(novaTarefa); System.out.println("Tarefa adicionada com sucesso!"); } catch (IllegalArgumentException e) { System.out.println("Prioridade inválida! Tarefa não adicionada."); }

System.out.println("Deseja adicionar outra tarefa? (sim/não):"); continuar = scanner.nextLine().toLowerCase(); } while (continuar.equals("sim"));

// Exibindo todas as tarefas System.out.println("\nLista de Tarefas:"); for (Tarefa tarefa : tarefas) { System.out.println("Tarefa: " + tarefa.getDescricao() + "-" + tarefa.getPrioridade().getMensagem()); }

//Exibe as tarefas de uma prioridade específica System.out.println("Digite a prioridade da tarefa para pesquisa (ALTA, MEDIA, BAIXA):"); String prioridadeStr = scanner.nextLine().toUpperCase(); buscarTarefasPorPrioridade(tarefas, Prioridade.valueOf(prioridadeStr));

scanner.close(); }

public static void buscarTarefasPorPrioridade(List<Tarefa> tarefas, Prioridade prioridade) { System.out.println("\nTarefas com prioridade: " + prioridade); for (Tarefa tarefa : tarefas) { if (tarefa.getPrioridade() == prioridade) { System.out.println("Tarefa: " + tarefa.getDescricao() + "-" + tarefa.getPrioridade().getMensagem());

} } } } Código-fonte 14 – Método ajustado para permitir a iteração com o usuário

Fonte: Elaborado pelo autor (2024)

Adicionamos uma funcionalidade para que o usuário possa inserir novas tarefas através do console, usando a classe Scanner. Primeiro, criamos um loop do- while que permite ao usuário adicionar várias tarefas. Dentro do loop, pedimos ao usuário a descrição da tarefa e a prioridade. Convertendo a prioridade para maiúsculas (toUpperCase()) para corresponder aos valores do enum Prioridade, validamos a entrada com o método valueOf. Se a prioridade for inválida, capturamos a exceção IllegalArgumentException e mostramos uma mensagem de erro, evitando adicionar a tarefa. O loop continua até que o usuário digite "não" quando perguntado se deseja adicionar outra tarefa. Depois que o usuário termina, exibimos todas as tarefas adicionadas, incluindo as tarefas iniciais, com suas mensagens amigáveis. Por fim, solicitamos a prioridade para pesquisar todas as tarefas com essa prioridade e exibi-las.

### REFERÊNCIAS

BARNES, David J. **Programação Orientada a Objetos com Java: Uma introdução** **Prática Utilizando Blue J.** São Paulo: Pearson, 2004. COLHO, Alex. **Java com Orientação a Objetos**. Rio de Janeiro: Ciência Moderna,

2012. DEITEL P, DEITEL H. **Java Como Programar, 10ª ed.** Pearson, 2016. HORSTMANN, Cay; CORNELL, Gary. **Core Java. Volume I-Fundamentos. 8.ed**. São Paulo: Pearson 2009. SIERRA, Kathy; BATES, Bert. **Use a cabeça! Java**. Rio de Janeiro: Alta Books,
2010.