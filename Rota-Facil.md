# Rota Fácil

![Identidade visual do Rota Fácil](images/logo.jpg)

## Introdução

O Rota Fácil é um sistema de gestão de rotas voltado para o transporte escolar municipal, desenvolvido para apoiar prefeituras na organização e no acompanhamento das viagens realizadas pelos veículos que transportam estudantes. Seu objetivo é centralizar as informações relacionadas ao transporte escolar e facilitar a comunicação entre gestores, administradores municipais, motoristas e alunos.

O sistema permite que motoristas consultem os trajetos, as paradas previstas e os alunos associados a cada viagem, enquanto os estudantes podem consultar as viagens disponíveis, realizar inscrições e acompanhar o transporte.

A centralização das informações permite que a administração municipal acompanhe indicadores operacionais, gerencie os recursos utilizados no transporte escolar e identifique possíveis atrasos ou irregularidades. O sistema também dispõe de funcionalidades de gerenciamento de documentos, auditoria, notificações, geração de relatórios e integração com o agente inteligente Radar.

## O escopo

* Autenticação e controle de acesso por perfil: Gestor (SUPERUSER), Prefeitura (ADMIN), Motorista (DRIVER) e Aluno (STUDENT), com vínculo municipal conforme as regras de cada perfil;
* Gerenciamento de prefeituras e solicitações de adesão ao sistema;
* Gerenciamento de rotas, veículos, motoristas, instituições e pontos de embarque;
* Gestão de viagens: início, finalização e cancelamento, inscrição e cancelamento de participação, acompanhamento do trajeto, controle de presença e geração de relatórios em PDF;
* Check-in de estudantes via QR Code, conforme as regras da viagem ativa;
* Notificações de eventos relevantes, incluindo cancelamento de viagens;
* Auditoria automática das alterações relevantes de estado;
* Gerenciamento de perfis de usuários;
* Avaliações entre estudantes e motoristas;
* Gerenciamento e validação de documentos;
* Análise inteligente de rotas e geração de mapas de calor de pontos de embarque;
* Gerenciamento do sistema por meio do agente inteligente Radar, integrado via Model Context Protocol (MCP).

O sistema utiliza uma arquitetura de monólito modular, desenvolvida em Java com Spring Boot e organizada em módulos Maven que representam diferentes responsabilidades e domínios de negócio.

A persistência é centralizada em um banco de dados PostgreSQL com extensão PostGIS, enquanto a comunicação interna ocorre por meio de interfaces, chamadas entre componentes e eventos da aplicação. A infraestrutura auxiliar utiliza Docker e Docker Compose.

## Atores e responsabilidades

| Ator | Perfil | Responsabilidades |
| --- | --- | --- |
| Aluno | STUDENT | Gerenciar perfil, consultar viagens, inscrever-se, cancelar participação, realizar check-in, avaliar motoristas e gerenciar documentos conforme permissões. |
| Motorista | DRIVER | Consultar viagens e passageiros, iniciar, finalizar e cancelar viagens, avaliar estudantes e gerenciar documentos conforme permissões. |
| Prefeitura | ADMIN | Administrar recursos municipais, motoristas, veículos, rotas, instituições, pontos de embarque, viagens, documentos e indicadores. |
| Gestor | SUPERUSER | Gerenciar prefeituras, avaliar solicitações de adesão e utilizar o agente Radar conforme autorização. |

O motorista é representado pela entidade `UserEntity`, com o perfil `DRIVER`, não existindo uma entidade independente para sua representação. O vínculo com a prefeitura depende das regras de negócio e do perfil de acesso, considerando que o Gestor possui atribuições globais.

## Requisitos Funcionais — RF

* Permitir diferentes níveis de acesso para usuários, considerando os perfis Gestor, Prefeitura, Motorista e Aluno;
* Permitir o cadastro de usuários, informando os dados pessoais e a prefeitura correspondente, quando aplicável;
* Permitir a edição, desativação e exclusão de usuários, respeitando os níveis de acesso definidos;
* Vincular os usuários às respectivas prefeituras, conforme as regras de negócio;
* Permitir o cadastro, consulta, atualização e gerenciamento de prefeituras;
* Permitir a avaliação das solicitações de adesão de prefeituras ao sistema;
* Permitir que alunos visualizem viagens disponíveis de sua prefeitura, com horários, rotas e paradas;
* Permitir que alunos se inscrevam em viagens;
* Permitir que alunos cancelem sua participação em viagens;
* Permitir o check-in de alunos via QR Code;
* Permitir o gerenciamento de viagens pelo perfil Prefeitura;
* Permitir que motoristas visualizem as viagens do dia atribuídas a eles;
* Permitir que motoristas iniciem, acompanhem, finalizem e cancelem viagens, conforme as regras de negócio;
* Exigir justificativa para o cancelamento de viagens;
* Enviar notificações sobre eventos relevantes relacionados ao transporte escolar;
* Permitir o gerenciamento de rotas;
* Permitir o gerenciamento de veículos;
* Permitir o gerenciamento de motoristas;
* Permitir o gerenciamento de instituições;
* Permitir o gerenciamento de pontos de embarque;
* Registrar automaticamente eventos de auditoria relacionados às operações relevantes do sistema;
* Impedir que usuários alterem ou removam registros de auditoria;
* Exibir informações dos perfis de usuários, respeitando as permissões de acesso;
* Permitir avaliações entre estudantes e motoristas;
* Permitir a geração de relatórios relacionados ao transporte escolar;
* Permitir a geração de mapas de calor e análises inteligentes relacionadas às rotas;
* Permitir o gerenciamento e a validação de documentos;
* Permitir a consulta e o gerenciamento de recursos do sistema por meio do agente inteligente Radar, respeitando as permissões de acesso.

