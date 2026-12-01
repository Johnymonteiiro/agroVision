<p align="center">
  <img src="assets/logo.png" alt="AgroVision" width="120" />
</p>

<h1 align="center">AgroVision</h1>

<p align="center">
  PWA mobile-first para cadastrar bovinos, fotografá-los com câmera guiada e avaliar, por imagem,
  se o animal está pronto para abate, com IA rodando no próprio celular.
</p>

<p align="center">
  <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs" />
  <img alt="React 19" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" />
  <img alt="PostgreSQL 17" src="https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white" />
  <img alt="MinIO" src="https://img.shields.io/badge/MinIO-S3-C72E49?logo=minio&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white" />
</p>

---

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Stack](#stack)
- [Arquitetura](#arquitetura)
- [Começando](#começando)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Scripts](#scripts)
- [Banco de dados e migrações](#banco-de-dados-e-migrações)
- [Testes](#testes)
- [Deploy](#deploy)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Fluxo de trabalho](#fluxo-de-trabalho)

## Sobre o projeto

Em propriedades rurais a internet costuma ser limitada ou inexistente, e produtores e técnicos
precisam avaliar os animais no campo, um a um. O AgroVision leva essa avaliação para o celular:
o usuário fotografa o bovino e recebe **Pronto**, **Não pronto** ou **Inconclusivo**, com a
inferência rodando no aparelho, também sem rede.

O projeto segue uma decisão de ordem: **o dataset vem antes do classificador**. A fase atual
coleta fotos rotuladas e padronizadas dos animais. O modelo será treinado com elas e só então a
avaliação real entra no app. Até lá, o fluxo de avaliação já existe e mostra "Modelo de IA ainda
não disponível".

## Funcionalidades

**Entregue**

- **Cadastro de animais**: categoria, identificação, data de nascimento estimada (a idade avança
  sozinha), peso e sexo.
- **Câmera guiada por posição** (lateral, de trás, de cima), com retângulo-guia, distância mínima
  e detecção do bovino em tempo real com MediaPipe.
- **Checagem de qualidade da foto**: avisa quando a foto está desfocada, escura ou clara demais,
  quando não há bovino ou quando há mais de um animal. As métricas ficam gravadas por foto.
- **Dataset rotulado**: cada animal tem categoria e rótulo Pronto / Não pronto, e cada foto guarda
  o rótulo do momento da captura. A aba Dataset mostra o resumo por rótulo × categoria e uma lista
  com filtros. As fotos podem ser revisadas na captura e excluídas pelo perfil do animal.
- **Categorias cadastráveis** (Taurino e Zebu de início), com imagem opcional.
- **Fluxo de avaliação**: captura, revisão e telas de resultado, com o classificador atrás de uma
  interface própria, pronto para receber o modelo.
- **PWA instalável**, com fotos comprimidas no servidor (JPEG de até 2048 px e miniatura WebP).

**Próximos passos** (detalhes em [`.specs/ROADMAP.md`](.specs/ROADMAP.md))

- Edição e exclusão de animais, com histórico de peso.
- Exportação do dataset em `<rótulo>/<categoria>/<posição>`, com manifesto e separação treino/teste.
- Cadastro e captura offline, com envio automático quando a rede voltar.
- Classificador embarcado (Edge Impulse + WebAssembly) e registro das avaliações.

## Stack

| Camada | Tecnologia |
| --- | --- |
| Framework | [Next.js 16](https://nextjs.org) (App Router, saída `standalone`) e React 19 |
| Linguagem | TypeScript 5 |
| Estilo | Tailwind CSS 4 e Material Symbols |
| Banco de dados | PostgreSQL 17 com [Drizzle ORM](https://orm.drizzle.team) |
| Armazenamento de fotos | MinIO (compatível com S3) |
| Processamento de imagem | [sharp](https://sharp.pixelplumbing.com) no servidor |
| Visão computacional | [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe) (EfficientDet Lite0) no navegador |
| Validação | Zod 4 |
| Testes | Vitest (unidade e integração) e Playwright (E2E) |
| Infraestrutura | Docker e Docker Compose |

## Arquitetura

```mermaid
flowchart LR
  subgraph Celular["Celular (PWA)"]
    UI["Next.js / React"]
    MP["MediaPipe<br/>detecção e qualidade"]
  end
  subgraph Servidor
    API["Route handlers<br/>(app/api)"]
    PG[("PostgreSQL")]
    S3[("MinIO<br/>animal-images")]
  end
  UI --> MP
  UI -- "HTTPS" --> API
  API --> PG
  API -- "sharp: JPEG + miniatura" --> S3
```

- **A visão computacional roda no navegador.** O MediaPipe detecta o bovino em tempo real e mede a
  qualidade da foto antes do envio. O runtime WASM é servido pelo próprio app.
- **O servidor só trata dados.** Os route handlers em `app/api` validam com Zod, gravam no
  PostgreSQL e enviam as fotos ao MinIO depois de comprimidas com sharp.
- **O bucket é privado.** As fotos chegam ao navegador pela rota `/api/images/[id]`, então o MinIO
  nunca fica exposto.
- **As migrações rodam na subida do app**, em `instrumentation.ts`, antes do primeiro request.

O código é organizado por domínio em `modules/` (`core`, `vision`, `model`, `animals`,
`categories`, `photos`, `evaluation`, `dataset`), e `app/` só contém as rotas. As dependências
permitidas entre módulos são fiscalizadas pelo ESLint. Convenções e tabela de dependências em
[`modules/README.md`](modules/README.md).

## Começando

### Pré-requisitos

- [Node.js](https://nodejs.org) 24
- [pnpm](https://pnpm.io) 11.20.0 (`corepack enable` usa a versão do `package.json`)
- [Docker](https://www.docker.com) com Docker Compose

> [!IMPORTANT]
> A imagem comunitária `minio/minio` não é mais distribuída pelo Docker Hub. O Compose usa a
> imagem em cache na máquina (`pull_policy: missing`). Se ela não existir, carregue-a com
> `docker load` a partir de um arquivo gerado com `docker save` em outra máquina.

### Instalação

```bash
git clone https://github.com/Johnymonteiiro/agroVision.git
cd agroVision
pnpm install
cp .env.example .env
```

### Executando em desenvolvimento

```bash
# PostgreSQL, MinIO e a criação do bucket
docker compose up -d db minio minio-init

# App em http://localhost:3000 (as migrações rodam na subida)
pnpm dev
```

O console do MinIO fica em http://localhost:9001 (usuário `gado`, senha `gado-minio-secret`).

### Testando no celular

O navegador só libera a câmera em HTTPS. Para testar no aparelho, exponha o servidor de
desenvolvimento com um túnel do [ngrok](https://ngrok.com). Os domínios `*.ngrok-free.app` e
`*.ngrok-free.dev` já estão liberados em `next.config.ts`.

```bash
ngrok http 3000
```

## Variáveis de ambiente

Todas são lidas em tempo de execução. Os valores de desenvolvimento estão em
[`.env.example`](.env.example).

| Variável | Descrição | Desenvolvimento |
| --- | --- | --- |
| `DATABASE_URL` | Conexão com o PostgreSQL | `postgres://gado:gado@localhost:5432/gado_certo` |
| `S3_ENDPOINT` | Host do MinIO | `localhost` |
| `S3_PORT` | Porta da API do MinIO | `9000` |
| `S3_USE_SSL` | Usar HTTPS para falar com o MinIO | `false` |
| `S3_ACCESS_KEY` | Usuário do MinIO | `gado` |
| `S3_SECRET_KEY` | Senha do MinIO | `gado-minio-secret` |
| `S3_BUCKET` | Bucket das fotos | `animal-images` |

## Scripts

| Comando | O que faz |
| --- | --- |
| `pnpm dev` | Servidor de desenvolvimento (copia antes o runtime WASM do MediaPipe para `public/`) |
| `pnpm build` | Build de produção (`standalone`) |
| `pnpm start` | Sobe o build de produção |
| `pnpm lint` | ESLint, incluindo as fronteiras entre módulos |
| `pnpm typecheck` | Gera os tipos de rota do Next e roda o `tsc` |
| `pnpm db:generate` | Gera uma nova migração a partir de `modules/core/db/schema.ts` |
| `pnpm test` | Testes de unidade e integração (Vitest) |
| `pnpm test:e2e` | Testes ponta a ponta (Playwright) |

## Banco de dados e migrações

O schema fica em [`modules/core/db/schema.ts`](modules/core/db/schema.ts) e as migrações em
[`drizzle/`](drizzle). Para alterar o banco:

1. Edite o schema.
2. Rode `pnpm db:generate` e revise o SQL gerado em `drizzle/`.
3. Suba o app. A migração é aplicada automaticamente na inicialização.

## Testes

Os testes ficam em [`tests/`](tests):

| Suíte | Pasta | Requer |
| --- | --- | --- |
| Unidade | `tests/unit` | nada |
| Integração | `tests/integration`, `tests/infra` | PostgreSQL e MinIO do Compose |
| E2E | `tests/e2e` | PostgreSQL e MinIO do Compose |

```bash
pnpm test --project unit          # só unidade
pnpm test                         # unidade + integração
pnpm test:e2e                     # E2E
```

- A integração e o E2E usam o banco `gado_certo_test`, criado pelo
  [`docker/postgres/init.sql`](docker/postgres/init.sql) na primeira subida do Postgres. Os dados
  de desenvolvimento não são tocados.
- O Playwright faz o build, sobe o app na porta `3100` e simula a câmera com uma foto real de
  bovino, num viewport de celular (390 × 844).
- O teste de `tests/infra` sobe o Compose inteiro num projeto separado e verifica bucket privado,
  migrações e app respondendo.

## Deploy

A produção usa [`docker-compose.prod.yml`](docker-compose.prod.yml), pensado para um servidor
compartilhado atrás de um proxy reverso (Nginx Proxy Manager):

- Só o app publica porta no host: `APP_PORT`, padrão `3010`.
- PostgreSQL e MinIO ficam apenas na rede interna do Compose.
- As senhas vêm de um `.env` no servidor, e o Compose não sobe sem elas.
- Todos os serviços reiniciam sozinhos (`restart: unless-stopped`).

**1. Configure o `.env`** ao lado do `docker-compose.prod.yml`. Use só letras e números nas
senhas, porque a do Postgres entra na `DATABASE_URL`:

```bash
POSTGRES_PASSWORD=$(openssl rand -hex 24)
MINIO_ROOT_PASSWORD=$(openssl rand -hex 24)
APP_PORT=3010
```

**2. Carregue a imagem do MinIO** no servidor (veja o aviso em [Pré-requisitos](#pré-requisitos)):

```bash
docker save minio/minio:latest -o minio.tar          # na máquina que tem a imagem
scp minio.tar usuario@servidor:~
ssh usuario@servidor docker load -i minio.tar
```

**3. Suba a stack:**

```bash
docker compose -f docker-compose.prod.yml up -d --build
```

**4. Configure o proxy reverso**: aponte o domínio para `IP-do-servidor:3010` e ative SSL. O HTTPS
é obrigatório, porque sem ele o navegador bloqueia a câmera.

> [!WARNING]
> O app ainda não tem autenticação. Proteja o domínio no proxy (por exemplo, com uma Access List
> do Nginx Proxy Manager) antes de divulgar a URL.

## Estrutura de pastas

```text
.
├── app/                  # Rotas do Next.js: páginas, layouts e route handlers (app/api)
├── modules/              # Código por domínio (veja modules/README.md)
│   ├── core/             # Banco, MinIO, UI base, hooks, formatação e validação
│   ├── vision/           # Câmera guiada, detecção MediaPipe, geometria e qualidade da foto
│   ├── model/            # Interface do classificador e política de decisão
│   ├── animals/          # Cadastro, rótulo e listagem de animais
│   ├── categories/       # Categorias cadastráveis
│   ├── photos/           # Captura por posição, processamento com sharp e upload
│   ├── evaluation/       # Fluxo e telas de avaliação
│   └── dataset/          # Coleta e resumo do dataset
├── drizzle/              # Migrações SQL
├── public/               # Ícones do PWA e modelo do MediaPipe
├── scripts/              # Scripts de build (cópia do runtime WASM do MediaPipe)
├── tests/                # Unidade, integração, infraestrutura e E2E
├── docker/               # Inicialização do Postgres
├── .specs/               # Roadmap, decisões e planos de cada feature
├── Dockerfile            # Imagem de produção (multi-stage, usuário sem root)
├── docker-compose.yml    # Ambiente de desenvolvimento
└── docker-compose.prod.yml
```

## Fluxo de trabalho

- **Especificação antes do código**: cada feature tem plano e checagens em
  `.specs/features/<feature>/`. As decisões de arquitetura ficam em
  [`.specs/STATE.md`](.specs/STATE.md) e a ordem das entregas em
  [`.specs/ROADMAP.md`](.specs/ROADMAP.md).
- **Branches e pull requests**: o trabalho acontece em branches (`feat/…`, `refactor/…`,
  `chore/…`, `docs/…`) e entra no `main` por pull request.
- **Commits** no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/), com
  escopo (`feat(dataset): …`, `fix(evaluation): …`, `docs(specs): …`).
