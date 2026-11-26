# Remote OK

Status: página testada, API **não confirmada**.

## Pela página

- Tag por tecnologia: `https://remoteok.com/remote-<tag>-jobs` (ex.: `remote-c-sharp-jobs`, `remote-dot-net-jobs`). Tag inexistente redireciona para a home.
- Linhas de vaga: `tr.job`; título em `h2`, empresa em `h3`, regiões em `.location`, data em `time[datetime]`, link em `data-href`.
- A maioria das vagas é restrita aos EUA ou Europa: filtre por `.location`.

## Feed JSON

O criador do site citou um feed JSON público com parâmetro `tags`. Confirme a URL atual e os termos de uso no próprio remoteok.com antes de usar no MCP.
