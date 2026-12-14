# Guia de Estudo: Engenharia de Dados, Arquiteturas Analíticas e SQL Avançado

> Material gerado automaticamente pelo **Estúdio do Gemini Notebook (NotebookLM)** a partir das **15 fontes curadas** do notebook *Segundo Cérebro - Roadmap de Engenharia de Dados*.

Este guia de estudo estabelece uma síntese estruturada dos conceitos, arquiteturas e práticas fundamentais da Engenharia de Dados moderna. O conteúdo abrange desde os fundamentos de consulta e programação até o desenvolvimento de repositórios analíticos em nuvem, orquestração de workflows e otimização de mecanismos de banco de dados. O objetivo deste material é fornecer um panorama analítico rigoroso que sirva de suporte para a formação técnica, revisão de conceitos e preparação para desafios práticos e avaliações no campo de dados.

---

## Fundamentos de Linguagens e Classificações do SQL

O SQL (*Structured Query Language*) constitui a linguagem padrão universal para consulta, estruturação e manipulação de bancos de dados relacionais e analíticos. Para um gerenciamento adequado dos sistemas de dados, as instruções SQL são categorizadas em quatro subgrupos principais, cada qual com escopo bem definido:

* **DDL (*Data Definition Language*):** Responsável por definir, alterar e gerenciar a estrutura física e lógica dos objetos do banco de dados (como tabelas, esquemas e visualizações). Seus principais comandos são `CREATE` (criação de objetos), `ALTER` (modificação de estruturas existentes) e `DROP` (exclusão de objetos). Os comandos DDL não retornam linhas de dados, mas mensagens de confirmação estrutural.
* **DML (*Data Manipulation Language*):** Atua diretamente sobre o conteúdo dos dados salvos nas estruturas previamente criadas. Compreende os comandos `INSERT` (inserção de novos registros), `UPDATE` (modificação de registros existentes) e `DELETE` (remoção de registros).
* **DCL (*Data Control Language*):** Focada na segurança e na política de controle de acesso aos objetos do banco. Utiliza os comandos `GRANT` (concessão de privilégios e permissões), `REVOKE` (revogação de permissões anteriormente concedidas) e `DENY` (negação explícita de acesso).
* **DQL (*Data Query Language*):** Destinada exclusivamente à consulta, filtragem e recuperação de dados armazenados. O comando central é o `SELECT`, que processa a busca em memória e retorna o resultado formatado sem alterar a estrutura ou os dados persistidos no banco.

Além das classificações estruturais, a escrita profissional de SQL exige o domínio de junções operacionais. Junções como `INNER JOIN` (interseção exata entre tabelas), `LEFT JOIN` (retorno de todas as linhas da tabela à esquerda e correspondentes da direita), `RIGHT JOIN` e `FULL OUTER JOIN` são vitais. Para cenários de negócios onde se deseja identificar registros sem correspondência (por exemplo, clientes cadastrados que nunca realizaram compras), utiliza-se o **Anti-Join**, construído por meio de um `LEFT JOIN` filtrado pela ausência da chave primária da tabela à direita (`WHERE tabela_direita.id IS NULL`).

Para transformações avançadas, empregam-se agregações com `GROUP BY` e filtros pós-agregação via `HAVING`, além de CTEs (*Common Table Expressions*), declaradas com a cláusula `WITH`. As CTEs permitem dividir consultas analíticas complexas em blocos temporários modulares e legíveis.

---

## Funções de Janela e Mecanismos Internos de Banco de Dados (MVCC)

As Funções de Janela (*Window Functions*) realizam cálculos agregados ou analíticos sobre um subconjunto de linhas (*window*) relacionado à linha atual, preservando a identidade de cada registro individual na saída final (diferente do `GROUP BY`, que colapsa as linhas em resumos). A sintaxe utiliza a instrução `OVER()`, combinada opcionalmente com `PARTITION BY` (para subdividir o conjunto de dados) e `ORDER BY` (para definir a sequência de cálculo).

As principais funções analíticas de janela incluem:

* **`ROW_NUMBER()`:** Atribui um número sequencial único para cada linha dentro da partição, respeitando a ordenação especificada.
* **`RANK()`:** Atribui a mesma classificação para valores idênticos. Caso ocorram empates na posição, os números seguintes da sequência são saltados (por exemplo: 1, 2, 2, 4).
* **`DENSE_RANK()`:** Funciona de forma similar ao `RANK()`, porém não salta nenhuma posição numérica em caso de empates (por exemplo: 1, 2, 2, 3).
* **`NTILE(n)`:** Divide as linhas da partição em um número determinado de baldes (*buckets*), permitindo calcular percentis, quartis ou quintis.
* **`LAG()` e `LEAD()`:** Permitem acessar valores de linhas anteriores (`LAG`) ou posteriores (`LEAD`) em relação à linha atual sem a necessidade de auto-junções (*self-joins*), facilitando a comparação de variações temporais ou comportamentais.

No âmbito de arquitetura de armazenamento, bancos relacionais avançados como o PostgreSQL utilizam o mecanismo **MVCC (*Multi-Version Concurrency Control*)**. Em vez de aplicar travas de leitura (*read locks*) durante as transações — o que prejudicaria a concorrência —, o PostgreSQL gera uma nova versão da tupla no disco a cada alteração (`UPDATE`). A tupla antiga é mantida e marcada como inativa por meio do campo de sistema `xmax`, enquanto a nova versão recebe a marcação da transação atual no campo `xmin`.

Esse acúmulo de tuplas inativas gera registros defasados (*dead tuples*). Para sanar o desperdício de espaço e manter a eficiência das consultas, o banco executa o processo de **`VACUUM`**, que limpa as tuplas mortas, libera espaço físico em disco e atualiza as estatísticas do otimizador de consultas.

---

## Modelagem Dimensional e Arquiteturas Analíticas

A organização dos dados para análise de negócios (*Business Intelligence*) segue princípios específicos de design. A metodologia de Ralph Kimball padronizou o **Esquema Estrela (*Star Schema*)**, composto por duas estruturas centrais:

* **Tabelas Fato:** Concentram os eventos de negócios e métricas numéricas quantitativas (que podem ser aditivas, semi-aditivas ou não aditivas). Possuem granularidade bem definida e contêm chaves estrangeiras que apontam para as dimensões.
* **Tabelas Dimensão:** Armazenam o contexto descritivo e textual das análises (como clientes, produtos e localidades). Utilizam chaves substitutas (*surrogate keys*) para gerenciar alterações ao longo do tempo através de técnicas de Dimensões de Alteração Lenta (*Slowly Changing Dimensions - SCD*, Tipos 0 a 7).

Na evolução das plataformas analíticas corporativas, distinguem-se três arquiteturas fundamentais:

| Característica | Data Warehouse Tradicional | Data Lake | Data Lakehouse |
| :--- | :--- | :--- | :--- |
| **Armazenamento e Computação** | Acoplados no mesmo sistema relacional | Separados (armazenamento em nuvem + clusters) | Separados (armazenamento de objetos + motores distribuídos) |
| **Abordagem de Estruturação** | *Top-Down* (estruturar antes de ingerir e analisar) | *Bottom-Up* (ingerir tudo bruto, analisar e estruturar depois) | Híbrida (base flexível em nuvem com governança estruturada) |
| **Formatos de Dados** | Dados totalmente estruturados em esquemas fixos | Estruturados, semiestruturados (JSON, CSV) e não estruturados | Formatos de arquivos abertos (Parquet) gerenciados por camada de software |
| **Suporte Transacional** | Transações ACID nativas em tabelas relacionais | Sem suporte nativo a transações pontuais ou mutações | Transações ACID nativas via logs JSON (Delta Lake, Iceberg, Hudi) |
| **Recursos Avançados** | Consultas rápidas em tabelas tratadas | Armazenamento de baixo custo em massa | *Time Travel*, *Schema Enforcement*, `UPDATE`/`DELETE`/`MERGE` pontuais |

O formato de arquivo **Parquet** é um elemento-chave do Data Lake, sendo estruturado de forma colunar e altamente compactado. O **Data Lakehouse** evolui esse conceito ao implementar uma camada de software (como o Delta Lake) sobre os arquivos Parquet. Essa camada grava logs de transação em arquivos JSON dentro da pasta `_delta_log`, registrando todas as operações de escrita, substituição ou exclusão. Isso permite realizar alterações pontuais sem a necessidade de reprocessar a tabela inteira e assegura as propriedades ACID (Atomicidade, Consistência, Isolamento e Durabilidade).

