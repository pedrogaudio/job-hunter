# Como contribuir

Obrigado por testar o job-hunter. Toda contribuição ajuda, mesmo que seja só um relato de "isso não funcionou".

## Dar feedback (não precisa saber programar)

Abra uma issue em **Issues → New issue** e escolha o modelo que combina:

- **Feedback de uso**: pergunta que faltou na entrevista, texto de candidatura estranho, algo confuso na instalação.
- **Vaga mal classificada**: uma vaga que veio como Alta e não deveria, ou o contrário.
- **Site de vagas quebrado**: uma fonte que parou de funcionar ou mudou de layout.
- **Sugestão de site novo**: um site de vagas que deveria estar no catálogo.

Para abrir issue você só precisa de uma conta gratuita no GitHub.

**Nunca cole CV, `perfil.yaml`, salário, e-mail ou telefone numa issue.** Issues são públicas. Se precisar mostrar um trecho do perfil, troque os dados por valores fictícios.

## Propor uma mudança (pull request)

Ninguém de fora consegue gravar direto neste repositório, mas qualquer pessoa com conta no GitHub pode propor mudanças por pull request (PR). O dono revisa e decide se entra.

### Pelo navegador (mais fácil)

1. Abra o arquivo que quer mudar no GitHub (por exemplo `skills/buscar-vagas/fontes/catalogo.yaml`).
2. Clique no lápis (**Edit this file**). O GitHub cria uma cópia do repositório na sua conta (fork) automaticamente.
3. Faça a mudança, desça até o fim e clique em **Propose changes** → **Create pull request**.
4. Preencha o modelo do PR dizendo o que mudou e como testou.

### Pelo git

```bash
# depois de clicar em Fork no GitHub
git clone https://github.com/<seu-usuario>/job-hunter.git
cd job-hunter
git checkout -b minha-melhoria
# edite, teste, e então:
git commit -am "Descreva a mudança"
git push origin minha-melhoria
```

Depois abra o PR pelo link que o GitHub mostra.

### Testar a sua versão antes do PR

No Claude Code, aponte o marketplace para a sua pasta:

```
/plugin marketplace add ./job-hunter
/plugin install job-hunter@job-hunter
```

## O que cada tipo de mudança precisa

- **Site novo ou receita**: ficha em `skills/buscar-vagas/fontes/catalogo.yaml` seguindo o `SCHEMA.md`; se testou, a receita em `fontes/receitas/<id>.md` e o campo `teste` com data, resultado e observação. Registre os termos de uso do site em `termos`.
- **Skills** (`skills/*/SKILL.md`): mantenha a regra principal (na dúvida, perguntar; nunca inventar dado da pessoa ou da vaga).
- **Versão**: quem mantém o repo atualiza `plugin.json` e o `CHANGELOG.md` ao publicar; não precisa mexer nisso no seu PR.

## Regras

- Nada de dados pessoais em arquivos, exemplos ou issues.
- Nada que contorne bloqueios de sites (CAPTCHA, login de terceiros, raspagem que os termos proíbem).
- Seja gentil nas revisões e nas issues.
