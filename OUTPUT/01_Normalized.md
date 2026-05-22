---
pipeline_stage: 1
artifact: normalized_context
generated_by: Normalizer
authoritative_level: medium
output_language: pt-BR
scope: Mixed
contains_superseded_items: true
last_updated_from:
  - 00_Brainstorm.md
---

# INPUT VERIFICATION

| ID | Filename | Role | Parsed Successfully | Contains Superseded Content | MVP Relevant |
|---|---|---|---|---|---|
| INP001 | 00_BrainStorm.md | Fonte primária de brainstorm, pivôs, regras de negócio, escopo funcional e hipóteses arquiteturais | Sim | Sim | Sim |
| INP002 | pipeline_config.yaml | Configuração de representação, idioma, schema e modo de saída | Sim | Não | Sim |
| INP003 | PipelineRules.md | Regras globais de governança, prioridade temporal, escopo, rastreabilidade e segurança de implementação | Sim | Não | Sim |

# INPUT QUALITY ASSESSMENT

| ID | Metric | Result | Status | Impact |
|---|---|---|---|---|
| IQA001 | Word Count | Alto, com conteúdo extenso e múltiplas rodadas de refinamento | PASS | A entrada é suficiente para normalização responsável, desde que os pivôs temporais sejam preservados. |
| IQA002 | Architectural Density | Alta | PASS | Há arquitetura, stack, multi tenancy, segurança, módulos, backend, frontend, mobile e escopo SaaS. |
| IQA003 | Business Rule Density | Alta | PASS | Há regras explícitas de planos, limites, preços, gratuidade perpétua, departamentos e fotos. |
| IQA004 | Scope Clarity | Média | WARN | O escopo evolui ao longo do brainstorm e mistura MVP, Phase 2, Future e Experimental. |
| IQA005 | Ambiguity Level | Alta | WARN | Há decisões abertas sobre identidade multi igreja, domínio próprio, SEO da SPA, permissões e modelo operacional. |
| IQA006 | Decision Explicitness | Média | WARN | Algumas decisões são explícitas, mas várias escolhas técnicas ainda aparecem como hipóteses ou propostas de agente. |

# 1. Core Product Intent

O produto é uma plataforma SaaS multi tenant para igrejas, voltada a administradores, pastores, líderes de departamentos, voluntários, membros e visitantes. O objetivo de negócio é permitir que igrejas publiquem presença digital institucional, organizem departamentos, notícias, sermões, eventos, membros, equipes e regras de participação com governança por plano. O MVP prioriza uma aplicação web mobile first com uma página SPA por igreja, módulos controlados por switches no painel administrativo e isolamento de dados por tenant. O sistema deve preservar compatibilidade futura com aplicativo Flutter, rede social, mensagens, finanças e recursos premium de personalização.

# 2. Active Architectural Decisions

| ID | Decision | State | Evidence | Priority |
|---|---|---|---|---|
| AD001 | O backend central será baseado em Supabase. | ACTIVE | O brainstorm afirma que web e mobile seriam alimentados por backend Supabase unificado. | Alta |
| AD002 | O MVP deve priorizar a aplicação web antes do aplicativo Flutter. | ACTIVE | O usuário decidiu que a rede social e o app mobile podem ficar para upgrade futuro e que é melhor implantar a aplicação web primeiro. | Alta |
| AD003 | A aplicação web deve seguir abordagem mobile first. | ACTIVE | O usuário avaliou a SPA como mobile first e diferenciadora para premium. | Alta |
| AD004 | Cada igreja deve ter uma experiência SPA própria. | ACTIVE | O usuário propôs uma página SPA para cada igreja, com partes para cada departamento e switches no admin. | Alta |
| AD005 | Departamentos devem ser criados livremente, mas limitados por plano. | ACTIVE | O usuário definiu criação livre com limites por plano. | Alta |
| AD006 | O plano Base deve ser gratuito e sem expiração. | ACTIVE | O usuário informou que igrejas pequenas podem usar por tempo indeterminado. | Alta |
| AD007 | O controle de módulos por switches no admin deve ser usado para ligar e desligar partes da SPA. | ACTIVE | O usuário explicitou switches para controlar partes ou módulos. | Alta |
| AD008 | A estratégia inicial de subdomínios por igreja foi substituída como direção principal do MVP pela SPA por igreja. | SUPERSEDED | A conversa evoluiu de subdomínios para avaliação de SPA como alternativa melhor para o MVP. | Alta |
| AD009 | A rede social deve permanecer como escopo futuro, não MVP. | FUTURE | O usuário disse que social network can be a future upgrade. | Média |
| AD010 | O aplicativo Flutter deve permanecer como compatibilidade futura, não prioridade do MVP. | FUTURE | O usuário priorizou a aplicação web e páginas de departamentos. | Média |
| AD011 | Templates livres ou construtor visual devem ser premium ou futuro. | FUTURE | O usuário sugeriu premium para template livre e templates prontos para reduzir esforço inicial. | Média |
| AD012 | Financeiro e doações online aparecem no brainstorm, mas não estão confirmados como MVP. | UNVALIDATED | Há menção inicial a finance service e doações, mas o foco posterior foi web, departamentos, notícias, planos e SPA. | Média |
| AD013 | RLS deve ser obrigatório para isolamento multi tenant. | ACTIVE | O brainstorm afirma RLS estrito e tenant_id em tabelas. | Alta |
| AD014 | Edge Functions devem expor serviços independentes. | ACTIVE | O brainstorm indica Supabase Edge Functions como APIs independentes e stateless. | Alta |
| AD015 | O uso de schemas PostgreSQL por módulo é uma direção técnica inicial, mas precisa ser validado contra a arquitetura final de MVP. | UNVALIDATED | A primeira proposta lista schemas como auth, member_management, departments, social_feed e finance, porém o MVP foi reduzido. | Média |

# 3. Architectural Evolution

Esta seção preserva a trajetória de decisões sem misturar direções substituídas com a arquitetura atual do MVP.

## 3A. Confirmed Architectural Pivots

