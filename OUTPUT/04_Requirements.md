---
pipeline_stage: 4
artifact: requirements
generated_by: RequirementClassifier
authoritative_level: high
scope: Mixed
contains_superseded_items: true
last_updated_from:
  - 00_Brainstorm.md
  - 01_Normalized.md
  - 02_ContextSegments.md
  - 03_Decisions.md
---

# INPUT VERIFICATION

| Filename | Role | Parsed Successfully | Contains Superseded Content | MVP Relevant |
|---|---|---|---|---|
| 04_RequirementClassifier.md | Agente de classificação determinística de requisitos | YES | NO | YES |
| 03_Decisions.md | Entrada obrigatória da etapa 04, contendo decisões validadas, bloqueios, riscos, invariantes e restrições | YES | YES | YES |
| pipeline_config.yaml | Configuração de representação da saída, com output_mode HUMAN_READABLE e structured_data_format MARKDOWN_TABLE | YES | NO | YES |
| README.md | Referência de pipeline, fluxo operacional e encadeamento obrigatório das etapas | YES | NO | YES |
| PipelineRules.md | Regras de governança herdadas das etapas anteriores | INHERITED_FROM_PRIOR_STAGE | NO | YES |

# 1. Requirement Registry

| Requirement ID | Type | Requirement | Scope | Priority | State |
|---|---|---|---|---|---|
| REQ-001 | TENANT | A solução deve operar em arquitetura multi tenant por igreja. | MVP | Critical | VALIDATED |
| REQ-002 | TENANT | Todo dado, identidade, branding e locale dependente de igreja deve possuir `tenant_id` obrigatório. | MVP | Critical | VALIDATED |
| REQ-003 | TENANT | O branding institucional deve ser resolvido por tenant. | MVP | High | VALIDATED |
| REQ-004 | TENANT | O idioma ou locale deve ser resolvido por tenant. | MVP | Medium | VALIDATED |
| REQ-005 | TECHNICAL | Deve existir middleware obrigatório para resolução de tenant antes de operações dependentes de escopo. | MVP | Critical | VALIDATED |
| REQ-006 | SECURITY | RLS deve ser obrigatório em dados multi tenant. | MVP | Critical | VALIDATED |
| REQ-007 | BILLING | O Subscription Manager deve centralizar planos, quotas e validação de consumo. | MVP | Critical | VALIDATED |
| REQ-008 | BILLING | Nenhum módulo funcional deve conhecer preço diretamente. | MVP | High | VALIDATED |
| REQ-009 | BILLING | Billing deve permanecer isolado dos domínios de conteúdo, departamentos e UX. | MVP | High | VALIDATED |
| REQ-010 | BILLING | Departamentos devem validar limites de plano por meio do Subscription Manager. | MVP | Critical | VALIDATED |
| REQ-011 | FUNCTIONAL | O MVP deve permitir gerenciamento de departamentos institucionais. | MVP | High | VALIDATED |
| REQ-012 | FUNCTIONAL | O MVP deve permitir páginas associadas a departamentos institucionais. | MVP | Medium | VALIDATED |
| REQ-013 | FUNCTIONAL | O MVP deve permitir publicação de notícias institucionais. | MVP | High | VALIDATED |
| REQ-014 | FUNCTIONAL | O MVP não deve incluir feed social, comentários, interações sociais ou moderação social. | MVP | High | VALIDATED |
| REQ-015 | FUNCTIONAL | O MVP não deve incluir vídeo, streaming ou mídia avançada. | MVP | High | VALIDATED |
| REQ-016 | FUNCTIONAL | Conteúdo institucional deve permanecer separado de funcionalidades sociais e de mídia avançada. | MVP | High | VALIDATED |
| REQ-017 | AUTHENTICATION | O mecanismo de autenticação precisa ser definido antes da consolidação de login, sessão e APIs privadas. | MVP | Critical | BLOCKED |
| REQ-018 | AUTHORIZATION | RBAC precisa ser definido antes da consolidação de autorização. | MVP | Critical | BLOCKED |
| REQ-019 | SECURITY | A fronteira entre acesso público e acesso autenticado precisa ser definida antes da renderização pública segura. | MVP | Critical | BLOCKED |
| REQ-020 | SECURITY | RLS não deve ser tratado como solução completa de segurança sem auth, RBAC e contexto de tenant. | MVP | Critical | VALIDATED |
| REQ-021 | TECHNICAL | A stack técnica do MVP deve utilizar Next.js. | MVP | High | VALIDATED |
| REQ-022 | TECHNICAL | A stack técnica do MVP deve utilizar Supabase. | MVP | High | VALIDATED |
| REQ-023 | TECHNICAL | Edge Functions podem ser usadas como parte da plataforma técnica, mas não devem concentrar regra de domínio indevidamente. | MVP | Medium | VALIDATED |
| REQ-024 | TECHNICAL | Contratos JSON devem ser preservados como padrão técnico de APIs. | MVP | High | VALIDATED |
| REQ-025 | STORAGE | Storage deve respeitar segregação por tenant, mas buckets, políticas e limites ainda precisam ser definidos. | MVP | High | UNVALIDATED |
| REQ-026 | TECHNICAL | Feature flags devem permanecer fora do MVP até que exista domínio isolado ou decisão explícita de escopo. | Future | Medium | UNVALIDATED |
| REQ-027 | TECHNICAL | A infraestrutura deve sustentar a execução técnica sem carregar regra de negócio. | MVP | High | VALIDATED |
| REQ-028 | SCALABILITY | O domínio de departamentos deve evitar crescimento descontrolado por meio de quota centralizada. | MVP | High | VALIDATED |
| REQ-029 | SCALABILITY | Quotas não devem ser inferidas diretamente pelo tenant. | MVP | High | VALIDATED |
| REQ-030 | BUSINESS | Regras comerciais e limites operacionais devem ser tratados como estado governado por assinatura. | MVP | High | VALIDATED |
| REQ-031 | BUSINESS | UX não deve pertencer ao domínio Subscription Governance. | MVP | Medium | VALIDATED |
| REQ-032 | AUTHENTICATION | Auth é dependência de billing, segurança e publicação, mas permanece pendente. | MVP | Critical | BLOCKED |
| REQ-033 | TECHNICAL | Flutter e mobile devem permanecer fora do MVP. | Future | Medium | FUTURE |
| REQ-034 | FUNCTIONAL | Funcionalidades sociais devem permanecer fora do MVP e ser tratadas como expansão futura. | Future | Medium | FUTURE |
| REQ-035 | FUNCTIONAL | Streaming deve permanecer removido do MVP. | Future | High | FUTURE |
| REQ-036 | TECHNICAL | A Expansion Layer não deve contaminar escopo, modelagem ou entrega inicial do MVP. | MVP | High | VALIDATED |
| REQ-037 | PERFORMANCE | Requisitos de performance ainda não possuem métricas, limites ou SLAs definidos. | MVP | Medium | UNVALIDATED |
| REQ-038 | OBSERVABILITY | Observabilidade ainda não possui eventos, métricas, trilhas de auditoria ou alertas definidos. | MVP | Medium | UNVALIDATED |
| REQ-039 | NON_FUNCTIONAL | SEO ainda não possui critérios verificáveis definidos. | MVP | Low | UNVALIDATED |
| REQ-040 | NON_FUNCTIONAL | Responsividade mobile web ainda não possui critério explícito, apesar de mobile nativo estar fora do MVP. | MVP | Medium | UNVALIDATED |
| REQ-041 | SCALABILITY | Realtime não deve ser assumido até decisão explícita. | MVP | Medium | BLOCKED |
| REQ-042 | TECHNICAL | Jobs assíncronos não devem ser assumidos até decisão explícita. | MVP | Medium | BLOCKED |
| REQ-043 | SECURITY | JWT claims não devem ser assumidas até definição de autenticação, sessão e tenant context. | MVP | Critical | BLOCKED |
| REQ-044 | SECURITY | Rate limiting não possui regra explícita e deve permanecer como lacuna de segurança. | MVP | Medium | UNVALIDATED |
| REQ-045 | SECURITY | XSS protection não possui regra explícita e deve permanecer como requisito técnico a validar. | MVP | Medium | UNVALIDATED |

