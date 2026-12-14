# 🛠️ Guia Prático de SQL Avançado: Cenários do Mundo Real e Recursos

Este guia reúne cenários práticos de negócios e consultas SQL prontas para treinar os 5 itens do **Card 1 (SQL Avançado para Engenharia de Dados)**.

---

## 📌 Item 1: JOINs (INNER, LEFT, RIGHT, FULL OUTER)

### 🏢 Cenário de Negócio
Uma equipe de Customer Experience (CX) e Marketing precisa identificar **quais clientes cadastrados na plataforma NUNCA realizaram nenhuma compra**, para enviar uma campanha de e-mail com cupom de primeira compra.

### 💻 Consulta SQL (Anti-Join com LEFT JOIN)
```sql
SELECT 
    c.cliente_id,
    c.nome,
    c.email,
    c.data_cadastro
FROM clientes c
LEFT JOIN pedidos p ON c.cliente_id = p.cliente_id
WHERE p.pedido_id IS NULL;
```

### 📚 Melhores Recursos Gratuitos
* **Prática Interativa:** [SQLBolt - Lições 6 a 8 (JOINs)](https://sqlbolt.com/lesson/select_queries_with_joins)
* **Exercícios Guiados:** [SQLZoo - The JOIN Operation](https://sqlzoo.net/wiki/The_JOIN_operation)
* **Tutorial em PT-BR:** [DevMedia - Entenda o JOIN no SQL](https://www.devmedia.com.br/sql-join-entenda-como-funciona-o-join-no-sql/38303)

---

## 📌 Item 2: GROUP BY e HAVING

### 🏢 Cenário de Negócio
O gerente de operações precisa identificar **quais regiões/bairros possuem uma média de tempo de atendimento superior a 48 horas** e que acumularam **mais de 50 chamados no mês**, para enviar equipes de suporte de emergência.

### 💻 Consulta SQL (Agregação + Filtro Pós-Agregação)
```sql
SELECT 
    bairro,
    COUNT(chamado_id) AS total_chamados,
    ROUND(AVG(tempo_atendimento_horas), 2) AS media_horas
FROM chamados_atendimento
WHERE data_abertura >= '2026-09-01'
GROUP BY bairro
HAVING COUNT(chamado_id) > 50 AND AVG(tempo_atendimento_horas) > 48
ORDER BY media_horas DESC;
```

### 📚 Melhores Recursos Gratuitos
* **Prática Interativa:** [Mode Analytics SQL Tutorial - GROUP BY e HAVING](https://mode.com/sql-tutorial/sql-group-by/)
* **Prática Interativa:** [SQLBolt - Lição 10 (Aggregates)](https://sqlbolt.com/lesson/select_queries_with_aggregates)

---

## 📌 Item 3: CTEs (Common Table Expressions - `WITH`)

### 🏢 Cenário de Negócio
A equipe financeira de uma empresa precisa analisar o faturamento por cliente considerando apenas transações com status `APROVADO`. Em vez de aninhar subqueries difíceis de ler, o Engenheiro de Dados usa **CTEs** para dividir a consulta em etapas modulares e limpas.

### 💻 Consulta SQL (Modularização com `WITH`)
```sql
WITH transacoes_validas AS (
    SELECT cliente_id, valor_pago, data_transacao
    FROM pagamentos
    WHERE status = 'APROVADO' AND data_transacao >= '2026-01-01'
),
faturamento_cliente AS (
    SELECT 
        cliente_id,
        SUM(valor_pago) AS total_gasto,
        COUNT(*) AS quantidade_compras
    FROM transacoes_validas
    GROUP BY cliente_id
)
SELECT 
    c.nome, 
    f.total_gasto, 
    f.quantidade_compras
FROM faturamento_cliente f
JOIN clientes c ON f.cliente_id = c.cliente_id
WHERE f.total_gasto > 5000
ORDER BY f.total_gasto DESC;
```

### 📚 Melhores Recursos Gratuitos
* **Tutorial em Texto:** [PostgreSQL Tutorial - CTE (WITH Clause)](https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-cte/)
* **Plataforma de Desafios:** [StrataScratch - Data Engineering SQL Questions](https://www.stratascratch.com/)

---

## 📌 Item 4: Window Functions (`ROW_NUMBER`, `RANK`, `LAG`, `LEAD`)

### 🏢 Cenário de Negócio
O time de produto precisa de uma análise de retenção que responda a duas perguntas:
1. Qual foi a **maior compra** de cada cliente? (`ROW_NUMBER`)
2. Qual foi o **valor e a data da compra anterior** desse mesmo cliente para calcular a variação de comportamento? (`LAG`)

### 💻 Consulta SQL (Funções de Janela)
```sql
SELECT 
    cliente_id,
    pedido_id,
    data_pedido,
    valor_total,
    -- Ranqueia as compras do cliente por valor (1 = maior compra)
    ROW_NUMBER() OVER (PARTITION BY cliente_id ORDER BY valor_total DESC) AS rank_valor_cliente,
    -- Busca a data da compra imediatamente anterior do mesmo cliente
    LAG(data_pedido, 1) OVER (PARTITION BY cliente_id ORDER BY data_pedido ASC) AS data_compra_anterior,
    -- Busca o valor da compra anterior
    LAG(valor_total, 1) OVER (PARTITION BY cliente_id ORDER BY data_pedido ASC) AS valor_compra_anterior
FROM pedidos;
```

### 📚 Melhores Recursos Gratuitos
* **Exercícios Gratuitos:** [PostgreSQL Exercises - Window Functions](https://pgexercises.com/)
* **Tutorial Avançado:** [Mode Analytics - SQL Window Functions](https://mode.com/sql-tutorial/sql-window-functions/)
* **Prática de Entrevista:** [LeetCode - Top SQL 50 (Study Plan)](https://leetcode.com/studyplan/top-sql-50/)

---

## 📌 Item 5: Projeto Prático de SQL para o GitHub

### 🚀 Roteiro de Criação do Projeto
1. **Escolha de Dataset:** Baixe o dataset público **Olist (E-Commerce Brasileiro)** no Kaggle ou use o **Northwind SQL**.
2. **Ambiente:** Suba um banco PostgreSQL local no Docker com:
   ```bash
   docker run --name postgres-db -e POSTGRES_PASSWORD=minhasenha -p 5432:5432 -d postgres
   ```
3. **Estrutura do Repositório no GitHub:**
   - `schema.sql`: Script de criação das tabelas, tipos e chaves.
   - `queries_analiticas.sql`: 5 a 10 perguntas de negócios resolvidas usando JOINs, CTEs e Window Functions.
   - `README.md`: Explicação clara do problema, modelo de dados e instruções de execução.
