---
name: app-build
description: Constrói o app a partir do que foi consolidado em docs/app/ (recon, arquitetura e telas aprovadas) e publica no GitHub e na Vercel. Use quando o usuário pedir para rodar o build, construir o app de verdade ou subir o app depois do preview.
---

# App Build

Começa lendo `docs/app/recon.md`, `docs/app/arquitetura.md` e `docs/app/preview.md`. Se faltar um, ou houver tela não aprovada, avise e sugira a etapa que falta.

## 1. Ambiente

Se Supabase, Vercel ou o repositório ainda não existirem, siga o `app-bootstrap`, sem repetir o que os documentos já respondem. Não conecte o deploy automático antes da seção 3.

## 2. Construir

- Ordem do `arquitetura.md`: fatia vertical primeiro, depois as features obrigatórias
- Troque os dados falsos pelos reais sem mudar o desenho aprovado das telas
- Marque as features feitas no `recon.md`
- Se precisar mudar uma tela aprovada, mostre e pergunte antes

## 3. Subir

1. Rode a checagem antes do deploy do `app-ready`; falhou, não sobe
2. Mostre o app rodando localmente com dados reais e pergunte se pode subir
3. Só com o "ok": push para o GitHub e deploy
4. Abra a URL publicada, teste o fluxo principal e informe o resultado

Comunicação em pt-BR, direta.
