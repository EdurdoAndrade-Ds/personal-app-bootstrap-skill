# personal-app-bootstrap-skill

Pacote de skills para [Claude Code](https://claude.ai/code) que cuida do ciclo completo de projetos pessoais — do zero ao deploy e à operação — usando free tiers de Supabase, Vercel e Render.

## As 4 skills

| Skill | O que faz | Quando ativa |
|---|---|---|
| **personal-app-bootstrap** | Orquestradora: setup completo de projeto novo — Supabase, Vercel, Render, ambiente local, memória de planos | "quero criar um app novo" |
| **production-readiness** | CI/CD, SonarCloud, Playwright, Dependabot, secret scanning, Sentry, backup semanal, monitoramento, guarda de limites free | "deixa o projeto pronto pra produção" |
| **project-audit** | Audita projeto existente e devolve tabela com gaps (status/impacto/esforço) — você escolhe o que adotar | "analisa meu projeto, o que falta?" |
| **team-project-setup** | Adapta projeto para time: GitHub Organization, restrições de free tier com colaboradores, onboarding | "mais gente vai trabalhar no projeto" |

As skills são independentes e se combinam: a `personal-app-bootstrap` delega para as outras quando instaladas, mas cada uma funciona sozinha.

## Instalação

```bash
git clone https://github.com/EdurdoAndrade-Ds/personal-app-bootstrap-skill.git
cd personal-app-bootstrap-skill
mkdir -p ~/.claude/skills
cp -r personal-app-bootstrap production-readiness project-audit team-project-setup ~/.claude/skills/
```

Ou instale só as que quiser — cada pasta é independente.

## Uso

Não precisa invocar pelo nome — basta pedir em linguagem natural:

- *"quero criar um app novo de finanças pessoais"* → bootstrap
- *"analisa meu projeto, o que falta no setup?"* → audit
- *"adiciona CI, backup e monitoramento"* → production-readiness
- *"meu irmão vai ajudar no projeto"* → team-project-setup

## Destaques

- **Zero fricção:** o free tier é declarado como default de cara ("vou montar tudo no free, se quiser pago é só avisar") — sem interrogatório
- **Memória de planos:** salva suas escolhas no `~/.claude/CLAUDE.md` e nunca mais pergunta
- **Backup semanal automático** do Supabase via `pg_dump` (o free não tem backup)
- **Guarda de limites:** alerta antes de estourar os 500 MB do Supabase Free
- **Armadilhas mapeadas:** Postgres free do Render expira em 30 dias, Vercel Hobby proíbe uso comercial e colaboradores, Render free dorme em 15 min

## Estrutura

```
├── personal-app-bootstrap/
│   ├── SKILL.md
│   └── plans-reference.md    # tabelas de planos/preços — consultada sob demanda
├── production-readiness/
│   └── SKILL.md
├── project-audit/
│   └── SKILL.md
└── team-project-setup/
    └── SKILL.md
```

## Stack coberta

| Camada | Serviço | Default |
|---|---|---|
| Banco / Auth / Storage | Supabase | Free |
| Frontend | Vercel | Hobby |
| Backend | Render | Free |
| CI/CD | GitHub Actions + SonarCloud | Free |
| Erros | Sentry | Free (5k erros/mês) |
| Monitoramento | UptimeRobot + cron-job.org | Free |

## Contribuindo

Preços e limites de free tier mudam com o tempo — PRs atualizando o `plans-reference.md` são bem-vindos.

## Licença

[MIT](LICENSE)
