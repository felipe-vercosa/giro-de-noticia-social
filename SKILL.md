---
name: GiroDeNoticiaSocial
description: Gera e envia automaticamente o resumo semanal de social media B2D iFood via Slack. Use quando a task semanal de quarta for disparada, quando alguém pedir o Giro de Notícia Social, o resumo semanal de performance social, ou o update semanal de social. A mensagem vai para o canal #GiroDeNoticias-Social com menção a @felipe.vercosa para revisão antes dos canais do time.
---

# GiroDeNoticiaSocial

Skill executada toda quarta-feira às 13h00 (BRT). Lê o relatório semanal de social do iFood B2D, busca os top 3 conteúdos de maior engajamento/alcance do squad de influencers (lido dinamicamente da planilha de cadastro), e envia um resumo executivo via Slack com insights, FCAs e ideias para @ifoodparaentregadores.

## Fonte de Dados do Relatório

Apresentação Google Slides — Social Performance Weekly Report B2D:
- **Presentation ID:** `1F5H6BNoqRmNGSnA3vYEXfy3Ozh_rGW51epq-oHnl6QI`
- **Slides a ler:** todos os slides visíveis (slides com `isSkipped: true` são ignorados)

---

## Passo 1 — Ler o relatório semanal

1. Chame `GoogleWorkspace_get_presentation` com o Presentation ID `1F5H6BNoqRmNGSnA3vYEXfy3Ozh_rGW51epq-oHnl6QI` para obter a lista completa de slides.

2. **Filtrar apenas slides visíveis:** Para cada slide retornado, verifique o campo `slideProperties.isSkipped`. Descarte qualquer slide onde `isSkipped == true`. Trabalhe apenas com slides onde `isSkipped` é `false` ou o campo está ausente (ausente = visível).

3. Para **todos os slides visíveis**, chame `GoogleWorkspace_get_page` com o `page_object_id` correspondente e colete todo o texto extraído.

4. Extraia as métricas normalmente: impressões, saudabilidade, negatividade, aderência, engajamento, insights textuais e performance por creator.

   Métricas a identificar e organizar:
   - Impressões totais e % de atingimento da meta
   - Saudabilidade (% positivo + neutro) e variação vs. semana anterior
   - % de Negativos e variação vs. semana anterior
   - Aderência (%) e Engajamento (%)
   - Destaques de campanha (Copa, MDEM, Domingão do Huck, etc.)
   - Frases de insight presentes nos slides (são análises textuais que acompanham os números)
   - Performance dos creators do squad: impressões, engajamento, saudabilidade por creator

---

## Passo 2 — Identificar Top 3 Positivos e Top 3 Pontos de Atenção

Com base nos dados extraídos, selecione os destaques mais relevantes.

**Critérios para Positivos 🟢:**
- Metas de impressões, saudabilidade ou aderência superadas
- Crescimento expressivo de indicadores vs. semana anterior
- Creators ou campanhas com performance acima da média
- Engajamento qualificado ou aumento de conversa positiva

**Critérios para Pontos de Atenção 🔴:**
- Indicadores abaixo da meta
- Quedas expressivas de saudabilidade ou impressões
- Negatividade elevada ou picos de ruído reputacional
- Temas de reclamação recorrente (ex: regionalização, suporte, reconhecimento facial)

Seja preciso: inclua sempre percentuais, volumes e variações quando disponíveis.

---

## Passo 3 — "O que o nosso squad de influencers está fazendo por aí?"

### 3a — Ler o squad dinamicamente da planilha

1. Use `GoogleWorkspace_get_drive_file_content` com `file_id` = `1iQhLs4D_cFImkuFdFoDlLBa1Yp1nLadI` para ler a planilha de cadastro.
2. Extraia todos os usernames da coluna C da aba **"dados pessoais"** — valores que começam com `@`.
3. Use essa lista como o squad ativo para as buscas abaixo.

