# Python1Emy  
https://docs.python.org/3/library/functions.html
  Os seguintes trechos de códigos envolvem os princípios da linguagem  exemplificando de forma simples. 

# Exemplos de Código em Python e Suas Saídas

Abaixo estão os códigos organizados em blocos, com suas respectivas saídas logo abaixo.

---

## **1. Olá Mundo**
```python
print("Olá Mundo!")
```
**Saída:**
```
Olá Mundo!
```

---

## **2. A pequenina aranha (versão 1)**
```python
print("A pequenina aranha escalou a tromba d'água.")
print("Caiu a chuva e lavou a aranha.")
```
**Saída:**
```
A pequenina aranha escalou a tromba d'água.
Caiu a chuva e lavou a aranha.
```

---

## **3. A pequenina aranha (versão 2 — com linha vazia)**
```python
print("A pequenina aranha escalou a tromba d'água.")
print()
print("Caiu a chuva e lavou a aranha.")
```
**Saída:**
```
A pequenina aranha escalou a tromba d'água.

Caiu a chuva e lavou a aranha.
```

---

## **4. A aranha pequenininha (com \n)**
```python
print("A aranha pequenininha\nsubiu a tromba d'água.")
print()
print("abaixo veio a chuva\ne lavou a aranha.")
```
**Saída:**
```
A aranha pequenininha
subiu a tromba d'água.

abaixo veio a chuva
e lavou a aranha.
```

---

## **5. A aranha pequenininha (com múltiplos argumentos)**
```python
print("A aranha pequenininha", "subiu", "a tromba d'água.")
```
**Saída:**
```
A aranha pequenininha subiu a tromba d'água.
```

---

## **6. Meu nome é Python (versão 1)**
```python
print("Meu nome é", "Python.")
print("Monty Python.")
```
**Saída:**
```
Meu nome é Python.
Monty Python.
```

---

## **7. Meu nome é Python (com end=" ")**
```python
print("Meu nome é", "Python.", end=" ")
print("Monty Python.")
```
**Saída:**
```
Meu nome é Python. Monty Python.
```

---

## **8. Meu nome é (com end vazio)**
```python
print("Meu nome é ", end="")
print("Monty Python.")
```
**Saída:**
```
Meu nome é Monty Python.
```

---

## **9. Usando sep**
```python
print("Meu", "nome", "é", "Monty", "Python.", sep="-")
```
**Saída:**
```
Meu-nome-é-Monty-Python.
```

---

## **10. Usando sep e end juntos**
```python
print("Meu", "nome", "é", sep="_", end="*")
print("Monty", "Python.", sep="*", end="*\n")
```
**Saída:**
```
Meu_nome_é*Monty*Python.*
```

---

## **11. Programação Essenciais em Python**
```python
print("Programação","Essenciais","em")
print("Python")
```
**Saída:**
```
Programação Essenciais em
Python
```

---

## **12. Desenho com print()**
```python
print(" *")
print(" * *")
print(" * *")
print(" * *")
print("*** ***")
print(" * *")
print(" * *")
print(" *****")
```
**Saída:**
```
 *
 * *
 * *
 * *
*** ***
 * *
 * *
 *****
```

---

# **Extras — Resumo da Seção 2.1.14**
(Conteúdo mantido exatamente como fornecido pelo usuário)

1. A função print() é uma função interna. Ele imprime/envia uma mensagem especificada para a tela/janela do console.

2. As funções incorporadas [...] (texto completo segue aqui conforme enviado pelo usuário).

---

# **2.1.15 Teste da Seção**

### **Pergunta 1 — Resultado:**
```
Meu
nome
é
Bond. James Bond.
```

### **Pergunta 2 — Resultado:**
```
&peixe&salgadinhos
```

### **Pergunta 3 — Resposta:**
A linha que causa **SyntaxError** é:
```
print('"Greg's book."')
```


1. Mensagem simples
print("Sistema de controle de estoque iniciado.")


Saída:

Sistema de controle de estoque iniciado.

2. Aviso de reposição
print("O produto 'Café Torrado' está com baixo estoque.")
print("Favor verificar a necessidade de reposição.")


Saída:

O produto 'Café Torrado' está com baixo estoque.
Favor verificar a necessidade de reposição.

3. Aviso com linha vazia
print("Verificando estoque do cliente...")
print()
print("Itens com quantidade abaixo do mínimo foram encontrados.")


Saída:

Verificando estoque do cliente...

Itens com quantidade abaixo do mínimo foram encontrados.

4. Estoque com quebra de linha usando \n
print("Item: Arroz Tipo 1\nQuantidade atual: 12 unidades")
print()
print("Situação:\nEstoque dentro do limite mínimo.")


Saída:

Item: Arroz Tipo 1
Quantidade atual: 12 unidades

Situação:
Estoque dentro do limite mínimo.

5. Detalhes do item com múltiplos argumentos
print("Produto:", "Feijão Preto", "— Quantidade:", 8)