# 2. Requirement Traceability

| Requirement ID | Source Decision | Business Rule | Architectural Constraint |
|---|---|---|---|
| REQ-001 | DEC-001 | INV-001 | CON-003, CON-004 |
| REQ-002 | DEC-002 | INV-002 | CON-003, CON-004 |
| REQ-003 | DEC-003 | INV-003 | CON-003 |
| REQ-004 | DEC-004 | INV-004 | CON-003 |
| REQ-005 | DEC-005 | INV-001, INV-002 | CON-003 |
| REQ-006 | DEC-006 | INV-011 | CON-004 |
| REQ-007 | DEC-007 | INV-005 | CON-005 |
| REQ-008 | DEC-008 | INV-006 | CON-006 |
| REQ-009 | DEC-009 | INV-005, INV-006 | CON-006 |
| REQ-010 | DEC-010 | INV-007 | CON-005 |
| REQ-011 | DEC-011 | INV-007 | CON-005 |
| REQ-012 | DEC-012 | INV-008 | CON-012 |
| REQ-013 | DEC-013 | INV-008 | CON-003, CON-011 |
| REQ-014 | DEC-014 | INV-008, INV-010 | CON-012 |
| REQ-015 | DEC-015 | INV-009, INV-010 | CON-012 |
| REQ-016 | DEC-016 | INV-008, INV-009 | CON-012 |
| REQ-017 | DEC-017, DEC-032 | INV-011 | CON-010, CON-011 |
| REQ-018 | DEC-018 | INV-011 | CON-010 |
| REQ-019 | DEC-019 | INV-011 | CON-011 |
| REQ-020 | DEC-020 | INV-011 | CON-004, CON-010, CON-011 |
| REQ-021 | DEC-021 | INV-010 | CON-001 |
| REQ-022 | DEC-022 | INV-011 | CON-002, CON-004 |
| REQ-023 | DEC-023 | INV-010 | CON-007, CON-008 |
| REQ-024 | DEC-024 | INV-010 | CON-008 |
| REQ-025 | DEC-025 | INV-002 | CON-009 |
| REQ-026 | DEC-026 | INV-010 | CON-012 |
| REQ-027 | DEC-027 | INV-010 | CON-007 |
| REQ-028 | DEC-028 | INV-007 | CON-005 |
| REQ-029 | DEC-029 | INV-005 | CON-005 |
| REQ-030 | DEC-030 | INV-005 | CON-005, CON-006 |
| REQ-031 | DEC-031 | INV-006 | CON-006 |
| REQ-032 | DEC-032 | INV-011 | CON-010, CON-011 |
| REQ-033 | DEC-033 | INV-010 | CON-012 |
| REQ-034 | DEC-034 | INV-008, INV-010 | CON-012 |
| REQ-035 | DEC-035 | INV-009, INV-010 | CON-012 |
| REQ-036 | DEC-036 | INV-010 | CON-012 |
| REQ-037 | RISK-004 | INV-005, INV-007 | CON-005 |
| REQ-038 | GOV-001, GOV-003 | INV-011 | CON-010, CON-011 |
| REQ-039 | DEC-021 | INV-008 | CON-001 |
| REQ-040 | DEC-033 | INV-010 | CON-012 |
| REQ-041 | RISK-008 | INV-010 | CON-012 |
| REQ-042 | RISK-009 | INV-010 | CON-007 |
| REQ-043 | UND-010 | INV-011 | CON-010, CON-011 |
| REQ-044 | SEC-008 | INV-011 | CON-008 |
| REQ-045 | SEC-005, SEC-008 | INV-011 | CON-001, CON-008 |

