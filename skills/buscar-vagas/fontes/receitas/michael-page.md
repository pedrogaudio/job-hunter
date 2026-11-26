# Michael Page (inclui Page Personnel e Page Interim)

Sem filtro de data: considere vagas de até 30 dias.

- Listas por área: `https://www.michaelpage.com.br/jobs/<area>` (ex.: `tecnologia`, `desenvolvedor`).
- Busca por palavra: preencha `[data-drupal-selector="edit-search"]` e chame `form.submit()`. A URL resultante `/jobs/<termo>` com status 404 significa nenhum resultado.
- Vagas são links com `/job-detail/`.
- Detalhes: na página da vaga há JSON-LD `JobPosting` com `title`, `datePosted` e `description`; o texto da página traz modalidade (ex.: "Atuação híbrida (3x2)") e regime.
