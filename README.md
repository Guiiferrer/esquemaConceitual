# Projeto Conceitual de Banco de Dados: Oficina Mecânica 🚗🔧

Este repositório contém o esquema conceitual (Modelo Entidade-Relacionamento) desenvolvido para o desafio de projeto da **DIO**. O objetivo é criar a modelagem de dados para um sistema de controle e gerenciamento de ordens de serviço (OS) em uma oficina mecânica.

## 📖 Narrativa do Projeto

O sistema deve gerenciar o fluxo de trabalho de uma oficina, onde:
* Clientes levam veículos para conserto ou revisão.
* Mecânicos trabalham em equipes e são responsáveis por avaliar e executar os serviços.
* Uma Ordem de Serviço (OS) é gerada contendo os serviços (mão-de-obra) e peças necessárias.
* O valor total é calculado e necessita da autorização do cliente.

## 🛠️ Esquema Conceitual

O modelo foi desenvolvido considerando as entidades principais, seus atributos e relacionamentos complexos (N:N) resolvidos através de entidades associativas.

### Entidades Identificadas

1.  **Cliente & Veículo:** Estrutura básica de cadastro. Um cliente pode ter múltiplos veículos.
2.  **Ordem de Serviço (OS):** Entidade central que liga o Veículo à Equipe responsável. Possui atributos de controle como `Status`, `Data_Emissao` e `Data_Conclusao`.
3.  **Equipe & Mecânico:**
    * Criou-se a entidade **Equipe** para respeitar a regra de negócio onde "uma equipe avalia e executa".
    * Mecânicos são vinculados a uma equipe.
4.  **Serviços & Peças:** Tabelas de referência contendo os valores de tabela para mão-de-obra e componentes.

### 🧠 Decisões de Design e Inferências

Durante a modelagem, algumas regras de negócio foram inferidas para garantir a integridade do sistema, conforme solicitado no desafio:

* **Histórico de Preços:** Foram criadas tabelas associativas (`ITEM_SERVICO` e `ITEM_PECA`) para registrar os itens da OS. Nessas tabelas, existe o atributo `valor_cobrado`. Isso garante que, se o preço de uma peça aumentar na tabela oficial futuramente, o histórico das OSs antigas não será alterado.
* **Status da OS:** O campo `Status` na entidade OS é essencial para gerenciar a regra de "O cliente autoriza a execução". A OS nasce com status "Em Análise", passa para "Aguardando Autorização" e, só após o 'ok' do cliente, muda para "Em Execução".
* **Especialidade:** Atributo adicionado ao Mecânico para facilitar a montagem de equipes diversificadas.

## 📊 Diagrama E-R

*(Se você utilizou o código Mermaid fornecido, o GitHub renderizará o diagrama aqui automaticamente)*

```mermaid
erDiagram
    CLIENTE ||--o{ VEICULO : possui
    VEICULO ||--o{ ORDEM_SERVICO : gera
    EQUIPE ||--o{ MECANICO : composta_por
    EQUIPE ||--o{ ORDEM_SERVICO : executa
    ORDEM_SERVICO ||--|{ ITEM_SERVICO : contem
    ORDEM_SERVICO ||--|{ ITEM_PECA : contem
    SERVICO ||--o{ ITEM_SERVICO : utiliza
    PECA ||--o{ ITEM_PECA : utiliza

    CLIENTE { string nome string cpf_cnpj string contato }
    VEICULO { string placa string modelo int id_cliente_FK }
    ORDEM_SERVICO { int numero_os date data_emissao string status float valor_total }
    EQUIPE { string nome_equipe }
    MECANICO { string nome string especialidade int id_equipe_FK }
