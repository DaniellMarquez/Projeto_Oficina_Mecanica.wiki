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
&emsp;A herança poderá ser utilizada na camada de aplicação para representar diferentes perfis de usuário. Uma classe base `Usuário` poderá conter atributos comuns, como nome, e-mail e senha, enquanto classes derivadas como `Cliente`, `Funcionário` e `Administrador` herdam essas características e adicionam comportamentos e permissões específicas de cada perfil. Essa abordagem reduz duplicação de código e facilita futuras expansões do sistema.