| Pivot ID | Old Direction | New Direction | Decision Source | Decision Trigger | Reason | Approved By | State |
|---|---|---|---|---|---|---|---|
| PIV001 | Sistema completo com Web Admin Portal e Mobile App Flutter desde a especificação inicial | MVP web primeiro, mantendo Flutter como compatibilidade futura | USER_RESPONSE | SCOPE_CONTROL | Reduz complexidade inicial e permite validar valor do SaaS com menor superfície técnica. | USER | ACTIVE |
| PIV002 | Rede social, mensagens e social feed como módulos centrais da arquitetura | Rede social como upgrade futuro, com foco inicial em páginas web, departamentos e notícias | USER_RESPONSE | SCOPE_CONTROL | Evita contaminação do MVP por funcionalidades de alta complexidade operacional e de moderação. | USER | ACTIVE |
| PIV003 | Páginas por subdomínio ou domínio como direção principal | Página SPA por igreja, mobile first, com seções e módulos controlados no admin | USER_RESPONSE | COMPLEXITY_REDUCTION | Simplifica DNS, roteamento, operação inicial e experiência mobile. | USER | ACTIVE |
| PIV004 | Departamentos pré estruturados ou páginas dinâmicas isoladas | Departamentos criados livremente, limitados por plano | USER_RESPONSE | BUSINESS_RULE | A regra comercial passa a controlar quantidade permitida por plano, preservando flexibilidade para igrejas. | USER | ACTIVE |
| PIV005 | Plano gratuito possivelmente temporário | Plano Base gratuito por tempo indeterminado | USER_RESPONSE | BUSINESS_RULE | Pequenas igrejas podem usar sem custo enquanto respeitarem os limites do plano. | USER | ACTIVE |
| PIV006 | Template livre como possibilidade geral de customização | Templates prontos no início e template livre como premium ou futuro | USER_RESPONSE | COST_REDUCTION | Reduz esforço de desenvolvimento e cria diferencial comercial para planos superiores. | USER | ACTIVE |

## 3B. Proposed Architectural Pivots

| Proposal ID | Candidate Change | Inference Trigger | Why AI Suggested This | Expected Benefit | Risk if Ignored | Confidence | Requires Decision | Related IDs |
|---|---|---|---|---|---|---|---|---|
| PROP001 | Definir SSR híbrido para a primeira renderização da SPA pública | SEO em SPA | A SPA pura pode prejudicar indexação de páginas públicas de igreja, sermões e notícias. | Preservar experiência SPA sem sacrificar SEO básico. | Baixa descoberta orgânica, compartilhamentos ruins e metadados sociais incompletos. | HIGH | YES | AD004, RSK001, DQ001 |
| PROP002 | Definir modelo de identidade para membros que participam de mais de uma igreja | Ambiguidade de ownership | O brainstorm pergunta se membros poderão se associar a múltiplas igrejas, mas não há decisão. | Evitar retrabalho em auth, RLS, permissões e memberships. | Modelagem errada de usuário e tenant pode bloquear expansão futura. | HIGH | YES | AMB001, DQ002 |
| PROP003 | Separar tenant_core, subscription_manager, department_manager, news_feed, media_storage e member_management como módulos mínimos do MVP | Missing boundary | O brainstorm contém módulos e regras suficientes para separar responsabilidades sem gerar especificação detalhada. | Maior clareza para os próximos agentes e menor acoplamento. | Módulos podem misturar pricing, conteúdo, mídia e permissões. | MEDIUM | YES | AD001, AD014, DQ003 |
| PROP004 | Adiar finance, doações, Stripe, social feed, messaging e Flutter para Phase 2 ou Future | Future contamination | Esses itens aparecem no brainstorm, mas foram superados pelo foco web inicial. | Proteger o MVP contra excesso de escopo. | MVP fica grande demais e perde capacidade de entrega. | HIGH | YES | AD009, AD010, AD012, DQ004 |
| PROP005 | Definir política de templates por plano antes da especificação | Entitlement ambiguity | Há menção a templates prontos e template livre premium, mas os limites exatos ainda não estão fechados. | Permitir que requisitos e UI reflitam plano correto. | O produto pode entregar customização cara no plano errado. | MEDIUM | YES | AD011, AMB006, DQ005 |
| PROP006 | Validar se PostgreSQL schemas por módulo continuarão obrigatórios no MVP | Architecture simplification | A proposta inicial exige schemas por módulos, mas a arquitetura SPA simplificada pode usar menos schemas no MVP. | Evitar complexidade desnecessária na primeira versão. | Schema design excessivo pode atrasar implementação e gerar acoplamento artificial. | MEDIUM | YES | AD015, DQ006 |

## 3C. Decision Queue Integration

Os pivôs propostos que exigem decisão foram integrados diretamente na seção oficial `# 99. Decision Queue`.

# 4. Scope Segmentation

## 4A. Scope Statement

O escopo normalizado é um SaaS multi tenant de gestão e presença digital para igrejas, direcionado a administradores, pastores, líderes de departamentos, membros e visitantes. O MVP deve entregar uma aplicação web mobile first com uma SPA pública por igreja, painel administrativo, módulos ativáveis por switch, departamentos livres limitados por plano, notícias ou avisos em rich text, sermões, eventos básicos, membros, vínculos familiares, funções e equipes. O backend deve usar Supabase, isolamento por tenant e RLS. Flutter, rede social, mensagens, finanças, doações avançadas, domínio próprio e template livre são compatibilidades ou expansões futuras, salvo decisão posterior explícita.

## 4B. MVP Scope