# 3. Functional Requirements

| Requirement ID | Functional Requirement | Scope | Validation Path | State |
|---|---|---|---|---|
| REQ-011 | Permitir gerenciamento de departamentos institucionais no MVP. | MVP | Verificar existência de fluxo funcional para criar, consultar, atualizar e remover departamentos, respeitando quota centralizada. | VALIDATED |
| REQ-012 | Permitir páginas associadas a departamentos institucionais. | MVP | Verificar associação entre departamento, tenant e página institucional. | VALIDATED |
| REQ-013 | Permitir publicação de notícias institucionais. | MVP | Verificar criação, listagem e renderização de notícias institucionais vinculadas ao tenant. | VALIDATED |
| REQ-014 | Excluir funcionalidades sociais do MVP. | MVP | Verificar ausência de feed social, comentários, reações, seguidores e moderação social. | VALIDATED |
| REQ-015 | Excluir vídeo, streaming e mídia avançada do MVP. | MVP | Verificar ausência de upload ou entrega de vídeo, live streaming e recursos avançados de mídia. | VALIDATED |
| REQ-016 | Manter conteúdo institucional separado de social e mídia avançada. | MVP | Verificar fronteiras funcionais entre Content Publishing e Expansion Layer. | VALIDATED |

# 4. Non-Functional Requirements

