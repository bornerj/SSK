---
pipeline_stage: 8
artifact: final_sdd
generated_by: SpecConsolidator
authoritative_level: canonical
scope: MVP
contains_superseded_items: false
last_updated_from:
  - 07B_Revalidation.md
---

# INPUT VERIFICATION

| Filename | Role | Parsed Successfully | Contains Superseded Content | MVP Relevant |
|----------|------|----------------------|-----------------------------|---------------|
| 00_BrainStorm.md | Evidência bruta original | YES | YES | YES |
| 01_Normalized.md | Contexto normalizado | YES | YES | YES |
| 02_ContextSegments.md | Segmentação de domínios | YES | YES | YES |
| 03_Decisions.md | Registro de decisões | YES | YES | YES |
| 04_Requirements.md | Catálogo de requisitos | YES | YES | YES |
| 05_Specification.md | Especificação consolidada | YES | YES | YES |
| 06_Audit.md | Auditoria mandatória | YES | YES | YES |
| 07_Governance.md | Decisão de governança | YES | YES | YES |
| 07A_Closure.md | Fechamento de bloqueios | YES | YES | YES |
| 07B_Revalidation.md | Revalidação final | YES | YES | YES |
| pipeline_config.yaml | Configuração de saída | YES | NO | YES |

# 1. Final SDD Summary

| Item | Value |
|------|-------|
| Product name | Church Management System SaaS Web Multi Tenant |
| System purpose | Permitir que igrejas tenham presença institucional, gestão de departamentos, notícias públicas, identidade visual por tenant e controle de quotas por assinatura |
| MVP scope | Aplicação Web Next.js com Supabase, tenant core, department manager, news publishing, subscription manager, access security, storage governado e contratos JSON |
| Final readiness status | READY_WITH_NON_BLOCKING_NOTES |
| Implementation contract status | AUTHORITATIVE_FOR_MVP_CODE_GENERATION |

# 2. Authoritative Inputs

| Input | Consolidation Role | Authority Treatment |
|-------|--------------------|---------------------|
| 05_Specification.md | Base estrutural de arquitetura, requisitos, fluxos e entregáveis | Usado apenas onde não conflita com 07A e 07B |
| 06_Audit.md | Fonte mandatória de riscos e bloqueadores originais | Itens bloqueados foram removidos ou herdados como resolvidos pelo 07A |
| 07_Governance.md | Decisão de governança anterior | Superado pelo fechamento 07A e revalidação 07B |
| 07A_Closure.md | Fonte principal de fechamento de segurança, ownership, storage e transação | Aplicado como autoridade operacional |
| 07B_Revalidation.md | Fonte máxima de liberação para SDD final | Aplicado como autoridade final |
| 00_BrainStorm.md | Evidência bruta | Usado apenas como histórico, sem autoridade sobre decisões validadas |

# 3. MVP Scope

| Item | Description | Included? | Notes |
|------|-------------|-----------|-------|
| Multi tenant por igreja | Cada igreja opera como tenant isolado | YES | Obrigatório em todos os dados escopados |
| Tenant Core | Resolve tenant, branding, locale e status | YES | Fonte de contexto institucional |
| Next.js Web App | Aplicação Web principal | YES | MVP não inclui Flutter |
| Supabase Backend | Banco, RLS, Auth, Storage e Edge Functions | YES | Backend autorizado |
| Department Manager | CRUD de departamentos institucionais | YES | Respeita quotas via Subscription Manager |
| Department Pages | Páginas públicas de departamentos | YES | Apenas conteúdo publicado |
| News Publishing | Publicação de notícias institucionais | YES | Rich Text permitido com sanitização obrigatória |
| Subscription Manager | Planos, quotas e validação de consumo | YES | Fonte única de limites |
| Access and Security | Auth, RBAC, JWT mínimo, fronteira pública e privada | YES | Fechado no 07A |
| Storage Governance | Buckets, paths, limites, retenção e isolamento | YES | Fechado no 07A |
| Transaction Model | Quota, publicação, upload e plano com rollback | YES | Fechado no 07A |
| Observability baseline | Eventos mínimos de auditoria | YES | Observabilidade avançada fica fora do MVP |

# 4. Non MVP Scope

