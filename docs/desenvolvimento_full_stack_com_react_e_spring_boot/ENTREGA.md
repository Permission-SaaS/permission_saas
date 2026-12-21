---
title: "Permission SaaS — aplicação full stack com React e Spring Boot"
subtitle: "Entrega — Desenvolvimento Full Stack com React e Spring Boot"
author: "Jairo Williams Guedes Lopes Neto"
date: "21/12/2026"
lang: pt-BR
---

# Repositório e versão entregue

- **GitHub (organização com os repositórios):** <https://github.com/Permission-SaaS>
- **Repositório principal (guarda-chuva):** <https://github.com/Permission-SaaS/permission_saas>, com a tag
  **`fullstack-entrega`**, que fixa a versão avaliada de todos os repositórios: a API
  (`permission_saas_api`), o front (`permission_saas_front`), o serviço de auditoria e o Config Server, que
  entram como submódulos.
- Os links de código abaixo apontam para o commit exato que a tag fixa, e não para o `main`, que continua
  mudando.
- **Mockup:** <https://claude.ai/artifact/5CUHCznKRK51vLerPZfoVq#page-01487ea111e7> (36 telas, em PNG em
  `docs/desenvolvimento_full_stack_com_react_e_spring_boot/entrega/mockup/`).

# 1. Visão geral

O **Permission SaaS** gerencia permissões de API por projeto. Um cliente cadastra os seus projetos e, em cada
um, as rotas da API dele (método e caminho), os cargos e quais rotas cada cargo pode chamar. Os sistemas do
cliente consultam o `POST /validate-permission` para saber se um cargo pode chamar uma rota. É o projeto que
uso em todas as disciplinas da pós-graduação: cada uma evolui o mesmo sistema.

**API própria, e não a "API Carros".** A Etapa 6 permite uma API própria, e a do projeto já existia em
Spring Boot. Esta disciplina integrou o back-end e o front-end com segurança de verdade: login com JWT,
projetos protegidos por dono, exportação e importação em JSON, testes automatizados e HTTPS.

**Tecnologias.**

| Camada | Tecnologias |
|---|---|
| Back-end | Java 21, Spring Boot 4.1, Spring Security (resource server JWT, HS256), Spring Data JPA, PostgreSQL 16, Flyway, Spring Modulith, Spring Batch, RabbitMQ, OpenFeign, Spring Cloud Config |
| Front-end | React 19, TypeScript, Vite, Tailwind CSS v4, shadcn/ui, React Router, React Query, Axios, React Hook Form + Zod, Zustand, Sonner |
| Testes | JUnit 5, MockMvc, Testcontainers (PostgreSQL de verdade), coleção do Postman pelo newman |
| Infraestrutura | Docker e Docker Compose (8 containers), nginx no front, Caddy com HTTPS local, GitHub Actions |

**O que esta disciplina acrescentou** (o resto já existia de disciplinas anteriores):

- o login, o cadastro e o logout com **JWT**: um access token de 15 minutos, guardado só na memória do
  front, e um refresh token de 7 dias num cookie `HttpOnly`, `Secure` e `SameSite=Strict`, com rotação,
  detecção de reuso e revogação no logout;
- a **regra de dono**: cada cliente só vê e altera os próprios projetos; o projeto de outro cliente responde
  404, como um que não existe;
- o bloqueio da conta depois de 5 senhas erradas, o CORS por lista de origens e o limite de tamanho no import;
- a **exportação e a importação** do projeto em JSON, protegidas pelo JWT;
- o front refeito a partir do mockup, com o mesmo CRUD em telas novas, a aba de concessões e o celular
  (360 px) como tamanho de partida;
- os **testes automatizados** do back-end, a **integração contínua** nos quatro repositórios, o **Dockerfile
  do front** e o **HTTPS local com o Caddy**;
- uma **auditoria de código** com 38 achados, e a correção dos que cabiam no tema da disciplina.

**Principais desafios.**