**Fallback** (use somente se a leitura da planilha falhar):
- @jhowjhow__motos
- @wallacefelipe___
- @allanpattrick_
- @ruanjuliet
- @mileneefe
- @reidoatalho
- @phablo_motoboy
- @thaisdabiz

### 3b — Buscar conteúdos da semana

Para cada influencer do squad (lido da planilha), faça uma busca via `web_search` pelo conteúdo mais recente e de maior engajamento/alcance da semana. Use queries como:
- `[username sem @] tiktok instagram reels semana engajamento`
- `[username sem @] entregador ifood conteúdo viral`

### 3c — Selecionar e ranquear o TOP 3

Colete os resultados de todos os influencers e **ranqueie pelo maior engajamento e alcance estimados** (visualizações, curtidas, compartilhamentos mencionados nos resultados).

- Selecione o **TOP 3 conteúdos** — podendo ser de creators diferentes.
- Máximo de **1 conteúdo por creator** no TOP 3.
- Se um creator não tiver conteúdo identificado na semana, ele não entra no top 3.

Para cada conteúdo do TOP 3, inclua:
- Username do creator
- Plataforma (TikTok, Instagram, Kwai, etc.)
- Descrição do conteúdo
- Métricas de engajamento/alcance identificadas
- **Insight viral:** o que tornou esse conteúdo relevante e como isso pode ser replicado ou adaptado pelo perfil @ifoodparaentregadores

Ao final do TOP 3, adicione um bloco **"💡 Ideias para @ifoodparaentregadores"** com 2 a 3 sugestões práticas de formatos ou temas inspirados nos conteúdos do squad para aplicar na conta oficial.

Se nenhum conteúdo for encontrado para um creator: registre "📌 Sem conteúdo identificado esta semana — verificar perfil diretamente."

---

## Passo 4 — Montar a mensagem Slack

Use o template abaixo. Linguagem: direta, executiva, orientada a dados — briefing para liderança.

```
*🗞️ Giro de Notícia Social — Semana [N] | [Mês] [Ano]*

*📊 Insights da Semana*

*Positivos*
🟢 [Insight positivo 1 com número]
🟢 [Insight positivo 2 com número]
🟢 [Insight positivo 3 com número]

*Pontos de Atenção*
🔴 [Ponto de atenção 1 com número]
🔴 [Ponto de atenção 2 com número]
🔴 [Ponto de atenção 3 com número]

📋 *FCAs*

*FCA 1*
*Follow-up:* [indicador ou situação com dado concreto do relatório]
*Commitment:* [comprometimento da equipe de social]
*Action:* [ação concreta em redes sociais com prazo ou frequência]

*FCA 2* _(se aplicável)_
*Follow-up:* [segundo ponto de atenção relevante]
*Commitment:* [comprometimento correspondente]
*Action:* [ação concreta com prazo ou frequência]

---

*🎬 O que o nosso squad de influencers está fazendo por aí?*
_Top 3 conteúdos com maior engajamento e alcance da semana:_

- @[creator] — [plataforma]: [descrição] | [métricas]
💡 *Insight viral:* [o que funcionou e como replicar para @ifoodparaentregadores]

- @[creator] — [plataforma]: [descrição] | [métricas]
💡 *Insight viral:* [o que funcionou e como replicar para @ifoodparaentregadores]

- @[creator] — [plataforma]: [descrição] | [métricas]
💡 *Insight viral:* [o que funcionou e como replicar para @ifoodparaentregadores]

*💡 Ideias para @ifoodparaentregadores*
→ [Ideia 1 baseada nos conteúdos do squad]
→ [Ideia 2 baseada nos conteúdos do squad]
→ [Ideia 3 baseada nos conteúdos do squad]
```

### FCAs — Critérios de elaboração

Com base nos Pontos de Atenção identificados, elabore **até 2 FCAs** — o mais crítico obrigatório, e um segundo se houver outro ponto relevante que justifique ação imediata. Cada FCA segue a estrutura:

