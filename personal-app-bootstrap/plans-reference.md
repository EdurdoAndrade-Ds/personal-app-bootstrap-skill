# Referência de planos — Supabase, Vercel, Render

Consultar este arquivo apenas quando o usuário pedir plano pago, quando o projeto estiver perto de estourar um limite do free tier, ou para montar a tabela final de custos. Preços são referência aproximada — confirmar na página de pricing antes de afirmar custo.

## Supabase

| | Free | Pro (~US$25/mês) |
|---|---|---|
| Banco | 500 MB | 8 GB inclusos |
| Storage | 1 GB | 100 GB |
| Bandwidth | 5 GB/mês | 250 GB/mês |
| Pausa por inatividade | **Sim, ~1 semana** | Não |
| Backups | dump manual | diários, 7 dias retenção |
| Projetos | 2 ativos | ilimitados (compute cobrado por projeto) |

- Free: planejar keep-alive (cron batendo em health) se o app for de uso contínuo.
- Pro: os US$25 são **por organização** e incluem US$10 de compute (1 projeto Micro). Cada projeto adicional soma cerca de US$10/mês — e todos os projetos da org ficam no Pro.

## Vercel

| | Hobby (grátis) | Pro (~US$20/mês/user) |
|---|---|---|
| Uso comercial | **Proibido** | Permitido |
| Bandwidth | 100 GB/mês | 1 TB/mês |
| Duração de função (Fluid compute) | 300s (padrão e máx) | 300s padrão, até 800s |
| Colaboradores | não | sim |
| Proteção/senha em previews | não | sim |

- **Regra crítica do Hobby: uso pessoal e não-comercial apenas.** Se o projeto tiver qualquer intenção comercial (monetizar, SaaS, uso em negócio), apontar isso e recomendar Pro desde o início.
- Serverless functions não servem para jobs longos — jobs pesados vão para o Render.

## Render

| | Free | Starter (~US$7/mês) | Standard (~US$25/mês) |
|---|---|---|---|
| Sleep por inatividade | **Sim, 15 min** (cold start 30-60s) | Não | Não |
| RAM | 512 MB | 512 MB | 2 GB |
| Horas/mês | 750h (por workspace, somando todos os serviços free) | ilimitado | ilimitado |
| CPU | compartilhada | compartilhada | dedicada |
| Domínio customizado | **não** | sim | sim |

- Free: o front deve tratar loading do primeiro request, ou usar ping externo para manter acordado.
- **Postgres do Render free expira 30 dias após a criação (14 dias de carência, depois é apagado) — nunca usar.** O banco é sempre o Supabase, em qualquer plano.
- Free não tem deploy de branch preview; pagos têm preview environments.

## Serviços auxiliares free usados no setup

| Serviço | Uso | Limite free |
|---|---|---|
| GitHub Actions | CI, backup agendado, E2E | ilimitado em repos públicos; ~2000 min/mês em privados |
| SonarCloud | análise estática | públicos sem limite; privados até 50 mil linhas |
| Dependabot | updates de dependência + alertas de vulnerabilidade | free, nativo do GitHub |
| Sentry | captura de erros de produção | 5k erros/mês |
| UptimeRobot | monitoramento/alerta | 50 monitores, check a cada 5 min |
| cron-job.org | keep-alive ping | free |
