---
name: perfil
description: Monta o perfil de busca de vagas de uma pessoa a partir do currículo (PDF, Word ou texto, em português ou inglês), com uma entrevista curta de perguntas de múltipla escolha que confirma cada informação. Use quando alguém quiser começar a procurar emprego, criar ou atualizar o perfil de busca, ou disser algo como "lê meu CV e me ajuda a achar vagas". Gera o arquivo perfil.yaml usado pelas skills revisar-cv e buscar-vagas.
---

# Perfil de busca de vagas

Objetivo: sair desta conversa com um `perfil.yaml` em que **tudo foi confirmado pela pessoa**. O CV é ponto de partida, não verdade: ele não diz quanto a pessoa quer ganhar, se aceita híbrido, se já usou inglês no trabalho, nem o que ela não quer mais fazer.

O formato completo está em `perfil.exemplo.yaml` (nesta pasta). Siga os mesmos campos.

## Regra principal: na dúvida, pergunte

Não invente nada. Qualquer informação que não esteja escrita no CV, no `perfil.yaml` ou dita pela pessoa nesta conversa é dúvida, e dúvida vira pergunta:

- Não deduza, não complete lacunas com o "mais provável" e não use exemplos deste arquivo como se fossem dados da pessoa.
- Se o CV for ambíguo (data, cargo, tecnologia, nível, idioma), pergunte antes de gravar ou de usar.
- Se uma resposta da pessoa deixar margem para duas leituras, confirme qual é.
- Prefira uma pergunta a mais do que um dado errado. Agrupe as dúvidas (até 4 por vez, múltipla escolha quando houver a ferramenta) para não cansar a pessoa.

## Antes de começar

1. Procure um `perfil.yaml` existente na pasta de trabalho da pessoa. Se existir, pergunte se ela quer **atualizar** (repassa só os blocos que mudaram) ou **refazer**.
2. Peça o CV se ainda não veio. Aceite PDF, Word, texto colado ou link do LinkedIn exportado em PDF. Se vierem versões em dois idiomas, leia as duas e anote diferenças (cargo, datas, tecnologias) para confirmar.
3. Diga em uma frase como vai funcionar: "Vou ler seu CV e confirmar com você umas 8 perguntas rápidas. Leva uns 5 minutos."

## Regras da entrevista

- Use a ferramenta de perguntas de múltipla escolha quando existir (por exemplo AskUserQuestion), com **no máximo 4 perguntas por vez**, cada uma com 2 a 4 opções. A pessoa sempre pode responder "Outro" com texto livre. Sem essa ferramenta, pergunte em texto, numerado, poucas perguntas por mensagem.
- **Pré-preencha com o CV**: a primeira opção é o que você leu, marcada "(do seu CV)". Exemplo: "Suas tecnologias principais são Java, Spring Boot e PostgreSQL (do seu CV)?".
- Nunca deduza o que é preferência. Faixa salarial, modalidade, regime, exclusões e uso de idioma **sempre** são perguntados, mesmo que o CV dê pistas.
- Não pergunte o que o CV já responde sem ambiguidade (ex.: anos de experiência), só confirme junto com outro item.
- Se a pessoa disser "tanto faz" ou pular, grave `null` e siga. Não insista.
- Escreva no idioma da pessoa.

## Blocos de perguntas (nesta ordem)

1. **Identificação e objetivo**: nome e como assinar os textos (e-mail e LinkedIn, opcionais); área (tecnologia, dados, produto, design, vendas, financeiro, operacional, saúde ou outra); cargos-alvo (sugira 2 ou 3 a partir do CV); nível atual; níveis aceitos (pode marcar mais de um, inclusive abaixo do atual, por exemplo quando a vaga paga bem); se quer vagas de liderança.
2. **Competências**: confirme as principais e as secundárias lidas no CV; pergunte o que ela **não** quer mais usar. Peça 2 ou 3 conquistas reais para citar nos textos (sugira as que achou no CV, com números se houver).
3. **Idiomas**: para cada idioma além do nativo, o nível real **e** se já usou no dia a dia de trabalho, e se quer trabalhar nele. Isso evita textos de candidatura que exageram (ex.: dizer "trabalho em inglês" para quem nunca trabalhou) e permite descartar vagas que exigem um idioma que a pessoa não tem.
4. **Localização**: cidade e país onde mora; cidadanias e países onde pode trabalhar sem visto (use `UE` para toda a União Europeia); se aceita mudar de país e para quais; horários de trabalho aceitos (brasil, eua-leste, eua-oeste, europa-ocidental, europa-central, qualquer).
5. **Modalidade, regime e carga**: remoto, híbrido, presencial (e em quais cidades); regime, com nomes que façam sentido no país dela: "CLT / contrato de trabalho", "PJ / autônomo / recibos verdes", "contractor para empresa estrangeira (USD ou EUR)", "estágio"; tempo integral, meio período ou freela; se topa renda extra (freelas part-time, como avaliação de código para IA).
   - Se `estagio` estiver nos níveis ou regimes, pergunte também a formação: curso, se está matriculada e a previsão de conclusão (estágio no Brasil exige matrícula).
6. **Remuneração**: moeda de referência; quantos pagamentos por ano ela considera (12; 13,33 para CLT no Brasil com 13º e férias; 14 em Portugal); meta mensal bruta para tempo integral; mínimo abaixo do qual a vaga perde interesse; valor mínimo por hora para renda extra. Ofereça faixas como opções (ajuste à moeda e ao nível do CV) e aceite um número livre. Se a pessoa não quiser informar, grave `null`.
7. **Exclusões**: setores, empresas ou tipos de vaga que ela não quer.
8. **Busca**: frequência (diária, dias úteis, semanal, sob demanda) e horário; onde salvar os resultados; se quer usar o LinkedIn. Avise com clareza: automatizar o LinkedIn vai contra os termos de uso dele e pode trazer risco para a conta; é escolha dela.

Depois do bloco 8, sugira as fontes iniciais seguindo a seção "Escolher fontes" da skill `buscar-vagas` (catálogo em `buscar-vagas/fontes/catalogo.yaml`, dentro da pasta de skills). Mostre a lista sugerida e deixe a pessoa tirar ou acrescentar. Se não conseguir abrir o catálogo, deixe `busca.fontes_ligadas` vazio: a skill `buscar-vagas` escolhe na primeira busca.

Sugira também 4 a 6 termos de busca (cargo e competência principal, no idioma das vagas que ela quer) e confirme.

## Fechamento

1. Mostre um resumo curto do perfil em tópicos, não o YAML, e pergunte: "Está certo? Quer mudar algo?".
2. Grave `perfil.yaml` na raiz da pasta de busca que ela escolheu (de preferência uma pasta conectada só para isso). `busca.onde_salvar` é relativo a essa pasta. Se não houver pasta conectada, entregue o arquivo para ela baixar e explique que precisa anexá-lo nas próximas conversas.
3. Em `textos.regras`, registre as regras que saíram da entrevista, em frases diretas. Exemplos: "Não dizer que já trabalhou em inglês", "Citar a liderança de time de 20 pessoas quando a vaga valorizar liderança".
4. Ofereça os próximos passos: revisar o CV (skill `revisar-cv`) e rodar a primeira busca (skill `buscar-vagas`).

## Privacidade

O perfil e o CV são dados pessoais. Não os copie para lugares que a pessoa não pediu, não os inclua em repositórios e não registre números de documentos.
