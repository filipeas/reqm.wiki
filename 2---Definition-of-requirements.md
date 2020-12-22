## Definição dos requisitos
### Requisitos funcionais

| ID | Requisito | Descrição |
| ------------- |:-------------:| :-------------:|
| RF1 | Requisitos | O sistema deve permitir cadastrar e controlar todos os aspectos relacionados aos requisitos de um projeto, permitindo visualizar isso e acompanhar sua evolução, incluindo as pessoas que trabalharam no projeto, os analistas e o gerente do projeto. |
| RF2 | Casos de uso | O sistema deve possibilitar a especificação dos casos de uso, registrando sua descrição, atores, protótipos de tela associados, relacionando aos requisitos que deram origem ao caso de uso. |
| RF3 | Revisão | Deve ser possível realizar uma revisão dos requisitos e casos de uso, utilizando critérios definidos pelos próprios gerentes de projetos, de forma independente dos demais projetos. |
| RF4 | Acompanhamento dos clientes | Deve ser possível que os clientes possam acompanhar a evolução do projeto a qualquer momento, consultando tudo o que foi feito. |
| RF5 | Liberação de acesso por projeto | Deve ser possível liberar o acesso ao sistema por projeto, indicando o seu gerente. Assim, para se ter acesso ao sistema, deverá ser adquirida uma licença para um projeto. A partir disso o gerente ficará responsável por definir quem deverá usar o sistema, seja para trabalhar na especificação de requisitos, como um dos Engenheiros de Requisitos, seja como cliente consultando o resultado do trabalho realizado. Deverá ser possível também liberar acesso aos membros da equipe de desenvolvimento, para que os mesmos possam visualizar o que foi planejado para ser desenvolvido. |
| RF6 | Geração da documentação | Deve ser possível gerar a especificação na forma de um documento, contendo todos os dados registrados do projeto. |
| RF7 | Controle de Atas | Deve ser possível o gerente de projetos registrar um histórico de reuniões com o cliente durante o processo de construção do projeto. |
| RF8 | Mapeamento de casos de uso e atores | O sistema deve ser capaz de mapear os relacionamentos que os casos de uso terão com os atores, criando um diagrama de contexto automaticamente. Também deve gerar uma tabela de rastreabilidade de todos os casos de uso com seus requisitos, e uma outra tabela contendo todos os atores identificados. |

### Requisitos não funcionais

| ID | Requisito | Descrição |
| ------------- |:-------------:| :-------------:|
| RNF1 | Ambiente  | O sistema deve funcionar em ambiente Web, sendo compatível com os principais navegadores do momento |
| RNF2 | Linguagem | O sistema deve ser desenvolvido utilizando-se a linguagem PHP, com os frameworks Laravel e Bootstrap |
| RNF3 | Banco de dados | O sistema deve utilizar o banco de dados MySQL |
| RNF4 | Desempenho | O sistema deve ser construído para funcionar com 25 usuários simultâneos |
| RNF5 | Segurança | O sistema deve restringir o acesso por meio de emails e senhas. Deve-se ter um controle no registro de senha, de forma a impedir o uso de senhas consideradas fáceis. Os emails devem ser únicos no sistema |
| RNF6 | Usabilidade | Um usuário com conhecimento básico em informática e conhecimento nos conceitos de requisitos deveria ser capaz de operar o sistema sem nenhum curso. O sistema deve ser auto intuitivo e auto explicativo. Deve ser simples o suficiente a ponto de facilitar o aprendizado de um estudante de Eng. de Software a construir uma documentação de requisitos de software |

### Detalhamento dos requisitos
#### Diagrama de contexto

![Diagrama de contexto](https://github.com/filipeas/reqm/blob/master/Documenta%C3%A7%C3%A3o/Diagrama%20de%20contexto.png)

### Casos de uso
| ID | Caso de uso | Requisito associado | Descrição |
| ------------- |:-------------:| :-------------:| :-------------:|
| UC1 | Gestão de Requisitos | RF1 | Cadastro de requisitos funcionais e não funcionais associados ao projeto |
| UC2 | Gestão de Membros | RF1 | Cadastro (liberação de acesso) de todos os envolvidos no projeto |
| UC3 | Gestão de Casos de Uso | RF2 | Cadastro dos casos de uso de cada requisito funcional do projeto |
| UC4 | Gestão de Atores | RF2 | Cadastro dos atores e definição do mapeamento dos atores com seus respectivos casos de uso que irão interagir no projeto |
| UC5 | Revisão | RF3 | Revisão de um requisito ou de um caso de uso, observando os critérios pré-estabelecidos no projeto para a revisão |
| UC6 | Gestão de Critérios de Revisão | RF3 | Cadastro de critérios a serem utilizados em uma revisão |
| UC7 | Gestão de Projetos | RF5 | Cadastro de um projeto, com definição do seu gerente, feito pelo administrador do sistema |
| UC8 | Gestão de Gerentes | RF5 | Cadastro de um gerente de projeto, feito pelo administrador do sistema |
| UC9 | Controle de Projetos | RF5 | Controle do projeto, com detalhamento de informações sobre o mesmo, feito pelo gerente do projeto |
| UC10 | Geração da especificação | RF6, RF4 | Geração da especificação de requisitos, utilizando um formato pré-definido, contendo todos os dados registrados no projeto. Será usado para apresentar dados aos membros |
| UC11 | Relatório de Acompanhamento | RF4, RF6 | Emissão de um relatório contendo uma indicação do estado do projeto, a partir do estado de cada caso de uso que o compõe |
| UC12 | Geração da documentação final | RF6 | Emissão da documentação final contendo todos os dados inseridos sobre o projeto |
| UC13 | Gestão de atas | RF7 | Gerenciar registros na ata de visitas técnicas junto ao cliente |
| UC14 | Tabela de rastreabilidade | RF8 | Mapeamento dos requisitos a seus respectivos casos de uso, e os atores a seus respectivos casos de uso. A partir do mapeamento, gerar um diagrama de contexto de todos os relacionamentos mapeados |

### Atores
| Nº | Ator | Descrição |
| ------------- |:-------------:| :-------------:|
| 1 | Administrador | Responsável pelo controle do uso do sistema, liberando acesso aos Gerentes a partir do cadastramento de um projeto. Tem o poder de assumir as funções dos outros atores |
| 2 | Gerente | Responsável pelo controle de um projeto, definindo a equipe e suas tarefas. Define critérios de revisão e controla registros na ata. Pode assumir as funções do Eng. de requisitos |
| 3 | Engenheiro de Requisito | Técnico com formação em Engenharia de Software, capaz de identificar e descrever requisitos, utilizando as prescrições de Engenharia de Requisitos existentes e implementadas no sistema |
| 4 | Membro | Pessoa que faz parte da equipe que trabalha no projeto. Só visualiza as informações e progresso do projeto |
| 5 | Cliente | Clientes de um projeto, normalmente responsável pelo fornecimento de informações para moldagem do produto. Só visualiza as informações e progresso do projeto |