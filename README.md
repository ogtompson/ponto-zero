<p align="center">
  <img src="web/public/marca/pontozero.png" alt="PontoZero" width="220" />
</p>

<p align="center">
  Compare bairros do Recife e investigue como a oferta formal do seu segmento se relaciona com a referência municipal.
</p>

![Ensaio de comparação territorial](docs/evidencias/ensaio-farmacia-agua-fria-boa-viagem.png)

## Rodar localmente em um comando

Com o Docker Desktop aberto, na pasta do projeto:

```bash
docker compose up -d --build
```

Abra **http://localhost:8080**. O override local é carregado automaticamente e constrói as imagens usando o código deste repositório. Depois de alterar o código, execute o mesmo comando novamente.

| Para | Comando |
|---|---|
| Ver se está tudo saudável | `docker compose ps` |
| Ver os logs | `docker compose logs -f` |
| Desligar (os dados ficam) | `docker compose down` |
| Desligar e apagar os dados | `docker compose down -v` |
| Atualizar com o código local | `docker compose up -d --build` |
| Usar somente imagens publicadas | `docker compose -f docker-compose.yml up -d` |

Conta de demonstração: `demo@pontozero.app`, senha `pontozero2026`. Explorar o mapa não exige conta. Outras contas de exemplo, com a mesma senha: `analista@pontozero.app` (mesma empresa, perfil analista), `padaria@pontozero.app` e `academia@pontozero.app`.

Para apresentar o ciclo completo sem improviso, siga o [roteiro de demonstração](docs/ROTEIRO_DEMONSTRACAO.md).

O banco também fica acessível no pgAdmin/DBeaver em `localhost:55432` (banco `pontozero`, usuário `pontozero`, senha `pontozero_admin`).

## O que o professor avalia, e onde está

| Requisito | Como está atendido |
|---|---|
| No mínimo 2 imagens: banco e aplicação | 3 imagens: [`db`](db/Dockerfile), [`api`](api/Dockerfile) e [`web`](web/Dockerfile) |
| Imagens no Docker Hub | `ogabrieltenorio/pontozero-db`, `-api` e `-web`, publicadas por [`scripts/publicar.ps1`](scripts/publicar.ps1) |
| Compose que sobe aplicação + banco | [`docker-compose.yml`](docker-compose.yml): sobe só com as imagens, sem precisar do código |
| Subir sem problemas e rodar | `healthcheck` nos serviços persistentes e migração idempotente: a API espera banco e schema, o site espera a API |
| Desligar e religar mantendo os dados | volume nomeado `pgdata`; testado por [`scripts/testar-persistencia.ps1`](scripts/testar-persistencia.ps1) |
| Funcionalidades de Banco de Dados | modelo da equipe com as 9 tabelas, restrições, índices, triggers, views e função de análise: veja [docs/BANCO.md](docs/BANCO.md) |
| Script `ddl.sql` (tabelas, tipos, PK, FK, UNIQUE, NOT NULL, CHECK) | [`db/ddl.sql`](db/ddl.sql) |
| Script `seed_dml.sql` (INSERTs, no mínimo 3 registros por tabela) | [`db/seed_dml.sql`](db/seed_dml.sql): todas as 9 tabelas, de 3 a 7.581 linhas cada |

A matriz completa, com as 10 histórias de usuário do Trello, está em [docs/REQUISITOS.md](docs/REQUISITOS.md). O guia de Docker para a equipe estudar está em [docs/DOCKER.md](docs/DOCKER.md).

## Arquitetura do projeto

```mermaid
flowchart LR
    nav([Navegador]) -->|porta 8080| web["web<br/>Nginx + React"]
    web -->|"/api para api:8000<br/>(rede-app)"| api["api<br/>Python + FastAPI"]
    api -->|"db:5432<br/>(rede-dados)"| db[("db<br/>PostgreSQL 16")]
    db --- vol[("volume pgdata")]
```

- **web** entrega as telas e repassa `/api` para a API. Não enxerga o banco.
- **api** é a única que fala com o banco, com um usuário de permissões mínimas (`pontozero_app`).
- **db** cria tudo sozinho na primeira vez ([`db/ddl.sql`](db/ddl.sql), os scripts de [`db/init`](db/init) e [`db/seed_dml.sql`](db/seed_dml.sql)) e grava no volume `pgdata`.

Pastas:

```
db/        imagem do PostgreSQL: ddl.sql (tabelas e restrições), seed_dml.sql (povoamento),
           init/ (índices, triggers, views, função, usuário da API) e testes_integridade.sql
api/       imagem da API (FastAPI): rotas, regras das histórias e testes
web/       imagem do front (React + Vite + Tailwind) servida pelo Nginx
scripts/   publicar no Docker Hub e testar a persistência (Windows e Linux/Mac)
tools/     script que gera a carga de dados a partir das fontes abertas
docs/      documentação do banco, do Docker e da matriz de requisitos
```

## Modelagem do banco

As 9 tabelas seguem o DER da equipe sem mudança de nomes. Detalhes, dicionário de dados e consultas de exemplo em [docs/BANCO.md](docs/BANCO.md).

```mermaid
erDiagram
    EMPRESA ||--o{ USUARIO : possui
    EMPRESA ||--o{ ANALISE : realiza
    CATEGORIA ||--o{ ANALISE : contextualiza
    ANALISE ||--|{ REGIAO_ANALISE : inclui
    REGIAO ||--o{ REGIAO_ANALISE : "aparece em"
    ANALISE ||--o{ RELATORIO : gera
    REGIAO ||--o{ INDICADOR : possui
    REGIAO ||--o{ ESTABELECIMENTO : possui
    CATEGORIA ||--o{ ESTABELECIMENTO : classifica
```

## Dados reais

| O quê | Fonte | Referência |
|---|---|---|
| Limites e área dos 94 bairros | Prefeitura do Recife, Portal de Dados Abertos | não informada pela fonte |
| População e domicílios por bairro | IBGE, Censo Demográfico 2022 (SIDRA 9923 e 9922) | 31/07/2022 |
| Renda média domiciliar por bairro | IBGE, Censo Demográfico 2010 (SIDRA 3345) | 31/07/2010 |
| 7.581 empresas formais ativas de 6 segmentos | Prefeitura do Recife, Empresas Ativas do Recife, licença ODbL | atualização de 03/11/2026 |

A oferta é filtrada por CNAE e deduplicada por CNPJ e categoria. A edição atual da fonte municipal não possui coordenadas com precisão suficiente; por isso o mapa agrega empresas por bairro cadastral e não inventa marcadores. Para atualizar a base, instale [`tools/requirements.txt`](tools/requirements.txt), rode [`python tools/coletar_empresas_recife.py`](tools/coletar_empresas_recife.py) e depois [`python tools/gerar_carga.py`](tools/gerar_carga.py).

## Desenvolvimento sem Docker

```bash
# banco: qualquer Postgres 16, rodando nesta ordem:
#   db/ddl.sql, db/init/02_*.sql, db/init/03_*.sql, db/seed_dml.sql, db/init/05_*.sh
cd api && pip install -r requirements-dev.txt
DATABASE_URL=postgresql://pontozero_app:pontozero_app@localhost:55432/pontozero uvicorn app.main:app --reload
python -m pytest -q tests

cd web && npm install && npm run dev   # http://localhost:5173 (repassa /api para :8000)
```

Documentação interativa da API: http://localhost:8080/api/docs

## Interface

Componentes do registro **[21st.dev](https://21st.dev)**: `shadcn/button`, `dialog`, `tabs`, `tooltip`, `popover`, `command`, `dropdown-menu`, `toggle-group`, `scroll-area`, `sonner` e outros, mais `number-ticker` e `animated-beam` da Magic UI. Cada arquivo em [`web/src/components/ui`](web/src/components/ui) cita a origem. Para trazer outro:

```bash
cd web
npx shadcn@latest add "https://21st.dev/r/dillionverma/number-ticker"
```

Tipografia: Archivo (variável, com eixo de largura). Cores da marca: marinho `#19214A` e ouro `#DDBA43`.

## Equipe 2

| Pessoa | Papel |
|---|---|
| Davi de Oliveira Nogueira | Product Owner |
| Guilherme Freires de Alencar Agra | Scrum Master |
| Renato Lopes Fernandes Pinto Filho | Banco de dados, dados e full stack |
| Vinícius Cardoso Arimatéia | Back-end |
| Leandro Cisneiros Mello Langlois | Back-end |
| Gabriel Tenório de Lima Teixeira | Docker e back-end |
| Paulo Henrique Tompson | Back-end |