| ID | Scope Item | Description | Business Purpose | Included Capabilities | Explicit Exclusions | State | Related IDs |
|---|---|---|---|---|---|---|---|
| MVP001 | SPA pública por igreja | Cada igreja possui uma experiência web única, mobile first, organizada por seções ou abas. | Permitir presença digital simples e centralizada para igrejas. | Home, seções visíveis, navegação mobile, conteúdo institucional, notícias e departamentos ativos. | Não inclui app Flutter, rede social completa ou domínio próprio obrigatório. | ACTIVE | AD003, AD004, PROP001 |
| MVP002 | Painel administrativo da igreja | Área para administradores e líderes gerenciarem conteúdo e módulos da igreja. | Dar autonomia operacional para igrejas configurarem a própria presença digital. | Administração de módulos, departamentos, notícias, sermões, eventos e mídia dentro dos limites do plano. | Não inclui automação financeira completa nem workflows complexos de aprovação. | ACTIVE | AD007, DOM006, BR001 |
| MVP003 | Departamentos configuráveis | A igreja pode criar departamentos com nomes livres, respeitando limites do plano. | Permitir adaptação a diferentes modelos de ministérios e organizações internas. | Criar, editar, ativar e desativar departamentos. | Não inclui template livre completo no plano Base. | ACTIVE | AD005, BR001, BR002, BR003 |
| MVP004 | Notícias e avisos com rich text | Conteúdo publicado para igreja geral ou departamento específico. | Manter membros e visitantes informados. | Título, conteúdo rich text, imagem, status de rascunho ou publicado, associação opcional a departamento. | Não inclui rede social, comentários, likes ou moderação social. | ACTIVE | AD009, DOM004, CIW001 |
| MVP005 | Sermões | Área para exibir sermões com data, autor, referência bíblica e assunto. | Expandir acesso ao conteúdo ministerial. | Cadastro via modal, listagem, filtros básicos e exibição pública na SPA. | Não inclui streaming avançado, transcrição automática ou podcast completo. | ACTIVE | DOM005, BR010 |
| MVP006 | Eventos básicos | Controle de eventos como cultos, bootcamps, reuniões, musicais e grupos. | Organizar agenda e participação da igreja. | Cadastro de eventos, exibição na SPA e possível QR Code para presença. | Não inclui pagamento de eventos ou integração com calendários externos no MVP, salvo decisão posterior. | UNVALIDATED | DOM007, AMB004, DQ007 |
| MVP007 | QR Code para evento ou sermão | Página ou mecanismo para redirecionar mobile ao conteúdo do evento e capturar presença. | Medir participação em eventos. | QR Code, acesso mobile, registro de presença ou contagem. | Não define ainda se presença é anônima, autenticada ou por check in. | UNVALIDATED | DOM008, AMB004, DQ007 |
| MVP008 | Membros e vínculos familiares | Cadastro de membros e relações familiares como filho, mãe, pai e outros. | Apoiar gestão pastoral e organizacional. | Registro de membros, vínculo familiar e consulta administrativa. | Não inclui CRM pastoral avançado nem consentimento jurídico detalhado. | ACTIVE | DOM009, RSK003 |
| MVP009 | Funções de membros | Membros podem possuir funções na igreja e tipos de vínculo. | Controlar responsabilidades e papéis internos. | Cadastro de função via domínio, funções como pastor e líder de música, tipos voluntário, remunerado, assalariado ou compensado. | Não inclui folha de pagamento ou gestão trabalhista. | ACTIVE | DOM010, BR009 |
| MVP010 | Equipes | Igrejas podem formar equipes compostas por membros e funções. | Organizar grupos como diáconos, professores e administração. | Criar equipes e associar membros com papéis. | Não inclui escala automática completa. | ACTIVE | DOM011 |
| MVP011 | Planos e limites | O SaaS deve aplicar limites por plano. | Viabilizar monetização e controle de custo. | Plano Base, Plano I, Plano II, limites de departamentos, membros e fotos. | Não inclui cobrança automatizada obrigatória no MVP. | ACTIVE | BR001, BR002, BR003, BR004 |
| MVP012 | Media Storage para fotos | Gerenciar imagens usadas em departamentos, notícias e páginas. | Controlar armazenamento por tenant e por plano. | Upload de fotos, contagem por tenant, limite por plano. | Não inclui vídeo social ou streaming adaptativo. | ACTIVE | BR003, DOM012 |
| MVP013 | Isolamento multi tenant com RLS | Todas as entidades de tenant devem ser isoladas por tenant_id. | Proteger dados entre igrejas. | tenant_id, políticas RLS e bloqueio de acesso cruzado. | Não define ainda todos os detalhes de autenticação multi igreja. | ACTIVE | AD013, RSK002, DQ002 |

## 4C. Phase 2 Scope

| ID | Scope Item | Description | Dependency | Reason for Phase 2 | State |
|---|---|---|---|---|---|
| PH2001 | Flutter Mobile App | Aplicativo móvel consumindo APIs do backend. | MVP web, APIs estáveis, autenticação e contratos de dados. | O usuário priorizou web primeiro. | FUTURE |
| PH2002 | Doações online e financeiro | Gestão de doações, dízimos e integrações de pagamento. | Definição de gateway, compliance financeiro e modelo de cobrança. | Apareceu no brainstorm inicial, mas não foi reafirmado no MVP final. | UNVALIDATED |
| PH2003 | Domínio próprio por igreja | Permitir que igrejas usem domínio próprio além da URL da plataforma. | Estratégia de DNS, SSL e suporte operacional. | Subdomínio foi substituído como prioridade por SPA, mas domínio próprio pode ser premium futuro. | FUTURE |
| PH2004 | Templates premium avançados | Permitir maior customização visual por plano. | Regras de entitlement, componentes seguros e editor validado. | Template livre pode aumentar complexidade inicial. | FUTURE |
| PH2005 | Inscrição avançada em eventos | Formulários, capacidade, pagamentos e integrações de calendário. | Evento básico estabilizado. | Eventos foram mencionados, mas detalhes avançados não foram decididos. | UNVALIDATED |
| PH2006 | Galeria avançada de mídia | Biblioteca reutilizável de fotos e possivelmente vídeos. | Media Storage básico e limites por plano. | Fotos têm limite explícito, mas galeria completa ainda é expansão. | FUTURE |

## 4D. Future Vision

| ID | Future Item | Description | Why Future | Risk if Pulled into MVP |
|---|---|---|---|---|
| FUT001 | Rede social interna | Posts, comentários, likes, mídia, moderação e realtime. | Usuário explicitamente colocou social network como future upgrade. | Eleva custo, moderação, segurança e complexidade de dados. |
| FUT002 | Messaging | Chat, salas, notificações push e realtime. | Depende de app mobile, estratégia de notificação e regras de privacidade. | Aumenta complexidade operacional e riscos de abuso. |
| FUT003 | Streaming de vídeo e Mux ou HLS | Upload e reprodução adaptativa de vídeo. | Pertence à visão de social/media avançada. | Pode gerar custo elevado e arquitetura prematura. |
| FUT004 | Template livre estilo builder | Editor visual com liberdade de layout. | Foi posicionado como premium ou futuro. | Pode virar um produto de CMS complexo dentro do MVP. |
| FUT005 | Multi igreja por usuário | Uma pessoa participar de múltiplas igrejas com uma conta. | A pergunta foi levantada, mas não decidida. | Pode quebrar modelo de RLS se incorporado sem desenho correto. |
| FUT006 | Integração de pagamentos para cobrança dos planos | Asaas, Stripe ou Mercado Pago para cobrança e bloqueio. | O usuário ainda não decidiu gateway. | Prematuridade pode bloquear MVP gratuito e gerar dependências externas. |

