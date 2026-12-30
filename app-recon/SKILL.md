---
name: app-recon
description: Entende a ideia de um app antes de criar qualquer coisa - escopo, telas, fluxos, lista de features e tamanho. Use quando o usuário trouxer uma ideia de app ou projeto, quiser planejar o que vai construir, ou antes do app-bootstrap em um projeto novo. Grava docs/app/recon.md.
---

# App Recon

Primeira etapa: `app-recon` → `app-architect` → `app-bootstrap` → `app-ready`. Não criar código nem recursos aqui.

## 1. Escopo

Pergunte de uma vez, ou proponha respostas e peça um "sim":

1. O que o app faz em uma frase
2. Para quem é (você, um nicho, um produto para vender)
3. O recorte: qual é o fluxo principal, aquele sem o qual o app não faz sentido
4. Web, mobile ou os dois

Se o usuário citar apps parecidos, use só fontes públicas (ajuda, preços, loja) como referência de funcionalidade; nunca copie código, marca ou textos.

## 2. Mapear

Preencha o modelo [recon-template.md](recon-template.md) e salve em `docs/app/recon.md`:

- Telas com ID fixo (S01, S02...) e seus estados (vazio, carregando, preenchido, erro)
- Fluxos (F01...) como sequência de telas, com os casos de borda
- Entidades de dados; marque o que é chute
- Features com prioridade: `obrigatória`, `importante`, `opcional`
- O que fica de fora, com o motivo
- Tamanho: P (fim de semana), M (semanas), G (meses), grande demais (cortar escopo), e as 3 partes mais difíceis

## Entrega

Resumo de até 5 linhas (fluxo principal, número de telas e fluxos, partes difíceis, o que ficou de fora) e a próxima etapa: `/app-architect`. Comunicação em pt-BR, direta.
