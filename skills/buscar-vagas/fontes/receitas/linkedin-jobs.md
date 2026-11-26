# LinkedIn Jobs (aba Vagas)

Requer o navegador do app com o LinkedIn já logado. Se aparecer tela de login, pare e avise a pessoa.

## Busca

`https://www.linkedin.com/jobs/search-results/?keywords=<termo>&geoId=<geoId>&f_WT=<modalidade>&f_TPR=r86400`

- `geoId`: país, região ou cidade onde a vaga é anunciada. Brasil = `106057199`. Para outro lugar, digite-o no campo de localização da busca do LinkedIn, escolha a sugestão e copie o `geoId` da URL; grave no perfil para as próximas buscas.
- `f_WT`: `1` presencial, `2` remoto, `3` híbrido (pode combinar: `2,3`).
- `f_TPR=r86400`: últimas 24h.
- Termos: vêm do perfil (cargo + tecnologia principal, em inglês e no idioma local).

O LinkedIn às vezes ignora `f_WT`. Descarte pelo card ("(Hybrid)", "(On-site)") o que não bate com o perfil. Confira também a página 2 (botão com `aria-label="Page 2"`).

## Ler cada vaga

1. Cada card tem um botão `aria-label="Dismiss <título> job"`; o card é um ancestral dele.
2. Clique no título dentro do card, espere ~2–3 s, leia `currentJobId` da URL.
3. A descrição começa em "About the job" no `innerText` do body. Se vier vazia, abra `https://www.linkedin.com/jobs/view/<id>` em outra aba e leia de lá.
4. Rode o loop numa função async em segundo plano gravando em `window.__jobs`, e consulte com chamadas curtas, para não estourar o tempo de uma chamada.

Link estável da vaga: `https://www.linkedin.com/jobs/view/<id>`.
