# Segundo Cérebro com IA: Roadmap de Engenharia de Dados

> Projeto desenvolvido para o desafio **Montando um Segundo Cérebro com IA** usando o **Gemini Notebook (NotebookLM)** do Google.

🔗 **Acesse o notebook público compartilhado:** [Segundo Cérebro - Roadmap de Engenharia de Dados](https://notebook.google.com/notebook/775de9bc-aefa-4d87-af6f-f26626b9f5c1)

---

## 1. Tema e Objetivo

* **Tema:** Roadmap de Engenharia de Dados — Do Zero ao Sênior (Fundamentos, Arquitetura Moderna e Confiabilidade em Produção).
* **Objetivo:**
  > Construir um segundo cérebro especialista em Engenharia de Dados, fundamentado em documentação oficial, conteúdos técnicos curados e meu roadmap de estudos, para guiar minha evolução do nível Júnior ao Sênior com rigor técnico, comparações arquiteturais e critérios práticos de domínio.

### Escopo do Conhecimento
1. **Fase 1 (Fundamentos Essenciais / Júnior):** SQL avançado (JOINs, agregações, CTEs, Window Functions, DDL/DML/DCL/DQL), PostgreSQL (MVCC e VACUUM), Python para ETL, Git/GitHub e Docker.
2. **Fase 2 (Orquestração, Transformação e Modelagem):** Apache Airflow (DAGs, Operators, Sensors, Trigger Rules), dbt (ELT modular, testes e linhagem) e Modelagem Dimensional de Kimball (Star Schema e Slowly Changing Dimensions).
3. **Fase 3 (Computação em Nuvem e Big Data / Pleno):** Cloud Storage, Data Warehouses, Data Lakehouse, Apache Spark/PySpark, Databricks, Delta Lake e Arquitetura Medallion (Bronze, Prata e Ouro).
4. **Fase 4 (Engenharia de Produção / Pleno Avançado):** Terraform (Infraestrutura como Código), CI/CD com GitHub Actions e qualidade de dados com Great Expectations.
5. **Fase 5 (Tempo Real e Plataforma / Sênior):** Streaming e CDC com Apache Kafka e Debezium, além de observabilidade e escala com Kubernetes, Prometheus e Grafana.

![Visão geral do notebook com as 15 fontes curadas](assets/prints/print-00-visao-geral-15-fontes.png)

---

## 2. Fontes Selecionadas e Critérios de Curadoria

O notebook foi construído do zero com **15 fontes cirúrgicas**, combinando **3 formatos distintos** (notas autorais em Markdown, documentações oficiais na web e vídeos públicos no YouTube) e **2 idiomas** (Português e Inglês).

### Critérios de Confiabilidade Adotados
* **Autoridade primária:** priorização de documentações oficiais das próprias ferramentas e criadores de metodologias (Apache, dbt Labs, Databricks, Microsoft Learn, Kimball Group).
* **Conteúdo 100% compartilhável:** nenhum dado pessoal, nenhum documento corporativo e nenhum PDF de livro protegido por direitos autorais.
* **Complementaridade bilíngue:** união do meu roadmap e guias práticos em português com referências técnicas globais em inglês.
* **Verificação humana no Deep Research:** nenhuma fonte sugerida automaticamente foi importada sem conferência manual prévia.

### 2.1 Notas Autorais (Markdown — Second Brain)

| # | Fonte no Notebook | Arquivo no Repositório | Por que confio e por que entrou |
| :---: | :--- | :--- | :--- |
| 1 | `01-roadmap-engenharia-de-dados.md` | [01-roadmap-engenharia-de-dados.md](fontes/01-roadmap-engenharia-de-dados.md) | Espinha dorsal autoral estruturada em 5 fases, 15 objetivos e critérios objetivos de conclusão do Júnior ao Sênior. |
| 2 | `02-guia-pratico-sql-avancado.md` | [02-guia-pratico-sql-avancado.md](fontes/02-guia-pratico-sql-avancado.md) | Guia prático autoral com cenários reais de negócios aplicando Anti-Join, GROUP BY/HAVING, CTEs e Window Functions. |
| 3 | `03-classificacoes-sql-ddl-dml-dcl-dql.md` | [03-classificacoes-sql-ddl-dml-dcl-dql.md](fontes/03-classificacoes-sql-ddl-dml-dcl-dql.md) | Síntese didática autoral das classificações de comandos SQL com analogias práticas e cenários de produção. |
| 4 | `04-introducao-postgresql-mvcc.md` | [04-introducao-postgresql-mvcc.md](fontes/04-introducao-postgresql-mvcc.md) | Nota técnica autoral sobre fundamentos internos do PostgreSQL (controle de concorrência MVCC e processo VACUUM). |

### 2.2 Documentações Oficiais e Referências Técnicas (Web — Inglês)

| # | Fonte no Notebook | URL | Por que confio e por que entrou |
| :---: | :--- | :--- | :--- |
| 5 | Data Engineer Roadmap | https://roadmap.sh/data-engineer | Trilha comunitária global de Engenharia de Dados, usada para contrastar e complementar meu roadmap pessoal. |
| 6 | What is dbt? (dbt Developer Hub) | https://docs.getdbt.com/docs/introduction | Documentação oficial da dbt Labs; fonte primária sobre transformação ELT modular, testes e linhagem. |
| 7 | Dags — Airflow 3.4.1 Documentation | https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dags.html | Documentação oficial do Apache Airflow; fonte primária sobre DAGs, TaskFlow API, Trigger Rules e orquestração. |
| 8 | What is Medallion Architecture? (Databricks) | https://www.databricks.com/glossary/medallion-architecture | Glossário técnico oficial da Databricks definindo o padrão Bronze, Prata e Ouro em Data Lakehouses. |
| 9 | SQL Window Functions (Mode / ThoughtSpot) | https://mode.com/sql-tutorial/sql-window-functions/ | Referência técnica amplamente reconhecida pela comunidade de dados para domínio prático de Window Functions. |

### 2.3 Vídeos Públicos (YouTube — Português e Inglês)

| # | Vídeo (Canal) | Idioma | URL | Por que confio e por que entrou |
| :---: | :--- | :---: | :--- | :--- |
| 10 | Guia Definitivo Engenharia de Dados 2026 (Universo dados) | PT-BR | https://www.youtube.com/watch?v=Z-lS7q7bIGQ | Visão atualizada do ecossistema, ferramentas e diferenciação prática entre Analista e Engenheiro de Dados. |
| 11 | 4 Habilidades que um Engenheiro de Dados Júnior tem que Saber - Na visão de um CDO (LCDados) | PT-BR | https://www.youtube.com/watch?v=S1dwj6LI--U | Perspectiva direta de liderança (CDO) sobre habilidades técnicas e comportamentais exigidas de juniores. |
| 12 | Data Lake e Lakehouse na Prática do zero (Matheus Gentil) | PT-BR | https://www.youtube.com/watch?v=yhCnBAzZSkA | Explicação prática comparando Data Warehouse, Data Lake, Parquet, Delta Lake (`_delta_log`) e Lakehouse. |
| 13 | How I would learn Data Engineering if I could start over (Data with Baraa) | EN | https://www.youtube.com/watch?v=odZHmYgebbw | Referência internacional em inglês trazendo visão prática de ordem de estudo, portfólio e ferramentas de mercado. |

### 2.4 Fontes Adicionadas via Deep Research (com Curadoria Rigorosa)

No painel de fontes, executei o **Deep Research** com a consulta:
> `ETL vs ELT modern data engineering and Kimball Star Schema dimensional modeling vs Medallion Architecture official documentation`

O Deep Research sugeriu **30 fontes web** além de **1 relatório de síntese gerado por IA**. Aplicando critério técnico rigoroso, **descartei 28 links e o relatório automático** e importei **apenas 2 fontes oficiais primárias**:

| # | Fonte Importada | URL | Motivo da Aprovação |
| :---: | :--- | :--- | :--- |
| 14 | Dimensional Modeling Techniques (Kimball Group) | https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/ | Fonte canônica original do Kimball Group sobre Star Schema, Granularidade, Tabelas Fato/Dimensão, Bus Matrix e SCD Tipos 0 a 7. |
| 15 | What is the medallion lakehouse architecture? (Azure Databricks / Microsoft Learn) | https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion | Documentação oficial da Microsoft detalhando Bronze/Prata/Ouro, ELT e como a modelagem dimensional de Kimball se encaixa na camada Ouro. |

**Exemplos de fontes rejeitadas propositalmente no Deep Research:**
* **Fóruns não verificados:** discussões do Reddit (`r/dataengineering`), por caráter opinativo e anedótico.
* **Paywalls e espelhos não oficiais:** resumos pagos no Scribd e PDFs de terceiros hospedados sem autorização.
* **Blogs genéricos e artigos opinativos:** posts do Medium e blogs de marketing de fornecedores sem autoridade primária.
* **Redundâncias:** páginas duplicadas da Databricks que repetiam conteúdo já coberto nas fontes oficiais importadas.
* **Relatório automático do Deep Research:** mantido desmarcado de propósito para evitar contaminar o notebook com sínteses indiretas baseadas em blogs e fóruns descartados.

---

## 3. Diretriz de Comportamento Configurada no Notebook

Em **Configurar as conversas** (`Personalizado` / tamanho de resposta `Padrão`), foi aplicada a seguinte diretriz de persona e governança de fontes:

> Comporte-se como um Engenheiro de Dados Staff e Mentor Técnico especialista na formação de profissionais do nível Júnior ao Sênior. Responda exclusivamente com base nas fontes fornecidas neste notebook. Sempre que responder: 1) conecte o conceito à fase correta do Roadmap de Engenharia de Dados (Fase 1 a Fase 5); 2) explique o que é, para que serve em produção, como se integra às outras ferramentas e qual é o critério prático de domínio; 3) destaque comparações entre abordagens presentes nas fontes (como ETL vs ELT e Kimball vs Medallion); 4) se uma pergunta sair do escopo das fontes carregadas, informe claramente que não há base nas fontes em vez de supor ou inventar informações.

