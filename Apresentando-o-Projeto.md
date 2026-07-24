# Apresentação do Projeto

&emsp;O VibeMechanics é um sistema de gerenciamento para uma oficina mecânica, desenvolvido com o objetivo de centralizar e facilitar os principais processos administrativos, operacionais e financeiros do estabelecimento.\
&emsp;A aplicação permite o gerenciamento de clientes, funcionários, veículos, serviços, peças em estoque, agendamentos, ordens de serviço e pagamentos. O sistema possibilita o acompanhamento completo dos atendimentos realizados, desde o cadastro do veículo até a finalização do serviço e registro financeiro.\
&emsp;A estrutura do sistema foi modelada para garantir a organização das informações da oficina, mantendo o relacionamento entre clientes e seus veículos, funcionários responsáveis pelos atendimentos, peças utilizadas em cada serviço e serviços realizados em cada ordem de serviço.


## Integrantes
**Diana Lys Batista e Daniel Marques Junior**

---

## Objetivo do Sistema

&emsp;O objetivo do VibeMechanics é oferecer uma solução integrada para o gerenciamento dos principais processos de uma oficina mecânica.

&emsp;O sistema possibilita:

* Gerenciar cadastros de clientes;
* Cadastrar funcionários e suas informações profissionais;
* Associar veículos aos seus respectivos proprietários;
* Manter informações como chassi, placa, marca, modelo e ano dos veículos;
* Cadastrar serviços disponíveis no catálogo da oficina;
* Controlar peças disponíveis no estoque;
* Registrar preços de compra e venda das peças;
* Realizar agendamentos de atendimento para veículos;
* Criar e acompanhar ordens de serviço;
* Associar funcionários responsáveis aos serviços realizados;
* Registrar peças utilizadas em cada ordem de serviço;
* Associar serviços executados aos atendimentos;
* Calcular e armazenar o valor total dos serviços realizados;
* Registrar pagamentos relacionados às ordens de serviço;
* Acompanhar o status dos atendimentos e pagamentos.

&emsp;Dessa forma, o sistema busca centralizar as informações da oficina, reduzir erros de controle manual, facilitar o acompanhamento dos serviços realizados e melhorar a organização dos processos administrativos e operacionais.


## Tecnologias Utilizadas
* **Backend:** FastAPI e Python
* **Frontend:** HTML5, CSS3 e JavaScript Vanilla
* **Banco de Dados:** MySQL


## Telas Principais e Fluxos

### 1. Tela do Cliente
A tela do cliente permite:
* Visualizar os veículos cadastrados em seu nome;
* Acompanhar informações dos veículos;
* Consultar histórico de ordens de serviço realizadas;
* Visualizar serviços executados em seus veículos;
* Acompanhar informações de pagamentos realizados.


### 2. Tela do Funcionário
&emsp;A tela do funcionário permite:

* Consultar seus dados cadastrais;
* Visualizar suas informações profissionais;
* Acompanhar ordens de serviço atribuídas;
* Consultar veículos em atendimento;
* Registrar e atualizar informações dos serviços realizados;
* Acompanhar o andamento dos atendimentos.


### 3. Tela de Gerenciamento da Oficina

&emsp;A tela de gerenciamento é destinada aos usuários responsáveis pela administração do sistema e permite:

* Cadastrar e gerenciar clientes;
* Cadastrar e gerenciar funcionários;
* Cadastrar veículos e associá-los aos clientes;
* Gerenciar catálogo de serviços;
* Cadastrar e atualizar peças do estoque;
* Controlar quantidade disponível de peças;
* Realizar e acompanhar agendamentos;
* Criar e gerenciar ordens de serviço;
* Consultar pagamentos realizados;
* Acompanhar informações operacionais da oficina.


### 4. Tela de Veículos

&emsp;A tela de veículos permite:

* Cadastrar novos veículos;
* Associar veículos aos clientes;
* Consultar informações como chassi, placa, marca, modelo e ano;
* Visualizar histórico de serviços realizados;
* Acompanhar agendamentos vinculados ao veículo.


### 5. Tela de Ordem de Serviço

&emsp;A tela de ordem de serviço permite:

* Criar novos atendimentos;
* Registrar a descrição do serviço solicitado;
* Informar data de abertura e fechamento;
* Acompanhar o status da ordem de serviço;
* Associar funcionários responsáveis;
* Vincular peças utilizadas;
* Associar serviços realizados;
* Calcular o valor total do atendimento;
* Adicionar observações sobre o serviço.


### 6. Tela Financeira

&emsp;A tela financeira permite:

* Registrar pagamentos realizados pelos clientes;
* Informar valor pago;
* Registrar método de pagamento utilizado;
* Armazenar data da transação;
* Acompanhar o status do pagamento;
* Associar pagamentos às respectivas ordens de serviço.


### 7. Tela de Estoque

&emsp;A tela de estoque permite:

* Cadastrar peças utilizadas pela oficina;
* Consultar informações das peças;
* Controlar quantidade disponível;
* Registrar marca e fabricante;
* Visualizar preços de compra e venda;
* Acompanhar peças utilizadas nas ordens de serviço.

Fluxo Geral do Sistema

&emsp;O fluxo principal do sistema ocorre da seguinte maneira:

``` Fluxo
O cliente é cadastrado no sistema.
O veículo é registrado e associado ao cliente proprietário.
O cliente pode realizar um agendamento para atendimento do veículo.
O funcionário responsável recebe a ordem de serviço correspondente.
A ordem de serviço registra informações do atendimento, como descrição, datas e status.
Durante o serviço, podem ser adicionadas peças utilizadas e serviços realizados.
As peças utilizadas são relacionadas ao estoque da oficina.
O valor total da ordem de serviço é calculado considerando os serviços e peças utilizados.
Após a conclusão do atendimento, o pagamento é registrado no sistema.
O histórico do veículo e dos serviços realizados permanece armazenado para consultas futuras.
```

&emsp;Dessa forma, o VibeMechanics mantém o controle completo dos processos da oficina, desde a entrada do veículo até a finalização financeira do atendimento.