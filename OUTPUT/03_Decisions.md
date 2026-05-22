---
pipeline_stage: 3
artifact: decisions
generated_by: DecisionExtractor
authoritative_level: high
scope: Mixed
contains_superseded_items: true
last_updated_from:
  - 00_Brainstorm.md
  - 01_Normalized.md
  - 02_ContextSegments.md
---

# INPUT VERIFICATION

| Filename | Role | Parsed Successfully | Contains Superseded Content | MVP Relevant |
|---|---|---|---|---|
| 03_DecisionExtractor.md | Agente de extração determinística de decisões | YES | NO | YES |
| 02_ContextSegments.md | Entrada obrigatória da etapa 03, contendo segmentos de contexto arquitetural | YES | YES | YES |
| pipeline_config.yaml | Configuração de representação de saída | YES | NO | YES |
| README.md | Referência de pipeline e fluxo operacional do SSK | YES | NO | YES |
| PipelineRules.md | Regras de governança herdadas da etapa anterior, referenciadas em 02_ContextSegments.md | INHERITED_FROM_PRIOR_STAGE | NO | YES |

# 1. Decision Registry

| Decision ID | Type | Decision | Confidence | State |
|---|---|---|---|---|
| DEC-001 | TENANT | A solução deve operar em arquitetura multi tenant por igreja. | EXPLICIT | ACTIVE |
| DEC-002 | TENANT | `tenant_id` é obrigatório para isolar identidade, dados, branding e locale por igreja. | EXPLICIT | ACTIVE |
| DEC-003 | TENANT | Branding deve ser definido por tenant. | EXPLICIT | ACTIVE |
| DEC-004 | TENANT | Idioma deve ser definido por tenant. | EXPLICIT | ACTIVE |
| DEC-005 | API | Middleware é obrigatório para resolução de tenant. | EXPLICIT | ACTIVE |
| DEC-006 | SECURITY | RLS é obrigatório para isolamento entre tenants. | EXPLICIT | ACTIVE |
| DEC-007 | BILLING | Subscription Manager deve centralizar planos, quotas e validação de consumo. | EXPLICIT | ACTIVE |
| DEC-008 | BILLING | Nenhum módulo funcional deve conhecer diretamente preço ou regra comercial de cobrança. | EXPLICIT | ACTIVE |
| DEC-009 | BILLING | Billing deve permanecer isolado dos módulos de conteúdo, departamentos e UX. | STRONG_SIGNAL | ACTIVE |
| DEC-010 | BILLING | Departamentos devem respeitar quotas controladas pelo Subscription Manager. | EXPLICIT | ACTIVE |
| DEC-011 | BUSINESS | O MVP deve incluir gerenciamento de departamentos institucionais. | EXPLICIT | ACTIVE |
| DEC-012 | BUSINESS | O MVP deve incluir páginas associadas a departamentos. | STRONG_SIGNAL | ACTIVE |
| DEC-013 | CONTENT DELIVERY | O MVP deve incluir publicação de notícias institucionais. | EXPLICIT | ACTIVE |
| DEC-014 | CONTENT DELIVERY | O MVP não deve incluir funcionalidades sociais. | EXPLICIT | ACTIVE |
| DEC-015 | CONTENT DELIVERY | O MVP não deve incluir vídeo, streaming ou mídia avançada. | EXPLICIT | ACTIVE |
| DEC-016 | CONTENT DELIVERY | Conteúdo institucional deve ser separado de comentários, social e mídia avançada. | STRONG_SIGNAL | ACTIVE |
| DEC-017 | SECURITY | Autenticação faz parte do domínio Access & Security, mas seu mecanismo ainda está indefinido. | EXPLICIT | UNVALIDATED |
| DEC-018 | AUTHORIZATION | RBAC está ausente e precisa ser definido antes de consolidar fronteiras seguras. | EXPLICIT | BLOCKED |
| DEC-019 | SECURITY | A fronteira entre acesso público e acesso autenticado está indefinida. | EXPLICIT | BLOCKED |
| DEC-020 | SECURITY | RLS não deve ser assumido como solução completa de segurança sem auth, RBAC e tenant context. | STRONG_SIGNAL | ACTIVE |
| DEC-021 | INFRASTRUCTURE | A stack técnica do MVP deve utilizar Next.js. | EXPLICIT | ACTIVE |
| DEC-022 | INFRASTRUCTURE | A stack técnica do MVP deve utilizar Supabase. | EXPLICIT | ACTIVE |
| DEC-023 | INFRASTRUCTURE | Edge Functions fazem parte da plataforma técnica, mas não devem absorver domínio indevidamente. | STRONG_SIGNAL | ACTIVE |
| DEC-024 | API | Contratos JSON são parte da plataforma técnica. | EXPLICIT | ACTIVE |
| DEC-025 | STORAGE | Storage é dependência técnica de mídia e segregação, mas suas regras ainda não estão suficientemente detalhadas. | STRONG_SIGNAL | UNVALIDATED |
| DEC-026 | FEATURE FLAG | Feature flags foram identificadas como domínio necessário para expansão futura, mas ainda não estão isoladas. | EXPLICIT | UNVALIDATED |
| DEC-027 | DEPLOYMENT | A infraestrutura deve sustentar execução técnica sem carregar regras de negócio. | STRONG_SIGNAL | ACTIVE |
| DEC-028 | SCALABILITY | O domínio de departamentos deve evitar explosão de departamentos por falta de quota centralizada. | STRONG_SIGNAL | ACTIVE |
| DEC-029 | SCALABILITY | Quotas não devem ser inferidas diretamente pelo tenant. | EXPLICIT | ACTIVE |
| DEC-030 | STATE MANAGEMENT | Regras comerciais e limites operacionais devem ser tratados como estado governado por assinatura. | STRONG_SIGNAL | ACTIVE |
| DEC-031 | UX | UX não pertence ao domínio Subscription Governance. | EXPLICIT | ACTIVE |
| DEC-032 | AUTHENTICATION | Auth é dependência de billing, segurança e publicação, mas sua solução permanece pendente. | STRONG_SIGNAL | BLOCKED |
| DEC-033 | DEPLOYMENT | Flutter e mobile devem permanecer fora do MVP. | EXPLICIT | FUTURE |
| DEC-034 | CONTENT DELIVERY | Social deve permanecer fora do MVP e ser tratado como expansão futura. | EXPLICIT | FUTURE |
| DEC-035 | CONTENT DELIVERY | Streaming foi removido do MVP. | EXPLICIT | SUPERSEDED |
| DEC-036 | ARCHITECTURE | A camada Expansion Layer não deve contaminar o escopo inicial do MVP. | EXPLICIT | ACTIVE |

