# 📋 Planejamento — Desenvolvimento Full Stack com React e Spring Boot

**Aluno:** Jairo Williams Guedes Lopes Neto
**Disciplina:** Desenvolvimento Full Stack com React e Spring Boot [26E4_3]
**Prazo:** 21/12/2026 23:59 (PDF no Moodle; 2 tentativas). Era 14/12, e o professor adiou em 09/12; falta confirmar quando os envios abrem (antes, só no próprio dia, às 07:00)
**Situação:** 🟡 em andamento — plano aprovado em 16/11/2026 e reordenado no mesmo dia (deploy para o fim)
**Disponibilidade:** ~2h/dia, variável
**Base:** Permission SaaS como ficou depois da disciplina de React (tag `react-entrega`): o
`permission-service`, o `audit-service`, o `config-server` e o `permission_saas_front` com o CRUD de
projetos e o login simulado.

> ⚠️ Este arquivo é o plano **desta** disciplina. Os planos das disciplinas anteriores são evidência
> já submetida e **não devem ser alterados**.

---

## Contexto

A disciplina pede uma aplicação full stack com Spring Boot e React: integração entre as camadas, CRUD,
autenticação JWT com logout seguro e, opcionalmente, deploy com Docker (ver `README.md` e
`ETAPA0..6.md` desta pasta). O enunciado fornece uma API pronta (a "API Carros"), mas a Etapa 6 permite
uma API própria. **Este projeto usa a própria API (`permission-service`) e o próprio front
(`permission_saas_front`)**, que já existem.

O que esta disciplina acrescenta ao sistema:

- **Autenticação de verdade:** o login simulado da disciplina de React vira login com JWT, com refresh
  token e logout revogado no servidor. A tela de cadastro, cortada em 28/10, volta.
- **Autorização por dono:** hoje o `GET /projects` lista os projetos de todos os clientes, e o
  `POST /projects` recebe o `clientId` no corpo. Com o JWT, o cliente vem do token e só vê os próprios
  projetos.
- **Exportação e importação** do projeto completo em JSON. A exportação já estava listada como
  trabalho futuro do sistema.
- **Testes, CI e refatoração:** testes de API e de integração no back-end, GitHub Actions em cada
  repositório e uma refatoração guiada por auditoria de código.