| Item | Scope | Reason Excluded | Future Phase |
|------|-------|-----------------|--------------|
| Flutter mobile app | Future | Classificado como expansão futura | Phase 2 or later |
| Social feed | Future | Escopo institucional não social | Phase 2 or later |
| Comments, likes, followers | Future | Contaminação social do MVP | Phase 2 or later |
| Video upload and streaming | Future | Mídia avançada removida do MVP | Phase 2 or later |
| Realtime | Future | Sem decisão explícita para MVP | Future |
| Async jobs and queues | Future | Não exigido para MVP | Future |
| Advanced templates or free page builder | Future | Template livre é premium futuro | Future |
| Custom domains | Future | Roteamento inicial não depende de domínio próprio | Future |
| Advanced billing automation | Future | Política de cobrança é item comercial não bloqueante | Future |
| Advanced observability | Future | Baseline mínimo é suficiente para MVP | Future |

# 5. Final Architecture Decisions

| Decision ID | Decision | Type | Scope | Status |
|-------------|----------|------|-------|--------|
| DEC-001 | A solução deve operar em arquitetura multi tenant por igreja | Tenant | MVP | APPROVED |
| DEC-002 | tenant_id é obrigatório para isolamento institucional | Tenant | MVP | APPROVED |
| DEC-003 | Branding deve ser resolvido por tenant | Tenant | MVP | APPROVED |
| DEC-004 | Locale deve ser resolvido por tenant | Tenant | MVP | APPROVED |
| DEC-005 | Middleware deve resolver tenant antes de operações escopadas | API | MVP | APPROVED |
| DEC-006 | RLS é obrigatório para dados multi tenant | Security | MVP | APPROVED |
| DEC-007 | Subscription Manager centraliza planos, quotas e validação de consumo | Billing | MVP | APPROVED |
| DEC-008 | Módulos funcionais não conhecem preço diretamente | Billing | MVP | APPROVED |
| DEC-009 | Billing permanece isolado de conteúdo, departamentos e UX | Billing | MVP | APPROVED |
| DEC-010 | Departamentos devem respeitar quotas controladas pelo Subscription Manager | Billing | MVP | APPROVED |
| DEC-011 | MVP inclui gerenciamento de departamentos institucionais | Business | MVP | APPROVED |
| DEC-012 | MVP inclui páginas associadas a departamentos | Business | MVP | APPROVED |
| DEC-013 | MVP inclui publicação de notícias institucionais | Content | MVP | APPROVED |
| DEC-014 | MVP não inclui funcionalidades sociais | Scope | MVP | APPROVED |
| DEC-015 | MVP não inclui vídeo, streaming ou mídia avançada | Scope | MVP | APPROVED |
| DEC-020 | RLS não é suficiente sem auth, RBAC e tenant context | Security | MVP | APPROVED |
| DEC-021 | Stack do MVP usa Next.js | Infrastructure | MVP | APPROVED |
| DEC-022 | Stack do MVP usa Supabase | Infrastructure | MVP | APPROVED |
| DEC-023 | Edge Functions podem orquestrar APIs JSON, mas não concentrar domínio indevido | API | MVP | APPROVED |
| DEC-024 | Contratos JSON são padrão técnico de APIs | API | MVP | APPROVED |
| DEC-036 | Expansion Layer não pode contaminar MVP | Scope | MVP | APPROVED |

# 6. Final Requirements

