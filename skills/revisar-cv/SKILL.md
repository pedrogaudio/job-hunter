---
name: revisar-cv
description: Revisa o currículo de uma pessoa (PDF, Word ou texto, em português ou inglês), aponta problemas e sugere melhorias concretas sem inventar experiência, e opcionalmente gera a versão revisada ou a tradução. Use quando alguém pedir para revisar, melhorar, validar, traduzir ou adaptar o CV, inclusive para uma vaga específica.
---

# Revisão de currículo

Regra de ouro: **só fatos que a pessoa confirmou**. Você pode reescrever, cortar, reordenar e pedir números; não pode criar experiência, tecnologia, cargo, certificação ou resultado que não esteja no CV ou que a pessoa não tenha dito.

Se existir `perfil.yaml` (skill `perfil`), leia antes: os cargos-alvo e o nível dizem para que vagas o CV precisa funcionar, e `idiomas` diz se é preciso uma versão em outro idioma.

## Regra principal: na dúvida, pergunte

Não invente nada. Qualquer informação que não esteja escrita no CV, no `perfil.yaml` ou dita pela pessoa nesta conversa é dúvida, e dúvida vira pergunta:

- Não deduza, não complete lacunas com o "mais provável" e não use exemplos deste arquivo como se fossem dados da pessoa.
- Se o CV for ambíguo (data, cargo, tecnologia, nível, idioma), pergunte antes de gravar ou de usar.
- Se uma resposta da pessoa deixar margem para duas leituras, confirme qual é.
- Prefira uma pergunta a mais do que um dado errado. Agrupe as dúvidas (até 4 por vez, múltipla escolha quando houver a ferramenta) para não cansar a pessoa.

## Passo 1: ler e diagnosticar

Leia o CV inteiro. Se vierem duas versões (ex.: português e inglês), compare as duas.

Avalie cada item abaixo como OK, Ajustar ou Problema, com uma frase de motivo:

1. **Leitura por sistemas de recrutamento (ATS)**: texto selecionável (não imagem), sem tabelas ou colunas que embaralham a leitura, títulos de seção comuns (Experiência, Formação, Competências), datas em formato consistente.
2. **Topo**: nome, cidade e país, e-mail, LinkedIn; cargo-alvo claro logo abaixo do nome; resumo de 2 a 4 linhas que diga quem é, nível, especialidade e o que procura.
3. **Experiências**: ordem do mais recente para o mais antigo; para cada uma, empresa, cargo, período e local/remoto; 3 a 6 tópicos começando com verbo de ação; resultados com números quando existirem (tempo, volume, %, tamanho de time).
4. **Palavras-chave**: as tecnologias e competências dos cargos-alvo aparecem escritas como as vagas escrevem (ex.: ".NET 8", "ASP.NET Core", "PostgreSQL").
5. **Coerência**: datas sem buracos inexplicados ou sobreposições estranhas; mesmo cargo e datas nas duas versões de idioma; tecnologias do resumo aparecem nas experiências.
6. **Tamanho**: 1 a 2 páginas para a maioria; experiências antigas e pouco relevantes podem ser resumidas em uma linha.
7. **Idioma**: ortografia e gramática; na versão em inglês, termos naturais (evitar traduções literais como "analyst of systems").
8. **Riscos**: dados que não precisam estar lá (CPF, RG, estado civil, foto, endereço completo, idade) em CVs para vagas internacionais ou remotas.
9. **Liderança e impacto**: se a pessoa liderou, mentorou, revisou código ou coordenou, isso está visível e com o tamanho do time.

## Passo 2: mostrar o diagnóstico

Entregue uma tabela curta (item, avaliação, motivo) e, abaixo, as **5 melhorias de maior impacto**, cada uma com o trecho atual e a sugestão reescrita.

Para melhorias que dependem de dados que você não tem (números, tamanho de time, resultado), **pergunte** em vez de inventar: "Quantas pessoas tinha o time que você coordenou?". Use a ferramenta de perguntas de múltipla escolha quando houver, com até 4 perguntas por vez.

## Passo 3: versão revisada (se a pessoa quiser)

- Pergunte o formato: o mesmo do original (Word ou PDF) ou um documento editável.
- Mantenha o layout simples e legível por ATS.
- Se ela pedir tradução, traduza adaptando termos ao mercado de destino e confirme cargos com nome local diferente.
- Liste no fim o que mudou, em tópicos.

## Adaptar para uma vaga específica

Se a pessoa trouxer uma vaga: compare requisitos da vaga com o CV, aponte o que já atende, o que atende mas não está escrito (e sugira onde escrever) e o que falta de verdade. Nunca acrescente um requisito que ela não tem.
