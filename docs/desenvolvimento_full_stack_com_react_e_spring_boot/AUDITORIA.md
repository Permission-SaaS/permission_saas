# Auditoria de código

A auditoria que guia a refatoração da disciplina (decisão 11 do [plano](PLAN.md)). A IA revisa a API
(`permission_saas_api`) e o front (`permission_saas_front`) e entrega cada achado com o motivo e o
esforço; o Jairo escolhe o que entra e quando.

- **1ª passada, bugs (18/11):** feita com o `/code-review` do Claude Code sobre os dois repositórios. Os
  achados mais graves foram conferidos no código antes de entrar aqui.
- **2ª passada, desenho do código (30/11):** feita lendo o código dos dois repositórios, sem o
  `/code-review`: duplicação, nomes, código morto das disciplinas anteriores e cobertura de testes. Achados
  A19 a A33, distribuídos pelos blocos. Aqui a rubrica pesa: a Etapa 5 e
  o item 13 pedem uma refatoração que elimine duplicações, e o item 7, testes abrangentes no back-end.

**Escolha do Jairo (18/11):** entram todos. Os que se ligam à disciplina vão para o bloco em que aquele
código já vai ser mexido; os outros ficam numa fila e são corrigidos quando sobrar tempo, já que o
cronograma está três dias adiantado. Quem faz cada um é decidido quando o item entrar; o que for novo
para o Jairo fica com ele.

**Escolha do Jairo na 2ª passada (30/11):** entram os quatro que a IA recomendou, cada um no seu bloco
(A20, A22, A24 e A27), e o A26, porque é segurança e faz parte da regra de dono do bloco 3. Os outros ficam registrados como *opcionais*: entram se o bloco tiver folga e, se
não entrarem, vão para os trabalhos futuros do relatório.

Esforço: **P** até 30 min · **M** de 1 a 2 h · **G** meio dia ou mais.

## Nos blocos da disciplina

### Bloco 2: CRUD, testes do CRUD e fundação do front