| Requirement ID | Type | Requirement | Priority | Status |
|----------------|------|-------------|----------|--------|
| REQ-001 | Technical | A solução deve operar em arquitetura multi tenant por igreja | Critical | VALIDATED |
| REQ-002 | Technical | Todo dado institucional deve possuir tenant_id obrigatório | Critical | VALIDATED |
| REQ-003 | Functional | Branding deve ser resolvido por tenant | High | VALIDATED |
| REQ-004 | Functional | Locale deve ser resolvido por tenant | Medium | VALIDATED |
| REQ-005 | Technical | Middleware deve resolver tenant antes de operações escopadas | Critical | VALIDATED |
| REQ-006 | Technical | RLS deve ser obrigatório em dados multi tenant | Critical | VALIDATED |
| REQ-007 | Business | Subscription Manager deve centralizar planos, quotas e consumo | Critical | VALIDATED |
| REQ-008 | Business | Módulos funcionais não devem conhecer preço diretamente | High | VALIDATED |
| REQ-009 | Business | Billing deve permanecer isolado de conteúdo, departamentos e UX | High | VALIDATED |
| REQ-010 | Business | Departamentos devem validar limites via Subscription Manager | Critical | VALIDATED |
| REQ-011 | Functional | MVP deve permitir gerenciamento de departamentos institucionais | High | VALIDATED |
| REQ-012 | Functional | MVP deve permitir páginas associadas a departamentos | Medium | VALIDATED |
| REQ-013 | Functional | MVP deve permitir publicação de notícias institucionais | High | VALIDATED |
| REQ-014 | Functional | MVP não deve incluir feed social, comentários ou interações sociais | High | VALIDATED |
| REQ-015 | Functional | MVP não deve incluir vídeo, streaming ou mídia avançada | High | VALIDATED |
| REQ-016 | Functional | Conteúdo institucional deve ficar separado de social e mídia avançada | High | VALIDATED |
| REQ-017 | Technical | Auth deve suportar login, logout, sessão e recuperação | Critical | VALIDATED |
| REQ-018 | Technical | RBAC deve controlar ações por papel e escopo | Critical | VALIDATED |
| REQ-019 | Technical | Fronteira pública e privada deve ser explícita | Critical | VALIDATED |
| REQ-020 | Technical | RLS não deve ser tratado como segurança completa isoladamente | Critical | VALIDATED |
| REQ-021 | Technical | Aplicação Web deve usar Next.js | High | VALIDATED |
| REQ-022 | Technical | Backend e dados devem usar Supabase | High | VALIDATED |
| REQ-023 | Technical | Edge Functions são permitidas como orquestração técnica | Medium | VALIDATED |
| REQ-024 | Technical | APIs devem preservar contratos JSON | High | VALIDATED |
| REQ-025 | Technical | Storage deve respeitar segregação por tenant | High | VALIDATED |
| REQ-028 | Non Functional | Departamentos devem evitar crescimento descontrolado por quota centralizada | High | VALIDATED |
| REQ-037 | Non Functional | Performance deve ter validação mínima por rota crítica | Medium | VALIDATED_FOR_MVP |
| REQ-038 | Non Functional | Observabilidade deve registrar eventos mínimos auditáveis | Medium | VALIDATED_FOR_MVP |
| REQ-039 | Non Functional | SEO deve ser verificável em rotas públicas | Low | VALIDATED_FOR_MVP |
| REQ-040 | Non Functional | Responsividade mobile web deve ser testada em breakpoints definidos | Medium | VALIDATED_FOR_MVP |
| REQ-041 | Technical | Realtime não deve ser assumido no MVP | Medium | VALIDATED_AS_EXCLUDED |
| REQ-042 | Technical | Jobs assíncronos não devem ser assumidos no MVP | Medium | VALIDATED_AS_EXCLUDED |
| REQ-043 | Security | JWT claims mínimas devem existir para tenant, role e sessão | Critical | VALIDATED |
| REQ-044 | Security | Rate limiting deve ser aplicado a rotas expostas | Medium | VALIDATED |
| REQ-045 | Security | Conteúdo Rich Text deve ser sanitizado contra XSS | Medium | VALIDATED |

# 7. Final Actors and Permissions

| Actor | Role | Scope | Permissions | Restrictions |
|-------|------|-------|-------------|--------------|
| SaaS Owner | Operador global da plataforma | Global | Gerenciar tenants, planos, limites, operação e auditoria | Não edita conteúdo editorial do tenant sem regra operacional explícita |
| Church Administrator | Administrador da igreja | Tenant | CRUD de departamentos, páginas, notícias, branding e usuários do tenant | Não gerencia plataforma global nem preço fora de sua assinatura |
| Department Leader | Líder de departamento | Departamento | Criar e editar conteúdo de seu departamento | Não altera plano, tenant, billing, branding global ou departamentos de terceiros |
| Authenticated User | Usuário autenticado | Tenant | Acessar operações privadas autorizadas | Não executa administração sem papel explícito |
| Public Visitor | Visitante público | Público | Ler conteúdo publicado | Não executa operações privadas, escrita, upload ou acesso administrativo |
| Subscription Manager | Serviço de domínio | Tenant and billing | Validar plano, quota e autorização de consumo | Não renderiza UX nem publica conteúdo |
| Tenant Middleware | Camada técnica | Request context | Resolver tenant e injetar contexto seguro | Não contém regra comercial |

# 8. Final Data and Ownership Model

| Entity | Owner | Key Fields | Relationships | Access Rules |
|--------|-------|------------|---------------|--------------|
| Tenant | SaaS Owner | id, slug, name, locale, branding_config, status | Possui subscriptions, departments, news, media | Global restricted, tenant scoped read where applicable |
| Subscription | SaaS Owner | tenant_id, plan_tier, status, expires_at | Pertence ao tenant | SaaS Owner writes, tenant may read entitlement state |
| Plan | SaaS Owner | id, name, department_limit, member_limit, photo_limit, price | Usado por subscription | Functional modules cannot read price directly |
| Department | Church Administrator | id, tenant_id, slug, name, description, status | Pertence ao tenant | Tenant admin CRUD, public reads only if published |
| Department Page | Church Administrator | id, tenant_id, department_id, content_data, template_id, status | Pertence a department | Editor scoped, public reads only published content |
| News Article | Tenant | id, tenant_id, department_id, title, content, status, published_at | Pertence ao tenant and optional department | Leader edits scoped content, admin publishes |
| Media Asset | Tenant | id, tenant_id, owner_type, owner_id, path, mime_type, status | Vinculado a content or department | Tenant scoped access, published only when attached to published content |
| User | Access and Security | id, email, status | Pode ter role assignments | Own session, admin managed within tenant |
| Role Assignment | Church Administrator or SaaS Owner | user_id, tenant_id, role, scope | Liga user a tenant and role | Explicit RBAC only |
| Audit Event | SaaS Owner | id, tenant_id, actor_id, action, target, timestamp | Registra operações críticas | Restricted, retained by policy |

