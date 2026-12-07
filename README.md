
# ☕ Desafio Controle de Fluxo — Java

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-success?style=for-the-badge)

## 📖 Sobre o projeto

Projeto desenvolvido durante a Trilha de Java Básico da 
[DIO](https://www.dio.me/), com o objetivo de consolidar conhecimentos
em lógica de programação, controle de fluxo, orientação a objetos
e tratamento de exceções na linguagem Java.

A aplicação recebe dois números inteiros pelo terminal, valida os
parâmetros informados e realiza uma contagem incremental com base
na diferença entre esses valores.

Caso o primeiro parâmetro seja maior que o segundo, o sistema lança
uma exceção personalizada, apresentando uma mensagem ao usuário.

## 🎯 Funcionalidades

- Leitura de números inteiros pelo terminal.
- Validação dos parâmetros recebidos.
- Cálculo da quantidade de iterações.
- Contagem incremental utilizando a estrutura `for`.
- Criação e tratamento de exceção personalizada.
- Centralização da mensagem de erro na classe de exceção.
- Fechamento do Scanner ao término do fluxo normal ou tratado.

## 🛠️ Tecnologias e ferramentas

- Java
- Visual Studio Code
- Git
- GitHub

## 🧠 Conceitos aplicados

- Variáveis e tipos de dados.
- Operadores aritméticos e relacionais.
- Estruturas condicionais (`if`).
- Estruturas de repetição (`for`).
- Métodos, parâmetros e argumentos.
- Classes, objetos e instanciação.
- Herança (`extends`).
- Construtores e palavra-chave `super`.
- Tratamento de exceções (`try/catch`).
- Lançamento e declaração de exceções (`throw` e `throws`).
- Testes funcionais manuais.
- Versionamento de código.

## 📂 Estrutura do projeto

```
DesafioControleFluxo/
├── src/
│   ├── Contador.java
│   └── ParametrosInvalidosException.java
└── README.md
```

### Responsabilidades das classes

| Classe | Responsabilidade |
| --- | --- |
| Contador | Receber os parâmetros, validar os valores, executar a contagem e tratar a exceção. |
| ParametrosInvalidosException | Representar a exceção de negócio e definir sua mensagem. |

## 🚀 Como executar

### Pré-requisitos

- Java Development Kit (JDK) instalado.
- Git, caso deseje clonar o repositório.

Abra o terminal na pasta raiz do projeto e execute:

### Compilar

```bash
javac -encoding UTF-8 -d out src/Contador.java src/ParametrosInvalidosException.java
```

### Executar

```bash
java -cp out src.Contador
```

Informe os dois parâmetros solicitados pelo programa.

## 💻 Exemplos de execução

### Cenário válido

```text
Digite o primeiro parâmetro
2
Digite o segundo parâmetro
5
Imprimindo o número 1
Imprimindo o número 2
Imprimindo o número 3
```

### Cenário inválido

```text
Digite o primeiro parâmetro
30
Digite o segundo parâmetro
12
O segundo parâmetro deve ser maior que o primeiro
```

## 🧪 Cenários de teste

| Primeiro parâmetro | Segundo parâmetro | Resultado esperado |
| --- | --- | --- |
| 12 | 30 | 18 iterações |
| 2 | 7 | 5 iterações |
| 30 | 12 | Exceção personalizada |
| 5 | 5 | Nenhuma iteração |
| -5 | 5 | 10 iterações |
| 0 | 1 | 1 iteração |

## 📚 Aprendizados

Durante o desenvolvimento deste projeto, aprofundei meus
conhecimentos nos fundamentos da linguagem Java, com destaque
para estruturas de controle de fluxo, criação de métodos,
herança, construtores e tratamento de exceções.

O desenvolvimento foi realizado de forma incremental,
envolvendo interpretação de requisitos, implementação,
identificação de erros, correções e testes funcionais.

O projeto contribuiu para o desenvolvimento do meu raciocínio
lógico, da autonomia na resolução de problemas e da compreensão
de boas práticas de organização de código.

## 🔮 Possíveis melhorias futuras

- Tratamento de entradas não numéricas.
- Gerenciamento automático de recursos.
- Possibilidade de novas tentativas após entradas inválidas.
- Implementação de testes automatizados.

## 👨‍💻 Autor

**Bruno S. Shrerdes**

Estudante de Análise e Desenvolvimento de Sistemas, em constante
aprendizado na área de desenvolvimento de software.

[GitHub](https://github.com/BrunoShrerdesCS)

## 🙏 Créditos

Desafio originalmente proposto pela DIO, durante a Trilha de
Java Básico, com autoria de
[Gleyson Sampaio](https://github.com/glysns).
