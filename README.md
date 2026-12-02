# 📊 Atividade SQL — Banco de Dados `momento`

Este repositório reúne a estrutura relacional e os scripts de manipulação e consulta de dados (`INSERT`, `SELECT`, `JOIN`, funções de agregação e agrupamento) desenvolvidos sobre o banco de dados **`momento`**.

## 🗂️ Estrutura do Banco de Dados

O modelo relacional contempla as seguintes entidades e relacionamentos:

* **`regiao`**: regiões de atuação da empresa (`regiao_id`, `regiao_nome`).
* **`paises`**: países vinculados a cada região (`pais_id`, `pais_name`, `regiao_id`).
* **`posicao`**: endereços, CEPs, cidades e estados associados aos países (`posicao_id`, `endereco`, `cep`, `cidade`, `estado`, `pais_id`).
* **`ocupacoes`**: cargos e faixas salariais mínimas e máximas (`ocupacao_id`, `ocupacao_nome`, `min_salario`, `max_salario`).
* **`departamento`**: áreas da empresa e suas respectivas localizações (`departamento_id`, `departamento_nome`, `posicao_id`).
* **`funcionarios`**: colaboradores, salários, datas de contratação, ocupação, departamento e auto-relacionamento de gerência (`funcionario_id`, `gerente_id`, `departamento_id`, `ocupacao_id`).
* **`dependentes`**: familiares vinculados aos funcionários e tipo de parentesco (`dependente_id`, `parentesco`, `funcionario_id`).

## 🛠️ O que foi trabalhado no script

* **Criação e carga inicial (`DDL` / `DML`)**: recriação do schema `momento`, definição de chaves primárias e estrangeiras (`ON DELETE CASCADE ON UPDATE CASCADE`) e população das tabelas base.
* **Inserção de registros (`INSERT`)**:
  * Cadastro de funcionário no banco e inclusão de novos integrantes na área administrativa.
  * Criação do departamento **`Inovações`** (posição `5400`, São Paulo/BR), da ocupação **`Gerente de Inovações`**, de novos colaboradores e de seus respectivos dependentes.
* **Consultas e análises (`SELECT`)**:
  * Contagem total de funcionários (`COUNT(*)`) e contagem filtrada por departamento.
  * Cálculo de média salarial (`AVG`) por departamento usando `JOIN`.
  * Soma de gastos salariais (`SUM`) com `INNER JOIN`.
  * Relação de regiões e países, contagem de países por região com `GROUP BY` e `ORDER BY ... DESC`, consulta de dependentes e listagem de funcionários com seus dependentes.

## 🚀 Como executar

1. Abra o seu cliente SQL compatível com a sintaxe do script (ex.: MySQL / MariaDB).
2. Execute o bloco de criação do banco `momento` e inserção dos dados iniciais (`CREATE DATABASE`, `CREATE TABLE` e `INSERT INTO` das tabelas base).
3. Em seguida, rode os comandos de atualização (`INSERT` de novos registros/departamentos/dependentes) e as consultas `SELECT` para conferir os resultados.

---

## 👋 Sobre nós

Sou **Davi Farias**, desenvolvedor e estudante focado em bancos de dados, análise de dados e desenvolvimento de software. No dia a dia, trabalho com consultas e modelagem em SQL, transformações de dados e aplicações web, além de projetos práticos de engenharia e eletrônica.

Este material faz parte da minha rotina de estudos e prática em **SQL relacional**, consolidando desde a estruturação de tabelas e chaves estrangeiras até consultas com junções, agregações e agrupamentos.
