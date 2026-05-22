---
artifact: project_context_pack
version: 2.0
authoritative_level: canonical
purpose: pipeline_context_transfer
last_updated: 2026-05-22
---

# PROJECT CONTEXT PACK

PROJECT CONTEXT PACK — SDD PIPELINE FOR AI CODE GENERATION

# OBJECTIVE

Construir uma pipeline multiagente orientada por SDD para transformar uma ideia bruta em uma especificação final pronta para consumo por IA geradora de código.

Fluxo alvo:

Brainstorm
→ Normalização
→ Segmentação
→ Extração de Decisões
→ Classificação de Requisitos
→ Especificação
→ Auditoria
→ Governança
→ Closure
→ Revalidação
→ Final SDD
→ Code Generation

Não estamos construindo o sistema.

Estamos construindo o protocolo que gera o sistema.

---

# DESIGN PRINCIPLES

O pipeline existe para:

• evitar alucinação  
• preservar pivôs arquiteturais  
• impedir contaminação entre MVP e futuro  
• manter rastreabilidade  
• validar consistência cruzada  
• permitir geração automática de código  
• produzir artefatos auditáveis  

---

# GLOBAL RULES

## Temporal Governance

A decisão explícita mais recente prevalece.

Estados permitidos:

ACTIVE  
SUPERSEDED  
FUTURE  
ASSUMPTION  
BLOCKED  
UNVALIDATED  
EXPERIMENTAL

---

## Source Hierarchy

Ordem de autoridade:

1 Revalidation  
2 Closure  
3 Governance  
4 Audit  
5 Requirements  
6 Decisions  
7 Segments  
8 Normalized  
9 Brainstorm  

---

## Scope Segmentation

Separar obrigatoriamente:

MVP  
Phase 2  
Future  
Experimental

Nunca misturar.

---

# OUTPUT REPRESENTATION

Controlado por:

`/CONFIG/pipeline_config.yaml`

Configuração vigente:

```yaml
output_mode: HUMAN_READABLE
structured_data_format: MARKDOWN_TABLE
schema_version: "1.0"
language: pt-BR
```

Conclusão adotada:

HYBRID foi descartado temporariamente.

---

# PIPELINE

INPUT

```text
/INPUT
└── 00_Brainstorm.md
```

OUTPUT

```text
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
```

---

# AGENTS

## 01 ContextNormalizer

Entrada:
00_Brainstorm

Saída:
01_Normalized

Objetivo:
normalizar contexto.

Não gerar especificação.

---

## 02 ContextSegmenter

Entrada:
00 + 01

Saída:
02_ContextSegments

Objetivo:
isolar domínios.

---

## 03 DecisionExtractor

Entrada:
00 + 01 + 02

Saída:
03_Decisions

Objetivo:
extrair decisões governáveis.

---

## 04 RequirementClassifier

Entrada:
00 + 01 + 02 + 03

Saída:
04_Requirements

Objetivo:
gerar requisitos rastreáveis.

---

## 05 SpecGenerator

Entrada:
00 + 01 + 02 + 03 + 04

Saída:
05_Specification

Objetivo:
gerar especificação.

Brainstorm apenas como evidência.

---

## 06 SpecAuditor

Objetivo:
quebrar a especificação.

Modo adversarial.

---

## 07 SpecGovernor

Objetivo:
decidir.

Não corrige.

Rotas:

GENERATE_FINAL_SDD  
EXECUTE_GOVERNANCE_CLOSURE  
RETURN_TO_SPECIFICATION  
RETURN_TO_REQUIREMENTS  
BLOCK_PIPELINE  

---

## 07A Closure

Fechar:

access  
ownership  
storage  
transaction model  

---

## 07B Revalidation

Validar bloqueios.

---

## 08 FinalSDD

Remover:

SUPERSEDED  
BLOCKED  
FUTURE  
ASSUMPTION  

Resultado:

READY_FOR_CODE_GENERATION

---

# SESSION UPDATE 2026-05-22

Objetivo:

Fortalecer o 01_Normalizer antes de revisar o 02_ContextSegmenter.

---

## Language Governance

Nova regra:

Idioma do artefato passa a ser obrigatório.

Fonte:

`pipeline_config.yaml`

Regras:

• pt-BR → narrativa e tabelas em português  
• en-US → saída em inglês  
• es-ES → saída em espanhol  
• enums permanecem originais  
• brainstorm não sobrescreve idioma  

Lição:

Configuração lida ≠ configuração aplicada.

---

## Structured Table ID Governance

Nova regra:

Toda tabela estruturada deve possuir ID.

Prefixos:

INP  
IQA  
AD  
PIV  
PROP  
MVP  
PH2  
FUT  
EXP  
BR  
TC  
ADR  
DOM  
AMB  
RSK  
CIW  
DQ

Regras:

• IDs determinísticos  
• sem reutilização  
• sem renumeração silenciosa  
• IDs herdados preservados  

---

## Scope Governance

Agora possuem IDs:

4B MVP Scope  
4C Phase 2 Scope  
4D Future Vision  
4E Experimental Scope  

---

## Domain Governance

Domain Concepts deixam de ser lista.

Novo formato:

```text
ID
Concept
Description
Category
State
```

---

## Ambiguity Governance

Novo formato:

```text
ID
Ambiguity
Impact
Needed Resolution
Linked Decision ID
```

---

## Dangerous Assumptions

Novo formato:

```text
ID
Assumption
Risk Level
Risk Rationale
Linked Decision ID
```

---

## Cross Reference Governance

Objetivo:

Criar rastreabilidade entre artefatos.

Campo padrão:

```text
Related IDs
```

Regras:

• apenas IDs existentes  
• sem ciclos  
• persistir entre estágios  
• não substituir texto  

Status:

Criado.

Ainda precisa ser aplicado nas tabelas.

---

# STATUS DO 01_NORMALIZER

READY WITH CONDITIONS

Pendências:

1 mover Cross Reference Governance

2 aplicar Related IDs

3 adicionar output_language no YAML

4 preservar IDs herdados

5 adicionar enum Final Normalized Context

---

# PRÓXIMA SESSÃO

Revisar:

02_ContextSegmenter

Validar:

• herança do 01  
• propagação da Decision Queue  
• propagação de IDs  
• Language Governance  
• Cross Reference Governance  
• segmentação sem perda de contexto  
• impedir promoção indevida para ACTIVE  

---

# COMANDO SUGERIDO

Revisar 02_ContextSegmenter.md usando PROJECT_CONTEXT_PACK_V2.md como contexto canônico do pipeline.