| Requirement ID | Category | Requirement | Scope | Validation Path | State |
|---|---|---|---|---|---|
| REQ-028 | Scalability | Departamentos devem usar quota centralizada para evitar crescimento descontrolado. | MVP | Testar criação acima do limite permitido pelo Subscription Manager. | VALIDATED |
| REQ-037 | Performance | Métricas de performance, limites de latência, throughput e SLAs ainda precisam ser definidos. | MVP | Definir métricas antes de transformar em requisito validado. | UNVALIDATED |
| REQ-039 | SEO | Critérios de SEO ainda não foram definidos. | MVP | Definir indexação, metadados, rotas públicas e conteúdo canônico. | UNVALIDATED |
| REQ-040 | Mobile Responsiveness | Responsividade mobile web precisa ser validada separadamente de mobile nativo. | MVP | Definir breakpoints, critérios de layout e testes mínimos. | UNVALIDATED |
| REQ-041 | Realtime | Realtime não deve ser usado ou exigido sem decisão explícita. | MVP | Bloquear requisitos de realtime até decisão de arquitetura. | BLOCKED |
| REQ-042 | Async Processing | Jobs assíncronos não devem ser usados ou exigidos sem decisão explícita. | MVP | Bloquear requisitos de filas, workers e retries até decisão. | BLOCKED |
| REQ-038 | Observability | Observabilidade precisa de eventos, métricas, auditoria e alertas definidos. | MVP | Definir trilhas de auditoria e eventos mínimos por domínio. | UNVALIDATED |
| REQ-024 | API Consistency | APIs devem preservar contratos JSON. | MVP | Validar contratos de entrada e saída em endpoints. | VALIDATED |

# 5. Security Requirements

| Requirement ID | Security Area | Requirement | Scope | Validation Path | State |
|---|---|---|---|---|---|
| REQ-001 | Tenant Isolation | Cada igreja deve operar em tenant isolado. | MVP | Validar isolamento lógico por `tenant_id`. | VALIDATED |
| REQ-002 | Tenant Boundary | `tenant_id` deve ser obrigatório em dados e escopos institucionais. | MVP | Verificar presença de `tenant_id` em entidades multi tenant. | VALIDATED |
| REQ-005 | Tenant Resolution | Middleware deve resolver tenant antes das operações dependentes de escopo. | MVP | Testar resolução por domínio, rota ou contexto definido. | VALIDATED |
| REQ-006 | RLS | RLS deve ser obrigatório para isolamento de dados multi tenant. | MVP | Validar políticas RLS por tabela multi tenant. | VALIDATED |
| REQ-020 | Defense Boundary | RLS não deve ser considerado suficiente sem auth, RBAC e tenant context. | MVP | Impedir aprovação de segurança baseada apenas em RLS. | VALIDATED |
| REQ-017 | Authentication | O mecanismo de autenticação precisa ser definido. | MVP | Definir provedor, sessão, login, logout e recuperação de acesso. | BLOCKED |
| REQ-018 | Authorization | RBAC precisa ser definido. | MVP | Definir papéis, permissões, ownership e matriz de acesso. | BLOCKED |
| REQ-019 | Public Private Boundary | A separação entre público e autenticado precisa ser definida. | MVP | Classificar rotas, dados e APIs como públicos ou privados. | BLOCKED |
| REQ-043 | JWT Claims | JWT claims não podem ser assumidas até definição de auth e tenant context. | MVP | Definir claims mínimas, origem, assinatura e uso em RLS. | BLOCKED |
| REQ-044 | Rate Limiting | Rate limiting precisa ser validado para APIs expostas. | MVP | Definir limites por IP, usuário, tenant ou endpoint. | UNVALIDATED |
| REQ-045 | XSS Protection | Proteção contra XSS precisa ser validada para conteúdo renderizado. | MVP | Definir sanitização, escaping e política para HTML ou Markdown. | UNVALIDATED |
| REQ-025 | Storage Security | Storage precisa respeitar segregação por tenant, mas políticas ainda estão indefinidas. | MVP | Definir buckets, paths, permissões e limites. | UNVALIDATED |