# 2. Business Invariants

| Invariant ID | Invariant | Source Segment | Scope | State |
|---|---|---|---|---|
| INV-001 | Toda igreja deve operar dentro de um tenant isolado. | SEG-001 | MVP | ACTIVE |
| INV-002 | `tenant_id` é obrigatório para dados, identidade e escopo institucional. | SEG-001 | MVP | ACTIVE |
| INV-003 | Branding deve variar por tenant. | SEG-001 | MVP | ACTIVE |
| INV-004 | Locale deve variar por tenant. | SEG-001 | MVP | ACTIVE |
| INV-005 | Billing e quotas devem ser centralizados no Subscription Manager. | SEG-002 | MVP | ACTIVE |
| INV-006 | Nenhum módulo funcional deve conhecer preço. | SEG-002 | MVP | ACTIVE |
| INV-007 | Departamentos devem respeitar limites de plano. | SEG-004 | MVP | ACTIVE |
| INV-008 | Conteúdo do MVP é institucional, não social. | SEG-003 | MVP | ACTIVE |
| INV-009 | Vídeo, streaming e mídia avançada não pertencem ao MVP. | SEG-003, SEG-007 | MVP | ACTIVE |
| INV-010 | Funcionalidades futuras não devem contaminar modelagem e entrega inicial. | SEG-007 | Mixed | ACTIVE |
| INV-011 | RLS é obrigatório para isolamento, mas não substitui autenticação, autorização e contexto de tenant. | SEG-005 | MVP | ACTIVE |

# 3. Architectural Constraints

