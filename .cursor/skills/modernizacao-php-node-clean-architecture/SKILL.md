---
name: modernizacao-php-node-clean-architecture
description: Define e implementa arquitetura de modernizacao progressiva para legado PHP com MySQL e novos modulos em Node.js com TypeScript usando Clean Architecture, DDD tatico e mensageria obrigatoria. Use quando houver coexistencia legado+novo, entrada por usuario externo e monolito PHP, autenticacao JWT centralizada, roteamento para fila, auditoria e persistencia em MySQL.
---

# Modernizacao PHP + Node com Clean Architecture

## Objetivo

Aplicar uma arquitetura segura para evoluir um sistema legado em PHP/MySQL sem big-bang rewrite, criando novas funcionalidades em Node.js + TypeScript com isolamento de dominio, baixo acoplamento e governanca tecnica. Toda requisicao, vinda do monolito PHP ou de usuario externo, deve passar pelo autenticador JWT, seguir para roteamento, entrar na fila de processamento, registrar auditoria e somente depois persistir/consultar MySQL.

## Quando usar

Use esta skill quando o pedido envolver:
- legado em PHP e MySQL que continuara ativo;
- novas features em Node.js e TypeScript;
- estrategia de migracao incremental;
- necessidade de Clean Architecture, DDD e boas praticas;
- integracao entre contextos legado e novo;
- fluxo mandatorio com JWT, roteamento, fila e auditoria.

## Principios obrigatorios

1. **Migracao incremental**: aplicar Strangler Fig Pattern, evitando reescrita total.
2. **Separacao por camadas**: `domain`, `application`, `infrastructure`, `interfaces`.
3. **Dominio isolado**: regra de negocio sem dependencia de framework/ORM.
4. **Anti-Corruption Layer (ACL)**: nunca expor modelos do legado diretamente ao novo dominio.
5. **Autenticacao central**: qualquer chamada entra por middleware/gateway JWT.
6. **Roteamento obrigatorio**: requests autenticadas devem ser roteadas para topicos/filas por tipo de comando.
7. **Processamento assincrono**: regras de negocio executam em workers consumidores da fila.
8. **Auditoria obrigatoria**: registrar trilha completa (`who`, `when`, `what`, `status`, `correlationId`).
9. **Contrato explicito**: APIs e eventos versionados (`v1`, `v2`).
10. **Confiabilidade de dados**: Outbox Pattern para publicacao de eventos.
11. **Observabilidade**: logs estruturados, metricas e trace por request.
12. **Qualidade continua**: testes de unidade, contrato e integracao.

## Arquitetura alvo (visao macro)

```text
[Usuario Externo] ----.
                      |
[Monolito PHP] -------+----> [JWT Authenticator]
                             |
                             v
                       [Request Router]
                             |
                             v
                        [Message Queue]
                             |
                             v
                    [Node Workers / Use Cases]
                       |                  |
                       v                  v
                 [Audit Log Store]     [MySQL]
                       |
                       v
                [Observability Stack]
```

Regras:
- funcionalidades novas devem nascer no Node;
- legado PHP e usuario externo nunca acessam workers/banco diretamente;
- toda entrada passa por JWT Authenticator antes de qualquer roteamento;
- toda requisicao validada deve ser publicada na fila;
- todo processamento deve registrar evento de auditoria;
- integracoes com legado passam por ACL;
- nao compartilhar entidades de dominio entre legado e novo.

## Estrutura recomendada de projeto (Node/TypeScript)

```text
src/
  entrypoints/
    http/
    legacy-http/
    jwt/
    router/
    producers/
  domain/
    entities/
    value-objects/
    services/
    events/
    repositories/        # interfaces
  application/
    use-cases/
    dto/
    ports/               # interfaces de entrada/saida
  infrastructure/
    db/
    repositories/
    messaging/
    audit/
    auth/
    legacy-acl/
  interfaces/
    consumers/
  shared/
    errors/
    observability/
    config/
```

## Padroes de projeto que devem ser aplicados

- **Repository Pattern**: abstrair persistencia do dominio.
- **Unit of Work (quando necessario)**: controlar transacoes em casos complexos.
- **Factory / Mapper**: mapear DTO <-> entidade de dominio.
- **Strategy**: comportamentos variaveis por canal/regra.
- **Adapter**: integrar APIs do legado.
- **Facade**: expor interface simples para subsistemas complexos.
- **Domain Events**: desacoplar efeitos colaterais da regra principal.
- **Outbox**: garantir consistencia entre escrita e emissao de eventos.
- **Queue-Based Load Leveling**: suavizar picos e desacoplar entrada de processamento.
- **Audit Log Pattern**: trilha imutavel de eventos de negocio e seguranca.

