# Banco de dados do PontoZero

PostgreSQL 16. O container executa os scripts abaixo, em ordem, na primeira vez que sobe com o volume vazio.

| Ordem | Script | O que faz |
|---|---|---|
| 1 | [`db/ddl.sql`](../db/ddl.sql) | **Entrega:** as 9 tabelas do DER, tipos de dados e restrições (PK, FK, UNIQUE, NOT NULL, CHECK) |
| 2 | [`db/init/02_indices_e_regras.sql`](../db/init/02_indices_e_regras.sql) | Índices de desempenho e triggers |
| 3 | [`db/init/03_views_e_funcoes.sql`](../db/init/03_views_e_funcoes.sql) | Views e a função da análise de demanda x oferta |
| 4 | [`db/seed_dml.sql`](../db/seed_dml.sql) | **Entrega:** INSERTs de povoamento inicial, no mínimo 3 registros em cada tabela |
| 5 | [`db/init/05_usuario_da_aplicacao.sh`](../db/init/05_usuario_da_aplicacao.sh) | Usuário `pontozero_app` com permissões mínimas, usado pela API |

`ddl.sql` e `seed_dml.sql` também rodam sozinhos, num banco vazio qualquer:

```bash
psql -U pontozero -d pontozero -v ON_ERROR_STOP=1 -f db/ddl.sql
psql -U pontozero -d pontozero -v ON_ERROR_STOP=1 -f db/seed_dml.sql
```

Os dois rodam numa transação: se algo falhar, nada fica pela metade. No fim do `seed_dml.sql`, um bloco confere quantas linhas cada tabela recebeu, se toda análise tem ao menos uma região e se nenhum relatório é anterior à sua análise; se algo não bater, a carga inteira é desfeita.

### Testar as restrições

[`db/testes_integridade.sql`](../db/testes_integridade.sql) tenta gravar dados inválidos e confere se o banco recusa cada um **pela restrição certa** (pelo nome). São cerca de 75 verificações: PK, FK (inclusive `RESTRICT` e `CASCADE`), UNIQUE, NOT NULL, CHECK, triggers e dados válidos de borda que precisam continuar aceitos. Termina em `ROLLBACK`, então o banco não muda.

```bash
docker compose exec -T db psql -U pontozero -d pontozero -v ON_ERROR_STOP=1 < db/testes_integridade.sql
```

Cada linha sai como `ok  recusa  CNPJ repetido  [uq_empresa_cnpj]`. Se algo falhar, o script para com `FALHOU`.

## Modelo

As tabelas e colunas são as do DER da equipe. O que foi acrescentado são regras de integridade, sem mudar o modelo.

```mermaid
erDiagram
    EMPRESA {
        int id_empresa PK
        varchar nome
        varchar cnpj "UNIQUE, 14 dígitos"
        varchar segmento
    }
    USUARIO {
        int id_usuario PK
        varchar nome
        varchar email "único, sem diferenciar maiúsculas"
        varchar senha "hash bcrypt"
        varchar perfil "admin | analista"
        int id_empresa FK
    }
    ANALISE {
        int id_analise PK
        varchar nome
        date data_criacao
        text objetivo
        int id_categoria FK
        varchar versao_metodologia
        timestamptz capturado_em
        jsonb snapshot
        int id_empresa FK
    }
    REGIAO_ANALISE {
        int id_analise PK, FK
        int id_regiao PK, FK
    }
    REGIAO {
        int id_regiao PK
        varchar nome
        varchar tipo
        varchar cidade
        varchar estado "2 letras"
    }
    INDICADOR {
        int id_indicador PK
        varchar tipo
        decimal valor
        date data_referencia "pode ser nula"
        varchar fonte "obrigatória"
        int id_regiao FK
    }
    ESTABELECIMENTO {
        int id_estabelecimento PK
        varchar nome
        decimal latitude
        decimal longitude
        varchar endereco
        int id_regiao FK
        int id_categoria FK
    }
    CATEGORIA {
        int id_categoria PK
        varchar nome "UNIQUE"
        text descricao
    }
    RELATORIO {
        int id_relatorio PK
        date data_geracao
        varchar formato "PDF | CSV"
        int id_analise FK
    }
    EMPRESA ||--o{ USUARIO : possui
    EMPRESA ||--o{ ANALISE : realiza
    CATEGORIA ||--o{ ANALISE : contextualiza
    ANALISE ||--|{ REGIAO_ANALISE : inclui
    REGIAO ||--o{ REGIAO_ANALISE : ""
    ANALISE ||--o{ RELATORIO : gera
    REGIAO ||--o{ INDICADOR : possui
    REGIAO ||--o{ ESTABELECIMENTO : possui
    CATEGORIA ||--o{ ESTABELECIMENTO : pertence
```

