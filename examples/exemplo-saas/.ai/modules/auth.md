# Módulo: auth

## Propósito

Autenticação e sessão dos usuários: login, cadastro, emissão e validação de token JWT, fluxo de recuperação de senha.

## Arquivos principais

- `src/auth/controller.ts` — rotas de login, cadastro e recuperação de senha.
- `src/auth/service.ts` — regras de negócio (hash de senha, validação de credenciais).
- `src/auth/jwt.ts` — emissão e verificação do token JWT.

## Interface pública

- `AuthService.login(email, senha): Promise<{ token, usuario }>`
- `AuthService.register(dados): Promise<usuario>`
- `AuthService.requestPasswordReset(email): Promise<void>`
- `verifyToken(token): Claims | null` (usado pelo middleware `require-auth`)

## Dependências

- **Internas**: `db` (leitura/gravação de usuários), `notifications` (e-mail de recuperação de senha).
- **Externas**: biblioteca de JWT (a confirmar qual — checar `package.json` antes de assumir).

## Armadilhas conhecidas

- O formato das *claims* do token é consumido diretamente pelo middleware em `src/api/middleware/require-auth.ts`. Mudar os campos do payload sem atualizar o middleware quebra todas as rotas autenticadas.
- O fluxo de recuperação de senha depende do módulo `notifications` estar configurado; em ambiente local sem provedor de e-mail configurado, o fluxo falha silenciosamente (a confirmar se isso é intencional).

---

Atualizado em: 2026-01-15 (commit: a1b2c3d)
