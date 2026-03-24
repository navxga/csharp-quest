# ⚔️ C# Quest — Aprenda programando

> Um repositório de desafios progressivos para aprender lógica de programação e C# do zero.  
> Complete os exercícios em ordem, ganhe XP e suba de nível!

---

## 🗺️ Como funciona

- Cada exercício tem um arquivo `.cs` com comentários `TODO` indicando o que você deve implementar
- Complete os TODOs, rode o programa e teste com diferentes entradas
- Marque o exercício como concluído na tabela abaixo trocando `[ ]` por `[x]`
- Não pule exercícios — cada um prepara você para o próximo

> 🤝 **Regra de honra:** tente resolver sozinho antes de pesquisar. Pesquisar é permitido e faz parte. Copiar a solução pronta, não.

---

## 📊 Seu progresso

| # | Exercício | Nível | XP | Concluído |
|---|-----------|-------|----|-----------|
| 01 | Calculadora | 🟢 Nível 1 — Lógica | 100 XP | [ ] |
| 02 | Conversor de Temperatura | 🟢 Nível 1 — Lógica | 100 XP | [ ] |
| 03 | Par, Ímpar ou Primo | 🟢 Nível 1 — Lógica | 100 XP | [ ] |
| 04 | Tabuada | 🟢 Nível 1 — Lógica | 100 XP | [ ] |
| 05 | Adivinhe o Número | 🟢 Nível 1 — Lógica | 100 XP | [ ] |
| 06 | Média de Notas | 🟡 Nível 2 — Listas | 200 XP | [ ] |
| 07 | Contador de Palavras | 🟡 Nível 2 — Listas | 200 XP | [ ] |
| 08 | Palíndromo | 🟡 Nível 2 — Listas | 200 XP | [ ] |
| 09 | Agenda de Contatos | 🟡 Nível 2 — Listas | 200 XP | [ ] |
| 10 | Banco Simples | 🟠 Nível 3 — POO | 400 XP | [ ] |
| 11 | Estacionamento | 🟠 Nível 3 — POO | 400 XP | [ ] |
| 12 | Jogo de Batalha RPG | 🟠 Nível 3 — POO | 400 XP | [ ] |

**XP Total:** 0 / 2.700 XP

---

## 🏆 Conquistas

| Conquista | Condição | Desbloqueado |
|-----------|----------|--------------|
| 🌱 Primeira Linha | Completar o ex01 | [ ] |
| 🔥 Em Chamas | Completar 3 exercícios seguidos | [ ] |
| ⚡ Mestre da Lógica | Zerar o Nível 1 | [ ] |
| 🧠 Pensador | Zerar o Nível 2 | [ ] |
| 👑 Programador | Zerar o Nível 3 | [ ] |
| 💎 Lendário | Zerar tudo com 2.700 XP | [ ] |

---

## 🟢 Nível 1 — Lógica Pura

> **Foco:** `if`, `else`, `for`, `while`, `Console.ReadLine()`, tipos primitivos  
> **XP do nível:** 500 XP

Aqui você vai aprender a pensar como um programador. Nenhum exercício deste nível exige mais do que variáveis simples, condições e laços de repetição.

---

### EX01 — Calculadora
📁 `nivel-1-logica/ex01-calculadora/Calculadora.cs`

Crie uma calculadora interativa no console que:

- Peça dois números ao usuário
- Exiba um menu com as 4 operações (adição, subtração, multiplicação, divisão)
- Calcule e mostre o resultado da operação escolhida
- Trate o caso de divisão por zero exibindo uma mensagem de erro
- Pergunte se o usuário quer fazer outro cálculo e repita se sim

**Conceitos treinados:** `Console.ReadLine()`, `Convert.ToDouble()`, `switch`, `while`

**Dica:** use `double` para os números, não `int` — assim divisões como `5 / 2` darão `2,5` e não `2`.

---

### EX02 — Conversor de Temperatura
📁 `nivel-1-logica/ex02-conversor-temperatura/`

Crie o arquivo `.cs` e implemente um conversor que:

- Pergunte qual conversão o usuário quer fazer (menu)
- Suporte: Celsius → Fahrenheit, Fahrenheit → Celsius, Celsius → Kelvin
- Exiba o resultado formatado com 2 casas decimais

**Fórmulas:**
```
°F = (°C × 9/5) + 32  
°C = (°F - 32) × 5/9  
K  =  °C + 273.15
```