| Constraint ID | Category | Constraint | Affected Area | State |
|---|---|---|---|---|
| CON-001 | Infraestrutura | Next.js definido como stack de frontend. | Infrastructure Platform | ACTIVE |
| CON-002 | Infraestrutura | Supabase definido como plataforma backend e dados. | Infrastructure Platform | ACTIVE |
| CON-003 | API | Middleware obrigatório para resolução de tenant. | Tenant Core, APIs | ACTIVE |
| CON-004 | Security | RLS obrigatório para isolamento de dados. | Tenant Core, Access & Security | ACTIVE |
| CON-005 | Billing | Subscription Manager deve validar quotas e consumo. | Subscription Governance | ACTIVE |
| CON-006 | Billing | Módulos de domínio não podem consultar preço diretamente. | Departments, Content, UX | ACTIVE |
| CON-007 | Architecture | Infrastructure Platform não deve conter regra de negócio. | Infrastructure Platform | ACTIVE |
| CON-008 | API | Contratos JSON devem ser preservados como padrão técnico. | APIs | ACTIVE |
| CON-009 | Storage | Storage deve respeitar segregação por tenant. | Storage, Content | UNVALIDATED |
| CON-010 | Auth | RBAC precisa ser definido antes da consolidação de autorização. | Access & Security | BLOCKED |
| CON-011 | Auth | A separação entre rotas públicas e autenticadas precisa ser definida. | Public Rendering, APIs | BLOCKED |
| CON-012 | Scope | Flutter, social, vídeo e streaming não devem entrar no MVP. | Expansion Layer | ACTIVE |

# 4. Security-Critical Decisions

| Security Decision ID | Decision | Criticality | Risk If Violated | State |
|---|---|---|---|---|
| SEC-001 | RLS é obrigatório em dados multi tenant. | Critical | Vazamento de dados entre igrejas. | ACTIVE |
| SEC-002 | Middleware deve resolver tenant antes de operações dependentes de escopo. | Critical | Operações podem ocorrer no tenant errado. | ACTIVE |
| SEC-003 | `tenant_id` deve ser tratado como fronteira de isolamento. | Critical | Exposição cruzada de dados institucionais. | ACTIVE |
| SEC-004 | RBAC ainda não existe. | Critical | Usuários podem receber permissões excessivas ou indefinidas. | BLOCKED |
| SEC-005 | Público versus autenticado está indefinido. | Critical | Dados privados podem ser expostos em rendering público. | BLOCKED |
| SEC-006 | RLS não deve ser considerado suficiente sem auth e tenant context. | High | Falsa sensação de segurança. | ACTIVE |
| SEC-007 | Storage precisa de regra explícita de segregação por tenant. | High | Arquivos de uma igreja podem ser acessados por outra. | UNVALIDATED |
| SEC-008 | APIs devem respeitar tenant context e auth boundaries. | Critical | Bypass de isolamento via endpoint. | UNVALIDATED |

# 5. Scalability and Concurrency Risks

| Risk ID | Risk Type | Description | Impacted Modules | Severity | State |
|---|---|---|---|---|---|
| RISK-001 | Quota Enforcement | Departamentos podem duplicar validação de limites se não chamarem Subscription Manager. | Departments, Subscription | High | ACTIVE |
| RISK-002 | Transactional Consistency | Criação de departamento e consumo de quota podem divergir sem operação transacional. | Departments, Billing | High | UNVALIDATED |
| RISK-003 | Tenant Resolution | Middleware pode resolver tenant incorretamente sob múltiplos domínios ou rotas públicas. | Tenant Core, Public Rendering | Critical | UNVALIDATED |
| RISK-004 | Race Condition | Duas operações simultâneas podem ultrapassar limites de plano. | Subscription, APIs | High | UNVALIDATED |
| RISK-005 | Storage Growth | Publicação pode crescer em volume de mídia sem limite formal de storage. | Content, Storage | Medium | UNVALIDATED |
| RISK-006 | Platform Coupling | Edge Functions podem absorver regras de domínio. | Infrastructure, APIs | Medium | ACTIVE |
| RISK-007 | Scope Creep | Social, vídeo, streaming e Flutter podem retornar antes da hora. | Expansion, Content | High | ACTIVE |
| RISK-008 | Realtime Risk | Não há decisão explícita sobre realtime, portanto qualquer uso seria inferido. | Content, UX | Medium | BLOCKED |
| RISK-009 | Async Risk | Não há decisão explícita sobre jobs assíncronos para publicação, billing ou mídia. | Content, Billing, Storage | Medium | BLOCKED |

