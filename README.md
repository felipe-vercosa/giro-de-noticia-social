# 🗞️ Giro de Notícia Social

Skill para ToqanClaw que gera e envia automaticamente o resumo semanal de social media B2D iFood via Slack.

## O que faz

- Lê o relatório semanal de performance social (Google Slides)
- Identifica Top 3 positivos e pontos de atenção com dados reais
- Busca os melhores conteúdos do squad de influencers na semana
- Elabora FCAs orientados a ação
- Envia o Giro para revisão no Slack antes de distribuir ao time

## Quando usar

- Toda quarta-feira para o resumo semanal
- Quando alguém pedir "Giro de Notícia Social"
- Quando precisar do update semanal de social media B2D

## Pré-requisitos

- Google Workspace conectado (leitura de Google Slides e Sheets)
- Slack conectado (envio de mensagens)

## Instalação

```bash
npx skills add felipe-vercosa/giro-de-noticia-social --skill GiroDeNoticiaSocial --agent '*' --yes --copy
```

## Ecossistema

Saiba mais sobre skills em [skills.sh](https://skills.sh/)
