# Como instalar e usar

O job-hunter funciona em dois produtos da Anthropic. Escolha o que você usa:

| | App do Claude (desktop) | Claude Code |
| --- | --- | --- |
| Para quem | Qualquer pessoa | Quem usa terminal ou VS Code |
| Instalação | Pelas telas do app | Por comando |
| Navegador para buscar vagas | Embutido | Precisa da extensão Claude in Chrome |
| Busca diária automática | Sim (tarefa agendada) | Não nativo; só com cron |
| Plano | Pago (Pro, Max, Team, Enterprise) para plugins | Conta com acesso ao Claude Code |

Nos comandos abaixo, troque `pedrogaudio` pelo dono do repositório no GitHub.

---

## Opção A: App do Claude (desktop)

### Instalar

1. Abra o app e vá em **Customize** (barra lateral) → aba **Plugins**.
2. Clique em **Add marketplace** (em algumas versões: **Add** → **Add marketplace** → **Add from a repository**).
3. Digite `pedrogaudio/job-hunter` e confirme.
4. Na lista de plugins, abra **job-hunter** e clique em **Install** (ou **Add**).

Os nomes dos botões mudam um pouco entre versões do app; procure pelos equivalentes.

Para atualizar quando sair versão nova: em **Customize → Plugins**, clique em **Update** no marketplace job-hunter.

**Se a sua conta não aceitar plugins** (ex.: plano gratuito), instale as 3 skills separadas:

1. Ative a execução de código: **Settings → Capabilities → Code execution and file creation** (ou "Create and edit files").
2. Vá em **Customize → Skills** → **+** → **Create skill** → **Upload a skill**.
3. Baixe `perfil.zip`, `revisar-cv.zip` e `buscar-vagas.zip` na página **Releases** do repositório (lado direito da página no GitHub) e envie um de cada vez. Cada zip contém a pasta da skill.

### Preparar

1. Crie uma pasta no computador só para isso (ex.: `Documentos/vagas`) e coloque seu CV nela.
2. Numa conversa nova do Cowork, conecte essa pasta (botão de adicionar pasta). É ali que ficam o seu `perfil.yaml`, o `vistas.json` e o `vagas.md`.

### Usar

1. **Perfil:** "Quero procurar emprego. Meu CV está na pasta." O Claude lê o CV e faz as perguntas de confirmação. No fim grava o `perfil.yaml`.
2. **CV:** "Revisa meu CV."
3. **Busca:** "Busca vagas para mim." Ele usa o navegador embutido do app nos sites que pedem navegador.
4. **Agendar (opcional):** "Agenda essa busca todo dia às 20h." A busca agendada roda com o computador ligado e o app aberto.

---

## Opção B: Claude Code

Instale o Claude Code seguindo a página oficial: https://code.claude.com/docs

### Instalar o plugin

Dentro do Claude Code:

```
/plugin marketplace add pedrogaudio/job-hunter
/plugin install job-hunter@job-hunter
```

Ou pelo terminal, fora de uma sessão:

```bash
claude plugin marketplace add pedrogaudio/job-hunter
claude plugin install job-hunter@job-hunter
```

**Repositório privado:** funciona se o seu git já tiver acesso a ele (ex.: depois de `gh auth login`). O Claude Code não pede senha.

**Sem GitHub** (recebeu a pasta por arquivo): aponte para a pasta extraída.

```
/plugin marketplace add ./job-hunter
/plugin install job-hunter@job-hunter
```

**Atualizar:** `/plugin` → aba **Marketplaces** → job-hunter → **Update marketplace** (ou ligue **Enable auto-update** ali).

### Usar

```bash
mkdir -p ~/vagas && cp ~/Downloads/meu-cv.pdf ~/vagas/
cd ~/vagas && claude
```

Depois peça, como no app: "Quero procurar emprego, meu CV está em meu-cv.pdf", "Revisa meu CV", "Busca vagas para mim".

### Limites no Claude Code

- **Sites que pedem navegador** (LinkedIn e páginas pesadas): conecte a extensão Claude in Chrome ao Claude Code. Sem ela, a skill marca esses sites como falha e segue com os que leem direto (Remotar, We Work Remotely, consultorias, APIs).
- **Busca diária:** não há agendamento nativo. Rode quando quiser, ou agende com cron:
  ```
  0 20 * * * cd ~/vagas && claude -p "Rode a skill buscar-vagas com o perfil.yaml desta pasta"
  ```

---

## Avisos

- **LinkedIn:** só é usado se você ligar no perfil. A automação vai contra os termos de uso do LinkedIn; a decisão e o risco são seus.
- **Nada é enviado em seu nome.** O plugin prepara os textos; você envia.
- **Dados pessoais:** o CV e o perfil ficam só na sua pasta.
- **Na dúvida, o Claude pergunta.** Ele não completa dados que você não confirmou.

## Dar retorno

Anote perguntas que faltaram, vagas mal classificadas e sites que falharam, e abra uma issue no repositório (há modelos prontos para cada caso) ou mande para quem te passou o plugin. Para propor uma mudança por pull request, veja [CONTRIBUTING.md](CONTRIBUTING.md). Não cole CV nem perfil em issues: elas são públicas.
