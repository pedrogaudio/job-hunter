---
name: buscar-vagas
description: Procura vagas de emprego para uma pessoa nos sites que combinam com o perfil dela (LinkedIn, consultorias, sites de vagas remotas e outros do catálogo), descarta repetidas, classifica cada vaga (Alta, Menor, Renda extra) e prepara textos de candidatura com experiências reais. Use quando alguém pedir para buscar, procurar ou listar vagas, rodar a busca diária ou agendar a busca. Precisa do perfil.yaml gerado pela skill perfil.
---

# Busca de vagas

Arquivos desta skill:

- `fontes/catalogo.yaml`: ficha de cada site (campos em `fontes/SCHEMA.md`).
- `fontes/receitas/<id>.md`: passo a passo de busca de cada site.

Arquivos da pessoa:

- `perfil.yaml`: na raiz da pasta de busca da pessoa (pasta conectada ou arquivo anexado). Sem ele, rode antes a skill `perfil`.
- Na subpasta `busca.onde_salvar` (relativa à pasta do `perfil.yaml`): `vistas.json` (vagas já avaliadas) e `vagas.md` (o relatório).

## Regra principal: na dúvida, pergunte

Não invente nada: nem dado da pessoa, nem dado da vaga.

- Use só o que está no `perfil.yaml`, no CV e na descrição da vaga. O que a vaga não diz (salário, regime, se aceita o país da pessoa, nível) fica "não informado", nunca suposto.
- **Com a pessoa presente:** se um campo do perfil necessário para decidir estiver vazio ou ambíguo, ou se a vaga for ambígua num ponto que muda a classificação, pergunte antes de classificar (agrupe até 4 dúvidas por vez).
- **Em busca agendada, sem ninguém para responder:** não chute. Classifique a vaga como **"A confirmar"**, escreva exatamente qual é a dúvida, e liste essas dúvidas no resumo para a pessoa responder depois. Uma resposta que valha para as próximas buscas deve ir para o `perfil.yaml` (com a confirmação dela).
- Nos textos de candidatura, cada fato precisa estar no perfil ou no CV. Se faltar um dado para o texto ficar bom (um número, o tamanho de um time), deixe o texto sem ele e pergunte, em vez de completar.

## Passo 1: preparar

1. Leia `perfil.yaml` inteiro e `vistas.json` (se não existir, comece com lista vazia).
2. Monte a lista de fontes: as de `busca.fontes_ligadas`; se estiver vazio, siga "Escolher fontes" abaixo e mostre a escolha no resumo final. O LinkedIn só entra se `busca.usar_linkedin` for `true`.
3. Para cada fonte, leia a ficha e a receita. Respeite `termos` da ficha (atribuição, link de candidatura oficial, não redistribuir).

## Escolher fontes

Ligue uma fonte do catálogo quando **todas** estas condições valem:

- `regioes` da fonte inclui o país onde a pessoa mora, um país de `autorizacao_de_trabalho`/`paises_aceitos_para_mudar`, ou `mundo` (para quem aceita remoto). `europa` conta para quem tem `UE` ou um país europeu nessas listas; `latam` conta para quem mora na América Latina.
- `modalidades` da fonte tem alguma modalidade aceita pela pessoa.
- `regimes` da fonte tem algum regime aceito.
- `areas` da fonte tem `geral` ou a área da pessoa; fontes de `estagio-trainee` só entram se `estagio` estiver nos níveis ou regimes aceitos; `executivo` só para `lideranca`.
- Para quem só aceita remoto morando num país, prefira fontes com `aceita_morador_brasil_remoto` (ou equivalente do país) `sim` ou `as-vezes`.

Fontes com `acesso.metodo: manual` entram só como links sugeridos. Fontes com `login: true` (além do LinkedIn) entram só se a pessoa confirmar que está logada no navegador.

O catálogo tem lacunas: se o perfil é de um país ou área pouco coberto, diga isso no resumo e sugira à pessoa os principais sites locais que ela conhece, para virarem fichas novas.

## Passo 2: buscar

Siga a receita de cada fonte com os `perfil.busca.termos`.

- **Método `navegador-logado` ou `pagina-publica`**: use o navegador disponível na sessão (o navegador do app ou o Chrome com a extensão). Para páginas públicas sem JavaScript pesado, ler a página por fetch também serve.
- **Método `api` ou `rss`**: leia o endpoint da receita por requisição direta (fetch, curl ou ferramenta de leitura web), nunca pelo navegador logado.
- **Método `manual`**: não busque; só liste o link no relatório como "vale olhar".
- Respeite a `janela_busca` da ficha (24h, 48h, 30d).
- Se uma fonte falhar (login pedido, bloqueio, layout mudou), **não insista nem contorne bloqueios** (nunca resolva CAPTCHA). Registre a falha no relatório em uma linha e siga para a próxima.

Para cada vaga, guarde: fonte, título, empresa, link estável, data, local e modalidade, regime, salário (se houver), nível e o texto da descrição.

## Passo 3: deduplicar

Uma vaga é repetida se já está em `vistas.json` ou no relatório anterior com: o mesmo link, ou a mesma empresa e título parecido. A mesma vaga em outro site ou repostada por outro recrutador também é repetida. Repetidas não entram de novo.

## Passo 4: classificar

Para cada vaga nova, aplique nesta ordem:

1. **Descartar** (não entra na tabela, só em "Ficaram de fora" com o motivo em poucas palavras) se bater em qualquer item:
   - modalidade fora de `trabalho.modalidades`, ou híbrido/presencial fora de `cidades_hibrido_presencial`;
   - **residência**: a vaga exige morar no país X e X não é `mora_em.pais` nem está em `paises_aceitos_para_mudar` (com `aceita_mudar: true`). Ex.: "must be based in Germany" para quem mora em Lisboa e não muda;
   - **autorização**: a vaga exige direito de trabalho no país X (W2, "US citizens only", "right to work in the UK") e X não está em `autorizacao_de_trabalho` (`UE` cobre os países da União Europeia);
   - regime fora de `trabalho.regimes`, ou carga fora de `trabalho.carga` (exceto renda extra, item 3);
   - idioma exigido em nível acima do que a pessoa tem em `idiomas` (ex.: vaga só em inglês fluente para quem tem inglês básico);
   - nível fora de `objetivo.niveis_aceitos`;
   - competência principal da vaga em `competencias.evitar`, ou as competências principais da pessoa são só um detalhe da vaga;
   - setor, empresa ou tipo de vaga em `exclusoes`.
2. **Salário**, quando a vaga informar: converta para mensal na `remuneracao.moeda_referencia` (anual ÷ `pagamentos_ano`, ou ÷ 12 se não houver; por hora × 168; câmbio do dia, aproximado, buscado na web) e escreva o valor convertido. Abaixo de `minimo_mensal` → no máximo **Menor**, dizendo que está abaixo do mínimo.
3. **Renda extra**: trabalho part-time, por hora ou freela que aceita onde a pessoa mora, se `trabalho.aceita_renda_extra` for `true`. Avalie pelo valor por hora contra `renda_extra_minimo_hora`.
4. **Alta**: passou no item 1, nível aceito, competências principais batem, não falta requisito obrigatório importante e, se houver salário, ele atinge `meta_mensal`. Vaga com nível abaixo de `objetivo.nivel_atual` só é Alta se o salário informado atingir a meta.
5. **A confirmar**: a decisão depende de algo que nem a vaga nem o perfil dizem (ex.: não diz se aceita quem mora fora, perfil sem salário mínimo). Escreva a dúvida exata. Se a pessoa estiver presente, pergunte em vez de usar esta categoria.
6. **Menor**: o resto que passou pelo item 1 (falta um requisito obrigatório, banco de talentos sem vaga real, nível abaixo do atual sem salário informado ou abaixo da meta, informação insuficiente).

Para cada uma, escreva o **porquê** em uma linha: o que bate, o que falta, valor convertido, nível.

## Passo 5: registrar

Escreva no lugar que a pessoa usa:

- Se a sessão tem uma ferramenta de documentos (ex.: Claude Docs) e a pessoa já tem um doc de vagas, acrescente nele.
- Senão, crie ou atualize `vagas.md` na pasta de `onde_salvar`.

Formato:

1. Uma tabela de controle com as colunas **Encontrada | Vaga (link) | Empresa | Fonte | Aderência | Por quê | Status**. Aderência é Alta, Menor, Renda extra ou A confirmar. Status começa como "Pendente" (outros: Enviado, Entrevista agendada, Entrevista feita, Recusado, Descartado). Linhas novas no topo; ordem: Pendente, Entrevista agendada, Entrevista feita, Enviado, Recusado; dentro de cada status, mais recente primeiro. Nunca altere linhas antigas, só mova linhas inteiras para reordenar; linhas que a pessoa marcou como Descartado vão para uma tabela "Descartadas" no fim.
2. Uma seção **"Vagas de <dd/mm>"** com, para cada Alta e Renda extra: Stack, Condições (com valor convertido), Pontos fracos, Como enviar e um **texto pronto** (e-mail com assunto, mensagem direta ou nota de candidatura). Depois, uma lista "Match menor" (uma linha por vaga) e "Ficaram de fora" (motivos curtos), e uma linha com as fontes que falharam.
3. Acrescente a `vistas.json` **todas** as vagas avaliadas, inclusive as descartadas, para não reavaliá-las amanhã: `[{"link":..., "empresa":..., "titulo":..., "data":..., "classificacao": "alta|menor|renda-extra|descartada"}]`.
4. Se alguma fonte exigir atribuição nos `termos` (ex.: Himalayas, We Work Remotely), inclua no fim da seção do dia uma linha "Fontes:" com o nome e o link de cada uma, e use nas vagas o link de candidatura que a fonte indica.

Sem nenhuma vaga nova: registre só "Vagas de <dd/mm>: nenhuma vaga nova hoje."

## Textos de candidatura

- Idioma: `textos.idioma_padrao`; se for `o-da-vaga` ou vazio, use o idioma em que a vaga foi escrita.
- Curto: 4 a 6 frases, assinado com `pessoa.assinatura`.
- **Só experiências reais** do perfil e do CV (`competencias.destaques`, empresas, tecnologias). Nada inventado, nada inflado.
- Siga todas as `textos.regras` do perfil. Nunca afirme uso de um idioma no trabalho se `usa_no_trabalho` for `false`; nesse caso diga o nível e que quer trabalhar nele.
- Se a vaga valorizar liderança, mentoria, code review ou tech lead e o perfil tiver essa experiência, cite com o tamanho do time.
- Conecte 2 ou 3 requisitos da vaga a fatos do perfil, em vez de listar tecnologias.

## Passo 6: resumo para a pessoa

Mensagem curta: quantas vagas novas por fonte, quantas Alta, as dúvidas pendentes (vagas "A confirmar" e campos do perfil que faltaram), a melhor delas em uma linha, fontes que falharam e o link ou caminho do relatório. **Nunca envie candidaturas, e-mails ou mensagens em nome da pessoa**: só prepare os textos.

## Agendar

Se a pessoa quiser a busca automática, ofereça criar uma tarefa agendada (frequência `busca.frequencia`, horário `busca.horario`) cujo pedido é: "Rode a skill buscar-vagas com o perfil.yaml de <pasta>". Avise que buscas pelo navegador precisam do computador ligado com o app aberto.