---

## Arquitetura Medalhão e Processamento por Camadas

A organização prática dos dados em um Data Lakehouse é estruturada através da **Arquitetura Medalhão**, dividida em três camadas progressivas de qualidade e refinamento:

```text
[Fontes de Dados] ──> [Camada Bronze (Raw)] ──> [Camada Prata (Silver)] ──> [Camada Ouro (Gold)] ──> [Consumo: BI / ML]
```

* **Camada Bronze (*Raw*):** Armazena os dados brutos exatamente como foram extraídos dos sistemas de origem (*as-is*). Preserva formatos originais (CSV, JSON, XML) ou os converte diretamente para Parquet/Delta sem aplicar limpezas. Inclui metadados de carga (data de ingestão, ID do processo) para garantir a linhagem dos dados, auditabilidade e a capacidade de reprocessamento sem a necessidade de consultar novamente a fonte.
* **Camada Prata (*Silver*):** Aplica a limpeza "suficiente" (*just-enough*) e a padronização dos dados. Os registros são filtrados, desduplicados, tipados corretamente e consolidados em uma visão corporativa unificada (*Enterprise View*). Costuma adotar modelos relacionais normalizados (3ª Forma Normal) ou abordagens como *Data Vault*.
* **Camada Ouro (*Gold*):** Contém os dados prontos para consumo final pelas equipes de negócios, ferramentas de relatórios (Power BI, Looker Studio) e modelos de Aprendizado de Máquina (*Machine Learning*). Os dados chegam a esta camada totalmente transformados, agregados por métricas de negócios e estruturados em modelos dimensionais (Esquema Estrela de Kimball) ou datamarts específicos.

---

## Orquestração de Workflows no Apache Airflow

O Apache Airflow é a ferramenta padrão de mercado para agendamento, orquestração e monitoramento programático de pipelines de dados baseados em código Python. O conceito central do Airflow é a **DAG (*Directed Acyclic Graph*)**, uma estrutura conceitual que encadeia tarefas (*Tasks*) garantindo que não existam dependências circulares.

Uma DAG é declarada primariamente de três formas:

1. **Usando o gerenciador de contexto `with DAG(...)`:** adiciona implicitamente todos os operadores definidos no seu bloco.
2. **Usando o construtor padrão da classe `DAG`:** exige passar a instância da DAG explicitamente em cada operador (`dag=my_dag`).
3. **Usando o decorador `@dag`:** transforma uma função Python em um gerador de DAG.

As dependências entre tarefas são estabelecidas usando os operadores de bits `>>` (definir a jusante / *downstream*) e `<<` (definir a montante / *upstream*), ou pelos métodos `set_downstream()` e `set_upstream()`. Para estruturas complexas, utilizam-se funções auxiliares como `chain()` (para encadeamento linear ou pareado) e `cross_downstream()` (para dependências cruzadas entre listas de tarefas).

No fluxo de controle de uma DAG, os comportamentos de execução são ajustados por componentes específicos:

* **`@task.branch`:** Permite selecionar dinamicamente qual caminho de tarefas seguir com base no retorno de uma função Python, ignorando os ramos não selecionados.
* **`LatestOnlyOperator`:** Ignora a execução de tarefas a jusante em corridas agendadas passadas (como em operações de *backfill* retroativas), garantindo que a tarefa rode apenas no intervalo de tempo mais recente.
* **Regras de Disparo (*Trigger Rules*):** Definem quando uma tarefa deve ser executada. Por padrão, adota-se o `all_success` (todas as tarefas ancestrais diretas devem ter sido concluídas com sucesso). Outras regras incluem `all_failed`, `all_done`, `one_success` e `none_failed_min_one_success` (usada frequentemente após operações de ramificação para evitar o pular em cascata de tarefas de junção).

---

## Habilidades Profissionais e Trilha de Evolução do Engenheiro de Dados

A função do **Engenheiro de Dados** contrasta com a do **Analista de Dados**. Enquanto o Analista atua na ponta final — focando na apresentação visual, criação de dashboards e relatórios operacionais em ferramentas de BI para extrair insights —, o Engenheiro atua na infraestrutura dos bastidores. Suas responsabilidades abrangem a construção dos pipelines de ingestão, o tratamento de grandes volumes de dados, o design de arquiteturas de armazenamento e a garantia de disponibilidade dos dados limpos para consumo.

