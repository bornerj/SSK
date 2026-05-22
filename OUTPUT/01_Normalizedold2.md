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
|---|---|---:|---:|---:|
| 01_Normalizer.md | Stage prompt and output contract for Normalizer | Yes | No | Yes |
| 00_BrainStorm.md | Primary brainstorm and product context | Yes | Yes | Yes |
| PipelineRules.md | Global SSK pipeline rules | Yes | No | Yes |
| pipeline_config.yaml | Output mode and representation configuration | Yes | No | Yes |

# INPUT QUALITY ASSESSMENT

| Metric | Result | Status | Impact |
|---|---|---|---|
| Word Count | Greater than 150 words | PASS | Sufficient volume for normalization. |
| Architectural Density | High, but mixed across historical pivots | WARN | Architecture must be normalized by temporal priority because older directions conflict with later pivots. |
| Business Rule Density | Medium | PASS | Plan limits, pricing, and free plan duration are explicit enough to preserve as business rules. |
| Scope Clarity | Medium | WARN | Latest MVP direction is clearer, but several earlier modules remain future or superseded. |
| Ambiguity Level | Medium to High | WARN | User intent is present, but unresolved items remain around routing, premium boundaries, data ownership, and admin permissions. |
| Decision Explicitness | Medium | WARN | Some decisions are explicit, while several technical choices came from assistant proposals and remain unvalidated. |

# 1. Core Product Intent

The product is a multi tenant Church Management System focused first on a web based, mobile first church presence and administration experience. The target users are church administrators, pastors, department leaders, members, visitors, and SaaS platform administrators. The business purpose is to let each church manage its public institutional page, departments, news, sermons, events, members, families, and ministry structure within a controlled SaaS model. The normalized MVP direction is a web application with one SPA style page per church, admin controlled switches for visible sections or modules, Supabase as backend foundation, tenant isolation through RLS, and subscription based limits. Mobile app, social network, advanced finance, messaging, and free layout builder are future or premium scope unless explicitly promoted later.

# 2. Active Architectural Decisions

| ID | Decision | State | Evidence | Priority |
|---|---|---|---|---|
| AD001 | Product category is a Church Management System offered as SaaS for churches. | ACTIVE | Brainstorm states church system and later describes multi tenant SaaS platform. | High |
| AD002 | MVP should prioritize web application before mobile app. | ACTIVE | Explicit pivot says social network can be future upgrade and it is better to deploy web application first. | High |
| AD003 | One SPA style page per church is the latest preferred direction. | ACTIVE | Latest explicit user question proposes SPA per church with department parts and switches, replacing subdomain first model. | High |
| AD004 | Departments are controlled by admin switches and can be turned on or off. | ACTIVE | Initial and latest input mention departments controlled by switches in admin page. | High |
| AD005 | Departments can be created freely, but with limits according to plan. | ACTIVE | User explicitly stated departments should be created freely with plan limits. | High |
| AD006 | Rich text editor is required for news or page content. | ACTIVE | User explicitly selected richtext editor. | Medium |
| AD007 | Supabase is the backend direction with RLS based tenant isolation. | ACTIVE | Multiple explicit sections define unified Supabase backend and RLS isolation. | High |
| AD008 | Subscription limits apply to departments, members, and photos. | ACTIVE | User explicitly gave plan limits. | High |
| AD009 | Base plan is free and indefinite, constrained by limits only. | ACTIVE | User explicitly stated small churches can use indefinitely. | High |
| AD010 | Template ready pages are desired to reduce implementation effort. | ACTIVE | User asked for ready page templates and accepted SPA template direction through follow up. | Medium |
| AD011 | Premium plan should differ through freer customization or template freedom. | ACTIVE | User stated premium should be different and later discussion frames template freedom as premium. | Medium |
| AD012 | Earlier subdomain first routing is replaced by SPA per church as latest MVP direction. | SUPERSEDED | Later user explicitly evaluates replacing subdomains with SPA parts and switches. | High |
| AD013 | Mobile Flutter app is not MVP. | FUTURE | Earlier request included Flutter, but later pivot says deploy web first. | Medium |
| AD014 | Social network module is not MVP. | FUTURE | User explicitly said social network can be a future upgrade. | High |
| AD015 | Finance module and donation integrations are not confirmed for MVP. | FUTURE | Earlier context mentions finance and donations, but later MVP focuses web pages, departments, news, subscriptions. | Medium |
| AD016 | QR code attendance for event sermon access is a candidate capability, not confirmed MVP. | UNVALIDATED | Initial brainstorm mentions QR code for event attendance, but later MVP pivots do not restate it. | Medium |
| AD017 | Family relationships and member functions are domain concepts, but MVP inclusion is not fully confirmed. | UNVALIDATED | Initial brainstorm lists family control, member functions, and teams, but later MVP focuses SPA, departments, news, plans. | Medium |
| AD018 | One service equals one API endpoint through Edge Functions is a technical direction, but not fully validated after SPA pivot. | UNVALIDATED | Earlier assistant generated architecture states one service equals one endpoint, but latest pivot does not explicitly confirm it. | Medium |

