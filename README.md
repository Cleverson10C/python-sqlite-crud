# 🗃️ Classificação de Pessoas por Idade

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

## 📋 Sobre o projeto

A **Classificação de Pessoas por Idade** é um projeto de estudo que importa cadastros simples de arquivos de texto e organiza os registros entre maiores e menores de idade.

### Como funciona na prática

1. Coloque os arquivos `.txt` em `entradas/`, com nome e idade separados por vírgula em cada linha. O programa informa quando encontra uma linha inválida.
2. No menu, importe os registros, liste cada faixa etária, atualize idades ou exclua cadastros. Ao atualizar a idade, o programa também atualiza a classificação.

### Como o projeto é construído

Os módulos em Python separam leitura, classificação e persistência. Os registros são armazenados em um banco SQLite local.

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
python-sqlite-crud/
├── entradas/             # Arquivos de entrada para a importação
│   ├── pessoas1.txt      # Exemplo de registros com nome e idade
│   ├── pessoas2.txt      # Segunda lista de exemplo
│   └── pessoas3.txt      # Terceira lista de exemplo
├── ler_arquivo.py        # Lê os arquivos de texto e trata linhas inválidas
├── classifica_idades.py  # Classifica as pessoas por faixa etária
├── database.py           # Cria a tabela e abre conexões com o SQLite
├── repositorio.py        # Insere, consulta, atualiza e exclui registros
├── main.py               # Coordena a importação e exibe o menu do terminal
├── pessoas.db            # Banco SQLite criado localmente durante a execução
└── README.md             # Documentação do projeto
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
