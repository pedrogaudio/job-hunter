# LinkedIn (posts de recrutadores)

Requer o navegador do app com o LinkedIn logado.

## Busca

`https://www.linkedin.com/search/results/content/?keywords=<termos>&datePosted=%22past-24h%22`

Exemplos de termos (adaptar ao perfil): `"<tecnologia>" remote hiring`, `"<tecnologia>" remote contract`, `"Senior <tecnologia>" remote`, `vaga "<tecnologia>" remoto`.

Não exija "LATAM" ou o país no texto: avalie depois, pela descrição, se a vaga aceita onde a pessoa mora.

## Ler os posts

1. Role a página ~5 vezes, clique nos botões "…more" dentro do `main`.
2. Separe o `innerText` do `main` por "Feed post".
3. Ignore posts de candidatos procurando emprego e de agregadores sem empresa identificada.

## Link do post

1. Intercepte o clipboard: `const o=navigator.clipboard.writeText.bind(navigator.clipboard); navigator.clipboard.writeText=async t=>{window.__copied=t; return o(t).catch(()=>{})}`.
2. Clique em `aria-label="Open control menu for post by <autor>"`.
3. Espere o `[role=menuitem]` "Copy link to post" (até ~5 s), clique, espere ~1 s e leia `window.__copied`.
4. Feche o menu (Escape). Refaça a interceptação depois de cada navegação.