# 3. Architectural Evolution

## 3A. Confirmed Architectural Pivots

| Pivot ID | Old Direction | New Direction | Decision Source | Decision Trigger | Reason | Approved By | State |
|---|---|---|---|---|---|---|---|
| PIV001 | Broad ChMS including Web Admin Portal, Flutter mobile app, social feed, messaging, finance, and full modular API set. | Web application first, with department pages and news as initial focus. | USER_EXPLICIT | SCOPE_CONTROL | Reduces MVP complexity and avoids early social network and mobile scope. | USER | ACTIVE |
| PIV002 | Social network as part of primary architecture. | Social network moved to future upgrade. | USER_EXPLICIT | SCOPE_CONTROL | User explicitly stated social network can be future upgrade. | USER | ACTIVE |
| PIV003 | Subdomain or domain based church routing as the main public model. | One SPA style page per church, mobile first, with department sections managed by admin switches. | USER_EXPLICIT | COST_REDUCTION | User questioned replacing subdomains with SPA sections and admin switches. | USER | ACTIVE |
| PIV004 | Free department pages with individual slug model. | Template based SPA sections, with free or fixed templates initially and premium customization later. | USER_EXPLICIT | COMPLEXITY_REDUCTION | User asked for ready templates and later proposed SPA template model. | USER | ACTIVE |
| PIV005 | Time limited trial possibility for free plan. | Free plan is indefinite while limits are respected. | USER_EXPLICIT | BUSINESS_SCOPE | User stated small churches can use without problems indefinitely. | USER | ACTIVE |

## 3B. Proposed Architectural Pivots

| Proposal ID | Candidate Change | Inference Trigger | Why AI Suggested This | Expected Benefit | Risk if Ignored | Confidence | Requires Decision |
|---|---|---|---|---|---|---|---|
| PROP001 | Formalize SPA routing as `/church_slug` instead of subdomain based public routing for MVP. | conflicting requirements | Latest user pivot prefers SPA instead of subdomains, but subdomain details remain in earlier context. | Simplifies DNS, SSL, routing, and MVP delivery. | Downstream agents may mix subdomain and SPA route models. | HIGH | YES |
| PROP002 | Define whether department switches represent modules, department visibility, or both. | missing boundary | Input uses switch for departments and also switch for modules. | Prevents feature flag confusion and entitlement defects. | Admin UI and RLS rules may enforce different meanings. | HIGH | YES |
| PROP003 | Separate content templates from free layout builder. | complexity reduction | Templates are MVP friendly, free builder is premium or future. | Reduces page builder complexity and protects MVP. | Code generator may attempt to implement a full visual builder too early. | HIGH | YES |
| PROP004 | Keep member, family, events, sermons, and QR attendance as Phase 2 unless user confirms MVP inclusion. | future contamination | Initial brainstorm lists these capabilities, but latest MVP narrows to SPA, departments, news, templates, plans. | Protects delivery focus. | MVP may become too large and unstable. | MEDIUM | YES |
| PROP005 | Validate whether Edge Functions are required for every module in MVP or only for privileged operations. | unresolved technical choices | Earlier architecture mandates one service equals one endpoint, but Supabase can also support direct client patterns with RLS. | Reduces unnecessary API surface if not needed. | Overengineering or inconsistent backend access model. | MEDIUM | YES |
| PROP006 | Define plan names and whether Plano II is the premium tier or whether Premium is a separate commercial tier. | business scope ambiguity | User mentions Plano II and also premium as different. | Avoids pricing and entitlement ambiguity. | Billing and feature locking may be inconsistent. | HIGH | YES |

