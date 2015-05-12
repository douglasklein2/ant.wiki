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

Em lyra todo valor é um *objeto*, não existindo tipos primitivos. 
Objetos, no entanto não são acessados diretamente em lyra. Enquanto um 
objeto possui representação concreta na execução de um programa lyra, 
referências fornecem  os meios pelos quais objetos podem ser acessados 
e manipulados. Objetos são criados por expressões e opcionalmente 
associados à uma [referência nomeada](#referência-nomeada), por 
exemplo, na forma de uma variável.

Em particular, dois sub-tipos de expressão podem ser classificadas como 
<a name="object-expressions">*object expressions*</a>, servindo especialmente 
para a criação de objetos:

- Através de uma *aloc_expr* quando o objeto é construído a partir de uma 
  *classe*.
- Através de um literal. Expressões literais implicitamente criam objetos da 
  *classe* correspondente ao tipo do literal.
  
Além de *object expressions*, objetos podem ser produzidos por qualquer outro 
tipo de *expressão*, incluindo operadores binários, unários e métodos.

Independentemente do mecanismo utilizado para criação de objetos, o resultado 
sempre é uma [referência anônima](#referência-anônima) ao novo objeto. Usando 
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
Lyra não permite que objetos sejam acessados direta e explícitamente, ao invés 
disso, referências são usadas para intermediar o acesso à objetos. Enquanto 
objetos possuem tempo de vida possívelmente não relacionado com o escopo onde 
eles são originalmente construídos, referências possuem uma relação estrita 
com o escopo onde são definidas.

No momento em que uma referência é construída, o ponto no fluxo de 
controle do programa lyra onde essa referência deixará de existir pode 
ser determinado independentemente do valor atribuído à referência.

Uma referência pode ser:

- <a name="referência-nomeada"></a>*nomeada*: Possui um nome associado 
  (variáveis, fields)
- <a name="referência-anônima"></a>*anônima*: Não possui um nome associado.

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


#### Tempo de vida de referências Anônimas
O tempo de vida de uma [referência anônima](#referência-anônima) inicia 
imediatamente após a construção do objeto associado à referência, e termina no
final do [statement](#statements) onde a referência foi criada. No final do 
statement, após todo o código explícito contido no statement ter sido 
executado, todas as referências anônimas criadas no escopo do statement 
são destruídas na ordem inversa da qual foram criadas.

#### Tempo de vida de referências Nomeadas
O tempo de vida de uma referência nomeada depende do tipo de referência 
nomeada. No entanto, de modo geral as referências sempre morrem quando o 
escopo onde foram construídas chega ao final, na ordem inversa em que foram 
criadas.

##### Tempo de vida de Variáveis e Argumentos

Uma referência não pode ser acessada em um statement anterior à sua 
declaração, nem no próprio [statement](#statements) onde é declarada. No caso 
de argumentos, a sintaxe da linguagem impede a construção de qualquer 
tentativa de violar essa regra. No caso de variáveis, tal erro deve ser 
detectado em tempo de compilação. 

Ao utilizar a sintaxe onde múltiplas variáveis com o mesmo tipo são 
declaradas no mesmo [statement](#statements), as referências são criadas 
e inicializadas da esquerda para a direita, no entanto como todas as 
referências estão no mesmo statement, elas não podem referênciar umas às 
outras, mesmo as referências entre elas ocorra de maneira consistente com 
a criação das referências.

```ruby
def method(a1 : T1, a2 : T2) {
    //Referências acessíveis: [a1, a2]
    T3 v1, v2;
    //Referências acessíveis: [a1, a2, v1, v2]
    T4 v3;
    //Referências acessíveis: [a1, a2, v1, v2, v3]
    //Referência v3 é destruída
    //Referência v2 é destruída
    //Referência v1 é destruída
    //Referência a2 é destruída
    //Referência a1 é destruída
}
```

A referência é considerada existente imediatamente após o término da execução 
do [statement](#statements) onde foi declarada, e opcionalmente inicializada a 
partir de uma [referência anônima](#referência-anônima) (construída a 
partir de uma [expressão](#expressões)). Argumentos passam a existir como 
referência na ordem em que foram declarados, da esquerda para a direita. 
Quando um argumento passa a existir no escopo, o objeto fornecido como argumento 
à chamada é associado a referência. Antes da execução do primeiro statement do 
[método](#métodos), todos os argumentos já estarão presentes no escopo com 
seus objetos associados.

Se no statement onde for declarada, a variável não receber uma 
[expressão](#expressões) para sua inicialização, a referência não possuirá 
nenhum objeto associado, sendo comparada como igual à referência 
[null](#null) pelo operador [=](#igualdade). A tentativa de acessar o objeto 
de uma referância nula é um erro semântico em tempo de execução e o 
compilador não é obrigado verificar esse tipo de erro. Se um compilador 
implementar algum tipo de verificação, tal verificação deve no maimo produzir 
um *warning*, mesmo que o compilador possa afirmar com total certeza que o 
erro irá ocorrer durante a execução.

Quando a chamada do método para qual os argumentos foram fornecidos estiver 
prestes a terminar, após o final da execução do último 
[statement](#statements) e após a destruição das variáveis declaradas 
no escopo delimitante do [método](#método), as referências dos argumentos 
serão destruídas na ordem inversa em que foram criadas. O argumento mais a 
direita é a primeira referência destruída, e o argumento mais a esquerda é a 
última.

Quando o escopo onde uma variável foi declarada chega a seu fim, todas as 
variáveis declaradas nesse escopo são destruídas na ordem inversa em que 
foram declaradas. A destruição das variáveis inicia apenas após o fim da 
execução do último statement.

```ruby
def f() {
    T1 v1;
    //Referências acessíveis: [v1]
    if (v1 == null) {
        T2 v2;
        //Referências acessíveis: [v1, v2]
        //Referência v2 é destruída
    }
    //Referências acessíveis: [v1]
    //Referência v1 é destruída
}
```


##### Tempo de vida de Fields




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
> TODO

### Literais
> TODO

## Expressões
Uma expressão 


> TODO

### Operadores
Lyra fornece todos os operadores aritiméticos comuns, operadores de 
comparação, operadores lógicos e a possibilidade de usar métodos como 
operadores.  A seguir é apresentada a tabela de precedência de operadores 
da linguagem:

nr | precedência (decrescente)                                              | Associatividade
---|------------------------------------------------------------------------|----------------
 0 | [++, --](#incremento-decremento-pós-fixado) (unários pós-fixados)      | N/A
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
  - Decremento: `def infix __dec() : T`
- Tipos built-in aplicáveis:
  - [Int](#int), [Float](#float)

##### Semântica
Esses operadores são um caso especial e o compilador os trata como 
equivalentes ao seguinte código:
```ruby
x = x.__inc(); //equivalente a x++
x = x.__dec(); //equivalente a x--;
```

Ou seja, ao realizar uma operação de incremento ou decremento, um novo objeto 
é construído representando o resultado da operação, e esse novo objeto é 
atribuído à referência usada na *expressão*. O resultado da expressão é uma 
nova [referência anônima](#referência-anônima) ao objeto criado pela 
implementação da operação, antes do retorno dessa referência, a referência ao 
qual o operador foi aplicada já foi atualizado com uma cópia da nova 
referência.

Essa semântica é aplicável não apenas aos tipos built-in, mas também a 
qualquer tipo definido por usuário que venha a implementar os métodos 
adequados.

Esses operadores são a única situação, além do comando de atribuição onde 
referências são alteradas. Esse comportamento ocorre para garantir 
consistência da linguagem e comportamento intuítivo.

> Se ++ e -- afetassem diretamente o objeto referenciado, os tipos numéricos 
> não seriam mais imutáveis, e precisariamos de dois tipos de passagem de 
> parametros definição de ++/-- como açucar sintático resolve esse problema
> com menos esforço.

## Statements

## Classes e Interfaces
> TODO

### Métodos
> TODO

### Fields
> TODO

### Visibilidade
> TODO

## Herança
> TODO

## Enums
> TODO

## Símbolos pré-definidos
> TODO

### Tipos numéricos
> TODO

#### Int
> TODO

### String
> TODO

### Entrada/Saída


