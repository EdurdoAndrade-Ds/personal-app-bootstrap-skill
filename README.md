# personal-app-bootstrap-skill

Pacote de skills para [Claude Code](https://claude.ai/code) que leva um projeto pessoal da ideia ao deploy e à operação, usando free tiers de Supabase, Vercel e Render.

## Como funciona

```
/app-recon      entende a ideia          → docs/app/recon.md
/app-architect  sugere a stack e espera  → docs/app/arquitetura.md
                você escolher
/app-preview    mostra as telas e ajusta → docs/app/preview.md
                até você aprovar
   (abra uma conversa nova: /clear)
/app-build      constrói e sobe, só com o seu ok
```

Nada é publicado antes do `app-build`. Cada etapa lê o documento da anterior, por isso a conversa pode ser nova.

Projeto que já existe: comece por `/app-audit`.

## As 8 skills

Todas começam com `app-`: digite `/app-` e a lista aparece.

| Skill | O que faz | Quando ativa |
|---|---|---|
| **app-recon** | Escopo, telas, fluxos, features e tamanho, em `docs/app/recon.md` | "tenho uma ideia de app" |
| **app-architect** | Stack, banco, rotas e ordem de construção, em `docs/app/arquitetura.md` | "que tecnologia usar?" |
| **app-preview** | Telas com dados falsos, ajustadas até você aprovar, em `docs/app/preview.md` | "quero ver as telas" |
| **app-build** | Constrói o app aprovado e sobe para GitHub e Vercel, com seu ok | "pode rodar o build" |
| **app-bootstrap** | Orquestradora: setup completo de projeto novo — Supabase, Vercel, Render, ambiente local, memória de planos | "quero criar um app novo" |
| **app-ready** | CI/CD, SonarCloud, Playwright, Dependabot, secret scanning, Sentry, backup semanal, monitoramento, guarda de limites free | "deixa o projeto pronto pra produção" |
| **app-audit** | Audita projeto existente e devolve tabela com gaps (status/impacto/esforço) — você escolhe o que adotar | "analisa meu projeto, o que falta?" |
| **app-team** | Adapta projeto para time: GitHub Organization, restrições de free tier com colaboradores, onboarding | "mais gente vai trabalhar no projeto" |

As skills são independentes e se combinam: a `app-bootstrap` delega para as outras quando instaladas, mas cada uma funciona sozinha.

## Instalação

```bash
git clone https://github.com/EdurdoAndrade-Ds/personal-app-bootstrap-skill.git
cd personal-app-bootstrap-skill
mkdir -p ~/.claude/skills
cp -r app-* ~/.claude/skills/
```

Ou instale só as que quiser. O fluxo de `app-recon` a `app-build` funciona melhor com o pacote completo.

**Vinha da versão antiga?** Apague `personal-app-bootstrap`, `production-readiness`, `project-audit` e `team-project-setup` de `~/.claude/skills/`, senão as duas versões ficam ativas.

## Uso

Digite o comando ou peça em linguagem natural:

- *"tenho uma ideia de app de finanças pessoais"* → app-recon
- *"que tecnologia devo usar?"* → app-architect
- *"quero ver as telas"* → app-preview
- *"pode rodar o build"* → app-build
- *"analisa meu projeto, o que falta no setup?"* → app-audit
- *"adiciona CI, backup e monitoramento"* → app-ready
- *"meu irmão vai ajudar no projeto"* → app-team

## Destaques

- **Você aprova antes de publicar:** stack, telas e deploy esperam o seu ok
- **Zero fricção:** o free tier é declarado como default de cara ("vou montar tudo no free, se quiser pago é só avisar") — sem interrogatório
- **Memória de planos:** salva suas escolhas no `~/.claude/CLAUDE.md` e nunca mais pergunta
- **Backup semanal automático** do Supabase via `pg_dump` (o free não tem backup)
- **Guarda de limites:** alerta antes de estourar os 500 MB do Supabase Free
- **Armadilhas mapeadas:** Postgres free do Render expira em 30 dias, Vercel Hobby proíbe uso comercial e colaboradores, Render free dorme em 15 min

## Estrutura

```
├── app-recon/
│   ├── SKILL.md
│   └── recon-template.md
├── app-architect/
│   ├── SKILL.md
│   └── arquitetura-template.md
├── app-preview/
│   └── SKILL.md
├── app-build/
│   └── SKILL.md
├── app-bootstrap/
│   ├── SKILL.md
│   └── plans-reference.md    # tabelas de planos/preços — consultada sob demanda
├── app-ready/
│   └── SKILL.md
├── app-audit/
│   └── SKILL.md
└── app-team/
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