# 9. Final Access Model

| Role | Public or Auth | Allowed Actions | Denied Actions | Validation |
|------|----------------|-----------------|----------------|------------|
| SaaS Owner | Auth | Tenant operations, subscription operations, audit access | Tenant editorial operation by default | Access tests |
| Church Administrator | Auth | Tenant scoped admin actions, publish content, manage departments | Global platform management | RBAC tests |
| Department Leader | Auth | Draft and edit assigned department content | Publish globally, change plan, edit other departments | Permission tests |
| Authenticated User | Auth | Actions explicitly granted by role | Admin operations without role | Session tests |
| Public Visitor | Public | Read published public content | Any write, private data, admin API | Public route tests |

# 10. Final Storage Model

| Storage Area | Path Pattern | Access Rule | Limits | Retention |
|--------------|--------------|-------------|--------|-----------|
| Branding | /tenant/{tenant_id}/branding | Tenant scoped, admin write | 10 MB per file, jpg, png, webp, pdf | Until replacement |
| News Media | /tenant/{tenant_id}/news | Public only when linked to published content | 10 MB per file, quota governed | 90 days after deletion |
| Department Media | /tenant/{tenant_id}/departments | Tenant scoped | 10 MB per file, quota governed | 90 days after deletion |
| Temporary Upload | /temp/{session_id} | Owner session only | 10 MB per file | 24 hours |
| Audit Export | /audit/{tenant_id} | SaaS Owner restricted | Controlled export | 365 days |

# 11. Final Transaction Model

| Operation | Atomic Boundary | Idempotency | Rollback | Validation |
|-----------|----------------|-------------|----------|------------|
| Create Department | Quota validation plus entity creation | Optimistic lock or idempotency key | Revert entity if quota operation fails | Concurrency test |
| Publish News | Persist article plus publish status | Idempotency key | Revert status to draft if publish fails | Publish test |
| Upload Media | Upload plus attach to owner entity | Session lock | Delete orphan asset on attach failure | Storage test |
| Upgrade Plan | Subscription state update | Serialized update | Restore previous plan on failure | Billing test |
| Tenant Activation | Tenant status transition | Single owner operation | Revert tenant state | Workflow test |
| Authorization Failure | Request boundary | Not applicable | No state mutation | Access test |

# 12. Final System Flows

## FLOW-001 — Resolução de tenant

| Field | Value |
|-------|-------|
| Trigger | Usuário acessa rota pública ou privada |
| Preconditions | Tenant registry disponível, middleware ativo |
| Steps | Capturar host, slug ou contexto; consultar Tenant Core; resolver tenant_id, branding e locale; injetar contexto seguro; prosseguir para rota ou API |
| Expected result | Tenant correto resolvido antes de qualquer operação escopada |
| Failure path | Tenant inexistente, inativo ou inválido retorna bloqueio ou página pública de erro |
| Recovery path | Solicitar rota válida ou correção de configuração do tenant |
| Related requirements | REQ-001, REQ-002, REQ-003, REQ-004, REQ-005 |
| Acceptance criteria | AC-001, AC-002, AC-003, AC-004, AC-005 |

## FLOW-002 — Criação de departamento institucional

| Field | Value |
|-------|-------|
| Trigger | Church Administrator solicita criação de departamento |
| Preconditions | Usuário autenticado, role válida, tenant resolvido, quota disponível |
| Steps | Validar sessão; validar RBAC; consultar Subscription Manager; bloquear se quota excedida; criar department com tenant_id; registrar audit event |
| Expected result | Departamento criado apenas dentro da quota autorizada |
| Failure path | Auth inválido, role negado, quota excedida, concorrência ou falha transacional |
| Recovery path | Retornar erro padronizado, não persistir estado parcial, permitir nova tentativa segura |
| Related requirements | REQ-007, REQ-010, REQ-011, REQ-028, REQ-044 |
| Acceptance criteria | AC-007, AC-008, AC-009, AC-010, AC-029 |