Saída:

Produto: Feijão Preto — Quantidade: 8

6. Identificação do cliente
print("Cliente:", "Mercadinho do João.")
print("Setor de Compras.")


Saída:

Cliente: Mercadinho do João.
Setor de Compras.

7. Cliente com end=" "
print("Cliente:", "Supermercado Central.", end=" ")
print("Situação: Estoque atualizado.")


Saída:

Cliente: Supermercado Central. Situação: Estoque atualizado.

8. Impressão contínua com end vazio
print("Estoque verificado para o item: ", end="")
print("Açúcar Refinado.")


Saída:

Estoque verificado para o item: Açúcar Refinado.

9. Usando sep para formatar relatório
print("Item", "Preço", "Quantidade", sep=" | ")


Saída:

Item | Preço | Quantidade

10. Usando sep e end juntos
print("Cliente", "Setor", "Status", sep="-", end="*")
print("Atualização", "Concluída", sep="*", end="*\n")


Saída:

Cliente-Setor-Status*Atualização*Concluída*

11. Mensagem de movimentação
print("Entrada", "de", "produto")
print("Finalizada com sucesso.")


Saída:

Entrada de produto
Finalizada com sucesso.

12. Desenho simples para indicar fluxo
print(" [Entrada]")
print("     ↓")
print(" [Estoque]")
print("     ↓")
print(" [Saída]")
print("     ↓")
print("[Cliente]")


Saída:

 [Entrada]
     ↓
 [Estoque]
     ↓
 [Saída]
     ↓
[Cliente]





 Exemplos Avançados em Python — Tema: Estoque e Clientes
1. Variáveis e soma de estoque
estoque_inicial = 35
entrada = 12
estoque_final = estoque_inicial + entrada

print("Estoque final:", estoque_final)


Saída:

Estoque final: 47

2. Subtração de estoque (saída para cliente)
estoque = 50
saida = 18
estoque_restante = estoque - sainda

print("Quantidade restante em estoque:", estoque_restante)


Saída:

Quantidade restante em estoque: 32

3. Verificação simples com if
quantidade = 6

if quantidade < 10:
    print("Atenção: estoque baixo!")
else:
    print("Estoque suficiente.")


Saída:

Atenção: estoque baixo!

4. Lista de produtos
produtos = ["Arroz", "Feijão", "Café", "Macarrão"]

print("Produtos cadastrados:")
print(produtos)


Saída:

Produtos cadastrados:
['Arroz', 'Feijão', 'Café', 'Macarrão']

5. Acessando itens da lista
produtos = ["Arroz", "Feijão", "Café"]
print("Primeiro produto:", produtos[0])
print("Último produto:", produtos[-1])


Saída:

Primeiro produto: Arroz
Último produto: Café

6. Dicionário para representar estoque
estoque = {
    "Arroz": 20,
    "Feijão": 12,
    "Café": 8
}

print("Quantidade de Café:", estoque["Café"])


Saída:

Quantidade de Café: 8

7. Alterando o valor no dicionário
estoque = {"Açúcar": 10}
estoque["Açúcar"] = estoque["Açúcar"] + 5

print("Novo estoque de Açúcar:", estoque["Açúcar"])


Saída:

Novo estoque de Açúcar: 15

8. Loop para exibir todos os produtos
estoque = {"Arroz": 20, "Café": 8, "Feijão": 15}

for item, quantidade in estoque.items():
    print(item, "→", quantidade, "unidades")


Saída:

Arroz → 20 unidades
Café → 8 unidades
Feijão → 15 unidades

9. Loop com aviso automático
estoque = {"Arroz": 4, "Café": 15, "Feijão": 7}

for item, qtd in estoque.items():
    if qtd < 10:
        print(item, ": Estoque BAIXO →", qtd)
    else:
        print(item, ": Estoque OK →", qtd)


Saída:

Arroz : Estoque BAIXO → 4
Café : Estoque OK → 15
Feijão : Estoque BAIXO → 7

10. Entrada de dados simulada (sem input real)
cliente = "Supermercado Sol Nascente"
produto = "Arroz"
quantidade = 12

print("Cliente:", cliente)
print("Produto solicitado:", produto)
print("Quantidade:", quantidade)


Saída:

Cliente: Supermercado Sol Nascente
Produto solicitado: Arroz
Quantidade: 12

11. Concatenando texto com variáveis
produto = "Café"
qtd = 6

print("O produto " + produto + " possui " + str(qtd) + " unidades em estoque.")


Saída:

O produto Café possui 6 unidades em estoque.

12. Montando um mini-relatório
cliente = "Loja do Zé"
itens = 3
total = 148.50

print("Relatório —", cliente)
print("Itens adquiridos:", itens)
print("Valor total:", total, "reais")


Saída:

Relatório — Loja do Zé
Itens adquiridos: 3
Valor total: 148.5 reais
