---
pipeline_stage: 2
artifact: context_segments
generated_by: ContextSegmenter
authoritative_level: medium
scope: Mixed
contains_superseded_items: true
last_updated_from:
  - 00_Brainstorm.md
  - 01_Normalized.md
---

# INPUT VERIFICATION

| Path | Filename | Role | Parsed Successfully | Contains Superseded Content | MVP Relevant |
|---|---|---|---|---|---|
| /OUTPUT/01_Normalized.md | 01_Normalized.md | Contexto arquitetural normalizado | YES | YES | YES |
| /PROMPTS/02_ContextSegmenter.md | 02_ContextSegmenter.md | Agente de segmentação | YES | NO | YES |
| /RULES/PipelineRules.md | PipelineRules.md | Governança do pipeline | YES | NO | YES |
| /CONFIG/pipeline_config.yaml | pipeline_config.yaml | Configuração de representação | YES | NO | YES |

# 1. Segment Registry

| Segment ID | Segment Name | Purpose | Scope | State |
|---|---|---|---|---|
| SEG-001 | Tenant Core | Isolar identidade, resolução e limites por igreja | MVP | ACTIVE |
| SEG-002 | Subscription Governance | Centralizar billing e quotas | MVP | ACTIVE |
| SEG-003 | Content Publishing | Gerenciar notícias e conteúdo institucional | MVP | ACTIVE |
| SEG-004 | Department Management | Organizar departamentos e páginas | MVP | ACTIVE |
| SEG-005 | Access & Security | Garantir autenticação e isolamento | MVP | UNVALIDATED |
| SEG-006 | Infrastructure Platform | Sustentar execução técnica | MVP | ACTIVE |
| SEG-007 | Expansion Layer | Agrupar funcionalidades futuras | Future | FUTURE |

---

# 2. Semantic Segments

## SEG-001 • Tenant Core

### Purpose
Responsável por isolamento institucional e identificação de cada igreja.

### Related Decisions
- DEC-001 Multi Tenant ACTIVE
- DEC-010 Middleware resolve tenant

### Related Business Rules
- tenant_id obrigatório
- Branding por tenant
- Idioma por tenant

### Related Constraints
- Middleware obrigatório
- RLS obrigatório

### Related Risks
- Vazamento entre tenants
- Resolução incorreta de tenant
- Acoplamento com billing

### Related Dependencies

| Dependency | Level | Blocking |
|---|---|---|
| Middleware | Critical | YES |
| RLS | Critical | YES |
| Subscription Manager | Medium | YES |

### Scope Classification
- MVP

### Ownership Boundary

Pertence:
- tenant_id
- branding
- locale
- resolução de tenant

Não pertence:
- cobrança
- publicação
- templates

### Hidden Coupling Risks
Quota sendo inferida pelo tenant em vez do subscription_manager.

### Cross Segment Dependencies

| Domain | Interaction |
|---|---|
| security | isolamento |
| auth | identidade |
| billing | consumo |
| tenant | núcleo |
| feature flags | futura expansão |
| APIs | resolução |
| storage | segregação |
| public rendering | branding |

---

## SEG-002 • Subscription Governance

### Purpose
Centralizar regras comerciais e limites operacionais.

### Related Decisions
- DEC-006 Subscription Manager centralizado
- BR-001 até BR-010

### Related Business Rules
- Limites por plano
- Upgrade e downgrade
- Billing isolado

### Related Constraints
- Nenhum módulo conhece preço

### Related Risks
- Contaminação de regras comerciais
- Limites inconsistentes

### Related Dependencies

| Dependency | Level | Blocking |
|---|---|---|
| Tenant Core | Critical | YES |
| Auth | High | YES |

### Scope Classification
- MVP

### Ownership Boundary

Pertence:
- quotas
- planos
- validação de consumo

Não pertence:
- UX
- páginas
- notícias

### Hidden Coupling Risks
Departamentos assumindo limites diretamente.

### Cross Segment Dependencies

| Domain | Interaction |
|---|---|
| security | autorização |
| auth | assinatura |
| billing | núcleo |
| tenant | escopo |
| APIs | validação |
| storage | limites |

---

## SEG-003 • Content Publishing

### Purpose
Publicar conteúdo institucional.

### Related Decisions
- news_feed no MVP
- social removido

### Related Business Rules
- conteúdo institucional apenas

### Related Constraints
- sem vídeo
- sem streaming
- sem social

### Related Risks
- retorno de escopo futuro
- mistura com mídia

### Related Dependencies

| Dependency | Level | Blocking |
|---|---|---|
| Department | Medium | NO |
| Subscription | Medium | YES |

### Scope Classification
- MVP

### Ownership Boundary

Pertence:
- notícias
- publicação