## 4E. Experimental Scope

| ID | Experimental Item | Hypothesis | Missing Validation | Decision Needed |
|---|---|---|---|---|
| EXP001 | SPA como substituta de subdomínios | Uma SPA por igreja simplifica operação e mantém boa experiência pública. | Validação de SEO, URL, compartilhamento, performance e roteamento. | DQ001 |
| EXP002 | Templates prontos com upgrade para template livre | Templates fixos reduzem custo e premium monetiza customização. | Definir quais planos recebem quais templates e o nível de liberdade. | DQ005 |
| EXP003 | QR Code como proxy de presença em eventos | Escanear QR Code permite medir participação. | Definir se a identificação exige login, formulário ou contagem anônima. | DQ007 |
| EXP004 | Schemas PostgreSQL por módulo | Schemas separados aumentam organização e isolamento lógico. | Validar se compensa para MVP ou se aumenta complexidade desnecessária. | DQ006 |
| EXP005 | Edge Function por serviço | Cada serviço independente melhora modularidade. | Definir granularidade real das funções no MVP. | DQ003 |

# 5. Business Rules

| ID | Business Rule | Source State | Evidence | Notes | Related IDs |
|---|---|---|---|---|---|
| BR001 | Plano Base permite até 5 departamentos. | ACTIVE | O usuário definiu plano base com 5 departamentos. | Regra explícita de limite. | MVP003, MVP011 |
| BR002 | Plano Base permite até 200 membros. | ACTIVE | O usuário definiu plano base com até 200 membros. | Regra explícita de limite. | MVP008, MVP011 |
| BR003 | Plano Base permite até 50 fotos. | ACTIVE | O usuário definiu plano base com 50 fotos. | Regra explícita de limite. | MVP012, MVP011 |
| BR004 | Plano Base tem custo zero. | ACTIVE | O usuário definiu custo zero. | Deve ser refletido no subscription_manager. | MVP011 |
| BR005 | Plano Base não expira. | ACTIVE | O usuário disse tempo indeterminado para igrejas pequenas. | expires_at nulo ou regra equivalente. | MVP011, AD006 |
| BR006 | Plano I aumenta limites em 3 vezes. | ACTIVE | O usuário definiu aumento em 3x. | Departamentos 15, membros 600, fotos 150, se aplicado linearmente. | MVP011 |
| BR007 | Plano I custa R$ 200. | ACTIVE | O usuário definiu custo 200. | Periodicidade presumida como mensal pelo contexto do SaaS, mas deve ser validada. | AMB005, DQ008 |
| BR008 | Plano II aumenta limites em 4 vezes. | ACTIVE | O usuário definiu aumento em 4x. | Departamentos 20, membros 800, fotos 200, se aplicado linearmente. | MVP011 |
| BR009 | Plano II custa R$ 400. | ACTIVE | O usuário definiu custo 400. | Periodicidade presumida como mensal pelo contexto do SaaS, mas deve ser validada. | AMB005, DQ008 |
| BR010 | Departamentos podem ser criados livremente dentro dos limites do plano. | ACTIVE | O usuário respondeu criar livremente, com limites de acordo com plano. | Não há lista fixa de departamentos no MVP. | MVP003 |
| BR011 | Módulos ou partes da SPA podem ser ligados e desligados pelo admin. | ACTIVE | O usuário descreveu switches no admin. | Deve respeitar entitlement por plano. | MVP002, AD007 |
| BR012 | Funções de membros podem ser voluntárias, remuneradas, assalariadas ou compensadas. | ACTIVE | O brainstorm lista os tipos. | Não implica folha de pagamento. | MVP009 |
| BR013 | Membros podem ter funções como pastor, music manager, segundo pastor e pastor infantil. | ACTIVE | O brainstorm lista exemplos de funções. | Funções devem ser domínio configurável. | MVP009 |
| BR014 | Igrejas podem ter equipes compostas por membros com funções. | ACTIVE | O brainstorm cita deacon groups, teachers, administrative. | Pode impactar permissões e escalas futuras. | MVP010 |
| BR015 | Sermões devem conter data, autor, referência bíblica e assunto. | ACTIVE | Primeira linha funcional do brainstorm. | Campos mínimos para o domínio de sermões. | MVP005 |

# 6. Technical Constraints

| ID | Constraint | State | Evidence | Rationale | Related IDs |
|---|---|---|---|---|---|
| TC001 | Supabase deve ser o backend base. | ACTIVE | O brainstorm define backend unificado Supabase. | Centraliza autenticação, banco, RLS, Storage e Edge Functions. | AD001 |
| TC002 | RLS deve ser aplicado em dados multi tenant. | ACTIVE | O brainstorm enfatiza Row Level Security por tenant. | Protege uma igreja contra acesso a dados de outra. | AD013, RSK002 |
| TC003 | Tabelas multi tenant devem possuir tenant_id. | ACTIVE | O brainstorm define tenant_id em todas as tabelas dos módulos. | Necessário para isolamento e políticas RLS. | AD013, MVP013 |
| TC004 | Edge Functions devem atuar como APIs REST independentes. | ACTIVE | O brainstorm exige funções stateless por serviço. | Reduz acesso direto do cliente e preserva contratos modulares. | AD014 |
| TC005 | Web deve usar Next.js ou React. | ACTIVE | O brainstorm cita Next.js/React web portal e SPA. | Base do portal administrativo e da SPA pública. | AD003, AD004 |
| TC006 | Aplicação deve ser mobile first. | ACTIVE | O usuário avaliou SPA mobile first. | Prioriza consumo em smartphones. | AD003 |
| TC007 | Flutter não deve dirigir o MVP. | FUTURE | O usuário priorizou web. | Mantém compatibilidade, mas não condiciona MVP. | AD010 |
| TC008 | Social Realtime não deve contaminar MVP. | FUTURE | Social feed e messaging foram empurrados para futuro. | Evita complexidade de realtime no MVP. | AD009, CIW001 |
| TC009 | Storage deve considerar limites de fotos por plano. | ACTIVE | O usuário definiu limite de fotos. | Necessário para controle de custo e entitlement. | MVP012, BR003 |
| TC010 | SSR ou renderização inicial indexável deve ser avaliada para SPA pública. | UNVALIDATED | A SPA foi proposta, mas SEO foi apontado como risco. | Evitar problemas de indexação e compartilhamento. | PROP001, DQ001 |
| TC011 | Schemas PostgreSQL por módulo precisam de validação para o MVP. | UNVALIDATED | A proposta inicial sugere schemas por módulos, mas escopo mudou. | Pode ser útil, mas também pode aumentar complexidade. | AD015, DQ006 |
| TC012 | Rich text deve ser suportado para conteúdo administrativo. | ACTIVE | O usuário escolheu rich text editor. | Notícias e páginas precisam de conteúdo formatado. | MVP004 |

