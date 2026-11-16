# Gerenciador de Tarefas — Python

Aplicação desenvolvida em Python para gerenciamento de tarefas por meio de uma interface de linha de comando (CLI). O programa permite adicionar, visualizar e remover tarefas de maneira simples e interativa.

O projeto foi desenvolvido para praticar conceitos fundamentais de lógica de programação, estruturas de dados, modularização e interação com o usuário.

## Funcionalidades

- **Adicionar tarefas:** permite inserir novas tarefas em uma lista.
- **Listar tarefas:** apresenta todas as tarefas cadastradas, organizadas por numeração.
- **Remover tarefas:** permite excluir uma tarefa específica utilizando seu número na lista.
- **Validação de entradas:** trata opções inválidas e erros na seleção de tarefas.
- **Menu interativo:** disponibiliza opções de gerenciamento até que o usuário escolha encerrar a aplicação.

## Tecnologias e conceitos

- **Python 3** — linguagem de programação.
- **Listas:** armazenamento e manipulação de tarefas.
- **Funções:** organização e reutilização de código.
- **Estruturas condicionais:** controle das operações do programa.
- **Laços de repetição:** execução contínua do menu.
- **Tratamento de exceções:** utilização de `try/except` para lidar com entradas inválidas.
- **List Comprehension / Enumerate:** organização e identificação dos elementos da lista.

## Estrutura do projeto

```text
_tarefas/
│
├── tarefaspython
└── README.md
```

O arquivo `tarefaspython` contém a implementação do gerenciador de tarefas.

## Como executar

**1. Clone o repositório**

```bash
git clone https://github.com/harrison0101/_tarefas.git
```

**2. Acesse a pasta**

```bash
cd _tarefas
```

**3. Execute a aplicação**

```bash
python tarefaspython
```

É necessário ter o Python 3 instalado no ambiente.

## Exemplo de utilização

Ao iniciar o programa, o usuário encontra o seguinte menu:

```text
=== Gerenciador de Tarefas ===
1. Adicionar tarefa
2. Listar tarefas
3. Remover tarefa
4. Sair
```

Exemplo de cadastro:

```text
Escolha uma opção: 1
Digite a tarefa a adicionar: Estudar Python
Tarefa 'Estudar Python' adicionada com sucesso!
```

Exemplo de listagem:

```text
Tarefas atuais:
1. Estudar Python
2. Desenvolver projeto
3. Estudar SQL
```

## Objetivo do projeto

O objetivo foi desenvolver uma aplicação funcional utilizando os fundamentos da linguagem Python, exercitando a manipulação de listas, estruturas de controle, funções e tratamento de erros.

O projeto representa uma aplicação prática de lógica de programação e gerenciamento de informações em memória.

---

**Desenvolvido por [Harrison Fausto](https://github.com/harrison0101)**

[GitHub](https://github.com/harrison0101) · [Repositório do projeto](https://github.com/harrison0101/_tarefas)
