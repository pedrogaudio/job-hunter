# Himalayas

A página do site bloqueia acesso automático (verificação anti-robô), mas a API pública oficial não. Use só a API, por requisição direta (fetch/curl), nunca pelo navegador. Status: **ainda não testada na prática**.

## API

- Busca: `GET https://himalayas.app/jobs/api/search`
  - `q`: palavra-chave
  - `country`: país de quem se candidata (ISO alfa-2, ex.: `BR`)
  - `worldwide=true` ou `exclude_worldwide=true`
  - `seniority`: `Entry-level`, `Mid-level`, `Senior`, `Manager`, `Director`, `Executive` (separados por vírgula)
  - `employment_type`: `Full Time`, `Part Time`, `Contractor`, `Temporary`, `Intern`, ...
  - `timezone`, `company`, `sort` (`recent`, `salaryDesc`, ...), `page`
- Lista geral: `GET https://himalayas.app/jobs/api?limit=20&cursor=<nextCursor>`
- Documentação: https://himalayas.app/docs/remote-jobs-api e OpenAPI em https://himalayas.app/docs/openapi.json

Sem autenticação obrigatória. Chave gratuita opcional dá limites maiores (60/min). Os dados atualizam uma vez por dia.

Campos úteis: `title`, `companyName`, `minSalary`, `maxSalary`, `salaryPeriod`, `currency`, `seniority`, `locationRestrictions`, `timezoneRestrictions`, `pubDate`, `applicationLink`. O formato de `locationRestrictions` difere entre o README e a documentação: confira na resposta real.

## Termos

- Mostrar crédito visível ao Himalayas com link para himalayas.app.
- O botão de candidatura deve usar o `applicationLink` da API.
- Não repassar as vagas para outros agregadores ou job boards.
- Chamar a API por requisição direta (fetch, curl ou o futuro MCP), não pelo navegador.
- Termos completos: https://himalayas.app/terms#api (ler antes de publicar).