# 6A. Architectural Decision Registry

| Decision ID | Decision | Category | Source | Confidence | Validation Required | Validation Reason | Current State | Related IDs |
|---|---|---|---|---|---|---|---|---|
| ADR001 | Usar Supabase como backend central do SaaS. | ARCHITECTURAL_DIRECTION | USER_EXPLICIT | HIGH | NO | Decisão explícita e recorrente. | ACTIVE | AD001, TC001 |
| ADR002 | Aplicar isolamento multi tenant com tenant_id e RLS. | ARCHITECTURAL_DIRECTION | USER_EXPLICIT | HIGH | YES | A regra é clara, mas detalhes de auth e multi igreja ainda precisam de decisão. | ACTIVE | AD013, TC002, DQ002 |
| ADR003 | Priorizar MVP web antes do Flutter. | BUSINESS_CONSTRAINT | USER_RESPONSE | HIGH | NO | Pivot explícito de escopo. | ACTIVE | AD002, PIV001 |
| ADR004 | Usar SPA por igreja como experiência pública principal. | ARCHITECTURAL_DIRECTION | USER_RESPONSE | HIGH | YES | Precisa validar SEO, rotas, SSR e compartilhamento. | ACTIVE | AD004, PROP001, DQ001 |
| ADR005 | Usar switches no admin para controlar módulos e seções. | ARCHITECTURAL_DIRECTION | USER_RESPONSE | HIGH | YES | Precisa definir quais módulos são base, pagos, bloqueados ou futuros. | ACTIVE | AD007, BR011, DQ009 |
| ADR006 | Criar departamentos livremente com limites por plano. | BUSINESS_CONSTRAINT | USER_RESPONSE | HIGH | NO | Regra explícita. | ACTIVE | AD005, BR010 |
| ADR007 | Plano Base gratuito sem expiração. | BUSINESS_CONSTRAINT | USER_RESPONSE | HIGH | NO | Regra explícita. | ACTIVE | AD006, BR005 |
| ADR008 | Manter rede social como futuro. | BUSINESS_CONSTRAINT | USER_RESPONSE | HIGH | NO | Decisão explícita de adiar. | FUTURE | AD009, FUT001 |
| ADR009 | Manter Flutter como futuro. | BUSINESS_CONSTRAINT | USER_RESPONSE | HIGH | NO | Decisão explícita de priorizar web. | FUTURE | AD010, PH2001 |
| ADR010 | Usar templates prontos inicialmente e template livre como premium ou futuro. | ARCHITECTURAL_DIRECTION | USER_RESPONSE | HIGH | YES | Precisa mapear planos e liberação por entitlement. | ACTIVE | AD011, DQ005 |
| ADR011 | Usar schemas PostgreSQL por módulo. | TECHNICAL_HYPOTHESIS | USER_EXPLICIT | MEDIUM | YES | Escopo mudou e a utilidade no MVP precisa ser validada. | UNVALIDATED | AD015, DQ006 |
| ADR012 | Criar subscription_manager como controlador de planos. | ARCHITECTURAL_DIRECTION | AGENT_INFERENCE | LOW | YES | Surgiu como proposta técnica a partir das regras de planos. | CANDIDATE | MVP011, DQ003 |
| ADR013 | Criar media_storage como módulo separado. | ARCHITECTURAL_DIRECTION | AGENT_INFERENCE | LOW | YES | Derivado do limite de fotos e uso de mídia, mas não explicitamente aprovado como módulo. | CANDIDATE | MVP012, DQ003 |
| ADR014 | Implementar QR Code para presença em eventos. | TECHNICAL_HYPOTHESIS | USER_EXPLICIT | MEDIUM | YES | Intenção explícita, mas fluxo de identificação não está definido. | UNVALIDATED | MVP007, DQ007 |
| ADR015 | Doações e finance service não fazem parte do MVP por padrão. | BUSINESS_CONSTRAINT | AGENT_INFERENCE | MEDIUM | YES | A função aparece no brainstorm inicial, mas não foi reafirmada após o pivot web. | CANDIDATE | AD012, DQ004 |

# 7. Domain Concepts

