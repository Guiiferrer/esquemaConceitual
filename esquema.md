erDiagram
    CLIENTE ||--o{ VEICULO : possui
    VEICULO ||--o{ ORDEM_SERVICO : gera
    EQUIPE ||--o{ MECANICO : composta_por
    EQUIPE ||--o{ ORDEM_SERVICO : executa
    ORDEM_SERVICO ||--|{ ITEM_SERVICO : contem
    ORDEM_SERVICO ||--|{ ITEM_PECA : contem
    SERVICO ||--o{ ITEM_SERVICO : definido_em
    PECA ||--o{ ITEM_PECA : definida_em

    CLIENTE {
        int id_cliente PK
        string nome
        string cpf_cnpj
        string telefone
        string endereco
    }

    VEICULO {
        int id_veiculo PK
        string placa
        string modelo
        string marca
        int ano
        int id_cliente FK
    }

    EQUIPE {
        int id_equipe PK
        string nome_equipe
    }

    MECANICO {
        int codigo_mecanico PK
        string nome
        string endereco
        string especialidade
        int id_equipe FK
    }

    ORDEM_SERVICO {
        int numero_os PK
        date data_emissao
        date data_conclusao_esperada
        float valor_total
        string status
        date data_autorizacao
        int id_veiculo FK
        int id_equipe FK
    }

    SERVICO {
        int id_servico PK
        string descricao
        float valor_mao_de_obra
    }

    PECA {
        int id_peca PK
        string codigo_peca
        string descricao
        float valor_unitario
    }

    ITEM_SERVICO {
        int id_item_servico PK
        int numero_os FK
        int id_servico FK
        int quantidade
        float valor_cobrado
    }

    ITEM_PECA {
        int id_item_peca PK
        int numero_os FK
        int id_peca FK
        int quantidade
        float valor_cobrado
    }