- **Onde guardar os tokens.** O access token fica só na memória (um script injetado não o acha no
  `localStorage`), e o refresh, num cookie que o JavaScript não lê. O preço é que o F5 perde a memória: o
  front recupera a sessão chamando o refresh, e duas abas fazendo isso ao mesmo tempo derrubariam a sessão
  (o mesmo refresh usado duas vezes conta como roubo). Um Web Lock entre as abas resolveu.
- **A regra de dono em todo lugar.** Ela precisava valer no projeto, nos cargos, nas rotas, nas concessões, no
  import de CSV pelo Spring Batch, no export e até na validação de permissão (a `ApiKey` precisa ser do dono
  do projeto). Concentrar a busca num único caso de uso (`FindProjectByIdUseCase`) evitou esquecer algum.
- **O import seguro.** Um arquivo pode quebrar as regras do projeto de vários jeitos. O import monta o
  projeto pelos próprios métodos do domínio e só grava no fim; o tamanho é conferido pelo `Content-Length`
  antes de o corpo ser lido.
- **Testes num banco de verdade.** Trocar o H2 pelo PostgreSQL do Testcontainers revelou um bug que o H2
  escondia.

# 2. Como rodar localmente

**Pré-requisitos:** Git, Docker com o Compose. Para rodar fora do Docker: Java 21 e Node 24.

```bash
git clone --recurse-submodules https://github.com/Permission-SaaS/permission_saas.git
cd permission_saas
git checkout fullstack-entrega && git submodule update --init
cp .env.example .env        # os segredos de exemplo (JWT_SECRET e afins), já com o tamanho certo
docker compose up -d --build
```

Sobem oito containers: a API (`permission-service`), o serviço de auditoria, o Config Server, os dois
PostgreSQL, o RabbitMQ, o front (nginx) e o Caddy. Em dois ou três minutos, todos ficam `healthy`
(`docker compose ps`).

| Endereço | O que é |
|---|---|
| <https://localhost> | o front pelo **HTTPS** do Caddy (o navegador avisa do certificado local: Avançado → Continuar) |
| <http://localhost:3000> | o mesmo front, sem o Caddy |
| <http://localhost:8080> | a API (`curl http://localhost:8080/ping`) |

**Para testar:** abra o front, clique em "Criar conta", cadastre-se (a conta já entra logada) e crie um
projeto, ou importe um arquivo exportado. Não há usuário pronto: cada avaliador cria o seu.

**Variáveis de ambiente.** O Compose lê o `.env` (copiado do `.env.example`): o `JWT_SECRET`, que assina os
tokens, e o usuário do Swagger. As demais configurações vêm do Config Server
(`config-repo/permission-service-prod.yml`), como os endereços entre os containers e a lista de origens do
CORS.

**Fora do Docker** (desenvolvimento): a infraestrutura no Docker e cada aplicação na máquina, no profile
`dev`, que não precisa de variável nenhuma:

```bash
docker compose up -d postgres audit-postgres rabbitmq
cd permission_saas_api && ./mvnw spring-boot:run          # API na 8080
cd permission_saas_front && npm ci && npm run dev          # front na 5173
```

