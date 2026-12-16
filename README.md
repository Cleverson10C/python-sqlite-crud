# 🗃️ Classificação de Pessoas por Idade

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

## 📋 Sobre o projeto

Projeto desenvolvido em **Python** com foco em fundamentos da linguagem, organização de código e uso de **banco de dados SQLite**.

A aplicação processa somente arquivos de texto dentro de um diretório contendo nomes e idades, classifica as pessoas por faixa etária e armazena os dados em um banco de dados local.

Este projeto faz parte do meu portfólio e demonstra lógica de programação, modularização e operações básicas de banco de dados.

---

## ✨ Funcionalidades

- Leitura de arquivos `.txt` contendo nome e idade
- Classificação das pessoas em:
  - Menor de idade
  - Maior de idade
- Armazenamento dos dados em banco **SQLite**
- Operações básicas de banco de dados (CRUD):
  - Inserir registros
  - Atualizar idade e classificação
  - Listar pessoas
  - Deletar registros
- Tratamento de erros com `try/except`
- Execução controlada com `if __name__ == "__main__":`

---

## 🗂️ Estrutura do projeto

```text
├── entradas/
│   └── pessoas.txt
├── database.py
├── ler_arquivo.py
├── classifica_idades.py
├── repositorio.py
├── main.py
└── pessoas.db
```

## 🚀 Como executar

Coloque os arquivos de texto em `entradas/` e, a partir da raiz do projeto, execute o programa com Python 3.

```bash
python main.py
```

A aplicação usa o módulo `sqlite3` da biblioteca padrão para persistir os registros em `pessoas.db`.

## 👨‍💻 Desenvolvedor

**Cleverson dos Passos**

[![GitHub](https://img.shields.io/badge/GitHub-Cleverson10C-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cleverson10C)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-www.cleversondev.com.br-0F766E?style=for-the-badge)](https://www.cleversondev.com.br/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Cleverson%20dos%20Passos-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/cleverson-dos-passos/)
