---
pipeline_stage: 5
artifact: specification
generated_by: SpecGenerator
authoritative_level: very_high
scope: Mixed
contains_superseded_items: true
last_updated_from:
  - 00_Brainstorm.md
  - 01_Normalized.md
  - 02_ContextSegments.md
  - 03_Decisions.md
  - 04_Requirements.md
---

# 1. Executive Summary

## System idea

Plataforma SaaS Web Multi Tenant para igrejas, com foco inicial em gestão institucional, páginas de departamentos, publicação de notícias, identidade visual por igreja, idioma por tenant e controle centralizado de limites por assinatura.

## Main objective

Criar um MVP Web modular para permitir que cada igreja tenha presença institucional própria, dados segregados por `tenant_id`, departamentos configuráveis, notícias institucionais e validação de quotas por meio de um Subscription Manager centralizado.

## Problem being solved

Igrejas pequenas e médias precisam de uma solução simples para administrar presença digital, departamentos e comunicação institucional sem depender de desenvolvimento individual, hospedagem própria ou soluções complexas de gestão.

## Expected outcome

Entregar uma base SaaS Web inicial, segura e modular, preparada para expansão futura, sem incluir social, vídeo, streaming, mobile nativo ou funcionalidades avançadas fora do escopo do MVP.

## Non goals

| Non Goal ID | Non Goal | Reason |
|---|---|---|
| NG-001 | Não incluir rede social no MVP | Social foi movido para expansão futura |
| NG-002 | Não incluir comentários, curtidas ou interações sociais | Conteúdo do MVP é institucional |
| NG-003 | Não incluir vídeo, streaming ou mídia avançada | Escopo removido do MVP |
| NG-004 | Não incluir aplicativo Flutter no MVP | Mobile nativo foi classificado como futuro |
| NG-005 | Não colocar regras de preço dentro de módulos funcionais | Billing deve permanecer isolado |
| NG-006 | Não assumir realtime | Realtime permanece bloqueado até decisão explícita |
| NG-007 | Não assumir jobs assíncronos | Jobs assíncronos permanecem bloqueados até decisão explícita |

# 2. Actors and Users

| Actor | Role | Goal | Permissions | Dependencies |
|---|---|---|---|---|
| SaaS Owner | Dono da plataforma | Gerenciar planos, tenants, limites e operação do SaaS | Administração global ainda não detalhada | Subscription Manager, Tenant Core, Auth pendente |
| Church Administrator | Administrador da igreja | Configurar igreja, departamentos, notícias e identidade institucional | Permissões administrativas por tenant, ainda dependentes de RBAC | Auth, RBAC, Tenant Core |
| Department Leader | Líder de departamento | Gerenciar conteúdo do próprio departamento | Permissões por departamento ainda não definidas | RBAC, ownership de conteúdo |
| Public Visitor | Visitante público | Visualizar páginas institucionais e notícias publicadas | Leitura pública limitada a conteúdo publicado | Fronteira público versus autenticado |
| Authenticated User | Usuário autenticado | Acessar painel e operações privadas | Indefinido até decisão de auth e RBAC | Auth, JWT claims, tenant context |
| Subscription Manager | Serviço de domínio | Validar plano, quota e consumo | Autoridade única sobre limites e regras comerciais | Tenant subscription, plano ativo |
| Tenant Middleware | Camada técnica | Resolver tenant antes de operações escopadas | Não deve conter regra de negócio | Next.js, Tenant Core |

# 3. Core Requirements

