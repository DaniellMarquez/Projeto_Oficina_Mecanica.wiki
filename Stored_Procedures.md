# Modelagem do Banco de Dados — VibeMechanics

## 7. Programação e Regras de Negócio no Banco de Dados

Para garantir a automação dos fluxos de caixa, o controle rigoroso de estoque e o cálculo em tempo real definidos no escopo do **VibeMechanics**, foram mapeadas as rotinas programáveis que serão implementadas no banco de dados **MySQL 8.0+**.

### Índice

- [7.1. Stored Procedures](#71-stored-procedures)
- [7.2. Triggers](#72-triggers)
- [7.3. Functions](#73-functions)
- [7.4. Views](#74-views)
- [7.5. Ordem de criação dos objetos](#75-ordem-de-criação-dos-objetos)
- [7.6. Observações técnicas](#76-observações-técnicas)

### Visão geral dos objetos

| Tipo | Nome | Responsabilidade |
| --- | --- | --- |
| Procedure | `sp_abrir_ordem_servico` | Abre a OS com status inicial `Em andamento` |
| Procedure | `sp_finalizar_ordem_servico` | Calcula o total, fecha a OS e gera a cobrança |
| Procedure | `sp_registrar_pagamento` | Dá baixa no financeiro e finaliza a OS |
| Trigger | `trg_dar_baixa_estoque_peca` | Debita o estoque ao adicionar peça na OS |
| Trigger | `trg_restaurar_estoque_peca` | Devolve o estoque ao remover peça da OS |
| Trigger | `trg_validar_data_agendamento` | Bloqueia agendamento em data retroativa |
| Function | `fn_calcular_total_os` | Soma peças + mão de obra de uma OS |
| Function | `fn_total_gasto_cliente` | Total já pago por um cliente |
| Function | `fn_verificar_estoque_disponivel` | Informa se há saldo suficiente de uma peça |
| View | `vw_detalhes_ordem_servico` | Resumo das OS para o dashboard |
| View | `vw_estoque_critico` | Peças com estoque baixo |
| View | `vw_fluxo_caixa_diario` | Receitas e despesas agrupadas por dia |

---

## 7.1. Stored Procedures

> **O que são e quando usar:** sequências de comandos SQL salvas no próprio banco. Servem para executar tarefas que exigem mais de uma etapa ou que alteram tabelas diferentes — por exemplo, abrir uma ordem de serviço e gerar a pendência financeira na mesma operação.

### 1. `sp_abrir_ordem_servico` — Abertura de Ordem de Serviço

**Motivo de uso:** inicia o atendimento de um veículo, registrando a descrição dos problemas informados e definindo automaticamente a data de abertura e o status inicial `Em andamento`.

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `p_veiculo_chassi` | `VARCHAR(30)` | Chassi do veículo atendido |
| `p_funcionario_id` | `INT` | Funcionário que abriu a OS |
| `p_descricao` | `VARCHAR(300)` | Relato do problema informado pelo cliente |

```sql
DELIMITER //

CREATE PROCEDURE sp_abrir_ordem_servico(
    IN p_veiculo_chassi VARCHAR(30),
    IN p_funcionario_id INT,
    IN p_descricao      VARCHAR(300)
)
BEGIN
    -- Cria a OS já com a data do dia e o status inicial padrão
    INSERT INTO ordem_servico (
        descricao_servico,
        data_abertura,
        status,
        veiculo_chassi,
        funcionario_id
    )
    VALUES (
        p_descricao,
        CURDATE(),
        'Em andamento',
        p_veiculo_chassi,
        p_funcionario_id
    );
END //

DELIMITER ;
```

**Exemplo de chamada**

```sql
CALL sp_abrir_ordem_servico('9BWZZZ377VT004251', 3, 'Ruído na suspensão dianteira');
```

---

### 2. `sp_finalizar_ordem_servico` — Finalização da OS e fechamento financeiro

**Motivo de uso:** recalcula o valor gasto com peças e mão de obra, atualiza a data de encerramento, altera o status para `Aguardando Pagamento` e cria automaticamente a cobrança na tabela `financeiro`.

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `p_os_id` | `INT` | Ordem de serviço a ser encerrada |

```sql
DELIMITER //

CREATE PROCEDURE sp_finalizar_ordem_servico(
    IN p_os_id INT
)
BEGIN
    DECLARE v_total DECIMAL(10,2);

    -- 1. Calcula o total da OS (peças + mão de obra)
    SET v_total = fn_calcular_total_os(p_os_id);

    -- 2. Encerra a OS e grava o valor apurado
    UPDATE ordem_servico
       SET status          = 'Aguardando Pagamento',
           data_fechamento = CURDATE(),
           valor_total     = v_total
     WHERE id = p_os_id;

    -- 3. Gera a conta a receber no módulo financeiro
    INSERT INTO financeiro (
        descricao,
        tipo,
        valor,
        data_vencimento,
        status,
        os_id
    )
    VALUES (
        CONCAT('Cobrança referente à OS #', p_os_id),
        'RECEITA',
        v_total,
        CURDATE(),
        'Pendente',
        p_os_id
    );
END //

DELIMITER ;
```

**Exemplo de chamada**

```sql
CALL sp_finalizar_ordem_servico(10);
```

---

### 3. `sp_registrar_pagamento` — Baixa financeira

**Motivo de uso:** registra a forma de pagamento escolhida no caixa (PIX, cartão ou dinheiro), marca o lançamento financeiro como `Pago` e encerra definitivamente a OS com o status `Finalizada`.

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `p_financeiro_id` | `INT` | Lançamento financeiro que está sendo quitado |
| `p_valor` | `DECIMAL(10,2)` | Valor efetivamente pago |
| `p_metodo` | `VARCHAR(50)` | Forma de pagamento (`PIX`, `Cartão`, `Dinheiro`) |

```sql
DELIMITER //

CREATE PROCEDURE sp_registrar_pagamento(
    IN p_financeiro_id INT,
    IN p_valor         DECIMAL(10,2),
    IN p_metodo        VARCHAR(50)
)
BEGIN
    -- 1. Registra a transação na tabela de pagamentos
    INSERT INTO pagamento (
        valor,
        metodo_pagamento,
        data_pagamento,
        status_pagamento,
        financeiro_id
    )
    VALUES (
        p_valor,
        p_metodo,
        CURDATE(),
        'Aprovado',
        p_financeiro_id
    );

    -- 2. Quita o lançamento financeiro
    UPDATE financeiro
       SET status         = 'Pago',
           data_pagamento = CURDATE()
     WHERE id = p_financeiro_id;

    -- 3. Encerra a OS vinculada ao lançamento
    UPDATE ordem_servico
       SET status = 'Finalizada'
     WHERE id = (
           SELECT os_id
             FROM financeiro
            WHERE id = p_financeiro_id
       );
END //

DELIMITER ;
```

**Exemplo de chamada**

```sql
CALL sp_registrar_pagamento(45, 780.50, 'PIX');
```

---

## 7.2. Triggers

> **O que são e quando usar:** ações executadas automaticamente pelo MySQL quando ocorre um `INSERT`, `UPDATE` ou `DELETE` em uma tabela. Garantem regras de negócio em tempo real, sem depender de código externo.

### 1. `trg_dar_baixa_estoque_peca` — Baixa automática de estoque

**Motivo de uso:** sempre que uma peça é adicionada à tabela associativa `os_pecas`, o banco reduz automaticamente a quantidade utilizada do estoque.

```sql
DELIMITER //

CREATE TRIGGER trg_dar_baixa_estoque_peca
AFTER INSERT ON os_pecas
FOR EACH ROW
BEGIN
    -- Debita do saldo a quantidade consumida na OS
    UPDATE peca
       SET quantidade_estoque = quantidade_estoque - NEW.quantidade
     WHERE id = NEW.peca_id;
END //

DELIMITER ;
```

---

### 2. `trg_restaurar_estoque_peca` — Devolução ao estoque

**Motivo de uso:** quando um item é cancelado ou removido de uma OS, a quantidade retirada volta para o saldo da tabela `peca`.

```sql
DELIMITER //

CREATE TRIGGER trg_restaurar_estoque_peca
AFTER DELETE ON os_pecas
FOR EACH ROW
BEGIN
    -- Devolve ao saldo a quantidade que havia sido consumida
    UPDATE peca
       SET quantidade_estoque = quantidade_estoque + OLD.quantidade
     WHERE id = OLD.peca_id;
END //

DELIMITER ;
```

---

### 3. `trg_validar_data_agendamento` — Bloqueio de data retroativa

**Motivo de uso:** valida a data antes de criar o agendamento. Se for retroativa, o MySQL interrompe o cadastro e devolve uma mensagem de erro para a aplicação.

```sql
DELIMITER //

CREATE TRIGGER trg_validar_data_agendamento
BEFORE INSERT ON agendamento
FOR EACH ROW
BEGIN
    -- Rejeita o cadastro quando a data informada já passou
    IF NEW.data_agendamento < CURDATE() THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Não é permitido criar agendamentos para datas passadas.';
    END IF;
END //

DELIMITER ;
```

---

## 7.3. Functions

> **O que são e quando usar:** blocos reutilizáveis que fazem um cálculo ou verificação e retornam **um único valor**. Podem ser usadas diretamente em um `SELECT` ou dentro de procedures.

### 1. `fn_calcular_total_os` — Valor total da OS

**Motivo de uso:** soma todas as peças (`quantidade × valor_unitario`) e toda a mão de obra dos serviços prestados, retornando o total do atendimento.

**Retorno:** `DECIMAL(10,2)`

```sql
DELIMITER //

CREATE FUNCTION fn_calcular_total_os(p_os_id INT)
RETURNS DECIMAL(10,2)
READS SQL DATA
BEGIN
    DECLARE v_total_pecas    DECIMAL(10,2) DEFAULT 0.00;
    DECLARE v_total_servicos DECIMAL(10,2) DEFAULT 0.00;

    -- Total das peças aplicadas na OS
    SELECT COALESCE(SUM(quantidade * valor_unitario), 0.00)
      INTO v_total_pecas
      FROM os_pecas
     WHERE os_id = p_os_id;

    -- Total da mão de obra dos serviços executados
    SELECT COALESCE(SUM(s.valor_mao_obra), 0.00)
      INTO v_total_servicos
      FROM os_servicos os
      JOIN servico s ON s.id = os.servico_id
     WHERE os.os_id = p_os_id;

    RETURN v_total_pecas + v_total_servicos;
END //

DELIMITER ;
```

**Exemplo de uso**

```sql
SELECT fn_calcular_total_os(10) AS total_os;
```

---

### 2. `fn_total_gasto_cliente` — Histórico de gasto do cliente

**Motivo de uso:** retorna o valor acumulado já pago por um cliente, somando todas as suas ordens de serviço quitadas.

**Retorno:** `DECIMAL(10,2)`

```sql
DELIMITER //

CREATE FUNCTION fn_total_gasto_cliente(p_cliente_id INT)
RETURNS DECIMAL(10,2)
READS SQL DATA
BEGIN
    DECLARE v_total DECIMAL(10,2);

    -- Soma apenas os lançamentos com status 'Pago' dos veículos do cliente
    SELECT COALESCE(SUM(f.valor), 0.00)
      INTO v_total
      FROM financeiro f
      JOIN ordem_servico os ON os.id     = f.os_id
      JOIN veiculo       v  ON v.chassi  = os.veiculo_chassi
     WHERE v.cliente_id = p_cliente_id
       AND f.status     = 'Pago';

    RETURN v_total;
END //

DELIMITER ;
```

**Exemplo de uso**

```sql
SELECT c.nome, fn_total_gasto_cliente(c.id) AS total_gasto
  FROM cliente c;
```

---

### 3. `fn_verificar_estoque_disponivel` — Disponibilidade de peça

**Motivo de uso:** verifica se o saldo em estoque de uma peça cobre a quantidade desejada, retornando `1` (verdadeiro) ou `0` (falso).

**Retorno:** `BOOLEAN` (`TINYINT(1)`)

```sql
DELIMITER //

CREATE FUNCTION fn_verificar_estoque_disponivel(
    p_peca_id      INT,
    p_qtd_desejada INT
)
RETURNS BOOLEAN
READS SQL DATA
BEGIN
    DECLARE v_estoque INT DEFAULT 0;

    -- Busca o saldo atual da peça (0 caso a peça não exista)
    SELECT COALESCE(quantidade_estoque, 0)
      INTO v_estoque
      FROM peca
     WHERE id = p_peca_id;

    RETURN v_estoque >= p_qtd_desejada;
END //

DELIMITER ;
```

**Exemplo de uso**

```sql
SELECT fn_verificar_estoque_disponivel(7, 2) AS tem_estoque;
```

---

## 7.4. Views

> **O que são e quando usar:** consultas gravadas em formato de tabela virtual. Simplificam pesquisas complexas com múltiplos `JOIN`, reduzindo o código necessário no backend.

### 1. `vw_detalhes_ordem_servico` — Resumo das OS (dashboard)

**Motivo de uso:** une os dados da OS com cliente, veículo e funcionário responsável, entregando uma consulta pronta para a tela inicial do sistema.

```sql
CREATE VIEW vw_detalhes_ordem_servico AS
SELECT
    os.id            AS os_id,
    c.nome           AS nome_cliente,
    v.modelo         AS modelo_veiculo,
    v.placa          AS placa_veiculo,
    f.nome           AS funcionario_abertura,
    os.data_abertura AS data_abertura,
    os.status        AS status,
    os.valor_total   AS valor_total
FROM ordem_servico os
JOIN veiculo v ON v.chassi = os.veiculo_chassi
JOIN cliente c ON c.id     = v.cliente_id
-- LEFT JOIN: a OS pode existir sem funcionário atribuído
LEFT JOIN funcionario f ON f.id = os.funcionario_id;
```

---

### 2. `vw_estoque_critico` — Alerta de reposição

**Motivo de uso:** lista as peças com 5 unidades ou menos, servindo como relatório de compras.

```sql
CREATE VIEW vw_estoque_critico AS
SELECT
    id                 AS peca_id,
    nome               AS nome_peca,
    marca              AS marca,
    quantidade_estoque AS quantidade_estoque,
    preco_compra       AS preco_compra
FROM peca
-- Limite mínimo de reposição definido pela oficina
WHERE quantidade_estoque <= 5;
```

---

### 3. `vw_fluxo_caixa_diario` — Fluxo de caixa

**Motivo de uso:** agrupa os lançamentos financeiros por data e tipo (receita/despesa), trazendo o total movimentado em cada dia.

```sql
CREATE VIEW vw_fluxo_caixa_diario AS
SELECT
    data_pagamento     AS data_pagamento,
    tipo               AS tipo,
    SUM(valor)         AS total_movimentado,
    COUNT(id)          AS qtd_transacoes
FROM financeiro
-- Considera somente o que de fato entrou ou saiu do caixa
WHERE status = 'Pago'
  AND data_pagamento IS NOT NULL
GROUP BY data_pagamento, tipo;
```

---

## 7.5. Ordem de criação dos objetos

Como `sp_finalizar_ordem_servico` depende de `fn_calcular_total_os`, os scripts devem ser executados nesta ordem:

1. Tabelas (DDL)
2. Functions — `fn_calcular_total_os`, `fn_total_gasto_cliente`, `fn_verificar_estoque_disponivel`
3. Procedures — `sp_abrir_ordem_servico`, `sp_finalizar_ordem_servico`, `sp_registrar_pagamento`
4. Triggers — `trg_dar_baixa_estoque_peca`, `trg_restaurar_estoque_peca`, `trg_validar_data_agendamento`
5. Views — `vw_detalhes_ordem_servico`, `vw_estoque_critico`, `vw_fluxo_caixa_diario`

Sugestão de organização no repositório:

```text
database/
├── 01_schema.sql
├── 02_functions.sql
├── 03_procedures.sql
├── 04_triggers.sql
├── 05_views.sql
└── 99_seed.sql
```

---

## 7.6. Observações técnicas

Pontos levantados na revisão que valem registro antes da implementação:

- **`DETERMINISTIC` x `READS SQL DATA`:** as três funções leem tabelas, então o resultado pode mudar entre chamadas com os mesmos parâmetros. O característico correto é `READS SQL DATA`; declarar `DETERMINISTIC` permite que o MySQL use cache/otimizações indevidas.
- **Alteração de quantidade em `os_pecas`:** hoje o estoque só é ajustado no `INSERT` e no `DELETE`. Um `UPDATE` da coluna `quantidade` deixaria o saldo inconsistente — vale um `trg_ajustar_estoque_peca` `AFTER UPDATE` aplicando a diferença `NEW.quantidade - OLD.quantidade`.
- **Estoque negativo:** nenhum gatilho impede que o saldo fique abaixo de zero. Uma validação `BEFORE INSERT` em `os_pecas` usando `fn_verificar_estoque_disponivel` com `SIGNAL SQLSTATE '45000'` resolveria.
- **Atomicidade das procedures:** `sp_finalizar_ordem_servico` e `sp_registrar_pagamento` alteram mais de uma tabela. Envolver os comandos em `START TRANSACTION` / `COMMIT` com um `DECLARE EXIT HANDLER FOR SQLEXCEPTION ... ROLLBACK` evita registros parciais em caso de erro.
- **Pagamento parcial:** `sp_registrar_pagamento` marca o lançamento como `Pago` independentemente do valor recebido. Se pagamento parcial for um cenário previsto, comparar a soma dos pagamentos com `financeiro.valor` antes de quitar.
- **Validação de agendamento no `UPDATE`:** `trg_validar_data_agendamento` cobre apenas `INSERT`; um gatilho `BEFORE UPDATE` equivalente evita que a data seja movida para o passado depois.
