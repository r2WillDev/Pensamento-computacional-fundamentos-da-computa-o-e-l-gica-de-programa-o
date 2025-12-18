# 📘 Resumo de Estudos – Alura

## 📌 Sobre o Repositório
Este repositório tem como objetivo documentar e centralizar os conhecimentos adquiridos durante minha jornada de estudos na plataforma **Alura**. Aqui reúno resumos, anotações técnicas e conceitos fundamentais para facilitar a revisão e fixação do conteúdo.

O foco deste material é puramente educacional, servindo como uma base de conhecimento sobre **Pensamento Computacional, Lógica de Programação, Arquitetura de Computadores e Introdução à IA**.

---

## 📋 Índice

1. [🧠 Pensamento Computacional](#-pensamento-computacional)
2. [🧩 Lógica de Programação](#-lógica-de-programação)
3. [🧪 Algoritmos na Prática](#-algoritmos-na-prática)
4. [📐 Pseudocódigo e Estruturação](#-pseudocódigo-e-estruturação)
5. [🖥️ Arquitetura de Computadores](#%EF%B8%8F-arquitetura-de-computadores)
6. [🛠️ Ambiente de Desenvolvimento](#%EF%B8%8F-ambiente-de-desenvolvimento)
7. [🤖 Introdução à Inteligência Artificial](#-introdução-à-inteligência-artificial)
8. [📌 Observações Importantes](#-observações-importantes)
9. [🚀 Próximos Estudos](#-próximos-estudos)
10. [📎 Referências](#-referências)

---

## 📚 Conteúdos Estudados

### 🧠 Pensamento Computacional

O Pensamento Computacional é uma abordagem para resolução de problemas de maneira lógica e sequencial, estruturando a solução antes da implementação técnica. Ele se baseia em quatro pilares fundamentais:

1.  **Decomposição:**
    - Processo de dividir um problema complexo (demanda bruta) em partes menores e gerenciáveis.
    - *Exemplo:* Dividir a criação de um software em Front-end e Back-end, ou uma faxina por cômodos.

2.  **Reconhecimento de Padrões:**
    - Identificação de semelhanças ou repetições para evitar retrabalho ("não reinventar a roda").
    - *Exemplo:* Uso de bibliotecas, frameworks e templates prontos.

3.  **Abstração:**
    - Focamos apenas no essencial para resolver o problema, ignorando detalhes complexos ou irrelevantes.
    - *Exemplo:* O mapa do metrô foca na topologia (conexões) e ignora a geografia real das ruas.

4.  **Algoritmos:**
    - Criação de uma sequência finita de instruções claras e objetivas para alcançar um resultado.
    - *Regra:* As instruções não podem ser ambíguas; a máquina deve saber exatamente o que fazer.

---

### 🧩 Lógica de Programação

A base para instruir o computador envolve manipular dados e tomar decisões.

#### Variáveis e Tipos de Dados
Variáveis são espaços na memória para armazenar valores que podem mudar.
- **Texto (String):** Caracteres e palavras (ex: "Café").
- **Inteiro (Int):** Números sem casas decimais (ex: 2, 90).
- **Decimal (Float):** Números com precisão fracionária (ex: 90.5).
- **Booleano (Bool):** Valores binários lógicos (`Verdadeiro` ou `Falso`).

#### Operadores Fundamentais

| Tipo | Operadores | Descrição |
| :--- | :--- | :--- |
| **Aritméticos** | `+`, `-`, `*`, `/`, `%` | O `%` (módulo) retorna o resto da divisão, essencial para definir par/ímpar. |
| **Relacionais** | `==`, `!=`, `>`, `<`, `>=` | Comparam dois valores e retornam um Booleano. **Atenção:** `==` (comparação) é diferente de `=` (atribuição). |
| **Lógicos** | `AND` (E), `OR` (OU), `NOT` (NÃO) | Testam múltiplas condições simultaneamente. |

#### Regras de Negócio
São as instruções que definem como a aplicação deve funcionar no mundo real (ex: critérios para meia-entrada).

```c
// Exemplo de Lógica para Meia-Entrada
Se (idade < 18) OU (estudante == Verdadeiro) Entao
    preco = preco_total / 2
Senao
    preco = preco_total
FimSe
```
## 🧪 Algoritmos na Prática

### Definição
Um algoritmo é um "passo a passo" preciso. Pode ser descrito em linguagem natural (para humanos) ou código (para máquinas).

* **Exemplo (Café):** Aquecer água → Umedecer pó → Filtrar.
* **Exemplo (Média Escolar):** Coletar 4 notas → Somar → Dividir por 4 → Exibir resultado.

### Estudo de Caso: Missionários e Canibais
Problema lógico clássico utilizado para entender **Estados** e **Restrições**.

* **Desafio:** Atravessar o rio sem que o número de canibais supere o de missionários em nenhuma margem.
* **Conceito de Estado:** A técnica de "fotografar" a configuração atual (ex: `Esq: 3M 3C | Dir: 0M 0C`) após cada ação.
* **Lição:** Um algoritmo só é válido se respeitar todas as regras (restrições) impostas.

---

## 📐 Pseudocódigo e Estruturação

### O Problema da Ambiguidade
A linguagem natural é falha para computadores. Instruções como *"uma colher de pó"* são imprecisas. O computador exige dados quantificáveis e literais.

### Estrutura do Pseudocódigo
Mistura de linguagem humana com sintaxe de programação para estruturar o raciocínio.

* **Identação:** Recuo visual que define onde um bloco de código começa e termina.
* **Parâmetros:** Dados específicos necessários para uma ação (ex: `aquecer(90ºC)`).
* **Modularização (Funções):**
    * Quebra do problema em blocos reutilizáveis, similar à função matemática $f(x)$.
    * Recebe entrada → Processa → Retorna saída.

---

## 🖥️ Arquitetura de Computadores

Para executar algoritmos, o software interage com o hardware seguindo a **Arquitetura de Von Neumann**:



[Image of Von Neumann architecture diagram]


1.  **Entrada (Input):** Teclado, Mouse.
2.  **UCP (CPU):** O "cérebro" da máquina.
    * **UC (Unidade de Controle):** Gerencia o fluxo e busca instruções.
    * **ULA (Unidade Lógica e Aritmética):** Executa cálculos e comparações.
3.  **Memória:** Armazena instruções e variáveis temporariamente.
4.  **Saída (Output):** Monitor, Impressora.

> [!NOTE]
> Existe também o armazenamento permanente (HD/SSD). O **SSD** é eletrônico e mais rápido, enquanto o **HD** é mecânico.

---

## 🛠️ Ambiente de Desenvolvimento

O computador entende apenas **Código Binário** (0 e 1). Para programar, usamos ferramentas de tradução e edição.

### Níveis de Linguagem e Tradução
* **Alto Nível (Python, Java):** Próxima da linguagem humana.
* **Baixo Nível (Assembly):** Próxima do hardware.
* **Compiladores:** Traduzem tudo de uma vez para um executável (ex: C++). Mais performáticos.
* **Interpretadores:** Traduzem linha por linha em tempo real (ex: Python). Melhor para testes.

### Ferramentas
* **IDEs (VS Code, IntelliJ):** Ambientes com edição, validação e *debugging*.
* **Terminal/Shell:** Interface de linha de comando. Atua como uma "concha" entre o usuário e o núcleo do sistema (Bash, PowerShell).
* **Git/GitHub:** Controle de versão e colaboração.

---

## 🤖 Introdução à Inteligência Artificial

* **Conceito:** Campo focado em criar máquinas com comportamento inteligente.
* **Teste de Turing:** Método para avaliar se uma máquina exibe comportamento indistinguível de um humano.
* **LLMs (Large Language Models):** Modelos de processamento de linguagem natural (ex: ChatGPT).
* **Prompt Engineering:** Habilidade de formular comandos eficientes.

> [!WARNING]
> A IA deve atuar como copiloto. O aprendizado real vem do processo de tentar, errar e depurar (*debugging*) manualmente.

---

## 📌 Observações Importantes

* **Atribuição vs. Comparação:** Nunca confundir `=` (guarda valor) com `==` (testa igualdade).
* **Computação Pervasiva:** A tecnologia está imersa no cotidiano (casas, carros, IoT).
* **Tríade do Software:**
    * *Front-end:* Visual/Interação.
    * *Back-end:* Regras de Negócio/Lógica.
    * *Banco de Dados:* Persistência da informação.
* **Depuração (Debugging):** Encontrar e corrigir erros é parte essencial da rotina, não uma falha.

---

## 🚀 Próximos Estudos

* Aprofundamento na prática do Pensamento Computacional.
* Iniciar o aprendizado de uma linguagem de Back-end (Python ou Java).
* Praticar a conversão de pseudocódigo para código executável.
* Estudar estruturas de dados básicas.

---

## 📎 Referências
* **Plataforma:** Alura
* **Cursos Base:** Lógica de Programação, Pensamento Computacional, Arquitetura de Computadores.