# 4. Scope Segmentation

## 4A. Scope Statement

The normalized MVP scope is a multi tenant, mobile first web SaaS for churches, implemented as one SPA style public page per church with admin controlled sections for home, departments, news, sermons or other enabled content areas, supported by Supabase tenant isolation and subscription based limits. The main business capability is to let each church publish and manage its institutional presence, department content, and basic communication without needing a custom website. Earlier mobile app, social network, messaging, advanced finance, and unrestricted visual page builder concepts are preserved as future compatible directions, not MVP commitments.

## 4B. MVP Scope

| Scope Item | Description | Business Purpose | Included Capabilities | Explicit Exclusions | State |
|---|---|---|---|---|---|
| Multi tenant church SaaS foundation | Shared SaaS platform where multiple churches use one codebase and isolated data. | Enable scalable SaaS operation for many churches. | Tenant identity, tenant scoped data, active plan association, tenant branding. | Custom domain management and multi church user identity are not confirmed. | ACTIVE |
| SPA public church page | One mobile first public page per church with sections for church information and enabled content. | Give each church a simple public digital presence. | Single page layout, mobile first navigation, enabled sections, church branding. | Separate public page per department via subdomain is superseded for MVP. | ACTIVE |
| Admin portal | Administrative interface for church managers to configure content and switches. | Let non technical church staff manage the public page. | Manage departments, content, switches, news, templates, plan visible limits. | Full enterprise CMS and visual layout builder are not MVP. | ACTIVE |
| Department management | Churches can create custom departments with plan based limits. | Reflect church ministry structure without fixed predefined departments. | Free department names, descriptions, leaders, visibility switch, department content section. | Unlimited departments are excluded. | ACTIVE |
| News feed or announcements | Publish church wide or department linked news using rich text. | Communicate events, updates, and ministry news. | Create, edit, draft, publish, rich text content, optional image reference. | Social networking, comments, likes, chat, and moderation are excluded. | ACTIVE |
| Sermon display area | Show sermon information including date, author, biblical reference, and subject. | Support ministry communication and sermon discovery. | Public sermon card or section, admin inclusion through modal or form. | Full media archive, downloads, audio or video streaming are not confirmed. | UNVALIDATED |
| Subscription manager | Controls plan, limits, and entitlement checks. | Monetize the SaaS and protect resource usage. | Base, Plano I, Plano II limits; free indefinite Base; entitlement validation. | Automated payment gateway and overdue blocking are not confirmed. | ACTIVE |
| Template based pages | Use ready templates for page or section rendering. | Reduce implementation effort and standardize UX. | Fixed templates, content data, template selection within allowed plan. | Free drag and drop layout builder is excluded from MVP. | ACTIVE |
| Feature flags or switches | Admin can enable or disable visible parts of the church SPA. | Allow flexible church experience without custom code. | On or off state per eligible section or module, plan aware gating. | Complex workflow automation around flags is excluded. | ACTIVE |

## 4C. Phase 2 Scope

| Scope Item | Description | Dependency | Reason for Phase 2 | State |
|---|---|---|---|---|
| Member management | Register and manage church members. | Tenant model, subscription limits, role model. | Initial brainstorm includes members, but MVP focus shifted to public web and departments. | UNVALIDATED |
| Family relationships | Register family links such as child, mother, father. | Member management data model. | Requires careful data model and privacy rules. | UNVALIDATED |
| Events management | Manage services, bootcamps, group meetings, musical events, and church activities. | Tenant model, admin roles, optional attendance module. | Important domain function, but not restated in latest MVP pivot. | UNVALIDATED |
| QR code attendance | QR code page to redirect mobile users and count who attends events. | Events, identity, consent, attendance model. | Valuable, but requires event identity and privacy decisions. | UNVALIDATED |
| Member functions and teams | Manage roles such as pastor, music manager, deacon groups, teachers, and administrative teams. | Member management and domain tables. | Requires clear role taxonomy and permission separation. | UNVALIDATED |
| Media gallery | Reusable media storage for photos used in news or templates. | Storage module, plan limits, image optimization. | Mentioned through photos and templates, but not fully bounded. | UNVALIDATED |
| Payment gateway automation | Integrate billing provider for paid plans. | Subscription manager and commercial policy. | Not selected. Payment provider remains open. | UNVALIDATED |

