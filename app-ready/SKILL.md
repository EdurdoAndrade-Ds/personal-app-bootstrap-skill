---
name: app-ready
description: Deixa um projeto pronto para produção de verdade — CI/CD, qualidade, segurança, observabilidade, backup e guarda de limites free tier. Use quando o usuário pedir para adicionar CI, testes, monitoramento, backup, Sentry, ou "deixar o projeto sério/robusto/pronto para produção", mesmo fora de um bootstrap de projeto novo.
---

# App Ready

Você está levando um projeto a um estado robusto de produção. Tudo aqui é free tier. Aplique os blocos abaixo conforme o que o projeto já tiver — verifique o que existe antes de criar qualquer coisa e não duplique.

## 1. CI/CD (GitHub Actions, free em repos públicos; minutos grátis em privados)

- Workflow mínimo em `.github/workflows/ci.yml`: lint + typecheck + testes + build, rodando em push e PR
- **Nada sobe para produção sem CI verde** — o CI sozinho não bloqueia o deploy automático por push. Proteger a `main` (merge só via PR com CI verde) e, no Render, configurar o auto-deploy para esperar os checks passarem. Se o plano não permitir proteger a branch, avisar o usuário que o código sobe mesmo com CI vermelho
- **SonarCloud (SonarQube Cloud):** free para repos públicos sem limite e para privados até 50 mil linhas — conectar o repo e adicionar o scan no workflow. Acima disso, mencionar o plano pago em vez de assumir
- **Playwright E2E:** um teste mínimo ("app abre e faz login/renderiza a home") rodando no CI contra o preview ou build local. Não montar suíte completa — 1 a 3 testes de fumaça já pegam a maioria dos desastres
- **Branch protection na main** (free em repos públicos; em privados free o GitHub limita — verificar e informar): exigir CI verde antes de merge
- **Dependabot:** habilitar `dependabot.yml` com updates semanais de npm/pip + security alerts nativos do GitHub
- **Secret scanning + push protection** do GitHub (free em repos públicos): habilitar para barrar commit acidental de chave

## 2. Observabilidade de erros — Sentry free (5k erros/mês)

- Integrar SDK no front (e no back, se houver) com alerta por email
- `SENTRY_DSN` vai nas env vars das plataformas; sem isso o usuário só descobre bug de produção se alguém reclamar

## 3. Backup do banco (essencial no Supabase Free, que não tem backup automático)

- GitHub Actions agendado (cron semanal) rodando `supabase db dump` (roles, schema e dados) ou `pg_dump`
- Connection string: **Session pooler (porta 5432)** guardada em GitHub Secrets (os runners são IPv4; a conexão direta é IPv6)
- **Criptografar o dump** (ex: `gpg`, senha em secret) e guardar **fora do projeto Supabase** (repo privado separado ou outro storage). Nunca commitar dump em repo público
- O dump do banco não inclui os arquivos do Storage: copiar à parte se o app tiver uploads
- Testar a restauração pelo menos uma vez
- Apresentar isso como parte do plano, não opcional escondido

## 4. Rollback documentado

- Vercel e Render têm rollback instantâneo pelo dashboard (aba Deployments → promote de deploy anterior)
- Rollback de banco depende do backup do passo 3 — documentar os dois caminhos no README

## 5. Guarda de limites free tier

- **Supabase Free:** pausa após ~1 semana de inatividade; sem backup; limite de 500 MB de banco
- **Render Free:** dorme após 15 min sem tráfego (cold start 30-60s); **o Postgres do Render free expira em 30 dias — nunca usar, banco é sempre Supabase**; sem domínio customizado
- **Vercel Hobby:** uso pessoal não-comercial apenas
- **Keep-alive, somente se algum serviço estiver no free:** cron-job.org free pingando `/health` do Render a cada 10 min e/ou query leve no Supabase 1x/dia. As 750h grátis do Render valem para o **workspace inteiro**: só um serviço cabe acordado o mês todo. Com mais de um, pingar apenas o essencial ou só em horário de uso. UptimeRobot free como monitoramento com alerta por email se algo cair
- **Guarda de tamanho do banco:** incluir no workflow agendado do backup uma query `pg_database_size` que falha/alerta se passar de ~400 MB (80% dos 500 MB do Supabase Free) — nenhum desses serviços avisa antes de estourar o limite

## 6. Armadilhas a verificar sempre

- Secrets commitados no histórico (procurar por padrões de chave; se achar, orientar rotação + limpeza de histórico)
- RLS desabilitado em tabelas do Supabase
- CORS aberto demais (`*`) no backend
- Falta de endpoint `/health` no backend

## 7. Checagem antes do deploy

Antes de publicar em produção, rode e mostre o resultado. Qualquer falha para o deploy:

- lint, typecheck, testes e build passam
- features obrigatórias do `docs/app/recon.md` (se existir) marcadas como feitas
- nenhum secret no repo; env vars de produção batem com o `.env.example`
- RLS ligado, CORS restrito, rollback documentado

## Regras

- Verificar o que já existe antes de implementar — completar o que falta, nunca duplicar
- Nunca colocar secrets em plaintext no repo — env vars nas plataformas + `.env.local` no `.gitignore`
- Apresentar o plano antes de executar passos com efeito externo
- Comunicação em pt-BR, direta
