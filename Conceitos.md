# Introdução Técnica 
&emsp;Esta seção dedica-se a listagem de conceitos técnicos que serão aplicados na estrutura do sistema em desenvolvimento.\
&emsp;Ao longo do desenvolvimento, serão utilizados princípios de programação orientada a objetos, modelagem e normalização de bancos de dados relacionais, consultas SQL, arquitetura de APIs com Python e FastAPI, além de boas práticas de engenharia de software.

## Orientação a Objetos
&emsp;A Orientação a Objetos será aplicada na implementação da API em Python (FastAPI), organizando o sistema em classes que representam as entidades do banco de dados, como `Cliente`, `Funcionário`, `Veículo`, `Ordem de Serviço` e `Pagamento`. Essa abordagem facilita a manutenção, reutilização do código e organização das regras de negócio da aplicação.

## Polimorfismo
&emsp;O polimorfismo poderá ser utilizado para tratar diferentes tipos de usuários do sistema, como `Cliente`, `Funcionário` e `Administrador`, permitindo que métodos com o mesmo propósito executem comportamentos distintos de acordo com o perfil de acesso, como visualização de informações, permissões e ações disponíveis.

## Subconsultas (Subqueries)
&emsp;As subconsultas em SQL poderão ser empregadas para recuperar informações relacionadas entre diferentes tabelas do banco de dados. Um exemplo é consultar todas as ordens de serviço pertencentes aos veículos de um determinado cliente ou identificar peças com estoque abaixo da média, permitindo consultas mais completas sem comprometer a organização dos dados.

## Herança
&emsp;A herança poderá ser aplicada na camada de aplicação utilizando uma classe base `Usuario`, responsável por armazenar atributos e comportamentos comuns, como identificação, nome, e-mail e senha. A partir dessa classe, poderão ser derivadas as classes `Cliente`, `Funcionario` e `Administrador`, cada uma herdando essas características e adicionando funcionalidades específicas de acordo com seu papel no sistema. Essa abordagem reduz a duplicação de código, facilita a manutenção e torna o software mais organizado e escalável.

## Classes - Atributos e Métodos
## Classe: Cliente

### Atributos:
* id
* nome
* cpf
* email
* senha

### Métodos:
* cadastrar()
* autenticar()
* atualizarDados()
* consultarVeiculos()
* consultarOrdensServico()
* consultarPagamentos()
* agendarServico()


## Classe: Funcionario

### Atributos:
* id
* nome
* cpf
* telefone
* estadoCivil
* endereco
* cargo
* email
* senha

### Métodos:
* autenticar()
* atualizarDados()
* visualizarOrdensServico()
* assumirOrdemServico()
* atualizarStatusOS()
* registrarServico()
* registrarPecasUtilizadas()


## Classe: Administrador

### Atributos:
* id
* nome
* email
* senha

### Métodos:
* cadastrarCliente()
* cadastrarFuncionario()
* cadastrarVeiculo()
* cadastrarServico()
* cadastrarPeca()
* atualizarEstoque()
* gerenciarAgendamentos()
* gerenciarOrdensServico()
* registrarPagamento()
* gerarRelatorios()
* excluirRegistros()


## Classe: Veiculo

### Atributos:
* chassi
* placa
* marca
* modelo
* ano
* clienteId

### Métodos:
* cadastrar()
* atualizarDados()
* consultarHistorico()
* listarAgendamentos()


## Classe: Agendamento

### Atributos:
* id
* veiculoChassi
* dataAgendamento
* status

### Métodos:
* agendar()
* alterarData()
* cancelar()
* confirmar()


## Classe: Servico

### Atributos:
* id
* descricao
* valorMaoObra

### Métodos:
* cadastrar()
* atualizar()
* consultar()
* excluir()


## Classe: Peca

### Atributos:
* id
* nome
* marca
* fabricante
* precoCompra
* precoVenda
* quantidadeEstoque

### Métodos:
* cadastrar()
* atualizar()
* consultar()
* adicionarEstoque()
* baixarEstoque()


## Classe: OrdemServico

### Atributos:
* id
* descricaoServico
* dataAbertura
* dataFechamento
* status
* valorTotal
* observacoes
* veiculoChassi
* funcionarioId

### Métodos:
* criar()
* atribuirFuncionario()
* adicionarServico()
* adicionarPeca()
* calcularValorTotal()
* atualizarStatus()
* finalizar()
* registrarObservacao()


## Classe: Pagamento

### Atributos:
* id
* valor
* metodoPagamento
* dataPagamento
* statusPagamento
* osId

### Métodos:
* registrar()
* atualizarStatus()
* consultar()


## Classe: Usuario (Opcional - para aplicação da Herança)

### Atributos:
* id
* nome
* email
* senha

### Métodos:
* autenticar()
* alterarSenha()
* atualizarDados()

### Herança:
* Cliente herda de Usuario.
* Funcionario herda de Usuario.
* Administrador herda de Funcionario (ou diretamente de Usuario, conforme a implementação).
