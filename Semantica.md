# Semântica da Linguagem Lyra

- [Valores e Objetos](#valores-e-objetos)
  - [Referências](#referências)
  - [Variáveis](#variáveis)
  - [Literais](#literais)
- [Expressões](#expressões)
- [Statements](#statements)
- [Classes](#classes-e-interfaces)
  - [Métodos](#métodos)
  - [Fields](#fields)
  - [Visibilidade](#visibilidade)
- [Herança](#herança)
- [Enums](#enums)
- [Símbolos predefinidos](#símbolos-pré-definidos)


## Valores e Objetos

Em lyra todo valor é um *objeto*, não existindo tipos primitivos. Valores e 
objetos, no entanto, são conceitos distintos: Enquanto um objeto possui 
representação concreta na execução de um programa lyra, valores fornecem 
os meios pelos quais objetos podem ser acessados e manipulados. Objetos 
são criados por expressões e opcionalmente associados à uma referência, 
por exemplo, na forma de uma variável.

Em particular, dois sub-tipos de expressão servem como como 
<a name="object-expressions">*object expressions*</a>, servindo especialmente 
para a criação de objetos:

- Através de uma *aloc_expr* quando o objeto é construído a partir de uma 
  *classe*.
- Através de um literal. Expressões literais implicitamente criam objetos da 
  *classe* correspondente ao tipo do literal.
  
Além de *object expressions*, objetos podem ser produzidos por qualquer outro 
tipo de *expressão*, incluindo operadores binários, unários e métodos.

Independentemente do mecanismo utilizado para criação de objetos, o resultado 
sempre é uma [referência anônima](#referência-anonima) ao novo objeto. Usando 
um comando de atribuição essa referência pode ser copiada para uma 
[referência nomeada](#referência-nomeada).

### Tipo Dinâmico
Todo *objeto* possui uma única classe a partir da qual foi construído na forma 
de uma _instância_. Tal *classe* é definida como o *tipo dinâmico* do objeto, 
e o objeto é uma _instância_ da classe. O atributo *tipo dinâmico* de um 
objeto, no caso geral só pode ser afirmado em tempo de execução, e a linguagem
não oferece mecanismos  para verificação do *tipo dinâmico* de um objeto em 
tempo de compilação.

Se a *classe* da qual o *objeto* é uma instância pertencer à uma hierarquia 
de classes, o objeto é uma _instância_ de todas as classes que também são 
_generalizações_ do *tipo dinâmico* do objeto. No entanto, o *tipo dinâmico* 
de um objeto é o apenas o tipo mais especializada capaz de classificar o  
*objeto*.

### Referências
Objetos sempre são acessados por meio de referências. Como todo valor em lyra 
é um objeto, referências são o único mecanismo pelo qual dados podem ser 
acessados pelo código lyra.

Uma referência pode ser:

- <a name="referência-nomeada"></a>*nomeada*: Possui um nome associado 
  (variáveis, fields)
- <a name="referência-anonima"></a>*anônima*: Não possui um nome associado.

Referências anônimas não podem ter seu objeto referenciado alterado e nunca 
são nulas. Referências anônimas são criadas implícitamente para se referir a 
objetos produzidos a partir de _expressões_, incluindo _literais_ e retornos 
de métodos.

Uma referência _nomeada_ é criada na forma de uma _variável_, _argumento_, 
ou _field_ e se não incializada no momento de sua declaração, recebe como 
valor incial a referencia nula _null_. O símbolo usado para identificar a 
entidade agindo como referência (_variável_, _argumento_, _field_) também 
pode ser chamado de um *nome*. Referências nomeadas podem ser alteradas 
usando o comando de _atribuição_ *=* e podem passar a se referir 
ao mesmo objeto de uma referência _nomeada_ ou _anônima_.

<a name="referencias-copiadas">
Ambos os tipos de referência apenas podem ser copiados. Não há suporte 
sintático na linguagem para que seja criada uma referência para uma 
referência.

#### Passagem de argumentos em métodos
Como a única maneira de manipular dados em lyra é através de 
[referências](#referências), a passagem de argumentos durante a chamada de 
[métodos](#métodos) nunca ocorre por valor. No entanto, referências sempre 
são copiadas. Alterações no objeto feitas dentro do método chamado são 
visíveis após o retorno, já alterações na [referência](#referência), não são.

Exemplo:

```ruby
class A {
    def aquare(x : Int) : Int { 
        x = x * x; //alteração na referência
        //    ^--> Novo objeto Int criado
        return x;
    }
}
//...
    Int x = 2;
    Int y = (new A()).square(x);
    //x == 2 && y == 2;
```

Convenientemente, os [tipos numéricos](#tipos-numéricos) e [String](#string) 
são definidos como imutáveis, seus métodos e operadores nunca alteram os 
objetos envolvidos, mas  sim produzem novos objetos.

### Variáveis

TODO

### Literais
> TODO

## Expressões

> TODO

### Operadores
Lyra fornece todos os operadores aritiméticos comuns, operadores de 
comparação, operadores lógicos e a possibilidade de usar métodos como 
operadores.  A seguir é apresentada a tabela de precedência de operadores 
da linguagem:

nr | precedência (decrescente)                                              | Associatividade
---|------------------------------------------------------------------------|----------------
 0 | [++, -- (unários pós-fixados)](#incremento-decremento-pós-fixado)      | N/A
 1 | !, +, - (op. unários pré-fixados)                                      | N/A
 2 | *, /, %                                                                | Esquerda
 3 | +, -                                                                   | Esquerda
 4 | <, <=, >, >=                                                           | Esquerda
 5 | is, ==, !=                                                             | Esquerda
 6 | and                                                                    | Esquerda
 7 | or                                                                     | Esquerda
 8 | métodos infixados                                                      | Esquerda

As subseções subsequentes descrevem a semântica de cada um dos operadores 
built-in, de acordo com os tipos built-in da linguagem aos quais os 
operadores se aplicam.

Tipos definidos pelo usuário podem sobreescrever esses métodos e implementar 
semânticas não necessáriamente alinhadas com a descrita nessa especificação.
 
#### Incremento-Decremento pós-fixado

- Método para *override*:
  - Incremento: `def infix __inc() : T`
- Tipos built-in aplicáveis:
  - [Int](#int), [Float](#float)

##### Semântica
Esses operadores são um caso especial e o compilador os trata como 
equivalentes ao seguinte código:
```ruby
x = x.__inc(); //equivalente a x++
x = x.__dec(); //equivalnete a x--;
```

Ou seja, ao realizar uma operação de incremento ou decremento, um novo objeto 
é construído representando o resultado da operação, e esse novo objeto é 
atribuído à referência usada na *expressão*. O resultado da expressão é uma 
nova [referência anônima](#referência-anônima) ao objeto criado pela 
implementação da operação, antes do retorno dessa referência, a referência ao 
qual o operador foi aplicada já foi atualizado com uma cópia da nova 
referência.

Essa semântica é aplicável não apenas aos tipos built-in, mas também a 
qualquer tipo definido por usuário que venha a implementar os operadores 
adequados.

Esses oepradores são a única situação, além do comando de atribuição onde 
referências são manipuladas. Esse comportamento ocorre para garantir 
consistência da linguagem e comportamento intuítivo.

## Statements

## Classes e Interfaces
TODO

### Métodos
TODO

### Fields
TODO

### Visibilidade
TODO

## Herança
TODO

## Enums
TODO

## Símbolos pré-definidos
TODO

### Tipos numéricos
TODO

#### Int
TODO

### String
TODO

### Entrada/Saída