## 4D. Future Vision

| Future Item | Description | Why Future | Risk if Pulled into MVP |
|---|---|---|---|
| Flutter mobile app | Native or cross platform mobile app consuming same backend capabilities. | User explicitly prioritized web first. | Adds app store, offline, state management, and authentication complexity. |
| Social network | Posts, comments, likes, media, video, moderation, and realtime feed. | User explicitly moved social network to future upgrade. | Greatly increases storage, moderation, privacy, and realtime complexity. |
| Messaging and push notifications | Group chat and push notification payloads. | Earlier architecture only, not confirmed after pivot. | Requires notification infrastructure and abuse controls. |
| Finance and donations | Giving, tithes, Stripe or similar integrations. | Earlier concept, not current MVP. | Introduces payment compliance, reconciliation, and support burden. |
| Template livre or visual builder | Premium layout customization with block editor or drag and drop. | User framed as premium differentiation. | Page builder can dominate implementation effort. |
| Custom domains | Allow churches to use their own domains. | Earlier subdomain discussion, superseded by SPA route first. | DNS support and SSL lifecycle add operational burden. |

## 4E. Experimental Scope

| Experimental Item | Hypothesis | Missing Validation | Decision Needed |
|---|---|---|---|
| SPA with all departments as sections | One church page can serve as the entire public presence. | SEO behavior, navigation depth, content volume, department discovery. | Confirm SPA route model and SEO requirement. |
| Admin switches as feature flags | Admin switches can control both department visibility and module availability. | Whether switch means visibility, entitlement, or both. | Define switch semantics. |
| Plan gated template freedom | Premium users will pay for custom layout control. | Commercial validation and exact premium boundary. | Define plan entitlement matrix. |
| Supabase Edge Functions for all module operations | Strict API boundaries improve modularity. | Whether this is required for MVP or too heavy. | Confirm backend access pattern. |
| Sermon QR attendance | QR access can measure event attendance. | Identity model, anonymous attendance, consent, event binding. | Confirm whether Phase 2 or MVP. |

# 5. Business Rules

| Rule ID | Business Rule | Source State | Notes |
|---|---|---|---|
| BR001 | Base plan allows up to 5 departments. | ACTIVE | Explicit user rule. |
| BR002 | Base plan allows up to 200 members. | ACTIVE | Explicit user rule. |
| BR003 | Base plan allows up to 50 photos. | ACTIVE | Explicit user rule. |
| BR004 | Base plan costs R$ 0. | ACTIVE | Explicit user rule. |
| BR005 | Base plan is indefinite and does not expire while limits are respected. | ACTIVE | Explicit user rule. |
| BR006 | Plano I increases Base limits by 3x. | ACTIVE | Departments 15, members 600, photos 150. |
| BR007 | Plano I costs R$ 200. | ACTIVE | Billing frequency not explicitly stated. |
| BR008 | Plano II increases Base limits by 4x. | ACTIVE | Departments 20, members 800, photos 200. |
| BR009 | Plano II costs R$ 400. | ACTIVE | Billing frequency not explicitly stated. |
| BR010 | Departments are created freely by churches, not from a fixed predefined catalog. | ACTIVE | Explicit user rule. |
| BR011 | Admin switches control whether department or page sections are active. | ACTIVE | Latest SPA model. |
| BR012 | Premium must be visibly different from non premium tiers. | ACTIVE | User stated only premium should be different. Exact entitlement must be clarified. |
| BR013 | Social network is a future upgrade, not MVP. | ACTIVE | Explicit user pivot. |
| BR014 | Small churches can remain on free plan without time pressure. | ACTIVE | Explicit user statement. |

# 6. Technical Constraints