| ID | Concept | Description | Category | State | Related IDs |
|---|---|---|---|---|---|
| DOM001 | Igreja | Organização cliente do SaaS e unidade principal de tenant. | TENANT | ACTIVE | MVP001, MVP013 |
| DOM002 | Tenant | Identificador lógico que separa dados, branding, módulos e limites da igreja. | TENANT | ACTIVE | TC003, ADR002 |
| DOM003 | SPA da igreja | Página ou experiência web única da igreja com seções modulares. | UX | ACTIVE | MVP001, AD004 |
| DOM004 | Departamento | Área ou ministério criado livremente pela igreja, como jovens, kids, casais ou ação social. | ORGANIZATION | ACTIVE | MVP003, BR010 |
| DOM005 | Notícia ou aviso | Conteúdo publicado na igreja geral ou em departamento específico. | CONTENT | ACTIVE | MVP004 |
| DOM006 | Sermão | Conteúdo ministerial com data, autor, referência bíblica e assunto. | CONTENT | ACTIVE | MVP005, BR015 |
| DOM007 | Evento | Culto, bootcamp, reunião de grupo, musical ou encontro da igreja. | EVENT | ACTIVE | MVP006 |
| DOM008 | QR Code de evento | Mecanismo para direcionar usuário mobile e medir presença. | EVENT | UNVALIDATED | MVP007, AMB004 |
| DOM009 | Membro | Pessoa vinculada à igreja, com dados, família, função e participação. | ACTOR | ACTIVE | MVP008 |
| DOM010 | Família | Relação entre membros como pai, mãe, filho ou outros vínculos. | DATA | ACTIVE | MVP008 |
| DOM011 | Função de membro | Papel exercido na igreja, como pastor, líder de música ou professor. | ORGANIZATION | ACTIVE | MVP009 |
| DOM012 | Tipo de função | Classificação da função como voluntária, remunerada, assalariada ou compensada. | ORGANIZATION | ACTIVE | BR012 |
| DOM013 | Equipe | Grupo de membros com funções, como diáconos, professores ou administração. | ORGANIZATION | ACTIVE | MVP010 |
| DOM014 | Plano | Pacote comercial com preço, limites e permissões. | SUBSCRIPTION | ACTIVE | MVP011, BR001 |
| DOM015 | Limite de plano | Quantidade máxima de departamentos, membros e fotos por plano. | SUBSCRIPTION | ACTIVE | BR001, BR002, BR003 |
| DOM016 | Feature Flag | Controle de ativação ou desativação de módulos e seções por igreja. | UX | ACTIVE | AD007, BR011 |
| DOM017 | Foto | Mídia visual armazenada e limitada por plano. | CONTENT | ACTIVE | MVP012 |
| DOM018 | Rich Text | Conteúdo formatado para notícias, páginas ou descrições. | CONTENT | ACTIVE | TC012 |
| DOM019 | Template pronto | Layout fixo ou controlado para reduzir esforço inicial. | UX | ACTIVE | ADR010 |
| DOM020 | Template livre | Customização visual avançada com possível editor de blocos. | UX | FUTURE | FUT004 |
| DOM021 | Social Feed | Rede social com posts, comentários, likes e mídia. | CONTENT | FUTURE | FUT001 |
| DOM022 | Messaging | Chat, salas e notificações. | INTEGRATION | FUTURE | FUT002 |
| DOM023 | Financeiro | Doações, dízimos e integração de pagamentos. | INTEGRATION | UNVALIDATED | PH2002 |
| DOM024 | Aplicativo Flutter | Aplicativo mobile futuro consumindo APIs. | UX | FUTURE | PH2001 |
| DOM025 | Domínio próprio | Possibilidade futura de usar domínio da igreja. | INTEGRATION | FUTURE | PH2003 |
| DOM026 | Subscription Manager | Módulo candidato para centralizar planos e limites. | SUBSCRIPTION | ASSUMPTION | ADR012, DQ003 |
| DOM027 | Media Storage | Módulo candidato para upload, contagem e uso de fotos. | CONTENT | ASSUMPTION | ADR013, DQ003 |

# 8. Ambiguities

| ID | Ambiguity | Impact | Needed Resolution | Linked Decision ID |
|---|---|---|---|---|
| AMB001 | Não está definido se uma conta de membro poderá participar de múltiplas igrejas. | Alto, afeta auth, memberships, RLS e modelagem de usuário. | Definir conta bloqueada a uma igreja ou conta global com vínculos múltiplos. | DQ002 |
| AMB002 | Não está definido se domínio próprio entra no MVP, Phase 2 ou premium. | Médio, afeta DNS, SSL, suporte e roteamento. | Classificar domínio próprio como fora do MVP ou premium futuro. | DQ010 |
| AMB003 | Não está definido se os preços R$ 200 e R$ 400 são mensais. | Alto, afeta assinatura, cobrança e comunicação comercial. | Confirmar periodicidade dos planos pagos. | DQ008 |
| AMB004 | Não está definido como o QR Code identifica presença. | Alto, afeta privacidade, login, evento e métricas. | Definir presença anônima, autenticada, por formulário ou por membro logado. | DQ007 |
| AMB005 | Não está definido se cobrança dos planos pagos será automatizada no MVP. | Médio, afeta gateway, bloqueio por inadimplência e operação manual. | Decidir se pagamentos entram no MVP ou ficam administrativos manuais. | DQ011 |
| AMB006 | Não está definido quais templates cada plano pode usar. | Médio, afeta UX, entitlement e monetização premium. | Mapear templates por plano e limite de customização. | DQ005 |
| AMB007 | Não está definido quais módulos são switches do Plano Base, Plano I e Plano II. | Alto, afeta feature flags, UI e regras de acesso. | Definir matriz de módulos por plano. | DQ009 |
| AMB008 | Não está claro se financeiro e doações devem sair do MVP completamente. | Médio, pois aparecem no brainstorm inicial. | Confirmar como Phase 2 ou Future. | DQ004 |
| AMB009 | Não está definido o nível de permissão dos líderes de departamentos. | Alto, afeta segurança e administração de conteúdo. | Definir papéis, permissões e escopos por departamento. | DQ012 |
| AMB010 | Não está definido se eventos terão inscrição, capacidade, pagamento ou apenas divulgação. | Médio, afeta modelo de dados e UX. | Definir evento básico do MVP. | DQ013 |
| AMB011 | Não está definido se schemas PostgreSQL por módulo serão obrigatórios no MVP. | Médio, afeta banco, migrations e complexidade inicial. | Validar estratégia de schemas. | DQ006 |
| AMB012 | Não está definido se Edge Function por serviço será literal ou apenas orientação modular. | Médio, afeta número de endpoints e manutenção. | Definir granularidade mínima de APIs. | DQ003 |
| AMB013 | Não está definido como consentimento e privacidade de fotos e dados de membros serão tratados. | Alto, afeta segurança, LGPD e publicação de imagens. | Definir política mínima de consentimento e visibilidade. | DQ014 |

# 9. Dangerous Assumptions