# 6. Unresolved Decisions

| Unresolved ID | Area | Unresolved Decision | Blocking Impact | State |
|---|---|---|---|---|
| UND-001 | Authentication | Mecanismo de autenticação não foi definido. | Bloqueia desenho seguro de login, sessão e APIs privadas. | BLOCKED |
| UND-002 | Authorization | RBAC não foi definido. | Bloqueia matriz de permissões. | BLOCKED |
| UND-003 | Public Access | Separação entre acesso público e autenticado não foi definida. | Bloqueia segurança de páginas públicas e conteúdo institucional. | BLOCKED |
| UND-004 | Billing | Regras detalhadas de upgrade, downgrade, expiração e cobrança não foram explicitadas. | Bloqueia requisitos comerciais completos. | UNVALIDATED |
| UND-005 | Quotas | Limites exatos por plano não foram definidos. | Bloqueia validação determinística de consumo. | UNVALIDATED |
| UND-006 | Storage | Estratégia de buckets, permissões e limites de storage não foi definida. | Bloqueia upload seguro de mídia. | UNVALIDATED |
| UND-007 | Mobile | Flutter foi marcado como futuro, mas sem gatilho de entrada em escopo. | Não bloqueia MVP. | FUTURE |
| UND-008 | Feature Flags | Feature flags foram citadas, mas sem domínio isolado. | Pode contaminar expansão futura. | UNVALIDATED |
| UND-009 | Routing | Roteamento público por tenant não está completamente definido. | Bloqueia renderização pública segura. | BLOCKED |
| UND-010 | JWT | Assumptions de JWT não foram definidas. | Bloqueia políticas completas de API e RLS. | BLOCKED |

# 7. Dangerous Implicit Assumptions

| Assumption ID | Dangerous Assumption | Why Dangerous | Required Governance Action |
|---|---|---|---|
| ASM-001 | Assumir que RLS sozinho garante segurança. | RLS sem auth, RBAC e tenant context pode deixar brechas. | Exigir desenho explícito de auth, RBAC e políticas. |
| ASM-002 | Assumir que tenant pode validar quota. | Mistura identidade institucional com regra comercial. | Manter quotas no Subscription Manager. |
| ASM-003 | Assumir features premium sem decisão de billing. | Pode criar monetização implícita não validada. | Bloquear requisitos premium até decisão comercial explícita. |
| ASM-004 | Assumir workflows de publicação não descritos. | Pode gerar fluxos editoriais inexistentes. | Extrair apenas publicação institucional básica. |
| ASM-005 | Assumir moderação social. | Social está fora do MVP. | Impedir requisitos de comentário, feed social e moderação. |
| ASM-006 | Assumir ownership de conteúdo por departamento sem regra explícita. | Pode criar permissões e responsabilidades não definidas. | Definir ownership antes de requisitos. |
| ASM-007 | Assumir uso de streaming ou vídeo. | Streaming foi removido do MVP. | Manter como superseded ou future. |
| ASM-008 | Assumir mobile no MVP. | Flutter está futuro. | Isolar em Expansion Layer. |
| ASM-009 | Assumir realtime. | Não há decisão explícita. | Bloquear até validação. |
| ASM-010 | Assumir jobs assíncronos. | Não há decisão explícita. | Bloquear até validação. |

# 8. Decision Dependency Graph