A evolução profissional na carreira de Engenharia de Dados organiza-se em etapas incrementais de prioridade de mercado:

* **Fase 1: Fundamentos Essenciais (Nível Júnior):** Foco absoluto no domínio de SQL avançado (junções, agregações, CTEs, Window Functions), programação funcional e orientada a objetos em Python (manipulação de arquivos CSV/JSON, bibliotecas `pandas` e `requests`), versionamento de código com Git/GitHub e conteinerização de ambientes de testes locais com Docker e `docker-compose`. No âmbito comportamental, busca-se proatividade no estudo contínuo, leitura crítica de modelos analíticos relacionais e escuta ativa de profissionais sêniores.
* **Fase 2: Orquestração e Transformação (Júnior Avançado / Pleno):** Automação de pipelines com Apache Airflow, transformação modular e governada com dbt (*data build tool*), e aplicação de modelagem dimensional analítica (Kimball, Tabelas Fato e Dimensão).
* **Fase 3: Computação em Nuvem e Big Data (Nível Pleno):** Armazenamento em nuvem e Data Warehouses gerenciados (AWS S3, BigQuery, Snowflake), processamento distribuído de grandes volumes de dados com Apache Spark e PySpark, e adoção de plataformas gerenciadas como Databricks e Delta Lake.
* **Fase 4: Infraestrutura, Qualidade e CI/CD (Pleno Avançado):** Provisionamento declarativo de infraestrutura em nuvem como código (*IaC*) via Terraform, automação de testes e implantação contínua com GitHub Actions (*CI/CD*), e validação de regras de qualidade de dados com a ferramenta Great Expectations.
* **Fase 5: Processamento em Tempo Real e Observabilidade (Nível Sênior):** Arquiteturas de streaming de dados orientadas a eventos e captura de alterações em bancos (*CDC*) com Apache Kafka e Debezium, além de orquestração de infraestrutura em larga escala com Kubernetes e monitoramento de saúde de sistemas com Prometheus e Grafana.

---

## Questionário de Respostas Curtas

1. Quais são as quatro classificações fundamentais dos comandos SQL (DDL, DML, DCL e DQL) e qual é a função primordial de cada uma no gerenciamento de um banco de dados?
2. Como funciona o mecanismo de controle de concorrência multiversão (MVCC) no PostgreSQL e qual é a importância do processo de `VACUUM` nesse contexto?
3. Quais são as diferenças de comportamento entre as Window Functions `ROW_NUMBER()`, `RANK()` e `DENSE_RANK()` no processamento de registros em SQL?
4. Em modelagem dimensional segundo a metodologia de Ralph Kimball, qual é a distinção estrutural e funcional entre Tabelas Fato e Tabelas Dimensão?
5. Quais são as características centrais que diferenciam uma arquitetura tradicional de Data Lake de uma arquitetura Data Lakehouse?
6. Como se estruturam as camadas Bronze, Prata (*Silver*) e Ouro (*Gold*) na Arquitetura Medalhão e qual é o nível de tratamento aplicado aos dados em cada uma delas?
7. No Apache Airflow, quais são as três maneiras de declarar uma DAG e como são estabelecidas as dependências entre as tarefas dentro de um fluxo de trabalho?
8. Qual é a utilidade do operador `LatestOnlyOperator` e como as *Trigger Rules* (como `all_success` e `none_failed_min_one_success`) influenciam a execução de tarefas a jusante no Airflow?
9. Na visão do mercado de trabalho e de lideranças de dados, quais são as diferenças fundamentais entre o escopo de atuação de um Analista de Dados e o de um Engenheiro de Dados?
10. Como se dividem as fases do roadmap de aprendizado para um Engenheiro de Dados, evoluindo das habilidades essenciais de nível Júnior até o nível Sênior?

---

## Gabarito e Chave de Respostas

