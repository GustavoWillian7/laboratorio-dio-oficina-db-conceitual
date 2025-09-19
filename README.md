# 📌 Projeto Conceitual - Oficina Mecânica

## 📝 Descrição da Narrativa

O objetivo deste projeto é modelar um sistema de controle e gerenciamento de execução de ordens de serviço (OS) em uma oficina mecânica.

-   Clientes levam veículos à oficina mecânica para consertos ou revisões periódicas.
-   Cada veículo é designado a uma equipe de mecânicos, que identifica os serviços a serem executados e gera uma Ordem de Serviço (OS) com data de entrega.
-   O valor de cada serviço é calculado a partir de uma tabela de referência de mão de obra.
-   O valor de peças utilizadas também compõe a OS.
-   O cliente deve autorizar a execução dos serviços.
-   A equipe responsável também executa os serviços.
-   Cada mecânico possui: código, nome, endereço e especialidade.
-   Cada OS possui: número, data de emissão, valor, status e data de conclusão.
-   Uma OS pode conter vários serviços, e um mesmo serviço pode estar em várias OS.
-   Uma OS pode incluir várias peças, e uma peça pode estar presente em várias OS.

## 🛠️ Modelo Conceitual

### Entidades

-   **Cliente**: código, nome, endereço, telefone.
-   **Veículo**: placa, modelo, ano, cliente (FK).
-   **Mecânico**: código, nome, endereço, especialidade.
-   **Equipe**: código, nome.
-   **Serviço**: código, descrição, valor de referência.
-   **Peça**: código, descrição, valor.
-   **Ordem de Serviço (OS)**: número, data_emissao, valor_total, status, data_conclusão, veículo (FK), equipe (FK).

### Relacionamentos

-   **Cliente** `1:N` **Veículo** (possui)
-   **Veículo** `1:N` **Ordem de Serviço** (gera)
-   **Ordem de Serviço** `N:1` **Equipe** (é atribuída a)
-   **Equipe** `N:M` **Mecânicos** (é composta por)
-   **Ordem de Serviço** `N:M` **Serviços** (inclui)
-   **Ordem de Serviço** `N:M` **Peças** (utiliza)

## 🖼️ Modelagem

```mermaid
erDiagram
    CLIENTE ||--o{ VEICULO : "possui"
    VEICULO ||--o{ ORDEM_SERVICO : "gera"
    ORDEM_SERVICO }o--|| EQUIPE : "é atribuída a"
    EQUIPE }o--o{ MECANICO : "é composta por"
    ORDEM_SERVICO }o--o{ SERVICO : "inclui"
    ORDEM_SERVICO }o--o{ PECA : "utiliza"

    CLIENTE {
        int id_cliente PK
        string nome
        string endereco
        string telefone
    }

    VEICULO {
        string placa PK
        string modelo
        int ano
        int id_cliente FK "referencia cliente"
    }

    MECANICO {
        int id_mecanico PK
        string nome
        string endereco
        string especialidade
    }

    EQUIPE {
        int id_equipe PK
        string nome
    }

    ORDEM_SERVICO {
        int numero PK
        date data_emissao
        float valor_total
        string status
        date data_conclusao
        string placa FK "referencia veículo"
        int id_equipe FK "referencia equipe"
    }

    SERVICO {
        int id_servico PK
        string descricao
        float valor_ref
    }

    PECA {
        int id_peca PK
        string descricao
        float valor
    }
```
