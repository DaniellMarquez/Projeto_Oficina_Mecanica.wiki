# WIKI — VibeMechanics
## Documentação do Frontend com React

## 1. Introdução ao Frontend

O frontend do VibeMechanics foi desenvolvido utilizando React, uma biblioteca JavaScript utilizada para construir interfaces de usuário dinâmicas, organizadas e interativas.

O objetivo da aplicação é oferecer uma interface prática para o gerenciamento de uma oficina mecânica, permitindo que clientes, funcionários e administradores acessem diferentes funcionalidades de acordo com suas permissões.

A interface foi organizada em páginas e componentes, facilitando a manutenção do código e a reutilização de elementos visuais e funcionais.

O sistema apresenta telas voltadas ao cadastro, consulta, edição e gerenciamento de informações, além de funcionalidades específicas para o agendamento e acompanhamento dos atendimentos.

## 2. Tecnologias utilizadas no Frontend

### React

O React é a principal biblioteca utilizada no desenvolvimento da interface. Ele permite dividir o sistema em componentes independentes, facilitando a organização e a reutilização do código.

### JavaScript

Utilizado para implementar as funcionalidades das páginas, controlar eventos, manipular informações e realizar operações necessárias para o funcionamento da aplicação.

### JSX

O JSX permite escrever estruturas semelhantes ao HTML dentro dos componentes React, combinando a construção da interface com a lógica JavaScript.

### CSS3

Responsável pela aparência visual das páginas, incluindo cores, espaçamentos, fontes, botões, formulários, tabelas, cartões e organização dos elementos.

### React Router DOM

Utilizado para controlar a navegação entre as páginas do sistema, permitindo acessar diferentes funcionalidades sem precisar recarregar completamente a aplicação.

## 3. Organização do Frontend

O frontend foi estruturado para separar as páginas, componentes e arquivos de estilização.

Essa organização facilita a localização dos arquivos e permite realizar alterações em uma funcionalidade sem precisar modificar toda a aplicação.

Entre os principais elementos utilizados estão:

- Componentes React: responsáveis por construir as partes da interface.
- Páginas: representam as diferentes telas do sistema.
- Arquivos CSS: responsáveis pela estilização de cada página ou componente.
- Rotas: permitem navegar entre as funcionalidades.
- Estados: armazenam informações utilizadas e atualizadas durante a execução da aplicação.

## 4. Principais recursos do React utilizados

### Componentes

As telas são construídas por meio de componentes. Cada componente possui uma responsabilidade específica, contribuindo para deixar o código mais organizado e reutilizável.

### useState

O hook useState é utilizado para armazenar e atualizar informações dentro dos componentes.

No projeto, ele permite controlar informações como:

- Dados preenchidos nos formulários.
- Resultados de pesquisas.
- Mensagens de sucesso e erro.
- Abertura e fechamento de modais.
- Informações carregadas nas listagens.
- Estados de carregamento.

### useEffect

O useEffect permite executar determinadas operações durante o ciclo de vida dos componentes.

É utilizado principalmente para carregar informações quando uma página é acessada, como listas de clientes, veículos e agendamentos.

### useNavigate

O useNavigate, disponibilizado pelo React Router DOM, permite realizar a navegação entre páginas por meio de funções JavaScript.

### Eventos

O React também utiliza eventos para controlar as interações do usuário, como:

- onClick: executa ações ao clicar em botões.
- onChange: identifica alterações nos campos.
- onSubmit: controla o envio de formulários.

## 5. Telas desenvolvidas no sistema

### 5.1 Login

A tela de Login permite que os usuários acessem o sistema por meio de suas credenciais.

A interface apresenta campos para preenchimento do e-mail e da senha, além de um botão responsável por iniciar o processo de autenticação.

Após a autenticação, o usuário pode acessar as funcionalidades disponíveis para seu perfil.

Principais elementos:
- Campo de e-mail.
- Campo de senha.
- Botão de acesso.
- Exibição de mensagens de erro.
- Controle de acesso às funcionalidades.

### 5.2 Home — Página Inicial

A Home funciona como o painel principal do VibeMechanics.

Ela apresenta uma organização visual das funcionalidades disponíveis, permitindo que o usuário encontre rapidamente os módulos do sistema.

A página utiliza elementos como cartões, ícones, títulos e descrições para representar cada funcionalidade.

Entre suas características estão:
- Apresentação das opções do sistema.
- Navegação para os módulos.
- Organização das funcionalidades em cartões.
- Identificação do usuário autenticado.
- Acesso às opções de acordo com o perfil.

### 5.3 Cadastro de Clientes

A tela Cadastro de Clientes permite registrar novos clientes no sistema.

O formulário apresenta campos para preenchimento das informações necessárias ao cadastro.

