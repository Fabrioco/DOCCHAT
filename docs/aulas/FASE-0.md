# Fase 0 — Base (NestJS + TypeScript, Postgres + pgvector, config, /health)

## 1) A ideia em uma frase e uma analogia do dia a dia
A Fase 0 monta a “casa” do DocChat: um back-end em NestJS pronto, com configurações seguras por arquivo `.env`, um banco Postgres com suporte a vetores (pgvector) subindo via Docker, e um endpoint simples `/health` para confirmar que tudo está de pé — como checar se a luz acende e a porta abre antes de levar móveis para dentro.

## 2) Diagrama em texto simples do fluxo (quem chama quem)
```
Você (curl/navegador)
  -> GET http://localhost:3000/health
       -> NestJS (AppController.getHealth)
            -> AppService.getHealth()
                 -> resposta JSON: { status, service, timestamp }

Docker Compose (no seu computador)
  -> sobe container "docchat-db" (Postgres 16 + pgvector)
       -> executa scripts em docker/init/ (ex.: cria extensão vector)
```

## 3) O que foi construído, arquivo por arquivo (em linguagem simples)
- `package.json` (na raiz `docchat-backend`): projeto NestJS com dependências básicas e scripts (`start`, `start:dev`, `build`, `test`).
- `src/main.ts`: inicia a aplicação NestJS na porta definida por `PORT` (ou 3000 por padrão).
- `src/app.module.ts`: módulo principal; registra `ConfigModule.forRoot(...)` para ler `.env` e valida variáveis com `validateEnv`.
- `src/config/env.validation.ts`: validação das variáveis de ambiente (ex.: `DATABASE_URL` obrigatório, `PORT` numérico opcional). Se faltar algo importante, a aplicação falha ao subir (falha rápida).
- `src/app.controller.ts`: define a rota `GET /health`.
- `src/app.service.ts`: retorna o JSON de saúde (status, nome do serviço, horário).
- `.env.example`: modelo de variáveis (sem valores reais). Copie para `.env` e preencha.
- `docker-compose.yml`: sobe o Postgres com a imagem `pgvector/pgvector:pg16`, cria banco/usuário/senha do DocChat, expõe porta 5432 e roda scripts de inicialização.
- `docker/init/001-enable-pgvector.sql`: executa `CREATE EXTENSION IF NOT EXISTS vector;` para habilitar o tipo/recursos de vetores no Postgres.
- `docs/aulas/FASE-0.md`: esta aula.
- `docs/GLOSSARIO.md`: glossário (atualizado nesta fase com termos iniciais).

## 4) Decisões tomadas e alternativas descartadas
- **NestJS + TypeScript como base**: decisão já definida no objetivo do projeto (alinhado com seu background). Alternativa: Express puro (mais simples, mas menos estrutura para crescer) — descartada para manter padrão do projeto.
- **Configuração validada com `class-validator/class-transformer` no `ConfigModule`**: ajuda a falhar cedo se `.env` estiver errado. Alternativa: validar manualmente no código — descartada por ser mais fácil esquecer casos.
- **Postgres + pgvector via Docker Compose**: facilita rodar igual em qualquer máquina e já deixa pronto para RAG (vetores). Alternativa: instalar Postgres na máquina — descartada para evitar conflito e facilitar recomeço.
- **Imagem `pgvector/pgvector:pg16`**: já traz o pgvector instalado. Alternativa: imagem oficial do Postgres e instalar extensão manualmente — descartada por mais trabalho.

## 5) Erros mais comuns de quem está começando
- Rodar `npm install`/comandos no diretório errado (tem que ser dentro de `docchat-backend`).
- Esquecer de copiar `.env.example` para `.env` e preencher `DATABASE_URL`.
- Subir o Docker sem estar com o serviço do Docker rodando, ou conflitar porta 5432 (já usada por outro Postgres).
- Achar que “criou o banco” significa que a extensão pgvector já existe: aqui o script em `docker/init` cria, mas isso roda na **primeira inicialização** do volume; se o volume já existia antes, pode ser preciso recriar o volume.
- Testar `/health` antes do `npm run start:dev` (ou build/start) estar rodando.

## 6) Perguntas para você responder (responda com suas palavras)
1. O que significa “falhar rápido” quando a validação do `.env` encontra erro ao iniciar o app?
2. Por que usamos Docker Compose para o Postgres nesta fase, em vez de instalar direto no sistema?
3. O que o endpoint `/health` confirma (e o que ele **não** confirma)?

Quando você responder, eu corrijo com gentileza.