### Cardinalidades e o que cada uma vira no SQL

| Relacionamento | DER | No banco |
|---|---|---|
| EMPRESA possui USUARIO | (0,n) : (1,1) | `usuario.id_empresa NOT NULL`, `ON DELETE RESTRICT` |
| EMPRESA realiza ANALISE | (0,n) : (1,1) | `analise.id_empresa NOT NULL`, `ON DELETE RESTRICT` |
| CATEGORIA identifica o segmento da ANALISE | (0,n) : (0,1) | novas análises gravam `id_categoria`; `NULL` identifica registros legados |
| ANALISE inclui REGIAO | (1,n) : (0,n) | tabela associativa `regiao_analise` com chave primária composta; a API exige ao menos duas regiões ao salvar |
| ANALISE gera RELATORIO | (0,n) : (1,1) | `relatorio.id_analise NOT NULL`, `ON DELETE CASCADE` |
| REGIAO possui INDICADOR | (0,n) : (1,1) | `indicador.id_regiao NOT NULL`, `ON DELETE CASCADE` |
| REGIAO possui ESTABELECIMENTO | (0,n) : (1,1) | `estabelecimento.id_regiao NOT NULL` |
| ESTABELECIMENTO pertence a CATEGORIA | (1,1) : (0,n) | `estabelecimento.id_categoria NOT NULL`, `ON DELETE RESTRICT` |

### Regras de integridade

Toda restrição tem nome (`pk_`, `fk_`, `uq_`, `ck_`), então a mensagem de erro já diz qual regra foi quebrada.

