#  VibeMechanics

##  1. Apresentação e Objetivo do Sistema

O objetivo do VibeMechanics é oferecer uma solução integrada para organizar e automatizar a rotina de uma oficina mecânica.

O sistema possibilita:
* Cadastrar colaboradores, separando suas atribuições entre área técnica (**Mecânicos**), suporte administrativo (**Funcionários**) e caixa (**Operadores Financeiros**);
* Cadastrar clientes e vincular um ou mais veículos aos seus respectivos proprietários;
* Armazenar dados completos dos veículos (chassi, placa, marca, modelo e ano);
* Manter um catálogo de serviços prestados com valores de mão de obra tabelados;
* Controlar o estoque de peças em tempo real, registrando preços de compra, preços de venda e saldo disponível;
* Agendar atendimentos para veículos;
* Acompanhar e gerenciar Ordens de Serviço (OS);
* Associar mecânicos responsáveis pela execução das manutenções;
* Dar baixa automática de peças no estoque conforme são utilizadas na OS;
* Calcular de forma automatizada o valor total de peças e serviços de cada atendimento;
* Permitir que o operador financeiro processe os pagamentos das Ordens de Serviço concluídas;
* Emitir comprovantes e manter o histórico completo de atendimentos e registros de caixa.

---

##  2. Tecnologias Utilizadas

* **Backend:** Python e FastAPI
* **Frontend:** HTML5, CSS3 e JavaScript
* **Banco de Dados:** MySQL (v8.0+)

---

##  3. Telas Principais e Fluxos de Uso

### 3.1. Tela do Cliente
* Visualizar os veículos cadastrados sob sua propriedade;
* Acompanhar o andamento de seus veículos na oficina;
* Consultar o histórico de Ordens de Serviço e manutenções passadas;
* Solicitar e acompanhar agendamentos de atendimento;
* Consultar histórico e comprovantes de pagamentos.

### 3.2. Tela do Mecânico (Equipe Técnica)
* Consultar as Ordens de Serviço atribuídas ao seu perfil técnico;
* Registrar diagnósticos, descrições técnicas e observações do serviço;
* Vincular peças consumidas do estoque e serviços executados na OS;
* Alterar o status do atendimento para "Aguardando Pagamento" após concluir a manutenção.

### 3.3. Tela do Operador Financeiro (Caixa / Cobrança)
* Listar Ordens de Serviço que estão com a manutenção concluída e aguardam acerto;
* Conferir o somatório automático do valor total (mão de obra + peças);
* Registrar o pagamento (PIX, Cartão de Crédito, Cartão de Débito, Dinheiro);
* Registrar a data, valor e status do pagamento;
* Emitir o comprovante para o cliente e alterar o status da OS para "Finalizada/Paga";
* Acompanhar o fluxo de caixa diário.

### 3.4. Tela de Veículos
* Cadastrar novos veículos associando-os aos seus donos;
* Consultar informações de chassi, placa, marca, modelo e ano;
* Visualizar o histórico técnico e agendamentos vinculados.

### 3.5. Tela de Ordem de Serviço
* Abertura de novos atendimentos;
* Registro de datas de abertura e fechamento;
* Acompanhamento de status (Em Aberto, Em Execução, Aguardando Pagamento, Finalizada);
* Atribuição de mecânicos, peças e serviços com cálculo automatizado em tempo real.

### 3.6. Tela de Estoque
* Cadastro de peças e componentes;
* Monitoramento de saldos de estoque e preços (custo e venda);
* Histórico de consumo por Ordens de Serviço.

---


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

