#  Modelagem Inicial do Banco de Dados (VibeMechanics)

Este documento apresenta a especificação e modelagem completa de dados do sistema **VibeMechanics**, projetado para a gestão otimizada de oficinas mecânicas. Ele contém a definição de entidades, atributos, relacionamentos com cardinalidades explicadas, regras de negócio refinadas e a validação do banco de dados na Terceira Forma Normal (3FN), atendendo rigorosamente a todos os requisitos solicitados.

---

## 1. Levantamento de Entidades e Atributos

### Cliente
* `id` (Código identificador único do cliente) — PK
* `nome` (Nome completo do cliente)
* `cpf` (Cadastro de Pessoa Física do cliente)
* `email` (E-mail para acesso ao sistema)
* `senha` (Senha de autenticação)

### Funcionario
* `id` (Código identificador único do funcionário) — PK
* `nome` (Nome completo do funcionário)
* `cpf` (Cadastro de Pessoa Física do funcionário)
* `telefone` (Número de contato)
* `estado_civil` (Estado civil do funcionário)
* `endereco` (Endereço residencial)
* `cargo` (Função exercida na oficina)
* `email` (E-mail para acesso ao sistema)
* `senha` (Senha de autenticação)

### Veiculo
* `chassi` (Código único de identificação do veículo) — PK
* `placa` (Placa do veículo)
* `marca` (Fabricante do veículo)
* `modelo` (Modelo do veículo)
* `ano` (Ano de fabricação)
* `cliente_id` (Identificação do proprietário do veículo) — FK

### Servico (Catálogo de Serviços)
* `id` (Código identificador do serviço) — PK
* `descricao` (Descrição do serviço realizado)
* `valor_mao_obra` (Valor cobrado pela execução do serviço)

### Peca (Controle de Estoque)
* `id` (Código identificador da peça) — PK
* `nome` (Nome da peça)
* `marca` (Marca da peça)
* `fabricante` (Fabricante da peça)
* `preco_compra` (Valor pago pela oficina)
* `preco_venda` (Valor cobrado ao cliente)
* `quantidade_estoque` (Quantidade disponível em estoque)

### Agendamento
* `id` (Código identificador do agendamento) — PK
* `veiculo_chassi` (Identificação do veículo agendado) — FK
* `data_agendamento` (Data marcada para atendimento)
* `status` (Situação do agendamento: Agendado, Cancelado, Realizado)

### Ordem_Servico
* `id` (Número identificador da ordem de serviço) — PK
* `descricao_servico` (Descrição do serviço solicitado)
* `data_abertura` (Data de entrada do veículo)
* `data_fechamento` (Data de conclusão do serviço)
* `status` (Situação da OS: Em andamento, Finalizada)
* `valor_total` (Valor total dos serviços e peças utilizadas)
* `observacoes` (Informações adicionais sobre o serviço)
* `veiculo_chassi` (Identificação do veículo atendido) — FK
* `funcionario_id` (Identificação do funcionário responsável) — FK

### Pagamento (Fluxo Financeiro)
id (Código identificador do pagamento) — PK
valor (Valor total pago)
* `metodo_pagamento` (Forma de pagamento utilizada)
* `data_pagamento` (Data da realização do pagamento)
* `status_pagamento` (Situação do pagamento)
* `os_id` (Identificação da ordem de serviço relacionada) — FK, UNIQUE

### os_pecas (Tabela Intermediária - Peças utilizadas na Ordem de Serviço)
* `os_id` (Identificação da ordem de serviço) — PK, FK
* `peca_id` (Identificação da peça utilizada) — PK, FK
* `quantidade` (Quantidade da peça utilizada no serviço)

### os_servicos (Tabela Intermediária - Serviços realizados na Ordem de Serviço)
* `os_id` (Identificação da ordem de serviço) — PK, FK
* `servico_id` (Identificação do serviço realizado) — PK, FK


## 2. Definição das Chaves e Relacionamentos

### Cliente possui Veiculo:
* **PK:** cliente.id
* **FK:** veiculo.cliente_id (aponta para `cliente.id`)
* **Relacionamento:** 1:N
Um cliente pode possuir vários veículos, mas cada veículo pertence a apenas um cliente.

### Veiculo recebe Ordem_Servico:
* **PK:** veiculo.chassi
* **FK:** ordem_servico.veiculo_chassi (aponta para `veiculo.chassi`)
* **Relacionamento:** 1:N
Um veículo pode possuir várias ordens de serviço, mas cada ordem pertence a um único veículo.

