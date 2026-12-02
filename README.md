# framefrog-auth-lambda

**Lambda authorizer** do FrameFrog. Roda antes de toda requisição autenticada no API Gateway
REST e na conexão do API Gateway WebSocket. Valida o JWT emitido pelo Keycloak e devolve a
política de acesso com a identidade do usuário para os serviços.

> **Status:** repositório inicializado. Código será gerado na Construction (AI-DLC).
> Detalhes marcados como *proposta* serão confirmados na Inception.
> Documentação geral: [framefrog-docs](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-docs).

Não existe Lambda *issuer*: quem emite os tokens é o Keycloak.

## O que a Lambda valida

1. Assinatura do token com a chave pública do **JWKS** do Keycloak (cache em memória entre
   invocações, renovado quando aparece um `kid` desconhecido).
2. `iss` = realm `framefrog` em `auth.framefrog.com.br`.
3. `aud` / `azp` esperados, `exp` e `nbf` com tolerância curta.
4. Algoritmo permitido (RS256); `none` e algoritmos simétricos são recusados.

Resultado: política `Allow`/`Deny` e contexto com `userId` (`sub`) e papéis (`user`, `admin`),
repassado aos serviços. O API Gateway guarda o resultado em cache por **5 minutos por token**.

```mermaid
sequenceDiagram
  participant C as Cliente
  participant G as API Gateway (REST / WebSocket $connect)
  participant L as Lambda authorizer
  participant K as Keycloak (JWKS)
  participant S as Serviço (NLB interno)
  C->>G: requisição + Bearer token
  G->>L: evento do authorizer (se não houver cache)
  L->>K: busca JWKS (só se não estiver em cache)
  L-->>G: Allow + contexto (userId, roles)
  G->>S: requisição via VPC Link
```

*Proposta em aberto:* o navegador não envia cabeçalho `Authorization` no WebSocket; o token vai
na query string do `$connect`. Avaliar um ticket de uso único para não expor o token em logs.

## Estrutura de pacotes (hexagonal, obrigatória)

```text
com.fiap.soat.framefrog.auth
├── domain/              # Principal, Role, AuthorizationDecision, motivos de recusa
├── application/
│   ├── port/in/         # AuthorizeRequestUseCase
│   ├── port/out/        # TokenVerifierPort, KeySetProviderPort
│   └── usecase/
├── adapter/
│   ├── in/apigateway/   # Handlers: REST (TOKEN/REQUEST) e WebSocket ($connect)
│   └── out/jwt/         # Verificação JWT e JWKS (Nimbus JOSE + JWT)
└── config/              # Montagem manual das dependências (sem Spring, para cold start menor)
```

## Stack

Java 21 (runtime gerenciado da Lambda, **sem SnapStart**), Gradle, Nimbus JOSE + JWT,
AWS Lambda Java Core/Events. O cold start do Java foi aceito como risco, mitigado pelo cache
do authorizer.

## Segurança

- Nunca registra o token nem dados pessoais nos logs.
- Falha fechada: qualquer erro de validação resulta em `Deny`.
- Role de execução com o mínimo necessário (apenas logs).

## Testes

Cobertura ≥ 80%. Unitários com tokens assinados gerados no teste (válido, expirado, emissor
errado, audiência errada, assinatura inválida, `alg=none`), integração com Keycloak em
Testcontainers, ArchUnit e PIT.

## CI/CD

PR: build, testes, cobertura, SonarCloud, CodeQL, Dependency-Check, Gitleaks.
`master`: empacota o JAR, publica o artefato e atualiza a função (referenciada pelo
`framefrog-infra-gateway`).
