# job-hunter

Plugin para o Claude que ajuda qualquer pessoa a procurar emprego a partir do próprio currículo.

A ideia: a pessoa envia o CV (em português ou inglês), o Claude faz uma entrevista curta confirmando o perfil (stack, nível, idiomas, faixa salarial, moeda, regime, onde mora, modalidade aceita), revisa o currículo e passa a varrer os sites de vagas que fazem sentido para aquele perfil, classificando cada vaga e preparando o texto de candidatura.

Nasceu de uma rotina diária real de busca de vagas .NET remotas, testada em novembro de 2026.

## Instalação rápida

**App do Claude (desktop):** Customize → Plugins → Add marketplace → `pedrogaudio/job-hunter` → instale **job-hunter**.

**Claude Code:**

```
/plugin marketplace add pedrogaudio/job-hunter
/plugin install job-hunter@job-hunter
```

Depois, numa conversa nova: "Quero procurar emprego, segue meu CV."

Passo a passo completo dos dois jeitos, alternativa sem plugin (skills em .zip) e limites de cada um: [COMO-USAR.md](COMO-USAR.md).

## Status

| Parte | Situação |
| --- | --- |
| Catálogo de fontes | pronto: 31 sites com ficha e 11 receitas de busca |
| Skill `perfil` (entrevista a partir do CV) | pronta para teste |
| Skill `revisar-cv` | pronta para teste |
| Skill `buscar-vagas` (busca, classificação, textos) | pronta para teste |
| MCP com as buscas de sites públicos | a fazer (hoje a busca usa o navegador e leitura direta) |


## Como as fontes são escolhidas

Nenhum site sai do catálogo por não servir para alguém. Cada fonte tem uma ficha (`skills/buscar-vagas/fontes/catalogo.yaml`) dizendo regiões, modalidades, regimes, áreas e como acessar. A skill de busca cruza essas fichas com o perfil da pessoa:

- quem mora no Brasil e quer remoto usa, por exemplo, LinkedIn e Remotar;
- quem tem cidadania europeia e aceita mudar ganha também EuropeRemotely, Otta e Cord;
- quem quer estágio ganha Cia de Estágios e Super Estágios;
- quem aceita híbrido em São Paulo ganha as consultorias (Michael Page, LANDtech...).

Quando um site bloqueia robôs, a ficha registra uma porta alternativa (API oficial, RSS) ou marca a fonte como `manual`, e a skill só sugere o link.

## Estrutura

```
.claude-plugin/
  plugin.json                manifesto do plugin
  marketplace.json           permite instalar a partir deste repositório
skills/
  perfil/                    entrevista a partir do CV -> perfil.yaml
    SKILL.md
    perfil.exemplo.yaml      formato do perfil (pessoa fictícia)
  revisar-cv/SKILL.md        diagnóstico e melhorias do currículo
  buscar-vagas/              busca, deduplicação, classificação e textos
    SKILL.md
    fontes/catalogo.yaml     ficha de cada site
    fontes/SCHEMA.md         o que significa cada campo
    fontes/receitas/<id>.md  passo a passo de busca de cada site
```

## Como contribuir com uma fonte

1. Acrescente a ficha em `skills/buscar-vagas/fontes/catalogo.yaml` seguindo o `SCHEMA.md` da mesma pasta.
2. Se testou a busca, escreva `skills/buscar-vagas/fontes/receitas/<id>.md` e preencha `teste` com data, resultado e observação.
3. Respeite os termos de uso do site e registre-os em `termos`.
4. Abra um pull request.

Para feedback sem mexer em código, abra uma issue usando um dos modelos (feedback de uso, vaga mal classificada, site quebrado, site novo). Passo a passo de issues e PRs, inclusive pelo navegador: [CONTRIBUTING.md](CONTRIBUTING.md).

## Avisos

- **LinkedIn**: automatizar o LinkedIn vai contra os termos de uso dele. A fonte fica disponível, mas desligada por padrão; cada pessoa decide se liga na própria conta.
- **Dados pessoais**: o CV e o perfil de cada pessoa ficam na máquina dela e nunca entram neste repositório (veja `.gitignore`).
- Sites mudam de layout. Quando uma receita quebrar, atualize o arquivo e a data de `teste`.

## Licença

MIT. Os dados de vagas obtidos de cada site seguem os termos daquele site.
