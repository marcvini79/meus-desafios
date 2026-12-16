# Meus Desafios — Estudos e Projetos de Dados

Repositório pessoal de estudos e projetos em análise de dados e desenvolvimento: Python, SQL, Excel e Power BI, com foco em auditoria, controladoria e finanças pessoais. Sem dados de clientes ou material interno de trabalho.

## Organização

- [`estudos/python/`](estudos/python/) — exercícios e notebooks de Python (pandas, estatística, visualização)
- [`estudos/sql/`](estudos/sql/) — consultas e exercícios de SQL
- [`estudos/excel-powerbi/`](estudos/excel-powerbi/) — planilhas, DAX e painéis
- [`projetos/`](projetos/) — projetos completos, cada um em sua pasta com README próprio
- [`desafios/`](desafios/) — desafios concluídos e entregas

## Projeto atual

**Sistema de Gestão de Transações Bancárias Pessoais** — sistema em Python via linha de comando para cadastrar, editar, excluir e consultar transações financeiras pessoais, com relatórios e persistência em JSON. A entrega está em `desafio_final_VersaoFinal_2907.zip` e a descrição completa segue abaixo.

---

# Sistema de Gestão de Transações Bancárias Pessoais

## Descrição

Este projeto é um sistema simples de gerenciamento de transações financeiras pessoais via linha de comando. Ele permite:

- Visualizar relatórios financeiros
- Cadastrar novas transações
- Editar transações existentes
- Excluir transações
- Consultar transações por ID

O sistema armazena os dados em arquivo JSON para persistência entre execuções.

---

## Instalação e execução

### Requisitos

- Python 3.6 ou superior

### Rodando o sistema

1. Clone o repositório ou baixe os arquivos.

2. Garanta que exista a pasta `./data/` com o arquivo `settings.py` contendo as configurações das categorias e seed.

3. Execute o programa:

```bash
python nome_do_arquivo.py
```
