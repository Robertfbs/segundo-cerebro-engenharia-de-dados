# 🚀 Roadmap Prático de Engenharia de Dados: Do Zero ao Avançado

Este documento apresenta a trilha completa e otimizada de aprendizado para a formação em **Engenharia de Dados**. O conteúdo está estruturado em ordem rigorosa de prioridade de mercado, permitindo foco absoluto em cada etapa de evolução profissional.

---

## 🔴 FASE 1: FUNDAMENTOS ESSENCIAIS (PRIORIDADE MÁXIMA / JÚNIOR)

### Objetivo 1 - SQL Avançado (Prioridade 1 - Máxima)

* **O que é?**  
  A linguagem padrão universal para consulta, manipulação e estruturação de bancos de dados relacionais e analíticos.
* **Para que serve?**  
  Permite extrair, filtrar, agregar, transformar e consultar dados armazenados em qualquer sistema de banco de dados.
* **Por que devo aprendê-lo para esta profissão?**  
  O SQL é a habilidade mais cobrada em testes técnicos e no dia a dia da Engenharia de Dados. Sem domínio pleno do SQL, é impossível construir pipelines analíticos ou trabalhar com Data Warehouses e Data Lakes.
* **O que dominar / Critério de Conclusão:**
  - `JOINs` (`INNER`, `LEFT`, `RIGHT`, `FULL OUTER`).
  - Agregações com `GROUP BY` e `HAVING`.
  - Subqueries e CTEs (`WITH`).
  - Window Functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`).
  - Criação de um projeto prático com consultas analíticas publicado no GitHub.

---

### Objetivo 2 - Python para Engenharia de Dados (Prioridade 2 - Máxima)

* **O que é?**  
  A principal linguagem de programação para construção de pipelines de dados, automação e processamento de dados.
* **Para que serve?**  
  Usada para conectar em APIs, ler e escrever arquivos em diversos formatos (`CSV`, `JSON`, `Parquet`), criar scripts de ETL (*Extract, Transform, Load*) e automatizar rotinas operacionais.
* **Por que devo aprendê-lo para esta profissão?**  
  Python é a linguagem mais flexível e adotada do ecossistema de dados. É a base para utilizar ferramentas como PySpark, Airflow e bibliotecas de manipulação de dados.
* **O que dominar / Critério de Conclusão:**
  - Estruturas de dados nativas (`listas`, `dicionários`, `tuplas`, `sets`).
  - Manipulação de dados com a biblioteca `pandas`.
  - Requisições HTTP em APIs REST com a biblioteca `requests`.
  - Tratamento de exceções (`try / except`) e estruturas de controle.
  - Criação de um script Python de ETL funcional publicado no GitHub.

---

### Objetivo 3 - Git e GitHub (Prioridade 3 - Máxima)

* **O que é?**  
  Git é o sistema de controle de versão de código, e o GitHub é a plataforma de hospedagem e colaboração em nuvem.
* **Para que serve?**  
  Registra o histórico de alterações do código, permite reverter versões e possibilita o trabalho colaborativo em equipe.
* **Por que devo aprendê-lo para esta profissão?**  
  Todo código de pipeline de dados deve ser versionado. O GitHub serve como seu portfólio público para comprovar experiência prática para contratantes.
* **O que dominar / Critério de Conclusão:**
  - Comandos fundamentais (`git init`, `add`, `commit`, `push`, `pull`, `clone`).
  - Fluxo de trabalho com ramificações (`git branch`, `checkout`, `merge`, `Pull Request`).
  - Documentação profissional de repositórios usando arquivos `README.md`.

---

### Objetivo 4 - Docker e Containers (Prioridade 4 - Alta)

* **O que é?**  
  Plataforma de containerização que empacota aplicações e suas dependências em ambientes isolados e leves.
* **Para que serve?**  
  Garante que o código do pipeline rode exatamente da mesma forma em qualquer computador ou servidor na nuvem.
* **Por que devo aprendê-lo para esta profissão?**  
  Evita o problema de "funciona na minha máquina". É indispensável para subir bancos de dados locais de teste e executar ferramentas como Airflow e dbt de forma padronizada.
* **O que dominar / Critério de Conclusão:**
  - Conceitos de Imagens vs Containers.
  - Criação de arquivos `Dockerfile`.
  - Orquestração de múltiplos serviços com `docker-compose.yml` (ex: subir PostgreSQL e PGAdmin locais).

---

## 🟡 FASE 2: ORQUESTRAÇÃO, TRANSFORMAÇÃO E ARQUITETURA (JÚNIOR AVANÇADO)

### Objetivo 5 - Apache Airflow (Prioridade 5 - Alta)

* **O que é?**  
  A ferramenta líder de mercado para orquestração de workflows de dados baseada em código Python.
* **Para que serve?**  
  Agenda, monitora, encadeia e gerencia a execução automática de pipelines de dados, lidando com retentativas em caso de falha.
* **Por que devo aprendê-lo para esta profissão?**  
  Pipelines de dados não podem rodar manualmente. O Airflow garante que os dados sejam extraídos, transformados e carregados automaticamente no horário correto.
* **O que dominar / Critério de Conclusão:**
  - Estrutura de DAGs (*Directed Acyclic Graphs*).
  - Conceito de Operators, Tasks e Sensors.
  - Instalação e execução do Airflow via Docker Compose.
  - Criação de uma DAG de ingestão agendada diariamente.

---

### Objetivo 6 - dbt - data build tool (Prioridade 6 - Alta)

* **O que é?**  
  Ferramenta de transformação de dados que permite aplicar princípios de engenharia de software dentro de Data Warehouses.
* **Para que serve?**  
  Transforma dados brutos já carregados no banco em tabelas de consumo limpas através de consultas SQL modulares, adicionando testes e documentação automática.
* **Por que devo aprendê-lo para esta profissão?**  
  Substituiu a escrita de scripts SQL soltos em ferramentas de BI. É a ferramenta padrão do mercado moderno para a etapa de transformação (*ELT*).
* **O que dominar / Critério de Conclusão:**
  - Instalação e configuração do `dbt-core`.
  - Construção de modelos SQL modulares (Staging, Intermediate, Marts).
  - Adição de testes de integridade (`not_null`, `unique`, `accepted_values`).
  - Geração de documentação e gráfico de linhagem de dados com `dbt docs`.

---

### Objetivo 7 - Modelagem de Dados Analítica: Kimball e Star Schema (Prioridade 7 - Alta)

* **O que é?**  
  Metodologia de organização e design de bancos de dados voltada especificamente para análise de dados e BI.
* **Para que serve?**  
  Estrutura os dados em Tabelas Fato (eventos/métricas) e Tabelas Dimensão (contexto/atributos) facilitando consultas rápidas.
* **Por que devo aprendê-lo para esta profissão?**  
  Garante que as tabelas finais sejam intuitivas para os analistas de negócios e tenham alta performance de leitura nas ferramentas de relatórios.
* **O que dominar / Critério de Conclusão:**
  - Conceito de Esquema Estrela (*Star Schema*) e Foco Dimensional.
  - Identificação de métricas (Fatos) e atributos de contexto (Dimensões).
  - Tratamento de dimensões que mudam com o tempo (*Slowly Changing Dimensions - SCD*).

---

## 🟢 FASE 3: COMPUTAÇÃO EM NUVEM E BIG DATA (PLENO)

### Objetivo 8 - Cloud Storage e Data Warehouses de Nuvem (Prioridade 8 - Média-Alta)

* **O que é?**  
  Serviços de armazenamento e bancos analíticos gerenciados em nuvem (como AWS S3, Google Cloud Storage, AWS Athena, BigQuery e Snowflake).
* **Para que serve?**  
  Armazenar volumes massivos de dados sem limite de capacidade e executar consultas SQL em segundos sobre terabytes de informação.
* **Por que devo aprendê-lo para esta profissão?**  
  Praticamente todas as empresas modernas mantêm suas infraestruturas de dados na nuvem para garantir escalabilidade e redução de custos.
* **O que dominar / Critério de Conclusão:**
  - Criação e gerenciamento de buckets de objetos (AWS S3 ou GCS).
  - Gerenciamento de políticas de acesso e segurança (IAM).
  - Execução de consultas SQL diretas sobre arquivos em nuvem com Athena ou BigQuery.

---

### Objetivo 9 - Apache Spark e PySpark (Prioridade 9 - Média-Alta)

* **O que é?**  
  Motor de computação distribuída para processamento de Big Data em alta velocidade utilizando a memória RAM de um cluster.
* **Para que serve?**  
  Processar e transformar conjuntos de dados imensos que ultrapassam a capacidade de memória de uma única máquina.
* **Por que devo aprendê-lo para esta profissão?**  
  É a tecnologia padrão mundial para Big Data. Dominar PySpark permite trabalhar em empresas com grandes volumes de tráfego de dados.
* **O que dominar / Critério de Conclusão:**
  - Operações com DataFrames no PySpark (`select`, `filter`, `groupBy`, `join`).
  - Leitura e escrita otimizada de arquivos em formato `Parquet`.
  - Estratégias de particionamento e otimização de memória.

---

### Objetivo 10 - Databricks e Delta Lake (Prioridade 10 - Média-Alta)

* **O que é?**  
  Databricks é a plataforma gerenciada em nuvem para Spark, e o Delta Lake é a camada de armazenamento open-source com transações ACID.
* **Para que serve?**  
  Permite construir a Arquitetura Lakehouse (unindo a flexibilidade do Data Lake com a governança e performance do Data Warehouse).
* **Por que devo aprendê-lo para esta profissão?**  
  É o ecossistema corporativo mais adotado no mercado para implementação da Arquitetura Medallion (camadas Bronze, Prata e Ouro).
* **O que dominar / Critério de Conclusão:**
  - Uso da plataforma Databricks (Workspaces, Clusters e Notebooks).
  - Conceito de Arquitetura Medallion (Bronze: Bruto, Prata: Limpo, Ouro: Agregado).
  - Recursos do Delta Lake (Transações ACID, *Time Travel*, `MERGE INTO`).

---

## 🔵 FASE 4: INFRAESTRUTURA COMO CÓDIGO, CI/CD E QUALIDADE (PLENO AVANÇADO)

### Objetivo 11 - Terraform: Infraestrutura como Código - IaC (Prioridade 11 - Média)

* **O que é?**  
  Ferramenta que permite criar, alterar e versionar infraestrutura de nuvem através de arquivos de código declarativos.
* **Para que serve?**  
  Automação do provisionamento de recursos de nuvem (buckets, bancos de dados, permissões) sem necessidade de cliques manuais no console.
* **Por que devo aprendê-lo para esta profissão?**  
  Evita erros manuais e permite reproduzir toda a infraestrutura de dados da empresa em ambiente de desenvolvimento, staging e produção com um único comando.
* **O que dominar / Critério de Conclusão:**
  - Sintaxe dos arquivos `.tf`.
  - Comandos `terraform init`, `plan`, `apply` e `destroy`.
  - Provisionamento automatizado de buckets S3/GCS e recursos IAM.

---

### Objetivo 12 - CI/CD com GitHub Actions (Prioridade 12 - Média)

* **O que é?**  
  Ferramenta de Automação de Integração Contínua e Entrega Contínua integrada ao GitHub.
* **Para que serve?**  
  Executa testes automatizados a cada atualização de código e publica automaticamente as alterações no ambiente de produção.
* **Por que devo aprendê-lo para esta profissão?**  
  Garante que novos códigos de pipelines não quebrem o sistema em produção e reduz o esforço manual de implantação.
* **O que dominar / Critério de Conclusão:**
  - Criação de fluxos de trabalho em arquivos `.github/workflows/main.yml`.
  - Automação de testes de código Python/SQL a cada `git push`.
  - Automação do build de imagens Docker.

---

### Objetivo 13 - Great Expectations: Validação e Qualidade (Prioridade 13 - Média)

* **O que é?**  
  Framework Python especializado na validação automatizada e documentação da qualidade dos dados.
* **Para que serve?**  
  Verifica se os dados atendem a regras estritas de qualidade (ex: sem duplicatas, sem nulos em campos obrigatórios, valores dentro de limites válidos).
* **Por que devo aprendê-lo para esta profissão?**  
  Impede que dados corrompidos ou inconsistentes cheguem aos relatórios finais da empresa, protegendo a tomada de decisão.
* **O que dominar / Critério de Conclusão:**
  - Configuração da biblioteca Great Expectations.
  - Criação de suítes de validação (*Expectations*).
  - Integração dos testes de qualidade como etapa de bloqueio dentro das DAGs do Airflow.

---

## 🟣 FASE 5: PROCESSAMENTO EM TEMPO REAL E PLATAFORMA (SÊNIOR)

### Objetivo 14 - Streaming de Dados: Apache Kafka e Debezium (Prioridade 14 - Avançada)

* **O que é?**  
  Kafka é uma plataforma de mensageria distribuída em tempo real, e o Debezium é uma ferramenta de captura de alterações em bancos de dados (*Change Data Capture - CDC*).
* **Para que serve?**  
  Transmitir dados de eventos e alterações de bancos de dados em tempo real, sem causar impacto na performance dos sistemas de origem.
* **Por que devo aprendê-lo para esta profissão?**  
  Necessário para arquiteturas avançadas que exigem tomada de decisão instantânea (ex: detecção de fraudes, sistemas de recomendação em tempo real).
* **O que dominar / Critério de Conclusão:**
  - Conceito de Tópicos, Produtores, Consumidores e Partições no Kafka.
  - Configuração do Debezium para leitura de logs de transação (CDC).
  - Processamento contínuo de eventos.

---

### Objetivo 15 - Observabilidade e Plataforma: Kubernetes, Prometheus e Grafana (Prioridade 15 - Avançada)

* **O que é?**  
  Kubernetes orquestra containers em escala; Prometheus coleta métricas de sistemas; Grafana exibe painéis visuais de monitoramento.
* **Para que serve?**  
  Garantir a saúde, performance, disponibilidade e métricas computacionais (CPU, memória, falhas) de toda a plataforma de dados.
* **Por que devo aprendê-lo para esta profissão?**  
  Permite operar e sustentar ecossistemas de Big Data corporativos complexos e resilientes em larga escala.
* **O que dominar / Critério de Conclusão:**
  - Execução de workloads Spark dentro do Kubernetes.
  - Coleta de métricas de serviços de dados com Prometheus.
  - Criação de dashboards de alertas de falhas e consumo de recursos no Grafana.