| Decision | Depends On | Impacted Modules |
|---|---|---|
| DEC-001 Multi tenant | DEC-002 `tenant_id`, DEC-005 Middleware, DEC-006 RLS | Tenant Core, Security, APIs, Storage |
| DEC-002 `tenant_id` obrigatório | DEC-005 Middleware, DEC-006 RLS | Tenant Core, Storage, APIs |
| DEC-005 Middleware resolve tenant | DEC-001 Multi tenant | Tenant Core, Public Rendering, APIs |
| DEC-006 RLS obrigatório | DEC-001 Multi tenant, DEC-002 `tenant_id` | Security, Storage, APIs |
| DEC-007 Subscription Manager centralizado | DEC-001 Multi tenant, DEC-032 Auth pendente | Billing, Departments, Content |
| DEC-010 Departamentos respeitam quotas | DEC-007 Subscription Manager | Department Management, Billing |
| DEC-013 Notícias institucionais no MVP | DEC-001 Tenant, DEC-007 Subscription, DEC-032 Auth pendente | Content Publishing, Public Rendering |
| DEC-014 Social removido | DEC-036 Expansion isolada | Content Publishing, Expansion |
| DEC-015 Sem vídeo e streaming no MVP | DEC-036 Expansion isolada | Content, Storage |
| DEC-018 RBAC ausente | DEC-032 Auth pendente | Security, APIs, Admin UX |
| DEC-019 Público versus autenticado indefinido | DEC-005 Middleware, DEC-032 Auth pendente | Public Rendering, APIs |
| DEC-021 Next.js | DEC-024 JSON contracts | Infrastructure, Frontend |
| DEC-022 Supabase | DEC-006 RLS, DEC-025 Storage pendente | Infrastructure, Data, Storage |
| DEC-023 Edge Functions | DEC-024 JSON contracts | APIs, Infrastructure |
| DEC-026 Feature flags pendentes | DEC-036 Expansion isolada | Expansion, UX, APIs |

# 9. Governance Warnings

| Warning ID | Warning | Severity | Governance Decision |
|---|---|---|---|
| GOV-001 | Arquitetura multi tenant depende de middleware e RLS, mas auth e RBAC ainda estão incompletos. | Critical | Bloquear requisitos de autorização até definição explícita. |
| GOV-002 | Público versus autenticado está indefinido. | Critical | Bloquear renderização pública sensível até decisão. |
| GOV-003 | Billing possui dependência implícita de autenticação. | High | Exigir decisão de auth antes de consolidar billing operacional. |
| GOV-004 | Feature flags aparecem como necessidade futura, mas não têm domínio isolado. | Medium | Manter fora do MVP ou criar domínio explícito. |
| GOV-005 | Conteúdo futuro aparece próximo do domínio de publicação. | High | Reforçar separação entre Content Publishing e Expansion Layer. |
| GOV-006 | Storage é mencionado como dependência, mas não há regra de bucket, política ou quota. | High | Bloquear requisitos de upload avançado até detalhamento. |
| GOV-007 | Edge Functions podem concentrar domínio indevidamente. | Medium | Limitar Edge Functions a orquestração técnica, validação e integração. |
| GOV-008 | Quotas podem ser duplicadas em Departments se Subscription Manager não for autoridade única. | High | Exigir dependência explícita de quota centralizada. |
| GOV-009 | Streaming está removido, mas pode retornar como contaminação de escopo. | High | Manter como SUPERSEDED para MVP. |
| GOV-010 | Mobile foi classificado como futuro e não deve influenciar o modelo inicial. | Medium | Manter Flutter na Expansion Layer. |

# 10. Final Deterministic Decision Set

| Key | Value |
|---|---|
| architecture.multi_tenant | true |
| architecture.tenant_id_required | true |
| architecture.tenant_resolution | middleware_required |
| architecture.rls_required | true |
| architecture.stack.frontend | Next.js |
| architecture.stack.backend | Supabase |
| architecture.edge_functions.allowed | true |
| architecture.edge_functions.domain_logic_allowed | false |
| api.contract_format | JSON |
| billing.subscription_manager_required | true |
| billing.modules_may_know_price | false |
| billing.quota_authority | subscription_manager |
| department.in_mvp | true |
| department.must_respect_quota | true |
| content.news_feed_in_mvp | true |
| content.social_in_mvp | false |
| content.video_in_mvp | false |
| content.streaming_in_mvp | false |
| security.auth_defined | false |
| security.rbac_defined | false |
| security.public_private_boundary_defined | false |
| security.rls_sufficient_alone | false |
| storage.tenant_segregation_required | true |
| storage.policy_defined | false |
| feature_flags.domain_defined | false |
| mobile.flutter_in_mvp | false |
| expansion_layer.allowed_to_affect_mvp | false |
| unresolved.authentication | true |
| unresolved.authorization_rbac | true |
| unresolved.public_access | true |
| unresolved.storage_policy | true |
| unresolved.quota_values | true |
| blocker.auth_boundary | true |
| blocker.rbac | true |
| blocker.public_private_boundary | true |

STATUS: DECISION_EXTRACTION_COMPLETED  
OUTPUT_ETAPA_3: VALIDATED
