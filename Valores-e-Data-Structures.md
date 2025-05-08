Valores e Data Structures são partes importantes de uma linguagem. Em geral, uma linguagem é ficar modificando um valor ou usando de valores para modificar outro valor e esperar um valor no final. Em um exemplo de código aonde pegamos itens e efetuamos uma compra, pegamos os itens comprados como valores e retornamos um preço como um número, por exemplo.

# Números
> O tipo mais básico, pode ser descoberto usando: 
> ```
> type(váriavel) == "número"
> ```
> A [wikipédia](https://pt.wikipedia.org/wiki/Inteiro_(ciência_da_computação)) descreve um Inteiro/Número como:<br>
> "Em [ciência da computação](https://pt.wikipedia.org/wiki/Ci%C3%AAncia_da_computa%C3%A7%C3%A3o), um inteiro é um [dado](https://pt.wikipedia.org/wiki/Dados) do tipo integral, um [tipo de dado](https://pt.wikipedia.org/wiki/Tipo_de_dado) que representa algum [subconjunto](https://pt.wikipedia.org/wiki/Subconjunto) [finito](https://pt.wikipedia.org/wiki/Conjunto_finito) dos [inteiros](https://pt.wikipedia.org/wiki/Inteiro) matemáticos. [...]".

Números em Nebula são o tipo básico, eles podem conter valores `negativos` (`-1`) ou `positivos` (`1`), um Inteiro faz parte do grupo que classifica todos os Números que não contém vírgula, (números inteiros). O número `float` ou `quebrado` também é considerado um número, mas não é inteiro.

## Inteiro

Inteiros tem a mesma capacidade de floats. Porém, podem servir para multiplicar strings e pegar valores em listas, por exemplo. Tem números que só podem ser inteiros, então, ao longo da wiki, se ver: `número<inteiro>` significa que esse número deve ser inteiro.

## Float
Floats tem menos funcionalidades que inteiros, porém, são extremamente úteis em expressões matemáticas, tem números que só podem ser quebrados, então, ao longo da wiki, se ver: `número<float>` significa que esse número deve ser quebrado/float.

## Operações
> As operações seguem a expressão básica matemática e expressões numéricas. Mantendo as ordens das operações `[^, *, /, - ou +]`.
> ```
> 1 ^ (2 * (5 + 7) - 4) / 12
> ```

### Adição
Um número só pode ser adicionado a outro número, funciona como a adição básica da matemática em Python.

### Subtração
Um número so pode ser subtraido de outro número, funciona como a subtração básica da matemática em Python.

### Divisão
Um número so pode ser dividido de outro número que não seja 0, a divisão retorna um número `quebrado`, mesmo que termine em `.0`.

### Multiplicação
Um número so pode ser multiplicado a outro número, funciona como a multiplicação básica da matemática em Python.

### Elevação/Potenciação
Um número so pode ser potenciado a outro número, funciona como a potenciação básica da matemática em Python.

### <, >, <=, >=
Expressões do tipo só podem ser feitas de outro número, retornam `1` (verdadeiro) ou `0` (falso).

### ==, igual, !=
* (`==`, `igual`) => Confere se um número é igual a outro. Retorna `0` automaticamente se um dos valores não for do mesmo tipo.
* (`!=`) => Confere se um número não é igual a outro. Retorna `1` automaticamente se um dos valores não for do mesmo tipo.

### e, ou, não
Um número é considerado verdadeiro se for `> 0` (logo, números negativos são falsos).
A palavra-chave `não` não inverte 0s e 1s. Mas sim, se o valor for verdadeiro, ele se torna falso.

No caso, um valor negativo não é considerado verdadeiro dada a seguinte função:
```py
def is_true(self):
	return int(True if self.value > 0 else False)
```

O não funciona seguindo esse padrão:
```py
def notted(self):
	return Number(int(0 if self.is_true() else 1)).set_context(self.context), None
```

---

# Strings

Strings são sequências de caracteres utilizadas para representar texto. Podem ser criadas usando aspas duplas (`"..."`) e suportam operações como concatenação e repetição. Em Nebula, strings são imutáveis, ou seja, toda operação retorna uma nova string.

## Criação
```nebula
declarar nome => "Nebula"   # String
declarar vazio => ""        # String vazia
```

## Operações Básicas

### Concatenação (`+`)
Junta duas strings:
```nebula
"Olá" + " Mundo!"  # Retorna "Olá Mundo!"
```

### Repetição (`*`)
Repete a string *n* vezes:
```nebula
"a" * 3  # Retorna "aaa"
```

### Comparações
- **Igualdade (`==` ou `igual`):**  
  ```nebula
  "abc" == "abc"   # Retorna 1 (verdadeiro)
  "abc" == "def"   # Retorna 0 (falso)
  ```
- **Diferença (`!=`):**  
  ```nebula
  "abc" != "def"   # Retorna 1 (verdadeiro)
  ```

## Métodos Built-Ins Únicos

### `picotar()`
Divide a string em palavras (separadas por espaços):
```nebula
declarar texto => "Nebula é incrível"
picotar(texto)  # Retorna ["Nebula", "é", "incrível"]
```

### `limpar()`
Remove espaços em branco do início e fim:
```nebula
limpar("       Olá      ")  # Retorna "Olá"
```

### `fatiar()`
Converte a string em uma lista de caracteres:
```nebula
fatiar("abc")  # Retorna ["a", "b", "c"]
```

## Verificação de Tipo
Use `type()` para confirmar se um valor é uma string:
```nebula
type("texto") == "string"  # Retorna 1 (verdadeiro)
```

## Comportamento em Condições
Uma string é considerada **verdadeira** se não estiver vazia `len(value) > 0`:
```nebula
se "texto" então falar("Verdadeiro") fim  # Imprime "Verdadeiro"
se "" então ... senão falar("Falso") fim  # Imprime "Falso"
```

---

# Listas

Listas são coleções ordenadas de valores. Podem conter elementos de tipos diferentes e são criadas com colchetes (`[item1, item2]`).

## Operações Básicas

### Acesso por Índice
```nebula
declarar lista => [10, "texto", 3.14]
lista[0]  # Retorna 10 (primeiro elemento)
```

### Adição (`+` ou `colocar()`)
- **Concatenação:**  
  ```nebula
  [1, 2] + [3]  # Retorna [1, 2, 3]
  ```
- **Adicionar item:**  
  ```nebula
  colocar(lista, 4)  # Adiciona 4 ao final
  ```

### Remoção (`estourar()`)
Remove um item pelo índice:
```nebula
estourar(lista, 0)  # Remove e retorna o primeiro elemento
```

## Métodos Built-ins para Listas

### `extender()`
Combina duas listas:
```nebula
extender([1,2], [3, 4])  # Retorna [1, 2, 3, 4]
```

### `len()`
Retorna o número de elementos:
```nebula
len([1, 2, 3])  # Retorna 3
```

---

# Dicionários

Estruturas que armazenam pares de chave-valor. Criados com chaves (`{chave: valor}`).

## Operações Básicas

### Acesso
```nebula
declarar pessoa => {nome: "Ana", idade: 30}
pessoa.nome  # Retorna "Ana"
```

### Atualização (`update()`)
Adiciona ou modifica pares:
```nebula
pessoa.update({idade: 31, cidade: "SP"})
```

## Métodos Úteis

### `chaves()`
Lista todas as chaves:
```nebula
pessoa.chaves()  # Retorna ["nome", "idade", "cidade"]
```

### `valores()`
Lista todos os valores:
```nebula
pessoa.valores()  # Retorna ["Ana", 31, "SP"]
```

---