Não pertence:
- comentários
- social
- mídia avançada

### Hidden Coupling Risks
Publicação passando a depender de storage multimídia.

### Cross Segment Dependencies

| Domain | Interaction |
|---|---|
| auth | publicação |
| billing | quota |
| APIs | entrega |
| public rendering | exibição |

---

## SEG-004 • Department Management

### Purpose
Administrar departamentos institucionais.

### Related Decisions
- department_manager ativo

### Related Business Rules
- departamentos respeitam quota

### Related Constraints
- desacoplado de billing

### Related Risks
- explosão de departamentos
- dependência de plano

### Related Dependencies

| Dependency | Level | Blocking |
|---|---|---|
| Subscription | Critical | YES |
| Tenant | Critical | YES |

### Scope Classification
- MVP

### Ownership Boundary

Pertence:
- departamentos
- páginas

Não pertence:
- cobrança
- autenticação

### Hidden Coupling Risks
Validação de limites duplicada.

### Cross Segment Dependencies

| Domain | Interaction |
|---|---|
| billing | validação |
| tenant | escopo |
| storage | mídia |

---

## SEG-005 • Access & Security

### Purpose
Concentrar identidade, autorização e isolamento.

### Related Decisions
- RLS obrigatório
- auth indefinido

### Related Business Rules
- políticas ainda não aprovadas

### Related Constraints
- RBAC ausente
- público versus autenticado indefinido

### Related Risks
- acesso cruzado
- vazamento institucional

### Related Dependencies

| Dependency | Level | Blocking |
|---|---|---|
| Tenant | Critical | YES |
| Middleware | Critical | YES |

### Scope Classification
- MVP

### Ownership Boundary

Pertence:
- autenticação
- autorização
- RLS

Não pertence:
- cobrança
- UX

### Hidden Coupling Risks
Assumir que RLS resolve segurança sozinho.

### Cross Segment Dependencies

| Domain | Interaction |
|---|---|
| auth | núcleo |
| tenant | obrigatório |
| APIs | proteção |
| public rendering | exposição |

---

## SEG-006 • Infrastructure Platform

### Purpose
Sustentar arquitetura técnica.

### Related Decisions
- Next.js
- Supabase
- Edge Functions
- JSON contracts

### Related Business Rules
Nenhuma.

### Related Constraints
Stack definida.

### Related Risks
Dependência excessiva da plataforma.

### Related Dependencies

| Dependency | Level | Blocking |
|---|---|---|
| Edge Functions | High | NO |
| Storage | High | NO |

### Scope Classification
- MVP

### Ownership Boundary

Pertence:
- frontend
- backend
- contratos

Não pertence:
- regras de negócio

### Hidden Coupling Risks
Edge Functions absorvendo domínio.

### Cross Segment Dependencies

| Domain | Interaction |
|---|---|
| APIs | núcleo |
| storage | núcleo |
| auth | suporte |

---

## SEG-007 • Expansion Layer

### Purpose
Conter visão futura sem contaminar MVP.

### Related Decisions
- Flutter futuro
- Social futuro
- Streaming removido

### Related Business Rules
Nenhuma.

### Related Constraints
Sem impacto no MVP.

### Related Risks
Escopo expandindo cedo.

### Related Dependencies

| Dependency | Level | Blocking |
|---|---|---|
| Nenhuma | Low | NO |

### Scope Classification
- Future
- Experimental

### Ownership Boundary

Pertence:
- mobile
- social
- vídeo

Não pertence:
- entrega inicial

### Hidden Coupling Risks
Modelagem antecipada.

### Cross Segment Dependencies

| Domain | Interaction |
|---|---|
| feature flags | futura |
| APIs | futura |

---

# 3. Segment Isolation Warnings

| Warning ID | Detection | Severity |
|---|---|---|
| WARN-001 | Conteúdo futuro ainda aparece próximo ao domínio de publicação | High |
| WARN-002 | Billing possui dependência implícita de autenticação | High |
| WARN-003 | RBAC inexistente deixa fronteiras inseguras | Critical |
| WARN-004 | Tenant público versus autenticado indefinido | Critical |
| WARN-005 | Feature flags ainda sem domínio isolado | Medium |

---

# 4. Final Segmentation Map

| Domain | Depends On | Allowed To Know |
|---|---|---|
| Tenant Core | Infrastructure | tenant |
| Subscription | Tenant | quotas |
| Departments | Subscription | limites |
| Content | Departments | publicação |
| Security | Tenant | identidade |
| Infrastructure | nenhum | execução |
| Expansion | nenhum | futuro |

STATUS: CONTEXT_SEGMENTATION_COMPLETED  
OUTPUT_ETAPA_2: VALIDATED