Entre os campos utilizados estão:
- Nome completo.
- CPF.
- E-mail.
- Senha.

A interface utiliza estados do React para armazenar os valores preenchidos e controlar o envio do formulário.

Também apresenta mensagens para informar se o cadastro foi realizado corretamente ou se ocorreu algum erro.

### 5.4 Clientes — Gerenciamento

A tela Clientes permite consultar e administrar os registros de clientes cadastrados.

Diferentemente da tela de cadastro, que é voltada ao preenchimento inicial dos dados, essa página apresenta uma área de gerenciamento.

Principais funcionalidades:
- Listagem dos clientes.
- Pesquisa por nome, CPF ou e-mail.
- Visualização dos dados cadastrados.
- Cadastro de novos clientes por meio de modal.
- Edição das informações.
- Inativação de clientes.
- Reativação de clientes.

A tela também apresenta indicadores com a quantidade total de clientes, clientes ativos e clientes inativos.

### 5.5 Veículos

A tela de Veículos permite cadastrar e gerenciar os veículos vinculados aos clientes da oficina.

A interface organiza as informações dos automóveis e permite consultar os registros disponíveis.

Os veículos são utilizados em outras funcionalidades do sistema, principalmente nos agendamentos e nas ordens de serviço.

Entre as informações trabalhadas estão:
- Cliente proprietário.
- Placa.
- Marca.
- Modelo.
- Ano do veículo.

### 5.6 Minha Garagem

A tela Minha Garagem é voltada ao cliente e permite consultar os veículos associados à sua conta.

Sua finalidade é facilitar a visualização dos automóveis cadastrados, permitindo que o cliente identifique os veículos disponíveis para utilizar nas funcionalidades da aplicação.

Essa tela também está relacionada ao processo de agendamento, pois o cliente precisa selecionar um veículo para solicitar um atendimento.

### 5.7 Cadastro de Funcionários

A tela de cadastro de funcionários permite inserir novos colaboradores no sistema.

A interface utiliza formulários para receber as informações necessárias e botões para realizar as operações disponíveis.

A organização dessa página segue o padrão visual utilizado nas demais telas de cadastro.

### 5.8 Funcionários — Gerenciamento

A tela de gerenciamento de funcionários permite consultar e administrar os colaboradores cadastrados.

Entre as operações disponíveis estão:
- Consultar funcionários.
- Pesquisar registros.
- Cadastrar novos funcionários.
- Editar informações.
- Gerenciar os registros existentes.

A interface organiza as informações em uma listagem, facilitando a administração dos colaboradores.

### 5.9 Agendamento — Solicitação de Atendimento

A tela Agendamento é destinada ao cliente que deseja solicitar um atendimento na oficina.

Ela apresenta um formulário para que o usuário informe os dados necessários para realizar a solicitação.

O processo começa com a seleção de um veículo pertencente ao cliente. Em seguida, o usuário informa a data e o horário desejados para o atendimento.

Também existe um campo de observações, utilizado para acrescentar informações sobre a solicitação.

Principais elementos da tela:
- Seleção do veículo.
- Campo de data.
- Campo de horário.
- Campo de observações.
- Botão para confirmar a solicitação.

A interface utiliza os recursos do React para controlar os campos preenchidos e enviar as informações quando o formulário é confirmado.

Essa funcionalidade facilita a organização dos atendimentos, permitindo que o cliente solicite um horário sem precisar realizar todo o processo presencialmente.

### 5.10 Agendamentos — Gerenciamento

A tela Agendamentos possui uma finalidade diferente da tela de Agendamento.

Enquanto a tela Agendamento é utilizada pelo cliente para solicitar um atendimento, a tela Agendamentos é voltada à consulta e ao gerenciamento das solicitações registradas.

Nela, as informações dos atendimentos podem ser apresentadas de forma organizada, facilitando o acompanhamento dos horários solicitados pelos clientes.

Entre as informações relacionadas aos registros estão:
- Identificação do agendamento.
- Veículo associado.
- Data e horário.
- Observações.
- Status da solicitação.

A interface permite acompanhar os registros e realizar o gerenciamento das informações e dos status disponíveis no sistema.

Essa separação entre solicitação e gerenciamento torna o processo mais organizado, pois o cliente realiza o pedido de atendimento e a oficina pode consultar e administrar as solicitações recebidas.

### 5.11 Ordens de Serviço

A tela Ordens de Serviço é responsável pelo gerenciamento dos atendimentos registrados pela oficina.

Ela permite organizar as informações relacionadas aos serviços que serão executados nos veículos dos clientes.

A interface apresenta uma listagem dos registros e recursos para realizar operações de gerenciamento.

Entre suas funcionalidades estão:
- Consultar ordens de serviço.
- Pesquisar registros.
- Cadastrar novas ordens.
- Editar informações.
- Excluir registros.
- Selecionar o cliente.
- Selecionar o veículo.
- Associar um funcionário responsável.
- Informar a descrição do serviço.
- Registrar observações.
- Acompanhar o status.