1. **Classificações dos Comandos SQL:** A DDL (*Data Definition Language*) altera as estruturas físicas e objetos do banco por meio de comandos como `CREATE`, `ALTER` e `DROP`, enquanto a DML (*Data Manipulation Language*) manipula os registros internos utilizando `INSERT`, `UPDATE` e `DELETE`. A DCL (*Data Control Language*) estabelece políticas de segurança e acesso através dos comandos `GRANT`, `REVOKE` e `DENY`, ao passo que a DQL (*Data Query Language*) executa consultas e leituras de dados exclusivamente pelo comando `SELECT`.
2. **Mecanismo MVCC e Processo de VACUUM:** O MVCC permite leituras e escritas simultâneas no PostgreSQL sem travamentos de leitura (*read locks*), gerando novas versões de tuplas no disco marcadas pelos campos de sistema `xmin` e `xmax` a cada alteração em vez de sobrescrever o registro original. Como as versões antigas permanecem inativas como tuplas mortas (*dead tuples*), o processo de `VACUUM` limpa esses registros mortos, recupera o espaço físico em disco e atualiza as estatísticas do otimizador de consultas.
3. **Diferenças entre Funções de Janela SQL:** A função `ROW_NUMBER()` atribui um número ordinal sequencial único para cada linha de uma partição, ignorando empates na ordenação. A função `RANK()` atribui a mesma classificação para linhas com valores idênticos, mas salta as posições numéricas equivalentes na sequência a seguir, enquanto o `DENSE_RANK()` atribui a mesma classificação aos empates sem saltar nenhuma posição numérica contínua.
4. **Tabelas Fato e Dimensão na Modelagem Dimensional:** As Tabelas Fato armazenam métricas quantitativas mensuráveis e eventos de negócios, podendo conter fatos aditivos, semi-aditivos ou não aditivos vinculados a chaves estrangeiras. As Tabelas Dimensão contêm o contexto descritivo e textual referente aos eventos (como clientes, produtos e tempo), organizando atributos detalhados e empregando chaves substitutas (*surrogate keys*) para gerenciar dimensões de alteração lenta (SCD).
5. **Comparação entre Data Lake e Data Lakehouse:** O Data Lake armazena grandes volumes de arquivos brutos em formatos heterogêneos em sistemas de armazenamento em nuvem com separação de computação, mas não possui suporte nativo a transações pontuais ou atualizações. O Data Lakehouse adiciona uma camada de software e logs de transação em JSON (como o Delta Lake) sobre os arquivos Parquet, viabilizando transações ACID, execução de comandos `UPDATE`, `DELETE` e `MERGE`, além de suporte a *time travel* e imposição de esquema (*schema enforcement*).
6. **Camadas da Arquitetura Medalhão:** A camada Bronze ingere os dados brutos no formato original de origem (*as-is*) acompanhados de metadados de carga para garantir auditoria, rastreabilidade e reprocessamento. A camada Prata aplica limpezas e padronizações mínimas (*just-enough*) para criar uma visão corporativa unificada e desduplicada em estruturas relacionais ou Data Vault. Por fim, a camada Ouro aplica regras de negócio complexas, métricas agregadas e modelagem dimensional pronta para consumo por relatórios de BI e modelos de aprendizado de máquina.
7. **Declaração e Dependências de DAGs no Airflow:** Uma DAG no Airflow pode ser declarada por gerenciador de contexto `with DAG(...)`, por construtor padrão da classe `DAG`, ou através do decorador `@dag` aplicado sobre uma função Python. As dependências entre as tarefas são configuradas primariamente pelos operadores de bits `>>` e `<<`, por métodos explícitos como `set_downstream()` e `set_upstream()`, ou por funções auxiliares como `chain()` e `cross_downstream()`.
8. **LatestOnlyOperator e Trigger Rules no Airflow:** O `LatestOnlyOperator` ignora as tarefas localizadas a jusante caso a execução atual da DAG não corresponda ao intervalo de tempo mais recente (evitando execuções desnecessárias durante o *backfill*). A regra de disparo padrão `all_success` exige que todas as tarefas ancestrais diretas tenham sido concluídas com sucesso para executar a tarefa atual, enquanto a regra `none_failed_min_one_success` permite a execução caso nenhuma tarefa ancestral tenha falhado e ao menos uma tenha sido concluída com sucesso.
9. **Escopo entre Analistas e Engenheiros de Dados:** O Analista de Dados foca na etapa final da cadeia analítica, transformando dados já tratados em relatórios gráficos, dashboards interativos em ferramentas como Power BI e Looker Studio, e análises estratégicas de negócios. O Engenheiro de Dados atua na infraestrutura estrutural, desenvolvendo e mantendo pipelines de ingestão, rotinas de transformação complexas, governança de armazenamento e pipelines de dados automatizados para disponibilizar os dados limpos ao analista.
10. **Fases do Roadmap de Engenharia de Dados:** A fase inicial de nível Júnior foca no domínio de SQL avançado, linguagem Python, versionamento com Git/GitHub e conteinerização de serviços com Docker. A progressão para o nível Pleno incorpora orquestração com Airflow, transformação com dbt, modelagem Kimball, Data Warehouses e plataformas de Big Data na nuvem (Spark, Databricks, Delta Lake). O nível Sênior adiciona Infraestrutura como Código com Terraform, integração contínua (CI/CD), observabilidade com Kubernetes/Prometheus/Grafana e processamento de streaming em tempo real com Kafka e Debezium.