## Requisitos Não Funcionais / de Qualidade

* Sistema acessível via navegador web, em dispositivos desktop e mobile;
* Disponibilidade mínima de 95% durante o horário de utilização;
* Armazenamento em banco de dados relacional PostgreSQL, com suporte a dados geográficos por meio da extensão PostGIS;
* Seguir boas práticas de usabilidade, disponibilizando interfaces claras e intuitivas, com cores e ícones consistentes;
* Garantir autenticação e autorização dos usuários por meio dos mecanismos de segurança disponibilizados pela aplicação;
* Restringir o acesso aos recursos do sistema conforme os papéis e permissões atribuídos;
* Garantir o isolamento das informações relacionadas às diferentes prefeituras;
* Registrar as operações sensíveis em uma estrutura centralizada de auditoria, garantindo a rastreabilidade;
* Manter a separação de responsabilidades entre os módulos da aplicação;
* Utilizar eventos internos para reduzir o acoplamento entre os diferentes domínios do sistema;
* Disponibilizar armazenamento de arquivos por meio de serviço de armazenamento de objetos compatível com S3;
* Utilizar versionamento e controle das alterações do banco de dados por meio de migrações Flyway;
* Disponibilizar a infraestrutura auxiliar em ambiente containerizado, utilizando Docker e Docker Compose;
* Permitir a manutenção e evolução dos módulos de forma organizada, preservando a integridade das regras de negócio.

## Diagramas auxiliares

### Diagrama de casos de uso

![Diagrama de casos de uso do Rota Fácil](images/casos-de-uso.jpeg)

O diagrama de casos de uso representa as funcionalidades disponibilizadas pelo Rota Fácil e suas interações com os quatro atores do sistema: Aluno, Motorista, Prefeitura e Gestor.

As funcionalidades são distribuídas conforme as responsabilidades e permissões de cada perfil, incluindo o gerenciamento de documentos e a utilização do agente inteligente Radar.

O Radar, representado no diagrama como assistente de consulta, também disponibiliza operações de gerenciamento por meio das ferramentas MCP.

### Modelo lógico do banco de dados

![Modelo lógico do banco de dados do Rota Fácil](images/modelo-logico.png)

O modelo lógico representa a estrutura relacional utilizada pelo Rota Fácil após a migração para a arquitetura de monólito modular.

O banco de dados utiliza PostgreSQL com extensão PostGIS, permitindo o armazenamento de informações operacionais e geográficas relacionadas ao transporte escolar.

A estrutura apresentada foi consolidada a partir de 46 migrações Flyway, compreendidas entre as versões V1.0.0 e V1.3.15.

| Indicador | Quantidade |
| --- | ---: |
| Tabelas | 35 |
| Colunas | 259 |
| Chaves estrangeiras | 44 |
| Migrações | 46 |

As tabelas estão organizadas de acordo com os seguintes domínios:

* Prefeituras;
* Usuários e avaliações;
* Instituições e pontos de embarque;
* Veículos;
* Rotas e viagens;
* Arquivos e documentos;
* Segurança e OAuth2;
* Auditoria e notificações.

Diferentemente da arquitetura anterior, os domínios utilizam uma estrutura centralizada de persistência, permitindo o estabelecimento de relacionamentos entre as entidades por meio de chaves estrangeiras e restrições de integridade referencial.

## Diagramas de classes

A representação dos diagramas de classes do Rota Fácil foi dividida por módulos para proporcionar maior legibilidade e facilitar a compreensão das responsabilidades de cada domínio.

Os diagramas apresentam as entidades JPA, seus atributos, operações de negócio e associações locais. Os tipos pertencentes a outros módulos podem ser representados nos atributos das entidades, sem que todas as dependências sejam desenhadas.

Atualmente, o Rota Fácil é organizado nos seguintes módulos:

![Estrutura dos módulos do Rota Fácil](images/estrutura-modulos.png)

### Annotations

Módulo responsável por reunir anotações Java compartilhadas entre os demais módulos da aplicação, como a anotação `@UseCase`.

Não possui entidades JPA próprias.

### Application

Módulo responsável pela inicialização e integração da aplicação. Reúne os artefatos JAR dos demais módulos e permite sua execução como um único processo.

Não possui entidades JPA próprias.

### Audit

Módulo responsável pelo registro e gerenciamento das informações de auditoria relacionadas às operações realizadas pelos usuários do sistema.

