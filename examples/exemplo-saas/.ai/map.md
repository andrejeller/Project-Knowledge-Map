# Mapa do projeto — exemplo "exemplo-saas"

> Este arquivo é um **exemplo gerado pela skill `project-knowledge-map`** sobre um projeto fictício, só para mostrar o formato esperado. Não existe código real por trás destes módulos — use como referência de estrutura, não como documentação de verdade.

## auth

Autenticação e sessão dos usuários: login, cadastro, emissão e validação de token JWT, recuperação de senha. Arquivos principais: `src/auth/controller.ts`, `src/auth/service.ts`, `src/auth/jwt.ts`. Depende de `db` para ler/gravar usuários e de `notifications` para enviar e-mail de recuperação de senha. **Não mexa na expiração do token sem checar o middleware em `src/api/middleware/require-auth.ts`** — ele assume o formato de claims atual.

## billing

Cobrança recorrente dos planos (integração com gateway de pagamento externo), geração de fatura e bloqueio de conta inadimplente. Arquivos principais: `src/billing/controller.ts`, `src/billing/webhook.ts`, `src/billing/plans.ts`. Depende de `db` e de `notifications`. Webhook do gateway é a única porta de entrada externa deste módulo — qualquer mudança de payload externo entra por ali.

## db

Camada de acesso a dados (migrations, modelos, queries compartilhadas). Arquivos principais: `src/db/client.ts`, `src/db/migrations/`. Não depende de outros módulos internos; é a base que `auth`, `billing` e `api` usam.

## api

Camada HTTP pública: rotas, validação de entrada, serialização de resposta. Arquivos principais: `src/api/routes/`, `src/api/middleware/`. Depende de `auth` (middleware de autenticação), `billing` e `db`.

## notifications

Envio de e-mails transacionais (recuperação de senha, fatura, aviso de bloqueio). Arquivos principais: `src/notifications/mailer.ts`, `src/notifications/templates/`. Depende de um provedor externo de e-mail (a confirmar qual — não há variável de ambiente clara no código no momento da última leitura).

## Tabela de dependências

| Módulo | Depende de |
|---|---|
| auth | db, notifications |
| billing | db, notifications |
| api | auth, billing, db |
| db | — |
| notifications | provedor externo de e-mail (a confirmar) |