| Regra | Restrição |
|---|---|
| Chaves primárias com `INT GENERATED BY DEFAULT AS IDENTITY` (forma moderna do SERIAL) | `pk_<tabela>` em todas as 9 tabelas; `regiao_analise` tem chave composta |
| Toda chave estrangeira aponta para uma linha que existe | `fk_usuario_empresa`, `fk_analise_empresa`, `fk_indicador_regiao`, `fk_estabelecimento_regiao`, `fk_estabelecimento_categoria`, `fk_regiao_analise_analise`, `fk_regiao_analise_regiao`, `fk_relatorio_analise` |
| Campos obrigatórios | `NOT NULL` em nomes, e-mail, senha, perfil, valores, fonte, coordenadas, datas, formato e em todas as chaves estrangeiras |
| Textos obrigatórios não podem ser só espaços | `ck_empresa_nome`, `ck_usuario_nome`, `ck_categoria_nome`, `ck_regiao_nome`/`tipo`/`cidade`, `ck_estabelecimento_nome`, `ck_analise_nome`, `ck_indicador_fonte` |
| E-mail único sem diferenciar maiúsculas | `uq_usuario_email`, índice único em `lower(email)` |
| E-mail com formato válido | `ck_usuario_email` |
| E-mail sempre gravado em minúsculas | trigger `trg_usuario_email` |
| Senha nunca em texto puro: só aceita hash bcrypt | `ck_usuario_senha`: `senha ~ '^\$2[aby]?\$[0-9]{2}\$'` e 59+ caracteres |
| Perfil só `admin` ou `analista` | `ck_usuario_perfil` |
| CNPJ opcional, mas com exatamente 14 dígitos e único | `ck_empresa_cnpj` + `uq_empresa_cnpj` |
| Segmento da empresa, se informado, não vazio | `ck_empresa_segmento` |
| Segmento com nome único | `uq_categoria_nome` |
| Mesmo bairro não se repete na mesma cidade | `uq_regiao_local (nome, cidade, estado)` |
| Estado com 2 letras maiúsculas | `ck_regiao_estado` |
| Tipo de indicador só os 5 guardados (a densidade é calculada) | `ck_indicador_tipo` |
| Indicador não negativo e com data plausível | `ck_indicador_valor`, `ck_indicador_data` |
| Indicador sempre com fonte (HU-007) | `fonte NOT NULL` + `ck_indicador_fonte` |
| Um valor por região, tipo e data | `uq_indicador_regiao_tipo_data`: `UNIQUE NULLS NOT DISTINCT` |
| Latitude e longitude, quando disponíveis, dentro dos limites | `ck_estabelecimento_latitude`, `ck_estabelecimento_longitude`; coordenadas nulas representam cobertura apenas cadastral |
| Análise e relatório com data plausível | `ck_analise_data`, `ck_relatorio_data` (a partir de 2020) |
| Análise não pode ter data no futuro | trigger `trg_analise_data` (depende do dia de hoje, por isso não é CHECK) |
| Snapshot publicado não pode ser reescrito | trigger `trg_analise_snapshot_imutavel` protege dados, segmento, captura e versão |
| Formato do relatório só PDF ou CSV | `ck_relatorio_formato` |
| Não apagar o que ainda é usado | `ON DELETE RESTRICT` em empresa, categoria e região usada em análise |
| Apagar uma análise leva junto suas regiões e relatórios | `ON DELETE CASCADE` |

## Views

| View | Para que serve |
|---|---|
| `vw_catalogo_indicador` | Rótulo, unidade e ordem de cada tipo de indicador |
| `vw_indicador_atual` | Valor mais recente de cada indicador por região (`DISTINCT ON`) |
| `vw_indicador_completo` | Indicadores guardados + densidade calculada (população ÷ área), sem armazenar dado derivado |
| `vw_oferta_regiao` | Registros observados por região e segmento; zero técnico não comprova ausência de estabelecimentos |
| `vw_referencia_categoria` | Média do Recife: estabelecimentos por 10 mil habitantes em cada segmento |
| `vw_resumo_analise` | Análises com quantidade de regiões e de relatórios |

## Função da análise (HU-009)

`fn_analise_demanda_oferta(id_categoria, regioes[], min_esperado = 2, cobertura_max = 0.5)`

```
referência proporcional = registros do segmento por 10 mil habitantes no Recife × população da região ÷ 10 mil
relação                 = registros observados ÷ referência proporcional
oferta formal baixa quando a referência proporcional ≥ 2 e a relação ≤ 50%
não classificada quando falta população ou o segmento não tem base
```

A função compara as empresas formais ativas do recorte CNAE com a referência municipal. Ela não mede demanda, porte ou capacidade, e um resultado zero não comprova ausência de negócios informais.

```sql
SELECT regiao, populacao, encontrados, esperado, classificacao, motivo
FROM fn_analise_demanda_oferta(
    (SELECT id_categoria FROM categoria WHERE nome = 'Farmácia'),
    ARRAY(SELECT id_regiao FROM regiao WHERE nome IN ('Casa Amarela', 'Água Fria', 'Boa Viagem'))
);
```

## Segurança

A API conecta como `pontozero_app`, que só lê as tabelas de referência e só escreve em `empresa`, `usuario`, `analise`, `regiao_analise` e `relatorio`. Se alguém tentar `INSERT INTO regiao` com esse usuário, o banco responde `permission denied`.