| # | Achado | Por que importa | Onde | Esforço | Feito |
|---|---|---|---|---|---|
| A01 | O handler genérico (`@ExceptionHandler(Exception.class)`) pega as exceções de erro do cliente do próprio Spring MVC e responde 500, com stack trace no log | UUID inválido no path, método não suportado, URL inexistente, tipo de conteúdo errado no import do CSV (o `API.md` promete 400) e violação de constraint viram 500. Os testes com MockMvc do bloco esbarram nisso | api: `shared/api/GlobalExceptionHandler` (estender `ResponseEntityExceptionHandler` ou tratar essas exceções antes do genérico) | M | [x] (30/11) |
| A02 | O Flyway roda com `validate-on-migrate: false` | Uma migration já aplicada pode ser editada sem aviso: o banco local fica com a versão antiga, e o do CI e do Testcontainers com a nova. **Antes de mudar, ver se foi desligado de propósito na divisão em repositórios** (há também `ignore-migration-patterns`) | api: `application.yml` | P | [x] (30/11; estava desligado desde o primeiro commit, sem motivo registrado) |
| A03 | O `<form>` do projeto não tem `noValidate`, contra a regra do `docs/ARCHITECTURE.md` do front | O balão nativo do navegador (para `1.5` ou `e` no limite de cargos) aparece antes e impede a nossa mensagem em português. A reescrita com React Hook Form precisa manter o `noValidate` | front: `ProjectForm.tsx` | P | [x] (03/12) |
| A04 | O `NotificationProvider` usa `crypto.randomUUID()`, que só existe em HTTPS ou em `localhost` | Pelo IP da rede (o front do Docker aberto no celular), toda notificação lança erro, e a mutação aparece como falha mesmo quando o servidor salvou. Some quando o Sonner substituir o provider; **até lá, no bloco 1, testar pelo `localhost`**. Ao corrigir, tirar o aviso do `docs/RUNNING.md` | front: `NotificationProvider.tsx` | P | [x] (02/12, saiu com o NotificationContext) |
| A18 | O Axios não tem timeout por padrão, e o `httpClient` atual desiste em 5 s (achado na revisão da parte A do bloco 1, 25/11) | Sem o `timeout` na instância do Axios, uma API lenta deixa a tela carregando sem fim. Com a API parada, o nginx já responde 504 em 5 s, mas uma API que aceita a conexão e demora não é coberta por ele | front: a instância do Axios que substitui o `httpClient` | P | [x] (30/11) |
| A34 | Revogar e conceder de novo o mesmo acesso num só `save` quebrava no índice único parcial `uq_role_routes_active` | Achado em 30/11, quando os testes passaram do H2 para o PostgreSQL do Testcontainers: num mesmo flush, o Hibernate grava os INSERTs antes dos UPDATEs, e a concessão nova entrava com a antiga ainda ativa. Pela API de hoje não aparece (revogar e conceder são duas requisições), mas o domínio permite e o import em JSON pode fazer. O H2 não tinha o índice | api: `ProjectRepositoryAdapter` (duas passadas, com flush no meio) | P | [x] (30/11) |
| A19 | As regras do agregado `Project` só têm teste de unidade no `update` *(opcional)* | O limite e o nome repetido de cargos, a rota repetida, conceder e revogar acesso, ativar, desativar e excluir não têm teste. A rubrica (item 7) pede testes abrangentes de alteração e exclusão, e o A12 e o import do bloco 5 mexem nessas regras | api: `ProjectTest` | M | [ ] |
| A20 | O código que as bibliotecas do ADR-017 substituem precisa sair no mesmo bloco | Duas formas de fazer a mesma coisa convivendo é a duplicação que a Etapa 5 pede para tirar, e quem mexer depois não sabe qual usar. No bloco 2: o `httpClient` (Axios), a pasta `NotificationContext/` (Sonner), o `useForm` com o `validateLogin` e o `validateProject` (React Hook Form + Zod), o `Modal`, o `Button`, o `LinkButton`, os `Card*` e o `formClasses` (shadcn/ui) e o `ProjectFormPage` (sheet). No bloco 4: o `store.ts` e o `authSlice` (Zustand). O `HttpError`, o `HttpStatus` e o `describeError` ficam se o interceptor do Axios continuar entregando o erro nesse formato. Cada saída atualiza o `docs/ARCHITECTURE.md` do front | front: `shared/`, `modules/*` | P por peça | [x] (07/12, no front; o Redux saiu em 20/12, no bloco 4) |
| A21 | Repetições nas telas de projeto *(opcional)* | A caixa de erro (`border-red-200 bg-red-50`) se repete em quatro componentes e vira o `Alert` do shadcn/ui. A conversão do formulário para a request (tirar espaços, descrição vazia vira `undefined`) está no `ProjectCreate` e no `ProjectEdit` e vai para o schema do Zod. E o erro das mutações é tratado de dois jeitos (criar mostra sempre a mesma mensagem; editar trata o 404 e o 409), o que se acerta na troca pelo Sonner | front: `ProjectCreate`, `ProjectEdit`, `ProjectDetail`, `LoginForm` | P | [x] (07/12) |

### Bloco 3: JWT no back-end e regra de dono

