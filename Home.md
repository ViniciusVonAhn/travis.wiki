# Trabalho Engenharia de Software III

## Padrões de desenvolvimento - ITERATOR

### Grupo
* Vinicius Mendes Von Ahn
* Fabricio Mota

## Intenção
Fornecer uma maneira de acessar os elementos de um objeto agregado sequencialmente
sem expor sua representação a sua estrutura interna.
Ex.: Listas, array ...

Obs.: Iterator também é encontrado na própria API do java Collections. 
java.util.iterator - javax.swing.text.ElementIterator - java.text.StringCharacterIterator


## Motivação
Um objeto agregado, como uma lista, deve fornecer uma maneira de acessar os elementos sem expor sua estrutura interna.

 O padrão Iterator permite fazer isso. A ideia chave neste padrão é tomar
a responsabilidade de acesso e percorrer para fora do objeto lista e colocá-lo em
um objeto iterador. A classe Iterator define uma interface para acessar a lista de
elementos.

## Aplicabilidade
* Para acessar o conteúdo de um objeto agregado sem expor sua
representação interna.

* Para suportar múltiplos percursos de objetos agregados.

* Para fornecer uma interface uniforme para percorrer diferentes
estruturas agregadas (isto é, para suportar a iteração polimórfica).

## Participantes
* Iterator
  * Define uma interface para acessar e percorrer elementos.
* ConcreteIterator
  * Implementa a interface do Iterador.
  * Mantém o controle da posição atual na travessia do agregado.
* Aggregate
  * Define uma interface para criar um objeto Iterator.
* ConcreteAggregate
  * Implementa a interface de criação do Iterador para retornar uma instância do próprio ConcreteIterator.

## Consequências
* O padrão do Iterador tem três conseqüências importantes
  * É possível alterar ou implementar múltiplas formas de se percorrer o objeto agregador sem alterar a interface.
  * Iteradores simplificam a interface agregada.
  * Possível ter muitos iteradores operando em um mesmo agregador.

# Implementação

## Quem controla a iteração?
Interno: O controle de acesso ao elemento e feito pelo próprio cliente.
 
Externo: O controle de acesso é feito pelo iterador, sendo feito pelo objeto cliente apenas a requisição de novos valores.

## Quem define a iteração?
O agregado pode definir o algoritmo e usar o iterador para armazenar apenas o estado do iterator. Nós chamamos esse tipo de iterador de cursor, uma vez que meramente aponta para a posição atual no agregado. Ou seja, definido pelo agregador (ex: acesso simples e sequencial).

Quando definido por um algoritmo separado do agregador, ele permite buscas mais complexas. Por outro lado, o algoritmo de travessia pode precisar acessar as variáveis ​​privadas do agregado. Em caso afirmativo, colocando o algoritmo de rastreio                      no iterador, violando o encapsulamento do agregado.

## Funções Adicionais
todo iterador possui um método que inicia o iterador (first), avança o iterator (next), verifica se já encerrou o percurso (isDone) e o que retorna o objeto atual (currentItem).

## Vantagens

* Interface simplificada: Acesso é simples e uniforme para todos os tipos de coleção.
* Mais de um iterador: É possível ter mais de um acesso a coleção em pontos diferentes.
* Múltiplas formas de acesso: Basta implementar um novo iterador com uma nova lógica de acesso.

## Desvantagens
* A interface pode não fornecer todas as operações desejadas.
* O acesso indireto pode reduzir a performance.




