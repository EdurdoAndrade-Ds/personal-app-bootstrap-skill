---
name: app-architect
description: Decide tecnologia, banco e rotas de um app a partir do docs/app/recon.md e registra as decisões. Use quando o usuário pedir para escolher a stack, desenhar o banco, planejar a API ou a arquitetura, ou depois do app-recon. Grava docs/app/arquitetura.md.
---

# App Architect

Lê `docs/app/recon.md`. Se não existir, sugira `/app-recon` antes; em projeto já existente, leia o código no lugar dele.

## 1. Decisões de tecnologia

Padrão (troque só com motivo): Next.js ou Vite + React com TypeScript, Tailwind, Supabase (Postgres, Auth, Storage), Vercel no front, Render no back só se o app precisar de servidor próprio. Se o usuário já tem uma stack, use a dele.

**Mostre a sugestão e espere o usuário escolher antes de gravar.** Cada escolha vira uma linha com o porquê e a alternativa. Separe o que se usa **agora** do que se pretende usar **depois**, com o gatilho que justifica a mudança. Um banco só, sem microsserviços.

## 2. Banco

Migration SQL em `supabase/migrations/`: chave `uuid`, `created_at`, dono (`user_id`/`org_id`), regra de `on delete` decidida, índice em toda chave estrangeira e campo filtrado, `timestamptz` em UTC, dinheiro em centavos, **RLS com policies** em toda tabela.

## 3. Rotas e riscos

Uma linha por rota ou server action: `método caminho | o que faz | quem pode | fluxo`. Anote só os riscos que se aplicam: fuso, corrida, webhook duplicado, limite de arquivo, e-mail, exclusão de dados.

## 4. Ordem de construção

1. Fatia vertical: o fluxo principal de ponta a ponta, feio mas funcionando
2. Features obrigatórias
3. Importantes, depois opcionais

Uma tela está pronta quando tem todos os estados, funciona em celular e desktop, navega por teclado, sem erro no console, e a feature está marcada no `recon.md`.

## Entrega

Salve em `docs/app/arquitetura.md` pelo modelo [arquitetura-template.md](arquitetura-template.md). Resuma a stack em uma linha e as 3 partes de maior risco. Próxima etapa: `/app-preview`. Comunicação em pt-BR, direta.