---

## 4. Conversas com as Fontes e Evidências de Citação

Abaixo estão as **5 perguntas estratégicas** feitas ao notebook, o resumo do que ele respondeu, as **fontes exatas citadas** em cada resposta e os prints comprovando as citações abertas no painel lateral.

### Pergunta 1 — Habilidades obrigatórias para Júnior e critérios práticos da Fase 1
* **Pergunta:** *Com base no roadmap e nas fontes carregadas, quais são as habilidades obrigatórias para atingir o nível Júnior em Engenharia de Dados e quais critérios práticos comprovam que concluí a Fase 1?*
* **Resumo da resposta:** Mapeou os 4 pilares obrigatórios da **Fase 1 (Fundamentos Essenciais)** com critérios práticos de conclusão: (1) **SQL Avançado** (JOINs, GROUP BY/HAVING, CTEs, Window Functions e projeto analítico no GitHub com PostgreSQL em Docker); (2) **Python para Engenharia de Dados** (estruturas nativas, `pandas`, `requests`, `try/except` e script ETL funcional no GitHub); (3) **Git e GitHub** (branches, Pull Requests e documentação em `README.md`); e (4) **Docker** (`Dockerfile` e `docker-compose.yml` com PostgreSQL e PGAdmin). Também conectou as habilidades comportamentais cobradas por lideranças (compreensão de regras de negócio, proatividade e escuta ativa de sêniores).
* **Fontes citadas na resposta:**
  * `01-roadmap-engenharia-de-dados.md` *(destacada no print — citação `[1]`)*
  * `02-guia-pratico-sql-avancado.md`
  * `4 Habilidades que um Engenheiro de Dados Júnior tem que Saber - Na visão de um CDO`
  * `How I would learn Data Engineering (if I could start over) – Built by a Data Engineer`
  * `Data Lake e Lakehouse na Prática (do zero) | Engenharia de Dados`
  * `Guia Definitivo Engenharia de Dados 2026 | O que estudar? | Ferramentas, linguagens e muito mais`
  * `What is Medallion Architecture? | Databricks`

