# VibeMechanics

O **VibeMechanics** é um sistema de gerenciamento para uma oficina mecânica, desenvolvido com o objetivo de centralizar e facilitar os principais processos administrativos, operacionais e financeiros do estabelecimento.

A aplicação permite o gerenciamento de clientes, funcionários (mecânicos e operadores financeiros), veículos, serviços, peças em estoque, agendamentos, ordens de serviço e pagamentos. O sistema possibilita o acompanhamento completo dos atendimentos realizados, desde o cadastro do veículo até a finalização do serviço e o fechamento do caixa.

A estrutura do sistema foi modelada para garantir a organização das informações da oficina, mantendo o relacionamento entre clientes e seus veículos, funcionários responsáveis pelos atendimentos, equipe financeira responsável pelas cobranças, peças utilizadas em cada serviço e serviços realizados em cada ordem de serviço.

---

## Integrantes
* **Diana Lys Batista**
* **Daniel Marques da Silva Oliveira Junior**

---

## Objetivo do Sistema

O objetivo do VibeMechanics é oferecer uma solução integrada para o gerenciamento dos principais processos de uma oficina mecânica.

O sistema possibilita:
* Cadastrar funcionários, separando suas funções operacionais e administrativas (Mecânicos e Financeiro);
* Associar veículos aos seus respectivos proprietários;
* Manter informações como chassi, placa, marca, modelo e ano dos veículos;
* Cadastrar serviços disponíveis no catálogo da oficina;
* Controlar peças disponíveis no estoque;
* Registrar preços de compra e venda das peças;
* Realizar agendamentos de atendimento para veículos;
* Criar e acompanhar ordens de serviço;
* Associar mecânicos responsáveis aos serviços realizados;
* Registrar peças utilizadas em cada ordem de serviço;
* Calcular e armazenar o valor total dos serviços e peças utilizados;
* Permitir que a **pessoa do financeiro** consulte, processe e registre pagamentos relacionados às ordens de serviço concluídas;
* Emitir comprovantes e acompanhar o status dos atendimentos, cobranças e fluxo de caixa.

Dessa forma, o sistema busca centralizar as informações da oficina, reduzir erros de controle manual, facilitar o acompanhamento dos serviços realizados e melhorar a organização dos processos administrativos, operacionais e financeiros.

---

## Tecnologias Utilizadas

* **Backend:** FastAPI e Python
* **Frontend:** HTML5 e CSS3
* **Banco de Dados:** MySQL

---

## Telas Principais e Fluxos

### 1. Tela do Cliente
A tela do cliente permite:
* Visualizar os veículos cadastrados em seu nome;
* Acompanhar informações dos veículos;
* Consultar histórico de ordens de serviço realizadas;
* Visualizar serviços executados em seus veículos;
* Realizar agendamentos de atendimento;
* Acompanhar informações e comprovantes de pagamentos realizados.

### 2. Tela do Funcionário (Mecânico)
A tela do mecânico permite:
* Acompanhar ordens de serviço atribuídas à sua responsabilidade;
* Consultar veículos em atendimento;
* Registrar e atualizar informações dos serviços realizados;
* Declarar e vincular peças do estoque atribuídas aos serviços;
* Atualizar o status do atendimento para "Aguardando Pagamento" ao finalizar a manutenção.

### 3. Tela da Pessoa do Financeiro (Caixa / Cobrança)
A tela financeira/caixa permite:
* Consultar ordens de serviço com manutenção concluída pendentes de acerto;
* Conferir o somatório automático de peças e mão de obra cobrados na OS;
* Registrar o pagamento efetuado pelo cliente (PIX, Cartão de Crédito, Cartão de Débito, Dinheiro);
* Registrar a data, valor e status da transação financeira;
* Emitir o comprovante de pagamento para o cliente;
* Alterar o status da ordem de serviço para "Finalizada/Paga";
* Acompanhar o fluxo de caixa diário e relatórios de entradas da oficina.

### 4. Tela de Gerenciamento da Oficina (Administração)
A tela de gerenciamento é destinada aos usuários responsáveis pela administração geral do sistema e permite:
* Cadastrar e gerenciar funcionários (Mecânicos, Financeiro e Administradores);
* Cadastrar veículos e associá-los aos clientes;
* Gerenciar o catálogo de serviços tabelados;
* Cadastrar e atualizar peças do estoque;
* Controlar quantidade disponível de peças e alertas de estoque baixo;
* Gerenciar todas as ordens de serviço;
* Consultar relatórios consolidados de pagamentos realizados e faturamento;
* Acompanhar informações operacionais gerais da oficina.

### 5. Tela de Veículos
A tela de veículos permite:
* Cadastrar novos veículos;
* Associar veículos aos clientes;
* Consultar informações como chassi, placa, marca, modelo e ano;
* Visualizar histórico de serviços realizados;
* Acompanhar agendamentos vinculados ao veículo.

### 6. Tela de Ordem de Serviço
A tela de ordem de serviço permite:
* Criar novos atendimentos;
* Registrar a descrição do serviço solicitado;
* Informar data de abertura e fechamento;
* Acompanhar o status da ordem de serviço (*Em Aberto*, *Em Execução*, *Aguardando Pagamento*, *Finalizada*);
* Associar funcionários mecânicos responsáveis;
* Vincular peças utilizadas;
* Associar serviços realizados;
* Calcular o valor total do atendimento de forma automatizada;
* Adicionar observações sobre o serviço.

### 7. Tela de Estoque
A tela de estoque permite:
* Cadastrar peças utilizadas pela oficina;
* Consultar informações das peças;
* Controlar quantidade disponível;
* Visualizar preços de compra e venda;
* Acompanhar a baixa automática de peças utilizadas nas ordens de serviço.

---

## Fluxo Geral do Sistema

O fluxo principal do sistema ocorre da seguinte maneira:

1. O cliente se cadastra no sistema.
2. O veículo é registrado e associado ao cliente proprietário.
3. O cliente realiza um agendamento para atendimento do veículo.
4. O mecânico responsável recebe a ordem de serviço correspondente.
5. A ordem de serviço registra informações do atendimento, como descrição, datas e status.
6. Durante a manutenção, o mecânico adiciona as peças do estoque utilizadas e os serviços realizados.
7. O valor total da ordem de serviço é calculado automaticamente considerando os serviços e peças utilizados.
8. Após a conclusão da manutenção pelo mecânico, a ordem de serviço é encaminhada para o status de cobrança.
9. A **pessoa do financeiro** assume o atendimento no caixa, consulta o valor total calculated, processa o pagamento com a forma escolhida pelo cliente e registra a transação no sistema.
10. A ordem de serviço é marcada como "Finalizada/Paga" e o comprovante é emitido.
11. O histórico do veículo, dos serviços realizados e do pagamento permanece armazenado para consultas futuras.