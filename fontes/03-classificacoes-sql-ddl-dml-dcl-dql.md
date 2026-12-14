# Classificações do SQL (DDL, DML, DCL, DQL)

O SQL (Structured Query Language) é dividido em subgrupos de comandos, cada um com um escopo e propósito bem definidos no gerenciamento e consulta de bancos de dados.

---

## 1. DDL (Data Definition Language)
*Linguagem de Definição de Dados*

* **O que é e como funciona:** É o conjunto de comandos usados para definir, gerenciar e alterar a **estrutura** dos objetos do banco de dados (como tabelas, esquemas e visualizações), e não os dados em si. Comandos DDL não retornam dados como resultado, mas sim uma mensagem do banco confirmando se a alteração estrutural foi bem-sucedida.
* **Principais comandos:** `CREATE` (criar), `ALTER` (modificar a estrutura existente) e `DROP` (excluir o objeto).

> [!TIP] **Cenário Prático (DDL)**
> Você está iniciando um novo banco de dados e precisa criar uma tabela vazia chamada `clientes` para organizar informações (`CREATE TABLE`). Tempos depois, percebe que uma tabela antiga de `logs` não é mais necessária e decide excluí-la completamente para limpar o sistema (`DROP TABLE`).

---

## 2. DML (Data Manipulation Language)
*Linguagem de Manipulação de Dados*

* **O que é e como funciona:** Uma vez que a estrutura do banco foi definida pela DDL, a DML entra em ação para adicionar, alterar ou excluir os **dados reais** (os registros e linhas) que vivem dentro dessas estruturas.
* **Principais comandos:** `INSERT` (inserir), `UPDATE` (atualizar) e `DELETE` (remover registros).

> [!NOTE] **Cenário Prático (DML)**
> Um novo usuário faz um cadastro no seu site e você precisa adicionar essas informações na tabela (`INSERT`). No mês seguinte, ele muda de endereço e você precisa atualizar esse registro (`UPDATE`). Caso ele solicite o cancelamento da conta, você usa a DML para apagar os dados dele da tabela (`DELETE`).

---

## 3. DCL (Data Control Language)
*Linguagem de Controle de Dados*

* **O que é e como funciona:** É a linguagem focada na **segurança e no controle de acesso** aos objetos e dados. Ela define políticas de permissão, garantindo que os usuários tenham acesso apenas ao que lhes é permitido.
* **Principais comandos:** `GRANT` (conceder permissões), `REVOKE` (remover permissões) e `DENY` (negar acesso).

> [!WARNING] **Cenário Prático (DCL)**
> Uma nova cientista de dados entra na sua equipe e precisa apenas ler dados para criar modelos; você utiliza o `GRANT SELECT` para dar a ela acesso de leitura ao banco. Se ela mudar de empresa no futuro, você imediatamente utiliza o comando `REVOKE` para remover o acesso, protegendo as informações confidenciais.

---

## 4. DQL (Data Query Language)
*Linguagem de Consulta de Dados*

* **O que é e como funciona:** É utilizada exclusivamente para **consultar, recuperar e fazer perguntas** aos dados armazenados no banco. Essa linguagem lê os dados, os processa na memória e entrega um resultado, sem modificar a estrutura ou o conteúdo das tabelas.
* **Principal comando:** `SELECT`.

> [!IMPORTANT] **Cenário Prático (DQL)**
> O seu diretor de negócios pede um relatório com o faturamento do último mês. Você utiliza o `SELECT` para buscar e ler esses dados específicos e retornar o resultado que responderá à pergunta do negócio, alimentando um painel (*dashboard*).

---

## 📊 Resumo Comparativo (Diferenças)

| Classificação | Foco de Atuação | Analogia Prática | Principais Comandos |
| :--- | :--- | :--- | :--- |
| **DDL** | O recipiente (estrutura) | Construir e alterar as gavetas de um armário | `CREATE`, `ALTER`, `DROP` |
| **DML** | O conteúdo (dados) | Colocar, alterar ou jogar fora papéis dentro das gavetas | `INSERT`, `UPDATE`, `DELETE` |
| **DQL** | A leitura (consulta) | Abrir a gaveta para ler o que está escrito no papel | `SELECT` |
| **DCL** | O controle (segurança) | O chaveiro que define quem tem permissão para abrir cada gaveta | `GRANT`, `REVOKE` |