![Print da Pergunta 1 com citação aberta do Roadmap autoral](assets/prints/print-01-fase1-habilidades-junior-citacao.png)

---

### Pergunta 2 — CTEs e Window Functions em cenários de negócio e pré-requisito para dbt
* **Pergunta:** *Como CTEs e Window Functions resolvem problemas reais de negócio e por que dominar esses recursos de SQL é pré-requisito direto para trabalhar com dbt na Fase 2?*
* **Resumo da resposta:** Conectou a **Fase 1 (SQL Avançado)** diretamente à **Fase 2 (dbt)**. Demonstrou o uso de CTEs (`WITH`) para modularizar cálculos financeiros (transações válidas, faturamento por cliente e junção com cadastro) e o uso de Window Functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, `NTILE`) para retenção e ranqueamento sem colapsar linhas como o `GROUP BY`. Explicou que modelos no dbt são construídos exclusivamente como declarações SQL `SELECT` modulares (`Staging -> Intermediate -> Marts`) sem código manual de DDL, tornando CTEs e Window Functions indispensáveis para deduplicação, métricas históricas e código limpo (DRY) em pipelines ELT.
* **Fontes citadas na resposta:**
  * `02-guia-pratico-sql-avancado.md` *(destacada no print — citação `[13]`)*
  * `01-roadmap-engenharia-de-dados.md`
  * `SQL Window Functions | Advanced SQL | ThoughtSpot`
  * `What is dbt? | dbt Developer Hub`
  * `How I would learn Data Engineering (if I could start over) – Built by a Data Engineer`
  * `Data Lake e Lakehouse na Prática (do zero) | Engenharia de Dados`
  * `What is Medallion Architecture? | Databricks`

