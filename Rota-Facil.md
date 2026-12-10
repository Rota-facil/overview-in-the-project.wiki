
# Rota Fácil

![Rota Fácil](images/logo.jpg)

## Introdução

O Rota Fácil é um sistema de gestão de rotas voltado para o transporte escolar municipal, desenvolvido para auxiliar prefeituras na organização, gerenciamento e acompanhamento das viagens escolares.

O sistema centraliza as informações relacionadas a rotas, veículos, motoristas, estudantes, instituições e pontos de embarque, facilitando a comunicação entre os envolvidos e proporcionando maior controle sobre as operações do transporte escolar.

Além das funcionalidades de gerenciamento, o sistema dispõe de recursos de inteligência artificial, análise de rotas e integração com o agente inteligente Radar.

## Escopo

* Autenticação e controle de acesso por perfil;
* Gerenciamento de prefeituras, usuários e motoristas;
* Gerenciamento de rotas, veículos, instituições e pontos de embarque;
* Gerenciamento e acompanhamento de viagens;
* Inscrição de estudantes em viagens e check-in via QR Code;
* Avaliações entre motoristas e estudantes;
* Gerenciamento e validação de documentos;
* Notificações e auditoria das operações;
* Geração de relatórios em PDF;
* Análise inteligente de rotas e geração de mapas de calor;
* Gerenciamento do sistema por meio do agente inteligente Radar, integrado via MCP.

## Atores do sistema

| Ator | Responsabilidade |
| --- | --- |
| Aluno (STUDENT) | Consultar viagens, realizar inscrições, check-in, avaliações e gerenciar documentos. |
| Motorista (DRIVER) | Gerenciar a execução das viagens, consultar passageiros e realizar avaliações. |
| Prefeitura (ADMIN) | Gerenciar os recursos e as operações do transporte escolar municipal. |
| Gestor (SUPERUSER) | Gerenciar prefeituras parceiras e administrar recursos do sistema conforme suas permissões. |

## Requisitos Funcionais (RF)

* Permitir autenticação e gerenciamento de usuários;
* Controlar o acesso conforme os perfis e permissões;
* Permitir o gerenciamento de prefeituras;
* Permitir o gerenciamento de motoristas e veículos;
* Permitir o gerenciamento de instituições e pontos de embarque;
* Permitir o gerenciamento de rotas e viagens;
* Permitir a inscrição e o cancelamento da participação em viagens;
* Permitir o check-in de estudantes via QR Code;
* Permitir o início, finalização e cancelamento de viagens;
* Enviar notificações sobre eventos relevantes;
* Permitir avaliações entre usuários;
* Registrar automaticamente eventos de auditoria;
* Permitir a geração de relatórios;
* Permitir o gerenciamento e a validação de documentos;
* Permitir análises inteligentes de rotas e pontos de embarque;
* Permitir o gerenciamento do sistema por meio do agente Radar.

## Requisitos Não Funcionais (RNF)

* Disponibilidade mínima de 95% durante o horário de utilização;
* Interface responsiva, clara e intuitiva;
* Autenticação e autorização obrigatórias para recursos protegidos;
* Isolamento das informações entre prefeituras;
* Persistência em banco de dados PostgreSQL com extensão PostGIS;
* Rastreabilidade das operações por meio de auditoria;
* Organização do backend em módulos com responsabilidades definidas;
* Versionamento do banco de dados utilizando Flyway;
* Infraestrutura auxiliar containerizada utilizando Docker.

## Diagramas auxiliares

### Diagrama de casos de uso

O diagrama representa as funcionalidades do sistema e suas relações com os quatro atores: Aluno, Motorista, Prefeitura e Gestor.

![Diagrama de casos de uso](images/casos-de-uso.jpeg)

### Modelo lógico do banco de dados

O modelo lógico representa a estrutura de persistência do monólito modular, utilizando PostgreSQL e PostGIS.

A versão apresentada contempla 35 tabelas, 259 colunas e 44 chaves estrangeiras, consolidadas a partir de 46 migrações Flyway.

![Modelo lógico do banco de dados](images/modelo-logico.png)