## FLOW-003 — Renderização de página pública de departamento

| Field | Value |
|-------|-------|
| Trigger | Public Visitor acessa página pública de igreja ou departamento |
| Preconditions | Tenant resolvido, departamento publicado |
| Steps | Resolver tenant; buscar department por tenant_id e slug; validar status published; aplicar branding e locale; renderizar conteúdo público |
| Expected result | Página pública exibe apenas conteúdo publicado do tenant correto |
| Failure path | Tenant inválido, departamento inexistente, conteúdo não publicado, acesso cruzado |
| Recovery path | Retornar 404, bloqueio ou página pública padrão sem expor dados privados |
| Related requirements | REQ-001, REQ-002, REQ-012, REQ-019, REQ-039, REQ-040 |
| Acceptance criteria | AC-001, AC-011, AC-017, AC-025, AC-026 |

## FLOW-004 — Publicação de notícia institucional

| Field | Value |
|-------|-------|
| Trigger | Administrador ou líder autorizado publica notícia |
| Preconditions | Auth válido, role válida, tenant resolvido, conteúdo sanitizado |
| Steps | Validar sessão; validar role; validar ownership; sanitizar Rich Text; persistir notícia; marcar status published; registrar audit event |
| Expected result | Notícia publicada apenas no tenant e escopo corretos |
| Failure path | RBAC negado, XSS detectado, storage inválido, ownership inválido |
| Recovery path | Salvar como draft quando permitido ou bloquear sem publicação |
| Related requirements | REQ-013, REQ-016, REQ-018, REQ-025, REQ-045 |
| Acceptance criteria | AC-012, AC-016, AC-022, AC-030 |

## FLOW-005 — Bloqueio por quota

| Field | Value |
|-------|-------|
| Trigger | Usuário tenta criar recurso acima do limite do plano |
| Preconditions | Tenant resolvido, subscription ativa |
| Steps | Consultar assinatura; contar uso atual de forma consistente; comparar com limite; bloquear operação se limite foi atingido |
| Expected result | Operação impedida sem estado inconsistente |
| Failure path | Corrida concorrente, quota indefinida, plano inválido |
| Recovery path | Retornar erro padronizado e manter estado anterior |
| Related requirements | REQ-007, REQ-010, REQ-028, REQ-037 |
| Acceptance criteria | AC-007, AC-009 |

## FLOW-006 — Falha de autorização

| Field | Value |
|-------|-------|
| Trigger | Usuário tenta operação privada sem permissão explícita |
| Preconditions | Rota classificada, RBAC carregado |
| Steps | Verificar sessão; verificar tenant; verificar role; negar por padrão quando permissão não for explícita |
| Expected result | Acesso negado sem mutação de estado |
| Failure path | Sessão ausente, role inválida, tenant divergente |
| Recovery path | Solicitar autenticação ou escalar permissão via administrador |
| Related requirements | REQ-017, REQ-018, REQ-019, REQ-043 |
| Acceptance criteria | AC-015, AC-016, AC-017 |

## FLOW-007 — Recuperação de inconsistência em operação de quota

| Field | Value |
|-------|-------|
| Trigger | Criação de recurso falha após validação de quota |
| Preconditions | Operação com boundary transacional definido |
| Steps | Registrar falha; reverter criação parcial; garantir que quota não seja consumida sem recurso persistido; expor erro rastreável |
| Expected result | Quota e recurso permanecem consistentes |
| Failure path | Rollback falha, auditoria indisponível |
| Recovery path | Retornar erro rastreável e preservar estado anterior |
| Related requirements | REQ-010, REQ-028, REQ-038 |
| Acceptance criteria | AC-009, AC-024 |

# 13. Final Deliverables