## Consultas para treinar

Abra o banco no pgAdmin ou DBeaver (`localhost:55432`, banco `pontozero`, usuário `pontozero`, senha `pontozero_admin`) ou rode `docker compose exec db psql -U pontozero -d pontozero`.

```sql
-- 1. Os 5 bairros mais populosos
SELECT r.nome, i.valor AS populacao
FROM regiao r JOIN indicador i ON i.id_regiao = r.id_regiao AND i.tipo = 'populacao'
ORDER BY i.valor DESC LIMIT 5;

-- 2. Quantas empresas formais de cada segmento estão associadas aos bairros
SELECT c.nome, count(e.id_estabelecimento) AS total
FROM categoria c LEFT JOIN estabelecimento e ON e.id_categoria = c.id_categoria
GROUP BY c.nome ORDER BY total DESC;

-- 3. Bairros sem nenhuma farmácia na base (LEFT JOIN + IS NULL)
SELECT r.nome
FROM regiao r
LEFT JOIN estabelecimento e
       ON e.id_regiao = r.id_regiao
      AND e.id_categoria = (SELECT id_categoria FROM categoria WHERE nome = 'Farmácia')
WHERE e.id_estabelecimento IS NULL
ORDER BY r.nome;

-- 4. Renda média de 2010 e população de 2022 lado a lado (duas fontes, duas datas)
SELECT r.nome,
       max(i.valor) FILTER (WHERE i.tipo = 'populacao')              AS populacao_2022,
       max(i.valor) FILTER (WHERE i.tipo = 'renda_media_domiciliar') AS renda_2010
FROM regiao r JOIN indicador i ON i.id_regiao = r.id_regiao
GROUP BY r.nome ORDER BY renda_2010 DESC LIMIT 10;

-- 5. Análises de cada empresa com as regiões incluídas (N:N)
SELECT e.nome AS empresa, a.nome AS analise, string_agg(r.nome, ', ' ORDER BY r.nome) AS regioes
FROM analise a
JOIN empresa e         ON e.id_empresa = a.id_empresa
JOIN regiao_analise ra ON ra.id_analise = a.id_analise
JOIN regiao r          ON r.id_regiao = ra.id_regiao
GROUP BY e.nome, a.nome;

-- 6. Testar as regras: as duas linhas abaixo devem falhar
INSERT INTO usuario (nome, email, senha, id_empresa) VALUES ('X', 'x@x.com', '12345678', 1);  -- ck_usuario_senha
INSERT INTO regiao (nome, tipo, cidade, estado) VALUES ('X', 'Bairro', 'Recife', 'pe');     -- ck_regiao_estado
-- (todas as regras de uma vez: db/testes_integridade.sql)
```

## Dados

| Tabela | Linhas | Origem |
|---|---|---|
| `regiao` | 94 | bairros oficiais da Prefeitura do Recife |
| `indicador` | 470 | IBGE (Censo 2022 e 2010) e área da Prefeitura |
| `categoria` | 6 | segmentos do piloto |
| `estabelecimento` | 7.581 | Prefeitura do Recife, Empresas Ativas do Recife; CNPJ deduplicado por categoria |
| `empresa` | 3 | demonstração: farmácia, padaria e academia (fictícias) |
| `usuario` | 4 | demonstração, senha `pontozero2026` (3 admin; o analista é da mesma empresa do demo) |
| `analise` | 4 | demonstração, uma ou mais por empresa |
| `regiao_analise` | 15 | de 3 a 5 bairros por análise |
| `relatorio` | 4 | PDF e CSV; uma análise fica sem relatório, de propósito (0,n) |

A fonte e a data da camada de oferta ficam registradas no próprio banco, no comentário da tabela: `SELECT obj_description('estabelecimento'::regclass);`