| Requirement ID | Requirement | Type | Priority | Source | Status |
|---|---|---|---|---|---|
| REQ-001 | A solução deve operar em arquitetura multi tenant por igreja | Technical | Critical | 04_Requirements.md | Defined |
| REQ-002 | Todo dado institucional deve possuir `tenant_id` obrigatório | Technical | Critical | 04_Requirements.md | Defined |
| REQ-003 | Branding deve ser resolvido por tenant | Functional | High | 04_Requirements.md | Defined |
| REQ-004 | Locale deve ser resolvido por tenant | Functional | Medium | 04_Requirements.md | Defined |
| REQ-005 | Middleware deve resolver tenant antes de operações escopadas | Technical | Critical | 04_Requirements.md | Defined |
| REQ-006 | RLS deve ser obrigatório em dados multi tenant | Technical | Critical | 04_Requirements.md | Defined |
| REQ-007 | Subscription Manager deve centralizar planos, quotas e validação de consumo | Business | Critical | 04_Requirements.md | Defined |
| REQ-008 | Módulos funcionais não devem conhecer preço diretamente | Business | High | 04_Requirements.md | Defined |
| REQ-009 | Billing deve permanecer isolado de conteúdo, departamentos e UX | Business | High | 04_Requirements.md | Defined |
| REQ-010 | Departamentos devem validar limites via Subscription Manager | Business | Critical | 04_Requirements.md | Defined |
| REQ-011 | MVP deve permitir gerenciamento de departamentos institucionais | Functional | High | 04_Requirements.md | Defined |
| REQ-012 | MVP deve permitir páginas associadas a departamentos | Functional | Medium | 04_Requirements.md | Defined |
| REQ-013 | MVP deve permitir publicação de notícias institucionais | Functional | High | 04_Requirements.md | Defined |
| REQ-014 | MVP não deve incluir feed social, comentários ou interações sociais | Functional | High | 04_Requirements.md | Defined |
| REQ-015 | MVP não deve incluir vídeo, streaming ou mídia avançada | Functional | High | 04_Requirements.md | Defined |
| REQ-016 | Conteúdo institucional deve ficar separado de social e mídia avançada | Functional | High | 04_Requirements.md | Defined |
| REQ-017 | Mecanismo de autenticação precisa ser definido | Technical | Critical | 04_Requirements.md | Missing |
| REQ-018 | RBAC precisa ser definido | Technical | Critical | 04_Requirements.md | Missing |
| REQ-019 | Fronteira entre público e autenticado precisa ser definida | Technical | Critical | 04_Requirements.md | Missing |
| REQ-020 | RLS não deve ser considerado suficiente sem auth, RBAC e tenant context | Technical | Critical | 04_Requirements.md | Defined |
| REQ-021 | Stack do MVP deve usar Next.js | Technical | High | 04_Requirements.md | Defined |
| REQ-022 | Stack do MVP deve usar Supabase | Technical | High | 04_Requirements.md | Defined |
| REQ-023 | Edge Functions podem ser usadas, sem concentrar domínio indevidamente | Technical | Medium | 04_Requirements.md | Defined |
| REQ-024 | APIs devem preservar contratos JSON | Technical | High | 04_Requirements.md | Defined |
| REQ-025 | Storage deve respeitar segregação por tenant | Technical | High | 04_Requirements.md | Assumption |
| REQ-026 | Feature flags devem permanecer fora do MVP até decisão explícita | Technical | Medium | 04_Requirements.md | Assumption |
| REQ-027 | Infraestrutura não deve carregar regra de negócio | Technical | High | 04_Requirements.md | Defined |
| REQ-028 | Departamento deve evitar crescimento descontrolado por quota centralizada | Non Functional | High | 04_Requirements.md | Defined |
| REQ-037 | Performance ainda precisa de métricas | Non Functional | Medium | 04_Requirements.md | Missing |
| REQ-038 | Observabilidade ainda precisa de eventos, métricas e alertas | Non Functional | Medium | 04_Requirements.md | Missing |
| REQ-039 | SEO ainda precisa de critérios verificáveis | Non Functional | Low | 04_Requirements.md | Missing |
| REQ-040 | Responsividade mobile web precisa de critério explícito | Non Functional | Medium | 04_Requirements.md | Missing |
| REQ-041 | Realtime não deve ser assumido | Technical | Medium | 04_Requirements.md | Missing |
| REQ-042 | Jobs assíncronos não devem ser assumidos | Technical | Medium | 04_Requirements.md | Missing |
| REQ-043 | JWT claims não devem ser assumidas sem auth definido | Technical | Critical | 04_Requirements.md | Missing |
| REQ-044 | Rate limiting precisa ser definido | Technical | Medium | 04_Requirements.md | Missing |
| REQ-045 | XSS protection precisa ser definida | Technical | Medium | 04_Requirements.md | Missing |

# 4. Main System Flows

## FLOW-001

| Field | Description |
|---|---|
| Flow ID | FLOW-001 |
| Name | Resolução de tenant |
| Trigger | Usuário acessa uma rota pública ou privada da aplicação Web |
| Steps | Capturar host, rota ou contexto. Consultar Tenant Core. Resolver `tenant_id`, branding e locale. Injetar contexto seguro na requisição. Prosseguir para renderização ou API |
| Expected result | Tenant correto resolvido antes de qualquer operação escopada |
| Failure cases | Tenant inexistente, tenant inativo, domínio inválido, contexto ausente |
| Related requirements | REQ-001, REQ-002, REQ-003, REQ-004, REQ-005 |
| Related deliverables | DEL-001, DEL-002 |

## FLOW-002