![Print da Pergunta 2 com citação aberta do Guia Prático de SQL Avançado](assets/prints/print-02-sql-ctes-window-dbt-citacao.png)

---

### Pergunta 3 — Comparação de escolas: ETL vs ELT e Kimball na camada Ouro da Medallion
* **Pergunta:** *Compare a abordagem de ETL tradicional com o ELT moderno usando dbt, e explique como a Modelagem Dimensional de Kimball (Star Schema e SCD) se encaixa na camada Ouro da Arquitetura Medallion.*
* **Resumo da resposta:** Construiu uma comparação estruturada entre **ETL tradicional** (*top-down*, *schema-on-write*, transformação externa antes da carga) e **ELT moderno com dbt** (*bottom-up*, carga bruta seguida de transformações SQL idempotentes, testadas e documentadas dentro do Data Warehouse/Lakehouse). Explicou que **Kimball e Medallion são complementares, não concorrentes**: enquanto a camada Bronze guarda os dados brutos (*as-is*) e a camada Prata consolida e limpa os dados em visão corporativa unificada (3FN ou Data Vault), a **camada Ouro** entrega modelos dimensionais desnormalizados no padrão **Esquema Estrela (Tabelas Fato, Dimensão e SCD)** prontos para BI e Machine Learning.
* **Fontes citadas na resposta:**
  * `What is the medallion lakehouse architecture? - Azure Databricks | Microsoft Learn` *(fonte do Deep Research destacada no print — citação `[32]`)*
  * `Dimensional Modeling Techniques - Kimball Group` *(fonte do Deep Research)*
  * `What is Medallion Architecture? | Databricks`
  * `What is dbt? | dbt Developer Hub`
  * `01-roadmap-engenharia-de-dados.md`
  * `Data Lake e Lakehouse na Prática (do zero) | Engenharia de Dados`

![Print da Pergunta 3 com citação aberta da documentação Microsoft Learn](assets/prints/print-03-etl-elt-kimball-medallion-citacao.png)