---

## Questões Dissertativas de Síntese

1. Analise como a evolução dos paradigmas de armazenamento de dados — do Data Warehouse tradicional ao Data Lake e, posteriormente, ao Data Lakehouse — impactou a separação entre recursos computacionais e de armazenamento, e discuta de que maneira a inclusão de transações ACID em formatos de arquivos abertos transformou o desenvolvimento de pipelines de dados.
2. Discuta o papel do Apache Airflow na orquestração de fluxos de dados modernos, detalhando como os mecanismos de controle de fluxo (como operações de ramificação via `@task.branch`, *Trigger Rules* e agrupamentos por *TaskGroups*) devem ser projetados para garantir resiliência, idempotência e prevenção de dependências cíclicas em fluxos complexos.
3. Compare a abordagem de transformação ELT (*Extract, Load, Transform*) adotada em arquiteturas modernas de Data Lakehouse e ferramentas como o dbt com o processo tradicional de ETL (*Extract, Transform, Load*), avaliando as implicações arquiteturais de se postergar as transformações complexas e regras de negócio para a camada Ouro da Arquitetura Medalhão.
4. Avalie o impacto da implementação do controle de concorrência por multiversão (MVCC) em bancos de dados relacionais como o PostgreSQL, explicando de que modo a gravação de novas versões de tuplas afeta a performance de leitura e escrita do sistema e justificando a necessidade operacional de rotinas de manutenção periódica como o `VACUUM`.
5. Sintetize o conjunto de competências técnicas e comportamentais necessárias para a evolução profissional em Engenharia de Dados — desde o domínio inicial de SQL e Python até o uso de plataformas distribuídas e streaming —, destacando por que a compreensão aprofundada das regras de negócio organizacionais permanece sendo um diferencial humano indispensável frente à automação de código por inteligência artificial.

---

## Glossário Abrangente de Termos-Chave