## 4. Modelo Conceitual Lógico (DER)
![Diagrama Oficina](https://github.com/DaniellMarquez/Projeto_Oficina_Mecanica/blob/main/Assets/OficinaImg.png)

##  5. Script DDL (MySQL) para Criação do Banco

O banco de dados foi estruturado usando o script SQL abaixo:

```sql
-- CRIAÇÃO DO BANCO

CREATE DATABASE IF NOT EXISTS Oficina;
USE Oficina;

-- =========================================================
-- CLIENTE
-- =========================================================
CREATE TABLE cliente(
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cpf VARCHAR(14) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    senha VARCHAR(255) NOT NULL
);

-- =========================================================
-- FUNCIONÁRIOS / GERENTE / MECÂNICOS
-- =========================================================

-- Tabela para Gerentes (Gestão Geral da Oficina)
CREATE TABLE gerente (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cpf VARCHAR(14) UNIQUE NOT NULL,
    telefone VARCHAR(20),
    email VARCHAR(100) UNIQUE NOT NULL,
    senha VARCHAR(255) NOT NULL,
    nivel_permissao VARCHAR(50) DEFAULT 'GERENTE_GERAL'
);

-- Tabela para a equipe técnica (Mecânicos)
CREATE TABLE mecanico (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cpf VARCHAR(14) UNIQUE NOT NULL,
    telefone VARCHAR(20),
    especialidade VARCHAR(100),
    email VARCHAR(100) UNIQUE NOT NULL,
    senha VARCHAR(255) NOT NULL
);

-- Tabela para os demais funcionários (Administrativo / Recepção)
CREATE TABLE funcionario (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cpf VARCHAR(14) UNIQUE NOT NULL,
    telefone VARCHAR(20),
    estado_civil VARCHAR(30),
    endereco VARCHAR(200),
    cargo VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    senha VARCHAR(255) NOT NULL
);

-- =========================================================
-- VEÍCULO E CATÁLOGOS
-- =========================================================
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

CREATE TABLE servico(
    id INT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(200) NOT NULL,
    valor_mao_obra DECIMAL(10,2) NOT NULL
);

CREATE TABLE peca(
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(200) NOT NULL,
    marca VARCHAR(100),
    fabricante VARCHAR(100),
    preco_compra DECIMAL(10,2) NOT NULL,
    preco_venda DECIMAL(10,2) NOT NULL,
    quantidade_estoque INT DEFAULT 0
);

-- =========================================================
-- AGENDAMENTO E ORDEM DE SERVIÇO
-- =========================================================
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

CREATE TABLE ordem_servico(
    id INT AUTO_INCREMENT PRIMARY KEY,
    descricao_servico VARCHAR(300) NOT NULL,
    data_abertura DATE NOT NULL,
    data_fechamento DATE,
    status VARCHAR(30) DEFAULT 'Em andamento',
    valor_total DECIMAL(10,2) DEFAULT 0,
    observacoes VARCHAR(300),
    veiculo_chassi VARCHAR(30),
    funcionario_id INT, -- Atendente / Recepcionista que abriu a OS
    gerente_id INT NULL, -- Gerente responsável pela aprovação
    mecanico_id INT NULL, -- Mecânico responsável principal

    CONSTRAINT fk_os_veiculo
        FOREIGN KEY(veiculo_chassi)
        REFERENCES veiculo(chassi)
        ON DELETE CASCADE,

    CONSTRAINT fk_os_funcionario
        FOREIGN KEY(funcionario_id)
        REFERENCES funcionario(id)
        ON DELETE SET NULL,

    CONSTRAINT fk_os_gerente
        FOREIGN KEY(gerente_id)
        REFERENCES gerente(id)
        ON DELETE SET NULL,

    CONSTRAINT fk_os_mecanico
        FOREIGN KEY(mecanico_id)
        REFERENCES mecanico(id)
        ON DELETE SET NULL
);

-- PEÇAS UTILIZADAS EM CADA OS
CREATE TABLE os_pecas(
    os_id INT,
    peca_id INT,
    quantidade INT DEFAULT 1,
    valor_unitario DECIMAL(10,2) NOT NULL,

    PRIMARY KEY(os_id, peca_id),

    CONSTRAINT fk_ospecas_os
        FOREIGN KEY(os_id)
        REFERENCES ordem_servico(id)
        ON DELETE CASCADE,

    CONSTRAINT fk_ospecas_peca
        FOREIGN KEY(peca_id)
        REFERENCES peca(id)
);

-- SERVIÇOS REALIZADOS EM CADA OS (vinculado também ao mecânico que executou a tarefa)
CREATE TABLE os_servicos(
    os_id INT,
    servico_id INT,
    mecanico_id INT NULL,

    PRIMARY KEY(os_id, servico_id),

    CONSTRAINT fk_osservico_os
        FOREIGN KEY(os_id)
        REFERENCES ordem_servico(id)
        ON DELETE CASCADE,

    CONSTRAINT fk_osservico_servico
        FOREIGN KEY(servico_id)
        REFERENCES servico(id),

    CONSTRAINT fk_osservico_mecanico
        FOREIGN KEY(mecanico_id)
        REFERENCES mecanico(id)
        ON DELETE SET NULL
);

-- =========================================================
-- FINANCEIRO E PAGAMENTOS
-- =========================================================
CREATE TABLE financeiro (
    id INT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(200) NOT NULL,
    tipo ENUM('RECEITA', 'DESPESA') NOT NULL,
    valor DECIMAL(10,2) NOT NULL,
    data_vencimento DATE NOT NULL,
    data_pagamento DATE,
    status VARCHAR(30) DEFAULT 'Pendente',
    
    os_id INT NULL,
    peca_id INT NULL,
    gerente_id INT NULL,

    CONSTRAINT fk_financeiro_os
        FOREIGN KEY (os_id)
        REFERENCES ordem_servico(id)
        ON DELETE SET NULL,

    CONSTRAINT fk_financeiro_peca
        FOREIGN KEY (peca_id)
        REFERENCES peca(id)
        ON DELETE SET NULL,

    CONSTRAINT fk_financeiro_gerente
        FOREIGN KEY (gerente_id)
        REFERENCES gerente(id)
        ON DELETE SET NULL
);

CREATE TABLE pagamento(
    id INT AUTO_INCREMENT PRIMARY KEY,
    valor DECIMAL(10,2) NOT NULL,
    metodo_pagamento VARCHAR(50) NOT NULL,
    data_pagamento DATE NOT NULL,
    status_pagamento VARCHAR(30) NOT NULL,
    financeiro_id INT NOT NULL,

    CONSTRAINT fk_pagamento_financeiro
        FOREIGN KEY(financeiro_id)
        REFERENCES financeiro(id)
        ON DELETE CASCADE
);
```
![Diagrama Oficina](https://github.com/DaniellMarquez/Projeto_Oficina_Mecanica/blob/main/Assets/DiagramaClasses.png)

# Validação da Modelagem
## Revisão das 3 Formas Normais

&emsp;A estrutura do banco de dados do projeto foi desenvolvida seguindo os princípios da normalização até a Terceira Forma Normal (3FN), garantindo consistência, integridade e redução de redundâncias nos dados armazenados.

* **Primeira Forma Normal (1FN):** Todas as tabelas possuem chave primária e todos os atributos armazenam valores atômicos (indivisíveis), sem grupos repetitivos ou campos multivalorados. Informações como clientes, funcionários, veículos, serviços, peças, agendamentos e pagamentos são armazenadas em entidades independentes, evitando duplicidade de dados.
* **Segunda Forma Normal (2FN):** O banco encontra-se na 1FN e todos os atributos que não fazem parte da chave primária dependem integralmente da chave da respectiva tabela. Nas tabelas associativas (`os_pecas` e `os_servicos`), os atributos dependem da chave composta formada pelas chaves estrangeiras, eliminando dependências parciais.
* **Terceira Forma Normal (3FN):** Não existem dependências transitivas entre os atributos. Cada informação é armazenada apenas na entidade à qual pertence. Os dados dos clientes permanecem exclusivamente na tabela `cliente`, os dados dos funcionários em `funcionario`, as informações dos veículos em `veiculo`, os serviços em `servico`, as peças em `peca`, os agendamentos em `agendamento`, e os pagamentos em `pagamento`. As relações Muitos-para-Muitos foram normalizadas por meio das tabelas intermediárias `os_pecas` e `os_servicos`, enquanto a separação da entidade `pagamento` da `ordem_servico` garante uma relação 1:1 sem redundância de informações financeiras. Dessa forma, toda a modelagem mantém a integridade referencial, reduz a duplicação de dados e facilita futuras manutenções e expansões do sistema.