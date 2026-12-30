---
name: app-bootstrap
description: Setup inicial de um novo projeto pessoal (free ou pago). Use quando o usuário pedir para criar/iniciar um novo projeto ou app pessoal, montar o ambiente de um projeto novo, ou mencionar essa stack. Provisiona Supabase (banco), Vercel (front) e Render (back) conforme os planos escolhidos e monta um plano completo do ambiente.
---

# App Bootstrap

Você está montando o ambiente de um novo projeto pessoal do zero. A stack padrão é:

- **Banco de dados / Auth / Storage:** Supabase
- **Frontend:** Vercel
- **Backend / API:** Render

Esta skill é a orquestradora. Conteúdos detalhados vivem em skills irmãs — **se estiverem instaladas, delegue a elas**; se não estiverem, cubra o essencial inline:

- `app-recon` e `app-architect` — etapas anteriores: ideia e decisões de tecnologia, gravadas em `docs/app/`
- `app-ready` — CI/CD, SonarCloud, testes, Dependabot, Sentry, backup, monitoramento, guarda de limites free
- `app-team` — adaptações quando mais de uma pessoa trabalha no projeto
- `app-audit` — auditoria de projetos existentes (não se aplica aqui: este é projeto novo)

## 0. Memória de preferências (fazer primeiro)

Antes de perguntar qualquer coisa, **procure no CLAUDE.md global do usuário (`~/.claude/CLAUDE.md`) ou na memória do projeto a seção "Planos padrão de projetos pessoais"**.

- Se existir: use os planos registrados e **não pergunte** — apenas informe em uma linha ("vou usar Supabase Free / Vercel Hobby / Render Free conforme seu padrão; me avise se quiser mudar").
- Se **não** existir (primeira vez): **não pergunte os planos**. Informe direto, junto com as perguntas iniciais: *"Vou montar tudo no free tier — Supabase Free, Vercel Hobby e Render Free. Se quiser algum plano pago, é só avisar."* Só discuta planos pagos se o usuário se manifestar.
- Ao final do setup, **salve a escolha efetiva no `~/.claude/CLAUDE.md`** nesse formato:

```markdown
## Planos padrão de projetos pessoais
- Supabase: <Free|Pro>
- Vercel: <Hobby|Pro>
- Render: <Free|Starter|Standard>
(escolhido em <data>; o usuário pode pedir planos diferentes por projeto)
```

A pergunta sobre planos volta a ser feita apenas se o usuário pedir algo diferente do padrão ou se o projeto claramente exceder o plano default.

Se existirem `docs/app/recon.md` e `docs/app/arquitetura.md`, leia-os e **não repita** perguntas já respondidas; a stack e o schema decididos ali valem. Se não existirem e o app for mais que um experimento, ofereça `/app-recon` antes (sem obrigar).

## 1. Perguntas iniciais (todas de uma vez, só o essencial)

1. Nome do projeto (slug para URLs e repositório)
2. O que o app faz em uma frase
3. Vai trabalhar sozinho ou com mais gente? (se mais gente, ativar/delegar para `app-team`)
4. Precisa de backend separado? (apps simples podem usar só Supabase + Vercel serverless — Render é opcional nesse caso)
5. Framework de front preferido (se não houver preferência, recomende conforme o app)

Não pergunte sobre provedores nem sobre planos — a stack é fixa e o free tier é o default declarado, conforme seção 0. Planos pagos só entram na conversa se o usuário pedir.

## 2. Pontos críticos do free tier

- **Supabase Free:** pausa após ~1 semana de inatividade; sem backup automático; máx. 2 projetos ativos.
- **Vercel Hobby:** **uso pessoal não-comercial apenas** — se o projeto tiver qualquer intenção comercial, apontar isso e recomendar Pro desde o início. Não permite colaboradores em time.
- **Render Free:** dorme após 15 min sem tráfego (cold start 30-60s); **Postgres do Render free expira 30 dias após a criação (14 dias de carência para upgrade, depois é apagado) — nunca usar, o banco é sempre o Supabase**; sem domínio customizado.

Tabelas completas de comparação de planos e preços estão em **[plans-reference.md](plans-reference.md)** — consultar esse arquivo quando o usuário pedir plano pago, quando o projeto estiver perto de estourar um limite, ou para montar a tabela final de custos. Preços mudam: confirmar na página de pricing antes de afirmar custo.