| ID | Assumption | Risk Level | Risk Rationale | Linked Decision ID |
|---|---|---|---|---|
| RSK001 | Assumir que uma SPA pública terá SEO adequado sem SSR ou geração inicial indexável. | High | A decisão de SPA é explícita, mas a estratégia de indexação não foi decidida. | DQ001 |
| RSK002 | Assumir que RLS por tenant_id resolve toda a segurança sem decidir modelo multi igreja de usuário. | Critical | Se um usuário puder pertencer a várias igrejas, tenant_id em metadata simples pode ser insuficiente. | DQ002 |
| RSK003 | Assumir que cadastro de família e membros não exige regras de privacidade específicas. | High | Dados familiares e de membros são sensíveis operacionalmente e exigem controle de acesso. | DQ014 |
| RSK004 | Assumir que líderes de departamento podem publicar conteúdo sem workflow de permissão. | High | Pode permitir alteração indevida de conteúdo público da igreja. | DQ012 |
| RSK005 | Assumir periodicidade mensal para Plano I e Plano II. | Medium | O usuário informou custo, mas não informou periodicidade. | DQ008 |
| RSK006 | Assumir que limites 3x e 4x se aplicam linearmente a todos os recursos sem exceção. | Medium | A regra sugere aumento proporcional, mas precisa confirmar se todos os recursos seguem a mesma multiplicação. | DQ008 |
| RSK007 | Assumir que finance e doações estão fora do MVP sem decisão explícita final. | Medium | O foco posterior indica exclusão, mas o brainstorm inicial inclui finance service. | DQ004 |
| RSK008 | Assumir que módulo subscription_manager está aprovado. | Medium | O módulo é uma inferência coerente, mas o usuário aprovou regras de planos, não necessariamente esse módulo. | DQ003 |
| RSK009 | Assumir que media_storage como módulo independente está aprovado. | Medium | Há limite de fotos, mas o módulo técnico foi inferido. | DQ003 |
| RSK010 | Assumir que QR Code de evento pode registrar quem está no evento sem fricção. | High | Identificar presença exige login, consentimento ou coleta mínima de dados. | DQ007 |
| RSK011 | Assumir que schemas por módulo são obrigatórios apesar do pivot para MVP simplificado. | Medium | Pode gerar complexidade prematura. | DQ006 |
| RSK012 | Assumir que templates prontos reduzem esforço sem limitar demais as igrejas. | Low | A hipótese é plausível, mas depende da quantidade e qualidade dos templates. | DQ005 |

# 10. Context Integrity Warnings

| ID | Warning | Severity | Action | Related IDs |
|---|---|---|---|---|
| CIW001 | Rede social, messaging e realtime aparecem no brainstorm inicial, mas foram deslocados para futuro. | High | Não permitir que esses módulos entrem no MVP sem nova decisão explícita. | AD009, FUT001, FUT002 |
| CIW002 | Subdomínios foram discutidos, mas a direção mais recente favorece SPA por igreja. | High | Marcar subdomínio como superseded para MVP e domínio próprio como futuro ou decisão pendente. | AD008, AMB002 |
| CIW003 | Flutter foi parte da arquitetura inicial, mas o MVP atual é web first. | Medium | Não gerar requisitos Flutter no estágio 04 para MVP. | AD010, PH2001 |
| CIW004 | Finance e doações aparecem como arquitetura inicial, mas não foram reafirmados no MVP reduzido. | Medium | Exigir decisão antes de tratá-los como requisito MVP. | AD012, DQ004 |
| CIW005 | O brainstorm mistura especificação, arquitetura, resposta de IA e decisões do usuário. | High | Aplicar prioridade temporal e separar USER_RESPONSE de AGENT_INFERENCE. | PIV001, PIV002, PIV003 |
| CIW006 | Plano gratuito perpétuo pode gerar custo operacional se limites de fotos e tráfego não forem controlados. | Medium | Manter limites, compressão e validação de upload. | BR003, BR005, MVP012 |
| CIW007 | Switches de módulos podem virar entitlement comercial sem matriz por plano. | High | Criar decisão de matriz de módulos por plano. | BR011, DQ009 |
| CIW008 | Dados de membros, família e presença exigem controle de privacidade e permissões. | High | Definir política mínima de dados sensíveis antes de especificar fluxos. | RSK003, DQ014 |
| CIW009 | Usar Edge Function por serviço literalmente pode multiplicar endpoints cedo demais. | Medium | Validar granularidade prática antes da especificação. | AMB012, DQ003 |
| CIW010 | O Normalizer não deve transformar propostas de IA em decisões aprovadas. | High | Classificar inferências como CANDIDATE, ASSUMPTION ou UNVALIDATED. | ADR012, ADR013 |

# 11. Final Normalized Context

| ID | Context Statement | State |
|---|---|---|
| FNC001 | O produto é um SaaS multi tenant para igrejas. | ACTIVE |
| FNC002 | O MVP deve ser web first. | ACTIVE |
| FNC003 | A experiência pública principal deve ser uma SPA mobile first por igreja. | ACTIVE |
| FNC004 | A SPA deve conter partes, seções ou módulos controláveis pelo admin. | ACTIVE |
| FNC005 | O backend deve usar Supabase. | ACTIVE |
| FNC006 | O isolamento de dados por tenant é obrigatório. | ACTIVE |
| FNC007 | RLS deve ser aplicado para proteger dados entre igrejas. | ACTIVE |
| FNC008 | Departamentos devem ser criados livremente dentro dos limites do plano. | ACTIVE |
| FNC009 | O Plano Base deve ter custo zero. | ACTIVE |
| FNC010 | O Plano Base deve existir por tempo indeterminado, desde que respeite os limites. | ACTIVE |
| FNC011 | O Plano Base deve limitar 5 departamentos, 200 membros e 50 fotos. | ACTIVE |
| FNC012 | O Plano I deve ampliar limites em 3 vezes e custar R$ 200. | ACTIVE |
| FNC013 | O Plano II deve ampliar limites em 4 vezes e custar R$ 400. | ACTIVE |
| FNC014 | A periodicidade dos preços dos planos pagos ainda precisa ser confirmada. | UNVALIDATED |
| FNC015 | Notícias e avisos em rich text pertencem ao MVP. | ACTIVE |
| FNC016 | Sermões com data, autor, referência bíblica e assunto pertencem ao MVP. | ACTIVE |
| FNC017 | Eventos básicos pertencem ao MVP, mas o fluxo de presença por QR Code ainda precisa de decisão. | UNVALIDATED |
| FNC018 | Cadastro de membros e vínculos familiares pertence ao MVP. | ACTIVE |
| FNC019 | Funções de membros e equipes pertencem ao MVP. | ACTIVE |
| FNC020 | Rede social interna não pertence ao MVP. | FUTURE |
| FNC021 | Messaging não pertence ao MVP. | FUTURE |
| FNC022 | Flutter não pertence ao MVP, mas deve ser preservado como compatibilidade futura. | FUTURE |
| FNC023 | Financeiro e doações não devem ser tratados como MVP sem nova decisão explícita. | UNVALIDATED |
| FNC024 | Subdomínios como direção principal do MVP foram substituídos pela SPA por igreja. | SUPERSEDED |
| FNC025 | Domínio próprio pode ser visão futura ou premium, mas não está confirmado no MVP. | FUTURE |
| FNC026 | Templates prontos pertencem à direção inicial, enquanto template livre deve ser premium ou futuro. | ACTIVE |
| FNC027 | Subscription Manager é uma proposta técnica coerente, mas ainda deve ser formalmente validada. | UNVALIDATED |
| FNC028 | Media Storage é uma proposta técnica coerente, mas ainda deve ser formalmente validada. | UNVALIDATED |
| FNC029 | Schemas PostgreSQL por módulo aparecem como direção inicial, mas precisam ser revalidados frente ao MVP simplificado. | UNVALIDATED |
| FNC030 | O modelo de conta multi igreja precisa ser decidido antes da extração final de decisões. | UNVALIDATED |

