# Student Info Database 🎓

Este projeto foi desenvolvido como parte da certificação de **Relational Databases** da freeCodeCamp. O objetivo principal é construir um script em Bash que se conecta a um banco de dados PostgreSQL para extrair informações e estatísticas sobre estudantes e seus respectivos cursos (majors).

## 🚀 Tecnologias Utilizadas

* **Bash / Shell Script**: Automação da execução de comandos e consultas no terminal.
* **PostgreSQL**: Gerenciamento de banco de dados relacional.
* **SQL (Structured Query Language)**: Construção de consultas avançadas para extração de dados.

## 🧠 Conceitos de Banco de Dados Aplicados

Durante o desenvolvimento deste projeto, foram colocados em prática conceitos fundamentais de SQL e modelagem relacional, incluindo:

* **Joins Avançados**: Uso de `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN` e `FULL JOIN` para combinar dados de múltiplas tabelas.
* **Otimização de Sintaxe**: Uso da palavra-chave `USING` para simplificar junções com chaves estrangeiras de mesmo nome.
* **Agrupamento e Filtragem**: Manipulação de dados com `GROUP BY`, funções agregadas como `COUNT()` e filtragem de grupos através do `HAVING`.
* **Remoção de Duplicatas e Ordenação**: Uso de `DISTINCT` para limpar dados repetidos e `ORDER BY ... DESC/ASC` para controle de fluxo de exibição.

## 🛠️ Como Clonar e Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com
   ```

2. Restaure o banco de dados a partir do arquivo SQL:
   ```bash
   psql -U seu_usuario -d nome_do_banco < students.sql
   ```

3. Dê permissão de execução ao script:
   ```bash
   chmod +x student_info.sh
   ```

4. Execute o script Bash:
   ```bash
   ./student_info.sh
   ```