# 6. Technical Requirements

| Requirement ID | Technical Area | Requirement | Scope | Validation Path | State |
|---|---|---|---|---|---|
| REQ-021 | Frontend | A stack técnica do MVP deve utilizar Next.js. | MVP | Verificar decisão de stack no specification stage. | VALIDATED |
| REQ-022 | Backend and Data | A stack técnica do MVP deve utilizar Supabase. | MVP | Verificar uso de Supabase como backend e dados. | VALIDATED |
| REQ-023 | Edge Functions | Edge Functions são permitidas, mas não devem absorver domínio indevidamente. | MVP | Validar que funções de borda não concentram regra de negócio central. | VALIDATED |
| REQ-024 | API Contracts | Contratos JSON devem ser preservados como padrão técnico. | MVP | Verificar consistência de schema de entrada e saída. | VALIDATED |
| REQ-005 | Middleware | Middleware deve resolver tenant. | MVP | Validar resolução antes do acesso a recursos escopados. | VALIDATED |
| REQ-025 | Storage | Storage deve ser segregado por tenant, mas política ainda não está definida. | MVP | Definir buckets, permissões, naming e quota. | UNVALIDATED |
| REQ-026 | Feature Flags | Feature flags não devem entrar no MVP sem domínio isolado. | Future | Criar decisão explícita antes de uso. | UNVALIDATED |
| REQ-027 | Infrastructure Boundary | Infraestrutura não deve conter regra de negócio. | MVP | Validar separação entre infraestrutura, domínio e orquestração técnica. | VALIDATED |
| REQ-036 | Expansion Layer | Expansion Layer não deve afetar modelagem inicial. | MVP | Auditar escopo para impedir contaminação por mobile, social, vídeo ou streaming. | VALIDATED |
| REQ-039 | SSR Strategy | Estratégia SSR, SSG ou dinâmica ainda não foi definida para páginas públicas por tenant. | MVP | Definir estratégia de renderização por rota e tipo de conteúdo. | UNVALIDATED |

# 7. Business Requirements

| Requirement ID | Business Area | Requirement | Scope | Validation Path | State |
|---|---|---|---|---|---|
| REQ-007 | Subscription Governance | O Subscription Manager deve centralizar planos, quotas e validação de consumo. | MVP | Validar que módulos consultam autoridade única de quota. | VALIDATED |
| REQ-008 | Pricing Isolation | Módulos funcionais não devem conhecer preço. | MVP | Verificar ausência de regra de preço em departamentos, conteúdo e UX. | VALIDATED |
| REQ-009 | Billing Boundary | Billing deve permanecer isolado de conteúdo, departamentos e UX. | MVP | Validar dependências entre módulos. | VALIDATED |
| REQ-010 | Quotas | Departamentos devem respeitar quotas via Subscription Manager. | MVP | Testar criação de departamento abaixo, no limite e acima da quota. | VALIDATED |
| REQ-029 | Quota Authority | Quotas não devem ser inferidas diretamente pelo tenant. | MVP | Verificar que tenant não calcula nem impõe quota isoladamente. | VALIDATED |
| REQ-030 | Entitlement State | Regras comerciais e limites operacionais devem ser tratados como estado governado por assinatura. | MVP | Validar fonte de verdade de limites operacionais. | VALIDATED |
| REQ-031 | UX Boundary | UX não pertence ao domínio Subscription Governance. | MVP | Verificar que UX consome estados permitidos, sem conter regra comercial. | VALIDATED |
| REQ-032 | Auth Dependency | Billing operacional depende de autenticação ainda não definida. | MVP | Bloquear consolidação operacional até auth ser definido. | BLOCKED |
| REQ-037 | Plan Values | Valores exatos de plano, quota, upgrade, downgrade, expiração e cobrança ainda não foram definidos. | MVP | Coletar decisão comercial explícita. | UNVALIDATED |

# 8. Dependency Validation