### Funcionario executa Ordem_Servico:
* **PK:** funcionario.id
* **FK:** ordem_servico.funcionario_id (aponta para `funcionario.id`)
* **Relacionamento:** 1:N
Um funcionário pode ser responsável por várias ordens de serviço, mas uma ordem possui apenas um responsável.

### Veiculo possui Agendamento:
* **PK:** veiculo.chassi
* **FK:** agendamento.veiculo_chassi (aponta para `veiculo.chassi`)
* **Relacionamento:** 1:N
Um veículo pode possuir vários agendamentos, mas cada agendamento pertence a um único veículo.

### Ordem_Servico possui Pagamento:
* **PK:** pagamento.id
* **FK:** pagamento.os_id (aponta para `ordem_servico.id`)
* **Relacionamento:** 1:1
Cada ordem de serviço possui um único pagamento, garantido pela restrição UNIQUE em os_id.

### Ordem_Servico utiliza Peca (via `os_pecas`):
* **FK 1:** os_pecas.os_id (aponta para `ordem_servico.id`)
* **FK 2:** os_pecas.peca_id (aponta para `peca.id`)
* **Relacionamento:** N:N
Uma ordem de serviço pode utilizar várias peças e uma peça pode ser utilizada em várias ordens de serviço.

### Ordem_Servico contém Servico (via `os_servicos`):
* **FK 1:** os_servicos.os_id (aponta para `ordem_servico.id`)
* **FK 2:** os_servicos.servico_id (aponta para `servico.id`)
* **Relacionamento:** N:N
Uma ordem de serviço pode possuir vários serviços e um serviço pode estar presente em várias ordens de serviço.

---

## 📐 5. Diagrama de Arquitetura de Dados (Otimizado para Wiki)

```mermaid
flowchart TD
    subgraph Atores ["Atores & Cadastros Base"]
        C[Cliente]
        V[Veiculo]
        M[Mecanico]
    end

    subgraph Operacao ["Núcleo Transacional (OS)"]
        OS[Ordem_Servico]
        PAG[Pagamento]
    end

    subgraph Relacoes ["Tabelas de Ligação (N:M)"]
        OSP[os_pecas]
        OSS[os_servicos]
    end

    subgraph Catalogos ["Itens de Estoque & Tabela de Preços"]
        PEC[Peca]
        SER[Servico]
    end

    %% Fluxo de Dependências limpo (Sem Cruzamentos)
    C -->|1:N| V
    V -->|1:N| OS
    M -->|1:N| OS
    
    OS -->|1:1 UNIQUE| PAG
    
    OS -->|1:N| OSP
    PEC -->|1:N| OSP
    
    OS -->|1:N| OSS
    SER -->|1:N| OSS

    %% Estilos visuais para a Wiki
    style OS fill:#2a6f97,stroke:#014f86,stroke-width:2px,color:#fff
    style PAG fill:#a1c181,stroke:#619b8a,stroke-width:2px,color:#333
    style OSP fill:#f77f00,stroke:#d62828,stroke-width:1px,color:#fff
    style OSS fill:#f77f00,stroke:#d62828,stroke-width:1px,color:#fff
```

---

##  6. Script DDL (MySQL) para Criação do Banco

Use o script SQL completo abaixo para estruturar o seu banco no MySQL Workbench:

```sql
-- Criação do banco de dados
CREATE DATABASE IF NOT EXISTS Oficina;
USE Oficina;

-- Tabela: Mecânico
CREATE TABLE IF NOT EXISTS mecanico(
    id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    especialidade VARCHAR(50),
    email VARCHAR(50) UNIQUE NOT NULL,
    senha VARCHAR(15) NOT NULL
);

-- Tabela: Cliente
CREATE TABLE IF NOT EXISTS cliente(
    id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    telefone VARCHAR(50),
    cpf VARCHAR(30) UNIQUE
);

-- Tabela: Veículo
CREATE TABLE IF NOT EXISTS veiculo(
    chassi VARCHAR(50) PRIMARY KEY,
    placa VARCHAR(50) NOT NULL,
    modelo VARCHAR(50),
    marca VARCHAR(50),
    ano INT,
    cliente_id INT,
    CONSTRAINT fk_veiculo_cliente
        FOREIGN KEY (cliente_id)
        REFERENCES cliente(id)
        ON DELETE CASCADE
);

-- Tabela: Ordem de Serviço (OS)
CREATE TABLE IF NOT EXISTS Ordem_Servico(
    id INT PRIMARY KEY AUTO_INCREMENT,
    data_abertura VARCHAR(10) NOT NULL,
    stats VARCHAR(50) NOT NULL,
    valor_total FLOAT DEFAULT 0.0,
    veiculo_chassi VARCHAR(50),
    mecanico_id INT,
    CONSTRAINT fk_os_veiculo
        FOREIGN KEY (veiculo_chassi)
        REFERENCES veiculo(chassi)
        ON DELETE CASCADE,
    CONSTRAINT fk_os_mecanico
        FOREIGN KEY (mecanico_id)
        REFERENCES mecanico(id)
        ON DELETE SET NULL
);

-- Tabela: Pagamento (Fluxo Financeiro da OS - Relação 1:1)
CREATE TABLE IF NOT EXISTS pagamento(
    id INT PRIMARY KEY AUTO_INCREMENT,
    valor FLOAT NOT NULL,
    metodo_pagamento VARCHAR(50) NOT NULL, -- Ex: PIX, Cartão de Crédito, Dinheiro
    data_pagamento VARCHAR(10) NOT NULL,
    status_pagamento VARCHAR(30) NOT NULL, -- Ex: Pago, Pendente, Cancelado
    os_id INT UNIQUE, -- UNIQUE garante que cada OS tenha no máximo um pagamento
    CONSTRAINT fk_pagamento_os
        FOREIGN KEY (os_id)
        REFERENCES Ordem_Servico(id)
        ON DELETE CASCADE
);

-- Tabela: Peça (Catálogo Geral)
CREATE TABLE IF NOT EXISTS peca(
    id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(250) NOT NULL,
    preco FLOAT NOT NULL,
    preco_venda FLOAT NOT NULL,
    Quantidade_estoque INT DEFAULT 0
);

-- Tabela: Serviço (Catálogo Geral)
CREATE TABLE IF NOT EXISTS servico(
    id INT PRIMARY KEY AUTO_INCREMENT,
    descricao VARCHAR(255) NOT NULL,
    valor_mao_obra FLOAT NOT NULL
);

-- TABELA INTERMEDIÁRIA: Peças utilizadas em cada Ordem de Serviço (N:M)
CREATE TABLE IF NOT EXISTS os_pecas(
    os_id INT,
    peca_id INT,
    quantidade INT NOT NULL DEFAULT 1,
    PRIMARY KEY (os_id, peca_id),
    CONSTRAINT fk_os_pecas_os 
        FOREIGN KEY (os_id) 
        REFERENCES Ordem_Servico(id) 
        ON DELETE CASCADE,
    CONSTRAINT fk_os_pecas_peca 
        FOREIGN KEY (peca_id) 
        REFERENCES peca(id) 
        ON DELETE RESTRICT
);

-- TABELA INTERMEDIÁRIA: Serviços prestados em cada Ordem de Serviço (N:M)
CREATE TABLE IF NOT EXISTS os_servicos(
    os_id INT,
    servico_id INT,
    PRIMARY KEY (os_id, servico_id),
    CONSTRAINT fk_os_servicos_os 
        FOREIGN KEY (os_id) 
        REFERENCES Ordem_Servico(id) 
        ON DELETE CASCADE,
    CONSTRAINT fk_os_servicos_servico 
        FOREIGN KEY (servico_id) 
        REFERENCES servico(id) 
        ON DELETE RESTRICT
);
```

---

## 7. Validação da Modelagem (Revisão das 3 Formas Normais)

* **Primeira Forma Normal (1FN):** Todos os atributos são atômicos (valores indivisíveis). Não existem campos multivalorados compostos.
* **Segunda Forma Normal (2FN):** O banco de dados está na 1FN e todas as colunas que não pertencem à chave primária dependem integralmente da chave primária (sem dependências parciais).
* **Terceira Forma Normal (3FN):** Não há dependências transitivas. Todos os atributos dependem diretamente e exclusivamente das chaves primárias das suas respectivas tabelas. A criação das tabelas intermediárias (`os_pecas` e `os_servicos`) e do isolamento do `pagamento` resolveu de forma definitiva qualquer potencial redundância de relação.