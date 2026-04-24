# DNA do Criador — Tulhones

> Núcleo da identidade pessoal e profissional do Tulhones.
> Fonte única de verdade pra qualquer IA, agente, brandbook ou projeto.

## Pra que serve

Este repositório é o **DNA base** que alimenta:

- Agentes de IA (Clara, e futuros — cada um puxa o que precisa daqui)
- Brandbooks e comunicação das marcas (Time Piranhas, APEX, ALOHA)
- Briefings de design, copy, vídeo, produto
- Onboarding de novos parceiros, freelancers, funcionários
- Qualquer prompt de IA que precise responder "como o Tulhones pensa/fala/decide"

**Regra de ouro:** se uma informação sobre o Tulhones precisa existir em mais de um lugar, ela vive aqui primeiro.

## Estrutura

| Arquivo | O que é |
|---------|---------|
| `IDENTITY.md` | Quem é o Tulhones (dados duros, essência em 1 parágrafo) |
| `ORIGIN.md` | Trajetória, histórico, o que o trouxe até aqui |
| `VOICE.md` | Tom, jeito de falar, bordões, o que nunca diz |
| `VALUES.md` | Princípios inegociáveis e filtros de decisão |
| `VISION.md` | Missão, visão de 1/3/10 anos, o "por quê" |
| `BUSINESSES.md` | Os 3 negócios e como se conectam |
| `BRAND.md` | Posicionamento de marca pessoal e estética |
| `AI-PROMPT.md` | Prompt pronto pra colar em qualquer IA (resumo executivo) |

## Como usar em outros projetos

1. **Leitura direta** — qualquer agente de IA lê `AI-PROMPT.md` e já entende o essencial
2. **Submódulo git** — em projetos que precisam do DNA completo, adicione este repo como submodule
3. **Cópia dirigida** — cole apenas o arquivo relevante (ex: `VOICE.md` num brief de copy)

## Quando atualizar

- Mudou um negócio, princípio, ou direção estratégica → atualize e comita
- Descobriu um bordão novo ou um "nunca faço isso" → `VOICE.md`
- Evolução de visão/propósito → `VISION.md`

**Commits frequentes, pequenos.** DNA é vivo.

## Migração pro repo dedicado

Quando sair desse workspace da Clara pro repo próprio `dna-do-criador`:

```bash
# No computador, criar repo novo e copiar:
cp -r dna-do-criador/* /caminho/novo-repo/
cd /caminho/novo-repo
git init && git add . && git commit -m "DNA inicial"
```

A Clara passa a referenciar esse repo como fonte externa de verdade.