### Diagramas de classes

Os diagramas de classes foram organizados por módulo, representando as entidades, seus atributos, operações e relacionamentos.

<details>
<summary>Audit</summary>

![Diagrama de classes Audit](images/classes-audit.png)

</details>

<details>
<summary>Files</summary>

![Diagrama de classes Files](images/classes-files.png)

</details>

<details>
<summary>Interactions</summary>

![Diagrama de classes Interactions](images/classes-interactions.png)

</details>

<details>
<summary>Journey</summary>

![Diagrama de classes Journey](images/classes-journey.png)

</details>

<details>
<summary>Notification</summary>

![Diagrama de classes Notification](images/classes-notification.png)

</details>

<details>
<summary>Places</summary>

![Diagrama de classes Places](images/classes-places.png)

</details>

<details>
<summary>Prefectures</summary>

![Diagrama de classes Prefectures](images/classes-prefectures.png)

</details>

<details>
<summary>Security</summary>

![Diagrama de classes Security](images/classes-security.png)

</details>

<details>
<summary>Users</summary>

![Diagrama de classes Users](images/classes-users.png)

</details>

<details>
<summary>Vehicles</summary>

![Diagrama de classes Vehicles](images/classes-vehicles.png)

</details>

## Arquitetura Geral

O Rota Fácil foi inicialmente desenvolvido utilizando uma arquitetura de microsserviços. Durante a evolução do projeto, o sistema foi remodelado para uma arquitetura de monólito modular, visando reduzir a complexidade operacional e preservar a separação de responsabilidades entre os domínios.

O backend utiliza Java 21 e Spring Boot, sendo organizado em 16 módulos Maven integrados a uma única aplicação. A comunicação entre os módulos ocorre por meio de interfaces, chamadas internas e eventos da aplicação.

A persistência é centralizada em um banco PostgreSQL com extensão PostGIS, enquanto o armazenamento de arquivos utiliza MinIO. As integrações externas contemplam serviços de inteligência artificial, autenticação e processamento de informações geográficas.

### Organização dos módulos

![Estrutura dos módulos](images/estrutura-modulos.png)

| Módulo | Responsabilidade |
| --- | --- |
| Annotations | Anotações compartilhadas. |
| Application | Inicialização e integração dos módulos. |
| Audit | Registro de auditoria. |
| Client-http | Integrações com serviços externos. |
| Files | Gerenciamento de arquivos e documentos. |
| Interactions | Avaliações entre usuários. |
| Journey | Gerenciamento de rotas e viagens. |
| MCP | Integração com o agente inteligente Radar. |
| Messaging | Contratos de eventos internos. |
| Notification | Gerenciamento de notificações. |
| Places | Instituições e pontos de embarque. |
| Prefectures | Gerenciamento de prefeituras. |
| Reports | Geração de relatórios. |
| Security | Autenticação e autorização. |
| Users | Gerenciamento de usuários. |
| Vehicles | Gerenciamento de veículos. |

### Justificativa da escolha por monólito modular

* **Separação de responsabilidades:** organização das regras de negócio em módulos especializados.
* **Simplificação da infraestrutura:** redução da quantidade de serviços independentes necessários à execução do backend.
* **Comunicação interna:** redução da necessidade de chamadas de rede entre os domínios.
* **Integridade dos dados:** utilização de um banco centralizado, com relacionamentos e transações locais.
* **Manutenibilidade:** facilidade na implementação, manutenção e realização de testes por módulo.

### Tecnologias utilizadas

| Tecnologia | Finalidade |
| --- | --- |
| Java 21 e Spring Boot | Desenvolvimento do backend. |
| Maven | Gerenciamento de módulos e dependências. |
| Spring Security, JWT e OAuth2 | Autenticação e autorização. |
| PostgreSQL e PostGIS | Persistência e processamento de dados geográficos. |
| Flyway | Migrações do banco de dados. |
| MinIO | Armazenamento de arquivos. |
| OSRM | Processamento de trajetos e distâncias. |
| MCP | Integração com o agente Radar. |
| Docker e Docker Compose | Infraestrutura e containerização. |