* **Airflow (Apache Airflow):** Ferramenta de código aberto baseada em código Python utilizada para agendar, orquestrar, encadear e monitorar programaticamente fluxos de trabalho e pipelines de dados complexos através de DAGs.
* **Anti-Join:** Técnica de consulta SQL criada a partir de um `LEFT JOIN` combinado com um filtro `WHERE` que busca por valores nulos na chave primária da tabela à direita, permitindo identificar registros presentes na tabela à esquerda que não possuem correspondência na direita.
* **Arquitetura Medalhão (*Medallion Architecture*):** Padrão de design para Data Lakehouses que organiza a movimentação dos dados em três camadas progressivas de qualidade e tratamento: Bronze (dados brutos *as-is*), Prata (dados limpos e padronizados) e Ouro (dados agregados para negócios).
* **CI/CD (*Continuous Integration / Continuous Delivery*):** Conjunto de práticas e ferramentas de automação (como GitHub Actions) focado em executar testes contínuos de código e implantar alterações de pipelines de forma padronizada e automática nos ambientes de produção.
* **CTE (*Common Table Expression*):** Cláusula SQL iniciada pela instrução `WITH` que permite definir um conjunto de resultados temporário e nomeado, simplificando a escrita e a manutenção de consultas analíticas complexas através da modularização.
* **Data Lake:** Repositório de armazenamento centralizado em nuvem projetado para guardar grandes volumes de dados em seu formato bruto (estruturados, semiestruturados ou não estruturados), caracterizado pelo baixo custo e pela separação entre armazenamento e processamento.
* **Data Lakehouse:** Arquitetura de dados moderna que combina a flexibilidade, a diversidade de formatos e o baixo custo do Data Lake com os recursos de governança, propriedades ACID e alto desempenho de leitura do Data Warehouse tradicional.
* **Data Warehouse:** Banco de dados relacional especializado em suporte à decisão e *Business Intelligence*, caracterizado por possuir armazenamento e processamento acoplados e exigir a definição prévia de esquemas fixos antes da escrita (*schema-on-write*).
* **dbt (*data build tool*):** Ferramenta voltada para a etapa de transformação em arquiteturas ELT, permitindo construir modelos de dados dentro do Data Warehouse usando SQL modular, adicionando testes automatizados e gerando documentação com gráfico de linhagem.
* **DCL (*Data Control Language*):** Subconjunto de comandos SQL (como `GRANT`, `REVOKE` e `DENY`) responsável pelo gerenciamento de permissões, políticas de segurança e controle de acesso dos usuários aos objetos do banco de dados.
* **DDL (*Data Definition Language*):** Subconjunto de comandos SQL (como `CREATE`, `ALTER` e `DROP`) utilizado para criar, alterar a estrutura ou remover objetos do banco de dados (como tabelas e esquemas).
* **Delta Lake:** Camada de armazenamento open-source criada sobre arquivos Parquet que grava logs de transações em arquivos JSON (na pasta `_delta_log`), viabilizando propriedades ACID, controle de versão (*time travel*) e mutações pontuais (`UPDATE`, `DELETE`, `MERGE`) em Data Lakehouses.
* **DML (*Data Manipulation Language*):** Subconjunto de comandos SQL (como `INSERT`, `UPDATE` e `DELETE`) dedicado à manipulação, modificação, inclusão e remoção dos registros e dados reais dentro das tabelas.
* **DQL (*Data Query Language*):** Subconjunto da linguagem SQL focado exclusivamente na consulta e recuperação de dados armazenados no banco, representado primariamente pelo comando `SELECT`.
* **Esquema Estrela (*Star Schema*):** Metodologia de modelagem dimensional idealizada por Ralph Kimball para ambientes analíticos, composta por uma tabela fato central concentrando métricas numericamente mensuráveis cercada por tabelas dimensão desnormalizadas com contextos descritivos.
* **Kafka (Apache Kafka):** Plataforma distribuída de mensageria e processamento de eventos em tempo real, utilizada em arquiteturas de streaming de alta velocidade e baixo tempo de resposta.
* **MVCC (*Multi-Version Concurrency Control*):** Mecanismo de arquitetura de banco de dados (como o PostgreSQL) que garante o controle de concorrência e consistência ao gravar novas versões de tuplas a cada alteração, eliminando a necessidade de travas de leitura (*read locks*).
* **Parquet:** Formato aberto de armazenamento de arquivos estruturado de forma colunar e altamente compactado, otimizado para a execução de consultas analíticas sobre grandes volumes de dados.
* **Spark (Apache Spark / PySpark):** Motor de computação distribuída em memória RAM utilizado para o processamento de Big Data em larga escala, acessível em linguagem Python por meio da biblioteca PySpark.
* **Tabela Dimensão:** Estrutura de banco analítico responsável por armazenar atributos contextuais, descritivos e textuais que envolvem um evento de negócio (como dados de clientes, produtos ou datas), oferecendo os filtros e agrupamentos das consultas.
* **Tabela Fato:** Estrutura central de um modelo dimensional composta por chaves estrangeiras vinculadas às dimensões e por métricas quantitativas e numéricas mensuráveis associadas a um evento de negócio.
* **VACUUM:** Processo interno de manutenção preventiva e de limpeza do PostgreSQL que remove registros inativos (*dead tuples*) resultantes de atualizações do MVCC, liberando espaço físico em disco e atualizando estatísticas do otimizador.
* **Window Functions (Funções de Janela):** Recursos analíticos do SQL (como `ROW_NUMBER`, `RANK`, `LAG` e `LEAD`) que executam cálculos sobre um subconjunto de linhas definido pela cláusula `OVER()`, mantendo a identidade individual de cada registro do resultado final.