| Constraint ID | Constraint | State | Rationale |
|---|---|---|---|
| TC001 | Backend foundation is Supabase. | ACTIVE | Repeated across architecture direction. |
| TC002 | Tenant isolation must be enforced through RLS. | ACTIVE | Explicit security direction. |
| TC003 | Every tenant scoped table must include tenant_id. | ACTIVE | Required by stated multi tenant RLS model. |
| TC004 | Web frontend should be React or Next.js. | ACTIVE | Earlier and later web architecture use React and Next.js. |
| TC005 | MVP should be mobile first. | ACTIVE | Latest SPA direction explicitly says mobile first. |
| TC006 | Output should use Markdown tables according to pipeline config. | ACTIVE | pipeline_config sets HUMAN_READABLE and MARKDOWN_TABLE. |
| TC007 | Rich text content must be supported. | ACTIVE | User selected richtext editor. |
| TC008 | Templates should be data driven rather than custom coded per church. | ACTIVE | Ready templates and SPA model require reusable template logic. |
| TC009 | Flutter mobile app should consume the same backend later. | FUTURE | Earlier architecture states Flutter, later web first pivot delays it. |
| TC010 | Social feed realtime listeners are not MVP. | SUPERSEDED | Earlier architecture includes realtime social feed, later user makes social network future. |
| TC011 | Subdomain routing is not MVP default unless reconfirmed. | SUPERSEDED | Latest user pivot proposes SPA instead of subdomains. |
| TC012 | Finance integration provider is undecided. | UNVALIDATED | Stripe, Asaas, and Mercado Pago were mentioned as options, no decision. |

# 6A. Architectural Decision Registry

| Decision ID | Decision | Category | Source | Confidence | Validation Required | Validation Reason | Current State |
|---|---|---|---|---|---|---|---|
| ADR001 | Build a multi tenant SaaS for churches. | ARCHITECTURAL_DIRECTION | USER_EXPLICIT | HIGH | NO | Stable repeated product direction. | ACTIVE |
| ADR002 | Use one SPA style public page per church for MVP. | ARCHITECTURAL_DIRECTION | USER_EXPLICIT | HIGH | YES | Needs route and SEO confirmation before implementation. | UNVALIDATED |
| ADR003 | Use Supabase as backend platform. | ARCHITECTURAL_DIRECTION | USER_EXPLICIT | HIGH | NO | Explicit repeated direction. | ACTIVE |
| ADR004 | Use RLS for tenant isolation. | ARCHITECTURAL_DIRECTION | USER_EXPLICIT | HIGH | YES | Policy mechanics and anonymous public read model still need validation. | UNVALIDATED |
| ADR005 | Use subscription manager for plan limits. | ARCHITECTURAL_DIRECTION | USER_EXPLICIT | HIGH | YES | Exact entitlement matrix and billing frequency need validation. | UNVALIDATED |
| ADR006 | Use rich text editor for content. | IMPLEMENTATION_DETAIL | USER_EXPLICIT | HIGH | YES | Editor choice and storage format, HTML or JSON, remain open. | UNVALIDATED |
| ADR007 | Use ready templates for public page sections. | ARCHITECTURAL_DIRECTION | USER_EXPLICIT | HIGH | YES | Template catalog and premium boundary need validation. | UNVALIDATED |
| ADR008 | Use free custom departments with plan limits. | BUSINESS_CONSTRAINT | USER_EXPLICIT | HIGH | NO | Explicit business rule. | ACTIVE |
| ADR009 | Move social network to future. | BUSINESS_CONSTRAINT | USER_EXPLICIT | HIGH | NO | Explicit user pivot. | FUTURE |
| ADR010 | Move Flutter mobile app to future. | ARCHITECTURAL_DIRECTION | USER_EXPLICIT | HIGH | NO | Explicit web first pivot. | FUTURE |
| ADR011 | Use Edge Functions as independent API endpoints. | TECHNICAL_HYPOTHESIS | AGENT_INFERENCE | LOW | YES | Earlier assistant proposal, not explicitly reconfirmed after latest MVP pivot. | UNVALIDATED |
| ADR012 | Use subdomains for tenant routing. | ARCHITECTURAL_DIRECTION | USER_EXPLICIT | MEDIUM | YES | User later proposed SPA instead of subdomains. | SUPERSEDED |
| ADR013 | Use no physical foreign key between department and tenant. | IMPLEMENTATION_DETAIL | AGENT_INFERENCE | LOW | YES | Appears in generated assistant text, not confirmed by user. | UNVALIDATED |
| ADR014 | Implement QR code attendance. | TECHNICAL_HYPOTHESIS | USER_EXPLICIT | HIGH | YES | Mentioned initially, not confirmed in MVP after pivots. | UNVALIDATED |
| ADR015 | Include member and family management. | BUSINESS_CONSTRAINT | USER_EXPLICIT | HIGH | YES | Mentioned initially, not confirmed for MVP. | UNVALIDATED |

