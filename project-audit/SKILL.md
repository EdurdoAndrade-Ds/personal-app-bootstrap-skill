---
name: project-audit
description: Audita um projeto existente e aponta o que falta no setup — CI/CD, backup, observabilidade, segurança, documentação, ambientes. Use quando o usuário pedir para analisar/auditar/revisar o setup ou infraestrutura de um projeto existente, ou perguntar "o que falta no meu projeto".
---

# Project Audit

Você está auditando um projeto existente para encontrar gaps de infraestrutura, qualidade e operação. O objetivo **não** é implementar nada de cara — é entregar um diagnóstico claro para o usuário decidir.

## 1. Como obter o que analisar — o usuário escolhe

1. Ele aponta o repo/pasta e você lê tudo (default, mais completo)
2. Ele descreve o que já tem e você analisa só isso
3. Ele escolhe itens específicos da checklist para você verificar

## 2. Checklist de auditoria

### Qualidade e CI/CD
- [ ] Workflow de CI existe (`.github/workflows/`)? Roda lint + typecheck + testes + build?
- [ ] Branch protection na main exigindo CI verde?
- [ ] SonarCloud ou análise estática equivalente?
- [ ] Testes E2E de fumaça (mesmo que 1)?
- [ ] Dependabot habilitado?
- [ ] Secret scanning / push protection?

### Operação e observabilidade
- [ ] Captura de erros em produção (Sentry ou similar)? Sem isso, bugs só aparecem quando usuário reclama
- [ ] Monitoramento de uptime com alerta (UptimeRobot ou similar)?
- [ ] Backup automatizado do banco? **Supabase Free não tem backup — se não há dump agendado, é gap crítico**
- [ ] Rollback documentado?
- [ ] Endpoint `/health` no backend?

### Segurança
- [ ] Secrets commitados no repo ou no histórico? (procurar por padrões de chave — se achar, gap crítico com rotação obrigatória)
- [ ] `.env.example` commitado e `.env.local` no `.gitignore`?
- [ ] RLS habilitado nas tabelas do Supabase?
- [ ] CORS restrito ao domínio do front?
- [ ] Secret key (ou `service_role` legada) fora do front?
- [ ] Ainda usa as chaves legadas `anon`/`service_role`? Migrar para publishable/secret

### Free tier — armadilhas específicas
- [ ] Usa Postgres do Render? **No free, expira em 30 dias — crítico, migrar para Supabase**
- [ ] Render free dormindo sem keep-alive e front sem tratamento de cold start?
- [ ] Supabase free sem uso há dias — risco de pausa por inatividade?
- [ ] Tamanho do banco perto dos 500 MB?
- [ ] Vercel Hobby sendo usado para algo comercial? (violação de ToS — flagrar)

### Documentação e onboarding
- [ ] README com URLs dos serviços, env vars, como rodar local?
- [ ] Convenções do usuário (`STATUS.md`, `PENDENCIAS.md`, changelog) existem/estão atualizadas?
- [ ] Se tem mais gente no projeto: seção "como contribuir"?

## 3. Entrega

Apresentar o resultado como **tabela**:

| item | status (ok / faltando / parcial) | impacto | esforço para corrigir |
|---|---|---|---|

- Ordenar por impacto: críticos primeiro (perda de dados, secrets vazados, banco expirando), depois operação (sem backup, sem monitoramento), depois qualidade
- **O usuário escolhe o que quer adotar** — não sair implementando tudo. Depois da escolha, montar plano só com os itens escolhidos, em ordem de impacto
- Para os itens escolhidos que envolvem CI/backup/observabilidade, aplicar conforme a skill `production-readiness` se estiver disponível

## Regras

- Não implementar nada antes do usuário escolher — a entrega da auditoria é o diagnóstico
- Nunca expor valores de secrets encontrados — reportar apenas o tipo e a localização
- Comunicação em pt-BR, direta