```
📋 *FCAs*

*FCA 1*
*Follow-up:* [indicador ou situação com dado concreto do relatório]
*Commitment:* [comprometimento da equipe de social]
*Action:* [ação concreta em redes sociais com prazo ou frequência]

*FCA 2* _(se aplicável)_
*Follow-up:* [segundo ponto de atenção relevante]
*Commitment:* [comprometimento correspondente]
*Action:* [ação concreta com prazo ou frequência]
```

Critérios para os FCAs (mantidos):
- Orientados a ação real nas redes sociais
- Específicos, mensuráveis e aplicáveis pela equipe de social media B2D
- Nunca genéricos — sempre com relação direta aos pontos de atenção da semana
- Linguagem executiva, direta, no padrão iFood de gestão
- O segundo FCA só aparece se houver um segundo ponto de atenção que justifique

---

## Passo 5 — Enviar para revisão no canal #GiroDeNoticias-Social

Envie a mensagem para o canal #GiroDeNoticias-Social com menção a @felipe.vercosa para revisão antes dos canais do time.

Use `Ifood-SlackMcp_slack_send_message` com:
- `channel_id`: `C0BD19PK9UL` (canal #GiroDeNoticias-Social)
- `message`:

```
<@U097C7RBLFL> o Giro de Notícia Social está pronto para revisão 👇

[mensagem completa do Giro montada no Passo 4]

---
📬 *Revise o relatório acima e responda "aprovar" para envio aos canais #time_social_influ_b2b_b2d e #time-mkt-urbano.*
```

**Regra:** o Giro NÃO é enviado automaticamente para os outros canais. Apenas após aprovação explícita de Felipe Verçosa.

---

## Passo 6 — Envio aos canais do time (somente após aprovação)

**Este passo só é executado quando Felipe Verçosa responder "aprovar" no canal #GiroDeNoticias-Social.**

Quando aprovado, envie a mensagem completa do Giro (sem a linha de revisão e SEM menção a @felipe.vercosa) para os dois canais abaixo, em sequência:

1. `Ifood-SlackMcp_slack_send_message` com `channel_id`: `C0A2N2Y13U0` (#time_social_influ_b2b_b2d)
2. `Ifood-SlackMcp_slack_send_message` com `channel_id`: `C07RBMVPBE2` (#time-mkt-urbano)

Nesses dois canais: sem menção a @felipe.vercosa, apenas a mensagem limpa do Giro.

---

## Regras importantes

- Dados de impressões, saudabilidade, aderência e engajamento devem vir **sempre do relatório** — nunca inventados.
- Squad: sempre lido da planilha `1iQhLs4D_cFImkuFdFoDlLBa1Yp1nLadI`, aba "dados pessoais", coluna C. Usar lista de fallback apenas se a leitura falhar.
- TOP 3 de influencers: ranqueado por engajamento/alcance — não é mais 1 por creator obrigatório. Máximo 1 conteúdo por creator.
- FCAs: o FCA 1 é sempre baseado no ponto de atenção mais crítico — nunca genérico. O FCA 2 só aparece se houver um segundo ponto relevante que justifique ação imediata.
- Ideias para @ifoodparaentregadores: sempre derivadas dos conteúdos reais encontrados no TOP 3.
- Se nenhum slide visível tiver dados suficientes (relatório ainda não atualizado), sinalize na mensagem: "⚠️ Relatório ainda não atualizado para esta semana."
- O Giro é sempre enviado primeiro ao canal `#GiroDeNoticias-Social` (C0BD19PK9UL) com menção `<@U097C7RBLFL>` para revisão.
- O envio aos canais `#time_social_influ_b2b_b2d` (C0A2N2Y13U0) e `#time-mkt-urbano` (C07RBMVPBE2) só ocorre após Felipe Verçosa responder "aprovar" — nunca de forma automática.
- Nos canais do time (#time_social_influ_b2b_b2d e #time-mkt-urbano), a mensagem vai SEM menção a @felipe.vercosa.
- Slides ocultos (`isSkipped: true`) são sempre ignorados — todos os slides visíveis são lidos.