# 99. Decision Queue

| Decision ID | Origin Stage | Decision Topic | Category | Decision State | Decision Policy | Required Before Stage | Options | Recommendation | Owner | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| DQ001 | 01_Normalizer | Estratégia de SEO e renderização para SPA pública | ARCHITECTURE | OPEN | REQUIRED | 04_Requirements | SPA pura, SSR híbrido, SSG por igreja, rotas indexáveis por seção | Adotar SSR híbrido ou geração indexável para páginas públicas, mantendo navegação SPA após carregamento inicial. | ARCHITECT | NEEDS_ANALYSIS |
| DQ002 | 01_Normalizer | Modelo de identidade para usuário que participa de uma ou múltiplas igrejas | ARCHITECTURE | OPEN | REQUIRED | 03_Decisions | Conta presa a um tenant, conta global com memberships, contas separadas por igreja | Decidir antes de modelar auth, RLS e permissões. | USER | NEEDS_USER_DECISION |
| DQ003 | 01_Normalizer | Modularização mínima do backend no MVP | ARCHITECTURE | OPEN | REQUIRED | 03_Decisions | Módulos separados por Edge Function, módulos agrupados, camada híbrida | Validar tenant_core, department_manager, news_feed, media_storage, member_management e subscription_manager como módulos mínimos ou candidatos. | ARCHITECT | NEEDS_ANALYSIS |
| DQ004 | 01_Normalizer | Exclusão ou inclusão de finance, doações, social feed, messaging e Flutter no MVP | BUSINESS_SCOPE | OPEN | REQUIRED | 03_Decisions | Excluir do MVP, incluir parcialmente, manter como Phase 2, manter como Future | Manter fora do MVP salvo decisão explícita contrária. | USER | NEEDS_USER_DECISION |
| DQ005 | 01_Normalizer | Política de templates por plano | BUSINESS_RULE | OPEN | REQUIRED | 04_Requirements | Templates iguais para todos, mais templates por plano, template livre no Plano II, template livre apenas premium futuro | Definir antes de classificar requisitos de UI e entitlement. | USER | NEEDS_USER_DECISION |
| DQ006 | 01_Normalizer | Uso obrigatório de schemas PostgreSQL por módulo no MVP | DATA | OPEN | WARN | 05_Specification | Schemas por módulo, schema único com prefixos, híbrido | Validar custo e benefício frente ao MVP simplificado. | ARCHITECT | NEEDS_ANALYSIS |
| DQ007 | 01_Normalizer | Modelo de presença via QR Code | DATA | OPEN | REQUIRED | 04_Requirements | Presença anônima, presença com login, presença por formulário, presença por membro autenticado | Definir antes de gerar requisitos de evento e presença. | USER | NEEDS_USER_DECISION |
| DQ008 | 01_Normalizer | Periodicidade e aplicação dos preços dos planos | BUSINESS_RULE | OPEN | REQUIRED | 04_Requirements | Mensal, anual, mensal com desconto anual, preço promocional | Confirmar periodicidade de R$ 200 e R$ 400 e se 3x e 4x se aplicam a todos os limites. | USER | NEEDS_USER_DECISION |
| DQ009 | 01_Normalizer | Matriz de módulos por plano e switches do admin | BUSINESS_RULE | OPEN | REQUIRED | 04_Requirements | Todos os switches no Base, alguns bloqueados por plano, módulos premium visíveis com upsell, módulos invisíveis sem entitlement | Definir quais módulos aparecem e quais podem ser ativados por plano. | USER | NEEDS_USER_DECISION |
| DQ010 | 01_Normalizer | Tratamento de domínio próprio e subdomínio | BUSINESS_SCOPE | DEFERRED | OPTIONAL | 05_Specification | Fora do MVP, Phase 2, Premium, suporte manual | Tratar domínio próprio como futuro ou premium até decisão contrária. | USER | CARRY_FORWARD |
| DQ011 | 01_Normalizer | Cobrança automatizada dos planos pagos | INTEGRATION | OPEN | WARN | 05_Specification | Manual inicialmente, Asaas, Stripe, Mercado Pago, outro gateway | Não bloquear o MVP gratuito, mas decidir antes de especificar cobrança. | USER | NEEDS_USER_DECISION |
| DQ012 | 01_Normalizer | Permissões de líderes de departamento | SECURITY | OPEN | REQUIRED | 04_Requirements | Admin global, líder por departamento, editor de conteúdo, visualizador | Definir papéis e escopos de publicação antes da especificação. | USER | NEEDS_USER_DECISION |
| DQ013 | 01_Normalizer | Escopo de eventos no MVP | BUSINESS_SCOPE | OPEN | REQUIRED | 04_Requirements | Divulgação simples, inscrição, capacidade, pagamento, integração calendário | Manter eventos básicos até definição explícita. | USER | NEEDS_USER_DECISION |
| DQ014 | 01_Normalizer | Política mínima de privacidade para membros, família, fotos e presença | SECURITY | OPEN | REQUIRED | 04_Requirements | Apenas admin vê dados, líder vê escopo limitado, membro controla visibilidade, consentimento explícito | Definir regra mínima antes de detalhar requisitos de dados pessoais. | GOVERNANCE | NEEDS_ANALYSIS |