| # | Achado | Por que importa | Onde | Esforço | Feito |
|---|---|---|---|---|---|
| A05 | Criar projeto não confere se o `clientId` existe | Um UUID qualquer (ou o `VITE_DEV_CLIENT_ID` depois de zerar o banco) cria um projeto de um cliente que não existe. Com a regra de dono, o `clientId` passa a vir do token, e o caso some; o teste de segurança deve cobrir isso | api: `CreateProjectUseCase` | P | [x] (18/12) |
| A06 | O e-mail do cliente diferencia maiúsculas de minúsculas | `Maria@x.com` e `maria@x.com` viram duas contas, o que pesa no login por e-mail. Normalizar na entrada e garantir a unicidade sem diferenciar maiúsculas (migration) | api: `RegisterClientUseCase`, tabela de clientes | M | [x] (17/12) |
| A07 | `RegisterClientRequest.rawPassword` não tem `@NotBlank` | Uma senha vazia chega ao caso de uso | api: `RegisterClientRequest` | P | [x] (17/12) |
| A08 | A `ApiKey` não é conferida contra o dono do projeto (limitação já registrada no `DOMAIN.md` da API) | Na validação de permissão, uma chave de um cliente consulta o projeto de outro. É a mesma regra de dono do bloco, no outro esquema de autenticação | api: validação de permissão | M | [x] (20/12) |
| A22 | O `save` do cliente monta a entidade sem o `createdAt`, o `updatedAt` e o `deletedAt` | Hoje só o cadastro grava, então não aparece. No bloco, o login atualiza o cliente (tentativas, bloqueio, último acesso): cada gravação zera o `deletedAt`, e um cliente excluído volta a valer, e devolve o `createdAt` nulo. O `@PreRemove` da entidade, que preenche o `deletedAt` logo antes de apagar a linha, não tem efeito | api: `ClientRepositoryAdapter`, `ClientJpaEntity` | P | [x] (17/12) |
| A23 | O `Client` é só dados (`@Data`, nenhum método de regra) *(opcional)* | Os campos do bloqueio por tentativas já existem (`loginAttempts`, `blocked`, `blockExpiresAt`). A regra do bloco (contar a falha, bloquear por um tempo, liberar) deve nascer como métodos do `Client`, como no `Project`, e não no caso de uso nem no filtro de segurança; assim ela ganha teste de unidade sem banco | api: `identity/domain/client/Client` | M | [x] (18/12) |
| A24 | A validação de permissão, o núcleo do produto, não tem nenhum teste | A cadeia (`ValidatePermissionUseCase` e os três handlers) e o `CheckRouteAccessUseCase` só são exercitados pela coleção do Postman. O A08 muda essa cadeia, e os testes entram junto. No mesmo código, o comentário do `TokenValidationHandler` diz que login e JWT estão fora do escopo; com o bloco, ele precisa dizer que o JWT do painel não é o segundo fator do usuário final que o handler representa | api: `permission/`, `CheckRouteAccessUseCase` | M | [x] (20/12) |
| A25 | O `RegisterClientUseCaseTest` só cobre o caminho feliz *(opcional)* | Em 30/11 a convenção virou "teste todo em inglês", e ele, que já era em inglês, era o certo: os outros testes foram traduzidos, e o método dele virou `should...`. Falta o que o doc mostra e o código não tem: o teste do e-mail repetido. O A06 mexe no cadastro, e esse teste entra junto | api: `RegisterClientUseCaseTest`, `docs/TEST-ARCHITECTURE.md` | P | [x] (17/12) |
| A26 | O `DELETE /projects/{id}/purge` apaga um projeto de vez e precisa entrar na regra de dono | Ele existe para a coleção do Postman limpar o que cria e fica num caminho diferente dos outros, o que facilita esquecê-lo ao aplicar a regra. Sem ela, qualquer usuário logado apaga o projeto de outro, sem volta | api: `ProjectController`, `PurgeProjectUseCase` | P | [x] (18/12) |

### Bloco 4: JWT no front e logout seguro

| # | Achado | Por que importa | Onde | Esforço | Feito |
|---|---|---|---|---|---|
| A09 | O logout não limpa o cache do React Query | Com os projetos por dono, quem entra em seguida na mesma aba vê por um instante os projetos de quem saiu. `queryClient.clear()` no logout | front: `AppLayout.tsx` (o logout vai para o Zustand) | P | [x] (20/12) |

### Bloco 5: exportar, importar e refatorar