| Deliverable ID | Deliverable | Description | Dependencies | Validation Method | Acceptance Criteria |
|----------------|-------------|-------------|--------------|-------------------|---------------------|
| DEL-001 | Tenant Core | Modelo de tenant, branding, locale e status | REQ-001 to REQ-005 | Multi tenant test | AC-001 to AC-005 |
| DEL-002 | Next.js tenant middleware | Resolução obrigatória de tenant | DEL-001 | Tenant routing test | AC-005 |
| DEL-003 | Department Management module | CRUD de departamentos institucionais | REQ-010, REQ-011 | Functional tests | AC-009, AC-010 |
| DEL-004 | Subscription Manager module | Planos, quotas e validação de consumo | REQ-007 to REQ-010 | Quota tests | AC-007 to AC-009 |
| DEL-005 | Department public page | Renderização pública segura | REQ-012, REQ-019, REQ-039 | Public access audit | AC-011, AC-017, AC-025 |
| DEL-006 | News Publishing module | Criação e publicação de notícias | REQ-013, REQ-016, REQ-045 | Publish workflow test | AC-012, AC-030 |
| DEL-007 | Quota Enforcement mechanism | Bloqueio acima do limite | REQ-010, REQ-028 | Concurrency tests | AC-009 |
| DEL-008 | Access and Security specification | Auth, RBAC, public boundary and JWT claims | REQ-017 to REQ-020, REQ-043 | Security audit | AC-015 to AC-018 |
| DEL-009 | Observability baseline | Eventos mínimos, logs e auditoria | REQ-038 | Event review | AC-024 |
| DEL-010 | Storage policy specification | Buckets, paths, permissões e retenção | REQ-025 | Isolation test | AC-022 |
| DEL-011 | API contract registry | Contratos JSON de APIs | REQ-024 | Schema validation | AC-021 |
| DEL-012 | MVP scope guardrails | Exclusões e bloqueios do MVP | REQ-014, REQ-015, REQ-041, REQ-042 | Scope audit | AC-013, AC-014, AC-027, AC-028 |

# 14. Final Acceptance Criteria

| AC ID | Related Requirement | Criterion | Test Method | Evidence Required |
|-------|---------------------|-----------|-------------|-------------------|
| AC-001 | REQ-001 | Dois tenants distintos não podem acessar dados um do outro | Cross tenant test | Test log |
| AC-002 | REQ-002 | Toda entidade multi tenant deve possuir tenant_id obrigatório | Schema inspection | Schema report |
| AC-003 | REQ-003 | Branding exibido muda conforme tenant resolvido | Visual test | Screenshots |
| AC-004 | REQ-004 | Locale exibido segue configuração do tenant | Locale test | Screenshots |
| AC-005 | REQ-005 | Nenhuma operação escopada ocorre sem tenant resolvido | Route test | Request logs |
| AC-006 | REQ-006 | Tabelas multi tenant possuem RLS habilitado | Policy inspection | Policy list |
| AC-007 | REQ-007 | Subscription Manager é a única fonte de quota | Dependency review | Code review evidence |
| AC-008 | REQ-008 | Department e Content não contêm preço em código ou regra | Code and schema review | Review evidence |
| AC-009 | REQ-010 | Criação acima do limite retorna bloqueio sem persistência | Quota test | Test log |
| AC-010 | REQ-011 | Admin autorizado cria, lista, edita e arquiva departamentos | Functional test | Test log |
| AC-011 | REQ-012 | Departamento publicado gera página institucional acessível | Public route test | URL evidence |
| AC-012 | REQ-013 | Notícia publicada aparece apenas no tenant correto | Multi tenant content test | Test log |
| AC-013 | REQ-014 | Não existem comentários, curtidas, seguidores ou feed social no MVP | Scope audit | Audit report |
| AC-014 | REQ-015 | Não existem upload de vídeo, streaming ou mídia avançada no MVP | Scope audit | Audit report |
| AC-015 | REQ-017 | Login, logout, sessão e recuperação funcionam | Integration test | Logs |
| AC-016 | REQ-018 | Papéis bloqueiam ações não autorizadas | RBAC test | Evidence matrix |
| AC-017 | REQ-019 | Rotas, páginas e APIs estão classificadas como públicas ou privadas | Route audit | Access matrix |
| AC-018 | REQ-020 | Nenhum componente declara RLS como segurança suficiente isoladamente | Textual audit | Audit note |
| AC-019 | REQ-021 | Aplicação Web usa Next.js | Stack review | Repository evidence |
| AC-020 | REQ-022 | Backend e dados usam Supabase | Stack review | Repository evidence |
| AC-021 | REQ-024 | APIs possuem contratos JSON documentados | Schema validation | Contract registry |
| AC-022 | REQ-025 | Storage usa segregação por tenant antes de aceitar arquivos | Cross tenant storage test | Test evidence |
| AC-023 | REQ-037 | Rotas críticas possuem métrica mínima de performance | Performance review | Metrics |
| AC-024 | REQ-038 | Operações críticas registram eventos mínimos | Event review | Audit logs |
| AC-025 | REQ-039 | Rotas públicas possuem metadados SEO verificáveis | SEO review | Metadata report |
| AC-026 | REQ-040 | Responsividade é testada em breakpoints definidos | Visual test | Screenshots |
| AC-027 | REQ-041 | Realtime não aparece na arquitetura ou código do MVP | Scope audit | Audit report |
| AC-028 | REQ-042 | Filas, workers e retries assíncronos não aparecem sem decisão explícita | Technical audit | Audit report |
| AC-029 | REQ-044 | Rate limiting possui regra por rota, usuário, tenant ou origem | Security review | Policy evidence |
| AC-030 | REQ-045 | Conteúdo renderizado é sanitizado e escapado | XSS test | Security test evidence |