# 7. Domain Concepts

| Concept | Description | State |
|---|---|---|
| Tenant | A subscriber church using the SaaS platform. | ACTIVE |
| Church | Organization represented by tenant identity, branding, locale, and plan. | ACTIVE |
| SPA church page | Mobile first single public page containing enabled sections for one church. | ACTIVE |
| Department | Custom ministry or church area such as youth, kids, worship, couples, or social action. | ACTIVE |
| Department switch | Admin controlled enable or disable setting for department or section visibility. | ACTIVE |
| Module switch | Feature flag controlling whether a system module is visible or usable. | UNVALIDATED |
| News article | Rich text announcement linked to church or department. | ACTIVE |
| Sermon | Message record containing date, author, biblical reference, and subject. | UNVALIDATED |
| Event | Church activity such as service, bootcamp, group meeting, musical, or other gathering. | PHASE_2 |
| QR attendance | QR based mobile access or redirect used to detect attendance. | UNVALIDATED |
| Member | Person related to a church, potentially counted against plan limits. | UNVALIDATED |
| Family relationship | Parent, child, mother, father, and other household links between members. | UNVALIDATED |
| Function | Role or function performed by a member, such as pastor, music manager, or deacon. | UNVALIDATED |
| Function type | Classification of member function as voluntary, remunerated, salaried, or compensated. | UNVALIDATED |
| Team | Group composed of members with assigned functions. | UNVALIDATED |
| Plan | Subscription tier defining limits and price. | ACTIVE |
| Template | Predefined structure used to render page or section content. | ACTIVE |
| Premium template freedom | Higher tier ability to customize order, layout, visual style, or template structure. | UNVALIDATED |

# 8. Ambiguities

| Ambiguity ID | Ambiguity | Impact | Needed Resolution |
|---|---|---|---|
| AMB001 | SPA route format is not final. | Affects routing, SEO, public URLs, and tenant resolution. | Decide between `/church_slug`, subdomain, or both with one as MVP. |
| AMB002 | Switch semantics are unclear. | Affects admin UX, entitlement, RLS, and module visibility. | Decide whether switch means section visibility, module subscription entitlement, or both. |
| AMB003 | Premium tier is not fully defined. | Affects pricing, plan limits, and feature gating. | Decide whether Plano II equals Premium or Premium is a separate tier. |
| AMB004 | Billing frequency is missing. | Affects business model and subscription records. | Define whether R$ 200 and R$ 400 are monthly, annual, or one time. |
| AMB005 | Rich text storage format is undecided. | Affects editor choice and rendering security. | Decide whether to store sanitized HTML, JSON blocks, or both. |
| AMB006 | Public anonymous reads with tenant isolation require a precise security model. | Affects RLS and public page rendering. | Define safe tenant context injection and public content rules. |
| AMB007 | Sermons may be MVP or Phase 2. | Affects MVP data model. | Confirm whether sermon display is included in MVP. |
| AMB008 | Member limit exists in plans, but member management may not be MVP. | Affects plan enforcement and data model. | Decide whether member table exists in MVP for counting only or full management. |
| AMB009 | Photo limits exist, but media gallery scope is unclear. | Affects storage module and upload rules. | Define whether photos are only news attachments or reusable media library. |
| AMB010 | Admin roles are not clearly defined. | Affects permissions and RLS. | Define platform admin, church admin, department leader, and viewer permissions. |
| AMB011 | Multi church membership with one login is unresolved. | Affects identity and account model. | Decide whether one user account can belong to multiple churches. |
| AMB012 | Payment gateway is undecided. | Affects subscription automation. | Decide Asaas, Stripe, Mercado Pago, manual billing, or deferred. |

# 9. Dangerous Assumptions