A entidade `AuditEventEntity` mantém informações sobre a ação executada, o recurso afetado, o usuário responsável, a prefeitura, o resultado da operação e os dados relacionados às alterações realizadas.

![Diagrama de classes do módulo Audit](images/classes-audit.png)

[Visualizar diagrama em tamanho original](images/classes-audit.png)

### Client-http

Módulo responsável pelas chamadas HTTP para serviços externos. Reúne os contratos de integração com inteligência, utilizados pelo Radar, pela interpretação de rotas e pelo mapa de calor, além do cliente OSRM para consultar distâncias e trajetos.

Não possui entidades JPA próprias.

### Files

Módulo responsável pelo gerenciamento de arquivos e documentos, incluindo seus metadados, armazenamento no MinIO e avaliação de documentos.

As entidades associam arquivos a rotas, veículos, instituições e pontos de embarque. Parte delas reutiliza `FileEntity` por meio de `FileComposition`. Os documentos de solicitação de adesão de uma prefeitura mantêm seus próprios metadados.

![Diagrama de classes do módulo Files](images/classes-files.png)

[Visualizar diagrama em tamanho original](images/classes-files.png)

### Interactions

Módulo responsável pelas avaliações entre usuários do sistema.

A entidade `FeedBackEntity` registra quem enviou e quem recebeu a avaliação, além do comentário, da nota e da data de criação. Os participantes são referenciados como usuários do módulo Users.

![Diagrama de classes do módulo Interactions](images/classes-interactions.png)

[Visualizar diagrama em tamanho original](images/classes-interactions.png)

### Journey

Módulo responsável pelo planejamento das rotas e pela operação das viagens.

Reúne as rotas, suas associações com instituições e pontos de embarque, a recorrência de veículos e as interpretações de rota.

Também mantém as viagens, os passageiros, a presença, o histórico de estados e os registros de locais visitados.

![Diagrama de classes do módulo Journey](images/classes-journey.png)

[Visualizar diagrama em tamanho original](images/classes-journey.png)

### MCP

Módulo que disponibiliza operações do Rota Fácil como ferramentas MCP, utilizadas na integração com inteligência.

Também recebe perguntas do Radar e encaminha as solicitações ao serviço de inteligência, aproveitando os casos de uso dos demais módulos para executar operações sobre os recursos do sistema.

Não possui entidades JPA próprias.

### Messaging

Módulo que reúne os eventos internos e os contratos compartilhados na comunicação entre os módulos.

Seus eventos representam acontecimentos como criação de usuário, desativação de prefeitura e início, cancelamento ou conclusão de viagem.

Não possui entidades JPA próprias.

### Notification

Módulo responsável pelo envio de e-mails e pelo registro das notificações do sistema.

A entidade `NotificationEntity` mantém o destinatário, o tipo da notificação, o título, a mensagem, a prioridade, a situação de leitura e a data de criação.

O destinatário e o recurso relacionado são identificados por UUID e pelos respectivos tipos.

![Diagrama de classes do módulo Notification](images/classes-notification.png)

[Visualizar diagrama em tamanho original](images/classes-notification.png)

### Places

Módulo responsável pelo cadastro das instituições e dos pontos de embarque.

As entidades `InstitutionEntity` e `BoardPointEntity` mantêm o nome, as coordenadas geográficas, a identificação da prefeitura e a situação de ativação.

Esses locais são utilizados no planejamento das rotas e na execução das viagens.

![Diagrama de classes do módulo Places](images/classes-places.png)

[Visualizar diagrama em tamanho original](images/classes-places.png)

### Prefectures

Módulo responsável pelo gerenciamento das prefeituras e das solicitações de adesão ao sistema.

A entidade `PrefectureEntity` representa a prefeitura cadastrada, enquanto `PrefectureApplicationEntity` reúne os dados institucionais, as informações do responsável e a situação de avaliação da solicitação.

Esse cadastro participa da separação dos dados de cada prefeitura.

![Diagrama de classes do módulo Prefectures](images/classes-prefectures.png)

[Visualizar diagrama em tamanho original](images/classes-prefectures.png)

### Reports

Módulo responsável pela geração dos relatórios PDF de presença diária e de viagens canceladas, filtrados por período e prefeitura.

Consulta os registros do módulo Journey e utiliza o módulo Files para armazenar os arquivos gerados.

Não possui entidades JPA próprias.

### Security

Módulo responsável pela autenticação e pela proteção do acesso ao sistema, incluindo login, JWT e o fluxo de autenticação com Google.

A entidade `UserTokenEntity` mantém os tokens de acesso e renovação associados ao usuário.

A entidade `TokenCompleteGoogleLoginEntity` guarda o token temporário e sua expiração para a conclusão do login com Google.

![Diagrama de classes do módulo Security](images/classes-security.png)

[Visualizar diagrama em tamanho original](images/classes-security.png)

### Users

Módulo responsável pelo cadastro e gerenciamento dos usuários.

A entidade `UserEntity` reúne dados pessoais, vínculo com a prefeitura, perfil, situação, pontuação e contadores de viagens.