- **Deploy (Etapa 6, opcional):** fica para o fim, e só entra se sobrar folga. A próxima disciplina é
  só de deploy, então ele provavelmente vai para ela. O que adianta o deploy e também conta nesta
  rubrica (Docker do front, CI, HTTPS local) entra antes (ver [Decisões](#decisões)).

### Onde o sistema está hoje

- **API:** o `spring-boot-starter-security` e o `jjwt` já estão no `pom.xml`, mas a `SecurityConfig`
  libera tudo (`anyRequest().permitAll()`). Hoje o login só protege o Swagger, com Basic Auth. O
  `PasswordEncoder` BCrypt já existe.
- **`Client`:** já tem `passwordHash`, `loginAttempts`, `blocked`, `blockExpiresAt` e `lastLoginAt`, ou
  seja, está pronto para o login e para o bloqueio por tentativas. O `POST /clients/register` já existe.
- **Import:** o de rotas por CSV com Spring Batch já existe. Não existe nenhum export.
- **Testes na API:** são 7 arquivos, e os do CRUD de projetos estão entre eles. O H2 está no pom.
  Nenhum repositório tem CI.
- **Front:** o `httpClient` próprio, o `useForm` próprio, o login simulado (sessão no `localStorage`), o
  `PrivateRoute` e o `VITE_DEV_CLIENT_ID` para criar projetos. Os comentários adicionados para a rubrica
  de React **ficam**, porque este enunciado pede "código comentado adequadamente".
- **Docker:** o Compose sobe api, audit, config, RabbitMQ e os dois PostgreSQL, publicando todas as
  portas no host, inclusive as de debug (5005 e 5006). O front ainda não tem Dockerfile.

### O enunciado e a rubrica não pedem as mesmas coisas

| A rubrica cobra | O enunciado (etapas) | Como fica |
|---|---|---|
| Exportação de dados protegida por JWT (itens 9–12) | nenhuma etapa fala em exportação | export e import do projeto completo em JSON (bloco 5) |
| Mockup "detalhado" (item 4) | a Etapa 0 pede um mockup | 36 telas (26 no celular, em 360 px, e 10 no desktop), com estados e navegação clicável, feitas pela IA com a liberação do professor (bloco 0) |
| "Integração contínua" (item 1) | — | GitHub Actions em cada repositório (bloco 1) |
| "Serviço RESTful fornecido" (item 2) | a Etapa 6 permite uma API própria | a própria API; o relatório explica a escolha |
| Testes "abrangentes" do update e do delete (item 7) e da segurança (itens 11 e 16) | a Etapa 3 pede testar e validar | unidade, MockMvc e Testcontainers (blocos 2, 3 e 5) |
| "Protocolos de segurança e criptografia" (item 10) | a Etapa 4 pede comunicação segura | HTTPS com Caddy no Compose local, BCrypt nas senhas, JWT assinado (bloco 3) |
| — | Etapa 6 opcional (Docker + deploy) | só se sobrar folga; senão, vai para a próxima disciplina |

---

## Decisões

Tomadas pelo Jairo em 16/11/2026, num jogo de perguntas com a IA.

1. **API e front próprios**, e não a API Carros.
2. **Sessão:** access token curto (~15 min) na memória do front + refresh token em cookie
   `HttpOnly; Secure; SameSite=Strict`, salvo com hash no banco, com rotação a cada uso e detecção de
   reuso. O logout revoga o refresh no servidor e apaga o cookie.
3. **Login e cadastro:** o `Client` entra com e-mail e senha, e a tela de cadastro volta. Cada cliente
   só vê e altera os próprios projetos, e o `VITE_DEV_CLIENT_ID` sai.
4. **Exportação e importação do projeto completo em JSON** (cargos, rotas e concessões), conferindo o
   dono pelo token. No front, o detalhe do projeto passa a mostrar os cargos e as rotas **só para
   leitura**, para mostrar o resultado do import.
5. **Testes do back-end:** unidade nos casos de uso, MockMvc com Spring Security e integração com
   Testcontainers (PostgreSQL).
6. **Bibliotecas do front** (ADR-017): Axios no lugar do `httpClient`, React Hook Form + Zod no lugar do
   `useForm`, shadcn/ui com **Sonner** no lugar do `NotificationContext` e, decidido em 17/11, **Zustand no
   lugar do Redux** para a sessão (volta ao Redux se o estado global crescer). Cada uma entra no bloco em que
   é usada: o Zustand só no bloco 4, junto com a sessão do JWT, para não migrar duas vezes a sessão
   simulada. Sem Vitest.
7. **Mockup** com as telas novas e as atuais, no visual do branding. Decidido em 16/11 no Figma, desenhado pelo Jairo; **em 17/11 o professor liberou o uso de IA para o mockup**, e o Jairo pediu que a IA o fizesse. Ficou num canvas de design do Claude (sem instalar nada, com navegação clicável e comentários); o Jairo revisa e pede os ajustes. O ambiente do Figma (`docs/branding/figma/`) continua pronto, se um dia o mockup for para lá.
8. **Ordem: seguir as etapas do enunciado** (revisto em 16/11; a primeira escolha era o deploy cedo). O
   deploy é opcional e fica para o fim, só se sobrar folga, porque a próxima disciplina é só de deploy.
9. **Adiantar o deploy sem fazer o deploy:** entra antes o que prepara o deploy e também conta nesta
   rubrica:
   - o **Dockerfile do front** no Compose local (o enunciado pede os arquivos de Docker que forem
     usados);
   - o **CI com GitHub Actions**, com testes e build a cada push (item 1);
   - o **HTTPS local com o Caddy** na frente da API, com cabeçalhos de segurança (item 10);
   - as **portas só de desenvolvimento** (debug, bancos, RabbitMQ, audit) separadas das que um servidor
     publicaria.
10. **Deploy, quando acontecer:** a intenção registrada em 16/11 é a stack inteira num EC2 da AWS, com
    domínio próprio e Caddy, e o front no Netlify, com deploy automático pelo Actions. Ela é
    **confirmada quando o deploy começar**, porque o enunciado da próxima disciplina pode pedir outra
    plataforma.
11. **Refatoração com auditoria primeiro:** a IA revisa a API e o front e entrega os achados com motivo e
    esforço, e o Jairo escolhe o que entra. **Em 18/11 ele escolheu todos:** os que se ligam à disciplina
    entram no bloco em que aquele código já vai ser mexido, e os outros ficam numa fila para os dias de
    folga. A lista, com o bloco de cada achado, está em [`AUDITORIA.md`](AUDITORIA.md).
12. **Modo de trabalho:** o mesmo da disciplina de React (ver [Como vamos trabalhar](#como-vamos-trabalhar)).

**O cookie do refresh token sem deploy:** em desenvolvimento, o proxy do Vite deixa o front e a API na
mesma origem, então o cookie `SameSite=Strict` viaja sem CORS. O `Secure` não atrapalha, porque o
navegador trata `localhost` como contexto seguro. No deploy, um domínio próprio (front em `app.<domínio>`
e API em `api.<domínio>`) mantém os dois *same-site*, e o cookie continua funcionando.

### Decisões técnicas (recomendadas; cada uma é confirmada no bloco em que aparece)

| Tema | Recomendação | Motivo |
|---|---|---|
| Validação do JWT | `spring-boot-starter-security-oauth2-resource-server` (o nome do Boot 4; `NimbusJwtDecoder`, HS256), com o segredo vindo de variável sem default (ADR-012); o jjwt sai do pom | É o caminho padrão do Spring Security, e o filtro escrito à mão repetiria o que ele já faz |
| Esquemas de autenticação | O JWT protege o painel (`/projects/**`, `/auth/**`, `/clients/me`); o `POST /validate-permission` continua com `ApiKey` | O painel é usado por pessoas; o `validate-permission` é chamado de sistema para sistema. Vira o ADR-018 |
| Projeto de outro cliente | Responde **404**, não 403 | Não revela que o id existe |
| Endpoints novos | `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`, `GET /auth/me`, `GET /projects/{id}/export`, `POST /projects/import` | **Breaking change:** o `clientId` sai do corpo do `POST /projects` e passa a vir do token |
| Segurança extra (itens 10 e 14) | Bloqueio por tentativas (com os campos que o `Client` já tem); CORS por lista de origens; HTTPS e cabeçalhos de segurança (HSTS e afins) no Caddy; limite de tamanho no import | Cada item é uma camada a mais, testável e fácil de mostrar no relatório |
| HTTPS local | Caddy no Compose, com o certificado da autoridade local dele (`tls internal`) | Mostra a comunicação criptografada sem domínio nem servidor, e o mesmo Caddy vira o do deploy, trocando só o certificado |
| Front em Docker | Dockerfile multi-stage (build com Node, servido pelo nginx) no Compose local | Adianta o deploy e entra nos arquivos de Docker que o enunciado pede |
| Branding | O shadcn/ui do bloco 2 parte do `tokens.css` de [`docs/branding/`](../branding/README.md) (cores dos dois temas, Nunito, escala de texto, raio único de 2 px); o tema claro é o padrão, e o escuro entra se sobrar tempo | O branding é global, para este e os próximos projetos, e já tem o contraste AA conferido por script |
| Logout entre abas | `BroadcastChannel`, se sobrar tempo | Estava nos trabalhos futuros do relatório de React |
| ADRs | ADR-017 (bibliotecas do front, escrito em 17/11); ADR-018 (autenticação JWT e os dois esquemas); o do deploy só quando o deploy for feito, no `docs/ARCHITECTURE.md` do umbrella | O log de ADRs é único para o sistema |
| Tag de entrega | `fullstack-entrega`, anotada, no umbrella | Segue o padrão do `react-entrega` e não colide com `etapa-*` e `arq-etapa-*` |


### Ajustes que o mockup pede no código

Decididos na revisão do mockup. Entram quando a tela correspondente for refeita (bloco 2 para o CRUD,
bloco 4 para login e cadastro).

| Ajuste | Decidido em | Onde |
|---|---|---|
| **Excluir em dois passos**, no celular e no desktop: (1) o aviso do que é excluído e de que não dá para desfazer; (2) digitar o nome do projeto. O botão de excluir só fica ativo quando o nome bate exatamente, com maiúsculas e minúsculas | 17/11 | `ProjectDetail` (hoje é um passo só, o modal com o nome) |
| **O erro do nome só aparece quando o texto digitado deixa de bater com o começo do nome.** "Loja vir" não acusa nada, e "Loja V" acusa. Hoje o erro aparece a cada letra que ainda não completa o nome | 17/11 | `ProjectDetail`: hoje `hasError = confirmProjectName !== "" && !isProjectNameConfirmed`; passa a ser `confirmProjectName !== "" && !project.name.startsWith(confirmProjectName)`. O botão continua dependendo do nome exato (`isProjectNameConfirmed`) |
| **O cabeçalho atual quebra em 360 px:** o nome do usuário e o "Sair" saem da tela, e a busca não ocupa a largura (print `entrega/prints/04-front-projetos-celular.png`). Resolve com a barra inferior e o cabeçalho fino do mockup | 17/11 | `AppLayout` e a lista de projetos |
| **Textos na voz da marca:** "Ops!!" sai, "Deletando..." vira "Excluindo...", "Novo Projeto" vira "Novo projeto"... A tabela completa está no branding, em "Voz e tom" | 17/11 | as telas que forem refeitas |
| **Criar e editar projeto num sheet, e não numa página.** No celular, o sheet sobe de baixo; a partir do `md`, entra pela direita, com 480 px. A lista ou o detalhe continua visível atrás, escurecido. O sheet fecha pelo X, pelo Cancelar, pela tecla Esc ou com um toque fora; no celular, também arrastando para baixo pela alça do topo (pedido em 18/11). As rotas continuam, como rotas filhas: `/projects/new` abre o sheet sobre a lista, e `/projects/:id/edit` abre o sheet sobre o detalhe. Assim, o voltar do navegador fecha o sheet, e o link continua abrindo direto nele. Ao criar, o sheet fecha e abre o detalhe do projeto novo, com o aviso de sucesso; ao salvar, fecha e fica no detalhe. O "Novo" da barra de baixo e do cabeçalho do desktop deixa de levar a uma página e passa a abrir o sheet. A exclusão continua num diálogo, porque confirma uma decisão em vez de preencher um formulário | 18/11 | `router.tsx` (as duas rotas viram filhas), `ProjectListPage` e `ProjectDetailPage` (ganham o `<Outlet />`); o `ProjectFormPage` sai e dá lugar a um componente que escolhe pela largura: o `Drawer` do shadcn/ui (feito sobre o Vaul, que dá o arrastar) abaixo do `md` e o `Sheet` com `side="right"` a partir dele, com o mesmo formulário dentro (bloco 2; ADR-017) |

---

## Como vamos trabalhar

1. **Diagnóstico curto** antes do bloco 1 (Docker, CI) e antes do bloco 3 (Spring Security, JWT, cookies,
   CORS e HTTPS): umas 8 perguntas cada, respondidas com as próprias palavras, e "não sei" vale como
   resposta. O resultado define a profundidade de cada bloco.
2. **Cada passo segue o mesmo ciclo:**
   1. explicação do conceito, primeiro em termos simples e com um exemplo pequeno, fora do projeto;
   2. o Jairo implementa;
   3. revisão, apontando o problema concreto e o porquê;
   4. duas ou três perguntas de fixação.
3. **Quem faz o quê:**
   - **Jairo:** a revisão do mockup (feito pela IA, com a liberação do professor); o que adianta o deploy (o Dockerfile do front, o CI, o Caddy e a separação das
     portas), porque o deploy é o assunto da próxima disciplina; o fluxo de autenticação no back (login,
     refresh com rotação, logout, regra de dono); no front, o que é novo (o interceptor de refresh do
     Axios, o primeiro formulário com React Hook Form + Zod, o primeiro componente do shadcn/ui, a store
     da sessão em Zustand, o download e o upload de arquivo); os testes de segurança.
   - **IA:** o plano e a documentação, a auditoria de código e o que o Jairo já sabe fazer: a troca do
     `httpClient` pelo Axios, a migração dos formulários seguintes, migrations, propriedades, CORS, DTOs e
     mappers, a base do Testcontainers e os testes do CRUD que seguem o padrão já existente. Cada trecho
     vem explicado.
   - **Credenciais:** as do GitHub (e as da AWS e do domínio, se o deploy acontecer) ficam só com o
     Jairo. A IA nunca as vê nem as usa.
4. **Cada uso de IA é registrado** na seção [Uso de IA](#uso-de-ia), que alimenta a citação de fontes do
   PDF.

---

## Cronograma

Os blocos seguem as etapas do enunciado. As Etapas 1 a 3 (integração e CRUD) já existem desde a
disciplina de React, então o bloco 2 as melhora em vez de construí-las.

| Bloco | Etapa | Datas | O que se faz | Rubrica |
|---|---|---|---|---|
| 0. Ambiente e mockup | 0 | 17–20/11 | branding; mockup com todas as telas e estados (feito pela IA, revisado pelo Jairo); conferir o ambiente local | 1, 4 |
| 1. Docker do front e CI | 0 | 21–24/11 | diagnóstico; Dockerfile do front no Compose; portas só de desenvolvimento separadas; GitHub Actions (testes e build de api, audit, config e front). **Em paralelo:** a IA faz a auditoria de código, e no fim do bloco o Jairo escolhe os achados | 1, 3, 13 |
| 2. Integração e CRUD | 1–3 | 25–29/11 | **fundação do front:** shadcn/ui com os tokens e as fontes do branding, Sonner no lugar do `NotificationContext`; Axios no lugar do `httpClient`; formulários com React Hook Form + Zod; cargos e rotas para leitura no detalhe; revisão das validações; base do Testcontainers e testes do CRUD (criar, consultar, atualizar e excluir); achados A01–A04, A18 e A20 da auditoria (com folga, A19 e A21) | 2, 3, 5–8 |
| 3. Segurança | 4 | 30/11–04/12 | diagnóstico; migration do refresh token; login, refresh, logout e `/auth/me`; regra de dono nos projetos; bloqueio por tentativas; CORS; HTTPS local com o Caddy; testes de segurança; ADR-018; achados A05–A08, A22, A24 e A26 (com folga, A23 e A25) | 14, 16 |
| 4. JWT no front e logout seguro | 5 | 05–07/12 | a sessão em Zustand no lugar do Redux; interceptor de refresh do Axios; login e cadastro de verdade com shadcn/ui; logout chamando a API; o token fora do `localStorage`; sai o `VITE_DEV_CLIENT_ID`; o CRUD funcionando com o JWT; achado A09 e a parte do A20 que tira o Redux | 6, 8, 15 |
| 5. Exportar, importar e refatorar | 5 | 08–11/12 | export e import do projeto em JSON, com dono, validação e limite de tamanho; testes de segurança da exportação; botões no front; achados A10–A12 e A27 e, com folga, A28–A30 e os da fila (A13–A17 e A31–A33) | 9–13 |
| 6. Fechamento | 7 | 19–20/12 | prints; `ENTREGA.md` (visão geral, como rodar localmente, Docker, testes, link do código de cada funcionalidade); o PDF `jaironeto_desenvolvimentofullstackcomreactespringboot_pd.pdf`; a seção "Uso de IA" do README; a tag `fullstack-entrega` | todas |
| Envio | — | até 21/12 (abertura a confirmar) | o Jairo posta o PDF no Moodle | — |
| Deploy | 6 (opcional) | só com folga | a stack no ar (decisão 10). Sem folga, vai para a próxima disciplina, e o relatório explica que o deploy foi adiantado (Docker, CI, Caddy) mas não feito | — |

### Replanejamento de 08/12

O bloco 2 fechou em 07/12, uns 5 dias depois do previsto, e sobraram 6 dias para uns 14 de trabalho. O
escopo ficou inteiro, e as datas foram apertadas: **bloco 3 em 08–09/12, bloco 4 em 10/12, bloco 5 em
11–12/12 e bloco 6 em 13/12**. Para caber, a divisão do bloco 3 mudou, por escolha do Jairo: ele escreve
o núcleo (o caso de uso do login, que confere a senha e emite os tokens; a regra de dono nos projetos; parte
dos testes de segurança) e roda os experimentos do Caddy. A IA faz o encanamento (a migration, a
configuração do resource server, o cookie, a rotação do refresh com detecção de reuso, o CORS e o Caddy),
explicado e em commits revisáveis. O diagnóstico do bloco 3 ficou na versão curta, com 6 perguntas.

**Atualização de 09/12:** o professor adiou a entrega para **21/12**. A divisão do bloco 3 continua, e o
**Caddy volta para o Jairo**, porque adianta o deploy. Os dias a mais viram folga. Cronograma novo: **bloco 3
em 09–12/12, bloco 4 em 13–15/12, bloco 5 em 16–18/12 e bloco 6 em 19–20/12**. As datas da tabela do
cronograma acima são as originais, de 16/11.

**Atualização de 17/12:** com 4 dias até a entrega e o bloco 3 ainda aberto, o Jairo decidiu que a IA escreve todo o código que falta, inclusive as peças que eram dele (B1, B2 e B3 do bloco 3 e o front do bloco 4), em commits pequenos; ele revisa cada um e questiona o que quiser. O Caddy continua com ele, e é o primeiro corte se apertar. Cronograma: **bloco 3 em 17–18/12, bloco 4 em 18/12, bloco 5 em 19/12, prints e relatório em 20/12**, e 21/12 de folga.

**Atualização de 20/12:** o bloco 3 fechou as partes A, B e C. O Caddy (parte D) fica com o Jairo, para
21/12 se der tempo; o resto continua com a IA, revisado por ele. Ordem: **bloco 4 em 20/12, bloco 5
(exportar e importar, com os testes) na manhã de 21/12, prints, PDF e tag na tarde de 21/12**. A
refatoração do bloco 5 (A10–A12 e A27) é a primeira a sair se apertar.

### Ordem de corte, se atrasar

O JWT, o logout seguro, o export protegido e os testes de segurança **não são cortados**.

1. **O deploy** (já está fora do caminho principal).
2. **A reforma visual das telas atuais.** O shadcn/ui entra só nas telas novas (login, cadastro,
   exportar e importar).
3. **O logout entre abas.**
4. **A fila de folga da auditoria (A13–A17 e A31–A33) e os opcionais da 2ª passada**, e depois os
   achados de menor impacto dos blocos. Ficam só
   os de segurança e os de maior impacto.

---

## Situação

- [x] Enunciado separado em `README.md` e `ETAPA0..6.md` (16/11)
- [x] Escopo e decisões definidos num jogo de perguntas (16/11)
- [x] Plano aprovado e reordenado para seguir as etapas, com o deploy no fim (16/11)
- [x] Branding em `docs/branding/` (17/11)
- [x] Professor liberou a IA para o mockup (17/11)
- [x] ADR-017, das bibliotecas do front (17/11)
- [x] **Bloco 0** (17/11):
  - [x] mockup no [canvas](https://claude.ai/artifact/5CUHCznKRK51vLerPZfoVq): 26 telas no celular e 9 no desktop, com a exclusão em dois passos; revisado e aprovado pelo Jairo
  - [x] as 35 telas em PNG em `entrega/mockup/` (celular em 2x, desktop em 1x)
  - [x] ambiente conferido, com 4 prints em `entrega/prints/`: a API respondendo (`/actuator/health`), a lista de projetos no front, a mesma chamada pelo proxy do Vite (`/api/projects`) e o front atual em 360 px. Os prints usaram um PostgreSQL temporário com dados de demonstração, apagado depois; o banco local do Jairo não foi tocado
  - [x] canvas aberto para quem tiver o link (17/11); é o link do PDF e o que vai para o professor: <https://claude.ai/artifact/5CUHCznKRK51vLerPZfoVq#page-01487ea111e7>
- [x] Criar e editar projeto em sheet no mockup (18/11): o sheet de editar no desktop é tela nova (agora 26 no
      celular e 10 no desktop), e os PNGs dessas telas foram refeitos (36 em `entrega/mockup/`)
- [x] **Bloco 1** (30/11): diagnóstico; Dockerfile do front; portas de desenvolvimento separadas; CI; auditoria
      de código (IA) e escolha dos achados
  - [x] auditoria, 1ª passada (bugs), com o `/code-review` sobre a API e o front; o Jairo escolheu todos os
        achados e eles foram distribuídos pelos blocos em [`AUDITORIA.md`](AUDITORIA.md) (18/11)
  - [x] parte A, Dockerfile do front (25/11): imagem em dois estágios (Node 24 e nginx), `.dockerignore`, `nginx.conf` com o fallback da SPA e o proxy do `/api`, serviço `front` no Compose (porta 3000, healthcheck), o `VITE_DEV_CLIENT_ID` como argumento de build; os experimentos de aceitação e o fluxo do CRUD pela porta 3000 conferidos; os docs atualizados
  - [x] parte B, portas de desenvolvimento separadas (25/11): o `docker-compose.yml` publica só o front (3000) e a API (8080); os bancos, o RabbitMQ, o Config Server, o `audit-service`, o debug remoto e o live reload passaram para o `docker-compose.override.yml`, que o Compose junta sozinho no desenvolvimento e que agora entra no git; a versão de servidor sobe com `docker compose -f docker-compose.yml`
  - [x] parte C, CI com GitHub Actions (30/11): um workflow `.github/workflows/push-ci.yml` em cada repositório de aplicação, a cada push e à mão: `./mvnw -B verify` com o Java 21 na api, no audit e no config, e `npm ci` + `npm run check` com o Node 24 no front; cache das dependências, token só de leitura e nenhum segredo; os quatro verdes no primeiro push; os experimentos de aceitação (o cache, um teste quebrado numa branch, um erro de tipo e uma mudança só no README) conferidos; o selo do CI nos READMEs e a seção no `docs/RUNNING.md`
  - [x] auditoria, 2ª passada, desenho do código (30/11): a IA leu a API e o front atrás de duplicação, nomes, código morto e cobertura de testes e registrou os achados A19–A33 no [`AUDITORIA.md`](AUDITORIA.md); o Jairo escolheu os quatro recomendados (A20, A22, A24 e A27) e o A26, de segurança, cada um no seu bloco, e os outros ficaram como opcionais
- [x] **Bloco 2** (30/11 a 07/12): shadcn/ui e Sonner; Axios; React Hook Form + Zod; cargos e rotas no detalhe; validações; testes do CRUD
  - [x] back-end: os testes de integração num PostgreSQL do Testcontainers (o H2 saiu), que acharam um bug que o H2 escondia (A34, corrigido); 21 testes MockMvc do CRUD; 4xx para os erros do cliente (A01); a validação do Flyway ligada (A02); testes todo em inglês
  - [x] front: shadcn/ui com os tokens e as fontes do branding; Axios com timeout (A18); Sonner (A04); React Hook Form + Zod no projeto e no login (A03); as telas do mockup (criar e editar no sheet, exclusão em dois passos, barra inferior, cargos e rotas no detalhe, conta, estados de vazio, carregando e erro), revisadas contra os 36 mockups; o código antigo apagado (A20, A21); o cache corrigido em todas as listas
  - fora, por ser de outros blocos: a aba Concessões, o importar e o exportar (bloco 5), o login, o cadastro e o "Cliente desde" (bloco 4)
- [x] **Bloco 3:** diagnóstico; JWT no back-end; regra de dono; HTTPS local; testes de segurança; ADR-018
  - [x] parte A, o encanamento (09–17/12): o resource server com HS256; as duas cadeias de filtros; o refresh token com rotação e detecção de reuso; o `AuthController` (login, refresh, logout e `/auth/me`) com o cookie; o CORS por lista de origens; A06, A07 e A22
  - [x] parte B (18–19/12): o login com o bloqueio por tentativas (A23, A25); a regra de dono nos projetos (A05, A26); os testes de segurança ponta a ponta (`SecurityIT`)
  - [x] parte C (19–20/12): a regra de dono nos cargos, nas rotas, nas concessões e no import; o `POST /subscriptions` pelo token e o `GET /clients` removido; a `ApiKey` conferida contra o dono do projeto (A08); os testes da validação de permissão (A24); os testes do CORS; a coleção do Postman com o login e o Bearer (117 requisições, 198 asserções, todas passando); o ADR-018; os achados novos A35–A38
  - [x] parte D, o HTTPS local com o Caddy (Jairo, 21/12): o `Caddyfile` com `tls internal` e os quatro cabeçalhos de segurança (HSTS, `nosniff`, `X-Frame-Options` e `Referrer-Policy`), o serviço `caddy` no Compose só na 443 (a 80 da máquina está ocupada) com a autoridade local num volume, e a origem `https://localhost` no CORS; conferido com TLS 1.3, os cabeçalhos e o login pelo HTTPS
- [x] **Bloco 4 (20/12):** sessão em Zustand; JWT no front; login e cadastro; logout seguro
  - a sessão no Zustand, só na memória, e o Redux removido (A20); o `apiClient` com o Bearer, o refresh no 401 (um só por vez, e um Web Lock entre abas) e a repetição da chamada; o F5 que recupera a sessão pelo cookie; o login de verdade com os avisos de senha errada, conta bloqueada e sessão expirada (mockups 01–04); o cadastro que já entra logado (05–06); o "Cliente desde" na conta; o logout pela API, com o cache do React Query limpo (A09); o `VITE_DEV_CLIENT_ID` removido do front, do Compose e dos docs
  - conferido no Chrome contra o stack no Docker, com o access token de 20 s para ver o refresh: o 401 seguido do refresh e da repetição, o F5, o logout, o bloqueio depois de cinco senhas erradas e a sessão expirada com o e-mail preenchido
- [x] **Bloco 5 (20–21/12):** exportar e importar; refatoração
  - API: `GET /projects/{id}/export` e `POST /projects/import`, com o arquivo `ProjectFile` (sem ids nem dono), a regra de dono, o projeto montado pelos métodos do agregado e gravado só no fim, e o limite de 1 MB num interceptor (411 e 413); antes, as regras da rota no agregado: o método HTTP num tipo só, o `Route.create` com a normalização do path (A10) e os tamanhos (A11), e as buscas no `Project` (A27); 83 testes de unidade e 89 de integração passando
  - front: o Exportar JSON no detalhe; o importar em `/projects/import` (diálogo no desktop, painel de baixo no celular), com o arquivo conferido antes de ir para a API e a prévia do que vai ser criado; a aba Concessões (chips no celular, tabela no desktop), seguindo os mockups 11, 12, 16, 29 e 31
  - Postman: a subpasta `export-import` (a ida e a volta do arquivo, 400, 413, 401, 404 de outro cliente e a limpeza); a coleção inteira passa pelo newman (125 requisições, 216 asserções)
  - fora, por tempo: o A12 (trava otimista), o primeiro corte
  - sugestões do Jairo na revisão do front, para discutir depois da entrega:
    - o limite de 1 MB está escrito no front e na API, e mudar o da API pede mudar o código do front. Uma variável de ambiente do Vite sozinha não resolve, porque entra no build e não acompanha a da API; avaliar a API informar o limite, ou o front confiar só no 413
    - arrastar e soltar o arquivo no importar, e abrir a escolha do arquivo ao clicar na área do "Nenhum arquivo escolhido"
    - o `ResponsiveSheet` já escolhe entre `Sheet`, `Dialog` e `Drawer`: renomear ou separar em componentes
    - dúvida respondida: sair numa aba não derruba o access token da outra, que vale até vencer (15 min); o logout entre abas (`BroadcastChannel`) segue nas decisões técnicas, "se sobrar tempo"
- [x] **Bloco 6 (21/12):** `ENTREGA.md`, prints, PDF, tag `fullstack-entrega`
  - 38 prints novos em `entrega/prints/` (05 a 42): as telas no desktop e no celular, a conta bloqueada, os testes, o newman, a sessão e o logout por `curl`, o Compose, o CI e o HTTPS; o `ENTREGA.md` com o link de código de cada funcionalidade fixado no commit da tag, e o PDF gerado dele
- [ ] PDF postado no Moodle (até 21/12; abertura a confirmar)
- [ ] Deploy (opcional, só com folga)

---

## Uso de IA

Política 🟡: a IA pode ser usada para esclarecer conceitos, sugerir arquitetura e organização do código,
gerar ou complementar trechos pontuais de código, identificar e corrigir erros, refatorar, criar e
revisar componentes React, preparar dados de teste, integrar o front e o back, diagnosticar problemas no
consumo de APIs REST, escrever testes e documentação e configurar o ambiente, o Docker e o deploy. Todo
uso é citado no PDF.

Ferramenta: **Claude Code**, da Anthropic.

| Data | Parte | Como a IA foi usada |
|---|---|---|
| 16/11/2026 | Enunciado e plano | Formatou o enunciado em Markdown e o separou por etapa; confrontou o enunciado com a rubrica e apontou a exportação de dados, que só a rubrica cobra; leu o código para levantar o que já existe. Conduziu um jogo de perguntas com as opções de cada decisão (sessão JWT, login, exportação, deploy, CI/CD, testes, bibliotecas, mockup, HTTPS, refatoração, ordem e cortes) e montou este plano a partir das minhas respostas. Depois, a meu pedido, reordenou o plano para seguir as etapas, com o deploy no fim, e separou o que adianta o deploy. As escolhas foram minhas |
| 17/11/2026 | Bloco 0 | Explicou o que é um mockup (wireframe, mockup e protótipo) e as boas práticas de design de interface que a rubrica cobra, com a analogia da planta de uma casa; conduziu um jogo de perguntas sobre as telas (fidelidade, navegação, card, detalhe, importar e exportar, sessão expirada, cadastro, lista vazia, conta) e criou um checklist do bloco com as decisões. A escolha do mobile first e as demais decisões foram minhas |
| 17/11/2026 | Bloco 0 (branding) | A partir das cinco cores e das regras que escolhi (sem serifa e arredondada, espaçamentos em múltiplos de 4 e, depois de eu revisar, um raio único de 2 px, mantendo a escala do Tailwind), gerou o branding em `docs/branding/`: as escalas de cor, as cores semânticas dos dois temas, a escala tipográfica, o espaçamento, as bordas, a elevação, o movimento, os ícones, as cores dos métodos HTTP e a voz e tom; escreveu o `contrast.py`, que calcula o contraste WCAG de cada par e confere os tokens. Apontou que o dourado não pode ser texto no tema claro (1,83:1) e que o aviso não podia ser amarelo. Preparou o ambiente do Figma: os arquivos para o plugin Tokens Studio (gerados do `tokens.json` por um script) e o passo a passo para o plano gratuito, pelo navegador. O tema claro como padrão, a Nunito, o laranja no aviso e a largura de 360 px foram escolhas minhas; as telas do mockup são desenhadas por mim |
| 17/11/2026 | Bloco 0 (mockup) | Com a liberação do professor para usar IA no mockup, e a meu pedido, desenhou o mockup num canvas de design do Claude: 30 telas, 24 no celular (360 px) e 6 no desktop (1440 px), com os estados de carregando, vazio, erro e sucesso, e links entre as telas para navegar. Partiu das decisões de tela que tomei no jogo de perguntas e do branding. Propôs como a matriz de concessões fica no celular (um cargo por vez). A revisão das telas é minha |
| 17/11/2026 | Bloco 0 (fechamento) | A meu pedido, gerou as 35 telas do mockup em PNG num Chrome sem janela e tirou os 4 prints do ambiente com um script que sobe o front, faz o login de demonstração e captura as telas. Para os prints, rodou a API contra um PostgreSQL temporário com dados de demonstração e apagou tudo depois. Apontou que o cabeçalho do front atual quebra em 360 px; o ajuste ficou para o bloco 2 |
| 17/11/2026 | ADR-017 | A meu pedido, avaliou se valia deixar as bibliotecas do front prontas antes dos blocos e recomendou registrar a decisão agora e instalar cada uma no bloco em que é usada (o Zustand só no bloco 4, para não migrar duas vezes a sessão simulada); escreveu o ADR-017. A escolha das bibliotecas (Sonner, React Hook Form, Zod e o Zustand no lugar do Redux) foi minha |
| 18/11/2026 | Mockup (sheets) | A meu pedido, trocou as telas de criar e editar projeto por sheets (de baixo no celular e pela direita no desktop), desenhou o sheet de editar no desktop, que não existia, e refez os PNGs dessas telas; depois, a meu pedido, pôs no celular a alça para fechar o sheet arrastando para baixo. Corrigiu dois links do desktop que levavam à tela errada (o Editar do detalhe abria o formulário de criar, e os cards da lista abriam o detalhe do celular) e registrou o ajuste no código. A ideia de usar sheets foi minha |
| 18–25/11/2026 | Bloco 1 (Docker do front) | Fez o diagnóstico de Docker e escreveu o conceito e o exercício do checklist (imagem e container, multi-stage, cache de camadas, variáveis `VITE_` no build, rede do Compose, nginx); conferiu as minhas previsões e corrigiu as que estavam erradas. A meu pedido, escreveu o `nginx.conf` depois de me explicar como ele funciona com um exemplo fora do projeto. Revisou o meu `Dockerfile`, o `.dockerignore` e o serviço no Compose e apontou os erros (o `npm ci` faltando, o `COPY` do `nginx.conf` no lugar errado, o `.dockerignore` com dois padrões numa linha) e, antes de eu escrever o healthcheck, avisou que o `localhost` falha nele no Alpine. Recriou o cliente de desenvolvimento depois da restauração da máquina. Na revisão final, testou o CRUD pela porta 3000, achou a espera de 60 s com a API parada e pôs um timeout de 5 s no proxy; atualizou os docs (`README.md` e `docs/RUNNING.md` do umbrella, `docs/ARCHITECTURE.md`, `README.md` do front). O `Dockerfile`, o `.dockerignore`, o serviço no Compose e os experimentos foram meus |
| 25/11/2026 | Bloco 1 (portas de desenvolvimento) | Escreveu o conceito da parte B (publicar uma porta, o risco de cada porta num servidor e como o Compose junta o override com a base) e o exercício, depois de conferir no Compose 5.8 como as portas se somam; conferiu as minhas previsões e corrigiu os motivos errados. A meu pedido, depois que fiz o exercício, separou o `docker-compose.override.yml` e conferiu que a junção dos dois arquivos ficou idêntica ao arquivo de antes; achou o `docker-compose.override.yml` no `.gitignore` desde o começo do projeto e o tirou de lá; atualizou o `docs/RUNNING.md` e o `README.md`. O exercício e os experimentos de aceitação, inclusive o debug pela IDE, foram meus |
| 26–30/11/2026 | Bloco 1 (CI) | Fez o diagnóstico de CI e, com as minhas respostas, escreveu o conceito da parte C (o que o CI faz e o que não faz, as peças de um workflow, o cache e os segredos), o exercício e os requisitos, depois de rodar na máquina o build e os testes dos quatro repositórios e de conferir as versões atuais das actions oficiais. Como eu nunca tinha escrito teste em JavaScript, explicou o `node:test` comparando com o JUnit e apontou os erros do meu primeiro teste; a meu pedido, completou o `setup-node` no workflow do exercício. Conferiu as minhas previsões pelos logs e pelos tempos de cada passo na API do GitHub e corrigiu os motivos errados. Revisou os quatro workflows e, a meu pedido, fez os commits e os pushes; escreveu o selo do CI nos READMEs e a seção do CI no `docs/RUNNING.md`. O exercício, os quatro workflows e os experimentos foram meus |
| 30/11/2026 | Bloco 1 (auditoria, 2ª passada) | A meu pedido, fez a 2ª passada da auditoria lendo o código da API e do front atrás de duplicação, nomes, código morto e cobertura de testes, e conferiu cada achado no código antes de registrá-lo. Registrou os achados A19 a A33 no `AUDITORIA.md`, com o motivo, o lugar e o esforço de cada um, distribuídos pelos blocos, e recomendou quatro. A escolha foi minha: entram os quatro recomendados (A20, A22, A24 e A27) e o A26, que ela me lembrou ser de segurança, e os outros ficaram como opcionais |
| 30/11–07/12/2026 | Bloco 2 | Planejou o bloco comigo e escreveu o checklist. No back-end, a meu pedido, montou o Testcontainers, escreveu os testes do CRUD com MockMvc, corrigiu o A01, o A02 e o bug que o Testcontainers revelou (A34), e traduziu os testes para o inglês, como decidi. No front, instalou o shadcn/ui com o branding, trocou o `httpClient` pelo Axios, criou o projeto de estudo de React Hook Form + Zod para eu fazer os experimentos, completou o schema que comecei (mensagens, o vazio antes do `coerce`, a regra da descrição com `refine`) e fez a troca do `notify` pelo `toast`. A meu pedido, fez a parte D (as telas do mockup); depois que apontei diferenças, revisou os 36 mockups, corrigiu as telas e conferiu no navegador; corrigiu o anel de foco, o texto longo, as regras dos campos, a posição dos avisos e o cache, que apontei. No fechamento (08/12), a meu pedido, rodou a coleção do Postman e acrescentou quatro requests com os erros do cliente que o A01 corrigiu (400, 404, 405 e 415). O Sonner (C1), o início do formulário e do schema (C2), os experimentos e a revisão foram meus |
| 18/11/2026 | Bloco 1 (auditoria) | A meu pedido, rodou o `/code-review` do Claude Code sobre a API e o front enquanto eu estudava o Docker, conferiu no código os achados mais graves e montou o `AUDITORIA.md` com o motivo e o esforço de cada um, somando as duas limitações já registradas no `DOMAIN.md`. Escolhi corrigir todos; a distribuição pelos blocos seguiu o tema da disciplina, e os de fora do tema ficaram numa fila para os dias de folga |
| 09/12/2026 | Bloco 3 (parte A, fatia 1: o JWT) | Explicou o que é o jjwt e por que ele sai: o resource server do Spring Security já traz o filtro que eu teria de escrever à mão com ele. A meu pedido, conferiu no Spring Boot 4.1 quais starters estavam *deprecated* e trocou o `spring-boot-starter-web` (em commit separado) e o do login com o Google pelos nomes novos, mantendo o Google para uso futuro; conferiu que as APIs do Nimbus usadas não estão *deprecated*. Testou num programa à parte a minha previsão sobre o segredo curto (acertei: o encoder recusa menos de 32 bytes já na montagem; o decoder só ao conferir um token). Escreveu o `JwtProperties`, o `JwtConfig`, as durações em propriedades (15 min e 7 dias), os segredos de exemplo com o tamanho certo e o ajuste no `docs/RUNNING.md`. A revisão é minha |
| 10/12/2026 | Bloco 3 (parte A, fatia 2: a portaria) | Explicou por que o Swagger e a API ficam em duas cadeias de filtros e por que o 401 não passa pelo `GlobalExceptionHandler`; conferiu as minhas duas previsões e corrigiu as duas (um token vencido leva 401 mesmo numa rota pública, porque o filtro roda antes das regras; e o proxy junta as origens só para o navegador, então o Spring recusa um POST de origem fora da lista). Corrigiu a frase do checklist que dizia o contrário. Com a minha escolha de deixar a regra no back-end, escreveu a `SecurityConfig` com as duas cadeias e as regras da tabela, o `SecurityErrorHandler` (401 e 403 no formato do `ErrorResponse`), o resolver que ignora o Bearer nas rotas de credencial, o CORS com as origens por ambiente, o botão *Authorize* do Swagger e o JWT de teste nos testes do CRUD; conferiu com um teste descartável cada caso (inclusive as duas previsões), achou e corrigiu um campo falso nos metadados que o Spring Security 7 publica, e atualizou o `docs/ARCHITECTURE.md` da api e o `docs/RUNNING.md`. A revisão é minha |
| 11/12/2026 | Bloco 3 (parte A, fatia 3: o refresh) | Com a minha escolha de que a IA fizesse a parte A inteira e eu revisasse antes da parte B, dividiu o módulo `identity` por agregado (`client/` e `auth/`), seguindo o ADR-006, num refactor sem mudança de comportamento; escreveu a migration `refresh_tokens`, o `RefreshToken` (só o hash SHA-256 no banco, família, rotação, detecção de reuso com revogação da família, logout), a categoria 401 das exceções de domínio, o `Clock` que os testes controlam, os testes de unidade (com um relógio avançado à mão) e de integração das atualizações atômicas, e os docs (`DOMAIN.md`, `ARCHITECTURE.md` e `CLAUDE.md` da api). A revisão é minha |
| 15/12/2026 | Bloco 3 (parte A, fatia 4: o `AuthController`) | Escreveu a porta que emite o access token (`AccessTokenIssuer`) e a implementação com o `JwtEncoder` (claims `sub`, `iat` e `exp`); o `AuthController` com o login, o refresh, o logout e o `GET /auth/me`; o cookie do refresh (`HttpOnly; Secure; SameSite=Strict`, com o caminho numa propriedade); o refresh que encerra a sessão de um cliente desativado; a categoria 423 para a conta bloqueada; e o contrato do caso de uso do login (a assinatura e as exceções esperadas), com o corpo deixado para a minha parte B1. Escreveu o teste de integração da sessão (rotação, reuso, logout, atributos do cookie, `/auth/me` com o token de verdade) e os docs (`API.md`, `ARCHITECTURE.md` e `DOMAIN.md` da api). A revisão é minha |
| 17/12/2026 | Bloco 3 (parte A, fatia 5: A06, A07 e A22) | Escreveu a normalização do e-mail num lugar só e a migration que troca a unicidade por um índice em `lower(email)` (A06); a senha do cadastro obrigatória, de 8 a 72 caracteres, por causa do limite do BCrypt (A07); o `save` do cliente sem perder as datas, e tirou o `@PreRemove`, que não tinha efeito (A22); os testes, incluindo o do e-mail repetido (A25), conferindo que o teste do A22 falha sem o conserto. A revisão é minha |
| 18/12/2026 | Bloco 3 (parte B1: o login) | Com a divisão de 17/12, escreveu o que era a minha parte B1: as regras do bloqueio por tentativas como métodos do `Client` (A23), o `LoginUseCase` (mesma mensagem para e-mail inexistente e senha errada, 423 para conta bloqueada, o BCrypt rodando também para e-mail inexistente, para o tempo de resposta não revelar quais e-mails existem), os testes de unidade do `Client` e os de login de ponta a ponta. Eu revisei e respondi às perguntas sobre o `noRollbackFor` e o hash falso |
| 18/12/2026 | Bloco 3 (parte B2: a regra de dono) | Com a divisão de 17/12, escreveu o que era a minha parte B2: o `@CurrentClientId`, que tira o cliente do `sub` do token; o `clientId` fora do corpo do `POST /projects` (A05); a consulta que só acha o projeto junto com o dono, usada pelo `FindProjectByIdUseCase` (o funil do obter, do alterar e do excluir) e pelo purge (A26); a lista só com os projetos do cliente; e o projeto de outro cliente respondendo 404, como um inexistente. Antes, apagou o código morto da disciplina de Spring Boot, que listava os projetos de todos os clientes (A29). Escreveu os testes (de unidade, das consultas no PostgreSQL e por HTTP), conferindo que os da regra de dono falham com o funil desligado, e os docs (`API.md`, `DOMAIN.md`, `ARCHITECTURE.md` e `TEST-ARCHITECTURE.md` da api). A revisão é minha |
| 19/12/2026 | Bloco 3 (parte B3: testes de segurança) | Com a divisão de 17/12, escreveu o `SecurityIT`, que cadastra e entra de verdade, sem o token falso dos outros testes: sem token dá 401; um token com o `sub` trocado e a assinatura mantida dá 401; o cliente B pedindo o projeto do cliente A dá 404. Para provar que o 401 vinha da assinatura, reassinou o token forjado num teste descartável (200) e depois o apagou. Explicou, quando perguntei, o que acontece se o `JWT_SECRET` vazar: corrigi com ele que trocar o segredo não encerra ninguém, porque os refresh tokens seguem valendo, e concluí que o mais seguro é revogar todas as sessões |
| 19–20/12/2026 | Bloco 3 (parte C) | Com a divisão de 17/12, escreveu a parte C em fatias, cada uma revisada por mim antes do commit, com perguntas de verificação sobre o porquê de cada decisão. A regra de dono nos cargos, nas rotas, nas concessões e no import de rotas (o `clientId` passa pelo job do Spring Batch); o `POST /subscriptions` com o cliente do token e a saída do `GET /clients` e do `GET /clients/{id}`; a `ApiKey` conferida contra o dono do projeto (A08) e os testes da cadeia de validação de permissão (A24), com prova de mutação. Na revisão do A08, sugeri reunir os motivos de negação, que se repetiam; ele explicou por que um enum é melhor do que constantes, eu escolhi o enum, e depois perguntei por que ele estava no pacote `dto`, o que o levou para `permission/domain`. Escreveu os testes do CORS e mostrou, numa mutação que não quebrou nada, que o Spring Security aplica o CORS sozinho. Atualizou a coleção do Postman para o login e o Bearer e a rodou pelo newman contra o stack inteiro no Docker |
| 20/12/2026 | Bloco 3 (fechamento) | Escreveu o ADR-018 (os dois esquemas de autenticação), marcou o A08 e o A24 no `AUDITORIA.md` e registrou os achados novos que apareceram no bloco (A35–A38): o `GET /audit-events` sem filtro por dono, o `POST /plans` sem papel de administrador, o nome dos pacotes `domain/dto` e um método sem uso. A meu pedido, listou o que faltava para a entrega e propôs a ordem dos blocos 4 a 6; o Caddy ficou comigo |
| 20/12/2026 | Bloco 4 | Com a divisão de 17/12 e no modo rápido até a entrega (fatias maiores, as perguntas de verificação guardadas para depois), escreveu o bloco inteiro: a sessão no Zustand no lugar do Redux, com o access token só na memória; o Bearer e o refresh no interceptor do Axios, com um refresh só por vez (e um Web Lock entre abas, porque dois usos do mesmo refresh token derrubariam a sessão); a recuperação da sessão no F5; o login e o cadastro de verdade, seguindo os mockups; o logout pela API, com o cache limpo (A09); e a saída do `VITE_DEV_CLIENT_ID`. Testou no meu Chrome contra o stack no Docker, com o access token encurtado para 20 s, e achou que o Spring aceita 60 s de folga no relógio antes de recusar um token vencido. A revisão é minha |
| 20–21/12/2026 | Bloco 5 | Com a divisão de 17/12 e no modo rápido, escreveu o bloco em fatias, cada uma revisada por mim antes do commit. Na API, primeiro a refatoração que o import pedia: o método HTTP num tipo só, a rota criada e normalizada pelo próprio domínio, com os tamanhos conferidos, e as buscas no agregado (A10, A11 e A27); depois o export e o import em JSON, com a regra de dono, o projeto gravado só no fim, o limite de 1 MB e os testes. No front, o Exportar, o importar com o arquivo conferido antes de ir para a API e a aba Concessões, seguindo os mockups, conferidos no meu Chrome no desktop e a 360 px. Acrescentou o export e o import à coleção do Postman e a rodou pelo newman. Testei o fluxo e, na revisão, sugeri o limite de tamanho numa variável de ambiente, arrastar e soltar o arquivo e separar o `ResponsiveSheet`, que ficaram anotados para depois da entrega; perguntei por que o import ainda funcionava depois de sair em outra aba, e ele explicou que o access token daquela aba vale até vencer |
| 21/12/2026 | Bloco 3 (parte D: o Caddy) | Explicou o HTTPS e o Caddy com a analogia do porteiro e do cartório e um exemplo fora do projeto, e por que o Caddy aponta para o `front:80`, e não para a 3000. Revisou o meu `Caddyfile` (achou o `X-Content-Type-Option` sem o "s", que o Caddy aceita e o navegador ignora) e o serviço no Compose (a imagem que faltava, a porta 433 no lugar da 443, o `Caddyfile` sem `./` virando um volume e, quando o container saiu na hora, a imagem `builder`, que só monta um Caddy). Achou a porta 80 da máquina ocupada, conferiu o TLS 1.3, os cabeçalhos e o login pelo HTTPS e escreveu a seção do Caddy no `docs/RUNNING.md`. O `Caddyfile`, o serviço e a origem no CORS foram meus |
| 21/12/2026 | Bloco 6 | Seguindo o checklist de entrega, conferiu os repositórios e o CI; tirou os prints com um roteiro num Chrome sem janela, com uma conta e projetos de demonstração, e os de terminal com a saída real dos testes, do newman, do Compose e de uma sessão por `curl`, com os tokens mascarados; escreveu o `ENTREGA.md`, com os links de código fixados no commit da tag, gerou o PDF e atualizou a seção "Uso de IA" do README. O print do navegador com o endereço `https://` foi meu. A revisão é minha |

---

## Verificação

**A cada bloco:**

```bash
# infraestrutura e API (na raiz do guarda-chuva; o PostgreSQL do host ocupa a 5432)
POSTGRES_HOST_PORT=5434 docker compose up -d postgres audit-postgres rabbitmq
# permission-service no profile dev (pela IDE ou ./mvnw spring-boot:run no permission_saas_api)
./mvnw verify    # no permission_saas_api; a partir do bloco 2, com Testcontainers (Docker rodando)

# front (no permission_saas_front)
npm run dev      # fluxo no navegador
npm run check    # build (tsc), lint e formatação
```

- **Bloco 1:** `docker compose up -d --build` sobe o front junto com o resto, e ele lista os projetos da
  API; um push em cada repositório roda o workflow, e um teste quebrado deixa o CI vermelho.
- **Bloco 2:** o CRUD completo no navegador continua igual depois da troca para Axios e React Hook Form;
  os testes do CRUD passam no CI.
- **Blocos 3 a 5:** sem token, a API responde 401; o projeto de outro cliente responde 404; um token
  adulterado ou expirado responde 401; um refresh reusado revoga a família inteira; depois do logout, o
  refresh é recusado; uma requisição CORS de outra origem é bloqueada; `curl -I https://localhost/...`
  pelo Caddy mostra o HSTS; o fluxo completo no navegador (cadastro → login → CRUD → exportar → importar
  → logout).
- **Bloco 6:** os 16 itens da rubrica conferidos um a um contra o código, os links e os prints.