| Assumption | Risk Level | Risk Rationale |
|---|---|---|
| The SPA model fully replaces subdomain routing. | High | Latest user direction points to SPA, but earlier subdomain content remains extensive and can contaminate downstream stages. |
| Admin switches can safely control both UI visibility and backend access. | Critical | UI switches alone do not enforce security. Backend entitlement and RLS rules must also enforce access. |
| Rich text HTML can be stored and rendered safely without sanitization policy. | Critical | Rich text can introduce content security risks if sanitization and rendering rules are not defined. |
| RLS with tenant_id is sufficient without defining public read context. | High | Anonymous public page access needs a secure way to bind tenant context. |
| Plano II and Premium are the same. | Medium | User mentioned Plano II and premium, but exact mapping is not explicit. |
| Member management is MVP because member limits exist. | Medium | Limits mention members, but latest MVP focus did not confirm member management implementation. |
| QR code attendance can identify who is at an event without identity and consent decisions. | High | Attendance tracking depends on login, anonymous identifiers, privacy rules, and event model. |
| Edge Functions for every module are required. | Medium | This may be overengineering unless explicitly confirmed for MVP. |
| Free plan will have near zero operational cost. | Medium | Storage and bandwidth cost controls require explicit compression, limits, and retention policies. |
| Templates alone solve all church customization needs. | Medium | Churches may need branding, section order, and content flexibility beyond fixed templates. |

# 10. Context Integrity Warnings

| Warning ID | Warning | Severity | Action Required |
|---|---|---|---|
| CIW001 | Older architecture includes Flutter, social feed, messaging, finance, and subdomains, but latest MVP narrows to web SPA. | High | Downstream stages must preserve these as future or superseded, not MVP. |
| CIW002 | Subdomain routing and SPA routing conflict. | High | A routing decision is required before implementation specification. |
| CIW003 | Business plan limits are explicit, but billing frequency and premium mapping are missing. | Medium | Clarify before pricing logic becomes specification. |
| CIW004 | Feature flags and plan entitlements are mixed in the brainstorm. | High | Define whether admin switches are visibility flags, paid feature gates, or both. |
| CIW005 | Public content and tenant isolation require careful RLS design. | Critical | Security model must be validated before code generation. |
| CIW006 | Rich text content creates sanitization and XSS risk. | Critical | Define sanitization and allowed content policy before implementation. |
| CIW007 | Initial domain concepts may overload MVP. | Medium | Members, families, events, QR, functions, and teams should remain Phase 2 unless explicitly approved for MVP. |

# 11. Final Normalized Context

The current product context describes a SaaS Church Management System, but the MVP has evolved away from a broad full suite and toward a narrower web first product. The latest authoritative direction is a mobile first web application where each church has one SPA style public page composed of configurable sections. The church administrator can enable or disable departments or modules through switches in the admin portal. Departments are created freely by each church, not forced from a predefined catalog, but creation and usage are constrained by subscription plan limits.

The SaaS model is multi tenant. Supabase is the backend direction, and tenant isolation through RLS is a core architectural constraint. Each tenant represents one church and should have isolated data, branding, locale, subscription plan, enabled sections, and content. The public church page should render institutional content, departments, and news or announcements using ready templates and rich text content. The current MVP should not implement mobile Flutter app, social networking, chat, full finance module, payment automation, advanced visual builder, or unrestricted custom domains unless a downstream decision explicitly promotes them.

The commercial model has explicit plan limits. Base is free indefinitely and allows 5 departments, 200 members, and 50 photos. Plano I increases limits by 3x and costs R$ 200. Plano II increases limits by 4x and costs R$ 400. The billing frequency is not defined. The premium differentiation is directionally tied to freer layout or template customization, but the exact mapping between Plano II and Premium is unresolved.

The content model includes rich text news and ready templates. A safer MVP direction is to separate content data from presentation templates. Fixed templates should serve Base and lower paid tiers, while free layout customization should remain premium or future scope. The rich text editor choice and storage format remain unresolved and require validation because sanitized HTML and JSON block storage have different security and rendering implications.

The following ideas are preserved but not promoted to MVP without further decision: Flutter mobile app, social network, messaging, finance and donations, member management, family relationships, events, QR attendance, member functions, teams, media gallery, custom domains, and visual page builder. These items are important for product vision, but they create future scope contamination if treated as MVP requirements too early.

# 99. Decision Queue