A tela utiliza formulários e estados do React para controlar os dados e as operações realizadas pelo usuário.

### 5.12 Histórico de Serviços

A tela Histórico de Serviços permite que o cliente acompanhe as informações relacionadas aos atendimentos realizados ou em andamento.

Ela apresenta os registros de serviços associados ao cliente, permitindo consultar informações importantes sobre cada atendimento.

Entre os dados apresentados estão:
- Identificação da ordem de serviço.
- Data de abertura.
- Data de fechamento.
- Descrição do serviço.
- Status.
- Valor total.
- Placa do veículo.
- Modelo do veículo.

A interface também pode apresentar informações dos veículos e agendamentos do cliente, permitindo visualizar solicitações de atendimento separadamente das ordens de serviço.

Essa organização facilita o acompanhamento das atividades relacionadas aos veículos cadastrados.

## 6. Comunicação e atualização das interfaces

O frontend utiliza requisições HTTP para buscar e enviar informações necessárias ao funcionamento das páginas.

O JavaScript realiza essas operações utilizando a função fetch.

As informações recebidas são armazenadas nos estados dos componentes React e apresentadas na interface.

Esse processo permite que as telas sejam atualizadas conforme as operações realizadas pelo usuário.

Exemplos de operações:
- Consultar clientes cadastrados.
- Carregar veículos disponíveis.
- Enviar formulários de cadastro.
- Consultar agendamentos.
- Atualizar informações.
- Buscar ordens de serviço.

## 7. Formulários e validações

Os formulários são utilizados em diferentes partes do sistema para receber informações dos usuários.

Os campos são controlados pelo React, permitindo acompanhar os valores digitados e atualizar os estados dos componentes.

Também são utilizados recursos de validação, como:
- Campos obrigatórios.
- Tipos específicos de entrada.
- Limite mínimo de caracteres.
- Validação de e-mail.
- Mensagens de retorno.
- Bloqueio temporário de botões durante operações.

Esses recursos ajudam a evitar o envio de informações incompletas e melhoram a experiência de utilização.

## 8. Modais e interações

Algumas telas utilizam janelas modais para apresentar formulários e ações sem precisar navegar para outra página.

Os modais são controlados por estados do React, permitindo abrir e fechar a janela conforme a interação do usuário.

Esse recurso é utilizado principalmente nas funcionalidades de gerenciamento, como cadastro e edição de registros.

## 9. Estilização e identidade visual

A estilização do VibeMechanics utiliza CSS3 para definir a aparência das interfaces.

Cada tela possui elementos visuais organizados para facilitar a leitura e a utilização do sistema.

Entre os recursos de estilização utilizados estão:
- Cores e fundos.
- Tipografia.
- Botões personalizados.
- Campos de formulário.
- Cartões informativos.
- Tabelas.
- Ícones.
- Espaçamentos.
- Organização dos conteúdos.
- Efeitos visuais de interação.

A padronização visual contribui para manter uma identidade entre as diferentes páginas.

## 10. Responsividade e usabilidade

A construção das interfaces considera a organização dos elementos e a facilidade de navegação.

O objetivo é apresentar informações de maneira clara, evitando excesso de elementos e facilitando a identificação das funcionalidades.

A utilização de formulários organizados, botões identificáveis, mensagens de retorno e listagens contribui para uma experiência mais intuitiva.

## 11. Benefícios da utilização do React no projeto

A utilização do React trouxe benefícios importantes para o desenvolvimento do frontend:

- Organização da aplicação em componentes.
- Reutilização de estruturas e funcionalidades.
- Atualização dinâmica das informações.
- Controle dos formulários por estados.
- Facilidade na criação de interfaces interativas.
- Melhor organização da navegação.
- Facilidade de manutenção e evolução do sistema.

Além disso, a separação das telas por funcionalidades permite que o projeto continue crescendo sem concentrar toda a lógica em um único arquivo.

## 12. Conclusão

O frontend do VibeMechanics foi desenvolvido com React para oferecer uma interface organizada, dinâmica e funcional para o gerenciamento de uma oficina mecânica.

As diferentes telas permitem realizar operações relacionadas a clientes, veículos, funcionários, agendamentos, ordens de serviço e histórico de atendimentos.

A separação entre a tela de Agendamento e a tela de Agendamentos representa uma parte importante da organização do sistema: uma permite que o cliente solicite um atendimento, enquanto a outra permite consultar e gerenciar as solicitações.

Com a utilização de componentes, estados, eventos, navegação e estilização em CSS, o frontend proporciona uma experiência mais organizada e facilita a manutenção e a evolução das funcionalidades do VibeMechanics.