Alunos, motoristas, administradores e superusuários são diferenciados pelo perfil. O motorista é representado por `UserEntity` com o perfil `DRIVER`.

![Diagrama de classes do módulo Users](images/classes-users.png)

[Visualizar diagrama em tamanho original](images/classes-users.png)

### Vehicles

Módulo responsável pelo gerenciamento da frota.

A entidade `VehicleEntity` mantém a placa, a capacidade, o tipo do veículo, a situação operacional, a identificação da prefeitura e o motorista associado.

Esses veículos são utilizados no planejamento das rotas e na realização das viagens.

![Diagrama de classes do módulo Vehicles](images/classes-vehicles.png)

[Visualizar diagrama em tamanho original](images/classes-vehicles.png)

## Arquitetura Geral

O Rota Fácil foi desenvolvido inicialmente utilizando uma arquitetura de microsserviços, na qual os diferentes domínios de negócio eram distribuídos entre serviços independentes.

Durante a evolução do projeto, a arquitetura foi remodelada para um monólito modular, com o objetivo de simplificar a infraestrutura, reduzir a complexidade operacional e preservar a separação de responsabilidades entre os domínios.

A arquitetura atual utiliza Java e Spring Boot, com organização em múltiplos módulos Maven integrados a uma única aplicação backend.

Cada módulo possui responsabilidades específicas e concentra os componentes relacionados ao seu domínio, incluindo regras de negócio, casos de uso, entidades, repositórios e interfaces de comunicação, conforme sua finalidade.

A comunicação entre os módulos ocorre por meio de chamadas internas, interfaces e eventos da aplicação, substituindo a necessidade de comunicação HTTP e mensageria distribuída entre os antigos microsserviços.

A persistência dos dados é centralizada em um banco PostgreSQL com extensão PostGIS. Essa organização permite estabelecer relacionamentos diretos entre entidades de diferentes domínios, utilizar mecanismos de integridade referencial e reduzir a necessidade de replicação de informações.

A aplicação mantém integrações externas necessárias ao funcionamento do sistema, incluindo armazenamento de objetos, serviços de inteligência artificial, autenticação, processamento de informações geográficas e envio de notificações.

A arquitetura modular também permite a integração do agente inteligente Radar por meio do Model Context Protocol (MCP), disponibilizando ferramentas que possibilitam consultar e executar operações sobre os recursos do sistema.

### Organização dos módulos

| Módulo | Responsabilidade |
| --- | --- |
| annotations | Anotações Java compartilhadas. |
| application | Inicialização, configuração e integração dos módulos. |
| audit | Registro e consulta dos eventos de auditoria. |
| client-http | Integrações HTTP com serviços externos. |
| files | Armazenamento, gerenciamento e validação de documentos. |
| interactions | Interações e avaliações entre usuários. |
| journey | Gerenciamento de rotas, viagens e participação dos estudantes. |
| mcp | Ferramentas MCP e integração com o agente Radar. |
| messaging | Contratos de eventos internos. |
| notification | Processamento de notificações e envio de comunicações. |
| places | Gerenciamento de instituições e pontos de embarque. |
| prefectures | Gerenciamento de prefeituras e solicitações de adesão. |
| reports | Geração de relatórios. |
| security | Autenticação, autorização e mecanismos de segurança. |
| users | Gerenciamento de usuários e perfis. |
| vehicles | Gerenciamento da frota de transporte escolar. |

### Tecnologias utilizadas

| Tecnologia | Finalidade |
| --- | --- |
| Java 21 | Linguagem de desenvolvimento do backend. |
| Spring Boot | Desenvolvimento e configuração da aplicação. |
| Spring Security | Autenticação e autorização. |
| Spring Data JPA | Acesso e persistência de dados. |
| Hibernate | Mapeamento objeto-relacional. |
| Maven | Gerenciamento de dependências, módulos e build. |
| PostgreSQL | Banco de dados relacional. |
| PostGIS | Armazenamento e processamento de dados geográficos. |
| Flyway | Versionamento das alterações do banco de dados. |
| MinIO | Armazenamento de arquivos e documentos. |
| JWT | Representação de tokens de autenticação. |
| OAuth2 | Integração com mecanismos de autorização e autenticação. |
| OSRM | Consulta de distâncias e trajetos. |
| MCP | Integração de ferramentas do sistema com agentes inteligentes. |
| Docker | Containerização da infraestrutura auxiliar. |
| Docker Compose | Organização dos serviços de infraestrutura. |
| JUnit | Implementação e execução de testes unitários. |
| Mockito | Isolamento de dependências nos testes unitários. |
| Grafana k6 | Implementação e execução de testes de desempenho. |

## Justificativa da escolha por monólito modular

### a) Separação de responsabilidades por domínio

A arquitetura mantém a divisão do sistema em módulos especializados, permitindo que as regras de negócio sejam organizadas conforme suas responsabilidades.

Essa separação facilita a manutenção, a implementação de funcionalidades e a identificação de problemas, sem exigir que cada domínio seja executado como um serviço independente.

### b) Redução da complexidade operacional

A centralização do backend em uma única aplicação reduz a quantidade de serviços que precisam ser configurados, implantados e monitorados.