| Field | Description |
|---|---|
| Flow ID | FLOW-002 |
| Name | Criação de departamento institucional |
| Trigger | Administrador solicita criação de novo departamento |
| Steps | Validar autenticação. Resolver tenant. Consultar Subscription Manager. Verificar quota de departamentos. Criar departamento com `tenant_id`. Retornar resposta JSON |
| Expected result | Departamento criado apenas se quota permitir |
| Failure cases | Auth ausente, RBAC indefinido, quota excedida, tenant inválido, falha transacional |
| Related requirements | REQ-007, REQ-010, REQ-011, REQ-028 |
| Related deliverables | DEL-003, DEL-004 |

## FLOW-003

| Field | Description |
|---|---|
| Flow ID | FLOW-003 |
| Name | Renderização de página de departamento |
| Trigger | Visitante acessa página pública de uma igreja ou departamento |
| Steps | Resolver tenant. Buscar departamento publicado por `tenant_id` e slug. Aplicar branding e locale. Renderizar conteúdo institucional |
| Expected result | Página pública exibe apenas dados do tenant correto |
| Failure cases | Departamento inexistente, slug inválido, conteúdo não publicado, tenant incorreto |
| Related requirements | REQ-001, REQ-002, REQ-012, REQ-019, REQ-039 |
| Related deliverables | DEL-005 |

## FLOW-004

| Field | Description |
|---|---|
| Flow ID | FLOW-004 |
| Name | Publicação de notícia institucional |
| Trigger | Administrador ou líder autorizado publica notícia |
| Steps | Validar autenticação. Resolver tenant. Validar permissão. Criar ou atualizar notícia. Marcar status como published. Renderizar em páginas públicas conforme escopo |
| Expected result | Notícia publicada no tenant correto |
| Failure cases | Auth indefinido, RBAC indefinido, ownership indefinido, XSS não tratado, falha de storage |
| Related requirements | REQ-013, REQ-016, REQ-018, REQ-045 |
| Related deliverables | DEL-006 |

## FLOW-005

| Field | Description |
|---|---|
| Flow ID | FLOW-005 |
| Name | Bloqueio por quota |
| Trigger | Usuário tenta criar recurso acima do limite do plano |
| Steps | Resolver tenant. Consultar assinatura. Contar uso atual. Comparar com limite. Bloquear operação se limite foi atingido. Retornar erro padronizado |
| Expected result | Operação impedida sem gravar estado inconsistente |
| Failure cases | Contagem concorrente incorreta, ausência de transação, quota indefinida |
| Related requirements | REQ-007, REQ-010, REQ-028, REQ-037 |
| Related deliverables | DEL-004, DEL-007 |

## FLOW-006

| Field | Description |
|---|---|
| Flow ID | FLOW-006 |
| Name | Falha de autorização |
| Trigger | Usuário tenta acessar operação privada sem permissão definida |
| Steps | Verificar sessão. Verificar papel. Verificar tenant context. Bloquear se permissão não for explícita |
| Expected result | Acesso negado por padrão |
| Failure cases | RBAC ausente, JWT claims ausentes, fronteira público e privado indefinida |
| Related requirements | REQ-017, REQ-018, REQ-019, REQ-043 |
| Related deliverables | DEL-008 |

## FLOW-007

| Field | Description |
|---|---|
| Flow ID | FLOW-007 |
| Name | Recuperação de inconsistência em operação de quota |
| Trigger | Criação de departamento falha após quota validada |
| Steps | Registrar falha. Reverter criação parcial se existir. Não consumir quota sem recurso persistido. Expor erro rastreável |
| Expected result | Estado de quota e departamento permanece consistente |
| Failure cases | Rollback não definido, ausência de transação, falha de auditoria |
| Related requirements | REQ-010, REQ-028, REQ-038 |
| Related deliverables | DEL-007, DEL-009 |

# 5. Data and State Model

## Main entities

| Entity | Required fields | Relationships | Persistence | Notes |
|---|---|---|---|---|
| Tenant | id, slug, name, locale, branding_config, status | Possui subscriptions, departments, news | Long term | Fonte de escopo institucional |
| Subscription | tenant_id, plan_tier, status, expires_at | Pertence a tenant | Long term | Autoridade de plano ativo |
| Plan | id, name, department_limit, member_limit, photo_limit, price | Usado por subscription | Long term | Preço não deve vazar para módulos funcionais |
| Department | id, tenant_id, slug, name, description, status | Pertence a tenant, pode possuir news | Long term | Deve respeitar quota |
| Department Page | id, tenant_id, department_id, content_data, template_id, status | Pertence a department | Long term | Template livre é futuro se não houver decisão explícita |
| News Article | id, tenant_id, department_id, title, content, status, published_at | Pertence a tenant, opcionalmente a department | Long term | Conteúdo institucional |
| Media Asset | id, tenant_id, owner_type, owner_id, path, mime_type, status | Pertence a tenant | Long term | Storage ainda precisa de política |
| User | id, email, status | Relacionamento com tenant ainda indefinido | Long term | Auth pendente |
| Role Assignment | user_id, tenant_id, role, scope | Depende de RBAC | Long term | Missing |
| Audit Event | id, tenant_id, actor_id, action, target, timestamp | Relacionado a operações críticas | Long term | Observabilidade pendente |

