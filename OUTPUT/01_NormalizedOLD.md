---
pipeline_stage: 1
artifact: normalized_context
generated_by: Normalizer
authoritative_level: medium
scope: Mixed
contains_superseded_items: true
last_updated_from:
  - 00_Brainstorm.md
---

# INPUT VERIFICATION

| Filename | Role | Parsed Successfully | Contains Superseded Content | MVP Relevant |
|----------|------|----------------------|-----------------------------|--------------|
| 00_BrainStorm.md | Fonte bruta de contexto | YES | YES | YES |
| 01_Normalizer.md | Agente de normalização | YES | NO | YES |
| PipelineRules.md | Governança temporal | YES | NO | YES |
| pipeline_config.yaml | Configuração de saída | YES | NO | YES |

---

# 1. Core Product Intent

## Product Objective
Criar uma plataforma SaaS multi tenant para igrejas.

## Target Users
Administradores da igreja, líderes de departamentos e gestores institucionais.

## Business Purpose
Permitir administração institucional, páginas departamentais e publicação de conteúdo.

## System Category
SaaS Web Multi Tenant modular.

---

# 2. Active Architectural Decisions

| ID 	  | Decision 								| State  | Evidence 				| Priority |
|---|---|---|---|---|
| DEC-001 | Arquitetura Multi Tenant 				| ACTIVE | tenant_id e isolamento 	| Critical |
| DEC-002 | Prioridade Web antes de Mobile 			| ACTIVE | pivot explícito 			| Critical |
| DEC-003 | Social Network movida para futuro 		| FUTURE | decisão temporal 		| High |
| DEC-004 | Next.js como frontend			 		| ACTIVE | arquitetura revisada 	| High |
| DEC-005 | Supabase como backend principal 		| ACTIVE | decisão explícita 		| Critical |
| DEC-006 | Subscription Manager centraliza limites | ACTIVE | regra comercial 			| Critical |
| DEC-007 | Streaming de vídeo removido do MVP 		| SUPERSEDED | mudança de escopo 	| Medium |
| DEC-008 | Flutter como evolução futura 			| FUTURE | declaração explícita 	| Medium |
| DEC-009 | Comunicação via contratos JSON 			| ACTIVE | desacoplamento 			| High 	|
| DEC-010 | Middleware resolve tenant 				| ACTIVE | arquitetura revisada 	| Critical |

---

# 3. Architectural Pivots

| Pivot ID | Old Direction | New Direction | Reason | State |
|---|---|---|---|---|
| PIV-001 | Plataforma completa | MVP Web | reduzir complexidade | ACTIVE |
| PIV-002 | Social desde início | Social futuro | acelerar entrega | ACTIVE |
| PIV-003 | Módulos conhecem billing | Subscription central | isolamento | ACTIVE |
| PIV-004 | Plataforma rica em mídia | Conteúdo institucional | simplificação | ACTIVE |

---

# 4. Scope Segmentation

## MVP Scope

### tenant_core
Identificação do tenant, branding e idioma.

### department_manager
Gestão de páginas e departamentos.

### news_feed
Publicação de notícias.

### subscription_manager
Validação de limites.

### infraestrutura
Next.js + Supabase + Edge Functions + RLS.

---

## Phase 2

- Feature flags avançadas
- Domínios customizados
- Evolução de templates
- Internacionalização ampliada

---

## Future Vision

- Aplicativo Flutter
- Social Network
- Vídeos
- Streaming
- Feed social

---

## Experimental

- Integrações externas de mídia
- Processamento assíncrono de vídeo

---

# 5. Business Rules

| Rule ID | Rule |
|---|---|
| BR-001 | Plano Base permite até 5 departamentos |
| BR-002 | Plano Base permite até 200 membros |
| BR-003 | Plano Base permite até 50 fotos |
| BR-004 | Plano Base possui custo zero |
| BR-005 | Plano I multiplica limites em 3 |
| BR-006 | Plano I custa R$200 |
| BR-007 | Plano II multiplica limites em 4 |
| BR-008 | Plano II custa R$400 |
| BR-009 | Apenas subscription_manager conhece regras comerciais |
| BR-010 | Departamentos podem ser criados livremente dentro da quota |

---

# 6. Technical Constraints

| Category | Constraint |
|---|---|
| Frontend | Next.js |
| Backend | Supabase |
| APIs | Edge Functions |
| Security | RLS obrigatório |
| Isolation | tenant_id obrigatório |
| Communication | JSON |
| Languages | pt, en, es |
| Routing | Middleware |

---

# 7. Domain Concepts

- Tenant
- Church
- Subscription
- Plan
- Department
- News
- Branding
- Locale
- Quota
- Storage
- Authorization
- Edge Function

---

# 8. Ambiguities

1. Domínio próprio ou subdomínio ainda indefinido.
2. Estratégia de autenticação não definida.
3. RBAC não definido.
4. Política pública versus autenticada indefinida.
5. Billing incompleto.
6. Multi igreja por usuário não decidido.
7. Fluxo de upgrade e downgrade indefinido.

---

# 9. Dangerous Assumptions

| Assumption 							| Risk 		|
|---									|---		|
| Supabase suporta crescimento futuro 	| Medium 	|
| Social será plugável 					| High		|
| Edge Functions cobrem todo domínio 	| Medium 	|
| Billing permanecerá isolado 			| High 		|
| RLS resolve toda segurança 			| Critical 	|

---

# 10. Context Integrity Warnings

## WARNING-001
Escopo futuro detectado dentro do MVP.

## WARNING-002
Arquitetura de mídia apareceu antes do fechamento funcional.

## WARNING-003
Existem decisões arquiteturais ainda não validadas.

## WARNING-004
Subscription Manager ainda depende de validação formal.

## WARNING-005
RBAC ausente representa bloqueador futuro.

---

# 11. Final Normalized Context

Produto definido como SaaS Web Multi Tenant para igrejas.

MVP autorizado:

1. tenant_core
2. department_manager
3. news_feed
4. subscription_manager

Regras comerciais ficam isoladas.

Social, Flutter e mídia avançada ficam fora do MVP.

STATUS: NORMALIZATION_COMPLETED
OUTPUT_ETAPA_1: VALIDATED