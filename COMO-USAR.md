# Como usar

Guia para quem vai testar o job-hunter.

## 1. Instalar

Escolha um jeito:

- **App do Claude (Cowork) ou claude.ai:** nas configurações de skills ou plugins do app, adicione este repositório do GitHub como marketplace e instale o plugin `job-hunter`. Se a sua conta não permitir plugins, envie cada pasta de `skills/` como skill (compactada em .zip).
- **Claude Code (terminal):**
  ```
  /plugin marketplace add <dono-do-repo>/job-hunter
  /plugin install job-hunter@job-hunter
  ```

## 2. Conectar uma pasta (recomendado)

Crie uma pasta só para a busca (ex.: `Documentos/vagas`) e conecte à conversa. É lá que ficam o seu `perfil.yaml`, o `vistas.json` e o `vagas.md`. Sem pasta conectada funciona, mas você precisa baixar o perfil e anexá-lo nas próximas conversas.

## 3. Usar

Comece numa conversa nova:

1. **Perfil:** "Quero procurar emprego. Segue meu CV." e anexe o currículo. O Claude lê, faz umas 8 perguntas de múltipla escolha (cargo, tecnologias, idiomas, onde mora, modalidade, regime, salário, exclusões) e grava o `perfil.yaml`.
2. **CV:** "Revisa meu CV." Ele mostra o diagnóstico e as 5 melhorias de maior impacto, e pergunta o que não sabe em vez de inventar.
3. **Busca:** "Busca vagas para mim." Ele procura nos sites que combinam com o seu perfil, descarta repetidas, classifica (Alta, Menor, Renda extra) e prepara textos de candidatura. Nada é enviado em seu nome.
4. **Agendar (opcional):** "Agenda essa busca todo dia às 20h."

## O que é preciso para a busca

- Sites públicos (Remotar, We Work Remotely, consultorias): funcionam com o navegador do app ou leitura direta.
- LinkedIn: só se você ligar no perfil. Precisa do navegador do app com o LinkedIn logado, e a automação vai contra os termos de uso do LinkedIn. A decisão é sua.
- Buscas agendadas que usam o navegador precisam do computador ligado com o app do Claude aberto.

## Dar retorno

Anote o que ficou estranho (pergunta que faltou, vaga mal classificada, site que falhou) e mande para quem te passou o plugin, ou abra uma issue no repositório.