## State transitions

| Entity | State transition | Rule |
|---|---|---|
| Tenant | draft to active | Após cadastro mínimo e configuração inicial |
| Tenant | active to suspended | ASSUMPTION, depende de regra comercial futura |
| Subscription | trial to active | ASSUMPTION, ainda não definido |
| Subscription | active to past_due | Missing, payment handling indefinido |
| Department | draft to published | Exige tenant e permissão |
| Department | published to archived | Exige permissão |
| News Article | draft to published | Exige permissão e proteção XSS |
| News Article | published to archived | Exige permissão |
| Media Asset | uploaded to attached | Depende de storage policy |

## Temporary versus long term data

| Data type | Temporary or long term | Rule |
|---|---|---|
| Tenant resolution context | Temporary | Deve existir apenas durante requisição ou sessão controlada |
| Branding config | Long term | Persistido por tenant |
| Locale | Long term | Persistido por tenant |
| Quota count | Temporary derived state | Deve ser calculado ou mantido com consistência definida |
| Subscription state | Long term | Fonte governada de limites |
| Public content | Long term | Persistido até arquivamento |
| Auth session | Temporary | Depende de mecanismo de autenticação |
| Audit trail | Long term | Ainda precisa de política de retenção |

# 6. Decision Points

| Decision ID | Situation | Possible routes | Routing logic | Required data | Fallback behavior |
|---|---|---|---|---|---|
| DP-001 | Resolver tenant | Host, slug, domínio, contexto interno | Usar mecanismo definido pelo Tenant Core | host, slug, tenant registry | Negar acesso se tenant não resolver |
| DP-002 | Criar departamento | Permitir, bloquear por quota, bloquear por auth | Consultar Subscription Manager e RBAC | tenant_id, plan_tier, current_count, user role | Bloquear por padrão |
| DP-003 | Renderizar página pública | Renderizar, 404, bloquear | Conteúdo deve estar publicado e pertencer ao tenant | tenant_id, slug, status | 404 ou página pública padrão |
| DP-004 | Publicar notícia | Publicar, salvar draft, bloquear | Exigir permissão e tenant context | user_id, tenant_id, role, content status | Salvar como draft ou bloquear |
| DP-005 | Validar storage | Permitir upload, bloquear, solicitar upgrade | Consultar política de storage e quota | tenant_id, file metadata, plan limit | Bloquear até política existir |
| DP-006 | Aplicar RLS | Permitir consulta, negar consulta | `tenant_id` deve bater com contexto autorizado | tenant_id, auth context, policy | Negar por padrão |
| DP-007 | Usar Edge Function | Usar, não usar | Edge Function só pode orquestrar ou validar, não concentrar domínio indevido | tipo de operação, domínio afetado | Manter lógica no domínio apropriado |
| DP-008 | Incluir feature flag | Incluir, excluir, classificar como futuro | Fora do MVP até domínio isolado ou decisão explícita | escopo, plano, impacto | Excluir do MVP |
| DP-009 | Usar realtime | Usar, bloquear | Realtime está bloqueado até decisão explícita | decisão arquitetural | Bloquear |
| DP-010 | Usar job assíncrono | Usar, bloquear | Jobs assíncronos estão bloqueados até decisão explícita | decisão arquitetural | Bloquear |

# 7. Memory and Context Requirements

| Memory item | Duration | Owner | Update rules | Invalidation rules | Privacy and security concerns |
|---|---|---|---|---|---|
| tenant_id resolvido | Durante requisição ou sessão | Tenant Middleware | Atualizar a cada requisição pública ou privada | Invalidar quando host ou sessão mudar | Não confiar em tenant enviado pelo cliente sem validação |
| Branding por tenant | Long term | Tenant Core | Atualizar por administrador autorizado | Invalidar cache após alteração | Evitar vazamento visual entre tenants |
| Locale por tenant | Long term | Tenant Core | Atualizar por administrador autorizado | Invalidar cache após alteração | Não misturar idioma entre tenants |
| Plano ativo | Long term | Subscription Manager | Atualizar por regra comercial autorizada | Invalidar cache após upgrade, downgrade ou suspensão | Não expor preço a módulos funcionais |
| Quota atual | Derived state | Subscription Manager | Recalcular ou manter transacionalmente | Invalidar após criação, remoção ou arquivamento de recurso | Concorrência pode gerar estouro de quota |
| Public content | Long term | Content Publishing | Atualizar por usuário autorizado | Invalidar cache após publicação ou arquivamento | Conteúdo pode expor dados privados se fronteira for mal definida |
| User role | Session or long term | Access and Security | Atualizar por admin autorizado | Invalidar sessão após mudança crítica | RBAC ainda não definido |
| Audit events | Long term | Observability | Registrar operações críticas | Política de retenção pendente | Pode conter dados sensíveis |