Componentes anteriormente utilizados para descoberta de serviços, roteamento interno e comunicação distribuída deixam de ser necessários para a integração dos módulos do backend.

### c) Simplificação da comunicação interna

A comunicação entre os módulos ocorre dentro da própria aplicação, por meio de interfaces, chamadas entre componentes e eventos internos.

Essa abordagem reduz a necessidade de requisições de rede entre domínios e parte da complexidade relacionada à serialização de mensagens, disponibilidade de serviços e sincronização distribuída.

### d) Consistência e integridade dos dados

A utilização de um banco de dados centralizado permite estabelecer relacionamentos entre entidades de diferentes domínios, utilizando chaves estrangeiras, restrições de integridade e transações locais.

Essa organização reduz a necessidade de manter réplicas de informações entre bancos independentes e facilita a implementação de operações que envolvem diferentes módulos.

### e) Facilidade de manutenção e testes

A organização modular favorece a implementação de testes unitários direcionados às responsabilidades de cada domínio, permitindo validar casos de uso, serviços, componentes e regras de negócio de forma isolada.

A execução integrada da aplicação também simplifica a realização de testes de desempenho e a investigação de problemas relacionados à comunicação entre módulos.

### f) Adequação à infraestrutura disponível

A arquitetura de monólito modular reduz a quantidade de processos necessários para executar o backend, simplificando a utilização dos recursos computacionais disponíveis nos ambientes de desenvolvimento e implantação.

Embora a arquitetura não ofereça escalabilidade independente por módulo da mesma forma que os microsserviços, ela preserva a organização interna necessária para a evolução do sistema e permite o escalonamento da aplicação como uma unidade.

A escolha pelo monólito modular representa uma adequação arquitetural às necessidades atuais do Rota Fácil, considerando a complexidade do domínio, a infraestrutura disponível e a manutenção do projeto.

## Modelos C4

A documentação arquitetural do Rota Fácil utiliza o modelo C4 para representar a estrutura do sistema em diferentes níveis de abstração.

### Diagrama de contexto

Representa o Rota Fácil, seus atores e as integrações externas necessárias ao funcionamento do sistema.

Os atores são Aluno, Motorista, Prefeitura e Gestor.

### Diagrama de containers

Representa as aplicações clientes, a aplicação backend organizada como monólito modular, o banco de dados PostgreSQL/PostGIS, o serviço de armazenamento de objetos e as integrações externas.

Diferentemente da arquitetura anterior, os módulos de negócio não são representados como containers independentes, pois integram uma única aplicação backend.

### Diagrama de componentes

Representa a organização interna da aplicação backend, evidenciando os módulos responsáveis pela autenticação, gerenciamento de usuários, prefeituras, lugares, veículos, viagens, arquivos, avaliações, notificações, relatórios, auditoria e integração com o agente Radar.

A comunicação entre os componentes ocorre por meio de interfaces, chamadas internas e eventos da aplicação.

Os diagramas C4 da arquitetura anterior encontram-se desatualizados e devem ser substituídos por representações da arquitetura atual.

## Agente inteligente Radar

O Radar é um agente inteligente integrado ao Rota Fácil, desenvolvido para auxiliar na consulta e no gerenciamento das informações relacionadas ao transporte escolar municipal.

Sua integração utiliza o Model Context Protocol (MCP), protocolo que permite disponibilizar ferramentas e recursos da aplicação para utilização por agentes de inteligência artificial.

O módulo MCP concentra as ferramentas responsáveis pela integração entre o agente e os casos de uso do backend.

Entre os recursos contemplados pela integração estão:

* Motoristas;
* Veículos;
* Instituições;
* Pontos de embarque;
* Rotas;
* Viagens.

O Radar não se limita à apresentação de respostas textuais. Por meio das ferramentas MCP, o agente pode executar operações disponibilizadas pelo backend, conforme as regras de negócio e os mecanismos de autorização da aplicação.

O módulo MCP também recebe solicitações relacionadas ao Radar e utiliza os contratos do módulo Client-http para comunicação com o serviço de inteligência.

Essa integração preserva a organização modular do sistema, permitindo que as funcionalidades utilizadas pelo agente sejam associadas aos casos de uso dos respectivos domínios, sem exigir a implementação de uma estrutura paralela de gerenciamento.

## Segurança e autenticação

O gerenciamento da autenticação e da autorização é concentrado no módulo Security.

A aplicação utiliza mecanismos de autenticação baseados em JWT, incluindo tokens de acesso e renovação, além do fluxo de autenticação com Google.

O controle de acesso considera os seguintes perfis:

| Perfil | Identificação | Abrangência |
| --- | --- | --- |
| Gestor | SUPERUSER | Administração geral do sistema. |
| Prefeitura | ADMIN | Administração dos recursos municipais. |
| Motorista | DRIVER | Operações relacionadas às viagens atribuídas. |
| Aluno | STUDENT | Operações relacionadas à participação nas viagens. |

As operações devem respeitar as permissões atribuídas ao usuário e o isolamento das informações municipais.

