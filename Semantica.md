# Semântica da Linguagem Lyra

- [Conceitos básicos](#conceitos-básicos)
  - [Identificador](#identificador)
  - [Símbolo](#símbolo)
  - [Expressões semânticas](#expressões-semânticas)
    - [lookup](#lookup)
    - [forall](#forall)
    - [ifexists](#ifexists)
    - [convertible](#convertible)
    - [is_a](#is_a)
    - [lyra](#lyra)
    - [resolve_overload](#resolve_overload)
- [Valores e Objetos](#valores-e-objetos)
  - [Tipo dinâmico](#tipo-dinâmico)
  - [Tipo estático](#tipo-estático)
  - [Referências](#referências)
    - [Tempo de vida de referências Anônimas](#tempo-de-vida-de-referências-anônimas)
    - [Tempo de vida de referências Nomeadas](#tempo-de-vida-de-referências-nomeadas)
      - [Tempo de vida de Variáveis e Argumentos](#tempo-de-vida-de-variáveis-e-argumentos)
      - [Tempo de vida de Fields](#tempo-de-vida-de-fields)
    - [Passagem de argumentos em métodos](#passagem-de-argumentos-em-métodos)  
  - [Variáveis](#variáveis) 
  - [Literais](#literais) 
- [Expressões](#expressões)
  - [Expressões elementares](#expressões-elementares)
  - [Chamadas de método e acesso a fields](#chamadas-de-método-e-acesso-a-fields) 
  - [Operadores](#operadores)
    - [Subscript](#subscript)
    - [Incremento-Decremento pós-fixado](#incremento-decremento-pós-fixado)
    - [Negação](#negação)  
    - [Positividade](#positividade)
    - [Negatividade](#negatividade)
    - [Multiplicação](#multiplicação)
    - [Divisão](#divisão)
    - [Módulo](#módulo)
    - [Adição](#adição)
    - [Subtração](#subtração)
    - [Menor](#menor)
    - [Menor ou Igual](#menor-ou-igual)
    - [Maior ou Igual](#maior-ou-igual)
    - [Maior](#maior)
    - [Is](#is)
    - [Igualdade](#igualdade)
    - [Diferença](#diferença)
    - [And](#and)
    - [Or](#or)
    - [Métodos infixados](#métodos-infixados)
- [Statements](#statements) 
  - [Statement Expressão](#statement-expressão)
  - [nop](#nop)
  - [Statement de Escopo](#statement-de-escopo)
  - [Declaração de variável](#declaração-de-variável)
  - [super](#super)
  - [if](#if)
  - [for](#for)
  - [while](#while)
  - [forever](#forever)
  - [switch](#switch)
  - [break](#break)
  - [continue](#continue)
  - [return](#return)
- [Classes](#classes) *
  - [Métodos](#métodos) *
  - [Fields](#fields) *
  - [Visibilidade](#visibilidade) *
- [Herança](#herança) *
- [Enums](#enums) *
- [Símbolos predefinidos](#símbolos-pré-definidos)
  - [Object](#object)
  - [null](#null)
  - [void](#void)
  - [Number](#number)
  - [Int](#int)
  - [Bool](#bool)
    - [true](#true)
    - [false](#false)
  - [String](#string)
- [Entrada/Saída](#entrada-saída)
  - [Output](#output)
    - [out](#out)
  - [Input](#input)
    - [in](#in)


## Conceitos básicos

### Identificador
Nome atribuído à um [símbolo](#símbolo). Identificadores são usados para 
se representar simbolicamente.

O identificador identifica o símbolo dentro do [escopo](#escopo) desse 
símbolo. Consulte a definição do tipo do símbolo referenciado para obter 
as regras semânticas relativas ao escopo e a visibilidade do símbolo. 

### Símbolo
Entidade representada por um [identificador](#identificador). Símbolos 
são criados para representar:

- [classes](#classes),;
- [referências](#referências-nomeadas);
  - [variáveis](#variáveis); 
  - [argumentos](#argumentos);
- [métodos](#métodos).

Símbolos sempre residem em um [escopo](#escopo) e são visíveis dentro desse 
escopo, isto é, [identificadores](#identificador) usados dentro do mesmo 
escopo que o símbolo se referem ao símbolo. Alguns símbolos, como 
[métodos](#métodos) definem regras semânticas adicionais que permitem seu 
acesso em escopos relacionados diretamente ou indiretamente com o escopo 
onde foram definidos.

### Expressões semânticas

Na definição dos atributos semânticos é utilizada uma psudo linguagem para 
construir expressões semânticas utilizadas para definir os atributos 
semânticos. 

A maioria dos atributos semânticos recebem nomes e significados no momento de 
sua definição neste documento, no entanto, atributos cujo nome inicia com 
`assert_` possuem um significado adicional:

- Expressões que definem esses atributos sempre são avaliadas para 
  `true`ou `false`
- Caso a expressão avalie para `false`, o código lyra para o qual o atributo 
  foi computado está semanticamente incorreto, e o compilador deve emitir um 
  erro.

Abaixo são definidas algumas das funções da pseudo linguagem.

#### lookup
Busca na tabela de símbolos o símbolo identificado pela string fornecida como 
argumento. O símbolo pode ser um tipo, variável ou método e pode ser repassado 
à outras funções, como [convertible](#convertible) e [is_a](#is_a).

A busca na tabela de símbolos é sensível ao escopo do código lyra para o qual 
a expressão semântica atual está sendo computada.

#### forall
`forall(x, semantic_expr_using_x)` avalia a expressão `semantic_expr_using_x` 
para todo valor possível de x onde seja possível avaliar a expressão. `x` 
normalmente é transformado em um inteiro, no entanto o significado de `x` 
e os valores de `x` são inferidos a partir do contexto onde `x` é usado na 
expressão fornecida. 

O retorno de forall é `true` se, e somente se, para todas as instanciações 
possíveis de `x`, a expressão avaliada produziu um valor `true`. 

```
grandRule.assert_sober_programmer = 
    forall(x, ruleA(x).assert_sober_programmer)
```

A expressão fornecida pode produzir efeitos colaterais, como atribuir um 
argumento:

```
forall(x, ruleA(x).attrib = !ruleB(x).attrib)
```

#### ifexists
```
ifexists(expr, expr_then, expr_else)
```

Caso `expr` se refira à uma variável sintática que exista (por exemplo 
`expr(0)` em `'for' '(' varDecl? ';'  expr ';' expr')'`, retorna o 
resultado da expressão semântica `expr_then`. Caso `expr` se refira à uma 
variável sintática que não exista, então `ifexists` retorna o resultado 
de avaliar `expr_else`.


#### convertible
```
convertible(x, y)
```
`x` e `y` são símbolos representando tipos e `is_a` retorna `true` se, e 
somente se:

- `is_a(x, y) == true`; ou
- `y` define um construtor que recebe um único argumento `z` e 
  `is_a(x, z) == true`.

Conversões implícitas de tipo em lyra envolvem a criação de um novo objeto 
do tipo desejado usando um construtor que recebe como único argumento uma 
instância do tipo que atualmente se tem em mãos. Conversões implícitas 
não podem ser encadeadas.


#### is_a
```
is_a(x, y)
```
`x` e `y` são símbolos representando tipos e `is_a` retorna `true` se, e 
somente se:

- `x` e `y` forem o mesmo tipo; ou
- `x` representa um tipo que é uma especialização de `y`. Os únicos mecanismos 
   de lyra que permitem esse tipo de relação são [herança](#herança) e 
   implementação de [interfaces](#interfaces).
Retorna `true` se, e somente se,  

#### lyra
Recebe uma string e produz uma representação equivalente ao que seria 
produzido caso a string fosse processada pelo compilador lyra no 
contexto dentro do código lyra onde o atributo está sendo computado.

Essa função é utilizada ao definir atributos que definem reescritas 
de açúcares sintáticos, como a maioria dos [operadores](#operadores)

#### resolve_overload
```
resolve_overload(c, m, a...)
```
Dados:
- o símbolo de uma [classe](#classes) ou [interface](#interfaces) `c`,
- a string do nome do método de `c` ou o símbolo representando esse método `m`
- Uma lista `a...` de símbolos representando os tipos estáticos dos argumentos
  do método.
  
Retorna o símbolo de um método declarado em `c` de nome `m`, que deve ser 
chamado para os argumentos dos tipos `a...`. Em outras palavras, essa função 
realiza a resolução de overloading.

Caso não exista um método que satisfaça esses requisitos, a função retorna 
`null`.

Overloading de métodos é resolvido de acordo com o seguinte algoritmo:

- Construa o conjunto `C1` de métodos estaticamente acessíveis da classe 
  `c` (são métodos definidas na classe `c`, em seus [pais](#herança) diretos 
  ou indiretos, ou em [interfaces](#Interfaces) implementadas pela classe);
- Construa `C2` removendo símbolos que sejam overrides de outros métodos, 
  mantenha apenas os símbolos definidos nos tipos mais genéricos.
- Construa `C3` mantendo apenas os métodos de `C2` que possuem tantos 
  parâmetros quanto o tamanho da lista `a...`
- Existe algum método `m` em  `C3` tal que para todo parâmetro `p[i]` de 
  `m`, `is_a(a[i], p[i]) == true`?
  - Se existir, retorne o símbolo desse método.
  - Caso não exista tal match exato, execute a função `choose(C3, a...)`
  
```c
choose(set, a...) {
    //try is_a relationship for first argument
    subset = {};
    foreach(candidate in set) {
        if (is_a(a[0] candidate.arguments[0])) 
            subset.insert(candidate);
    }
    if (len(a) == 1) { //recursion base-case
        x = len(subset) == 1 ? subset[0] : null;
    } else { //recurse
        x = choose(subset, a.slice(1, len(a)));
    }
    if (x != null) //return if we have a result
        return x;
    
    //failed, try converting first argument
    subset = {};
    foreach(candidate in set) {
        if (convertible(a[0], candidate.arguments[0]))
            subset.insert(candidate);
    }
    if (len(a) == 1) {//recursion base-case
        return len(subset) == 1 ? subset[0] : null;
    }
    //recurse
    return choose(subset, a.slice(1, len(a)));
}
```

## Valores e Objetos

Em lyra todo valor é um *objeto*, não existindo tipos primitivos. 
Objetos, no entanto não são acessados diretamente em lyra. Enquanto um 
objeto possui representação concreta na execução de um programa lyra, 
referências fornecem  os meios pelos quais objetos podem ser acessados 
e manipulados. Objetos são criados por expressões e opcionalmente 
associados à uma [referência nomeada](#referência-nomeada), por 
exemplo, na forma de uma variável.

Em particular, dois subtipos de expressão podem ser classificadas como 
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

### Tipo estático
O tipo estático de uma [referência](#referências) em lyra é o tipo conforme 
conhecido em tempo de compilação. Tipos estáticos são usados para vários 
propósitos de verificação e semântica e geração de código, incluindo 
[resolução de overload](#resolve_method) e 
[conversões de tipos](#convertible). 

O tipo dinâmico pode ser igual ao próprio tipo estático, ou uma especialização 
deste.

A tabela abaixo define como o tipo estático pode ser calculado de acordo com 
atributos associados à gramática da linguagem lyra. Lembre que como a maioria 
dos [operadores](#operadores) são reescritos para chamadas de método, os 
elementos sintáticos relacionados com esses operadores não possuem o atributo
type definido.

Sintaxe                                       |  Atributo Semântico type
----------------------------------------------|--------------------------
`factor -> NUMBER`                            | `factor.type = Number`
`factor -> STRING`                            | `factor.type = String`
`factor -> NULL`                              | `factor.type = Object`
`factor -> lvalue`                            | `TODO`
`factor -> alocExpr`                          | `factor.type = alocExpr.type`
`factor -> BOOLEAN_VALUE`                     | `factor.type = Bool`
`aloc_expr -> 'new' IDENT '(' args ')'`       | `aloc_expr.type = lookup(IDENT(0)).type`
`aloc_expr -> 'new' IDENT ( '[' expr ']' )+`  | `aloc_expr.type = lookup(IDENT(0)).type`
`callOp -> IDENT . IDENT ('(' args ')')?`     | `callOp.type = lookup(IDENT(1)).returnType`
`expr -> IDENT '=' expr`                      | `expr.type = lookup(IDENT(0)).type` 
[varDecl](#declaração-de-variável)`-> type varDeclUnit (',' varDeclUnit)* ('=' expr (',' expr)* )?;` | Para todo `x`: `lookup(varDeclUnit(x).IDENT(0)).type = lookup(type.IDENT(0))`

### Referências
Lyra não permite que objetos sejam acessados direta e explicitamente, ao invés 
disso, referências são usadas para intermediar o acesso à objetos. Enquanto 
objetos possuem tempo de vida possivelmente não relacionado com o escopo onde 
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
são nulas. Referências anônimas são criadas implicitamente para se referir a 
objetos produzidos a partir de _expressões_, incluindo _literais_ e retornos 
de métodos.

Uma referência _nomeada_ é criada na forma de uma _variável_, _argumento_, 
ou _field_ e se não incializada no momento de sua declaração, recebe como 
valor inicial a referencia nula _null_. O símbolo usado para identificar a 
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
referências estão no mesmo statement, elas não podem referenciar umas às 
outras, mesmo as referências entre elas ocorra de maneira consistente com 
a criação das referências.

```scala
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
de uma referencia nula é um erro semântico em tempo de execução e o 
compilador não é obrigado verificar esse tipo de erro. Se um compilador 
implementar algum tipo de verificação, tal verificação deve no máximo produzir 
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

```scala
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
> TODO

#### Passagem de argumentos em métodos
Como a única maneira de manipular dados em lyra é através de 
[referências](#referências), a passagem de argumentos durante a chamada de 
[métodos](#métodos) nunca ocorre por valor. No entanto, referências sempre 
são copiadas. Alterações no objeto feitas dentro do método chamado são 
visíveis após o retorno, já alterações na [referência](#referência), não são.

Exemplo:

```scala
class A {
    def square(x : Int) : Int { 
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
Variáveis são um dos dois tipos de 
[referências nomeadas](#referências-nomeadas) e são definidas pelo statement
de [declaração de variável](#declaração-de-variável). As variáveis são 
identificadas pelo seu nome e podem ser acessadas a partir do próximo 
statemet depois de sua declaração até o final do escopo. Veja 
[Tempo de vida de Variáveis e Argumentos](#tempo-de-vida-de-variáveis-e-argumentos).

### Literais
Literais são um tipo de [expressões elementares](#expressões-elementares)
que representam implicitamente a criação de um objeto que contenha o 
valor representado pelo objeto. O resultado da avaliação da 
(sub-)expressão composta de um literal é uma 
[referência anônima](#referência-anônima) à um objeto possívelmente 
recém-criado que representa o valor representado pelo literal.

#### Literais numéricos
- Sintaxe: `NUMBER -> ([0-9] | [1-9][0-9]*)( '.' [0-9]+ )? ;`
- Atributos semânticos: `NUMBER.type = indexOf(NUMBER(0).text, '.') >= 0 ? Number : Int`

Produz uma instância de Number que representa o valor decimal 
especificado pelo texto do literal. Se o texto do literal não 
incluir o símbolo '.', uma instância de Int é produzida.

#### Literais String
- Sintaxe: `STRING -> '"' ( '\\"' | . )*? '"' ;`
- Atributos semânticos: `STRING.type = String`

Produz uma instância de string cujo conteúdo é o texto `STRING.text`. 
Backslashes Dentro do texto da string, um `"` pode ser inserido 
escapando o caractere com um único `\`.

## Expressões

Uma expressão pode ser obtida através de uma única referência à um objeto, ou 
através de operações que envolvam referências a objetos e produzam outra 
referência.

### Expressões elementares
Expressões elementares são expressões que envolvem apenas um objeto de origem 
(na forma de uma [referência](#referências)) e produzem como resultado uma 
referência à esse mesmo objeto.

- [Variáveis](#variáveis): Uma expressão composta de um 
  [identificador](#identificador) que se refere à uma [variável](#variáveis) 
  produz como resultado uma referência que é a cópia da referência nomeada 
  pela variável no momento em que a expressão for avaliada;
- [Literais](#literais): Um literal define uma expressão, que quando avaliada 
  causará a criação de um objeto conforme definido pelo literal. O resultado 
  de uma expressão literal é uma referência à esse objeto criado.

### Chamadas de método e acesso a fields
- Sintaxe: `factor -> factor '.' IDENT ( '(' args ') )?  # memberFactor`
- Atributos semânticos: 
```
factor.type = lookup(factor(0).type).hasField(IDENT(0).text) 
        ? lookup(factor(0).type).lookup(IDENT(0).text).type
        : resolve_overload(factor(0).type, 
            IDENT(0).text, 
            map(x in args, x.type)
        ).returnType
    )
```

Como chamadas de métodos sem argumentos podem omitir seus parênteses, 
sintáticamente a distinção entre acesso à fields e chamada de métodos 
é ambígua. Essa ambiguidade é resolvida semânticamente verificando o 
tipo a entidade mencionada.

No caso de chamadas de método, a expressão avalia para a chamada do 
método. O tipo estático da expressão é o tipo estático do retorno do 
método, e a referência retornada é uma referência anônima ao objeto 
produzido pelo método. Veja [Passagem de argumentos em métodos](#passagem-de-argumentos-em-métodos)
para uma discussão de como os argumentos são fornecidos à invocaçaõ do 
método. 

No caso de acesso à fields, o tipo estático da expressão, será o tipo 
estático do field, e o acesso ao field é um acesso à uam 
[referência nomeada](#referência-nomeada). Acesso de leitura ao field 
produz uma cópia da referência nomeada na forma de uma 
[referência anônima](#referência-anônima). Acesso de escrita (lado 
esquerdo de uma expressão de atribuição) produz acesso direto à referência 
nomeada, permtindo alteração direta do field:

```
table.height = 2 * table.height;
//table.height dobrada
```

### Operadores
Lyra fornece todos os operadores aritméticos comuns, operadores de 
comparação, operadores lógicos e a possibilidade de usar métodos como 
operadores.  A seguir é apresentada a tabela de precedência de operadores 
da linguagem:

nr | precedência (decrescente)                                                       | Associatividade
---|---------------------------------------------------------------------------------|----------------
 0 | [.](#chamadas-de-método-e-acesso-a-fields), [()](#chamadas-de-método-e-acesso-a-fields), [[]](#subscript)                                                                       | Esquerda
 1 | [++, --](#incremento-decremento-pós-fixado) (unários pós-fixados)               | Esquerda
 2 | [!](#negação), [+](#positividade), [-](#negatividade) (op. unários pré-fixados) | Direita
 3 | [*](#multiplicação), [/](#divisão), [%](#módulo)                                | Esquerda
 4 | [+](#adição), [-](#subtração)                                                   | Esquerda
 5 | [<](#menor), [<=](#menor-ou-igual), [>=](#maior-ou-igual), [>](#maior)          | Esquerda
 6 | [is](#is), [==](#igualdade), [!=](#diferença)                                   | Esquerda
 7 | [and](#and)                                                                     | Esquerda
 8 | [or](#or)                                                                       | Esquerda
 9 | [=](#atribuição)                                                                | Direita
10 | [métodos infixados](#métodos-infixados)                                         | Esquerda

Em lyra, todos os operadores são implementados através de métodos. O 
compilador, ao processar uma expressão, converte a expressão com operadores em 
uma expressão equivalente que consiste unicamente de 
[expressões elementares](#expressões-elementares) compostas por 
[chamadas de método](#chamadas-de-método). Uma expressão de operadores sempre 
será convertida em uma única chamada de método, cujos argumentos podem ser 
o resultado de outras chamadas de métodos e assim recursivamente. O resultado 
da expressão é o resultado da chamada de método resultante da reescrita 
realizada pelo compilador.

O algoritmo de conversão de expressões com operadores em expressões de 
chamadas de métodos é razoavelmente simples, e é formalizado na forma de 
uma gramática de atributos. O atributo que define a expressão lyra 
equivalente à expressão com operadores é chamado `mexpr` (de method 
expression) e a definição de como esse atributo é sintetizado é fornecida na 
documentação de cada um dos operadores.

> Na definição dos atributos, `lyra()` é uma função que recebe uma string e 
> produz uma representação equivalente ao que seria produzido caso a string 
> fosse processada pelo compilador lyra no contexto dentro do código lyra 
> onde o atributo está sendo computado. A linguagem usada para definir os 
> atributos é uma psudo linguagem.

Os operadores [=](#atribuição) e [.](#acesso-a-membro) não são convertidos 
pelo atributo mexpr. Tais operadores não são implementados diretamente pelo 
compilador e não podem ser sobrescritos pelo código lyra.

As subseções subsequentes descrevem a semântica de cada um dos operadores 
built-in, de acordo com os tipos built-in da linguagem aos quais os 
operadores se aplicam.

Tipos definidos pelo usuário podem sobrescrever esses métodos e implementar 
semânticas não necessariamente alinhadas com a descrita nessa especificação.

#### Subscript
- Métodos de T:
  - Acesso: `def infix __at(I) : E`
  - Modificação (quando usado à direita de '='): `def infix __set(I, E)`
- Sintaxe: `factor -> factor '[' expr ']'`
- Atributos:
```scala
factor.mexpr = lyra(factor(0) + ".__at(" + expr(0) + ")")
```
- Caso especial quando usada `expr(0)` expande para `factor '[' expr ']'` em
  `expr -> <assoc=right> expr '=' expr`:
```scala
//Regra:
expr -> <assoc=right> expr(0) '=' expr(1)

//Derivação (parcial)
expr => expr(0) '=' expr(1)
expr(0) => unaryexpr(0)
unaryexpr(0) => factor(0)
factor(0) => factor(0) '[' expr(0) ']'

//Atributo mexpr
expr.mexpr = lyra(
    expr(0).unaryexpr(0).factor(0).factor(0)  +
    ".__set(" + 
        expr(0).unaryexpr(0).factor(0).expr(0) + "," +
        expr(1) + 
    ")"
)
```

##### Semântica para arrays

Quanda aplicada à [arrays built-in](#declaração-de-variável), o uso do operador é 
reescrito para `__at` ou `__set` (de acordo com o contexto), sendo que:
- O tipo `I` deve ser `Int`
- O tipo `E` deve ser o tipo de elemento do array.
 
#### Incremento-Decremento pós-fixado
- Métodos de `T`:
  - Incremento: `def infix __inc() : T`
  - Decremento: `def infix __dec() : T`
- Tipos built-in aplicáveis:
  - [Number](#number)
- Sintaxe:
  - `unaryexpr -> factor (++ | --)`
- Atributos: 
```scala
unaryexpr -> unaryexpr ++ ;
unaryexpr.mexpr = factor(0).name == null 
    ? lyra(unaryexpr(0) + ".__inc()") 
    : lyra(unaryexpr(0).name + "=" + unaryexpr(0).name + ".__inc()");

unaryexpr -> unaryexpr -- ;
unaryexpr.mexpr = unaryexpr(0).name == null 
    ? lyra(unaryexpr(0) + ".__dec()") 
    : lyra(unaryexpr(0).name + "=" + unaryexpr(0).name + ".__dec()");
```

##### Semântica
Para derivados de [Number](#number), `__inc` retorna um novo objeto cujo valor 
representado é o valor do objeto original, acrescido de uma unidade.

Para derivados de [Number](#number), `__dec` retorna um novo objeto cujo valor 
representado é o valor do objeto original, decrescido de uma unidade.

Esses operadores são um caso especial e o compilador os trata como 
equivalentes ao seguinte código:
```scala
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

Embora a implementação dos métodos `__inc()` e `__dec()` possa ser 
redefinida pelo usuário com uma semântica descrita, o efeito colateral 
de redefinição da referência envolvida na operação não pode ser 
removido ou alterado.

Esses dois operadores são a única situação além do operador [=](#atribuição) 
onde referências são afetadas. Isso ocorre pois intuitivamente `x++` sempre 
afeta `x`, a alteração na referência permite que tipos imutáveis como 
[Number](#Number) implementem versões imutáveis de `__inc()` sem induzir o 
programador a cometer um acidente grave.

#### Negação
- Método de `T`: `def infix __not : T`
- Tipos built-in aplicáveis:
  - [Bool](#bool)
  - [Number](#number)
- Sintaxe:
  - `unaryexpr -> ! unaryexpr`
- Atributos: `unaryexpr.mexpr = lyra(unaryexpr(0) + ".__not");`

##### Semântica
Negação lógica para [Bool](#bool), ou teste de igualdade com zero para 
[Number](#number).

```scala
class Bool {
    //...
    def infix __not : Bool {
        return this == false;
    }
    //...
}
class Number {
    //...
    def infix __not : Bool {
        return this == 0;
    }
    //...
}
```

#### Positividade
- Método de `T`: `def infix __positive : T`
- Tipos built-in aplicáveis: [Number](#number)
- Sintaxe: `unaryexpr -> + unaryexpr`
- Atributos: `unaryexpr.mexpr = lyra(unaryexpr(0) + ".__positive");`

##### Semântica
Multiplica o número por (+1), sendo a operação complementar ao 
[- unário](#negatividade). Esse operador é inútil por padrão, uma classe de 
usuário pode implementar uma semântica útil.

```scala
class Number {
    //...
    def infix __positive: Number {
        Number n = new Number(this);
        return n;
    }
    //...
```

#### Negatividade
- Método de `T`: `def infix __negative : T`
- Tipos built-in aplicáveis: [Number](#number)
- Sintaxe: `unaryexpr -> - unaryexpr`
- Atributos: `unaryexpr.mexpr = lyra(unaryexpr(0) + ".__negative");`

##### Semântica
Multiplica o número por (-1), efetivamente invertendo o sinal do número. 
Literais negativos não fazem menção a esse método, pois já são léxicamente 
interpretados como números negativos.

```scala
class Number {
    //...
    def infix __negative : Number {
        return this * -1;
    }
    //...
}
```

#### Multiplicação
- Método de `T`: `def infix __multiplied(rhs: T) : T`
- Tipos built-in aplicáveis: [Number](#number)
- Sintaxe: `expr -> expr * expr`
- Atributos: `expr.mexpr = lyra(expr(0)  + ".__multiplied(" + expr(1) + ")");`

##### Semântica para tipos built-in
Produz um novo Number tal que o valor numérico representado por esse 
número seja o correspondente à multiplicação do valor numérico 
representado pelo objeto cujo método é invocado pelo valor numérico 
representado por `rhs`.

#### Divisão
- Método de `T`: `def infix __divided(rhs: T) : T`
- Tipos built-in aplicáveis: [Number](#number)
- Sintaxe: `expr -> expr / expr`
- Atributos: `expr.mexpr = lyra(expr(0)  + ".__divided(" + expr(1) + ")");`

##### Semântica para tipos built-in
Produz um novo Number tal que o valor numérico representado por esse 
número seja o correspondente à divisão do valor numérico 
representado pelo objeto cujo método é invocado pelo valor numérico 
representado por `rhs`.


#### Módulo
- Método de `T`: `def infix __remainder(rhs: U) : T`
- Tipos built-in aplicáveis: `T` = [Number](#number), `U` = [Int](#int)
- Sintaxe: `expr -> expr % expr`
- Atributos: `expr.mexpr = lyra(expr(0)  + ".__remainder(" + expr(1) + ")");`

##### Semântica para tipos built-in
Produz um novo Number tal que o valor numérico representado por esse 
número seja o correspondente ao resto da divisão inteira do valor numérico 
representado pelo objeto cujo método é invocado pelo valor numérico 
representado por `rhs`.

Embora a assinatura do método esteja localizada em [Number](#number) 
e especifique como retorno, [Number](#number), se o objeto cujo método 
for invocado for uma instância de [Int](#int), o resultado também será 
uma instância de [Int](#int).


#### Adição
- Método de `T`: `def infix __added(rhs: T) : T`
- Tipos built-in aplicáveis: `T` = [Number](#number)
- Sintaxe: `expr -> expr + expr`
- Atributos: `expr.mexpr = lyra(expr(0)  + ".__added(" + expr(1) + ")");`

##### Semântica para tipos built-in
Produz um novo Number tal que o valor numérico representado por esse 
número seja o correspondente à soma do valor numérico representado pelo 
objeto cujo método é invocado com o valor numérico representado por `rhs`.


#### Subtração
- Método de `T`: `def infix __subtracted(rhs: T) : T`
- Tipos built-in aplicáveis: `T` = [Number](#number)
- Sintaxe: `expr -> expr - expr`
- Atributos: `expr.mexpr = lyra(expr(0)  + ".__subtracted(" + expr(1) + ")");`

##### Semântica para tipos built-in
Produz um novo Number tal que o valor numérico representado por esse 
número seja o correspondente à subtração do valor numérico representado pelo 
objeto cujo método é invocado pelo valor numérico representado por `rhs`.


#### Menor
- Método de `T`: `def infix __less(rhs: T) : Bool`
- Tipos built-in aplicáveis: 
  - `T` = [Number](#number)
  - `T` = [String](#string)
- Sintaxe: `expr -> expr < expr`
- Atributos: `expr.mexpr = lyra(expr(0)  + ".__less(" + expr(1) + ")");`

##### Semântica para Number
Retorna `true` se e somente se o valor representado pelo objeto cujo método 
é invoca for **menor e diferente** que o valor numérico representado por `rhs`.

##### Semântica para String
Retorna `true` se e somente se a [String](#string) cujo método foi invocado 
é diferente da string representada por `rhs` e deve ser ordenada 
lexicograficamente **antes** da `String` representada por `rhs`.


#### Menor ou Igual
- Método de `T`: `def infix __lessorequal(rhs: T) : Bool`
- Tipos built-in aplicáveis: 
  - `T` = [Number](#number)
  - `T` = [String](#string)
- Sintaxe: `expr -> expr <= expr`
- Atributos: `expr.mexpr = lyra(expr(0)  + ".__lessorequal(" + expr(1) + ")");`


##### Semântica para Number
Retorna `true` se e somente se o valor representado pelo objeto cujo método 
é invoca for **menor ou igual** que o valor numérico representado por `rhs`.

##### Semântica para String
Retorna `true` se e somente se a [String](#string) cujo método foi invocado 
deve ser ordenada lexicograficamente **antes** da `String` representada por 
`rhs`, ou é **igual** à string representada por `rhs`.

#### Maior ou Igual
- Método de `T`: `def infix __greaterorequal(rhs: T) : Bool`
- Tipos built-in aplicáveis: 
  - `T` = [Number](#number)
  - `T` = [String](#string)
- Sintaxe: `expr -> expr >= expr`
- Atributos: `expr.mexpr = lyra(expr(0)  + ".__greaterorequal(" + expr(1) + ")");`


##### Semântica para Number
Retorna `true` se e somente se o valor representado pelo objeto cujo método 
é invoca for **maior ou igual** que o valor numérico representado por `rhs`.

##### Semântica para String
Retorna `true` se e somente se a [String](#string) cujo método foi invocado 
deve ser ordenada lexicograficamente **depois** da `String` representada por 
`rhs`, ou é **igual** à string representada por `rhs`.


#### Maior
- Método de `T`: `def infix __gretar(rhs: T) : Bool`
- Tipos built-in aplicáveis: 
  - `T` = [Number](#number)
  - `T` = [String](#string)
- Sintaxe: `expr -> expr > expr`
- Atributos: `expr.mexpr = lyra(expr(0)  + ".__gretar(" + expr(1) + ")");`

##### Semântica para Number
Retorna `true` se e somente se o valor representado pelo objeto cujo método 
é invoca for **maior e diferente** que o valor numérico representado por `rhs`.

##### Semântica para String
Retorna `true` se e somente se a [String](#string) cujo método foi invocado 
é diferente da string representada por `rhs` e deve ser ordenada 
lexicograficamente **depois** da `String` representada por `rhs`.


#### Is
- Método de `T`: `def infix __is(rhs: Class) : Bool`
  - Proibido sobrescrever
- Tipos built-in aplicáveis: Descendentes de [Object](#object)
- Sintaxe: `expr -> expr is expr`
- Atributos: `expr.mexpr = lyra(expr(0)  + "__is(" + expr(1) + ")");`

##### Semântica 
Retorna true se, e somente se, as referências resultantes de expr(0) e expr(1)
produzem referências ao mesmo objeto.



#### Igualdade
- Método de `T`: `def infix __equals(rhs: Class) : Bool`
- Tipos built-in aplicáveis: Descendentes de [Object](#object)
- Sintaxe: `expr -> expr == expr`
- Atributos: `expr.mexpr = lyra(expr(0)  + ".__equals(" + expr(1) + ")");`

##### Semântica 
Retorna true se, e somente se, os dois objetos são iguais. [Number](#number) 
e [String](#string) implementam esse operador de modo que seus conteúdos 
sejam comparados (no caso de `String`, a comparação é sensível a case).

Para os demais objetos, a implementação em [Object](#object) verifica apenas 
se os objetos envolvidos na operação são a mesma instância, apenas se forem 
a mesma instância serão considerados iguais.

#### Diferença
- Método de `T`: `def infix __notequals(rhs: Class) : Bool`
- Tipos built-in aplicáveis: Descendentes de [Object](#object)
- Sintaxe: `expr -> expr != expr`
- Atributos: `expr.mexpr = lyra(expr(0)  + ".__notequals(" + expr(1) + ")");`

##### Semântica 
Equivalente a `!__equals(rhs)`, veja [Object](#object).


#### And
- Método de `T`: `def infix and(rhs: Class) : Bool`
- Tipos built-in aplicáveis: [Bool](#bool)
- Sintaxe: `expr -> expr and expr`
- Atributos: `expr.mexpr = lyra(expr(0)  + ".and(" + expr(1) + ")");`

##### Semântica para Bool
```scala
class Bool {
    def infix and(rhs: Bool) : Bool {
        if (this == true) {
            if (rhs == true) {
                return true;
            }
        }
        return false;
    }
}
```


#### Or
- Método de `T`: `def infix or(rhs: Class) : Bool`
- Tipos built-in aplicáveis: [Bool](#bool)
- Sintaxe: `expr -> expr and expr`
- Atributos: `expr.mexpr = lyra(expr(0)  + ".or(" + expr(1) + ")");`


##### Semântica para Bool
```scala
class Bool {
    def infix or(rhs : Bool) : Bool {
        if (this == true) {
            return true;
        }
        if (rhs == true) {
            return true;
        }
        return false;
    }
}
```

#### Atribuição
- Método: N/A, implementado pelo compilador
- Aplicável à referências ([Variáveis](#variáveis) e [Fields](#fields)).
- Sintaxe: `expr -> IDENT = expr`
- Atributos: N/A

##### Semântica
Altera o objeto referenciado pela [variável](#variáveis) identificada por 
`IDENT(0)`. A atribuição está sujeita as regras de tipagem, usuais: o [tipo 
estático](#tipo-estático) de `expr(0)` deve ser compatível com o tipo 
estático da variável identificada por `IDENT(0)`.

`IDENT(0)` deve se referir à uma variável já acessível (veja [Tempo de vida 
de Variáveis e Argumentos](#tempo-de-vida-de-variáveis-e-argumentos)). 

O retorno dessa expressão é o novo valor da variável `IDENT(0)`, que deve 
ser a referência resultando de `expr(0)`.

#### Métodos infixados
- Método: o próprio método
- Aplicável a qualquer tipo
- Sintaxe: `expr -> expr IDENT expr`
- Atributos: `expr.mexpr = lyra(expr(0)  + "." + IDENT(0) + "(" + expr(1) + ")");`

##### Semântica

A semântica de um método infixado definido pelo usuário é, obviamente, 
definida pelo usuário. As únicas obrigatoriedades impostas pela linguagem 
são:

- Métodos infixados de usuário possuem o menor nível de precedência
- Todos os métodos infixados de usuário compartilham o mesmo nível de precedência
- Todos os métodos infixados de usuário tem associatividade a esquerda.

> Não há suporte a métodos infixados de usuário unários, para essas situações 
> use métodos normais.

## Statements

Statements servem para especificar que ações devem ser realizadas por um 
programa lyra, e diferentemente de expressões, não produzem valores. Uma 
expressão no entanto pode ser usada como statement, nesse caso o valor 
produzido pela expressão é ignorado, mas os efeitos colaterais como a 
atribuição de uma nova referência à uma variável permanecem.

Statements também delimitam o tempo de vida de variáveis anônimas criadas 
por expressões que estão contidas dentro do statement, veja 
[Tempo de vida de variáveis anônimas](#tempo-de-vida-de-referências-anônimas).

Sintaxe:
```
statement ->  varDecl ';'
          |   returnstat ';'
          |   superstat  ';'
          |   ifstat
          |   forstat
          |   whilestat
          |   forever
          |   switchstat
          |   scopestat
          |   expr ';'
          |   'break' ';'
          |   'continue' ';'
          |   ';' ;
```

### Statement Expressão
Sintaxe: `statement -> expr ';'`

Computa uma expressão e ignora o resultado. Apenas efeitos colaterais da 
expressão, como alterações em objetos, alterações de referências 
nomeadas permanecem.

### nop
Sintaxe: `statement -> ';'`

Não produz nenhum efeito colateral, nem mesmo um pequeno atraso da execução.
Esse statement é inútil.

### Statement de Escopo
Sintaxe: `scopestat -> '{' statement+ '}'`

Define um escopo anônimo. Pode ser usado para delimitação do escopo de 
variáveis sem a necessidade de criar um método ou um  
`if (true) { /* ...*/ }`.

### Declaração de variável
Sintaxe: 
```
varDecl     -> type varDeclUnit (',' varDeclUnit)* ('=' expr (',' expr)* )?;
type        -> IDENT;
varDeclUnit -> IDENT ('[]')*
```

Define uma ou mais [Variáveis](#variáveis), todas com o 
[tipo estático](#tipo-estático) `type`. As variáveis poderão ser usadas a 
partir do próximo [statement](#statements) até o final do escopo onde foram 
declaradas. Veja 
[Tempo de vida de Variáveis e Argumentos](#tempo-de-vida-de-variáveis-e-argumentos)

Se a inicialização (após o `'='`) for omitida, todas as variáveis iniciarão 
referenciando o objeto [null](#null). Se a inicialização for fornecida, devem 
ser fornecidas tantas expressões quanto variáveis que foram declaradas. Todas 
as expressões na lista de inicialização devem possuir como 
[tipo estático](#tipo-estático) algum tipo [convertível](#convertible) à 
`type`:

```
varDecl.assert_initializer_type = forall(x,
    convertible(expr(x).type, 
                lookup(type(0).IDENT(0))
    )
)
```

Caso além de `convertible(expr(x).type, lookup(type.IDENT(0))`, para algum 
`x`, a expressão semântica `is_a(expr(x).type, lookup(type.IDENT(0)))` seja 
verdadeira, a referência resultante de `expr(x)` é copiada para a variável 
identificada por `varDeclUnit(x).IDENT(0)`.

Se a expressão `is_a` mencionada anteriormente não for verdadeira, então 
o objeto resultante de `expr(x)` será usado na criação de um objeto do 
tipo `lookup(type.IDENT(0))` de acordo com o caminho identificado por 
[convertible](#convertible).

### super
Sintaxe: `'super(' (expr (',' expr)*)? ')'`

Define qual construtor da classe pai (veja [herança](#herança)) deve 
ser usado para construir a instância sendo construída pelo construtor atual.
Só pode ser usado dentro de construtores.

Se em um construtor, nenhum `super` for usado, o objeto pai é construído 
usando o construtor padrão (mesmo que ele tenha sido definido pelo usuário) 
antes que o primeiro statement do construtor do filho seja executado.

Caso um `super` seja usado no construtor de um filho, a classe pai não 
será construída até a execução de ao menos um dos statements. Construir o 
objeto pai duas vezes, nenhuma vez, ou tentar utilizar o objeto pai antes 
de sua construção são erros em tempo de execução, e o compilador não 
precisa detectá-los.

Caso o compilador detecte erros relativos ao mal uso de `super`, tais erros 
devem ser apresentados como warnings.

### if
Sintaxe: 
```
ifstat -> 'if' '(' expr ')' '{' statement+ '}' ('else' '{' statement+ '}') ?
```

Se `expr` resultar em `true`, apenas os statements no primeiro grupo de 
chaves serão executados, caso contrário, apenas os statements associados ao 
`else` será executados. `expr` deve ser convertível à `Bool`.

```
ifstat.assert_expr_type = convertible(expr(0).type, lookup('Bool'))
```

As chaves definem escopos individuais para o `if` e para o `else`. Variáveis 
alocadas nesses escopos só serão alocadas caso os statements do bloco sejam 
escolhidos para execução após avaliação da expressão. Sendo um statement, 
`if`s podem ser aninhados sem restrição além das impostas pelos recursos do 
compilador, como memória.

### for
Sintaxe: 
```
forstat -> 'for' varDecl? ';' expr? ';' expr? '{' statement+ '}'
```

Executa os statements dentro das chaves repetidamente enquanto `expr(0)` 
produzir como resultado `true`. `expr(0)` deve produzir um resultado 
convertível para `Bool`:

```
forstat.assert_expr_type = ifexists(expr(0), 
    convertible(expr(0).type, lookup('Bool')),
    true
)
```

Antes da primeira iteração do for, o statement de 
[declaração de variáveis](#declaração-de-variável) `varDecl(0)` é executado 
dentro do escopo do `for`. O escopo do `for` é distinto do escopo 
delimitado pelas chaves, mas o encapsula.

Após a execução de `varDecl(0)`, `expr(0)` é avaliada para definir se a 
primeira iteração do loop deve ser realizada. Caso `expr(0)` produza um 
resultado igual à `true`, ou tenha sido omitida, uma iteração será 
executada. Uma iteração do loop é consiste em:

- Criar o escopo delimitado pelas chaves, dentro do escopo do `for`.
- Executar em sequência todos os statements dentro das chaves.
  - Um [break](#break) ou [continue](#continue) filho sintático direto 
    do `for` causa o término imediato da iteração e destruição do escopo;
- Destruir o escopo criado para essa iteração.
- Avaliar a expressão `expr(1)`, caso tenha sido fornecida e ignorar seu 
  resultado.
  - A expressão `expr(1)` executa dentro do escopo do `for`, e não no escopo 
    delimitado pelas chaves.

Após a execução de cada iteração, `expr(0)` é avaliada novamente, se 
presente, e caso `expr(0)` produza um valor igual à `true`, ou tenha sido 
omitida, uma nova iteração é iniciada.

Quando `expr(0)` produz um resultado igual a `false`, ão haverá execução da 
próxima iteração, e o for terminará. O término do `for` implica a destruição 
do escopo criado pelo próprio `for`.

Durante a execução de uma iteração, um statement de [break](#break) 
executado  diretamente na iteração do `for` ([break](#break)s executados 
dentro de statements constituintes do corpo do `for` não se aplicam ao `for`) 
causará o término imediato do `for`, causando os mesmos efeitos que os 
descritos anteriormente. Ao realizar um `break`, os statements posteriores ao 
`break` na ordem de execução do programa não serão executados.

De maneira similar ao [break](#break), um statement de [continue](#continue), 
sintaticamente filho direto do for, causará a interrupção imediata da iteração 
e destruição do escopo da iteração. Após um [continue](#continue), 
`expr(1)`, se presente, será executado; A condição definida por `expr(0)` 
será novamente avaliada, e caso o resultado  seja `true`, ou expr(0) tenha 
sido omitida, o for continuará em execução, iniciando uma nova iteração.

### while
Sintaxe:
```
whilestat -> 'while' '(' expr ')' '{' statement+ '}'
```

Semanticamente equivalente à um [for](#for) com `varDecl(0)` e  `expr(1)` 
omitidos.

```
whilestat.as_for = lyra('for ;' + expr(0) + '; {' + statement + '}')
```

### forever
Sintaxe:
```
foreverstat -> 'forever' '{' statement+ '}'
```

Semanticamente equivalente à um [for](#for) com `varDecl(0)`, `expr(0)` e 
`expr(1)` omitidos:

```
foreverstat.as_for = lyra('for ;; {' + statement + '}')
```

### switch
Sintaxe: 
```
switchstat -> 'switch' IDENT '{' casedecl+ '}'
casedecl   -> 'case' expr ':' statement+
           |  'case' 'default' ':' statement+
```

Dada uma [variável](#variáveis) ou [field](#field) acessível no escopo onde 
o `switch` está inserido, executa um bloco de código de acordo com o objeto 
referenciado pela [variável](#variáveis) ou [field](#field).

Cada `case` contém uma expressão cujo [tipo estático](#tipo-estático) deve 
ser comparável comparável com o tipo da referẽncia nomeada usada no switch:

```
switchstat.case_type = lookup(IDENT(0)).type
casedecl.case_type = switchstat.case_type

//casedecl[0] -> 'case' expr ':' statement+
casedecl[0].assert_type =
    resolve_overload(casedecl.case_type, '__equals', expr.type) != null
```

Cada `case expr` é avaliado de acordo com a ordem em que foram declarados. 
Quando é encontrado um case onde sua 
`switchstat.IDENT(0) == casedecl.expr(0)` resulta em  `true`, todos os 
statements associados à esse `case` são executados.

Caso nenhum dos `case`s com expressões tenha expressões que sejam iguais ao 
valor da [referência nomeada](#referência-nomeada) usada no switch, os 
statements relacionados com o `case default`, se presente, serão executados.

Cada `case` define um escopo próprio, que engloba todos os statements do 
`case`.

### break
Sintaxe: `statement -> 'break' ';'`

Pode ser usado apenas dentro de um [for](#for), [while](#while) ou 
[forever](#forever). Interrompe a iteração atual, causando destruição 
do escopo da iteração executa a expressão pós iteração (apenas 
disponível no [for](#for)) e termina a execução da estrutura de loop, 
destruindo o escopo da própria estrutura.

Só se aplica à estrutura de loop à qual esse statement é 
sintaticamente um filho direto.

### continue
Sintaxe: `statement -> 'continue' ';'`

Pode ser usado apenas dentro de um [for](#for), [while](#while) ou 
[forever](#forever). Interrompe a iteração atual, causando destruição 
do escopo da iteração e retorno do controle para a lógica da estrutura 
de controle que realiza operações após cada iteração e decide se uma 
nova iteração deve ser realizada.

Só se aplica à estrutura de loop à qual esse Statement é 
sintaticamente um filho direto.

### return
Sintaxe: `statement -> 'return' expr? ';'`

Interrompe a execução do método onde está inserido e ocasiona o seu retorno.
Se o método retorna void, `expr(0)` deve ser omitida, se o método retornar 
algo, então o [tipo estático](#tipo-estático) de `expr(0)` deve ser 
convertível ao tipo estático do retorno do método:

```
//method_type é um atributo herdado de methodDecl
returnstat.assert_type = is_a(returnstat.method_type, void)
    ? ifexists(expr(0), false, true)
    : convertible(expr(0).type, returnstat.method_type),
);
```

`return` pode aparecer em qualquer sub escopo do método, não importando a 
profundidade do aninhamento. Antes do retorno efetivo do método, todos os 
escopos que envolvem o escopo onde o return foi emitido são destruídos na 
ordem do mais aninhado para o menos aninhado até que por fim o escopo do 
próprio método será destruído e a referência possivelmente fornecida 
através de `expr(0)` será entregue à expressão que realizou a chamada 
do método.

## Interfaces
Sintaxe:
```
'interface' IDENT '{' method_decl_abstract+ '}' ';'

method_decl_abstract : ('public'|'protected'|'private')? 'def' 'infix'? IDENT ('(' params ')')? (':' IDENT)? ';'
```

Interfaces apresentam um "esqueleto" de uma classe, contendo apenas declarações de métodos.

Não é possível implementar métodos em interfaces.

## Classes
Sintaxe: 
```
('final'|'abstract')? 'class' IDENT ('extends' IDENT)? ('implements' IDENT)? '{' class_body '}' ';'
```

Uma classe define um tipo, cujo valor é IDENT(0), e cria um escopo para ela. Métodos e fields declarados dentro das chaves pertencem ao escopo da classe.

Não existem modificadores de acesso para classes, pois não são utilizados pacotes. Também não se permitem classes aninhadas.

Existem apenas dois modificadores de classe: `final` e `abstract`, que são mutalmente exclusivos:
- `final` impede que a classe seja extendida;
- `abstract` impede que a classe seja instanciada. Se uma classe contém pelo menos um método com o modificador `abstract`, ela também deve ser `abstract`

Uma classe pode extender outra classe, e apenas uma. Isso significa que todos os métodos e fields da classe IDENT(1) que tenham modificadores `public` ou `protected` serão visíveis pela classe IDENT(0).

Classes podem implementar interfaces, isto é, implementar os métodos declarados por ela. Se a classe for declarada como `abstract` ela não precisa implementar todos os métodos da interface, pois ela pode delegar a implementação de métodos para sua(s) subclasse(s).

### Métodos
Sintaxe:
```
('public'|'protected'|'private')? 'def' 'infix'? IDENT ('(' params ')')? (':' IDENT)? '{ method_body? '}' ';'
```

Métodos definem o comportamento de objetos, ou seja, manipulam dados e, eventualmente, geram resultados. Cada método tem seu próprio escopo, que permite apenas a declaração de variáveis locais.

É possível perceber a declaração de um método pela presença da palavra-chave `def`. Ao se declarar um método, é necessário informar sua assinatura:
- O identificador do método, IDENT(0);
- A classe em que o método foi declarado;
- A lista de parâmetros, sendo que a ordem e o tipo dos parâmentros são importantes.

O tipo de retorno, como em outras linguagens, não influencia na assinatura do método. Quando omitido, o tipo é implicitamente definido como `Void`

O modificador `infix` é um açúcar sintático que permite que métodos possam ser chamados de forma infixada, semelhante aos operadores e C++. Diz-se que é um açúcar sintático pois, durante a compilação, todos os métodos infixados são reescritos como métodos tradicionais. Segue um exemplo de declaração e utilização de um método infixado:
```
def infix __chama(b : B) { (...) };

"a chama b" equivale, sintaticamente a "a.__chama(b)"
```

Os modificadores de visibilidade são discutidos na seção Visibilidade.

### Fields
Sintaxe:
```
('public'|'protected'|'private')? IDENT IDENT ('=' exprlist )? (',' IDENT ('=' exprlist )?)* ';'
```

Fields são atributos pertencentes a uma classe, sendo, obrigatoriamente, declarados no escopo de uma classe.

Conforme a sintaxe apresentada acima, IDENT(0) é o tipo do atributo, enquanto IDENT(k), k = 1,2,...,n são os identificadores dos atributos criados, e cada identificador pode ou não ser inicializado durante a declaração.

Os modificadores de visibilidade são discutidos na seção seguinte.

### Visibilidade
Apenas métodos e fields (atributos) permitem modificadores de visibilidade.
Membros `public` são visíveis por qualquer classe, sem restrições de acesso;
Membros `protected` somente são visíveis por subclasses;
Membros `private` são visíveis apenas por métodos da classe que os declarou

## Herança
> TODO

## Enums
Sintaxe:
```
ENUM IDENT '{' (default_enum | named_enum) '} ;
```
Enumerações definem tipos com valores pré-determinados e enumeráveis.

Os dois tipos possíveis de enumeração são:
- Padrão, cujo valor de cada item é atribuído pelo compilador;
- Nomeado, cujo valor é um String ou Number, definido pelo programador. Note que todos os itens de uma enumeração nomeada devem ter o mesmo tipo.

## Símbolos pré-definidos
O escopo inicial de uma programa lyra não é vazio. Diversos símbolos são  pré-definidos pelo compilador e estão disponíveis para uso pelo programador. Algumas partes da linguagem como expressões com operadores são implementadas na forma de métodos pré-definidos.

### Object
Classe raiz de toda hierarquia de objetos. Implicitamente, toda classe herda 
de `Object`.

```scala
abstract class Object {
    public Number __id;
    
    def toString : String { /*...*/ }

    def infix __equals(rhs: Object): Bool { 
        return __id == rhs.__id;
    }
    def infix __notequals(rhs: Object): Bool { 
        return !__equals(rhs);
    }
    def infix __is(rhs: Class): Bool { /*...*/ }
}
```

### null
Instância de object cujo membro `__id` é zero. Essa instância não repeita as 
regras de tipagem podendo simultaneamente assumir o papel de qualquer 
tipo da linguagem.

### void
Tipo que deriva de Object e é usado para representar ausência de qualquer 
valor. 

- Proíbido derivar dessa classe
- Proíbido instânciar
  - Apenas o compilador implicitamente produz instâncias no retorno de 
    métodos void)

```scala
final abstract class void {
}
```

### Number
Um `Number` representa um elemento do conjunto matemático dos números reais. 
Internamente, um Number é representado como um número **IEEE 754 duplo** 
(64 bits, sendo 52 bits de mantissa).

Há uma subclasse `Int` que representa os valores como complemento de 2 em 
64 bits, use essa subclasse se desejar evitar problemas de precisão ao 
trabalhar com Number.

> Para os métodos listados abaixo com implementação, considere o código 
> apenas como uma dica: A verdadeira implementação de Number é injetada 
> pelo compilador.

Sinopse:
```scala
class Number {
    def infix __inc : Number { return __added(1); }
    def infix __dec : Number { return __subtracted(1); }
    def infix __not : Number { return __equals(0); }
    def infix __positive : Number {return new Number(this); }
    def infix __negative : Number {return __multiplied(-1); }
    def infix __multiplied(rhs : Number) : Number { /*...*/ }
    def infix __divided(rhs : Number)    : Number { /*...*/ }
    def infix __remainder(rhs : Int)     : Number { /*...*/ }
    def infix __added(rhs : Number)      : Number { /*...*/ }
    def infix __subtracted(rhs : Number) : Number { /*...*/ }
    def infix __less(rhs : Number)           : Bool { /*...*/ }
    def infix __lessorequal(rhs : Number)    : Bool { /*...*/ }
    def infix __equals(rhs : Number)         : Bool { /*...*/ }
    def infix __notequals(rhs : Number)      : Bool { /*...*/ }
    def infix __greaterorequal(rhs : Number) : Bool { /*...*/ }
    def infix __greater(rhs : Number)        : Bool { /*...*/ }
}
```

#### Int
Um `Int` é um subtipo de Number que garantidamente é inteiro. Operações 
aritméticas envolvendo apenas `Int`s produzem um `Int` como resultado, 
mas ao envolve um `Int` com um objeto cujo [tipo estático](#tipo-estático)
seja Number, o resultado da expressão não será uma instância de `Int`, 
mas de `Number`. 

Internamente um `Int` representa seus valores utilizando complemento de dois 
em 64 bits.

> Cuidado: ao envolver uma instância de `Int` com um objeto de tipo estático 
> `Number`, a representação interna do `Int` será convertida para IEEE 754 
> 64 bits durante a operação.

Assim como `Number`, `Int` é imutável.

> Para os métodos listados abaixo com implementação, considere o código 
> apenas como uma dica: A verdadeira implementação de Int é injetada 
> pelo compilador.

Sinopse:
```scala
class Int extends Number {
    def infix __inc : Int { return __added(1); }
    def infix __dec : Int { return __subtracted(1); }
    def infix __not : Int { return __equals(0); }
    def infix __positive : Int {return new Number(this); }
    def infix __negative : Int {return __multiplied(-1); }
    def infix __multiplied(rhs : Number) : Int { /*...*/ }
    def infix __divided(rhs : Number)    : Int { /*...*/ }
    def infix __remainder(rhs : Int)     : Int { /*...*/ }
    def infix __added(rhs : Number)      : Int { /*...*/ }
    def infix __subtracted(rhs : Number) : Int { /*...*/ }
}
```

### Bool
Um Bool pode assumir dois estados: `true` ou `false`. ambos expostos em lyra 
como instâncias da classe `Bool`. Assim como `Number`, instâncias de `Bool`
são imutáveis.

> Para os métodos listados abaixo com implementação, considere o código 
> apenas como uma dica: A verdadeira implementação de Int é injetada 
> pelo compilador.

```scala
class Bool {
    def infix __not : Bool { return equals(false); }
    def infix __equals    : Bool { /*...*/ }
    def infix __notequals : Bool { /*...*/ }
    
    def infix __and : Bool { 
        if (this == true) {
            if (rhs == true) {
                return true;
            }
        }
        return false;
    }
    
    def infix __or  : Bool {
        if (this == true) {
            return true;
        }
        if (rhs == true) {
            return true;
        }
        return false;
    }
}
```

#### true
Instância de Bool com o valor `true`

#### false
Instância de Bool om o valor `false`

### String
Representa uma sequencia de caracteres Unicode. Strings podem ser comparadas 
lexicográficamente e por igualdade de seus conteúdos. Caracteres compondo a 
string podem ser acessados e modificados usando a notação de array.

> Lyra não oferece mecanismos especiais para manipulação de caracteres, que 
> são simplesmente `String`s de tamanho 1.

```scala
class String {
    def length : Int { /*...*/ }
    
    def infix __at(idx : Int) : String { /*...*/ }
    def infix __set(idx : Int, String char) { /*...*/ }
    def at(idx : Int) : String      { return __at(idx); }
    def set(idx : Int, String char) { __set(idx, char); }
    
    def infix __less(rhs : String)           : Bool { /*...*/ }
    def infix __lessorequal(rhs : String)    : Bool { /*...*/ }
    def infix __equals(rhs : String)         : Bool { /*...*/ }
    def infix __notequals(rhs : String)      : Bool { /*...*/ }
    def infix __greaterorequal(rhs : String) : Bool { /*...*/ }
    def infix __greater(rhs : String)        : Bool { /*...*/ }
    
    /* Attempts to construct an Int instance from the textual representation 
     * of an integer.
     *
     * If text contains something that is not a number, or is not a integer 
     * (a real number, for instance) the parse fails. Failure to interpret 
     * text as an integer is signaled by returning null. 
     */
    def parseInt(text : String) : Int { /*...*/ }
    
    /* Attempts to construct an Number instance from its textual 
     * representation.
     *
     * If text contains something that is not a number, the parse fails. 
     * Failure to interpret  text as an integer is signaled by returning null.
     */
    def parseNumber(text : String) : Number { /*...*/ }
    
    /* Attempts to construct an Bool instance from its textual 
     * representation.
     *
     * Strings "1", "true", "True", "TRUE", "on", "0", "false", "False", 
     * "FALSE", "off" are parsed into their obvious Bool instance. Everything 
     * else, including empty strings is considered invalid and the parse 
     * fails by returning a null instance.
     */
    def parseBool(text : String) : Bool { /*...*/ }
}
```

### Entrada/Saída

#### Output
Classe usada para escrever `Strings` em algum lugar, usualmente um arquivo.

> Use a instância `out` fornecida pelo compilador para escrever na saída 
> padrão (`fd` 1).

```scala
class Output {
    def open(filename : String) : Bool { /*...*/ }
    def hasError : Bool { /*...*/ }
    def write(str : String) { /* ... */ }
    def write(obj : Object) { write(obj.toString); }
}
```

##### out
Instãncia de `Output` conectada à saída padrão (`fd` 1).

#### Input
Classe usada para ler dados de um stream ou arquivo.

```scala
class Input {
    def open(filename : String) : Bool { /*...*/ }
    def hasError : Bool { /*...*/ }
    
    def peek : String { /*...*/ }
    def read(count : Number) : String { /*...*/ }
    def readLine() : String { /*...*/ }
}
```

##### in
Instância de `Input` conectada à entrada padrão (`fd` 0).