# 8. RAG / Knowledge Requirements

## Applicability

RAG não é requisito funcional do MVP do produto. A plataforma descrita não depende de busca semântica, geração de resposta baseada em documentos ou recuperação de conhecimento externo para operar departamentos, páginas institucionais, notícias, tenant context ou billing.

## Governance relevance

RAG pode ser aplicável ao pipeline SSK, mas não ao produto ChMS MVP.

| Item | Decision |
|---|---|
| RAG required for product MVP | No |
| Knowledge sources | Não aplicável ao produto |
| Source authority hierarchy | Não aplicável ao produto |
| Retrieval rules | Não aplicável ao produto |
| Freshness requirements | Não aplicável ao produto |
| Citation requirements | Não aplicável ao produto |
| Hallucination prevention | O produto deve evitar inferir funcionalidades não especificadas, especialmente social, vídeo, Flutter, realtime e jobs assíncronos |

# 9. Deliverables

| Deliverable ID | Deliverable | Description | Depends on | Validation method | Acceptance criteria |
|---|---|---|---|---|---|
| DEL-001 | Tenant Core specification | Modelo de tenant, branding, locale e status | REQ-001 a REQ-005 | Revisão de entidade e fluxo | Tenant é resolvido antes de operações escopadas |
| DEL-002 | Next.js tenant middleware | Camada para resolução de tenant | DEL-001 | Teste por host, slug ou rota | Requisição sem tenant válido não acessa dados |
| DEL-003 | Department Management module | CRUD de departamentos institucionais | REQ-011, REQ-010 | Testes funcionais | Departamento criado com tenant_id e quota válida |
| DEL-004 | Subscription Manager module | Planos, quotas e validação de consumo | REQ-007 a REQ-010 | Testes de limite | Módulos não acessam preço diretamente |
| DEL-005 | Department public page | Renderização pública de departamento | REQ-012, REQ-039 | Teste de página pública | Página exibe apenas conteúdo publicado do tenant |
| DEL-006 | News Publishing module | Criação e publicação de notícias | REQ-013, REQ-016 | Teste de publicação | Notícia publicada aparece no escopo correto |
| DEL-007 | Quota enforcement mechanism | Bloqueio de criação acima do plano | REQ-010, REQ-028 | Teste de concorrência e limite | Não permite exceder quota |
| DEL-008 | Access and Security specification | Auth, RBAC, fronteira pública e claims | REQ-017 a REQ-020, REQ-043 | Auditoria de segurança | Não pode ser considerado completo até decisões faltantes |
| DEL-009 | Observability baseline | Eventos mínimos, logs e auditoria | REQ-038 | Revisão de eventos | Operações críticas possuem trilha auditável |
| DEL-010 | Storage policy specification | Buckets, paths, permissões e quota | REQ-025 | Revisão de política | Arquivos não cruzam tenants |
| DEL-011 | API contract registry | Contratos JSON de APIs | REQ-024 | Validação de schema | Entrada e saída seguem contratos estáveis |
| DEL-012 | MVP scope guardrails | Lista de exclusões e bloqueios | REQ-014, REQ-015, REQ-036 | Auditoria de escopo | Social, Flutter, vídeo e streaming não entram no MVP |

# 10. Acceptance Criteria