| Dependency ID | Dependency | Impacted Requirements | Status | Required Action |
|---|---|---|---|---|
| DEP-001 | Mecanismo de autenticação | REQ-017, REQ-032, REQ-043 | MISSING | Definir provedor, fluxo de login, sessão, logout e recuperação. |
| DEP-002 | Matriz RBAC | REQ-018, REQ-020, REQ-043 | MISSING | Definir papéis, permissões, ownership e regras por tenant. |
| DEP-003 | Fronteira público versus autenticado | REQ-019, REQ-013, REQ-039 | MISSING | Classificar rotas, dados, páginas e APIs. |
| DEP-004 | JWT claims | REQ-043, REQ-006, REQ-020 | MISSING | Definir claims, tenant context e uso nas políticas RLS. |
| DEP-005 | Políticas de storage | REQ-025 | MISSING | Definir buckets, paths, permissões, limites e segregação. |
| DEP-006 | Valores de quota por plano | REQ-007, REQ-010, REQ-028, REQ-037 | MISSING | Definir limites exatos por plano. |
| DEP-007 | Upgrade, downgrade e expiração | REQ-030, REQ-037 | MISSING | Definir regras comerciais explícitas. |
| DEP-008 | Payment handling | REQ-007, REQ-030, REQ-037 | MISSING | Definir se cobrança será manual, externa ou integrada. |
| DEP-009 | Transação de quota e criação de departamento | REQ-010, REQ-028 | MISSING | Definir operação transacional ou mecanismo de consistência. |
| DEP-010 | Estratégia de rollback | REQ-010, REQ-013, REQ-025 | MISSING | Definir rollback para falhas em criação, publicação e storage. |
| DEP-011 | Estratégia de retry | REQ-042 | MISSING | Definir antes de aceitar jobs assíncronos ou integrações externas. |
| DEP-012 | Ownership de conteúdo | REQ-012, REQ-013, REQ-018 | MISSING | Definir responsável por departamento, página e notícia. |
| DEP-013 | Rate limiting | REQ-044 | MISSING | Definir limites de uso por rota, tenant, usuário ou origem. |
| DEP-014 | Proteção XSS | REQ-045 | MISSING | Definir política de sanitização e escaping de conteúdo. |
| DEP-015 | Observabilidade | REQ-038 | MISSING | Definir logs, métricas, eventos, auditoria e alertas. |

# 9. Requirement Gaps

| Gap ID | Gap | Impact | Related Requirements | Severity | State |
|---|---|---|---|---|---|
| GAP-001 | Auth não definido. | Bloqueia login, sessão, APIs privadas, billing operacional e claims. | REQ-017, REQ-032, REQ-043 | Critical | BLOCKED |
| GAP-002 | RBAC não definido. | Bloqueia autorização segura e ownership. | REQ-018 | Critical | BLOCKED |
| GAP-003 | Público versus autenticado indefinido. | Pode expor dados privados em páginas públicas. | REQ-019 | Critical | BLOCKED |
| GAP-004 | JWT claims indefinidas. | Bloqueia uso seguro de RLS com contexto de usuário e tenant. | REQ-043 | Critical | BLOCKED |
| GAP-005 | Storage sem política explícita. | Pode permitir acesso cruzado a arquivos entre tenants. | REQ-025 | High | UNVALIDATED |
| GAP-006 | Quotas sem valores explícitos. | Impede validação determinística de consumo. | REQ-007, REQ-010, REQ-028, REQ-037 | High | UNVALIDATED |
| GAP-007 | Upgrade, downgrade e expiração não definidos. | Impede consolidar regras comerciais completas. | REQ-030, REQ-037 | Medium | UNVALIDATED |
| GAP-008 | Payment handling ausente. | Impede validar cobrança operacional. | REQ-007, REQ-030 | Medium | UNVALIDATED |
| GAP-009 | Ausência de rollback. | Pode deixar quota, publicação ou storage inconsistentes. | REQ-010, REQ-013, REQ-025 | High | UNVALIDATED |
| GAP-010 | Ausência de retry strategy. | Bloqueia adoção segura de jobs assíncronos. | REQ-042 | Medium | BLOCKED |
| GAP-011 | Ownership de conteúdo indefinido. | Bloqueia permissões por departamento e responsabilidade editorial. | REQ-012, REQ-013, REQ-018 | High | UNVALIDATED |
| GAP-012 | Performance sem métricas. | Não há validação objetiva de desempenho. | REQ-037 | Medium | UNVALIDATED |
| GAP-013 | SEO sem critérios. | Não há validação objetiva de indexação e metadados. | REQ-039 | Low | UNVALIDATED |
| GAP-014 | Realtime não decidido. | Qualquer uso de realtime seria especulativo. | REQ-041 | Medium | BLOCKED |
| GAP-015 | Jobs assíncronos não decididos. | Qualquer fila, worker ou retry seria especulativo. | REQ-042 | Medium | BLOCKED |
| GAP-016 | XSS protection não detalhada. | Conteúdo institucional pode criar risco em renderização pública. | REQ-045 | Medium | UNVALIDATED |
| GAP-017 | Rate limiting não detalhado. | APIs públicas ou autenticadas podem ficar expostas a abuso. | REQ-044 | Medium | UNVALIDATED |
| GAP-018 | Feature flags sem domínio isolado. | Pode contaminar escopo futuro e MVP. | REQ-026 | Medium | UNVALIDATED |

