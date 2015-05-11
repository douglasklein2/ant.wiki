# Semântica da Linguagem Lyra

- [Valores e Objetos](#-valores-e-objetos)
  - [Referências](#-referências)
  - [Variáveis](#-variáveis)
  - [Literais](#-literais)
- [Expressões](#expressões)
- [Statements](#-statements)
- [Classes](#-classes-e-interfaces)
  - [Métodos](#-métodos)
  - [Fields](#-fields)
  - [Visibilidade](#-visibilidade)
- [Herança](#-herança)
- [Enums](#enums)
- [Símbolos predefinidos](#-símbolos-pré-definidos)


## <a id="valores-e-objetos"></a> Valores e Objetos

Em lyra todo valor é um _objeto_, não existindo tipos primitivos. Valores e 
objetos, no entanto, são conceitos distintos: Enquanto um objeto possui representação concreta na execução de um programa lyra, valores fornecem os meios pelos quais
Objetos podem
ser construídos de duas maneiras:

- Através de uma 'aloc_expr' quando o objeto é construído a partir de uma 
  _classe_.
- Através de um literal. Expressões literais implicitamente criam objetos da 
  _classe_s correspondente ao tipo do literal.

Todo _objeto_ possui uma única classe a partir da qual foi construído na forma 
de uma _instância_. Tal _classe_ é definida como o _tipo dinâmico_ do objeto, 
e o objeto é uma _instância_ da classe. O atributo _tipo dinâmico_ de um 
objeto, no caso geral só pode ser afirmado em tempo de execução, e a linguagem
não oferece mecanismos  para verificação do _tipo dinâmico_ de um objeto em 
tempo de compilação.

Se a _classe_ da qual o _objeto_ é uma instância pertencer à uma hierarquia 
de classes, o objeto é uma _instância_ de todas as classes que também são 
_generalizações_ do _tipo dinâmico_ do objeto. No entanto, o _tipo dinâmico_ 
de um objeto é o apenas o tipo mais especializada capaz de classificar o  
_objeto_.

### <a id="#referencias"></a> Referências
Objetos sempre são acessados por meio de referências. Como todo valor em lyra 
é um objeto, referências são o mecanismo pelo qual dados são acessados pelo 
código lyra.

Uma referência pode ser:

- _nomeada_: Possui um nome associado (variáveis, fields)
- _anônima_: Não possui um nome associado.

Apenas referências _nomeadas_ podem ter o objeto referenciado alterado. 
Referências anônimas não podem ter seu objeto referenciado alterado e nunca 
são nulas. Referências anônimas são criadas implícitamente para se referir a 
objetos produzidos a partir de _expressões_, incluindo _literais_ e retornos 
de métodos.

Uma referência _nomeada_ é criada na forma de uma _variável_, _argumento_, 
ou _field_ e se não incializada no momento de sua declaração, recebe como 
valor incial a referencia nula _null_. Referências nomeadas podem ser 
alteradas usando o operador de _atribuição_ *=* e podem passar a se referir 
ao mesmo objeto de uma referência _nomeada_ ou _anônima_.

### <a id="#variaveis"></a> Variáveis

TODO

### <a id="#literais"></a> Literais
TODO

## <a id="#expressoes"></a>Expressões
TODO

## <a id="#statements"></a> Statements

## <a id="#classes"></a> Classes e Interfaces
TODO

### <a id="#metodos"></a> Métodos
TODO

### <a id="#fields"></a> Fields
TODO

### <a id="#visibilidade"></a> Visibilidade
TODO

## <a id="#heranca"></a> Herança
TODO

## <a id="#enums"></a>Enums
TODO

## <a id="#simbolos"></a> Símbolos pré-definidos
TODO

