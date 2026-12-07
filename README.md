# 🐾 AmigoPET — Plataforma de Adoção, Resgate e Proteção Animal

Sistema web e API desenvolvidos como projeto acadêmico em equipe para conectar **adotantes, ONGs, clínicas veterinárias, veterinários e rastreadores**, oferecendo gestão completa de animais, solicitações de adoção, histórico clínico, resgates e publicações/denúncias de animais perdidos e encontrados.

> **Nota sobre este repositório:** Este é um *fork* do projeto original desenvolvido em equipe na faculdade. Abaixo estão detalhadas a arquitetura geral da aplicação e as entregas pelas quais fui diretamente responsável no banco de dados e no back-end.

---

## 👨‍💻 Minhas Contribuições no Projeto

Atuei na **arquitetura e evolução do banco de dados relacional** (`DB/Schema_AmigoPET.sql`) e no desenvolvimento do **núcleo de autenticação, controle de permissões, cadastro e gestão de adotantes** no back-end (PHP 8.3 / MVC):

### 1. Modelagem e Evolução do Banco de Dados (`DB/Schema_AmigoPET.sql`)
* **Estruturação Relacional:** Criação do schema inicial em **MySQL / MariaDB** com as entidades centrais do domínio (`login`, `adotante`, `animal`, `ong`, `clinica`, `veterinario`, `rastreador`, `solicitacao_adocao`, `procedimento`, `historico_animal`, `especie`, `raca`, entre outras).
* **Integridade e Refatoração de Schema:** Definição de chaves primárias, chaves estrangeiras (`FK`) com políticas `ON DELETE CASCADE`/`RESTRICT`, refatoração da relação `adotante -> login` (`fk_login_id`), restrições de unicidade (`UNIQUE` para CPF e e-mail), `ENUMs` de domínio e colunas de auditoria temporal (`data_cadastro`, `data_atualizacao`).
* **Roteamento Dinâmico:** Configuração e inserção das rotas do módulo de cadastro na tabela `routes` do sistema.

### 2. Módulo de Autenticação, Cadastro e Adotantes (MVC + DAO)
* **Controllers (`AdotanteController`, `CadastroController`, `LoginController`):**
  * Fluxo completo de autocadastro público (`CadastroController`) e gerenciamento administrativo de adotantes (`AdotanteController`: listagem, criação, edição e exclusão).
  * Validação e sanitização de entradas (CPF, telefone, e-mail, confirmação de senha).
  * Autenticação segura utilizando `password_hash` / `password_verify`, regeneração de ID de sessão (`session_regenerate_id`), validação de status ativo (`'a'`) e fluxo de alteração de senha.
* **DAOs (`AdotanteDAO`, `LoginDAO`):**
  * Persistência de dados via **PDO com Prepared Statements** para prevenção contra SQL Injection.
  * Consultas relacionais com `JOIN` entre `adotante` e `login`, além de buscas específicas por ID, E-mail e CPF.
* **Models (`AdotanteModel`, `LoginModel`):**
  * Representação das entidades de domínio e encapsulamento dos atributos mapeados do banco de dados.

### 3. Camada de Serviço e Controle de Acesso (Service & Middleware)
* **Camada de Serviço (`CadastroService`):**
  * Orquestração da regra de negócio do cadastro composto (inserção coordenada nas tabelas `login` e `adotante`).
  * Validação de duplicidade com disparo de exceções customizadas (`EmailJaCadastradoException`, `CpfJaCadastradoException`).
  * Implementação de mecanismo de **rollback** (`$loginDao->excluir($loginId)`) caso a etapa secundária de cadastro do adotante falhe, evitando registros órfãos no banco.
* **Controle de Acesso / RBAC (`PermissaoMiddleware`):**
  * Implementação de autorização baseada em hierarquia de níveis (`ADMIN = 1`, `MODERADOR = 2`, `ONG = 3`, `VETERINARIO = 4`, `ADOTANTE / RASTREADOR = 5`, `VISITANTE = 6`).
  * Proteção de rotas autenticadas (`exigirLogin`) e restrição de ações críticas por perfil (`exigirNivel`), com redirecionamento para tratamento de acesso negado (`403`).

---

## 🛠️ Tecnologias Utilizadas

* **Back-end:** PHP 8.3 (Arquitetura MVC customizada + PSR-4)
* **Banco de Dados:** MySQL / MariaDB (PDO)
* **Dependências e Pacotes:** Symfony Routing, HttpFoundation, HttpKernel, Firebase PHP-JWT, VLukas PHPDotenv
* **Qualidade e Testes:** PestPHP, Laravel Pint
* **Front-end:** HTML5, CSS3, JavaScript, DataTables, ApexCharts

---

## ⚙️ Como Executar Localmente

1. **Clone o repositório e instale as dependências:**
   ```bash
   git clone https://github.com
   cd AMIGO_PET
   composer install
   ```

2. **Configure o Banco de Dados:**
   * Crie um banco de dados MySQL/MariaDB.
   * Importe o arquivo `DB/Schema_AmigoPET.sql` (ou `DB/amigopet.sql`).

3. **Configure as variáveis de ambiente:**
   * Copie o arquivo `.env.example` para `.env` e preencha os dados de conexão com o banco.

4. **Inicie o servidor local do PHP:**
   ```bash
   php -S localhost:8000
   ```
   Acesse no navegador: `http://localhost:8000`
