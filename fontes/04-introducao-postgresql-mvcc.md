# Introdução ao PostgreSQL e MVCC

O PostgreSQL é um banco de dados relacional objeto-relacional de código aberto extremamente robusto. Um de seus principais diferenciais de arquitetura é o **MVCC (Multi-Version Concurrency Control)**.

## O que é o MVCC?
O MVCC permite que múltiplos leitores e escritores acessem a mesma tabela simultaneamente sem travar uns aos outros. 
- Quando um registro é atualizado, o PostgreSQL não altera o registro original no disco. Em vez disso, ele marca o registro antigo como excluído (atualizando o campo de sistema `xmax`) e insere uma nova versão do registro (com `xmin` correspondente à transação atual).
- Isso elimina a necessidade de travas de leitura (*read locks*), garantindo alta performance em sistemas concorrentes.

## Processo de Vacuuming
Como novas versões são inseridas a cada atualização, dados antigos "mortos" (conhecidos como *dead tuples*) acumulam-se nas tabelas. O processo de **VACUUM** limpa essas tuplas mortas, liberando espaço em disco e atualizando as estatísticas de execução do otimizador de consultas.