---

### Pergunta 4 — Confiabilidade em produção (Airflow, Docker, Terraform, Great Expectations e CI/CD)
* **Pergunta:** *Como Apache Airflow, Docker, Terraform, Great Expectations e CI/CD se complementam para garantir que um pipeline de dados rode com confiabilidade em produção?*
* **Resumo da resposta:** Organizou as 5 ferramentas em **5 camadas complementares de confiabilidade** cruzando as Fases 1, 2 e 4: (1) **Terraform** garante infraestrutura reproduzível em nuvem via código (`.tf`, sem configuração manual); (2) **Docker** padroniza o ambiente de execução eliminando divergências entre máquinas; (3) **CI/CD (GitHub Actions)** valida automaticamente código Python/SQL e builds de imagem a cada `git push`; (4) **Apache Airflow** orquestra dependências, retentativas, *backfill*, *auto-pausing* e alertas de prazo via DAGs; e (5) **Great Expectations** atua como barreira de qualidade de dados dentro das DAGs para impedir que dados corrompidos cheguem à camada de consumo.
* **Fontes citadas na resposta:**
  * `Dags — Airflow 3.4.1 Documentation` *(destacada no print — citação `[12]`)*
  * `01-roadmap-engenharia-de-dados.md`
  * `How I would learn Data Engineering (if I could start over) – Built by a Data Engineer`
  * `Data Lake e Lakehouse na Prática (do zero) | Engenharia de Dados`

![Print da Pergunta 4 com citação aberta da documentação oficial do Apache Airflow](assets/prints/print-04-airflow-producao-citacao.png)

---

### Pergunta 5 — Cruzamento bilíngue e teste anti-alucinação (limite das fontes)
* **Pergunta:** *Quais tópicos presentes no roadmap.sh ou nos vídeos e documentações em inglês complementam o meu roadmap pessoal em português? Além disso, existe alguma explicação nas fontes sobre como configurar um cluster Apache Flink em produção?*
* **Resumo da resposta:** Listou com precisão os complementos trazidos pelas fontes em inglês em cada fase (como `NTILE` e `WINDOW` aliases na ThoughtSpot; TaskFlow API `@dag`/`@task.branch`, `TaskGroups`, `Trigger Rules` e `LatestOnlyOperator` no Airflow 3.4.1; contratos de dados, dbt Mesh e camada semântica no dbt; tipos de Fatos, Bus Matrix e SCD 0–7 no Kimball Group; e Unity Catalog, Change Data Feed e Spark Declarative Pipelines na Databricks/Microsoft Learn). No teste de limite, **cumpriu rigorosamente a regra 4 da diretriz** declarando de forma transparente: *"Não há base nas fontes carregadas sobre Apache Flink. Nenhuma das 15 fontes do notebook menciona o Apache Flink nem traz instruções de configuração de clusters Flink em produção"* — demonstrando fidelidade estrita às fontes sem alucinação.
* **Fontes citadas na resposta:**
  * `What is Medallion Architecture? | Databricks` *(destacada no print — citação `[54]`)*
  * `01-roadmap-engenharia-de-dados.md`
  * `02-guia-pratico-sql-avancado.md`
  * `SQL Window Functions | Advanced SQL | ThoughtSpot`
  * `Dags — Airflow 3.4.1 Documentation`
  * `What is dbt? | dbt Developer Hub`
  * `Dimensional Modeling Techniques - Kimball Group`
  * `How I would learn Data Engineering (if I could start over) – Built by a Data Engineer`
  * `What is the medallion lakehouse architecture? - Azure Databricks | Microsoft Learn`
  * `Data Engineer Roadmap` (`roadmap.sh`)
  * `Data Lake e Lakehouse na Prática (do zero) | Engenharia de Dados`

![Print da Pergunta 5 comprovando citações e respeito ao limite das fontes](assets/prints/print-05-comparacao-fontes-e-limite-citacao.png)

---

## 5. Materiais Gerados no Estúdio

