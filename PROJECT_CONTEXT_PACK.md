---
artifact: project_context_pack
version: 1.0
authoritative_level: canonical
purpose: pipeline_context_transfer
---

# PROJECT CONTEXT PACK
PROJECT CONTEXT PACK — SDD PIPELINE FOR AI CODE GENERATION
OBJECTIVE

Construir uma pipeline multiagente orientada por SDD (Spec-Driven Development) para transformar uma ideia bruta em uma especificação final pronta para consumo por uma IA geradora de código.

Objetivo final:

Brainstorm
→ Normalização
→ Segmentação
→ Extração de decisões
→ Classificação de requisitos
→ Especificação
→ Auditoria
→ Governança
→ Fechamento
→ Revalidação
→ SDD Final
→ Geração de Código

Não estamos construindo o sistema final.

Estamos construindo o protocolo que gera o sistema.

DESIGN PRINCIPLES

O pipeline foi projetado para:

evitar alucinação;
preservar pivôs arquiteturais;
impedir mistura entre MVP e futuro;
manter rastreabilidade;
validar consistência cruzada;
permitir geração automática de código;
produzir artefatos auditáveis.
GLOBAL RULES
Temporal Governance

A última decisão explícita do usuário vence.

Estados possíveis:

ACTIVE
SUPERSEDED
FUTURE
ASSUMPTION
BLOCKED
UNVALIDATED
EXPERIMENTAL
Source of Truth

Prioridade:

1. Revalidation
2. Closure
3. Governance
4. Audit
5. Requirements
6. Decisions
7. Segments
8. Normalized
9. Brainstorm
Scope Segmentation

Separar:

MVP
Phase 2
Future
Experimental

Nunca misturar.

Output Representation

Configuração central:

/CONFIG/pipeline_config.yaml

Conteúdo atual:

output_mode: HUMAN_READABLE

# options:
# - HUMAN_READABLE
# - MACHINE_READABLE
# - HYBRID

structured_data_format: MARKDOWN_TABLE

schema_version: "1.0"

language: pt-BR

HYBRID foi descartado temporariamente porque convertia narrativa inteira para JSON.

PIPELINE
INPUT
/INPUT
 └── 00_Brainstorm.md
OUTPUT
/OUTPUT

01_Normalized.md
02_ContextSegments.md
03_Decisions.md
04_Requirements.md
05_Specification.md
06_Audit.md
07_Governance.md
07A_Closure.md
07B_Revalidation.md
08_FinalSDD.md
AGENTS
01 ContextNormalizer

Entrada:

00_Brainstorm

Saída:

01_Normalized

Objetivo:
normalizar contexto.

Não gerar especificação.

02 ContextSegmenter

Entrada:

00 + 01

Saída:

02_ContextSegments

Objetivo:
isolar domínios.

03 DecisionExtractor

Entrada:

00 + 01 + 02

Saída:

03_Decisions

Objetivo:
extrair decisões governáveis.

04 RequirementClassifier

Entrada:

00 + 01 + 02 + 03

Saída:

04_Requirements

Objetivo:
gerar requisitos rastreáveis.

05 SpecGenerator

Entrada:

00 + 01 + 02 + 03 + 04

Saída:

05_Specification

Objetivo:
gerar especificação.

Brainstorm apenas como evidência.

06 SpecAuditor

Entrada:

00 + 01 + 02 + 03 + 04 + 05

Saída:

06_Audit

Objetivo:
quebrar a especificação.

Modo adversarial.

07 SpecGovernor

Entrada:

00 → 06

Saída:

07_Governance

Objetivo:
decidir.

Não corrige.

Adicionado:

10A Next Pipeline Route

Rotas:

GENERATE_FINAL_SDD
EXECUTE_GOVERNANCE_CLOSURE
RETURN_TO_SPECIFICATION
RETURN_TO_REQUIREMENTS
BLOCK_PIPELINE
07A GovernanceClosure

Entrada:

05 + 06 + 07

Saída:

07A_Closure

Objetivo:
corrigir lacunas.

Não redesenhar.

Fechar:

access
ownership
storage
transaction model
07B Revalidation

Entrada:

07A

Saída:

07B_Revalidation

Objetivo:
validar se os bloqueios foram resolvidos.

08 FinalSDD Consolidator

Entrada:

todos os artefatos

Saída:

08_FinalSDD

Objetivo:
gerar contrato final para IA de código.

Remover:

SUPERSEDED
BLOCKED
FUTURE
ASSUMPTION

Resultado:

READY_FOR_CODE_GENERATION
FILE RULES

Separar:

EXECUTION FILES

de

INPUT ARTIFACTS

Exemplo:

PROMPTS/
CONFIG/
INPUT/
OUTPUT/
YAML HEADER

Todos os outputs começam com:

---
pipeline_stage:
artifact:
generated_by:
authoritative_level:
scope:
contains_superseded_items:
last_updated_from:
---

Aplicação controla YAML.

LLM gera conteúdo.

IMPORTANT LESSON LEARNED

O problema principal identificado:

não era modelo.

Era:

falta de:
- temporal governance
- state machine
- source hierarchy
- closure loop
CURRENT STATUS

Pipeline pronta.

Próximo passo provável:

executar 07A
→ 07B
→ 08
→ iniciar codegen


/PROJECT

├── /CONFIG
│   └── pipeline_config.yaml

├── /INPUT
│   └── 00_Brainstorm.md

├── /PROMPTS
│   ├── PipelineRules.md
│   ├── 01_ContextNormalizer.md
│   ├── 02_ContextSegmenter.md
│   ├── 03_DecisionExtractor.md
│   ├── 04_RequirementClassifier.md
│   ├── 05_SpecGenerator.md
│   ├── 06_SpecAuditor.md
│   ├── 07_SpecGovernor.md
│   ├── 07A_GovernanceClosure.md
│   ├── 07B_Revalidation.md
│   └── 08_FinalSDD_Consolidator.md

├── /OUTPUT

├── PROJECT_CONTEXT_PACK.md