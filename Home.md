# Documentação Geral

## Índice

- [1. Introdução](#1-introdução)
- [2. Ferramentas Utilizadas](#2-ferramentas-utilizadas)
- [3. Estrutura do Projeto](#3-estrutura-do-projeto)
- [4. Paradigmas de Programação](#4-paradigmas-de-programação)
- [5. Estilo e Convenções de Código](#5-estilo-e-convenções-de-código)
- [6. Versionamento e Gerenciamento de Dependências](#6-versionamento-e-gerenciamento-de-dependências)
- [7. Referências](#7-referências)

---

## 1. Introdução

Este documento fornece uma visão geral do ambiente de desenvolvimento, ferramentas, e práticas de codificação adotadas no projeto do bot para Discord. O objetivo é garantir consistência e clareza, facilitando a colaboração e a manutenção do código ao longo do tempo.

## 2. Ferramentas Utilizadas

Para garantir que o projeto seja desenvolvido com as melhores práticas e que seja fácil de manter, é utilizado as seguintes ferramentas e bibliotecas:

- **Python 3.10**: Linguagem de programação principal utilizada no desenvolvimento do bot.
- **Discord.py**: Biblioteca principal para interação com a API do Discord.
- **Poetry**: Ferramenta para gerenciamento de dependências e ambientes virtuais, além de gerenciamento de versão do projeto.
- **dotenv**: Utilizada para carregar variáveis de ambiente a partir de um arquivo `.env`, garantindo que o(s) tokens não sejam expostas no código.
- **Pytz**: Biblioteca para manipulação de fusos horários, garantindo que datas e horários sejam tratadas corretamente em diferentes regiões.
- **Google Classroom API Client**: Utilizado para integração com o Google Classroom, permitindo o acesso e a manipulação de dados educacionais.
- **Requests**: Biblioteca para fazer requisições HTTP, usada principalmente para interagir com APIs externas.
- **Typing**: Módulo utilizado para indicar os tipos de dados esperados em funções e classes, garantindo maior clareza e segurança no código.

## 3. Estrutura do Projeto

A estrutura do projeto é organizada de forma modular, facilitando a manutenção e a escalabilidade. A seguir, um exemplo básico da estrutura de diretórios:

/botdiscordunifil
- ├── .env # Arquivo de configuração de variáveis de ambiente
- ├── main.py # Arquivo principal com toda a lógica dos comandos
- ├── classroom_api.py # Módulo para integração com a API do Google Classroom
- └── __pycache__ # Cache do Python

## 4. Paradigmas de Programação

O projeto segue o paradigma de **Programação Orientada a Objetos (POO)**, que facilita a modelagem de componentes do sistema em classes e objetos. Isso é especialmente útil para:

- **Modelagem de Entidades**: Como cursos, tarefas, e usuários, que podem ser representados como objetos.
- **Organização do Código**: Dividindo funcionalidades em métodos e atributos dentro de classes, tornando o código mais modular.
- **Interações com APIs**: Utilizando classes para encapsular a lógica de interação com o Google Classroom e outros serviços.

## 5. Versionamento e Gerenciamento de Dependências
O projeto utiliza o GitHub para versionamento do código, permitindo o controle de versões, colaboração entre desenvolvedores, e histórico de alterações.

Além disso, o Poetry é utilizado como a principal ferramenta para:

Gerenciamento de Dependências: O arquivo pyproject.toml lista todas as dependências necessárias, como discord.py, dotenv, pytz, e requests.
Gerenciamento de Versão: O Poetry também gerencia a versão do projeto, facilitando a publicação de versões específicas e o controle de atualizações.

## 6. Referências
- Python 3.10 Documentation: https://docs.python.org/3/
- Discord.py Documentation: https://discordpy.readthedocs.io/en/stable/
- Poetry Documentation: https://python-poetry.org/docs/
- Google Classroom API Documentation: https://developers.google.com/classroom
- dotenv Documentation: https://saurabhdaware.github.io/python-dotenv/