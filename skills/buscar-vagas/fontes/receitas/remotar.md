# Remotar

Só vagas 100% remotas, nacionais e internacionais.

## Busca

1. Abra `https://remotar.com.br/search/jobs?q=<termo>` e espere ~4 s.
2. Role a página ~4 vezes para carregar mais.
3. Pegue os `<a>` com `/job/` e o texto do card de cada um. A busca também traz vagas que não batem com o termo: filtre pelo texto do card.
4. O card mostra há quanto tempo foi publicada ("X horas atrás", "Ontem"), nível, PJ/CLT, "Inglês", "Vaga internacional" e às vezes salário.

## Ler cada vaga

Abra `https://remotar.com.br/job/<id>/<empresa>/<slug>` e leia o `innerText`: título, resumo, etiquetas, Sobre, Responsabilidades, Requisitos, Desejáveis, Benefícios.

Use só as páginas do site. O site chama `api.remotar.com.br` por baixo, mas essa API não é documentada para uso de terceiros.

Janela sugerida: 48 h.
