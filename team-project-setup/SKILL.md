---
name: team-project-setup
description: Adapta o setup de um projeto pessoal para trabalho em time — GitHub Organization, permissões, restrições dos free tiers para colaboradores, onboarding. Use quando um projeto pessoal vai ganhar mais gente, quando o usuário mencionar criar uma org no GitHub, adicionar colaboradores, ou transformar projeto solo em projeto de time.
---

# Team Project Setup

Você está adaptando um projeto para mais de uma pessoa trabalhar nele. Várias peças do setup solo mudam — e vários free tiers têm restrições específicas para times que precisam ser transparentes desde o início.

## 1. GitHub Organization

- **Criar uma Organization free** em vez de manter o repo na conta pessoal. Org free permite repos públicos e privados ilimitados, times e controle de acesso por papel (owner/member)
- Transferir o repo existente para a org (Settings → Transfer) preserva issues, PRs e histórico — melhor que recriar
- Branch protection em repo privado de org free é limitada — proteções completas exigem repo público ou plano Team. Verificar o que se aplica e informar
- Definir papéis: quem é owner, quem é member. Registrar no README

## 2. Restrições dos free tiers para times (o ponto crítico)

- **Vercel: o Hobby não permite colaboradores nem uso em time.** Opções, apresentar com custo:
  - (a) cada um deploya da própria conta para desenvolver e só a conta "dono" faz deploy de produção — gambiarra comum, funciona mas centraliza e cria dependência de uma pessoa. **Default free recomendado**, com a limitação transparente
  - (b) Vercel Pro (~US$20/mês **por membro** — encarece rápido; 3 pessoas = US$60/mês)
  - (c) se o projeto for open source/público, o Hobby segue valendo normalmente
- **Supabase:** a org free permite convidar membros — funciona bem para time pequeno sem custo extra
- **Render:** conta free é individual; o plano pago permite team. No free, uma pessoa administra o serviço — registrar quem é no README
- **Sentry free:** permite 1 usuário apenas no plano gratuito — alertas vão para um email; considerar email compartilhado/grupo se o time precisar que todos recebam

## 3. Segredos e acesso em time

- Ninguém compartilha `.env.local` por mensagem/chat — quem entra no projeto recebe acesso aos dashboards ou gera as próprias chaves de desenvolvimento
- `.env.example` completo e atualizado vira **obrigatório** — é a documentação de quais segredos existem
- Chaves de produção ficam só nas env vars das plataformas; acesso ao dashboard define quem vê o quê
- Usar GitHub Secrets do repo/org para os workflows — nunca valores hardcoded

## 4. Onboarding

O README ganha seção **"como contribuir"**:
- Setup local passo a passo (clone, `.env.example` → `.env.local`, como conseguir as chaves)
- Fluxo de branch/PR: quem abre, quem revisa, quem faz merge
- O que precisa de aprovação de quem (deploy, migration, mudança de plano)

## 5. Comunicação e coordenação

- Sugerir onde decisões ficam registradas: issues/PRs do GitHub como default, não chat — decisão em chat se perde
- Se o usuário usa convenções de documentação (`STATUS.md`, `PENDENCIAS.md`), elas passam a ser ainda mais importantes como fonte única de verdade — reforçar o hábito de conferir antes de trabalhar para não pisar no trabalho do outro

## Regras

- Sempre apresentar as restrições de free tier com custo antes de recomendar upgrade — decisão de pagar é do usuário
- Não transferir repo nem criar org sem aprovação explícita — são operações com efeito duradouro
- Comunicação em pt-BR, direta