Essas regras também se aplicam às funcionalidades disponibilizadas por meio das ferramentas MCP utilizadas pelo Radar.

## Gerenciamento de documentos

O gerenciamento de arquivos e documentos é realizado pelo módulo Files, utilizando MinIO como serviço de armazenamento de objetos.

A aplicação mantém os metadados dos arquivos no banco de dados relacional, enquanto o conteúdo dos arquivos é armazenado no serviço de objetos.

A estrutura contempla documentos associados aos seguintes recursos:

* Usuários;
* Prefeituras e solicitações de adesão;
* Veículos;
* Instituições;
* Pontos de embarque;
* Rotas.

A entidade `FileEntity` concentra os metadados compartilhados dos arquivos. A interface `FileComposition` permite sua reutilização nas entidades responsáveis pelas associações documentais.

Os documentos relacionados às solicitações de adesão das prefeituras possuem uma estrutura própria de metadados.

O sistema também contempla a avaliação de documentos, permitindo registrar sua situação de validação conforme as regras de negócio.

## Relatórios

O módulo Reports é responsável pela geração de relatórios em PDF relacionados às operações do transporte escolar.

Os relatórios contemplam:

* Presença diária dos estudantes;
* Viagens canceladas.

As informações são consultadas no módulo Journey, considerando os filtros de período e prefeitura.

Os arquivos gerados são armazenados por meio do módulo Files.

## Comunicação interna e eventos

A comunicação entre os módulos do Rota Fácil utiliza eventos internos da aplicação, definidos no módulo Messaging e processados pelos componentes responsáveis por cada domínio.

Essa abordagem substitui a comunicação distribuída anteriormente realizada por meio do RabbitMQ, preservando a separação de responsabilidades entre os módulos do monólito modular.

### Visão geral

Os eventos internos permitem comunicar alterações relevantes de estado e solicitar operações complementares, como o registro de auditoria, o envio de notificações e a atualização de informações relacionadas às viagens.

Os contratos são representados por classes Java compartilhadas entre os módulos da aplicação.

| Domínio | Finalidade dos eventos |
| --- | --- |
| Usuários | Cadastro e alterações no estado das contas. |
| Prefeituras | Avaliação de solicitações de adesão e desativação. |
| Viagens | Início, finalização, cancelamento e alterações operacionais. |
| Notificações | Comunicação de eventos relevantes aos usuários. |
| Lugares | Validação das condições de desativação de instituições e pontos de embarque. |
| Documentos | Comunicação dos resultados das avaliações documentais. |
| Auditoria | Solicitação de registro de operações relevantes. |

### Processamento dos eventos

Os módulos interessados em determinados eventos possuem componentes responsáveis por receber e processar as informações correspondentes.

O módulo Audit processa eventos relacionados às solicitações de auditoria e às alterações de estado das contas dos usuários.

O módulo Notification processa eventos relacionados a usuários, motoristas, prefeituras, documentos e viagens.

O módulo Journey processa eventos relacionados à desativação de prefeituras, exclusão de veículos e validação da desativação de instituições e pontos de embarque.

### Características da comunicação interna

* Os eventos são representados por contratos Java compartilhados;
* A comunicação ocorre no contexto da aplicação backend;
* Não há necessidade de exchanges, routing keys e filas RabbitMQ para os eventos internos apresentados;
* Os módulos mantêm responsabilidades específicas pelo processamento dos eventos;
* A persistência centralizada reduz a necessidade de sincronização de réplicas entre bancos de dados independentes.

O uso de eventos internos contribui para a organização da arquitetura modular, permitindo separar as operações principais das responsabilidades complementares de outros domínios.

A comunicação interna não pressupõe as mesmas garantias de entrega, persistência e reprocessamento oferecidas por um broker de mensagens distribuído.

## Manutenção VACUUM

O Rota Fácil utiliza um banco de dados PostgreSQL centralizado, com extensão PostGIS, responsável pelo armazenamento das informações dos diferentes módulos da aplicação.

O PostgreSQL disponibiliza o mecanismo autovacuum, responsável pela manutenção automática das tabelas, recuperação de espaço reutilizável e atualização das estatísticas utilizadas pelo planejador de consultas.

A execução complementar de VACUUM (ANALYZE) pode ser utilizada como estratégia de manutenção preventiva, considerando o volume de operações de inserção, atualização e exclusão realizadas no banco de dados.

### Banco atendido

Na arquitetura atual, a manutenção é direcionada ao banco PostgreSQL disponibilizado no ambiente local pelo container:

* rota-facil-database

As informações de conexão são definidas por variáveis de ambiente, não sendo necessário inserir credenciais diretamente nos scripts de manutenção.

### Execução manual

A manutenção complementar pode ser realizada por meio do seguinte comando:

```bash
docker exec rota-facil-database sh -c 'vacuumdb --username="$POSTGRES_USER" --dbname="$POSTGRES_DB" --analyze --verbose'
```

### Observações de manutenção