# 10. Machine-Consumable Requirement Set

| Key | Value |
|---|---|
| requirements.scope | Mixed |
| requirements.output_mode | HUMAN_READABLE |
| requirements.structured_data_format | MARKDOWN_TABLE |
| tenant.multi_tenant_required | true |
| tenant.tenant_id_required | true |
| tenant.branding_by_tenant | true |
| tenant.locale_by_tenant | true |
| tenant.resolution_required | middleware |
| security.rls_required | true |
| security.rls_sufficient_alone | false |
| security.auth_defined | false |
| security.auth_requirement_state | BLOCKED |
| security.rbac_defined | false |
| security.rbac_requirement_state | BLOCKED |
| security.public_private_boundary_defined | false |
| security.public_private_boundary_state | BLOCKED |
| security.jwt_claims_defined | false |
| security.jwt_claims_state | BLOCKED |
| security.rate_limiting_defined | false |
| security.rate_limiting_state | UNVALIDATED |
| security.xss_protection_defined | false |
| security.xss_protection_state | UNVALIDATED |
| billing.subscription_manager_required | true |
| billing.quota_authority | subscription_manager |
| billing.modules_may_know_price | false |
| billing.plan_values_defined | false |
| billing.upgrade_downgrade_defined | false |
| billing.payment_handling_defined | false |
| department.in_mvp | true |
| department.must_respect_quota | true |
| department.quota_transaction_defined | false |
| content.news_in_mvp | true |
| content.department_pages_in_mvp | true |
| content.social_in_mvp | false |
| content.video_in_mvp | false |
| content.streaming_in_mvp | false |
| content.ownership_defined | false |
| infrastructure.frontend | Next.js |
| infrastructure.backend | Supabase |
| infrastructure.edge_functions_allowed | true |
| infrastructure.edge_functions_domain_logic_allowed | false |
| infrastructure.business_logic_in_infra_allowed | false |
| api.contract_format | JSON |
| storage.tenant_segregation_required | true |
| storage.policy_defined | false |
| storage.requirement_state | UNVALIDATED |
| feature_flags.domain_defined | false |
| feature_flags.requirement_state | UNVALIDATED |
| mobile.native_mobile_in_mvp | false |
| expansion_layer.allowed_to_affect_mvp | false |
| realtime.defined | false |
| realtime.requirement_state | BLOCKED |
| async_jobs.defined | false |
| async_jobs.requirement_state | BLOCKED |
| observability.defined | false |
| observability.requirement_state | UNVALIDATED |
| seo.defined | false |
| seo.requirement_state | UNVALIDATED |
| performance.metrics_defined | false |
| performance.requirement_state | UNVALIDATED |
| blockers.authentication | true |
| blockers.authorization_rbac | true |
| blockers.public_private_boundary | true |
| blockers.jwt_claims | true |
| blockers.realtime | true |
| blockers.async_jobs | true |
| unresolved.storage_policy | true |
| unresolved.quota_values | true |
| unresolved.payment_handling | true |
| unresolved.rollback_strategy | true |
| unresolved.retry_strategy | true |
| unresolved.content_ownership | true |

STATUS: REQUIREMENT_CLASSIFICATION_COMPLETED  
OUTPUT_ETAPA_4: VALIDATED