| # | Achado | Por que importa | Onde | Esforço | Feito |
|---|---|---|---|---|---|
| A10 | A normalização do path (barra no começo, sem barra no fim) só existe no import do CSV | `/orders/` cadastrado pela API e `orders` vindo do CSV viram duas rotas, e a concessão de uma não vale para a outra. O import em JSON também cria rotas, então a regra vai para o domínio (`Route` e `Project.addRoute`) e para a validação | api: `RouteImportProcessor`, domínio de rotas | M | [x] (20/12) |
| A11 | O import do CSV não confere o tamanho dos campos (nome ≤ 80, path e descrição ≤ 255) | Um nome longo derruba o lote inteiro no commit: o passo falha, e as linhas seguintes nem são lidas. O import em JSON precisa da mesma validação | api: `RouteImportProcessor` | P | [x] (20/12) |
| A12 | O projeto não tem trava otimista (`@Version`) | Dois "adicionar cargo" ao mesmo tempo passam pela regra do limite e gravam cargos além do máximo; nada no banco impede | api: `ProjectJpaEntity` (migration + `@Version`, conflito vira 409) | M | [ ] |
| A27 | As regras da rota e do cargo estão espalhadas fora do agregado | A lista de métodos HTTP válidos está em três lugares (`AddRouteRequest`, `ValidatePermissionRequest`, `RouteImportProcessor`); comparar método e path, em quatro (`Project.addRoute`, `CheckRouteAccessUseCase`, `FindProjectRoutesUseCase`, o import); achar o cargo pelo nome, em dois; e o "projeto não excluído" (`getDeletedAt() == null`), em dois casos de uso. O `Project.allows()` existe, e só os testes o usam. Um tipo para o método HTTP e métodos no domínio (`Route.matches`, `Project.findRoleByName`, `Project.isDeleted`) deixam cada regra num lugar só. É o "eliminar duplicações" da Etapa 5 e do item 13; completa o A10 e faz o A16 mudar num lugar só | api: `project/`, `permission/api` | M | [x] (20/12) |
| A28 | As classes de domínio usam `@Data`: setter público em todo campo, e o `getRoles()` e o `getRoutes()` devolvem a lista interna *(opcional)* | Hoje ninguém fura as regras assim. Mas o import em JSON cria projetos com cargos e rotas, e um `setRoles` ou um `getRoles().add` passaria por cima do limite de cargos e do nome repetido sem o compilador avisar. Trocar por `@Getter` com os setters necessários e devolver listas só de leitura, começando pelo agregado (`Project`, `Role`, `Route`, `RoleRoute`) | api: `project/domain/` | M | [ ] |
| A29 | Código morto da disciplina de Spring Boot *(opcional)* | O `ProjectDemoRunner` só roda com o profile `demo`, que nada liga, e imprime com `System.out`; o `FindAllProjectsUseCase` só existe para ele; o `findAll()` e o `findAllActive()` do `ProjectRepository` (e a consulta derivada que o segundo usa) ficam sem uso; e o `toString()` escrito à mão no `Project` repete o que o `@Data` já gera. As tags da disciplina guardam a versão antiga | api: `project/` | P | [x] (18/12) |
| A30 | O import do CSV não tem teste de unidade *(opcional)* | A detecção da codificação e do separador e o descarte de linhas só são cobertos pela pasta `6. Spring Batch` da coleção do Postman. O A10, o A11 e o import em JSON mexem nesse código | api: `RouteImportProcessor`, `BatchRouteImporter` | M | [ ] |

## Fila para os dias de folga

Fora do tema da disciplina (cobrança, integração com o audit-service, desempenho). Entram quando sobrar
tempo; o que não entrar vai para os trabalhos futuros do relatório.

