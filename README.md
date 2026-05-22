## README
## Structured Spec-Driven Kit 
Spec-driven development (SDD) is a software development methodology in which an executable, version-controlled specification - not the code - is the single source of truth. 
The team (or an AI coding agent) first writes an idea of what the system should do, then derives an implementation plan, breaks it into atomic tasks, and only then generates the code. 
Spec-driven development in AI is the practice of writing a structured, versioned specification before invoking an AI coding agent, 
so the agent has explicit goals, constraints, and acceptance criteria. 
It replaces ad-hoc prompting ("vibe coding") with a disciplined Spec → Plan → Tasks → Implement loop driven by tools.
Main Diffrence of SSK is that we can put ideas , inital concepts, like brainstorm like initial step to produce SDD. Normally tools asks padronized inputs like user stories and others.
SSK gets brainstorm , chunks , organize, structure, audit and validate flows.

## Objective 
Take an idea of system, break in parts, organize, and stablish all specs. Audit tehm, validate and finally generate all specs. 

## Pipeline 
PROJECT: SSK PIPELINE

/INPUT
    00_BrainStorm.md

/PROMPTS
    01_Normalizer.md
    02_ContextSegmenter.md
    03_DecisionExtractor.md
    04_RequirementClassifier.md
    05_SpecGenerator.md
    06_SpecAuditor.md
    07_SpecGovernor.md

/OUTPUT
    01_Normalized.md
    02_ContextSegments.md
    03_Decisions.md
    04_Requirements.md
    05_Specification.md
    06_Audit.md
    07_Governance.md

/RULES
    PipelineRules.md

## FLOW
Você executará um pipeline de 7 etapas.

Regras:
1. Execute uma etapa por vez.
2. A saída da etapa N deve ser usada como entrada obrigatória da etapa N+1.
3. Não pule etapas.
4. Ao final de cada etapa, gere um bloco chamado OUTPUT_ETAPA_N.
5. Antes de iniciar a próxima etapa, valide se o OUTPUT_ETAPA_N está completo.
6. Se houver inconsistência, corrija antes de avançar.
7. No final, entregue apenas o resultado consolidado e um log resumido das decisões.

Pipeline:
Etapa 1: Normalizer
Etapa 2: Context Segmenter
Etapa 3: Decision Extractor
Etapa 4: Requirement Classifier
Etapa 5: Spec Generator
Etapa 6: Spec Auditor
Etapa 7: Spec Governor

Entrada inicial:
00_BrainStorm.md

## Exemplo 
Um chat principal do pipeline

Exemplo:

CHAT:
	SDD Pipeline Execution

	Nesse chat:
	você anexa o brainstorm
	anexa os prompts
	manda executar etapa por etapa

## Fluxo manual inicial
Passo 1
Anexe:
	Brainstorm.md
	01_Normalizer.md

	E diga:

	Execute o prompt 01_Normalizer.md usando Brainstorm.md.
	Gere 01_Normalized.md.

Passo 2
Anexe:
	01_Normalized.md
	02_ContextSegmenter.md

	E diga:

	Execute o 02_ContextSegmenter.md usando 01_Normalized.md.
	Gere 02_ContextSegments.md.

