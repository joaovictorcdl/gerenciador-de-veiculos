# 🚗 Gerenciador de Veículos

Sistema de gerenciamento de veículos desenvolvido em Python, com interface interativa via terminal. O projeto permite cadastrar veículos, consultar informações e organizar os registros por meio de diferentes opções de pesquisa.

## ✨ Funcionalidades

- **Cadastro de veículos:** registro do nome, placa, estado (UF) e ano do veículo.
- **Listagem de veículos:** exibição dos veículos cadastrados.
- **Pesquisa por placa:** busca de veículos utilizando sua placa como referência.
- **Filtro por estado:** consulta dos veículos cadastrados em determinado estado (UF).
- **Gerenciamento de multas:** funcionalidades para registrar e consultar multas associadas aos veículos.

## 🛠️ Tecnologias utilizadas

- Python 3
- Visual Studio Code
- Git e Github

## 📂 Estrutura do projeto

```text
gerenciador-de-veiculos/
│
├── main.py
├── menu.py
├── functions.py
├── README.md
└── LICENSE
```

### Organização dos arquivos

- `main.py`: ponto de entrada da aplicação.
- `menu.py`: responsável pelo menu principal e pela interação com o usuário.
- `functions.py`: contém as funções de gerenciamento e manipulação dos dados.

## ▶️ Como executar

1. Clone este repositório:

```bash
git clone https://github.com/joaovictorcdl/gerenciador-de-veiculos.git
```

2. Acesse a pasta do projeto:

```bash
cd gerenciador-de-veiculos
```

3. Execute a aplicação:

```bash
python main.py
```

## 📚 Objetivo do projeto

Projeto desenvolvido com o objetivo de praticar conceitos fundamentais de programação em Python, incluindo:

- Funções e modularização;
- Listas e manipulação de dados;
- Estruturas condicionais;
- Estruturas de repetição;
- Entrada e saída de dados.

## ⚠️ Observação

Os dados são armazenados em listas durante a execução do programa, não possuindo persistência em banco de dados ou arquivos externos. Após o fim da execução, os dados que antes estavam cadastrados serão perdidos.