## Fluxo de implementacao (sempre seguir)

### 1) Descoberta rapida

Identificar:
- qual capability sera criada no Node;
- de quais dados do legado ela depende;
- se a fonte de verdade sera legado ou novo modulo;
- tipo de comando que entrara na fila;
- chave de idempotencia e requisitos de auditoria.

### 2) Delimitar bounded context

Definir linguagem ubiqua:
- nomes de entidades;
- invariantes;
- responsabilidades;
- eventos de dominio.

Evitar nomes herdados do banco legado quando nao representarem o negocio.

### 3) Desenhar contratos

- contrato JWT (issuer, audience, expiracao, claims obrigatorias);
- endpoints de entrada com versionamento;
- regras de roteamento request -> fila/topico;
- payloads com schema validado;
- contratos de eventos (nome, versao, chave de idempotencia).

### 4) Implementar pipeline de entrada obrigatorio

Ordem:
1. `jwt authenticator` (validacao do token e claims)
2. `request router` (roteamento por comando/capability)
3. `producer` (publicacao em fila)
4. `audit start` (registro inicial da solicitacao)

### 5) Implementar processamento de dentro para fora

Ordem:
1. `domain` (entidades, VOs, regras)
2. `application` (use cases)
3. `ports` e `repositories` (interfaces)
4. `infrastructure` (ORM, ACL, mensageria, auditoria)
5. `interfaces` (consumers/workers)

### 6) Garantir seguranca operacional

- idempotencia em comandos externos;
- retry com backoff no consumo da fila;
- dead-letter queue para mensagens invalidas;
- retry com backoff para chamadas ao legado;
- circuit breaker para dependencia instavel;
- timeout e fallback definidos.

### 7) Testar em camadas

- unidade: dominio e use cases;
- contrato: autenticacao JWT, API de entrada e integracoes ACL;
- integracao: banco/mensageria;
- e2e: fluxo completo `entrada -> jwt -> roteador -> fila -> worker -> auditoria -> mysql`.

## Regras de codigo (Node + TypeScript)

- `strict` habilitado no TypeScript.
- Proibir `any` sem justificativa formal.
- Use cases com **uma responsabilidade**.
- Entrypoints sem regra de negocio.
- Erros de dominio tipados (`DomainError`, `ValidationError`, etc.).
- Validacao de input na borda (entrypoint e consumer), nunca no dominio com bibliotecas de framework.
- Dependencias apontam para dentro (inversao de dependencia).
- Claims JWT mapeadas para um `AuthenticatedPrincipal` padrao no contexto da requisicao.

## Checklist de PR

- [ ] Nova funcionalidade implementada no Node (nao no legado).
- [ ] Fluxo de entrada obrigatorio aplicado (`jwt -> router -> fila`).
- [ ] Casos de uso isolados de framework/ORM.
- [ ] Worker consumidor implementado para o comando principal.
- [ ] Auditoria registrada para sucesso e falha com `correlationId`.
- [ ] ACL criado para qualquer leitura/escrita no legado.
- [ ] Contratos versionados e documentados.
- [ ] Testes de unidade e integracao cobrindo cenarios principais.
- [ ] Logs estruturados com `correlationId`.
- [ ] Estrategia de DLQ e retry definida.
- [ ] Migrations e estrategia de rollback definidas.

## Template de decisao arquitetural (ADR curto)

Use este formato quando houver trade-off:

```markdown
# ADR: [titulo]

## Contexto
[problema e restricoes]

## Decisao
[o que foi escolhido]

## Consequencias
[ganhos, perdas, riscos]

## Plano de migracao
[fases incrementais e metrica de sucesso]
```

## Anti-padroes proibidos

- Copiar tabela legado como entidade de dominio sem adaptacao.
- Regra de negocio em controller, rota ou repository.
- Acoplamento direto do dominio a ORM/framework.
- Bypass do JWT para chamadas internas do monolito PHP.
- Escrita no MySQL sem passar pelo worker/processador da fila.
- Processamento sem registro de auditoria.
- Transacao distribuida improvisada sem outbox/saga.
- Migracao big bang sem feature toggle/rollout gradual.

## Resultado esperado

Cada entrega deve:
- aumentar cobertura funcional no Node;
- reduzir dependencia de fluxos novos no legado;
- garantir entrada autenticada e rastreavel ponta a ponta;
- preservar estabilidade do sistema em producao;
- manter codigo testavel, observavel e evolutivo.