Todos os materiais gerados no **Estúdio do Gemini Notebook** a partir das 15 fontes foram baixados e versionados na pasta [`materiais/`](materiais/):

| Material | Formato | Descrição | Arquivo |
| :--- | :---: | :--- | :--- |
| **Mapa Mental** | `PNG` | Mapa completo expandido (64 nós) cobrindo as 5 fases do Roadmap de Engenharia de Dados. | [mapa-mental-engenharia-de-dados.png](materiais/mapa-mental-engenharia-de-dados.png) |
| **Apresentação de Slides** | `PDF` | Deck *Blueprint da Engenharia de Dados* cobrindo fundamentos, ELT com dbt, Kimball na camada Ouro e produção. | [slides-blueprint-engenharia-de-dados.pdf](materiais/slides-blueprint-engenharia-de-dados.pdf) |
| **Guia de Estudos** | `MD` | Síntese técnica em 6 seções + tabela comparativa + diagrama + **Quiz de 10 perguntas com gabarito** + 5 questões dissertativas + **Glossário de 23 termos**. | [guia-de-estudos-engenharia-de-dados.md](materiais/guia-de-estudos-engenharia-de-dados.md) |
| **Resumo em Áudio (Podcast)** | `M4A` | Conversa em português (19min45s) — *Como virar Engenheiro de Dados Sênior* — conectando fundamentos e arquitetura sem cair em decoreba de ferramentas. | [resumo-em-audio-engenheiro-de-dados-senior.m4a](materiais/resumo-em-audio-engenheiro-de-dados-senior.m4a) |

### Visualização do Mapa Mental (Estúdio)
![Mapa Mental de Engenharia de Dados](materiais/mapa-mental-engenharia-de-dados.png)

### Evidência do Estúdio e Compartilhamento Público Ativo
![Painel Estúdio com os 4 materiais gerados e selo Compartilhado](assets/prints/print-06-estudio-e-compartilhamento.png)

---

## 6. Estrutura do Repositório

```text
segundo-cerebro-engenharia-de-dados/
├── README.md
├── assets/
│   └── prints/
│       ├── print-00-visao-geral-15-fontes.png
│       ├── print-01-fase1-habilidades-junior-citacao.png
│       ├── print-02-sql-ctes-window-dbt-citacao.png
│       ├── print-03-etl-elt-kimball-medallion-citacao.png
│       ├── print-04-airflow-producao-citacao.png
│       ├── print-05-comparacao-fontes-e-limite-citacao.png
│       └── print-06-estudio-e-compartilhamento.png
├── fontes/
│   ├── 01-roadmap-engenharia-de-dados.md
│   ├── 02-guia-pratico-sql-avancado.md
│   ├── 03-classificacoes-sql-ddl-dml-dcl-dql.md
│   └── 04-introducao-postgresql-mvcc.md
└── materiais/
    ├── guia-de-estudos-engenharia-de-dados.md
    ├── mapa-mental-engenharia-de-dados.png
    ├── resumo-em-audio-engenheiro-de-dados-senior.m4a
    └── slides-blueprint-engenharia-de-dados.pdf
```

---

## 7. Checklist Final de Validação

* [x] Tema e objetivo descritos em uma frase clara no início do README.
* [x] Todas as 15 fontes listadas com justificativa de confiabilidade (incluindo curadoria crítica do Deep Research).
* [x] Diretriz de comportamento documentada na íntegra.
* [x] Cada resposta documentada no README aponta exatamente de quais fontes veio, acompanhada de prints com as citações abertas.
* [x] Teste de limite das fontes comprovado (sem alucinação fora da base).
* [x] Materiais baixados do Estúdio (Mapa Mental PNG, Slides PDF, Guia de Estudos com Quiz/Glossário e Resumo em Áudio) incluídos e validados no repositório.
* [x] Notebook compartilhado publicamente pelo link e 100% livre de dados pessoais ou materiais com direitos autorais restritos.
* [x] Nome do repositório legível, em minúsculas e sem acento (`segundo-cerebro-engenharia-de-dados`).
