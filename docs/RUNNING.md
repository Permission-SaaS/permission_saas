# Como rodar e desenvolver

Guia do ambiente: como subir a solução, como cada aplicação é configurada em cada ambiente, como
rodar fora do Docker, depurar e testar. A visão geral e o comando para subir tudo estão no
[`README.md`](../README.md).

## Pré-requisitos

- Docker + Docker Compose (v2, comando `docker compose`). Basta isso para subir a solução: o build
  das aplicações acontece dentro das imagens.
- Para rodar fora do Docker: JDK 21. O Maven Wrapper (`./mvnw`) já está em cada projeto e baixa a
  versão certa do Maven sozinho. O front, fora do Docker, pede o Node.js 22.22+ (ver o
  [`README.md` do front](https://github.com/Permission-SaaS/permission_saas_front#readme)).

Cada aplicação é um projeto Maven independente, com seu próprio `pom.xml`, `mvnw` e `Dockerfile`, no
seu próprio repositório, incluído aqui como submódulo: os comandos `./mvnw` rodam **dentro** da pasta
do projeto (ADR-008 e ADR-015 em [`ARCHITECTURE.md`](ARCHITECTURE.md)).

## Clonar

```bash
git clone --recurse-submodules https://github.com/Permission-SaaS/permission_saas.git
```

Sem o `--recurse-submodules`, as pastas `permission_saas_*` vêm vazias; resolva com
`git submodule update --init`. Como trabalhar dentro delas está em
[Trabalhar com os submódulos](#trabalhar-com-os-submódulos).

## Subir tudo com o Docker Compose

```bash
cp .env.example .env
docker compose up -d --build
```

Sobem oito containers, na rede que o Compose cria para o projeto:

| Container            | Imagem                          | Porta na máquina            | Fala com                                                    |
| -------------------- | ------------------------------- | --------------------------- | ----------------------------------------------------------- |
| `config-server`      | `permission_saas_config/Dockerfile` | 8888                    | — (lê `config-repo/`, montado como volume)                  |
| `permission-service` | `permission_saas_api/Dockerfile`    | 8080                    | `config-server:8888`, `postgres:5432`, `audit-service:8081`, `rabbitmq:5672` |
| `audit-service`      | `permission_saas_audit/Dockerfile`  | 8081                    | `config-server:8888`, `audit-postgres:5432`, `rabbitmq:5672` |
| `postgres`           | `postgres:16`                   | 5432 (`POSTGRES_HOST_PORT`) | —                                                           |
| `audit-postgres`     | `postgres:16`                   | 5433                        | —                                                           |
| `rabbitmq`           | `rabbitmq:4-management`         | 5672 · 15672 (painel)       | —                                                           |
| `front`              | `permission_saas_front/Dockerfile`  | 3000                    | `permission-service:8080` (o nginx repassa o `/api`)        |
| `caddy`              | `caddy:2.11.9-alpine`           | 443                         | `front:80` (o HTTPS termina nele)                           |

### Desenvolvimento e versão de servidor

A configuração fica em dois arquivos. O `docker-compose.yml` tem o que um servidor publicaria: a 443 (o
Caddy, com HTTPS), a 3000 (o front) e a 8080 (a API que os sistemas dos clientes chamam). O `docker-compose.override.yml` tem o que
só serve para desenvolver: as outras portas da tabela, o debug remoto (`JAVA_TOOL_OPTIONS` e as portas
5005 e 5006) e o live reload (`develop.watch`).

```bash
docker compose up -d --build                        # desenvolvimento: junta os dois arquivos
docker compose -f docker-compose.yml up -d --build  # versão de servidor: só a base
docker compose config                               # o resultado da junção, para conferir
```

- Sem `-f`, o Compose lê o `docker-compose.override.yml` sozinho. Com `-f docker-compose.yml`, ele fica de
  fora.
- O override só **acrescenta**: as portas dele se somam às da base, e as variáveis do `environment` se
  juntam por nome. Ele não consegue fechar uma porta que esteja na base, por isso a base é a versão
  enxuta e nenhuma porta vai nos dois arquivos.
- Sem a porta publicada, o container continua alcançável pelos outros na rede do Compose (a API fala com
  `postgres:5432` nos dois casos). A porta publicada só abre o acesso de fora.
- Na versão de servidor, o `audit-service`, o Config Server, os bancos e o RabbitMQ ficam fechados para
  fora. O `audit-service` não tem Spring Security, então não pode ter porta aberta num servidor.

- As duas aplicações sobem com o profile `prod`, e só depois que o `config-server`, o banco de cada
  uma e o `rabbitmq` estão `healthy`.
- Entre containers, o endereço é o **nome do serviço** e a porta de dentro, nunca `localhost`: num
  container, `localhost` é o próprio container.
- As migrations do Flyway de cada aplicação rodam na subida, cada uma no seu banco.
- O `front` sobe depois que o `permission-service` está `healthy`. A imagem tem dois estágios: o Node
  roda o `npm ci` e o `npm run build`, e o nginx serve só o `dist/`, sem Node nem código-fonte. O
  `nginx.conf` do front devolve o `index.html` para qualquer rota do React Router (o F5 em
  `/projects/...` funciona) e repassa o `/api/...` para o `permission-service:8080`, sem o prefixo,
  como o proxy do Vite faz em desenvolvimento. Com a API parada, o `/api` responde 504 em 5 s.
- O front não tem mais variável de build: o dono dos projetos vem do login (bloco 4 da Full Stack). Uma
  variável `VITE_` fica gravada no JavaScript e visível no navegador, então segredo nunca vai numa delas.
- Abra o front por `http://localhost:3000`. Pelo IP da rede (por exemplo, no celular), o login é
  recusado, porque a origem não está na lista do CORS, e mesmo liberada o F5 perderia a sessão: o cookie
  do refresh é `Secure`, e o navegador só o guarda em HTTPS ou no `localhost`. Os avisos na tela também
  quebram, porque o `crypto.randomUUID()` só existe nesses dois casos.
- Os dados ficam em volumes (`permission_saas_pgdata`, `audit_pgdata`); o arquivo
  `logs/audit-events.txt` do `audit-service` fica no volume `audit_logs`, e as mensagens do RabbitMQ
  no `rabbitmq_data`. Tudo isso sobrevive a
  `docker compose down`; só `down -v` apaga.

```bash
curl http://localhost:8080/ping                  # pong
curl http://localhost:8081/actuator/health       # {"status":"UP",...}
curl http://localhost:3000/api/ping              # pong, pelo nginx do front
docker compose ps                                # os sete como "healthy" e o caddy "Up"
curl -kI https://localhost/                      # HTTPS pelo Caddy, com os cabeçalhos de segurança
```

### HTTPS local com o Caddy

O `caddy` fica na frente do front (bloco 3 da Full Stack): recebe na 443, fala HTTPS com o navegador e
repassa para o `front:80` por dentro da rede do Compose; o nginx continua repassando o `/api` para a API.
A configuração é o `Caddyfile` da raiz:

- `tls internal`: o Caddy cria uma **autoridade certificadora local** e emite com ela o certificado do
  `localhost`. A criptografia é a mesma de um certificado de verdade (TLS 1.3), mas o navegador e o `curl`
  não conhecem essa autoridade, então avisam. A autoridade fica no volume `caddy_data`, para não mudar a
  cada container novo.
- Os cabeçalhos de segurança em toda resposta: `Strict-Transport-Security` (HSTS), `X-Content-Type-Options:
  nosniff`, `X-Frame-Options: DENY` e `Referrer-Policy: strict-origin-when-cross-origin`.
- O CORS da API aceita a origem `https://localhost` (`config-repo/permission-service-prod.yml`), além da
  `http://localhost:3000`. Depois de mudar a lista, reinicie o `permission-service`, que a lê ao subir.
- Só a 443 é publicada: o redirecionamento de `http` para `https` precisaria da 80, que pode estar ocupada
  na máquina. As portas 3000 e 8080 continuam publicadas por enquanto; o deploy decide depois.
- No deploy, o mesmo `Caddyfile` serve trocando o `localhost` pelo domínio e tirando o `tls internal`: o
  Caddy pede o certificado ao Let's Encrypt sozinho.

**Para o navegador parar de avisar**, confie na autoridade local. É uma mudança de segurança da sua
máquina, então é opcional, e só vale para este computador:

```bash
docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt caddy-root.crt
```

No Chrome: Configurações → Privacidade e segurança → Segurança → Gerenciar certificados → Autoridades →
Importar o `caddy-root.crt`, marcando "confiar para identificar sites". Sem isso, o aviso aparece, e o
"Avançado → Continuar para localhost" abre o site do mesmo jeito, com a conexão criptografada.

**Porta 5432 ocupada** por um PostgreSQL instalado na máquina (só no desenvolvimento, que é onde o banco
fica publicado): publique o banco em outra porta com
`POSTGRES_HOST_PORT=5434 docker compose up -d --build`, ou ponha `POSTGRES_HOST_PORT=5434` no `.env`.
Isso só muda o acesso de fora: entre containers, o banco continua em `postgres:5432`.

## Profiles e variáveis de ambiente

Cada aplicação tem três arquivos de configuração em `src/main/resources/` (ADR-011):

| Arquivo                | Quando vale                                      | O que tem                                                                                                    |
| ---------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `application.yml`      | sempre                                           | O que não muda entre ambientes: Flyway, `ddl-auto: validate`, timeouts do Feign, actuator, porta via `SERVER_PORT` |
| `application-dev.yml`  | profile `dev`, o padrão quando nenhum é ativado | Banco e `audit-service` em `localhost`, SQL no log, segredos de mentira. **Toda variável tem valor padrão** |
| `application-prod.yml` | profile `prod`, ativado pelo Docker Compose      | A importação do Config Server e os segredos, de variável de ambiente **sem valor padrão**. Endereços e log de SQL vêm do Config Server |

O profile é escolhido por `SPRING_PROFILES_ACTIVE`. Na máquina, sem nada definido, vale o `dev`: não
precisa de `.env` nem de `export`. O Compose define `prod` e passa a cada container os segredos dele;
o resto, cada serviço busca no Config Server.

Em `prod`, se faltar uma variável ou o Config Server não responder, o serviço não sobe, de propósito:
é melhor do que subir apontando para o banco errado. Com o Config Server fora do ar, o erro é
`ConfigClientFailFastException: Could not locate PropertySource and the resource is not optional`.

| Variável                                                   | Quem lê   | `dev` (valor padrão)                                          | No Compose (`prod`)                                               |
| ---------------------------------------------------------- | --------- | ------------------------------------------------------------- | ----------------------------------------------------------------- |
| `SPRING_PROFILES_ACTIVE`                                   | os dois   | não definida, vale `dev`                                      | `prod`                                                            |
| `CONFIG_SERVER_URL`                                        | os dois   | não usada: o `dev` não fala com o Config Server               | `http://config-server:8888`                                       |
| `DB_URL`                                                   | os dois   | `localhost:5432/permissions_saas` · `localhost:5433/audit_db` | não usada: o endereço vem do Config Server                       |
| `DB_USERNAME` / `DB_PASSWORD`                              | os dois   | `saas`/`saas123` · `audit`/`audit123`                         | os mesmos, definidos no `docker-compose.yml`                     |
| `SERVER_PORT`                                              | os dois   | `8080` · `8081`                                               | não definida (vale o padrão)                                      |
| `AUDIT_SERVICE_URL`                                        | principal | `http://localhost:8081`                                       | não usada: o endereço vem do Config Server                       |
| `RABBITMQ_HOST`                                            | os dois   | `localhost`                                                   | não usada: o endereço vem do Config Server                       |
| `RABBITMQ_USERNAME` / `RABBITMQ_PASSWORD`                  | os dois   | `saas`/`saas123`                                              | os mesmos, definidos no `docker-compose.yml`                     |
| `SWAGGER_USERNAME` / `SWAGGER_PASSWORD`                    | principal | `admin`/`admin123`                                            | vêm do `.env`                                                     |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET`                | principal | valores de mentira                                            | vêm do `.env` (\*)                                                |
| `JWT_SECRET`                                               | principal | um segredo só de desenvolvimento, com 43 bytes                | vem do `.env`; precisa de pelo menos 32 bytes (\*\*)              |
| `POSTGRES_HOST_PORT`                                       | o Compose | —                                                             | `5432`: porta da **máquina** em que o override publica o banco principal |

(\*) O login com o Google ainda não é usado: o `SecurityConfig` desabilita o `oauth2Login`. Mesmo
assim, o client do Google precisa de um valor não vazio para o contexto subir. Não é preciso criar
credencial no Google Cloud Console.

(\*\*) O `JWT_SECRET` assina e confere os tokens com HS256, que exige pelo menos 32 bytes: com menos, a
aplicação não sobe. Gere um aleatório com `openssl rand -base64 32`.

O `.env` serve só ao Compose, que o lê sozinho e repassa aos containers apenas os segredos. O Spring
Boot não lê `.env`. Não o exporte num terminal: uma variável `SPRING_DATASOURCE_*` que tenha sobrado
num `.env` antigo ganha de qualquer profile.

## Configuração centralizada (Config Server)

No `prod`, cada serviço pede a sua configuração ao `config-server` na subida, pelo próprio nome e
profile. Os arquivos ficam em [`config-repo/`](../config-repo/) (ADR-012):

| Arquivo                                   | Vale para                        | O que tem                              |
| ----------------------------------------- | -------------------------------- | -------------------------------------- |
| `config-repo/application-prod.yml`        | todos os serviços em `prod`      | log de SQL desligado, endereço do RabbitMQ |
| `config-repo/permission-service-prod.yml` | a aplicação principal em `prod`  | endereço do banco e do `audit-service`; as origens do CORS (o front na porta 3000) |
| `config-repo/audit-service-prod.yml`      | o `audit-service` em `prod`      | endereço do banco                      |

Senhas e segredos não ficam no `config-repo/`: o Config Server entrega a configuração em texto puro.
Para ver o que cada serviço recebe (ou pela pasta `4. permission_saas_config (8888)` do Postman):

```bash
curl http://localhost:8888/permission-service/prod
curl http://localhost:8888/audit-service/prod
```

Para mudar uma configuração, edite o arquivo em `config-repo/` e reinicie só o serviço afetado, por
exemplo `docker compose restart audit-service`. Não é preciso rebuild, porque o `config-repo/` entra
no container como volume.

## Mensageria (RabbitMQ)

A gravação da auditoria vai por mensagem: a aplicação principal publica cada validação de permissão
na fila `audit.events`, e o `audit-service` consome e grava (ADR-013; o formato da mensagem está no
[`API.md` do `audit-service`](https://github.com/Permission-SaaS/permission_saas_audit/blob/main/docs/API.md#mensageria--fila-auditevents-rabbitmq)).

- **Painel:** http://localhost:15672, usuário `saas`, senha `saas123`. Na aba *Queues* estão a
  `audit.events` e a `audit.events.dlq`, para onde vão as mensagens que não puderam ser gravadas.
- **Ver as mensagens sem tirá-las da fila:** na fila, *Get messages* com *Ack mode* = "Nack message
  requeue true". As contagens da fila (*Ready*, *Consumers*) são atualizadas a cada 5 segundos, então
  logo depois de uma mudança podem estar atrasadas; o *Get messages* mostra o que está lá na hora.
- **Logs do fluxo:** `docker compose logs -f permission-service audit-service | grep "Audit message"`
  mostra cada mensagem publicada (`published`) e gravada (`registered`).
- **Demonstração com o consumidor parado:** `docker compose stop audit-service`, valide permissões, veja
  as mensagens esperando na fila e religue com `docker compose start audit-service`. A pasta
  `Consumidor fora do ar (manual)`, em `5. RabbitMQ` no Postman, faz o roteiro com asserções. As outras
  duas subpastas de `5. RabbitMQ` testam o caminho feliz e a fila de mortas sem passo manual.

## Importação de rotas em lote (Spring Batch)

`POST /projects/{projectId}/routes/import` recebe um CSV (colunas `name`, `httpMethod`, `path` e
`description`, nessa ordem, separadas por `,` ou `;`, em UTF-8 ou Windows-1252) e
dispara o job `importRoutesJob`, que lê em lotes de 10, normaliza ou descarta cada linha e grava as
rotas (ADR-014; regras no [`API.md` da aplicação principal](https://github.com/Permission-SaaS/permission_saas_api/blob/main/docs/API.md)). Use o `projectId` de um projeto existente, por exemplo o
criado pela pasta `1. Fluxo completo` do Postman:

```bash
curl -F "file=@docs/postman/rotas-exemplo.csv" http://localhost:8080/projects/<projectId>/routes/import
# {"executionId":1,"status":"COMPLETED","read":16,"imported":12,"discarded":4}
```

O mesmo exemplo com ponto e vírgula, como o Excel em português salva, está em
`docs/postman/rotas-exemplo-ponto-e-virgula.csv` e dá o mesmo resultado num projeto que ainda não tenha
essas rotas.

Para conferir os acentos, `docs/postman/rotas-exemplo-com-acentos.csv` está em UTF-8 e
`docs/postman/rotas-exemplo-com-acentos-windows-1252.csv` tem o mesmo conteúdo em Windows-1252, como o Excel
salva no Windows. Nos dois, "Relatório de vendas" precisa chegar com o acento.

- **Histórico das execuções:** cada execução fica nas tabelas do Spring Batch, criadas pela migration
  `V11`. Para ver os contadores de cada uma:
  ```bash
  docker compose exec postgres psql -U saas -d permissions_saas -c \
    "select job_execution_id, status, read_count, filter_count, write_count, read_skip_count, commit_count from batch_step_execution"
  ```
  O `commit_count` mostra os lotes: 2 para o arquivo de exemplo (10 linhas e depois 6).
- **Logs:** `docker compose logs permission-service | grep "Route import"` mostra cada lote gravado e
  cada linha descartada, com o motivo.
- **Postman:** a pasta `6. Spring Batch`, que cria e remove os próprios projetos e importa os dois CSVs. No
  newman, rode com `--working-dir docs/postman` para ele achar os arquivos.

## Rodar na máquina (profile `dev`)

Só a infraestrutura no Docker (os bancos e o RabbitMQ); as aplicações na IDE ou no terminal, cada
uma no seu:

```bash
docker compose up -d postgres audit-postgres rabbitmq
cd permission_saas_api && ./mvnw spring-boot:run     # 8080, banco em localhost:5432
cd permission_saas_audit && ./mvnw spring-boot:run   # 8081, banco em localhost:5433
```

Nenhuma variável é necessária, e o Config Server não é usado: o profile `dev` já aponta tudo para
`localhost`. Com o banco publicado em outra porta, troque o endereço pela variável `DB_URL`, o mesmo
mecanismo que o Compose usa:

```bash
POSTGRES_HOST_PORT=5434 docker compose up -d postgres
cd permission_saas_api && DB_URL=jdbc:postgresql://localhost:5434/permissions_saas ./mvnw spring-boot:run
```

Ao depurar, um breakpoint parado no `audit-service` estoura o timeout de 2s do cliente Feign. Para
depurar com calma, suba a aplicação principal com
`--spring.cloud.openfeign.client.config.audit-service.read-timeout=600000`.

## Debug remoto do container

O agente de debug (JDWP) **não** está dentro das imagens: o `Dockerfile` traz só o necessário para
rodar a aplicação. Quem liga o debug é o `docker-compose.override.yml`, pela variável `JAVA_TOOL_OPTIONS`,
que a JVM lê na partida, e por isso ele só existe no desenvolvimento: o JDWP deixa executar código no
container, sem senha, e não pode existir num servidor. A aplicação principal escuta na porta `5005` e o `audit-service` na `5006`. Na IDE,
anexe (attach) um **Remote JVM Debug** em `localhost:5005` ou `localhost:5006`. O processo sobe com
`suspend=n`, ou seja, não espera o debugger conectar para iniciar.

## Live reload com `docker compose watch`

`docker compose watch` observa o `src/` e o `pom.xml` de cada aplicação, e o `./.env` no caso da
principal, e rebuilda só o container afetado. Os blocos `develop.watch` ficam no override, então ele só
funciona no desenvolvimento, sem `-f`:

```bash
docker compose up -d --build   # sobe a stack uma vez
docker compose watch           # em outro terminal, fica observando e rebuildando
```

## Build e testes

Em cada projeto (`permission_saas_api/`, `permission_saas_audit/`, `permission_saas_config/`):

```bash
./mvnw clean package -DskipTests   # build
./mvnw test                        # testes de unidade
./mvnw test -Dtest=ClassName       # uma classe específica
./mvnw verify                      # inclui os testes de integração (*IT)
```

Os testes de integração da aplicação principal (`*IT`) rodam num PostgreSQL 16 de verdade, que o
Testcontainers sobe num container durante o `./mvnw verify`: precisam do Docker rodando, mas não do banco
local nem do Config Server. Os de unidade não precisam de nada. Os outros dois projetos ainda não têm testes automatizados.

## Integração contínua (GitHub Actions)

Cada repositório de aplicação tem um workflow em `.github/workflows/push-ci.yml`. Ele roda a cada push,
em qualquer branch, e também à mão, pelo botão "Run workflow" da aba Actions. A cada execução, o GitHub
cria uma máquina nova (`ubuntu-latest`), o workflow instala a versão certa do Java ou do Node e roda o
mesmo comando que confere o repositório na sua máquina:

| Repositório              | Ambiente          | Comando                    | O que confere                                                                                   |
| ------------------------ | ----------------- | -------------------------- | ----------------------------------------------------------------------------------------------- |
| `permission_saas_api`    | Java 21 (Temurin) | `./mvnw -B verify`         | o build, os testes de unidade (com a verificação do Spring Modulith) e os de integração (`*IT`, num PostgreSQL do Testcontainers) |
| `permission_saas_audit`  | Java 21 (Temurin) | `./mvnw -B verify`         | o build (o serviço ainda não tem testes)                                                        |
| `permission_saas_config` | Java 21 (Temurin) | `./mvnw -B verify`         | o build                                                                                         |
| `permission_saas_front`  | Node 24           | `npm ci` e `npm run check` | os tipos (`tsc -b`), o build do Vite, o ESLint e o Prettier                                     |

- O resultado aparece ao lado de cada commit (✓ ou ✗), na aba Actions e no selo do README de cada
  repositório. Um CI vermelho não recusa o push: ele avisa.
- As dependências do Maven e do npm ficam em cache entre as execuções, com a chave tirada do `pom.xml` ou
  do `package-lock.json`. No front, a primeira execução levou ~1 min, e a seguinte, com o cache, ~20 s.
- O token do workflow só lê o repositório (`permissions: contents: read`), e nenhum segredo é necessário:
  os testes da api usam o profile `test`.
- O guarda-chuva não tem CI. Um push num submódulo dispara o CI daquele repositório, e o guarda-chuva só
  registra o ponteiro.
- Para reproduzir uma falha, rode o mesmo comando na pasta do repositório.

## Coleção do Postman

A coleção fica em `docs/postman/permission-saas.postman_collection.json`, com asserções em cada
requisição. As pastas rodam de cima para baixo:

| Pasta                              | O que tem                                                                                         |
| ---------------------------------- | ------------------------------------------------------------------------------------------------- |
| `1. Fluxo completo`                | O caminho feliz de ponta a ponta. Cria o cliente, entra com ele (passo `2b`, que guarda o `accessToken`) e cria o plano, a ApiKey, o projeto, o cargo e a rota que as pastas seguintes usam: **rode-a primeiro** |
| `2. permission_saas_api (8080)`    | Uma subpasta por módulo (`shared`, `identity`, `billing`, `permission`, `project`, `audit`), com os endpoints e os casos de erro. O `identity` tem a sessão inteira de um segundo cliente (login, `/auth/me`, refresh, reuso, logout); o `project` e o `permission` usam esse cliente para mostrar a regra de dono. O `project/export-import` exporta o projeto do fluxo, importa o arquivo como projeto novo e o remove no fim |
| `3. permission_saas_audit (8081)`  | O `audit-service` chamado direto                                                                  |
| `4. permission_saas_config (8888)` | A configuração que o Config Server entrega                                                        |
| `5. RabbitMQ`                      | `Caminho feliz`, `Mensagem invalida vai para a fila de mortas` e `Consumidor fora do ar (manual)` |
| `6. Spring Batch`                  | A importação de rotas com vírgula, com ponto e vírgula e com acentos em UTF-8 e Windows-1252, em projetos que a pasta cria e remove |

Para rodar sem abrir o Postman, da raiz do guarda-chuva e com a stack no ar:

```bash
npx newman run docs/postman/permission-saas.postman_collection.json --working-dir docs/postman \
  --folder "1. Fluxo completo" --folder "2. permission_saas_api (8080)" \
  --folder "3. permission_saas_audit (8081)" --folder "4. permission_saas_config (8888)" \
  --folder "Caminho feliz" --folder "Mensagem invalida vai para a fila de mortas" --folder "6. Spring Batch"
```

- O `--working-dir` faz o newman achar os CSVs da pasta `6. Spring Batch`.
- **Autenticação (bloco 3 da Full Stack).** A coleção manda o Bearer `{{accessToken}}` em toda requisição que não
  diz o contrário; o passo `2b. Entrar (login)` guarda o token, que vale 15 minutos. Num uso manual mais longo no
  Postman, rode o `2b` de novo. As rotas públicas (cadastro, login, refresh, logout, ping, health, `GET` de planos
  e `POST /validate-permission`, que se autentica pela ApiKey) e os outros serviços estão com *No Auth*: um token
  vencido numa rota pública também responderia 401. Nenhum corpo leva `clientId`: o cliente é o do token.
- **O cookie do refresh vai à mão.** Chamando direto a porta 8080, o caminho é `/auth/refresh`, e o cookie de
  `Path=/api/auth` não volta sozinho. As requisições de sessão da pasta `identity` leem o `refresh_token` do
  `Set-Cookie` e o mandam no cabeçalho `Cookie`.
- A subpasta `Consumidor fora do ar (manual)` fica de fora porque pede parar e religar o `audit-service`
  no meio. O roteiro está na descrição dela.
- Cada execução cria dados novos (cliente, plano, projeto do fluxo completo) e deixa uma mensagem de teste
  na `audit.events.dlq`, com `source` começando por `postman-dlq-test-`. Para esvaziar a DLQ, use *Purge
  Messages* na fila, no painel do RabbitMQ.

## Trabalhar com os submódulos

Cada pasta `permission_saas_*` é um repositório Git comum, com histórico, branches e `origin` próprios.
O guarda-chuva guarda só **qual commit** de cada um compõe o sistema (o `.gitmodules` lista as URLs).

Configuração recomendada, uma vez por clone do guarda-chuva:

```bash
git config submodule.recurse true          # pull e checkout também atualizam os submódulos
git config push.recurseSubmodules check    # recusa publicar um commit de submódulo que não está no GitHub
git config status.submoduleSummary true    # git status resume os commits novos de cada submódulo
```

**Mudar o código de uma aplicação:**

```bash
cd permission_saas_api
git switch main            # depois de um "submodule update", o submódulo fica em HEAD destacado
# ... editar, testar ...
git commit -am "feat(project): ..." && git push
```

Commitar em HEAD destacado deixa o commit fora de qualquer branch, e ele se perde fácil: confira o
branch antes (`git branch --show-current`).

**Registrar no guarda-chuva a versão que funciona junto** (o ponteiro de cada submódulo). Ele só
avança nos marcos, e não a cada commit do submódulo (decidido em 12/11/2026):

- **Quando:** no fim de um passo ou funcionalidade, antes de uma tag de entrega, ou quando o Compose ou
  a documentação do guarda-chuva dependem da mudança. No dia a dia, o ponteiro atrasado não quebra
  nada.
- **No mesmo commit:** se o passo também mudou algo no guarda-chuva (o plano da disciplina, um ADR),
  o ponteiro entra junto, nesse commit, sem um `chore: bump` separado.
- **Bump sozinho, com resumo:** quando só o ponteiro muda, o corpo do commit lista os commits que ele
  traz.

```bash
cd ..                                     # raiz do guarda-chuva
git add permission_saas_api
git commit -m "chore: bump permission_saas_api" -m "$(git submodule summary --cached)"
git push
```

O `push.recurseSubmodules=check` recusa o push do guarda-chuva se o commit do submódulo ainda não
foi enviado: faça o push no submódulo antes. Uma tag no guarda-chuva fixa o commit de cada
submódulo: é a fotografia do sistema inteiro.

**Trazer o `main` mais recente de todos:** `git submodule update --remote --merge`.

**Acrescentar um repositório novo** à organização (ele precisa ter ao menos um commit):

```bash
git submodule add -b main https://github.com/Permission-SaaS/<repo>.git <repo>
git -C <repo> remote set-url --push origin git@github.com:Permission-SaaS/<repo>.git
```

Depois, registre o repositório no `docs/ARCHITECTURE.md` e, se ele tiver um container, no
`docker-compose.yml`.
