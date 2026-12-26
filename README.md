<p align="center">
  <img src="assets/hero-python-course.svg" alt="Python Course — Trilha Prática Animada de Fundamentos ao PyQt6" width="100%" />
</p>

<p align="center">
  <a href="#progressão-didática">Progressão</a> ·
  <a href="#índice-de-aulas-0114">Aulas (01–14)</a> ·
  <a href="#projeto-final--calculadora-com-pyqt6">Projeto Final</a> ·
  <a href="#como-executar">Como Executar</a>
</p>

---

<p align="center">
  <img src="assets/trilha-python-course.svg" alt="Progressão didática animada das 14 aulas" width="100%" />
</p>

## Progressão Didática

Repositório prático com **14 aulas** e **135 scripts em Python**, organizados do nível iniciante absoluto até a construção de uma aplicação desktop com **PyQt6**:

| Etapa | Aulas | Foco Principal |
| :--- | :---: | :--- |
| **1. Fundamentos** | 01 – 03 | `print()`, tipos primitivos, variáveis, operadores aritméticos, `input()` e strings |
| **2. Controle de Fluxo e Lógica** | 04 – 08 | Condicionais (`if`/`elif`/`else`), operadores lógicos, `while`, `for`, laços aninhados, `break` e `continue` |
| **3. Estruturas de Dados** | 09 | Listas, tuplas e dicionários com exercícios progressivos (28 scripts) |
| **4. Automação e Variáveis de Ambiente** | 10 | Integração com API externa (Twilio SMS), `webbrowser` e proteção de credenciais com `.env` |
| **5. Funções, Módulos e POO** | 11 | Modularização, funções, `match-case` e introdução à Programação Orientada a Objetos |
| **6. Interfaces Gráficas (PyQt6)** | 12 | Construção progressiva de janelas, layouts (`QVBoxLayout`/`QHBoxLayout`), labels, inputs e botões |
| **7. Depuração e Correção de Bugs** | 13 | Leitura crítica de código, diagnóstico e correção de falhas reais |
| **8. Projeto Final** | 14 | Calculadora desktop completa com interface gráfica em **PyQt6** |

---

## Índice de Aulas (01–14)

| # | Etapa | Tema | Scripts | Acesso |
| :---: | :--- | :--- | :---: | :---: |
| **01** | Fundamentos | Introdução (`print`, tipos primitivos e variáveis) | 1 | [Aula 1](./Aula%201/README.md) |
| **02** | Fundamentos | Variáveis, Tipos e Operadores Aritméticos | 14 | [Aula 2](./Aula%202/README.md) |
| **03** | Fundamentos | Entrada (`input`), `type()` e Strings | 6 | [Aula 3](./Aula%203/README.md) |
| **04** | Controle de Fluxo | Condicionais (`if`/`elif`/`else`), Lógicos e `while` | 16 | [Aula 4](./Aula%204/README.md) |
| **05** | Controle de Fluxo | Estruturas de Repetição e Fluxo | 12 | [Aula 5](./Aula%205/README.md) |
| **06** | Controle de Fluxo | Revisão de Fundamentos e Lógica | 9 | [Aula 6](./Aula%206/README.md) |
| **07** | Controle de Fluxo | Aplicações Práticas de Condicionais | 15 | [Aula 7](./Aula%207/README.md) |
| **08** | Controle de Fluxo | Laços Aninhados (`for`), `break` e `continue` | 2 | [Aula 8](./Aula%208/README.md) |
| **09** | Estruturas de Dados | Listas, Tuplas e Dicionários | 28 | [Aula 9](./Aula%209/README.md) |
| **10** | Automação | Automação (Twilio SMS, `dotenv` e `webbrowser`) | 1 | [Aula 10](./Aula%2010/README.md) |
| **11** | Funções & POO | Funções, Módulos, `match-case` e POO | 12 | [Aula 11](./Aula%2011/README.md) |
| **12** | Interfaces Gráficas | Interfaces Gráficas com PyQt6 | 9 | [Aula 12](./Aula%2012/README.md) |
| **13** | Depuração | Correção de Bugs e Depuração | 9 | [Aula 13](./Aula%2013/README.md) |
| **14** | Projeto Final | Desafio Final — Calculadora com PyQt6 | 1 | [Aula 14](./Aula%2014/README.md) |

---

## Projeto Final — Calculadora com PyQt6

O encerramento da trilha ([`Aula 14/desafio_final.py`](./Aula%2014/desafio_final.py)) consolida lógica, tratamento de eventos e construção de interfaces desktop em uma calculadora funcional desenvolvida com **PyQt6**:

- **Componentes reais utilizados:** `QApplication`, `QWidget`, `QVBoxLayout`, `QGridLayout`, `QPushButton`, `QLineEdit`, `Qt` e `QFont`.
- **Foco didático:** leitura, depuração e organização de operações matemáticas acopladas a uma grade interativa de botões.
- **Execução:** consulte o roteiro completo em [Aula 14 — README](./Aula%2014/README.md).

---

## Como Executar

**Requisitos:** Python 3.10+ *(Aulas 01–09, 11 e 13 usam apenas a biblioteca padrão)*.

Dependências extras verificadas nos imports reais:
- **Aula 10:** `pip install python-dotenv twilio`
- **Aulas 12 e 14:** `pip install PyQt6`

```bash
git clone https://github.com/SirGusttavo/python-course.git
cd python-course

python "Aula 1/1)_cadastro_de_pessoas.py"
python "Aula 9/lista.py"
python "Aula 14/desafio_final.py"
```
