# 📋 Requisitos e Documentação do Sistema - VibeMechanics

---

## 📌 Informações do Projeto

* **Nome do projeto:** VibeMechanics
* **Integrantes da equipe:** Daniel Marques da Silva Oliveira Junior, Diana Lys Batista
* **Tema escolhido:** Sistema Integrado para Gerenciamento de Oficina Mecânica
* **Objetivo do sistema:** Centralizar, organizar e otimizar os processos administrativos, operacionais e financeiros da oficina, com controle total sobre clientes, veículos, estoque e ordens de serviço.
* **Tecnologias utilizadas:** Python, FastAPI, HTML5, CSS3, JavaScript e MySQL.

---

## ⚙️ Funcionamento do Sistema

> O sistema permite que mecânicos e operadores financeiros realizem cadastros de clientes, veículos e peças, editem e excluam itens do estoque, gerenciem agendamentos e acompanhem Ordens de Serviço desde a recepção técnica até a finalização do pagamento no caixa.

---

## ⚙️ Requisitos Funcionais (RF)

### 1. Cadastro de Veículos
> **RF01:** O sistema deve permitir o registro e gerenciamento dos veículos (chassi, placa, marca, modelo e ano).

### 2. Cadastro de Usuários
> **RF02:** O sistema deve permitir o cadastro e perfilamento de usuários em diferentes papéis (*Clientes*, *Mecânicos* e *Operadores Financeiros*).

### 3. Gerenciamento de Peças
> **RF03:** O sistema deve controlar o fluxo de estoque de peças, permitindo consulta de saldo, preço de custo e preço de venda em tempo real.

### 4. Criação de Relatórios
> **RF04:** O sistema deve gerar relatórios gerenciais e consolidados de serviços executados, peças consumidas e faturamento do caixa.

### 5. Consulta de Histórico
> **RF05:** O sistema deve permitir a busca e consulta do histórico completo de manutenções e Ordens de Serviço realizadas anteriormente para cada veículo ou cliente.

### 6. Vinculação de Veículos
> **RF06:** O sistema deve permitir vincular um ou mais veículos aos seus respectivos proprietários (clientes) e associá-los às Ordens de Serviço abertas.

### 7. Cálculo Automático
> **RF07:** O sistema deve calcular automaticamente o valor total da Ordem de Serviço somando o valor dos serviços (mão de obra) com o valor total das peças utilizadas.

### 8. Exclusão de Peças
> **RF08:** O sistema deve permitir a remoção ou desativação de peças do catálogo e estoque do sistema.

### 9. Entrada e Cadastro de Peças
> **RF09:** O sistema deve permitir o cadastro de novas peças e o registro de entrada de saldos no estoque.

### 10. Cadastro de Serviços
> **RF10:** O sistema deve permitir o cadastro de tipos de serviços e tabelar seus respectivos valores de mão de obra.

---

## 🔒 Requisitos Não-Funcionais (RNF)

### 1. Desempenho (Performance)
> O tempo de resposta do sistema para operações do dia a dia (como busca de veículos, consulta de estoque ou abertura de Ordem de Serviço) não deve ultrapassar **2 segundos** sob carga normal de uso.

### 2. Segurança e Autenticação
> As senhas de todos os usuários (Clientes, Mecânicos e Operadores Financeiros) devem ser criptografadas no banco de dados utilizando algoritmos de *hashing* seguros (ex: **bcrypt**). Além disso, a comunicação com a API deve utilizar tokens de autenticação (ex: **JWT**).

### 3. Integridade e Consistência de Dados
> O banco de dados deve garantir o cumprimento das propriedades **ACID** nas transações do sistema, assegurando que o abatimento de estoque e a geração do débito no pagamento ocorram de forma atômica (ou ambas são concluídas com sucesso, ou a operação é completamente revertida).

### 4. Usabilidade (Usability)
> A interface do sistema deve ser intuitiva e responsiva, permitindo que operadores e mecânicos realizem suas tarefas operacionais básicas com no máximo **3 cliques** a partir do menu principal e sem a necessidade de treinamentos extensos.

### 5. Disponibilidade (Availability)
> O sistema deve manter uma taxa de disponibilidade de **99,5%** durante o horário comercial da oficina (segunda a sábado, das 07h às 19h), garantindo que as operações de caixa e recepção não sejam interrompidas.

---

## 🎭 Casos de Uso (UML)

### 📌 Mapeamento dos Atores
* **👤 Cliente:** Proprietário do veículo que consulta informações e solicita atendimentos.
* **👨‍🔧 Mecânico:** Profissional técnico responsável pelo cadastro de veículos, estoque, tabela de serviços e execução/registro das Ordens de Serviço (OS).
* **💳 Operador Financeiro:** Responsável pelo recebimento, conferência e finalização do pagamento no caixa.

---

### ⚙️ Detalhamento dos Casos de Uso (UC)

#### 👤 Ações do Cliente
* **UC01 – Consultar Veículos e Histórico**
  * **Ator:** Cliente
  * **Descrição:** O cliente visualiza seus veículos cadastrados e consulta manutenções e Ordens de Serviço passadas.
* **UC02 – Solicitar Agendamento**
  * **Ator:** Cliente
  * **Descrição:** O cliente agenda uma data e horário para levar seu veículo à oficina.

#### 👨‍🔧 Ações do Mecânico
* **UC03 – Cadastrar e Associar Veículo**
  * **Ator:** Mecânico
  * **Descrição:** Cadastra dados do veículo (chassi, placa, marca, modelo, ano) e o vincula ao cliente responsável.
* **UC04 – Abrir / Atualizar Ordem de Serviço**
  * **Ator:** Mecânico
  * **Descrição:** Abertura da Ordem de Serviço e atualização do seu status durante a execução da manutenção.
* **UC05 – Registrar Peças e Serviços na OS**
  * **Ator:** Mecânico
  * **Descrição:** O mecânico vincula as peças consumidas do estoque e os serviços executados na OS.
* **UC06 – Gerenciar Estoque de Peças**
  * **Ator:** Mecânico
  * **Descrição:** Permite o cadastro de novas peças, atualização de preços de custo/venda e controle dos saldos do estoque.
* **UC07 – Gerenciar Tabela de Serviços**
  * **Ator:** Mecânico
  * **Descrição:** Cadastra e atualiza a lista de serviços oferecidos e seus respectivos valores de mão de obra tabelados.

#### 💳 Ações do Operador Financeiro
* **UC08 – Processar Pagamento**
  * **Ator:** Operador Financeiro
  * **Descrição:** Confere o valor total automatizado (peças + mão de obra), registra a forma de pagamento (PIX, Cartão, Dinheiro) e finaliza o atendimento no caixa.

---

## 📊 Diagrama de Casos de Uso (UML / Mermaid)
![Diagrama de Casos de Uso](https://github.com/DaniellMarquez/Projeto_Oficina_Mecanica/blob/main/Assets/UMl.Png?raw=true)