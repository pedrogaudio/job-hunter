# Robert Half Brasil

- Listas: `https://www.roberthalf.com/br/pt/vagas/all/<termo>` (ex.: `net`, `desenvolvedor`).
- Rejeite cookies em "Rejeitar todos".
- Os links ficam em shadow DOM: percorra os `shadowRoot` recursivamente e pegue `<a>` com `/vaga/`.
- Detalhes: faça fetch da página da vaga e leia o JSON-LD; o `JobPosting` vem dentro de `mainEntity` (`title`, `datePosted`, `description`, `employmentType`).
- Considere vagas de até 30 dias.
