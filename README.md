# **UniHub — Sistema Web de Gerenciamento Acadêmico** 

<p align="center"> <strong>Sistema Web de Gerenciamento Acadêmico desenvolvido como projeto acadêmico</strong> </p> 

⚠️ Aviso sobre este repositório

Este repositório contém uma versão parcial do projeto UniHub.

Inicialmente, o desenvolvimento foi iniciado aqui, utilizado durante as primeiras etapas do projeto. Posteriormente, visando permitir a colaboração entre os integrantes da equipe, o projeto foi migrado para um novo repositório compartilhado.

Por esse motivo, este repositório não contém todos os arquivos, atualizações e registros do desenvolvimento do projeto.

A versão completa do UniHub, incluindo o código-fonte atualizado, o histórico de commits, as contribuições individuais e a relação de colaboradores, está disponível no repositório compartilhado:

[[Repositório completo](https://github.com/unHappyDev/uniHub)]

Este repositório pessoal é mantido como registro complementar do desenvolvimento, preservando parte do trabalho realizado e a documentação das minhas contribuições no projeto.

## **Sobre o projeto** 

O **UniHub** é um sistema web de gerenciamento acadêmico desenvolvido como projeto acadêmico, com o objetivo de aplicar conceitos de desenvolvimento de aplicações web, arquitetura de software, desenvolvimento de APIs, persistência de dados, autenticação, controle de acesso, conteinerização e implantação em ambiente de nuvem. 

O sistema foi desenvolvido utilizando uma arquitetura composta por **frontend, backend e banco de dados relacional** , com comunicação entre as camadas por meio de **API REST** . 

O backend foi desenvolvido utilizando **Java 17 e Spring Boot 3.5.8** , utilizando **Maven** , **Spring Data JPA** e **PostgreSQL** . A aplicação também possui mecanismos de autenticação e controle de acesso de acordo com o perfil do usuário. 

Durante o desenvolvimento, o sistema foi conteinerizado 

utilizando **Docker Compose** , com o backend e banco de dados disponibilizados em ambiente **AWS** , enquanto o frontend foi disponibilizado utilizando **Vercel** . 

**Status:** Projeto acadêmico. Os ambientes de demonstração utilizados durante o desenvolvimento não estão mais disponíveis atualmente. O projeto foi executado novamente em ambiente local para fins de documentação e preservação do trabalho desenvolvido. 

# **Demonstração** 

A aplicação possui diferentes interfaces e funcionalidades de acordo com o perfil do usuário. 

Os principais perfis disponíveis são: 

- **Aluno** 

- **Professor** 

- **Administrador / Secretaria** 

Os screenshots abaixo serão adicionados após a execução local da aplicação. 

## **Autenticação** 

### **Login** 

Tela de autenticação utilizada para acesso ao sistema. 

![Diagrama de Sequência](.github/tela_login.png)

### **Cadastro** 

Tela destinada ao cadastro de novos usuários.

![Diagrama de Sequência](.github/Cadastro_usuarios_1.png)

Ao apertar o botão ```+Cadastro```

![Diagrama de Sequência](.github/Cadastro_usuarios_2.png)

## **Área do aluno** 

O aluno possui acesso às funcionalidades relacionadas às suas próprias informações acadêmicas. 

Entre as principais funcionalidades estão: 

- Visualização dos próprios horarios de aula;

- Visualização de avisos; 

- Consulta dos horários; 

- Consulta das notas; 

- Visualização dos avisos publicados no sistema. 

### **Dashboard do aluno** 

Todas as funções podem ser acessadas direto pelo dashboard atraves de seus widght

![Diagrama de Sequência](.github/Dash_aluno.png)

### **Horários**

Alem de poderem ser vistos pelo deshboard, é possivel ver com mais detalhes os horarios direto em uma tela própria

### **Notas** 

A tela de notas apresenta as avaliações do aluno, incluindo notas de prova e trabalho. A nota final é calculada automaticamente pelo sistema. 

### **Avisos** 

Qualquer aviso postado por qualquer professor ou usuario da secretaria aparecera na tela do dash, para ver mais antigos pode-se acessar a tela propria

## **Área do professor** 

O professor possui acesso às turmas sob sua responsabilidade e às funcionalidades necessárias para o acompanhamento acadêmico dos alunos. 

Entre as principais funcionalidades estão: 

- Visualização das próprias turmas; 

- Visualização da lista de alunos de cada turma; 

- Consulta dos horários; 

- Registro de presença; 

- Lançamento de notas; 

- Publicação de avisos; 

- Visualização dos próprios dados. 

### **Dashboard do professor** 

Assim como o aluno, no dashboard do professor tambem mostra todas as funcionalidades que o professor tem acesso no sistema, oferecendo atalhos com icones

![Diagrama de Sequência](.github/Dash_professor.png)

### **Turmas** 

### **Lista de alunos** 

### **Registro de presença** 

O registro de presença considera o **aluno, a turma e o horário da aula** . O sistema verifica se o aluno realmente possui aula correspondente à turma, ao dia e ao horário informado antes de registrar a presença. 

### **Lançamento de notas** 

O professor pode registrar as notas dos alunos de determinada turma. O sistema trabalha com **nota de prova** e **nota de trabalho** , calculando automaticamente a nota final. 

### **Avisos** 



## **Área administrativa** 

O perfil administrativo, identificado na aplicação como **Secretaria** , possui acesso às funcionalidades de gerenciamento do sistema. Entre suas principais responsabilidades estão: 

- Cadastro e gerenciamento de usuários; 

- Cadastro de cursos; 

- Cadastro de disciplinas; 

- Cadastro de horários; 

- Criação e gerenciamento de turmas; 

- Associação de alunos e professores às disciplinas; 

- Gerenciamento de avisos; 

- Exclusão de registros gerenciados pelo sistema; 

- Consulta dos próprios dados. 

### **Dashboard administrativo** 

![Diagrama de Sequência](.github/Dash_secretaria.png)

### **Gerenciamento de usuários** 

O administrador pode cadastrar usuários dos diferentes perfis disponíveis no sistema: 

- Aluno; 

- Professor; 

- Administrador / Secretaria. 

### **Disciplinas Horários** 

### **Turmas** 

As turmas são entidades próprias do sistema e permitem relacionar disciplinas, professores, alunos e horários. 

### **Avisos**  

# **Funcionalidades** 

## **Autenticação e acesso** 

O sistema possui mecanismos de autenticação e controle de acesso, permitindo disponibilizar diferentes funcionalidades de acordo com o perfil do usuário. 

Entre os fluxos relacionados à autenticação estão: 

- Login; 

- Cadastro; 

- Ativação de conta; 

- Recuperação de senha; 

- Redefinição de senha; 

- Logout; 

- Verificação de sessão; 

- Controle de acesso por perfil. 

## **Aluno** 

O aluno possui acesso restrito às próprias informações acadêmicas. 

- Visualização dos próprios dados; 

- Consulta de horários; 

- Consulta de notas; 

- Visualização de avisos; 

- Acesso somente às informações relacionadas ao próprio perfil acadêmico. 

## **Professor** 

O professor possui acesso às turmas sob sua responsabilidade. 

- Visualização das próprias turmas; 

- Visualização dos alunos de cada turma; 

- Consulta dos horários; 

- Registro de presença; 

- Lançamento de notas; 

- Publicação de avisos; 

- Consulta dos próprios dados. 

## **Administrador / Secretaria** 

O administrador possui acesso às principais funcionalidades de gerenciamento do sistema. 

- Cadastro de alunos; 

- Cadastro de professores; 

- Cadastro de administradores; 

- Gerenciamento de usuários; 

- Cadastro de cursos; 

- Cadastro de disciplinas; 

- Cadastro de horários; 

- Cadastro e gerenciamento de turmas; 

- Associação de alunos às turmas; 

- Associação de professores às turmas; 

- Gerenciamento de avisos; 

- Exclusão de registros gerenciados pelo sistema. 

# **Regras de negócio** 

Além das operações de cadastro e consulta, o UniHub possui regras de negócio relacionadas ao funcionamento acadêmico. 

### **Cálculo de notas** 

O sistema permite o lançamento de: 

- Nota de prova; 

- Nota de trabalho. 

A **nota final é calculada automaticamente** pelo sistema a partir das notas cadastradas. 

### **Controle de presença** 

O registro de presença está relacionado a: 

- Aluno; 

- Turma; 

- Horário. 

Antes de registrar uma presença, o sistema verifica se o aluno possui aula correspondente à turma, ao dia e ao horário informado. 

### **Controle de acesso** 

As funcionalidades disponíveis são determinadas de acordo com o perfil do usuário autenticado. 

Dessa forma, alunos, professores e administradores possuem diferentes níveis de acesso ao sistema. 

# **Arquitetura do sistema** 

Durante o desenvolvimento, o backend e o banco de dados foram executados utilizando containers através de **Docker Compose** . O backend foi desenvolvido utilizando uma arquitetura organizada em camadas, separando responsabilidades relacionadas a controladores, serviços, persistência, entidades, segurança e objetos de transferência de dados. 

# **Backend** 

O backend foi desenvolvido utilizando: 

- **Java 17** 

- **Spring Boot 3.5.8** 

- **Maven** 

- **Spring Data JPA** 

- **API REST** 

- **PostgreSQL** 

O backend é responsável por: 

- Implementar as regras de negócio; 

- Disponibilizar as APIs REST; 

- Realizar o controle de acesso; 

- Gerenciar usuários; 

- Gerenciar disciplinas; 

- Gerenciar turmas; 

- Gerenciar horários; 

- Gerenciar notas; 

- Gerenciar presenças; 

- Gerenciar avisos; 

- Realizar a persistência dos dados; 

- Fornecer os serviços utilizados pelo frontend. 

## **Organização do backend** 

A estrutura principal do backend está organizada da seguinte forma: 

```
backend/src/main/
              ├── java/com/pifsite/
              │                └── application/
              │                    ├── config/
              │                    ├── controllers/
              │                    ├── dto/
              │                    ├── entities/
              │                    ├── enums/
              │                    ├── exceptions/
              │                    ├── repository/
              │                    ├── security/
              │                    └── service/
              │
              └── resources/
```

### **Responsabilidade dos principais pacotes** 

- `config` Configurações da aplicação 
- `controllers` Controllers e endpoints da API REST 
- `dto` Objetos utilizados na comunicação entre camadas e API 
- `entities` Entidades utilizadas na persistência 
- `enums` Enumerações utilizadas pelo sistema 
- `exceptions` Exceções e tratamento de erros 
- `repository` Acesso e persistência dos dados 
- `security` Recursos relacionados à segurança e autenticação 
- `service` Regras de negócio e serviços da aplicação 

# **Banco de dados** 

O UniHub utiliza o **PostgreSQL** como banco de dados relacional. A persistência dos dados é realizada pelo backend utilizando os recursos do ecossistema Spring e **Spring Data JPA** . Entre as principais informações persistidas estão: 

- Usuários; 
- Alunos; 
- Professores; 
- Cursos; 
- Disciplinas; 
- Turmas; 
- Horários; 
- Notas; 
- Presenças; 
- Avisos. 

## **Diagrama de Classes** 

O diagrama de classes apresenta a estrutura das principais entidades e componentes do sistema, seus atributos, métodos e relacionamentos. 

![Diagrama de Sequência](.github/diagrama_classes.png)

## **Modelo Entidade-Relacionamento** 

O modelo entidade-relacionamento representa as principais entidades utilizadas para persistência das informações e seus relacionamentos. 

![Diagrama de Sequência](.github/diagrama_entidade_relacionamento.png)

## **Diagrama de Sequência** 

O diagrama de sequência representa a interação entre os componentes do sistema durante determinados fluxos de execução.  

# **API REST** 

O backend disponibiliza uma API REST utilizada para comunicação com o frontend. 

Entre os endpoints relacionados à autenticação estão: 

![DTOs do BackEnd](.github/DTOs.png)

A API também possui endpoints relacionados às demais funcionalidades do sistema, incluindo usuários, disciplinas, turmas, horários, notas, presenças e avisos. 

# **Swagger / OpenAPI** 

A API REST foi documentada utilizando **Swagger/OpenAPI** , permitindo visualizar os endpoints disponibilizados pelo backend e facilitar os testes e a integração com o frontend. 

O ambiente utilizado durante o desenvolvimento não está mais disponível publicamente. 

**TODO:** Caso seja possível executar o Swagger localmente, adicionar aqui a URL utilizada, <u>por exemplo:</u> 

```
http://localhost:[PORTA]/swagger-ui/index.html
```

# **Diagramas e modelagem** 

Durante o desenvolvimento do UniHub foram utilizados diagramas para representar a estrutura, o comportamento e a organização do sistema. Os diagramas também serviram como apoio para o planejamento da aplicação e implementação do backend e banco de dados. 

## **Diagrama de Casos de Uso** 

O diagrama de casos de uso representa os principais atores envolvidos no sistema e suas respectivas interações com as funcionalidades da aplicação.

![Diagrama de Sequência](.github/diagrama_caso_de_uso.png)

# **Docker** 

O backend e o banco de dados foram executados utilizando containers através de **Docker Compose** . 

A utilização de containers permitiu padronizar o ambiente de execução e facilitar a implantação da aplicação. A configuração do projeto utiliza: 

- Container do backend; 

- Container do PostgreSQL; 

- Docker Compose para orquestração dos serviços. 

`compose.yml` . 

# **Deploy** 

Durante o desenvolvimento, o UniHub foi disponibilizado em ambientes de nuvem. 

## **Backend e banco de dados — AWS** 

O backend foi conteinerizado utilizando Docker e implantado em infraestrutura **AWS** , juntamente com o ambiente utilizado para o banco de dados. 

**URL da API:** ambiente não está mais disponível. 

## **Frontend — Vercel** 

O frontend foi disponibilizado utilizando a plataforma **Vercel** durante o período de desenvolvimento e integração com o backend. 

Atualmente, o ambiente utilizado durante o desenvolvimento não está mais disponível. 

**TODO:** Complementar esta seção com as informações técnicas fornecidas pelo responsável pelo frontend. 

# **Estrutura do projeto** 

O projeto está dividido principalmente entre frontend e backend. 

```
UniHub/
│
├── backend/src/main/
│   │            ├── java/com/pifsite/
│   │            │               └── application/
│   │            │                   ├── config/
│   │            │                   ├── controllers/
│   │            │                   ├── dto/
│   │            │                   ├── entities/
│   │            │                   ├── enums/
│   │            │                   ├── exceptions/
│   │            │                   ├── repository/
│   │            │                   ├── security/
│   │            │                   └── service/
│   │            └── resources/
│   │
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── ...
│
├── frontend/
│   ├── app/
│   │   ├── (protected)/
│   │   │   ├── aluno/
│   │   │   ├── professor/
│   │   │   └── secretaria/
│   │   │
│   │   ├── (public)/
│   │   │   └── (auth)/
│   │   │
│   │   └── api/
│   │       └── v1/
│   │
│   └── ...
│
├── docs/
│   ├── demo-login.gif
│   ├── screenshots/
│   └── diagramas/
│
└── README.md
```

**Observação:** A estrutura acima representa a organização principal do projeto. O frontend possui outros arquivos e diretórios que foram omitidos para manter a documentação concisa. 

# **Como executar o projeto** 

## **Pré-requisitos** 

Para executar o backend localmente, são necessários: 

- Java 17; 

- Maven; 

- Docker; 

- Docker Compose; 

- PostgreSQL, caso o banco seja executado fora do ambiente Docker. 

O frontend possui requisitos próprios que serão adicionados posteriormente após a documentação das tecnologias utilizadas. 

## **Clonando o repositório** 

```
git clone [URL_DO_REPOSITORIO]
cd UniHub
```

# **Configuração** 

As configurações necessárias para conexão com o banco de dados e execução da aplicação devem ser definidas de acordo com os arquivos de configuração do projeto. Exemplo: 

```
POSTGRES_USER
POSTGRES_PASSWORD
POSTGRES_DB
POSTGRES_HOST
POSTGRES_PORT
DATABASE_URL
```


## **Executando o backend** 

Entre no diretório do backend: 

```
cd frontend
```

# **Executando com Docker Compose** 

Como o projeto utiliza Docker Compose, o ambiente pode ser inicializado através do arquivo de composição existente no projeto. 

```
docker compose up --build
```

Para executar os containers em segundo plano: 

```
docker compose up --build -d
```

Para interromper os serviços: 

```
docker compose down
```

# **Estado atual do projeto** 

O UniHub foi desenvolvido e disponibilizado como parte de um projeto acadêmico. 

Durante o período de desenvolvimento, a aplicação contou com ambientes de deploy para o backend e frontend, utilizando **AWS** e **Vercel** , respectivamente. 

Atualmente, esses ambientes não permanecem ativos. 

O projeto foi executado novamente em ambiente local com o objetivo de preservar e documentar o trabalho desenvolvido, incluindo: 

- Código-fonte; 

- Arquitetura; 

- Modelagem; 

- Banco de dados; 

- APIs; 

- Regras de negócio; 

- Tecnologias utilizadas; 

- Interface do sistema; 

- Contribuições dos integrantes da equipe. 

# **Ccontribuições no projeto** 

O desenvolvimento do UniHub foi realizado de forma colaborativa, com divisão das responsabilidades entre os integrantes da equipe. 

## **Backend, Banco de Dados e Infraestrutura** 

### **Wesley H. Dias** 

Responsável por: 

- Desenvolvimento do backend utilizando Java e Spring Boot; 

- Desenvolvimento das APIs REST; 

- Implementação das regras de negócio; 

- Implementação da autenticação; 

- Implementação do controle de acesso; 

- Gerenciamento de usuários; 

- Integração com o banco de dados; 

- Persistência dos dados; 

- Modelagem e configuração do banco de dados; 

- Implementação das funcionalidades relacionadas a turmas, disciplinas, horários, notas e presenças; 

- Conteinerização utilizando Docker; 

- Configuração do ambiente AWS; 

- Deploy do backend na AWS; 

- Deploy e integração do sistema com o frontend; 

- Documentação da API utilizando Swagger/OpenAPI. 