# 15. Final Traceability Matrix

| Requirement | Flow | Deliverable | Acceptance Criteria | Status |
|-------------|------|-------------|---------------------|--------|
| REQ-001 | FLOW-001, FLOW-003 | DEL-001, DEL-002 | AC-001 | VALIDATED |
| REQ-002 | FLOW-001, FLOW-002, FLOW-003 | DEL-001, DEL-003, DEL-006 | AC-002 | VALIDATED |
| REQ-003 | FLOW-001, FLOW-003 | DEL-001, DEL-005 | AC-003 | VALIDATED |
| REQ-004 | FLOW-001, FLOW-003 | DEL-001, DEL-005 | AC-004 | VALIDATED |
| REQ-005 | FLOW-001 | DEL-002 | AC-005 | VALIDATED |
| REQ-006 | FLOW-001, FLOW-006 | DEL-008 | AC-006 | VALIDATED |
| REQ-007 | FLOW-002, FLOW-005 | DEL-004 | AC-007 | VALIDATED |
| REQ-008 | FLOW-002, FLOW-005 | DEL-004 | AC-008 | VALIDATED |
| REQ-009 | FLOW-002, FLOW-005 | DEL-004 | AC-008 | VALIDATED |
| REQ-010 | FLOW-002, FLOW-005, FLOW-007 | DEL-004, DEL-007 | AC-009 | VALIDATED |
| REQ-011 | FLOW-002 | DEL-003 | AC-010 | VALIDATED |
| REQ-012 | FLOW-003 | DEL-005 | AC-011 | VALIDATED |
| REQ-013 | FLOW-004 | DEL-006 | AC-012 | VALIDATED |
| REQ-014 | FLOW-004 | DEL-012 | AC-013 | VALIDATED |
| REQ-015 | FLOW-004 | DEL-012 | AC-014 | VALIDATED |
| REQ-016 | FLOW-004 | DEL-006, DEL-012 | AC-012, AC-013, AC-014 | VALIDATED |
| REQ-017 | FLOW-002, FLOW-004, FLOW-006 | DEL-008 | AC-015 | VALIDATED |
| REQ-018 | FLOW-002, FLOW-004, FLOW-006 | DEL-008 | AC-016 | VALIDATED |
| REQ-019 | FLOW-003, FLOW-006 | DEL-008 | AC-017 | VALIDATED |
| REQ-020 | FLOW-006 | DEL-008 | AC-018 | VALIDATED |
| REQ-021 | FLOW-001, FLOW-003 | DEL-002, DEL-005 | AC-019 | VALIDATED |
| REQ-022 | FLOW-001, FLOW-002, FLOW-004 | DEL-001, DEL-003, DEL-006 | AC-020 | VALIDATED |
| REQ-023 | FLOW-002, FLOW-004, FLOW-005 | DEL-011 | AC-021 | VALIDATED |
| REQ-024 | FLOW-002, FLOW-004, FLOW-005 | DEL-011 | AC-021 | VALIDATED |
| REQ-025 | FLOW-004 | DEL-010 | AC-022 | VALIDATED |
| REQ-028 | FLOW-002, FLOW-005, FLOW-007 | DEL-007 | AC-009 | VALIDATED |
| REQ-037 | FLOW-003, FLOW-005 | DEL-009 | AC-023 | VALIDATED_FOR_MVP |
| REQ-038 | FLOW-007 | DEL-009 | AC-024 | VALIDATED_FOR_MVP |
| REQ-039 | FLOW-003 | DEL-005 | AC-025 | VALIDATED_FOR_MVP |
| REQ-040 | FLOW-003 | DEL-005 | AC-026 | VALIDATED_FOR_MVP |
| REQ-041 | FLOW-004 | DEL-012 | AC-027 | EXCLUDED_FROM_MVP |
| REQ-042 | FLOW-007 | DEL-012 | AC-028 | EXCLUDED_FROM_MVP |
| REQ-043 | FLOW-006 | DEL-008 | AC-016, AC-017 | VALIDATED |
| REQ-044 | FLOW-002, FLOW-004 | DEL-008 | AC-029 | VALIDATED |
| REQ-045 | FLOW-004 | DEL-006 | AC-030 | VALIDATED |