| Decision ID | Origin Stage | Decision Topic | Category | Decision State | Decision Policy | Required Before Stage | Options | Recommendation | Owner | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| DQ001 | 01_Normalizer | Confirm MVP routing model | ARCHITECTURE | OPEN | REQUIRED | 03_Decisions | `/church_slug` SPA route; subdomain; both with SPA first | Use `/church_slug` SPA route for MVP and defer subdomains/custom domains. | USER | NEEDS_USER_DECISION |
| DQ002 | 01_Normalizer | Define admin switch semantics | ARCHITECTURE | OPEN | REQUIRED | 03_Decisions | Visibility only; entitlement only; both visibility and entitlement with backend enforcement | Treat switches as UI visibility flags and enforce paid entitlements server side. | ARCHITECT | NEEDS_ANALYSIS |
| DQ003 | 01_Normalizer | Decide MVP inclusion of sermons | BUSINESS_SCOPE | OPEN | REQUIRED | 04_Requirements | Include basic sermon section in MVP; defer sermons to Phase 2 | Include basic sermon display only if it remains lightweight. | USER | NEEDS_USER_DECISION |
| DQ004 | 01_Normalizer | Decide MVP inclusion of member management | BUSINESS_SCOPE | OPEN | REQUIRED | 04_Requirements | Full member management; member count placeholder only; defer members | Defer full member management, but keep plan limit placeholder. | USER | NEEDS_USER_DECISION |
| DQ005 | 01_Normalizer | Decide MVP inclusion of events and QR attendance | BUSINESS_SCOPE | OPEN | WARN | 04_Requirements | Defer both; events only; events plus QR attendance | Defer QR attendance and evaluate basic events separately. | USER | NEEDS_USER_DECISION |
| DQ006 | 01_Normalizer | Define plan and premium mapping | BUSINESS_RULE | OPEN | REQUIRED | 03_Decisions | Plano II equals Premium; Premium is separate; template freedom add on | Treat Plano II as Premium unless user defines separate premium tier. | USER | NEEDS_USER_DECISION |
| DQ007 | 01_Normalizer | Define billing frequency | BUSINESS_RULE | OPEN | REQUIRED | 04_Requirements | Monthly; annual; one time; manual for MVP | Use monthly pricing if SaaS subscription model is intended. | USER | NEEDS_USER_DECISION |
| DQ008 | 01_Normalizer | Choose rich text storage format | SECURITY | OPEN | REQUIRED | 05_Specification | Sanitized HTML; JSON blocks; both | Prefer JSON blocks plus sanitized rendering policy. | ARCHITECT | NEEDS_ANALYSIS |
| DQ009 | 01_Normalizer | Define tenant public read security model | SECURITY | OPEN | REQUIRED | 05_Specification | Server resolved tenant context; client supplied tenant id; public view table | Use server resolved tenant context and avoid trusting client supplied tenant id. | ARCHITECT | NEEDS_ANALYSIS |
| DQ010 | 01_Normalizer | Validate Edge Function boundary strategy | ARCHITECTURE | OPEN | WARN | 05_Specification | Edge Functions for all module operations; only privileged operations; direct Supabase client with RLS | Use Edge Functions for privileged writes and entitlement checks, not necessarily every read. | ARCHITECT | NEEDS_ANALYSIS |
| DQ011 | 01_Normalizer | Define media and photo scope | DATA | OPEN | REQUIRED | 04_Requirements | Photos only as news attachments; reusable media gallery; defer media module | Start with attachments and keep gallery as Phase 2 unless user confirms. | USER | NEEDS_USER_DECISION |
| DQ012 | 01_Normalizer | Define admin roles and permissions | SECURITY | OPEN | REQUIRED | 04_Requirements | Platform admin; church admin; department leader; viewer; mixed role model | Define minimum roles before requirements classification. | USER | NEEDS_USER_DECISION |
| DQ013 | 01_Normalizer | Decide whether one user can belong to multiple churches | DATA | OPEN | WARN | 05_Specification | Single church account; multi church account; future only | Use single church account for MVP to simplify tenant isolation. | USER | NEEDS_USER_DECISION |
| DQ014 | 01_Normalizer | Decide payment gateway timing | INTEGRATION | OPEN | OPTIONAL | 05_Specification | Defer; manual billing; Asaas; Stripe; Mercado Pago | Defer automated gateway for MVP unless subscription enforcement must be automatic. | USER | CARRY_FORWARD |
| DQ015 | 01_Normalizer | Decide fixed template catalog for MVP | UX | OPEN | REQUIRED | 04_Requirements | One default template; 3 fixed templates; plan based template selection | Start with one default mobile first template, then add catalog. | USER | NEEDS_USER_DECISION |