O passo a passo completo (profiles, debug, Config Server, RabbitMQ) está em
[`docs/RUNNING.md`](https://github.com/Permission-SaaS/permission_saas/blob/fullstack-entrega/docs/RUNNING.md).

# 3. Deploy

O deploy em nuvem (Etapa 6, opcional) **não foi feito**: a próxima disciplina da pós é toda sobre deploy, e
ele foi planejado para lá. O que ele precisa já está pronto e é usado aqui:

- as imagens Docker de todas as aplicações, inclusive o front em dois estágios (Node gera o build; o nginx
  serve só os arquivos estáticos): [`Dockerfile`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/Dockerfile) e [`nginx.conf`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/nginx.conf);
- o [`docker-compose.yml`](https://github.com/Permission-SaaS/permission_saas/blob/fullstack-entrega/docker-compose.yml) na versão de servidor, que publica só a 443, a 3000 e a
  8080 (os bancos, o RabbitMQ e o serviço de auditoria ficam fechados para fora); as portas de
  desenvolvimento ficam no `docker-compose.override.yml`;
- o [`Caddyfile`](https://github.com/Permission-SaaS/permission_saas/blob/fullstack-entrega/Caddyfile): no servidor, basta trocar o `localhost` pelo domínio e tirar o
  `tls internal`, e o Caddy pede o certificado ao Let's Encrypt;
- a integração contínua, que roda os testes a cada push.

# 4. Testes

| Tipo | O que cobre | Como rodar |
|---|---|---|
| Unidade (83) | regras do domínio (bloqueio do login, refresh token, rotas, projeto), casos de uso com repositórios falsos, a cadeia de validação de permissão, as fronteiras entre os módulos (Spring Modulith) | `cd permission_saas_api && ./mvnw test` |
| Integração (89) | a API por HTTP com MockMvc num PostgreSQL de verdade (Testcontainers): o CRUD, os erros 400/404/405/409/415, o login, o refresh, o logout, a regra de dono, o CORS, o export e o import | `./mvnw verify` (precisa do Docker) |
| Segurança ponta a ponta | sem token dá 401; token com o `sub` trocado dá 401; o cliente B pedindo o projeto do A dá 404; export e import sem token dão 401 | parte do `./mvnw verify` ([`SecurityIT`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/test/java/com/saas/permissions/SecurityIT.java)) |
| Export e import | ida e volta do arquivo, regra de dono, arquivo inválido (400), acima de 1 MB (413), sem `Content-Length` (411) | [`ProjectFileIT`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/test/java/com/saas/permissions/project/api/project/ProjectFileIT.java) |
| Coleção do Postman | 125 requisições e 216 asserções contra o stack no Docker, do cadastro ao export | `npx newman run docs/postman/permission-saas.postman_collection.json ...` (comando completo no `docs/RUNNING.md`) |
| Front | tipos (`tsc`), lint (ESLint) e formatação (Prettier) | `cd permission_saas_front && npm run check` |
| CI | o `./mvnw verify` na API, no audit e no Config Server, e o `npm run check` no front, a cada push | [`push-ci.yml`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/.github/workflows/push-ci.yml) |

Os testes foram conferidos com mutação: desligando a regra de dono, os testes dela falham.

# 5. Funcionalidades, código e prints

## Etapa 0 — ambiente, serviço RESTful, front inicial e mockup

| Funcionalidade | Código |
|---|---|
| Ambiente em Docker Compose (8 containers) | [`docker-compose.yml`](https://github.com/Permission-SaaS/permission_saas/blob/fullstack-entrega/docker-compose.yml) |
| Serviço RESTful dos projetos | [`ProjectController`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/project/api/project/ProjectController.java) |
| Front consumindo a API pelo proxy do nginx | [`nginx.conf`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/nginx.conf), [`apiClient.ts`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/shared/api/apiClient.ts) |
| Mockup (36 telas, celular e desktop) | [canvas](https://claude.ai/artifact/5CUHCznKRK51vLerPZfoVq#page-01487ea111e7) e `entrega/mockup/` |

![A API no ar no início da disciplina (`/actuator/health`)](entrega/prints/01-api-health.png)

![O front chamando a API pelo proxy (`/api/projects`)](entrega/prints/03-front-chamada-api-proxy.png)

![O stack inteiro em containers](entrega/prints/37-docker-compose.png)

## Etapa 1 — integração, validação e tratamento de erros

| Funcionalidade | Código |
|---|---|
| Chamadas à API com Axios, Bearer e timeout | [`apiClient.ts`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/shared/api/apiClient.ts), [`projectApi.ts`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/project/api/projectApi.ts) |
| Erros da API num tipo só, com a mensagem em português | [`HttpError.ts`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/shared/api/HttpError.ts) |
| Validação no front (React Hook Form + Zod) | [`schema.ts`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/project/schema.ts) |
| Validação no back-end (Bean Validation) | [`CreateProjectRequest`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/project/api/project/dto/CreateProjectRequest.java) |
| Erros da API num formato único (400, 404, 409...) | [`GlobalExceptionHandler`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/shared/api/GlobalExceptionHandler.java) |

![Cadastro: os erros de cada campo, no celular](entrega/prints/07-cadastro-validacao-celular.png){width=45%}

![Novo projeto: o aviso e os erros dos campos](entrega/prints/10-novo-projeto-validacao.png)

## Etapa 2 — criar e consultar (Create e Read)

| Funcionalidade | Back-end | Front-end |
|---|---|---|
| Criar projeto | [`CreateProjectUseCase`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/project/application/project/CreateProjectUseCase.java) | [`ProjectCreate.tsx`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/project/components/ProjectCreate.tsx) |
| Listar e buscar | [`SearchProjectsUseCase`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/project/application/project/SearchProjectsUseCase.java) | [`ProjectListPage.tsx`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/project/pages/ProjectListPage.tsx) |
| Detalhe (geral, cargos, rotas, concessões) | [`FindProjectByIdUseCase`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/project/application/project/FindProjectByIdUseCase.java) | [`ProjectDetail.tsx`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/project/components/ProjectDetail.tsx), [`ProjectGrants.tsx`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/project/components/ProjectGrants.tsx) |

![Lista de projetos](entrega/prints/08-projetos.png)

![Busca por nome](entrega/prints/09-projetos-busca.png)

![Projeto criado: o detalhe abre com o aviso de sucesso](entrega/prints/11-projeto-criado.png)

![Detalhe: geral](entrega/prints/17-detalhe-geral.png)

![Detalhe: cargos](entrega/prints/18-detalhe-cargos.png)

![Detalhe: rotas](entrega/prints/19-detalhe-rotas.png)

![Detalhe: concessões, quais rotas cada cargo pode chamar](entrega/prints/20-detalhe-concessoes.png)

![Celular (360 px): a lista e as concessões, um cargo por vez](entrega/prints/27-celular-projetos.png){width=45%} ![](entrega/prints/28-celular-concessoes.png){width=45%}

## Etapa 3 — alterar e excluir (Update e Delete), com testes

| Funcionalidade | Back-end | Front-end |
|---|---|---|
| Alterar projeto | [`UpdateProjectUseCase`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/project/application/project/UpdateProjectUseCase.java) | [`ProjectEdit.tsx`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/project/components/ProjectEdit.tsx) |
| Excluir (lógica), em dois passos | [`DeleteProjectUseCase`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/project/application/project/DeleteProjectUseCase.java) | [`ProjectDeleteDialog.tsx`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/project/components/ProjectDeleteDialog.tsx) |
| Testes do CRUD por HTTP | [`ProjectControllerIT`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/test/java/com/saas/permissions/project/api/project/ProjectControllerIT.java) | — |

![Editar projeto, num painel sobre o detalhe](entrega/prints/12-editar-projeto.png)

![Projeto alterado: a descrição nova e o aviso](entrega/prints/13-projeto-alterado.png)

![Excluir, passo 1: o aviso do que será excluído](entrega/prints/14-excluir-aviso.png)

![Excluir, passo 2: o botão só libera com o nome exato](entrega/prints/15-excluir-digitar-nome.png)

![Projeto excluído](entrega/prints/16-projeto-excluido.png)

![Testes da API: 83 de unidade e 89 de integração, todos passando](entrega/prints/34-testes-api.png)

## Etapa 4 — segurança: comunicação segura, autenticação e autorização

| Funcionalidade | Código |
|---|---|
| Spring Security: as regras de acesso, 401 e 403 | [`SecurityConfig`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/shared/infrastructure/SecurityConfig.java), [`JwtConfig`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/shared/infrastructure/JwtConfig.java) |
| Login, refresh, logout e `/auth/me` | [`AuthController`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/identity/api/auth/AuthController.java), [`LoginUseCase`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/identity/application/auth/LoginUseCase.java) |
| Refresh token com rotação e detecção de reuso | [`RefreshToken`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/identity/domain/auth/RefreshToken.java), [`RefreshSessionUseCase`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/identity/application/auth/RefreshSessionUseCase.java) |
| Bloqueio depois de 5 senhas erradas | [`Client`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/identity/domain/client/Client.java) |
| Autorização: cada cliente só vê os próprios projetos | [`CurrentClientId`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/shared/api/CurrentClientId.java), [`ProjectRepository.findByIdAndClientId`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/project/domain/project/ProjectRepository.java) |
| CORS por lista de origens | [`CorsConfig`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/shared/infrastructure/CorsConfig.java), [`permission-service-prod.yml`](https://github.com/Permission-SaaS/permission_saas/blob/fullstack-entrega/config-repo/permission-service-prod.yml) |
| HTTPS local (TLS 1.3) e cabeçalhos de segurança | [`Caddyfile`](https://github.com/Permission-SaaS/permission_saas/blob/fullstack-entrega/Caddyfile) |
| Front: login, cadastro e rotas privadas | [`LoginForm.tsx`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/identity/components/LoginForm.tsx), [`RegisterForm.tsx`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/identity/components/RegisterForm.tsx), [`PrivateRoute.tsx`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/identity/components/PrivateRoute.tsx), [`GuestRoute.tsx`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/identity/components/GuestRoute.tsx) |
| Front: sessão só na memória, recuperada no F5 | [`sessionStore.ts`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/identity/store/sessionStore.ts), [`session.ts`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/identity/api/session.ts) |
| Testes de segurança | [`SecurityIT`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/test/java/com/saas/permissions/SecurityIT.java) |

![Login](entrega/prints/05-login.png)

![Senha errada: a mesma mensagem para e-mail inexistente, para não revelar quem tem conta](entrega/prints/06-login-senha-errada.png)

![Conta bloqueada por 15 minutos depois de 5 senhas erradas](entrega/prints/33-login-bloqueado.png)

![HTTPS pelo Caddy: TLS 1.3, o certificado da autoridade local, os cabeçalhos de segurança e o login](entrega/prints/40-https-caddy.png)

![O painel aberto por https://localhost (o navegador marca o certificado, emitido por uma autoridade local que ele não conhece; a conexão é criptografada do mesmo jeito)](entrega/prints/42-https-navegador.png)

## Etapa 5 — refatoração, API segura, logout seguro e CRUD com JWT

| Funcionalidade | Código |
|---|---|
| Refatoração: o método HTTP num tipo só, as regras da rota e do projeto no domínio | [`HttpMethod`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/shared/domain/HttpMethod.java), [`Route`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/project/domain/route/Route.java), [`Project`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/project/domain/project/Project.java) |
| Auditoria de código: 38 achados, com o bloco de cada um | [`AUDITORIA.md`](https://github.com/Permission-SaaS/permission_saas/blob/fullstack-entrega/docs/desenvolvimento_full_stack_com_react_e_spring_boot/AUDITORIA.md) |
| Logout seguro: a API revoga o refresh token e apaga o cookie; o front limpa a sessão e o cache | [`AuthController`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/identity/api/auth/AuthController.java), [`LogoutDialog.tsx`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/identity/components/LogoutDialog.tsx), [`session.ts`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/identity/api/session.ts) |
| CRUD com JWT: o Bearer em toda chamada, o refresh no 401 e a repetição da chamada | [`apiClient.ts`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/shared/api/apiClient.ts) |
| API segura: o cliente sempre vem do token, nunca do corpo | [`ProjectController`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/project/api/project/ProjectController.java) |

![O menu da conta](entrega/prints/30-menu-da-conta.png)

![Sair: a confirmação](entrega/prints/31-sair-confirmacao.png)

![Depois de sair: de volta ao login, sem sessão](entrega/prints/32-depois-de-sair.png)

![A sessão por curl: export sem token (401), o login com o cookie HttpOnly/Secure/SameSite, o logout e o refresh antigo recusado](entrega/prints/36-sessao-e-logout.png)

## Exportação de dados protegida por JWT (rubrica, itens 9 a 12)

| Funcionalidade | Código |
|---|---|
| `GET /projects/{id}/export` e `POST /projects/import` | [`ProjectController`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/project/api/project/ProjectController.java), [`ProjectFileMapper`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/project/api/project/mapper/ProjectFileMapper.java), [`ImportProjectUseCase`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/project/application/project/ImportProjectUseCase.java) |
| Limite de 1 MB, antes de ler o corpo | [`ImportSizeLimitInterceptor`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/main/java/com/saas/permissions/project/api/project/ImportSizeLimitInterceptor.java) |
| Testes do export e do import | [`ProjectFileIT`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/test/java/com/saas/permissions/project/api/project/ProjectFileIT.java), [`SecurityIT`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/src/test/java/com/saas/permissions/SecurityIT.java) |
| Front: exportar | [`ProjectExportButton.tsx`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/project/components/ProjectExportButton.tsx) |
| Front: importar, com o arquivo conferido antes de enviar | [`ProjectImport.tsx`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/project/components/ProjectImport.tsx), [`readProjectFile.ts`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/src/modules/project/utils/readProjectFile.ts) |

Como a exportação fica protegida: só sai com um access token válido (401 sem ele), só do projeto do
próprio cliente (404 para o de outro, sem revelar que existe), por HTTPS, e o arquivo não leva ids nem o dono.

![Exportar: o arquivo baixado e o aviso](entrega/prints/21-exportar.png)

![O arquivo exportado](entrega/prints/22-arquivo-exportado.png)

![Importar](entrega/prints/23-importar-vazio.png)

![Importar: a prévia do que vai ser criado](entrega/prints/24-importar-previa.png)

![Projeto importado](entrega/prints/25-projeto-importado.png)

![Arquivo inválido: o front diz o que falta antes de enviar](entrega/prints/26-importar-arquivo-invalido.png)

![Importar no celular](entrega/prints/29-celular-importar.png){width=45%}

![A coleção do Postman: o export e o import (ida e volta, 400, 413, 401, 404 de outro cliente)](entrega/prints/35-postman-newman.png)

## Etapa 6 (opcional) — containers

| Funcionalidade | Código |
|---|---|
| Imagem do front (Node + nginx) | [`Dockerfile`](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/Dockerfile) |
| Imagem da API | [`Dockerfile`](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/Dockerfile) |
| Compose com o Caddy na frente | [`docker-compose.yml`](https://github.com/Permission-SaaS/permission_saas/blob/fullstack-entrega/docker-compose.yml) |
| Integração contínua | [`push-ci.yml` da API](https://github.com/Permission-SaaS/permission_saas_api/blob/0c0ccf5bb067e91f839820e490869447ae49fd9a/.github/workflows/push-ci.yml), [`push-ci.yml` do front](https://github.com/Permission-SaaS/permission_saas_front/blob/81d606c51e4d6ccb1e659b613dd68059dc5ba447/.github/workflows/push-ci.yml) |

![CI da API: o verify a cada push](entrega/prints/38-ci-api.png)

![CI do front](entrega/prints/39-ci-front.png)

# 6. Uso de IA

A política da disciplina é o **sinal amarelo** 🟡. Usei o **Claude Code**, da Anthropic, para: explicar os
conceitos de cada bloco (JWT, CORS, Docker, CI, HTTPS) antes de eu implementar; conduzir as decisões do plano
num jogo de perguntas; desenhar o mockup a partir das minhas decisões de tela; fazer a auditoria de código;
escrever código que revisei commit a commit (a partir de 17/12, para caber no prazo, escreveu as partes que
eram minhas, e eu revisei e questionei cada uma); escrever os testes e a documentação; e tirar os prints
deste documento. O Dockerfile do front, o serviço no Compose, os workflows de CI e o Caddy foram escritos por
mim, com a revisão dele. O registro completo, por data e por bloco, está na seção "Uso de IA" do
[`PLAN.md`](https://github.com/Permission-SaaS/permission_saas/blob/fullstack-entrega/docs/desenvolvimento_full_stack_com_react_e_spring_boot/PLAN.md).