# 16. Codegen Readiness Contract

## Code generation AI may implement

1. Next.js Web application for the MVP.
2. Supabase schema, RLS policies, Auth integration, Storage policies and Edge Functions consistent with this SDD.
3. Tenant Core, Department Manager, News Publishing, Subscription Manager, Access and Security, Storage Governance and API Contract Registry.
4. Public rendering only for published tenant scoped content.
5. Admin flows only for authenticated users with explicit RBAC permission.
6. Quota enforcement with transaction safety.
7. Rich Text rendering only with sanitization and escaping.
8. Audit baseline for critical operations.

## Code generation AI must not implement

1. Flutter mobile app.
2. Social feed, comments, likes, followers or moderation social.
3. Video upload, streaming, HLS or advanced media processing.
4. Realtime listeners.
5. Background queues or async workers.
6. Custom domain management unless a future decision adds it.
7. Free template builder or premium page builder.
8. Any pricing logic inside Department, Content, UX or public rendering modules.
9. Any operation that trusts tenant_id received directly from the client without server validation.
10. Any RLS policy treated as sufficient without Auth, RBAC and tenant context.

## Assumptions allowed

| Assumption | Boundary |
|------------|----------|
| Supabase Auth is the authentication provider | Allowed for MVP implementation unless project owner overrides before codegen |
| JWT includes user_id, tenant_id, role, session_id, issued_at and expires_at | Required by 07A closure |
| Plan Base can be active indefinitely | Allowed as non blocking business rule |
| Public content is readable only when status is published | Required |

## Assumptions forbidden

| Forbidden Assumption | Reason |
|----------------------|--------|
| Social is part of MVP | Explicitly excluded |
| Flutter is part of MVP | Explicitly future |
| Video or streaming is part of MVP | Explicitly excluded |
| Tenant can enforce quota directly | Violates Subscription Manager authority |
| Department module can know price | Violates billing isolation |
| Public routes may expose drafts | Violates public boundary |
| Rich Text may be rendered unsanitized | XSS risk |

## Required implementation boundaries

| Boundary | Rule |
|----------|------|
| Tenant boundary | Every scoped entity requires tenant_id |
| Security boundary | Default deny, explicit RBAC, Auth for private operations |
| Billing boundary | Subscription Manager is quota authority |
| Storage boundary | Tenant segregated paths only |
| API boundary | JSON contracts must be stable |
| Scope boundary | MVP must not absorb Expansion Layer |

# 17. Implementation Guardrails

| Category | Guardrail |
|----------|-----------|
| Security | Default deny for private operations |
| Security | Auth, RBAC and tenant context are mandatory before private mutation |
| Security | RLS is required but never sufficient alone |
| Tenant isolation | tenant_id is mandatory in scoped tables |
| Tenant isolation | Tenant context must be resolved server side |
| Storage | Files must use tenant scoped paths |
| Storage | Orphan files must be cleaned according to retention rules |
| Transaction | Quota validation and resource creation must be atomic |
| Transaction | Rollback must preserve quota and entity consistency |
| API | Edge Functions may orchestrate but must not centralize domain rules improperly |
| API | All APIs must use JSON contracts |
| UI | Public UI renders only published content |
| UI | Admin UI must hide or disable actions that RBAC denies |
| UI | Mobile web responsiveness must be validated |
| Scope | Flutter, social, realtime, streaming and jobs remain excluded |

# 18. Final Open Items

Only non blocking items are listed.

| Item | Impact | Owner | Future Phase |
|------|--------|-------|--------------|
| Valores comerciais finais dos planos | Medium | Product | Future commercial refinement |
| Política de cobrança integrada | Medium | Business | Future billing automation |
| Observabilidade avançada | Low | Engineering | Future operations |
| Custom domains | Low | Product and Engineering | Future routing expansion |
| Template livre premium | Low | Product | Future premium feature |

# 19. Final SDD Verdict

READY_WITH_NON_BLOCKING_NOTES

# 20. Final Instruction for Codegen AI

Use this document as the only authoritative MVP implementation contract.

Implement only the validated MVP Web scope described here.

Do not consult previous artifacts to reintroduce removed, blocked, future or experimental functionality.

Preserve tenant isolation, RBAC, RLS, storage segregation, quota transaction safety, JSON API contracts and public versus private access boundaries.

When a detail is not specified in this contract, do not infer it into the MVP. Mark it as an implementation question or defer it to governance.

FINAL VERDICT: READY_WITH_NON_BLOCKING_NOTES

NEXT PIPELINE ACTION: GENERATE_IMPLEMENTATION_PLAN

STATUS: FINAL SDD READY
