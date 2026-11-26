# Ficha de uma fonte

Cada fonte do `catalogo.yaml` tem os campos abaixo. A skill de busca cruza essas fichas com o `perfil.yaml` da pessoa para decidir onde procurar. Nenhuma fonte é descartada do catálogo por não servir para um perfil: ela só não é usada para aquele perfil.

| Campo | Tipo | O que significa |
| --- | --- | --- |
| `id` | texto | Identificador curto, sem espaços. É o nome do arquivo da receita. |
| `nome` | texto | Nome do site como as pessoas conhecem. |
| `url` | texto | Página inicial ou de busca. |
| `tipo` | `rede-social` \| `consultoria` \| `job-board` \| `agregador` \| `marketplace-freela` | Natureza da fonte. |
| `regioes` | lista | Onde ficam as vagas ou quem pode se candidatar: `brasil`, `latam`, `mundo`, `europa`, `eua`, `reino-unido`, `canada`, ou o código ISO de um país (ex.: `PT`) para sites de um só país. |
| `aceita_morador_brasil_remoto` | `sim` \| `as-vezes` \| `raro` \| `nao` | Quão comum é achar ali vaga remota que aceite quem mora no Brasil. Medido no primeiro perfil testado; para outros países, avalie pelas `regioes`. |
| `modalidades` | lista | `remoto`, `hibrido`, `presencial`. |
| `regimes` | lista | `clt` (empregado com contrato de trabalho, em qualquer país), `pj` (autônomo ou empresa própria: PJ, recibos verdes, freelancer registrado), `contractor-usd` / `contractor-eur` (prestador para empresa estrangeira pago nessa moeda), `freela` (por projeto ou hora), `estagio`. |
| `areas` | lista | `tecnologia`, `geral`, `startups`, `operacional`, `estagio-trainee`, `executivo`. |
| `idioma_vagas` | lista | `pt`, `en`, `es`, ... |
| `acesso.metodo` | `navegador-logado` \| `pagina-publica` \| `api` \| `rss` \| `manual` | Como a busca lê as vagas. `manual` = a skill só sugere o link para a pessoa abrir. |
| `acesso.login` | booleano | Precisa estar logado para ver as vagas. |
| `acesso.bloqueia_robo` | booleano | Barra acesso automático (Cloudflare, 403 etc.). |
| `acesso.alternativa` | texto | Porta melhor que a página, quando existe (API oficial, RSS). |
| `janela_busca` | texto | Até que idade de vaga considerar (`24h`, `48h`, `30d`). |
| `termos` | texto | Regras de uso que a skill precisa respeitar (atribuição, link de candidatura, etc.). |
| `teste` | objeto | `data` e `resultado` do último teste real, e `observacao`. |
| `receita` | caminho | Arquivo em `fontes/receitas/` com o passo a passo, quando existe. |
| `notas` | texto | Qualquer coisa útil para quem for manter. |

## Estados de teste

- `funciona`: testado e trouxe vagas.
- `funciona-pouco-volume`: funciona, mas trouxe poucas vagas na área testada.
- `bloqueado`: o site recusou o acesso automático.
- `sem-filtro-util`: o site abre, mas a busca não filtra o que precisamos.
- `nao-testado`: ainda não testado.
- `fora-do-escopo-testado`: testado só para um perfil em que não se aplica; vale testar para outros.
