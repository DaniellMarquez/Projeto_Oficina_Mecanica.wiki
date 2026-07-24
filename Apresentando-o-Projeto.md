# Apresentação do Projeto

&emsp;O VibeMechanics é um sistema de gerenciamento para uma oficina mecânica, desenvolvido com o objetivo de centralizar e facilitar os principais processos administrativos, operacionais e financeiros do estabelecimento.\
&emsp;A aplicação permite o gerenciamento de clientes, funcionários, veículos, serviços, peças em estoque, agendamentos, ordens de serviço e pagamentos. O sistema possibilita o acompanhamento completo dos atendimentos realizados, desde o cadastro do veículo até a finalização do serviço e registro financeiro.\
&emsp;A estrutura do sistema foi modelada para garantir a organização das informações da oficina, mantendo o relacionamento entre clientes e seus veículos, funcionários responsáveis pelos atendimentos, peças utilizadas em cada serviço e serviços realizados em cada ordem de serviço.


## Integrantes
**Diana Lys Batista e Daniel Marques Junior**

---

## Objetivo do Sistema

O objetivo do VibeMechanics é oferecer uma solução integrada para o gerenciamento dos principais processos de uma oficina mecânica.

O sistema possibilita:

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

Dessa forma, o sistema busca centralizar as informações da oficina, reduzir erros de controle manual, facilitar o acompanhamento dos serviços realizados e melhorar a organização dos processos administrativos e operacionais.


## Tecnologias Utilizadas
* **Backend:** FastAPI e Python
* **Frontend:** HTML5, CSS3 e JavaScript Vanilla
* **Banco de Dados:** MySQL


## Telas Principais e Fluxos

### 1. Tela do Cliente
A tela do cliente permite:
* visualizar os veículos cadastrados em seu nome;
* acompanhar informações dos veículos;
* consultar histórico de ordens de serviço realizadas;
* visualizar serviços executados em seus veículos;
* acompanhar informações de pagamentos realizados.


### 2. Tela do Funcionário
A tela do funcionário permite:

* consultar seus dados cadastrais;
* visualizar suas informações profissionais;
* acompanhar ordens de serviço atribuídas;
* consultar veículos em atendimento;
* registrar e atualizar informações dos serviços realizados;
* acompanhar o andamento dos atendimentos.


### 3. Tela de Gerenciamento da Oficina

A tela de gerenciamento é destinada aos usuários responsáveis pela administração do sistema e permite:

* cadastrar e gerenciar clientes;
* cadastrar e gerenciar funcionários;
* cadastrar veículos e associá-los aos clientes;
* gerenciar catálogo de serviços;
* cadastrar e atualizar peças do estoque;
* controlar quantidade disponível de peças;
* realizar e acompanhar agendamentos;
* criar e gerenciar ordens de serviço;
* consultar pagamentos realizados;
* acompanhar informações operacionais da oficina.


### 4. Tela de Veículos

A tela de veículos permite:

* cadastrar novos veículos;
* associar veículos aos clientes;
* consultar informações como chassi, placa, marca, modelo e ano;
* visualizar histórico de serviços realizados;
* acompanhar agendamentos vinculados ao veículo.


### 5. Tela de Ordem de Serviço

A tela de ordem de serviço permite:

* criar novos atendimentos;
* registrar a descrição do serviço solicitado;
* informar data de abertura e fechamento;
* acompanhar o status da ordem de serviço;
* associar funcionários responsáveis;
* vincular peças utilizadas;
* associar serviços realizados;
* calcular o valor total do atendimento;
* adicionar observações sobre o serviço.


### 6. Tela Financeira

A tela financeira permite:

* registrar pagamentos realizados pelos clientes;
* informar valor pago;
* registrar método de pagamento utilizado;
* armazenar data da transação;
* acompanhar o status do pagamento;
* associar pagamentos às respectivas ordens de serviço.


### 7. Tela de Estoque

A tela de estoque permite:

cadastrar peças utilizadas pela oficina;
consultar informações das peças;
controlar quantidade disponível;
registrar marca e fabricante;
visualizar preços de compra e venda;
acompanhar peças utilizadas nas ordens de serviço.

Fluxo Geral do Sistema

O fluxo principal do sistema ocorre da seguinte maneira:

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

Dessa forma, o VibeMechanics mantém o controle completo dos processos da oficina, desde a entrada do veículo até a finalização financeira do atendimento.