---

### EX03 — Par, Ímpar ou Primo
📁 `nivel-1-logica/ex03-par-impar-primo/`

Crie o arquivo `.cs` e implemente um programa que:

- Peça um número inteiro ao usuário
- Informe se ele é **par** ou **ímpar**
- Informe se ele é **primo** ou não
- Repita até o usuário digitar `0` para sair

**Dica:** um número é primo se só é divisível por 1 e por ele mesmo. Teste os divisores de 2 até `√n`.

---

### EX04 — Tabuada
📁 `nivel-1-logica/ex04-tabuada/`

Crie o arquivo `.cs` e implemente um programa que:

- Peça um número ao usuário
- Exiba a tabuada completa desse número (de 1 a 10)
- Pergunte se quer ver outra tabuada

**Exemplo de saída:**
```
5 x 1 = 5
5 x 2 = 10
...
5 x 10 = 50
```

---

### EX05 — Adivinhe o Número
📁 `nivel-1-logica/ex05-adivinhe-o-numero/`

Crie o arquivo `.cs` e implemente um jogo que:

- Gere um número aleatório entre 1 e 100
- Dê ao jogador **7 tentativas**
- A cada tentativa errada, diga se o número secreto é **maior** ou **menor**
- Ao acertar, mostre em quantas tentativas ele conseguiu
- Se esgotar as tentativas, revele o número

**Dica:** use `Random rnd = new Random()` e `rnd.Next(1, 101)` para gerar o número.

---

## 🟡 Nível 2 — Arrays, Listas e Strings

> **Foco:** `List<T>`, `string[]`, métodos de string, `foreach`  
> **XP do nível:** 800 XP  
> **Desbloqueado após:** zerar o Nível 1

---

### EX06 — Média de Notas
📁 `nivel-2-listas/ex06-media-notas/`

### EX07 — Contador de Palavras
📁 `nivel-2-listas/ex07-contador-palavras/`

### EX08 — Palíndromo
📁 `nivel-2-listas/ex08-palindromo/`

### EX09 — Agenda de Contatos
📁 `nivel-2-listas/ex09-agenda-contatos/`

> ⚠️ Os enunciados detalhados do Nível 2 serão liberados quando você zerar o Nível 1.  
> Você desbloqueou essa prévia para saber o que vem por aí. 👀

---

## 🟠 Nível 3 — Orientação a Objetos

> **Foco:** `class`, `interface`, herança, encapsulamento  
> **XP do nível:** 1.200 XP  
> **Desbloqueado após:** zerar o Nível 2

---

### EX10 — Banco Simples
📁 `nivel-3-poo/ex10-banco-simples/`

### EX11 — Estacionamento
📁 `nivel-3-poo/ex11-estacionamento/`

### EX12 — Jogo de Batalha RPG
📁 `nivel-3-poo/ex12-batalha-rpg/`

> ⚠️ Os enunciados detalhados do Nível 3 serão liberados quando você zerar o Nível 2.  
> Mas já vai se preparando — aqui as coisas ficam sérias. ⚔️

---

## 🛠️ Como rodar os exercícios

Você precisa ter o [.NET SDK](https://dotnet.microsoft.com/download) instalado.

```bash
# Entre na pasta do exercício
cd nivel-1-logica/ex01-calculadora

# Rode o programa
dotnet script Calculadora.cs
```

> Alternativa: abra o arquivo no [Visual Studio](https://visualstudio.microsoft.com/) ou [VS Code](https://code.visualstudio.com/) com a extensão C#.

---

## 📁 Estrutura do repositório

```
csharp-quest/
├── README.md
├── nivel-1-logica/
│   ├── ex01-calculadora/
│   │   └── Calculadora.cs       ✅ template pronto
│   ├── ex02-conversor-temperatura/
│   ├── ex03-par-impar-primo/
│   ├── ex04-tabuada/
│   └── ex05-adivinhe-o-numero/
├── nivel-2-listas/
│   ├── ex06-media-notas/
│   ├── ex07-contador-palavras/
│   ├── ex08-palindromo/
│   └── ex09-agenda-contatos/
└── nivel-3-poo/
    ├── ex10-banco-simples/
    ├── ex11-estacionamento/
    └── ex12-batalha-rpg/
```

---

*Bons estudos. Um commit de cada vez.* 🚀