| Acceptance Criteria ID | Related item | Criterion | Test method |
|---|---|---|---|
| AC-001 | REQ-001 | Dois tenants distintos não podem acessar dados um do outro | Teste com tenants A e B |
| AC-002 | REQ-002 | Toda entidade multi tenant deve possuir `tenant_id` obrigatório | Inspeção de schema |
| AC-003 | REQ-003 | Branding exibido deve mudar conforme tenant resolvido | Teste visual por tenant |
| AC-004 | REQ-004 | Locale exibido deve seguir configuração do tenant | Teste de idioma por tenant |
| AC-005 | REQ-005 | Nenhuma operação escopada ocorre sem tenant resolvido | Teste de rota sem contexto |
| AC-006 | REQ-006 | Tabelas multi tenant devem ter RLS habilitado | Inspeção de políticas |
| AC-007 | REQ-007 | Subscription Manager deve ser a única fonte de quota | Revisão de dependências |
| AC-008 | REQ-008 | Department e Content não podem conter preço em código ou regra | Revisão de código e schema |
| AC-009 | REQ-010 | Criação acima do limite deve retornar bloqueio sem persistência | Teste de quota |
| AC-010 | REQ-011 | Administrador autorizado consegue criar, listar, editar e arquivar departamentos | Teste funcional |
| AC-011 | REQ-012 | Departamento publicado gera página institucional acessível | Teste de rota pública |
| AC-012 | REQ-013 | Notícia publicada aparece apenas no tenant correto | Teste multi tenant |
| AC-013 | REQ-014 | Não existem comentários, curtidas, seguidores ou feed social no MVP | Auditoria de escopo |
| AC-014 | REQ-015 | Não existem upload de vídeo, streaming ou mídia avançada no MVP | Auditoria de escopo |
| AC-015 | REQ-017 | Auth só pode ser aceito após provedor, sessão, login, logout e recuperação definidos | Revisão de decisão pendente |
| AC-016 | REQ-018 | RBAC só pode ser aceito após matriz de papéis e permissões | Revisão de decisão pendente |
| AC-017 | REQ-019 | Rotas, páginas e APIs devem ser classificadas como públicas ou privadas | Revisão de matriz de acesso |
| AC-018 | REQ-020 | Nenhum documento pode declarar RLS como segurança completa isoladamente | Auditoria textual |
| AC-019 | REQ-021 | Aplicação Web deve usar Next.js | Revisão de stack |
| AC-020 | REQ-022 | Backend e dados devem usar Supabase | Revisão de stack |
| AC-021 | REQ-024 | APIs devem ter contratos JSON documentados | Validação de schema |
| AC-022 | REQ-025 | Storage deve usar segregação por tenant antes de aceitar arquivos | Teste de acesso cruzado |
| AC-023 | REQ-037 | Métricas de performance devem ser definidas antes da aprovação final | Revisão de NFR |
| AC-024 | REQ-038 | Eventos mínimos de auditoria devem ser definidos | Revisão de observabilidade |
| AC-025 | REQ-039 | Critérios de SEO devem ser definidos por rota pública | Revisão SEO |
| AC-026 | REQ-040 | Responsividade deve ser testada em breakpoints definidos | Teste visual |
| AC-027 | REQ-041 | Realtime não aparece em arquitetura ou código do MVP | Auditoria de escopo |
| AC-028 | REQ-042 | Filas, workers e retries não aparecem sem decisão explícita | Auditoria técnica |
| AC-029 | REQ-044 | Rate limiting deve ter regra por rota, usuário, tenant ou origem | Revisão de segurança |
| AC-030 | REQ-045 | Conteúdo renderizado deve ter política de sanitização e escaping | Teste XSS |

# 11. Risks and Assumptions

## Explicit assumptions

| Assumption ID | Assumption | Impact | Required validation |
|---|---|---|---|
| ASM-001 | Next.js será usado como aplicação Web principal | Define arquitetura de frontend | Confirmar no plano técnico |
| ASM-002 | Supabase será backend e banco principal | Define dados, RLS e APIs | Confirmar no plano técnico |
| ASM-003 | Edge Functions podem orquestrar APIs JSON | Define integração técnica | Garantir que não concentrem domínio indevido |
| ASM-004 | Plano Base gratuito pode existir por tempo indeterminado | Afeta billing | Confirmar se permanece ativo |
| ASM-005 | Departamentos são criados livremente dentro de quota | Afeta UX e quota | Confirmar nomes, slugs e regras |
| ASM-006 | Conteúdo institucional pode ser público quando publicado | Afeta segurança | Definir fronteira pública versus autenticada |
| ASM-007 | Rich Text pode ser usado para notícias | Afeta XSS | Definir sanitização |
| ASM-008 | Storage será necessário para imagens | Afeta buckets e políticas | Definir storage policy |

## Known risks

