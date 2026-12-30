---
name: app-preview
description: Monta as telas do app com dados falsos, roda localmente e ajusta com o usuário até ele aprovar. Use depois do app-architect, ou quando o usuário pedir para ver as telas, um protótipo ou um preview antes de publicar. Grava docs/app/preview.md.
---

# App Preview

Ordem: `app-recon` → `app-architect` → `app-preview` → `app-build`. Aqui nada vai para o GitHub, Vercel, Render ou Supabase.

Lê `docs/app/recon.md` e `docs/app/arquitetura.md`. Se faltar algum, sugira a etapa que o gera.

## 1. Montar as telas

- No próprio projeto, com a stack decidida, para o `app-build` reaproveitar
- Todas as telas do recon, com os estados vazio, carregando, preenchido e erro
- Dados falsos atrás de funções com a mesma assinatura que os dados reais terão
- Se houver skill de design instalada (ex: `frontend-design`), use

## 2. Mostrar e perguntar

Rode localmente e mostre no navegador, uma tela ou um fluxo por vez, também em largura de celular. Depois de cada um pergunte: **"Ficou bom ou quer ajustar algo?"** Ajuste e mostre de novo até o "ficou bom". Silêncio ou mudança de assunto não é aprovação.

## Entrega

Grave em `docs/app/preview.md` uma linha por tela: ID, aprovada (sim/não), ajustes pedidos. Com todas aprovadas, recomende: **abra uma conversa nova (`/clear`) e rode `/app-build`**. Comunicação em pt-BR, direta.