* O VACUUM complementar não substitui o autovacuum nativo do PostgreSQL;
* A execução deve considerar os recursos computacionais disponíveis e o volume de operações realizadas no banco;
* A manutenção deve ser preferencialmente realizada em períodos de menor utilização;
* O VACUUM FULL não deve integrar a manutenção rotineira, pois exige bloqueios mais restritivos e reescreve as tabelas;
* Operações de REINDEX e ajustes nos parâmetros de autovacuum devem ser avaliados separadamente, considerando métricas de desempenho e necessidades operacionais;
* Os scripts e agendamentos utilizados na arquitetura anterior precisam ser adaptados e validados antes de sua utilização na estrutura atual.

## Testes e qualidade de software

A estratégia de testes do Rota Fácil contempla a validação das regras de negócio por meio de testes unitários e a avaliação do comportamento do backend por meio de testes de desempenho.

Os testes foram organizados de acordo com a estrutura modular da aplicação, permitindo a identificação de problemas específicos de cada domínio e a avaliação integrada do sistema.

### Testes unitários

Os testes unitários foram implementados utilizando JUnit e Mockito, contemplando os diferentes módulos da aplicação.

A implementação foi realizada em duas entregas, com ampliação progressiva dos cenários de teste.

| Entrega | Testes implementados | Classes de teste | Fixtures |
| --- | ---: | ---: | ---: |
| Primeira entrega | 479 | 172 | 18 |
| Segunda entrega | 319 | 116 | 4 |
| Total | 798 | 288 | 22 |

### Módulos contemplados

* Annotations;
* Application;
* Audit;
* Client-http;
* Files;
* Interactions;
* Journey;
* MCP;
* Messaging;
* Notification;
* Places;
* Prefectures;
* Reports;
* Security;
* Users;
* Vehicles.

### Resultados dos testes unitários

| Indicador | Resultado |
| --- | ---: |
| Testes executados | 798 |
| Falhas | 0 |
| Erros | 0 |
| Testes ignorados | 0 |
| Classes de teste | 288 |
| Fixtures | 22 |
| Projetos Maven executados com sucesso, incluindo o agregador | 17/17 |
| Commits relacionados às entregas | 293 |

A execução consolidada apresentou sucesso em todos os testes implementados, sem falhas, erros ou testes ignorados.

Durante a implementação, também foi identificado e corrigido um defeito no módulo Files, relacionado ao fluxo de execução de uma estrutura condicional.

