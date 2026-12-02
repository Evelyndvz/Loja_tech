# 🛒 TechStore (`loja_tech`) — Consultas SQL, Stored Procedures e Views no MySQL

Repositório desenvolvido para a disciplina de Banco de Dados, contendo a modelagem relacional do e-commerce fictício **TechStore (`loja_tech`)**, a resolução de desafios práticos de consultas SQL, a implementação de **Stored Procedures** e um estudo comparativo aplicado demonstrando cenários reais em que o uso de **Views** é mais adequado do que procedimentos armazenados.

---

## 📋 Índice

- [Arquitetura do Banco de Dados](#-arquitetura-do-banco-de-dados)
- [Estrutura do Repositório](#-estrutura-do-repositório)
- [Como Executar](#-como-executar)
- [Parte 1: Consultas SQL Básicas](#-parte-1-consultas-sql-básicas)
- [Parte 2: Stored Procedures Implementadas](#-parte-2-stored-procedures-implementadas)
- [Parte 3: Views vs. Stored Procedures (5 Exemplos Práticos)](#-parte-3-views-vs-stored-procedures-5-exemplos-práticos)
- [Referências Bibliográficas](#-referências-bibliográficas)

---

## 🗄️ Arquitetura do Banco de Dados

O banco de dados `loja_tech` foi criado utilizando codificação `utf8mb4` e collation `utf8mb4_0900_ai_ci`, estruturado em **6 tabelas relacionais** com integridade referencial garantida por chaves estrangeiras (`FOREIGN KEY`):

| Tabela | Descrição | Principais Restrições / Recursos |
| :--- | :--- | :--- |
| **`categorias`** | Agrupa os produtos da loja (Notebooks, Smartphones, Periféricos, etc.). | `PRIMARY KEY`, `DEFAULT TRUE` em `ativo` |
| **`produtos`** | Catálogo de itens à venda, preços, estoque atual e estoque mínimo. | `FOREIGN KEY (id_categoria)`, `ON UPDATE CURRENT_TIMESTAMP` |
| **`clientes`** | Cadastro de consumidores da TechStore. | `UNIQUE` em `email` e `cpf` |
| **`pedidos`** | Cabeçalho dos pedidos realizados pelos clientes. | `ENUM` para status (`pendente`, `processando`, `enviado`, `entregue`, `cancelado`) |
| **`itens_pedido`** | Detalhamento dos produtos pertencentes a cada pedido. | Coluna gerada (`GENERATED ALWAYS AS`) para `subtotal` |
| **`log_operacoes`** | Tabela de auditoria para registro de ações críticas no banco. | Captura automática de `CURRENT_USER()` e `CURRENT_TIMESTAMP` |

### Diagrama Entidade-Relacionamento (MER)

```mermaid
erDiagram
    categorias ||--o{ produtos : "possui"
    clientes ||--o{ pedidos : "realiza"
    pedidos ||--|{ itens_pedido : "contém"
    produtos ||--o{ itens_pedido : "está em"