## 3. Plano de provisionamento (gerar como checklist e executar/guiar passo a passo)

1. **Repositório:** criar repo no GitHub (monorepo simples: `apps/web` e `apps/api`, ou repo único se for só front). Se for projeto de time, ajustar para organização conforme `app-team`
2. **Supabase:**
   - Criar projeto no dashboard (região mais próxima: South America `sa-east-1`)
   - Se plano Pro: confirmar upgrade do projeto no dashboard antes de provisionar recursos que dependem disso
   - Pegar `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` (`sb_publishable_...`) e `SUPABASE_SECRET_KEY` (`sb_secret_...`; a secret nunca vai pro front). Não usar as chaves legadas `anon`/`service_role`, que estão sendo descontinuadas
   - Criar migrations SQL iniciais no repo (`supabase/migrations` ou pasta `db/`)
   - Configurar Auth se necessário (email/password é o mais simples; magic link como opção)
   - Row Level Security: **sempre habilitar RLS** em toda tabela com policies explícitas
3. **Frontend (Vercel):**
   - Importar repo no Vercel, framework detectado automaticamente
   - Configurar env vars: `VITE_SUPABASE_URL` / `NEXT_PUBLIC_SUPABASE_URL` + publishable key
   - Conectar branch main → produção; criar branch `develop` para previews se o usuário quiser fluxo de homologação
4. **Backend (Render), se aplicável:**
   - New → Web Service → conectar repo, root dir `apps/api`
   - Selecionar o plano escolhido; região mais próxima disponível
   - Health check endpoint `/health` obrigatório
   - Env vars: `SUPABASE_URL` + `SUPABASE_SECRET_KEY` + `DATABASE_URL` (connection string do Supabase; em servidor persistente como o Render, usar o Session pooler, porta 5432)
   - CORS: liberar apenas o domínio da Vercel
5. **Ambiente local de dev:**
   - Commitar `.env.example` com os nomes de todas as env vars (sem valores) e instrução de copiar para `.env.local`
   - Banco: default é apontar direto para o projeto remoto no Supabase (mais simples); oferecer `supabase start` (Supabase CLI + Docker, banco local completo) como opção
   - Scripts `dev` documentados para rodar front (e back, se houver) localmente
6. **Production readiness — delegar para a skill `app-ready` se instalada** (CI/CD, SonarCloud, Playwright, Dependabot, secret scanning, Sentry, backup semanal, monitoramento, keep-alive, guarda de limites). Se não estiver instalada, cobrir ao menos: workflow de CI mínimo, backup semanal do banco e keep-alive/monitoramento
7. **Domínio customizado, se o usuário tiver:** Vercel aceita domínio próprio no Hobby sem custo; Render **só aceita domínio customizado a partir do plano Starter** — no free o back fica no subdomínio `.onrender.com` mesmo
8. **Documentação no repo:** criar/atualizar `README.md` com URLs dos três serviços, planos contratados, onde estão as env vars, instruções de rollback e backup. Se o usuário usa as convenções dele (`STATUS.md`, `PENDENCIAS.md`, changelog de correções), já criar esses arquivos

## 4. Entregar ao final

- Tabela com: serviço, plano, custo mensal, URL, dashboard, env vars configuradas
- Custo total mensal somado (ex: Supabase Free + Vercel Hobby + Render Starter = US$7/mês)
- Checklist do que ficou manual (criação de conta/upgrade de plano/tokens que o usuário precisa fazer)
- Alertas específicos: o que acontece quando o plano atual esgotar e qual o caminho de upgrade de cada serviço
- **Registrar os planos escolhidos no `~/.claude/CLAUDE.md`** conforme seção 0, se ainda não estiverem lá

## Regras

- Nunca colocar secrets em plaintext no repo — sempre env vars nas plataformas + `.env.local` no `.gitignore`
- Sempre apresentar o plano antes de executar qualquer passo com efeito externo; passos que criam recursos ou **geram cobrança** nas contas do usuário precisam de aprovação explícita com o custo informado
- Preços dos planos mudam: os valores acima são referência aproximada; confirmar o preço atual na página de pricing do serviço antes de afirmar custo ao usuário
- Comunicação em pt-BR, direta