A entrega dos testes unitários foi incorporada à branch develop por meio do [Pull Request #3](https://github.com/Rota-facil/Rota-Facil-monolito/pull/3).

Os resultados demonstram a aprovação dos cenários implementados, não representando uma comprovação de cobertura integral de todas as regras de negócio.

## Testes de carga e desempenho

Os testes de desempenho foram implementados utilizando Grafana k6, com o objetivo de avaliar o comportamento do backend diante de diferentes perfis de utilização, considerando a latência das requisições, a estabilidade da aplicação e a ocorrência de falhas.

Os experimentos foram realizados em ambiente local, utilizando uma instância PostgreSQL/PostGIS disponibilizada por Docker e uma massa de dados sintética, sem utilização de dados reais de estudantes ou prefeituras.

A versão avaliada corresponde ao commit `d602fa5`, em 9 de dezembro de 2026.

### Ambiente de execução

| Componente | Especificação |
| --- | --- |
| Sistema operacional | Windows 11 |
| Processador | Intel Celeron 6305 |
| Processadores lógicos | 2 |
| Memória RAM | Aproximadamente 7,73 GB |
| Java | 21 |
| Banco de dados | PostgreSQL 16 / PostGIS |
| Infraestrutura | Docker |
| Ferramenta de testes | Grafana k6 |
| Ambiente | Local |

### Cenários implementados

| Teste | Objetivo |
| --- | --- |
| Smoke Test | Verificar o funcionamento básico dos endpoints e dos fluxos de autenticação. |
| Load Test | Avaliar o comportamento da aplicação sob carga constante. |
| Stress Test | Avaliar o comportamento diante do aumento gradual da concorrência. |
| Breakpoint Test | Investigar a ocorrência de degradação dentro dos limites experimentais estabelecidos. |
| Spike Test | Avaliar o comportamento diante de variações abruptas de carga. |
| Recovery Test | Avaliar a estabilidade da aplicação após os experimentos de carga. |
| Soak Test | Investigar a estabilidade da aplicação durante um período prolongado de utilização. |

### Critérios de avaliação

Para os cenários de carga, foram considerados os seguintes critérios:

| Indicador | Critério |
| --- | --- |
| Latência P95 | Inferior a 500 ms |
| Latência P99 | Inferior a 1.000 ms |
| Taxa de falhas HTTP | Inferior a 1% |
| Taxa de verificações aprovadas | Superior a 99% |

O Smoke Test utilizou critérios específicos de validação, exigindo aprovação de todas as verificações e ausência de falhas HTTP.

### Resultados obtidos

| Teste | VUs máximos observados | Requisições totais | Requisições experimentais | P95 experimental | Resultado |
| --- | ---: | ---: | ---: | ---: | --- |
| Smoke | 1 | 51 | 23 | — | Aprovado |
| Load | 2 | 288 | 260 | 278,69 ms | Aprovado |
| Stress | 3 | 303 | 275 | 310,29 ms | Aprovado |
| Breakpoint | 3 | 259 | 231 | 310,78 ms | Aprovado |
| Spike | 3 | 126 | 98 | 260,34 ms | Aprovado |
| Recovery | 1 | 101 | 73 | 214,22 ms | Aprovado |
| Soak | 1 | 31 | 3 | 710,58 ms | Interrompido |
| Total | 3 | 1.159 | 963 | — | 6 de 7 aprovados |

As requisições totais incluem as operações de preparação dos cenários. As requisições experimentais correspondem às operações realizadas durante a execução efetiva dos testes.

### Indicadores consolidados

| Indicador | Resultado |
| --- | ---: |
| Cenários implementados | 7 |
| Cenários aprovados | 6 |
| Cenários interrompidos | 1 |
| Taxa de aprovação dos cenários | 85,71% |
| Requisições HTTP totais | 1.159 |
| Requisições experimentais | 963 |
| Verificações realizadas | 2.318 |
| Verificações aprovadas | 2.318 |
| Falhas HTTP na rodada consolidada | 0 |
| Concorrência máxima avaliada | 3 usuários virtuais |

### Análise dos resultados

Os resultados demonstraram que a aplicação apresentou comportamento satisfatório nos cenários Smoke, Load, Stress, Breakpoint, Spike e Recovery, considerando os critérios de avaliação e os limites de concorrência estabelecidos.

O Load Test apresentou latência média experimental de 76,72 ms, P95 de 278,69 ms e P99 de 400,09 ms, sem ocorrência de falhas HTTP.

O Stress Test apresentou P95 de 310,29 ms e P99 de 565,59 ms, indicando aumento da latência em relação ao Load Test, mas mantendo os indicadores dentro dos limites estabelecidos.

O Breakpoint Test não atingiu o limite máximo de capacidade da aplicação. Dessa forma, não foi possível determinar o ponto de saturação do backend.

O Recovery Test apresentou P95 de 214,22 ms, demonstrando estabilidade nas condições avaliadas após os experimentos anteriores, sem representar uma recuperação de indisponibilidade efetiva.

### Problemas identificados

#### Falha de autenticação do SUPERUSER

Durante uma execução inicial do Smoke Test, foi identificada uma falha de autenticação relacionada ao perfil SUPERUSER.

A geração do token JWT apresentava uma exceção `NullPointerException` quando o usuário não possuía uma prefeitura associada.

A ocorrência foi identificada no método `generateToken` da classe `JWTService`.

O problema indica uma inconsistência no tratamento do vínculo municipal durante a autenticação de usuários com atribuições globais.

Essa execução inicial não foi incluída nos resultados consolidados da rodada principal de testes.

A identificação do problema não representa confirmação de sua correção definitiva.

#### Interrupção do Soak Test

Na primeira execução do Soak Test, a latência P95 experimental atingiu 710,58 ms, ultrapassando o limite de 500 ms estabelecido para o cenário.

Consequentemente, o teste foi interrompido antes da conclusão do período previsto.

Uma segunda execução foi realizada para investigar o comportamento da aplicação.

| Indicador | Segunda execução |
| --- | ---: |
| Usuários virtuais máximos | 2 |
| Requisições totais | 795 |
| Requisições experimentais | 767 |
| Latência média experimental | 103,58 ms |
| P95 experimental | 350,81 ms |
| P99 experimental | 855,34 ms |
| Latência máxima | 5.000 ms |
| Resultado | Interrompido |

Durante essa execução, foi identificado um timeout no endpoint:

`GET /trips/today?size=10`

Embora os indicadores agregados tenham permanecido dentro dos thresholds estabelecidos, a ocorrência individual interrompeu o cenário antes da duração prevista.

Não foi possível determinar conclusivamente a causa do timeout.

### Limitações dos experimentos

* Os testes foram realizados em ambiente local, com recursos computacionais limitados;
* A concorrência máxima avaliada foi de três usuários virtuais;
* O limite máximo de capacidade da aplicação não foi atingido;
* O Soak Test não foi concluído integralmente;
* Os experimentos não contemplaram a totalidade dos endpoints do backend;
* Os resultados não representam uma comprovação da disponibilidade ou capacidade do ambiente de produção;
* Alterações posteriores à versão avaliada necessitam de novas execuções para validação.

### Versionamento dos testes

Os scripts de desempenho foram organizados em uma estrutura independente do código de produção.

```text
performance-tests/
├── config/
├── helpers/
├── results/
├── scenarios/
├── tests/
│   ├── breakpoint.js
│   ├── load.js
│   ├── recovery.js
│   ├── smoke.js
│   ├── soak.js
│   ├── spike.js
│   └── stress.js
├── tools/
└── .gitignore
```

A implementação contempla configurações compartilhadas, mecanismos de autenticação, validação de respostas HTTP, definição de thresholds, cenários de execução e ferramentas auxiliares de monitoramento e análise.

A entrega foi organizada em nove commits, contemplando 23 arquivos adicionados, sem alterações no código de produção ou nas dependências da aplicação.