| Risk ID | Risk | Severity | Impact | Mitigation |
|---|---|---|---|---|
| RISK-001 | Auth indefinido | Critical | Bloqueia login, sessão e APIs privadas | Definir provedor e fluxo |
| RISK-002 | RBAC indefinido | Critical | Bloqueia autorização segura | Definir matriz de papéis |
| RISK-003 | Público versus autenticado indefinido | Critical | Pode expor dados privados | Classificar rotas e dados |
| RISK-004 | JWT claims indefinidas | Critical | Bloqueia RLS com contexto seguro | Definir claims mínimas |
| RISK-005 | Quota sem transação | High | Pode exceder limite em concorrência | Definir mecanismo transacional |
| RISK-006 | Storage sem política | High | Pode vazar arquivos entre tenants | Definir buckets, paths e RLS |
| RISK-007 | XSS em Rich Text | High | Pode comprometer páginas públicas | Definir sanitização e escaping |
| RISK-008 | Edge Functions absorvendo domínio | Medium | Acoplamento e baixa manutenção | Limitar a orquestração técnica |
| RISK-009 | Escopo futuro voltando ao MVP | High | Aumenta complexidade e atrasa entrega | Manter guardrails |
| RISK-010 | Performance sem métricas | Medium | Não há critério de aceite objetivo | Definir SLAs |
| RISK-011 | SEO sem critérios | Low | Páginas podem ter baixa descoberta | Definir metadados e indexação |
| RISK-012 | Observabilidade ausente | Medium | Falhas difíceis de rastrear | Criar baseline de eventos |

# 12. Open Questions

| Open Question ID | Question | Blocks validation | Related requirements |
|---|---|---|---|
| OQ-001 | Qual será o mecanismo de autenticação | Yes | REQ-017, REQ-032 |
| OQ-002 | Quais papéis existirão no RBAC | Yes | REQ-018 |
| OQ-003 | Quais rotas, páginas e APIs serão públicas ou privadas | Yes | REQ-019 |
| OQ-004 | Quais JWT claims serão usadas para tenant e role | Yes | REQ-043 |
| OQ-005 | Como será tratada a associação de usuário a uma ou várias igrejas | Yes | REQ-017, REQ-018 |
| OQ-006 | Quais são os limites finais de plano e se os valores definidos continuam válidos | Yes | REQ-007, REQ-037 |
| OQ-007 | Como upgrade, downgrade e expiração funcionarão | Yes | REQ-030 |
| OQ-008 | Payment handling será manual, externo ou integrado | Yes | REQ-007 |
| OQ-009 | Storage terá quais buckets, paths, permissões e limites | Yes | REQ-025 |
| OQ-010 | Qual será a estratégia transacional para quota | Yes | REQ-010, REQ-028 |
| OQ-011 | Qual será a política de rollback | Yes | REQ-010, REQ-013 |
| OQ-012 | Quem é dono de conteúdo, igreja, departamento ou usuário | Yes | REQ-012, REQ-013, REQ-018 |
| OQ-013 | Quais métricas de performance serão usadas | Yes | REQ-037 |
| OQ-014 | Quais eventos mínimos de observabilidade serão exigidos | Yes | REQ-038 |
| OQ-015 | Quais critérios de SEO serão aceitos | Yes | REQ-039 |
| OQ-016 | Quais breakpoints definem responsividade mobile web | Yes | REQ-040 |
| OQ-017 | Qual política de rate limiting será aplicada | Yes | REQ-044 |
| OQ-018 | Qual política de sanitização Rich Text será adotada | Yes | REQ-045 |

# 13. Traceability Matrix

