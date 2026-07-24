#  Modelagem Inicial do Banco de Dados (VibeMechanics)

&emsp;Este documento apresenta a especificação e modelagem completa de dados do sistema **VibeMechanics**, projetado para a gestão otimizada de oficinas mecânicas. Ele contém a definição de entidades, atributos, relacionamentos e suas cardinalidades, regras de negócio e a validação do banco de dados na Terceira Forma Normal (3FN), atendendo rigorosamente a todos os requisitos solicitados.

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

## 3. Diagrama de Arquitetura de Dados

```mermaid
flowchart TD
    subgraph Atores ["Atores & Cadastros Base"]
        C[Cliente]
        V[Veiculo]
        F[Funcionario]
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
    F -->|1:N| OS
    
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

## 4. Modelo Conceitual Lógico
![Diagrama Oficina](https://github.com/DaniellMarquez/Projeto_Oficina_Mecanica/blob/main/Assets/diagramaOficina.png)

##  5. Script DDL (MySQL) para Criação do Banco

O banco de dados foi estruturado usando o script SQL abaixo:

```sql
-- CRIAÇÃO DO BANCO

CREATE DATABASE IF NOT EXISTS Oficina;
USE Oficina;

-- CLIENTE

CREATE TABLE cliente(
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cpf VARCHAR(14) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    senha VARCHAR(255) NOT NULL
);

-- FUNCIONÁRIO

CREATE TABLE funcionario(
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cpf VARCHAR(14) UNIQUE NOT NULL,
    telefone VARCHAR(20),
    estado_civil VARCHAR(30),
    endereco VARCHAR(200),
    cargo VARCHAR(50),
    email VARCHAR(100) UNIQUE NOT NULL,
    senha VARCHAR(255) NOT NULL
);

-- VEÍCULO

CREATE TABLE veiculo(
    chassi VARCHAR(30) PRIMARY KEY,
    placa VARCHAR(10) UNIQUE NOT NULL,
    marca VARCHAR(50) NOT NULL,
    modelo VARCHAR(50) NOT NULL,
    ano INT NOT NULL,
    cliente_id INT NOT NULL,

    CONSTRAINT fk_veiculo_cliente
        FOREIGN KEY(cliente_id)
        REFERENCES cliente(id)
        ON DELETE CASCADE
);

-- CATÁLOGO DE SERVIÇOS

CREATE TABLE servico(
    id INT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(200) NOT NULL,
    valor_mao_obra DECIMAL(10,2) NOT NULL
);

-- PEÇAS

CREATE TABLE peca(
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(200) NOT NULL,
    marca VARCHAR(100),
    fabricante VARCHAR(100),
    preco_compra DECIMAL(10,2) NOT NULL,
    preco_venda DECIMAL(10,2) NOT NULL,
    quantidade_estoque INT DEFAULT 0
);

-- AGENDAMENTO

CREATE TABLE agendamento(
    id INT AUTO_INCREMENT PRIMARY KEY,

    veiculo_chassi VARCHAR(30) NOT NULL,

    data_agendamento DATE NOT NULL,

    status VARCHAR(30) DEFAULT 'Agendado',

    CONSTRAINT fk_agendamento_veiculo
        FOREIGN KEY(veiculo_chassi)
        REFERENCES veiculo(chassi)
        ON DELETE CASCADE
);

-- ORDEM DE SERVIÇO

CREATE TABLE ordem_servico(

    id INT AUTO_INCREMENT PRIMARY KEY,

    descricao_servico VARCHAR(300) NOT NULL,

    data_abertura DATE NOT NULL,

    data_fechamento DATE,

    status VARCHAR(30) DEFAULT 'Em andamento',

    valor_total DECIMAL(10,2) DEFAULT 0,

    observacoes VARCHAR(300),

    veiculo_chassi VARCHAR(30),

    funcionario_id INT,

    CONSTRAINT fk_os_veiculo
        FOREIGN KEY(veiculo_chassi)
        REFERENCES veiculo(chassi)
        ON DELETE CASCADE,

    CONSTRAINT fk_os_funcionario
        FOREIGN KEY(funcionario_id)
        REFERENCES funcionario(id)
        ON DELETE SET NULL
);

-- PAGAMENTO

CREATE TABLE pagamento(

    id INT AUTO_INCREMENT PRIMARY KEY,

    valor DECIMAL(10,2) NOT NULL,

    metodo_pagamento VARCHAR(50) NOT NULL,

    data_pagamento DATE NOT NULL,

    status_pagamento VARCHAR(30) NOT NULL,

    os_id INT UNIQUE,

    CONSTRAINT fk_pagamento_os
        FOREIGN KEY(os_id)
        REFERENCES ordem_servico(id)
        ON DELETE CASCADE
);


-- PEÇAS UTILIZADAS EM CADA ORDEM DE SERVIÇO

CREATE TABLE os_pecas(
    os_id INT,
    peca_id INT,
    quantidade INT DEFAULT 1,

    PRIMARY KEY(os_id, peca_id),

    FOREIGN KEY(os_id)
        REFERENCES ordem_servico(id),

    FOREIGN KEY(peca_id)
        REFERENCES peca(id)
);


-- SERVIÇOS REALIZADOS EM CADA ORDEM

CREATE TABLE os_servicos(

    os_id INT,

    servico_id INT,

    PRIMARY KEY(os_id, servico_id),

    CONSTRAINT fk_osservico_os
        FOREIGN KEY(os_id)
        REFERENCES ordem_servico(id)
        ON DELETE CASCADE,

    CONSTRAINT fk_osservico_servico
        FOREIGN KEY(servico_id)
        REFERENCES servico(id)
);
```

---

## 6. ## Validação da Modelagem (Revisão das 3 Formas Normais)

&emsp;A estrutura do banco de dados do VibeMechanics foi desenvolvida seguindo os princípios da normalização até a Terceira Forma Normal (3FN), garantindo consistência, integridade e redução de redundâncias nos dados armazenados.

* **Primeira Forma Normal (1FN):** Todas as tabelas possuem chave primária e todos os atributos armazenam valores atômicos (indivisíveis), sem grupos repetitivos ou campos multivalorados. Informações como clientes, funcionários, veículos, serviços, peças, agendamentos e pagamentos são armazenadas em entidades independentes, evitando duplicidade de dados.
* **Segunda Forma Normal (2FN):** O banco encontra-se na 1FN e todos os atributos que não fazem parte da chave primária dependem integralmente da chave da respectiva tabela. Nas tabelas associativas (`os_pecas` e `os_servicos`), os atributos dependem da chave composta formada pelas chaves estrangeiras, eliminando dependências parciais.
* **Terceira Forma Normal (3FN):** Não existem dependências transitivas entre os atributos. Cada informação é armazenada apenas na entidade à qual pertence. Os dados dos clientes permanecem exclusivamente na tabela `cliente`, os dados dos funcionários em `funcionario`, as informações dos veículos em `veiculo`, os serviços em `servico`, as peças em `peca`, os agendamentos em `agendamento`, e os pagamentos em `pagamento`. As relações Muitos-para-Muitos foram normalizadas por meio das tabelas intermediárias `os_pecas` e `os_servicos`, enquanto a separação da entidade `pagamento` da `ordem_servico` garante uma relação 1:1 sem redundância de informações financeiras. Dessa forma, toda a modelagem mantém a integridade referencial, reduz a duplicação de dados e facilita futuras manutenções e expansões do sistema.