| # | Achado | Por que importa | Onde | Esforço | Feito |
|---|---|---|---|---|---|
| A13 | Cadastrar um plano com nome repetido dá 500 | O `PlanRepository.findByName` existe e nunca é usado; deveria ser um 409 de domínio. O nome também não tem `@Size` | api: `RegisterPlanUseCase` | P | [ ] |
| A14 | Pagamento recusado: o `throw` dentro do `@Transactional` desfaz o registro da assinatura recusada | O código quer guardar a tentativa recusada, mas o rollback apaga. Hoje não aparece porque o simulador sempre aprova | api: `SubscribeToPlanUseCase` | P | [ ] |
| A15 | Qualquer erro do Feign, inclusive 4xx e falha de leitura da resposta, vira "audit-service fora do ar" (503) | Se o contrato copiado (ADR-008) divergir, a resposta aponta uma queda que não existe | api: `AuditTrailClientAdapter` | P | [ ] |
| A16 | A rota com parâmetro (`orders/{id}`, o próprio exemplo do `API.md`) nunca bate com o path real (`/orders/42`) | A comparação é por texto literal; a concessão só vale se quem chama mandar `/orders/{id}`. Pede casamento por padrão | api: `CheckRouteAccessUseCase` | G | [ ] |
| A17 | Cada `/validate-permission` carrega o projeto inteiro (cargos, rotas e concessões), além do bcrypt contra cada chave ativa (limitação do `DOMAIN.md`) | Com 50 cargos, são cerca de 53 SELECTs por validação, no caminho mais usado do produto. Uma consulta direta e uma busca da chave em O(1) resolvem | api: `CheckRouteAccessUseCase`, busca da `ApiKey` | G | [ ] |
| A31 | Nomes inconsistentes na API | Os repositórios do Spring Data se chamam `JpaClientRepository` e `JpaProjectRepository` em identity e project, e `PlanJpaRepository`, `ApiKeyJpaRepository` e `SubscriptionJpaRepository` em billing; o módulo `audit` tem duas classes `AuditEventResponse` (a da API e a do contrato do Feign); e os pacotes `domain/dto` de billing e permission guardam objetos do domínio (o pedido e o resultado do pagamento e da validação), não DTOs | api | P | [ ] |
| A32 | Comentários e textos | Os Javadoc do `ProjectRepositoryAdapter`, do `RoleJpaMapper` e do `RoleRouteJpaMapper` estão quebrados no meio da frase, efeito de um formatador antigo (entra junto com a migração para o Spotless); e os textos do Swagger estão sem acento ("Obtem", "descricao", "excluido") | api | P | [ ] |
| A33 | Testes fora do tema da disciplina | O `audit-service` e o `config-server` não têm nenhum teste (o CI só confere que compilam), o front também não, e a assinatura de plano (`SubscribeToPlanUseCase`, onde estão o A13 e o A14) não tem teste. O que não entrar vai para os trabalhos futuros do relatório | audit, config, front, api: billing | G | [ ] |
| A35 | O `GET /audit-events` exige o token, mas não filtra pelo dono | Qualquer cliente logado lê a trilha de todos: o projeto, o cargo, a rota e o resultado das validações dos outros clientes. A regra de dono do bloco 3 ainda não chega ao módulo `audit`; o filtro pelos projetos do cliente precisa passar ao `audit-service`, que já filtra por `projectId`. Achado em 20/12, no fechamento do bloco 3 | api: `audit` (`AuditTrail`); audit-service | M | [ ] |
| A36 | O `POST /plans` aceita qualquer cliente logado | Não existe papel de administrador, então qualquer cliente cadastra um plano, com preço. Registrado como limitação no `API.md` da api (20/12) | api: `PlanController`, `SecurityConfig` | M | [ ] |
| A37 | Os pacotes `domain/dto` guardam value objects, não DTOs | Neste projeto, DTO é o contrato HTTP (`api/dto`). O `permission/domain/dto` e o `billing/domain/subscription/dto` guardam os objetos que entram e saem das portas, e o nome confunde: por isso o `DenialReason` foi para `permission/domain` em 20/12. Renomear mexe em dois módulos | api: `permission`, `billing` | P | [ ] |
| A38 | `ClientRepository.existsById` não é usado | Código morto na porta e no adapter: nenhum caso de uso o chama | api: `identity` | P | [ ] |