| Requirement | Flow | Deliverable | Acceptance Criteria |
|---|---|---|---|
| REQ-001 | FLOW-001, FLOW-003 | DEL-001, DEL-002 | AC-001 |
| REQ-002 | FLOW-001, FLOW-002, FLOW-003 | DEL-001, DEL-003, DEL-006 | AC-002 |
| REQ-003 | FLOW-001, FLOW-003 | DEL-001, DEL-005 | AC-003 |
| REQ-004 | FLOW-001, FLOW-003 | DEL-001, DEL-005 | AC-004 |
| REQ-005 | FLOW-001 | DEL-002 | AC-005 |
| REQ-006 | FLOW-001, FLOW-006 | DEL-008 | AC-006 |
| REQ-007 | FLOW-002, FLOW-005 | DEL-004 | AC-007 |
| REQ-008 | FLOW-002, FLOW-005 | DEL-004 | AC-008 |
| REQ-009 | FLOW-002, FLOW-005 | DEL-004 | AC-008 |
| REQ-010 | FLOW-002, FLOW-005, FLOW-007 | DEL-004, DEL-007 | AC-009 |
| REQ-011 | FLOW-002 | DEL-003 | AC-010 |
| REQ-012 | FLOW-003 | DEL-005 | AC-011 |
| REQ-013 | FLOW-004 | DEL-006 | AC-012 |
| REQ-014 | FLOW-004 | DEL-012 | AC-013 |
| REQ-015 | FLOW-004 | DEL-012 | AC-014 |
| REQ-016 | FLOW-004 | DEL-006, DEL-012 | AC-012, AC-013, AC-014 |
| REQ-017 | FLOW-002, FLOW-004, FLOW-006 | DEL-008 | AC-015 |
| REQ-018 | FLOW-002, FLOW-004, FLOW-006 | DEL-008 | AC-016 |
| REQ-019 | FLOW-003, FLOW-006 | DEL-008 | AC-017 |
| REQ-020 | FLOW-006 | DEL-008 | AC-018 |
| REQ-021 | FLOW-001, FLOW-003 | DEL-002, DEL-005 | AC-019 |
| REQ-022 | FLOW-001, FLOW-002, FLOW-004 | DEL-001, DEL-003, DEL-006 | AC-020 |
| REQ-023 | FLOW-002, FLOW-004, FLOW-005 | DEL-011 | AC-021 |
| REQ-024 | FLOW-002, FLOW-004, FLOW-005 | DEL-011 | AC-021 |
| REQ-025 | FLOW-004 | DEL-010 | AC-022 |
| REQ-026 | FLOW-005 | DEL-012 | AC-027 |
| REQ-027 | FLOW-001, FLOW-002 | DEL-011 | AC-021 |
| REQ-028 | FLOW-002, FLOW-005, FLOW-007 | DEL-007 | AC-009 |
| REQ-037 | FLOW-003, FLOW-005 | DEL-009 | AC-023 |
| REQ-038 | FLOW-007 | DEL-009 | AC-024 |
| REQ-039 | FLOW-003 | DEL-005 | AC-025 |
| REQ-040 | FLOW-003 | DEL-005 | AC-026 |
| REQ-041 | FLOW-004 | DEL-012 | AC-027 |
| REQ-042 | FLOW-007 | DEL-012 | AC-028 |
| REQ-043 | FLOW-006 | DEL-008 | AC-016, AC-017 |
| REQ-044 | FLOW-002, FLOW-004 | DEL-008 | AC-029 |
| REQ-045 | FLOW-004 | DEL-006 | AC-030 |

# 14. Generator Notes

## What was inferred

| Item | Inference | Reason |
|---|---|---|
| INF-001 | A especificação deve permanecer Mixed | Há MVP ativo e itens future/superseded registrados |
| INF-002 | Department pages pertencem ao MVP | Preservado em requisitos validados |
| INF-003 | Subscription Manager é autoridade de quota | Preservado como requisito crítico |
| INF-004 | Feature flags não entram no MVP | Etapa 04 marcou como future ou unvalidated |
| INF-005 | Mobile nativo não entra no MVP | Flutter foi classificado como future |
| INF-006 | Social, vídeo e streaming não entram no MVP | Exclusões explícitas |
| INF-007 | Storage é necessário, mas ainda não está seguro | Requisito está unvalidated |
| INF-008 | Rich Text aumenta risco de XSS | Proteção XSS está unvalidated |

## What was uncertain

| Item | Uncertainty | Impact |
|---|---|---|
| UNC-001 | Auth provider indefinido | Bloqueia login e APIs privadas |
| UNC-002 | RBAC indefinido | Bloqueia permissões |
| UNC-003 | Fronteira pública e privada indefinida | Risco de exposição |
| UNC-004 | Claims JWT indefinidas | Bloqueia RLS contextual completo |
| UNC-005 | Storage policy indefinida | Risco de vazamento de arquivos |
| UNC-006 | Métricas de performance indefinidas | Aceite não testável |
| UNC-007 | Observabilidade indefinida | Falhas sem rastreabilidade |
| UNC-008 | Rate limiting indefinido | APIs expostas a abuso |
| UNC-009 | Sanitização indefinida | Risco de XSS |
| UNC-010 | Transação de quota indefinida | Risco de ultrapassar limites |

## What must be checked by the auditor

| Audit Item ID | Auditor must check |
|---|---|
| AUD-001 | Se a especificação não reintroduziu social, vídeo, streaming ou Flutter no MVP |
| AUD-002 | Se os requisitos bloqueados permaneceram marcados como missing ou blocked |
| AUD-003 | Se todos os fluxos críticos possuem requisitos e deliverables relacionados |
| AUD-004 | Se acceptance criteria são testáveis |
| AUD-005 | Se a fronteira entre módulos está preservada |
| AUD-006 | Se Subscription Manager não foi misturado com UX, conteúdo ou departamento |
| AUD-007 | Se RLS não foi tratado como segurança suficiente sozinho |
| AUD-008 | Se storage não foi aprovado sem política |
| AUD-009 | Se Edge Functions não concentraram regra de domínio indevidamente |
| AUD-010 | Se a especificação está pronta apenas para auditoria, não para aprovação final |

STATUS: GENERATED — READY FOR AUDIT
