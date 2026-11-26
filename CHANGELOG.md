# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/); versões seguem [SemVer](https://semver.org/lang/pt-BR/).

## [0.2.2] - 2026-11-26

### Alterado
- `COMO-USAR.md` reescrito com o passo a passo do app do Claude (desktop) e do Claude Code, incluindo instalação sem GitHub, repositório privado, atualização e limites.
- README com seção de instalação rápida.
- `marketplace.json` com descrição; validado com `claude plugin validate` e instalação local testada.

## [0.2.1] - 2026-11-26

### Alterado
- Regra principal nas três skills: não inventar nada; qualquer dúvida vira pergunta.
- Nova classificação "A confirmar" para buscas agendadas sem ninguém para responder, com a dúvida escrita e listada no resumo.

## [0.2.0] - 2026-11-26

### Adicionado
- Skill `perfil`: lê o CV (PT ou EN) e confirma o perfil com perguntas de múltipla escolha; gera `perfil.yaml`.
- Skill `revisar-cv`: diagnóstico em 9 itens, 5 melhorias de maior impacto, versão revisada ou traduzida sem inventar experiência.
- Skill `buscar-vagas`: escolhe fontes pelo perfil, busca, deduplica com `vistas.json`, classifica (Alta, Menor, Renda extra), registra e prepara textos de candidatura.
- `perfil.exemplo.yaml` com pessoa fictícia, `marketplace.json` e guia `COMO-USAR.md`.

- Fichas a testar: Gupy, Vagas.com, ITJobs.pt e Landing.jobs (catálogo com 31 fontes).

### Alterado
- Catálogo de fontes movido para `skills/buscar-vagas/fontes/`.
- Perfil ganhou nível atual, formação (estágio), pagamentos por ano, horário da busca e valores permitidos de cada campo.
- Classificação passou a checar regime, carga, idioma exigido, residência e autorização de trabalho separadamente.
- `vistas.json` guarda também as vagas descartadas.

## [0.1.0] - 2026-11-26

### Adicionado
- Catálogo de fontes (`fontes/catalogo.yaml`) com 27 sites: LinkedIn (vagas e posts), consultorias brasileiras, sites de vagas remotas e plataformas de estágio.
- Esquema da ficha de fonte (`fontes/SCHEMA.md`).
- Receitas de busca testadas: LinkedIn Jobs, LinkedIn posts, Michael Page, Robert Half, Hays, LANDtech, Randstad, Remotar, We Work Remotely.
- Receitas a validar: Himalayas (API oficial) e Remote OK.
