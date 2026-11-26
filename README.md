# job-hunter

Plugin para o Claude que ajuda qualquer pessoa a procurar emprego a partir do próprio currículo.

A ideia: a pessoa envia o CV (em português ou inglês), o Claude faz uma entrevista curta confirmando o perfil (stack, nível, idiomas, faixa salarial, moeda, regime, onde mora, modalidade aceita), revisa o currículo e passa a varrer os sites de vagas que fazem sentido para aquele perfil, classificando cada vaga e preparando o texto de candidatura.

Nasceu de uma rotina diária real de busca de vagas .NET remotas, testada em novembro de 2026.

## Status

| Parte | Situação |
| --- | --- |
| Catálogo de fontes (`fontes/`) | **v1 pronto**: 27 sites com ficha e 11 receitas de busca |
| Skill de entrevista de perfil | a fazer |
| Skill de revisão de CV | a fazer |
| Skill de busca e classificação | a fazer (hoje existe como prompt de tarefa agendada) |
| MCP com as buscas de sites públicos | a fazer |

## Como as fontes são escolhidas

Nenhum site sai do catálogo por não servir para alguém. Cada fonte tem uma ficha (`fontes/catalogo.yaml`, campos em `fontes/SCHEMA.md`) dizendo regiões, modalidades, regimes, áreas e como acessar. A skill de busca cruza essas fichas com o perfil da pessoa:

- quem mora no Brasil e quer remoto usa, por exemplo, LinkedIn e Remotar;
- quem tem cidadania europeia e aceita mudar ganha também EuropeRemotely, Otta e Cord;
- quem quer estágio ganha Cia de Estágios e Super Estágios;
- quem aceita híbrido em São Paulo ganha as consultorias (Michael Page, LANDtech...).

Quando um site bloqueia robôs, a ficha registra uma porta alternativa (API oficial, RSS) ou marca a fonte como `manual`, e a skill só sugere o link.

## Estrutura

```
.claude-plugin/plugin.json   manifesto do plugin
fontes/
  catalogo.yaml              ficha de cada site
  SCHEMA.md                  o que significa cada campo
  receitas/<id>.md           passo a passo de busca de cada site testado
```

## Como contribuir com uma fonte

1. Acrescente a ficha em `fontes/catalogo.yaml` seguindo `fontes/SCHEMA.md`.
2. Se testou a busca, escreva `fontes/receitas/<id>.md` e preencha `teste` com data, resultado e observação.
3. Respeite os termos de uso do site e registre-os em `termos`.
4. Abra um pull request.

## Avisos

- **LinkedIn**: automatizar o LinkedIn vai contra os termos de uso dele. A fonte fica disponível, mas desligada por padrão; cada pessoa decide se liga na própria conta.
- **Dados pessoais**: o CV e o perfil de cada pessoa ficam na máquina dela e nunca entram neste repositório (veja `.gitignore`).
- Sites mudam de layout. Quando uma receita quebrar, atualize o arquivo e a data de `teste`.

## Licença

MIT. Os dados de vagas obtidos de cada site seguem os termos daquele site.
