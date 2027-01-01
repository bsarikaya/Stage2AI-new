---
title: "AI Architecture in 6G Mobile Network"
abbrev: "TODO - Abbreviation"
category: info

docname: draft-sascch-6gai-agent-arch-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
# area: AREA
# workgroup: WG Working Group
keyword:
 - next generation
 - unicorn
 - AI-native
venue:
#  group: WG
#  type: Working Group
#  mail: WG@example.com
#  arch: https://example.com/WG
  github: "bsarikaya/Stage2AI-new"
  latest: "https://bsarikaya.github.io/Stage2AI-new/draft-sascch-6gai-agent-arch.html"

author:
- ins: B. Sarikaya
  org: Unaffiliated
  name: Behcet Sarikaya
  city: Dallas, TX
  code: 75252
  country: USA
  email: sarikaya2012@gmail.org
- ins: R. Schott
  name: Roland Schott
  org: Deutsche Telekom
  abbrev: Deutsche Telekom
  street: Deutsche-Telekom-Allee 9
  city: Darmstadt
  code: 64295
  country: Germany
  email: Roland.Schott@telekom.de
- ins: V. Chintha
  name: Venkat Chintha
  city: Dallas
  code:
  country: USA
  email:

normative:

informative:
  TR23.801-01:
    title: "Study on Architecture for 6G System; Stage 2 (Release 20)"
    author:
      org: 3GPP
    seriesinfo:
      3GPP TR: 23.801-01 V0.11.0
    date: 2026-11
    target: https://www.3gpp.org/ftp/Specs/archive/23_series/23.801-01/
  TR33.801-01:
    title: "Study on Security for the 6G System (Release 20)"
    author:
      org: 3GPP
    seriesinfo:
      3GPP TR: 33.801-01 V0.8.0
    date: 2026-12
    target: https://www.3gpp.org/ftp/Specs/archive/33_series/33.801-01/
  TR32.801-01:
    title: "Study on 6G Management and Orchestration (Release 20)"
    author:
      org: 3GPP
    seriesinfo:
      3GPP TR: 32.801-01 V0.6.0
    date: 2026-11
    target: https://www.3gpp.org/ftp/Specs/archive/32_series/32.801-01/
  TS33.501:
    title: "Security architecture and procedures for 5G system (Release 20)"
    author:
      org: 3GPP
    seriesinfo:
      3GPP TS: 33.501 V20.3.0
    date: 2026-09
    target: https://www.3gpp.org/ftp/Specs/archive/33_series/33.501/
  TS28.312:
    title: "Management and orchestration; Intent driven management services for mobile networks (Release 20)"
    author:
      org: 3GPP
    seriesinfo:
      3GPP TS: 28.312 V20.1.0
    date: 2026-09
    target: https://www.3gpp.org/ftp/Specs/archive/28_series/28.312/
  TS28.628:
    title: "Telecommunication management; Self-Organizing Networks (SON) Policy Network Resource Model (NRM) Integration Reference Point (IRP); Information Service (IS) (Release 19)"
    author:
      org: 3GPP
    seriesinfo:
      3GPP TS: 28.628 V19.0.0
    date: 2025-09
    target: https://www.3gpp.org/ftp/Specs/archive/28_series/28.628/
  TS28.572:
    title: "Management and orchestration; Management of planned configurations (Release 19)"
    author:
      org: 3GPP
    seriesinfo:
      3GPP TS: 28.572 V19.3.0
    date: 2026-06
    target: https://www.3gpp.org/ftp/Specs/archive/28_series/28.572/
  S2-2613041:
    title: "[KI#18, Conclusion] Interim conclusions for #18.22 (controllability)"
    author:
      org: Samsung et al.
    seriesinfo:
      3GPP SA WG2 Tdoc: S2-2613041
    date: 2026-11
    target: https://www.3gpp.org/ftp/tsg_sa/WG2_Arch/TSGS2_178_Calgary_2026-11/Docs/S2-2613041.zip
  S2-2613121:
    title: "LS on clarification on UE AI Agents"
    author:
      org: 3GPP SA WG2
    seriesinfo:
      3GPP SA WG2 Tdoc: S2-2613121
    date: 2026-11
    target: https://www.3gpp.org/ftp/tsg_sa/WG2_Arch/TSGS2_178_Calgary_2026-11/Docs/S2-2613121.zip
  S2-2613124:
    title: "Reply LS on Guidance on 6G System architecture"
    author:
      org: 3GPP SA WG2
    seriesinfo:
      3GPP SA WG2 Tdoc: S2-2613124
    date: 2026-11
    target: https://www.3gpp.org/ftp/tsg_sa/WG2_Arch/TSGS2_178_Calgary_2026-11/Docs/S2-2613124.zip
  S3-265398:
    title: "LS on UE AI Agent security"
    author:
      org: 3GPP SA WG3
    seriesinfo:
      3GPP SA WG3 Tdoc: S3-265398
    date: 2026-11
    target: https://www.3gpp.org/ftp/tsg_sa/WG3_Security/TSGS3_131_Calgary/Docs/S3-265398.zip
  SP-262000:
    title: "Way Forward on 6G System Architecture"
    author:
      org: 3GPP TSG SA Chair
    seriesinfo:
      3GPP TSG SA Tdoc: SP-262000
    date: 2026-12
    target: https://www.3gpp.org/ftp/tsg_sa/TSG_SA/TSGS_114_Boston_2026-12/Docs/SP-262000.zip
  RFC6241:
  RFC6470:
  RFC7542:
  RFC8040:
  RFC8341:
  RFC8342:
  RFC8693:
  RFC9144:
  RFC9396:
  RFC9943:
  I-D.ietf-wimse-aims:
  I-D.ietf-oauth-transaction-tokens:
  I-D.ietf-netconf-trace-ctx-extension:
  I-D.ietf-opsawg-yang-provenance:
  I-D.irtf-nmrg-network-digital-twin-arch:
  I-D.mcw-opsawg-icon-requirements:
  I-D.kuehlewind-audit-architecture:
  I-D.cui-dns-native-agent-naming-resolution:

...

--- abstract

TODO Abstract


--- middle

# Introduction {#intro}

TODO Introduction

While 5G-Advanced treats intent as a formalized management service {{TS28.312}} to automate existing network operations, 6G reimagines intent as a primary interaction mechanism for both internal AI agents and external third-party applications.
So for 6G, intent is primarily as a foundational mechanism for autonomous network management, AI-driven orchestration, and third-party service exposure. Rather than treating intent solely as an isolated network management tool, the study embeds intent-driven operations directly into the AI-native and service-centric 6G architecture.

# Conventions and Definitions

{::boilerplate bcp14-tagged}



# AI for 6G Architecture

## NW-Agent and Intent Serving Function

Intents are declative service requests coming from UE or other Application Functions (AF).
6G Core Network (6G CN) handles and fulfills service requests that carry intents from User Equipments (UEs) or Application Functions (AFs).
Network Functions (NFs) are enhanced with embedded intent handling capabilities, which may be AI-enabled or non-AI-enabled. Intent handling encompasses intent reception and identification (determining class/category), validation, initial routing, initial Control Plane (CP) delivery via NAS messages from the UE to the Access and Mobility Management Function (AMF), and feasibility checks to confirm intent instantiation. 6G CN NFs do not generate intents on their own; they only process and transfer intents received directly from UEs or AFs. Intents are transferred between 6G CN NFs using Service-Based Interface (SBI) operations.

Capabilities related to intent handling and fulfilment can be realized through the Intent Serving Function (ISF), which accesses network capabilities exclusively via 6G SBI. The ISF architecture defines two core logical functions: Intent Handling Logical Function (IHLF) which implements access control, authentication/authorization, intent interpretation, and intent validation; Intent Fulfillment Logical Function (IFLF) which mplements fulfilment planning and execution functionalities.

# Operating AI Agents Safely {#safe-operation}

The solutions proposed in {{TR23.801-01}} under its key issue "AI for 6G architecture" (clause 5.18) let an AI agent turn an intent into actions on network functions (NFs). This section looks at what an operator needs before allowing that on a live network: a bound on what the agent may change, a check before a change is applied, a way to undo a change and to stop the agent, and a record of who changed what. For each of the four, it describes where 3GPP stands, what is still open, and which IETF work can be reused.

## Status in 3GPP and Approach {#safe-status}

In {{TR23.801-01}}, which is the latest published version, the interim agreement on operator control under the key issue "AI for 6G architecture" is clause 7.1.18.6. It states that the 6G core network supports authorising or controlling the sending of intent requests per requested service or per User Equipment (UE) or Application Function (AF), and supports activating and deactivating AI capabilities per NF. Whether and how the operator controls AI observability and traceability is for further study, and the details of control through operations, administration and maintenance (OAM) are left to 3GPP SA WG5. Everything else cited below from clause 6.18 is a proposed solution, not an agreement. This document refers to the key issues and to the proposed solutions of the TR by their subject and clause number, not by their numbers in the study. Agreed text for a second key issue, "6G Network for AI" (clause 5.19; agreed text in clauses 7.1.19.1 and 7.1.19.2), is cited where it is relevant and is marked as belonging to that key issue.

This version of the TR includes the interim conclusions for the key issue "AI for 6G architecture" that SA WG2 approved at its meeting #178 (November 2026). The general principles (clause 7.1.18.0) state that AI capabilities and technologies are optional and subject to operator policies and configuration, and that the 6G core network can receive 3GPP intents only from UEs and AFs. Clause 7.1.18.1.2 adds that intent fulfilment should comply with network policies, subscription constraints, and the available network capabilities and resources. An Editor's note in clause 7.1.18.0 says that the principles in the following clause depend on an agreement on the intent structure, and the proposed conclusions on the intent structure were postponed at that meeting. The principles for closed-loop operation (clause 7.1.18.2) make it optional and assign closed-loop governance to the entity that is responsible for intent handling; which entity that is depends on the architecture option and is for further study. Further proposed conclusions on operator control {{S2-2613041}}, which build on the operator control proposal (clause 6.18.22 of {{TR23.801-01}}), were postponed at the same meeting. They are not in the TR and are cited here by document number. Their text includes that the core network can verify whether a fulfilment decision adheres to the policies and constraints configured by the operator, and that the core network may support several autonomy levels. The proposed conclusions on tool invocation and on performance monitoring were postponed as well.

{{TR23.801-01}} does not choose between NW-Agent functions and an ISF (clause 6.18.1), intent handling embedded in existing NFs, with or without AI (clause 6.18.2), and a separate AI domain (clause 6.18.3). After meeting #178, SA WG2 reported to TSG SA that it had not reached consensus on the overall 6G system architecture, and that whether to define one or more dedicated NFs for intent handling and fulfilment was one of the outstanding issues {{S2-2613124}}. At its meeting #114 (December 2026), TSG SA approved a way forward {{SP-262000}} and asked SA WG2 to take it into account in the study. According to the way forward, the 6G core network supports a single NF for intent handling and fulfilment. The name of this NF is not yet defined, and it can be defined as a collection of one or more modular logical functional blocks. The core network supports the standardised essential connectivity procedures, namely registration, mobility management and session management, without requiring a new AI function such as an AI agent. As a working assumption, NFs of the core network may optionally use a dedicated AI function for recommendations that serve as assistance information for these procedures; the final decision on this is planned for TSG SA meeting #115. The transport of an intent between the UE and the new NF is supported over the user plane and over the control plane, and the operator controls the selection between the two. The control plane option uses a new dedicated NAS message. The way forward is not yet reflected in the TR. It does not say which functional blocks the new NF has, or how its actions on other NFs are bounded, checked, reverted or recorded. This section therefore keeps three role names that do not depend on these choices:

agent:
: The entity that plans and invokes actions to fulfil an intent, for example the NW-Agent functions, the intent fulfilment logic of the ISF, or the part of the single NF of {{SP-262000}} that plans the fulfilment. The term names a role. An NW-Agent function can play it, but the two terms are not the same.

enforcement point:
: An entity under operator control that decides whether an action proposed by an agent is applied. Examples are the intermediary that clause 6.18.1 of {{TR23.801-01}} places under operator control in the NW-Agent option, the gateway function of the ISF, and the target itself.

target:
: The NF, or the management service of an NF, on which an action is performed.

Actions reach a target on two paths: at run time, as service operations over the service-based interface or as tool invocations over a tool-based interface, and through the management plane, as configuration changes made through OAM. The requirements below apply to both. Several of the IETF mechanisms cited come from NETCONF and RESTCONF. They are cited to show that a property is already specified for network management, not to suggest that 3GPP NFs are configured with these protocols. Whether and how any of them is used with 3GPP interfaces is for the groups concerned to decide.

None of these requirements is specific to AI. They apply to any automation that changes a network. They become necessary with agents because the actions are selected at run time instead of being written and reviewed in advance, and because an agent can act faster than a person can review. Where {{I-D.mcw-opsawg-icon-requirements}} or {{I-D.ietf-wimse-aims}} already states a requirement, it is repeated here only to relate it to the 3GPP entities and to the 3GPP status. The analysis of the gap in 3GPP is what this section adds.

The requirements are numbered for discussion. The key words in them describe what an operator needs from a solution, whether it is built from 3GPP procedures, IETF protocols or both. They do not place conformance obligations on implementations of this document.

## Scope of Authority {#safe-authority}

In the 5G service-based architecture, access to NF services is authorised with OAuth 2.0 access tokens issued by the Network Repository Function (NRF) (clause 13.4.1 of {{TS33.501}}). A token names the consumer NF instance, the producer NF type or producer NF instances, the services, optionally the operations and resources, optionally a list of slices or NF sets, and an expiry time. The claims defined in that clause do not include the task or intent being served, the UEs or parameter values affected, or the size of a change. Annex X of {{TS33.501}} adds a claim that names the source NF when an intermediary NF acts on its behalf, but only for the network automation services of that annex, such as access to data, analytics and AI/ML models. Token revocation is not supported.

For agents, the operator control proposal has a boundary of allowed NFs, NF services, slices, UEs and services that OAM configures statically (clause 6.18.22.1.1.1 of {{TR23.801-01}}), and autonomy levels that can be raised or lowered (clause 6.18.22.0). Neither the boundary nor the autonomy levels are agreed, and the proposal itself notes that configuration through OAM cannot guarantee control in real time. For the essential connectivity procedures, the working assumption in the way forward of TSG SA {{SP-262000}} is that an NF may optionally use recommendations from a dedicated AI function as assistance information ({{safe-status}}). This suggests that the decision stays with the NF that receives a recommendation. The way forward does not say so, and how far a dedicated AI function is involved in these procedures is to be decided at TSG SA meeting #115. The way forward has no comparable statement for intent fulfilment. The agreed UE AI agent identifier (6G Network for AI, clause 7.1.19.1) applies to operator-controlled agents on UEs. The identifier is related to the UE subscription and is allocated by the home network, only one agent per UE is supported in this release, and the agent is authorised on the basis of the subscription data and the identifier. The identifier is configured in the UE by means outside the scope of 3GPP, and SA WG2 has asked SA WG3 for feedback on the assumption that the operator trusts these means {{S2-2613121}}. In a liaison statement from its meeting #131, held in the same week {{S3-265398}}, SA WG3 says that so far it has only agreed that the authorisation of a UE AI agent is bound to the UE subscription, and that views on identification and authentication diverge. It asks SA WG2 where the UE AI agent resides, whether its identifier is bound to the subscription, which entity vouches for its identity, and what trust relationship is intended between the operator, a third party, the subscriber and the UE AI agent when the third party publishes the agent. SA WG2 is expected to handle this liaison statement at its ad hoc meeting in January 2027. No agreed text defines an identifier or a credential for an agent in the network. Some proposals have agents register with an agent identifier (for example clause 6.18.17.0), but they do not say how it is authenticated or tied to authority. {{TR33.801-01}} has no key issue dedicated to the "AI for 6G architecture" key issue of {{TR23.801-01}}. Its key issue on agentic exposure (clause 5.6.3.3) covers the exposure aspects of AI for 6G architecture and of 6G Network for AI, and in its clause on UE AI agent security (clause 5.8.1) the aspects related to AI for 6G architecture are marked for further study. Version 0.8.0 of {{TR33.801-01}} adds a solution for the key issue on agentic exposure (clause 6.6.3.1). In three of its four variants, the entity that receives a request from an AF hosting an AI agent breaks the request down into core network operations, compares them with a local policy or with the scope of an access token, and tells the AF whether the request was satisfied completely or only in part. Whether one token can authorise all the operations into which an intent may be translated is for further study. A solution for the authorisation of UE AI agents (clause 6.8.2.1) is at the level of principles and has three options. In the first two, a scope is granted first and each later request is checked against it; in the second, the authorisation is typically limited in time and can be revoked. The third places the authorisation in the AI domain, and in one of its variants the authorisation is at the level of the subscription and does not use an identity of the individual agent. For intent-based exposure, {{TR33.801-01}} also has solutions (clauses 6.6.4.2 and 6.6.4.3) in which an access token carries the intent, or claims such as a list of allowed tools from which the exposing function authorises the operations derived from the intent, and in which the authorisation for a specific intent can be revoked. These come close to parts of AUTH-2 and AUTH-4 for an API invoker outside the network. All of these solutions concern requests that enter the network from an AF or a UE.

On the management side, {{TR32.801-01}} has a potential solution for the governance of management agents (clause 9.3.1.4.3.2.1). The operator creates governance rules and associates them with management agents. A rule names what it governs, for example a type of request or an objective such as energy saving. It can add conditions on the operation, the managed objects, the area, the time and the network condition, and it says whether the operation is allowed, blocked or subject to approval. The solution states that a management agent should not manage or override the rules that apply to it, which corresponds to the second part of AUTH-1. If no rule is associated with a management agent, a default configured by the operator applies, so an explicit grant is not required. A rule holds an identifier, the associated agents and the criteria. It has no lifetime of its own and is not tied to one task (AUTH-2, AUTH-3); only the answer to a query made in advance can carry a validity period. A separate potential solution for self-organised collaboration of management agents (clause 9.3.1.8.2.1) is closer to a grant for a task. The entity that requests the collaboration, for example the operator, sets a frame with the goal, the participants, what may be changed and by how much, and a maximum duration, and the frame does not extend the rules of the individual agents. The governance solution is one of two variants, and the study has no conclusion on them yet.

The agreed controls decide who may send an intent and whether an NF may use AI. They do not state what a particular agent may change while it fulfils a particular intent.

AUTH-1:
: Authority MUST be given to an agent as an explicit grant issued by a function under operator control. An agent MUST NOT be able to issue or widen its own grant.

AUTH-2:
: A grant MUST identify the agent and the intent or task it serves, and MUST list the permitted operations and targets, for example NF instances, slices and UE groups. It SHOULD be able to carry limits on the size and rate of change. Anything that is not listed is not permitted.

AUTH-3:
: A grant MUST expire. Its lifetime SHOULD follow the task, not a general token lifetime set for the whole network.

AUTH-4:
: The operator MUST be able to revoke a grant before it expires. Operator policy sets an upper bound on the time until a revocation takes effect at the enforcement point, and the operator MUST be able to observe that the bound is met.

AUTH-5:
: When an agent delegates part of a task to another agent, the derived grant MUST NOT exceed the original in any respect, and the chain of delegation MUST be recorded.

AUTH-6:
: Grants MUST be checked at an enforcement point that the agent cannot modify or bypass. A request outside the grant MUST be refused, and the refusal MUST be reported to the operator.

Several related IETF specifications exist. {{I-D.ietf-wimse-aims}} gives each agent a unique identifier, uses OAuth for delegation, states that the scope of a token obtained by exchange never exceeds that of the token presented, and relies on short-lived credentials and on revocation and risk signals. Transaction tokens {{I-D.ietf-oauth-transaction-tokens}} bind authorisation context to a single transaction within a trust domain. Rich Authorization Requests {{RFC9396}} can carry typed, structured permissions; a type that expresses slices, NF instances, UE groups and numeric limits would have to be defined, and the authors are not aware of one. Token exchange {{RFC8693}} records the acting party and earlier actors in the "act" claim. For configuration data, the NETCONF Access Control Model (NACM) {{RFC8341}} shows enforcement at the managed server down to individual data nodes, but its rules are per user or group and have no notion of task, lifetime or delegation. A grant also needs a stable identifier for the agent. DNS-based agent naming such as {{I-D.cui-dns-native-agent-naming-resolution}} is one way to provide a name that stays the same across versions of an agent. {{I-D.mcw-opsawg-icon-requirements}} has requirements on restricting the scope of a network management agent to given domains, devices, protocols and tools, and on raising and lowering its level of authorisation. It does not require a grant that is tied to a task, that expires, or that cannot be widened on delegation.

## Pre-Action Verification {#safe-verification}

Under the operator control proposal, operator control may evaluate selected AI-derived candidate actions, namely those that change network state or service behaviour that is visible from outside, before they are enforced, where operator policy so provides. The evaluation has five possible dispositions: it can allow the action, allow it within a narrower scope, ask for more explanation or context, redirect it to a defined or default procedure, or deny it (clause 6.18.22.0 of {{TR23.801-01}}). A note adds that the evaluation of an explanation does not authorise an action that is prohibited on other grounds, such as operator policy or security requirements. The proposal for dedicated NFs that handle intents describes an intermediary under operator control that verifies intents, plans and candidate actions before enforcement (clause 6.18.1.1.1.1). The intent fulfilment proposal has an optional step in which, if digital twin simulation is supported and enabled by operator policy, the executing function may invoke the digital twin for validation before the live invocation (clause 6.18.6.2.5); the text does not say what is validated or how the result is used. None of this is agreed. The agreed principles say that intent fulfilment should comply with network policies and subscription constraints (clause 7.1.18.1.2), but not which entity checks this or when. The proposed text on verifying a fulfilment decision against operator policy was postponed ({{safe-status}}). In the ISF option, the gateway function is listed both with translating invocation requests into service requests and with authorising, auditing and verifying intent actions; whether it is deployed separately is for further study (clause 6.18.1.1.1.2). The intermediary of clause 6.18.1 may likewise be co-located with the NW-Agent function. If the gateway function or the intermediary is also part of the agent, it cannot satisfy VER-1 by itself. The same question arises for the single NF for intent handling and fulfilment of {{SP-262000}}. If planning is inside that NF, the check of VER-1 could be made by a distinct functional block of the NF that has its own source of information, by an intermediary, or at the target.

Two precedents exist on the management side. In coordination of self-organising network (SON) functions (clause 4.7.4.2 of {{TS28.628}}), a SON function can request permission from a coordination function before it changes certain parameters. The coordination function typically bases its answer on inputs such as the current and the proposed values and the likely impact on other objects and on performance indicators. Intent-driven management (clause 5.3.3 of {{TS28.312}}) has a feasibility check of an intent before fulfilment, which can use network digital twin functions to simulate the resulting management tasks. It does not define a check that is applied to each configuration change made while the intent is fulfilled.

The management study adds a third. In its governance solution for management agents (clause 9.3.1.4.3.2.1 of {{TR32.801-01}}), the management function that receives a request from a management agent can ask, before it executes the request, whether the governance rules permit it. The answer is to permit, to deny or to wait for approval, and the operation is blocked if a rule cannot be evaluated for lack of information. The solution says that a management agent should not act as the evaluating entity for its own action, and that the further information needed for the evaluation is obtained from authorised sources and not from the management agent. These two points correspond to the two parts of VER-1. A management agent can also ask in advance, and that answer can take the expected impact into account, for example from a simulation with a network digital twin; it is advisory. In this solution, the inputs listed for the evaluation are the request, the targeted resources with the values to be set, the behaviour, the resource consumption and the trust level of the agent, the provenance of the data it used, and the state of a monitored condition. They do not include the version of the state on which the agent based its decision (VER-2), changes by others that are pending on the same target (VER-3), whether the action can be undone (VER-4), or the state before the change (VER-5). Two further potential solutions touch VER-2 and VER-3. In the first (clause 9.3.1.4.3.8), a management agent may check that the task context it uses, which can carry a source and a version, is not missing, outdated or conflicting. The check is optional and is made by the agent, and whether the governance evaluation takes its result into account is for further study. In the second (clause 9.3.1.8.1.2), a management agent that handles an intent detects conflicts between the operations of the management agents to which it has assigned parts of a task. Neither compares a proposed action with the current state of the target, and the second does not cover changes that come from outside the group of agents.

The proposed evaluation is defined mainly by its results. The input it may consider is listed only at a high level (clause 6.18.22.1.1.0 of {{TR23.801-01}}): the action and its category, the affected scope and expected impact, explainability-related information, confidence, operator policy and validity information. The details are for further study. The list does not include whether the state the agent acted on is still current, whether the action can be undone, or what the state was before.

VER-1:
: The check MUST be performed by an entity other than the agent that proposes the action. Its result MUST NOT rest only on information supplied by that agent.

VER-2:
: A request to change a target MUST identify the version of the target's state on which the agent based its decision. The change MUST be refused if the part of that state on which the decision relied has changed since.

VER-3:
: The check MUST detect other changes that are pending or in progress on the same target, whether they come from another agent, an automated control loop or a person.

VER-4:
: Each action MUST be marked as reversible or not reversible. An action that cannot be undone MUST require a stricter level of approval, set by operator policy.

VER-5:
: Before a change is applied, the state of each target MUST be recorded.

VER-6:
: A request MUST state its expected effect as one or more observable measurements with thresholds.

VER-7:
: The check MUST return one of a closed, documented set of results and MUST record the information on which the result was based. A request that fails VER-2 MUST be refused.

The recorded state (VER-5) and the expected effect (VER-6) are used later for rollback and for attribution. The five dispositions of the operator control proposal are one candidate for the set of results in VER-7.

The IETF and the IRTF have parts of this for configuration management. RESTCONF ({{Section 3.4.1.2 of RFC8040}}) lets a client send the entity-tag it received when it read configuration data in an "If-Match" header, and the server rejects the edit if the tag no longer matches. The entity-tag reflects configuration data only, not operational state. The NETCONF validate capability ({{Section 8.6 of RFC6241}}) checks a proposed configuration at the server without applying it. The Network Management Datastore Architecture (NMDA) {{RFC8342}} separates intended from operational state. Datastore comparison {{RFC9144}} reports the differences between two datastores, which can show whether a change has taken effect; it does not record the state before a change. {{I-D.irtf-nmrg-network-digital-twin-arch}} describes, as a use case, verifying the impact of a change in a network digital twin before it is applied to the production network. None of these defines the check as a whole, and validating a configuration against its data model is not a check of its effect on the network.

## Rollback and Containment {#safe-rollback}

The operator control proposal says, for some of the architecture options, that the network can always switch to default procedures that do not use AI, in a forced or a graceful way, that default handling may include a return to a previously known safe state, and that an intermediary can stop forwarding tool invocations from agents (clauses 6.18.22.0 and 6.18.22.1.1.2.3 of {{TR23.801-01}}). Whether both forced and graceful switching are needed, and how service continuity is kept during the switch, are open. The proposal on learning techniques has a participating NF stop or revert an exploratory action of reinforcement learning when a safeguard in the exploration policy is breached (clause 6.18.15.2.1.2). Under the key issue "AI for 6G architecture", the agreed text in {{TR23.801-01}} provides only activation and deactivation of AI capabilities per NF (clause 7.1.18.6). Under this key issue there is no agreed text on stopping an agent or on undoing its changes. Where closed-loop operation is used, the agreed principles (clause 7.1.18.2) have an entity that supports intent fulfilment determine the status of fulfilment from performance monitoring and adjust its fulfilment plan when needed. The text does not say whether adjusting the plan includes undoing steps that were already applied, or whether it can be done without the entity that acted. Under the key issue "6G Network for AI", the core network can de-register a UE AI agent (clause 7.1.19.1), and the network and the consumer can terminate an AI training or inference service (clauses 7.1.19.2.2 and 7.1.19.2.3). Neither is the reversal of actions on NFs.

Switching AI off for future requests is different from undoing what an agent has already done. A plan that fulfils one intent can change several NFs. The operator control proposal mentions a return to the last known configuration of an NF, but if a plan fails or is stopped halfway, the proposals do not say how the completed steps of a plan that spans several NFs are identified and reversed.

On the management side, the study now has potential solutions for revoking a management agent (clause 9.3.1.4.3.4 of {{TR32.801-01}}). One variant may reuse the fallback configuration of {{TS28.572}} (clause 6.3), where the management service supports it. The management agent requests the generation of a fallback configuration when it activates a planned configuration or a group of planned configurations. The fallback therefore does not depend on the agent after it has failed, but it does depend on the agent having requested it. If the management agent has been blocked or deactivated, or is no longer trusted, a management function that is authorised independently and acts under operator control starts the recovery, without input from the agent or its cooperation, provided that the fallback configuration is still available. The text notes that a successful fallback does not by itself show that functionality or performance has been restored. {{TS28.572}} has two types of fallback. One reverses only the changes of the activation. The other restores the complete earlier configuration, and so also undoes changes that others made in between. In another variant, a governance rule states the conditions under which a management agent is blocked or suspended. Enforcement may block the agent at once, so that all its later requests are denied and tasks in progress are handled according to operator policy, and the agent may then be deactivated through lifecycle management. For changes made as planned configurations, the fallback provides the recovery without the agent that RBK-2 asks for. It does not define a reversal from a given step of a plan, or an order of reversal across targets. Blocking by rule covers part of RBK-4; a response that distinguishes a stop that was accepted from one that has taken effect is not defined. Actions that an agent takes at run time on NFs, over service-based or tool-based interfaces, are outside these variants. A potential solution for self-organised collaboration of management agents (clause 9.3.1.8.2.1) says that if one management agent fails to apply its part of an agreed result, the parts already applied are rolled back. It does not say how those parts are identified or in what order they are reversed.

RBK-1:
: A plan that changes more than one target MUST have one identifier, carried in every change made under it, so that the changes can be found and reversed as a unit.

RBK-2:
: Reverting a plan, in whole or from a given step, MUST be possible without the cooperation of the agent that created it. The order of reversal MUST be defined.

RBK-3:
: A change SHOULD be provisional until it is confirmed. A provisional change MUST be reverted without waiting for the agent if the expected effect (VER-6) is not observed, or a health condition defined by the operator is breached, within a time defined by the operator. Actions marked as not reversible (VER-4) are outside this requirement.

RBK-4:
: The operator MUST be able to suspend an agent and revoke its grants (AUTH-4) on a path that does not pass through the agent. The response MUST distinguish a stop that has been accepted from one that has taken effect.

RBK-5:
: Operator policy MUST be able to limit, per plan and per period of time, how many targets, slices and UEs a plan may affect.

RBK-6:
: The specification of each kind of action MUST state what happens to established sessions when the action is reverted or the agent is stopped.

NETCONF confirmed commit ({{Section 8.4 of RFC6241}}) is the closest existing model. A change is reverted automatically unless it is confirmed within a timeout, and with a persist identifier a session other than the one that made the change can confirm or cancel it. Confirmed commit applies to one device only. Appendix E.2 of {{RFC6241}}, which is not normative, describes how a manager can coordinate changes on several devices by locking, validating, taking checkpoints and restoring them on failure. The authors are not aware of an IETF standard for a confirmed commit across several devices, so the entity that coordinates the plan has to provide RBK-1 to RBK-3. {{I-D.mcw-opsawg-icon-requirements}} has requirements on interrupting an agent, including a stop that does not depend on the agent and the distinction between accepted and applied, and on rollback. It does not define an identifier, a protocol or a mapping to 3GPP entities.

## Attribution {#safe-attribution}

The intent fulfilment proposal has a correlation identifier for each intent being fulfilled. It is associated with the fulfilment plan and may be used by the participating entities to tie their actions and events together. The actions, the entities involved, the configuration values and the outcomes are stored as traceability information (clause 6.18.6.1.2.3 of {{TR23.801-01}}). The Intent Correlation ID of clause 6.18.7 identifies a set of related intents of one requester, and whether it is needed is for further study. The TR uses similar names for the two identifiers, so the relation between them is not settled either. In the operator control proposal (clause 6.18.22), entities record their own reasoning and decision history. In the proposal for dedicated NFs, the access control intermediary produces audit logs for monitoring at request level and sends them to an Audit Function that clause 6.18.1 does not define. The proposal on request-based monitoring (clause 6.18.19) describes monitoring in which a monitoring function may also check whether execution matched the request; whether this applies is for further study. In the management study, a potential solution for the observability of management agents (clause 9.3.1.4.2.1 of {{TR32.801-01}}) has the management agent report its own operation log, including who invoked the operation, to a consumer that subscribed to it. A subscription can name a distributed task, and a correlation identifier that is propagated with each sub-task lets the observability data of the collaborating management agents be related. As noted in {{safe-status}}, operator control of observability and traceability is not yet agreed.

Several of these proposals have the entity that acted record its own history. Others store or collect records in a separate registry or monitoring function. None requires that the records are kept independently of the acting entity, that they are protected against alteration or loss, or that they carry a time reference with a stated accuracy. Agent identifiers exist for registration and discovery. The intent fulfilment proposal lists the agent involved among its traceability information, and the operator control proposal says that traceability information may correlate an action with the decision of operator control and with the result. No proposal states that the record identifies the grant of the requesting agent, or the chain of delegation under which the change was made. The management study comes closest to the distinction that ATT-2 makes. A note in its revocation solution (clause 9.3.1.4.3.4.3 of {{TR32.801-01}}) says that conditions for revoking a management agent should rely on data that the agent cannot alter, such as alarms and performance data of the network and the logs of the management services that executed the operations, and that data reported by the agent itself can be used as additional evidence. The note is about the conditions for revocation and not about the record of a change.

ATT-1:
: Each change made for an agent MUST carry one or more identifiers that together allow the agent, its grant, the intent and the plan to be retrieved.

ATT-2:
: The enforcement point MUST produce its own record of each change. The agent's record can explain why a change was made. It MUST NOT be the only evidence of what was changed.

ATT-3:
: The record MUST show the requester of the intent and every agent in the chain of delegation, not only the identity used on the last hop.

ATT-4:
: A party other than the producer of a record MUST be able to detect that the record has been altered, removed or cut short.

ATT-5:
: Records MUST carry a time from a known source with a stated accuracy, so that a change can be related to performance measurements taken before and after it.

ATT-6:
: Identifiers used for correlation SHOULD NOT contain subscriber identifiers.

ATT-7:
: The operator MUST be able to set the retention period of records and the rules for access to them.

NETCONF configuration change notifications {{RFC6470}} are produced by the server. They identify either the server itself or the user name, session and source host of the management session that made a change, but they have no field for the party on whose behalf it was made. Trace context propagation for NETCONF {{I-D.ietf-netconf-trace-ctx-extension}} lets a client attach a W3C trace context to a request, and lets the server add a trace context to the reply and to notifications. It correlates records; it does not authenticate the party that set the value. YANG data provenance {{I-D.ietf-opsawg-yang-provenance}} lets the producer of YANG data sign it, and later parties can add countersignatures. The signatures cover the origin and integrity of the data; nothing in them says who asked for the change. The SCITT architecture {{RFC9943}} provides append-only logs of signed statements with receipts, which could serve ATT-4. The architecture in {{I-D.kuehlewind-audit-architecture}}, written for the proposed AUDIT work in the IETF, has the services record what they observe at their own boundary. It states that an agent that records itself cannot by itself deliver non-repudiation to a third party, which is consistent with ATT-2. {{I-D.ietf-wimse-aims}} lists the minimum content of an audit event for authorisation decisions and requires audit records to be tamper-evident. {{I-D.mcw-opsawg-icon-requirements}} has requirements on accountability, tamper-evident telemetry and an authoritative clock source.

## Summary {#safe-summary}

{{safe-summary-table}} summarises the status of the four topics. This document does not ask 3GPP to adopt any of the requirements. They are offered as input for discussion.

| Topic | Agreed in 3GPP | Proposed, not agreed | Open |
|---|---|---|---|
| Scope of authority | Intent sending per service or per UE/AF; AI on or off per NF (clause 7.1.18.6); AI optional and subject to operator policy (clause 7.1.18.0) | Static boundary and autonomy levels (clause 6.18.22) | Grant per agent and task; revocation; delegation |
| Pre-action verification | Intent fulfilment should comply with network policy (clause 7.1.18.1.2); nothing on a check | Evaluation with five dispositions (clause 6.18.22); intermediary under operator control (clause 6.18.1); digital twin step (clause 6.18.6); verification of the fulfilment decision against operator policy (postponed at meeting #178) | State on which the check relies; independence from the agent |
| Rollback and containment | AI on or off per NF (clause 7.1.18.6); adjustment of the fulfilment plan in an optional closed loop (clause 7.1.18.2); nothing on rollback or on stopping an agent | Switch to default procedures and stop forwarding (clause 6.18.22); revert of exploratory actions (clause 6.18.15) | Rollback of a plan that spans several NFs; revert triggers; sessions |
| Attribution | Nothing; control of observability and traceability is for further study | Correlation identifier and traceability information (clause 6.18.6); local decision records (clause 6.18.22); audit and monitoring functions (clauses 6.18.1 and 6.18.19) | Independent, protected records; agent identity and grant carried in the record of a change |
{: #safe-summary-table title="Status of the four topics for the key issue AI for 6G architecture, in TR 23.801-01 V0.11.0; clause numbers refer to that TR"}

The table covers {{TR23.801-01}} only. The way forward of TSG SA {{SP-262000}}, which is not yet reflected in that TR, and the potential solutions for management agents in {{TR32.801-01}} are described in the sections above.

# 6G Network for AI

AI agent identification, registration, authentication and authorization solutions for 6G will be covered here based on {{TR23.801-01}} Chapter 19.

## SUPI, SUCI, IMPI

The SUPI is the globally unique, permanent identifier assigned to each subscriber in a 5G network (replacing the 4G IMSI as the overarching identity concept). It is stored securely on the USIM and in the Unified Data Management (UDM) function, and it is never transmitted unencrypted over the radio interface. Here is an IMSI based one:

imsi-310410123456789 

NAI-based (Network Access Identifier): Typically used for non-3GPP access (e.g., Wi-Fi):
user123@nai.epc.mnc410.mcc310.3gppnetwork.org

SUCI (Subscription Concealed Identifier)  The SUCI is a privacy-preserving, one-time-use identifier generated by the User Equipment (UE) using the Home Network Public Key provisioned on the USIM. It prevents IMSI-catching attacks during initial network registration by concealing the subscriber's unique identity while leaving routing information visible so the visited network can forward the request to the correct home network

suci-<SUPI Type>-<MCC>-<MNC>-<Routing Indicator>-<Protection Scheme ID>-<Home Network Public Key ID>-<Scheme Output>

The IMPI is the permanent, globally unique identity used within the IP Multimedia Subsystem (IMS) for authentication, authorization, and accounting (AAA) during services like VoNR, VoLTE, and RCS. Unlike the IMPU (IP Multimedia Public Identity, such as a tel: URI or sip: address used to call someone), the IMPI is strictly for network-level authentication (e.g., IMS AKA) and is not shared with other users.
Here is an example:

310410123456789@ims.mnc410.mcc310.3gppnetwork.org
 
## UE AI Agent Identification using NAS signaling

Messages are sent directly from the UE to the Packet Switched (PS) domain via Non-Access Stratum (NAS) signaling. 
To identify, authenticate, and authorize a UE AI Agent, the agent is assigned a permanent identifier by the network operator. Standardized assignment ensures ID format consistency, multi-vendor interoperability, and allows the mobile network operator (MNO) to efficiently locate stored context information.

The permanent identifier can take the form of a Network Access Identifier (NAI) in the format username@realm {{RFC 7542}}, aligning with standard SUPI, SUCI, and IMPI formats. The permanent identifier is preconfigured in the UE AI Agent (or provisioned out-of-scope of 3GPP) and configured locally in an Identity Management (IDM) function. The IDM stores the explicit association between the permanent agent identifier and the unique UE identifier (e.g., SUPI). The combination of the UE identifier and the agent identifier together uniquely identifies the UE AI Agent across the network.

## UE AI Agent Registration

Following identification, UE AI Agent Registration allows an AI agent to register its attributes, capabilities, and skills with the network so it can be authenticated, authorized, and discovered by other entities.
The specification defines four main architectural signaling options for registration, along with corresponding deregistration procedures.

NAS signaling to PS domain: The UE AI Agent sends an AI Agent Registration Request via Non-Access Stratum (NAS) signaling through 6G Mobility Management (MM) and the AI Agent Control Function (ACF) to the Identity Management (IDM) function. The request carries the UE AI Agent permanent identifier, credentials, 6G UE ID (SUPI/GPSI), and the agent's attributes/profile (e.g., supported capabilities and skills). The ACF retrieves UE subscription data and authorization policies from the UDM, then triggers verification with the IDM. Upon successful verification against operator policy and subscription data, the AI Agent profile is created and stored in the IDM. 

User Plane to PS Domain and AF triggered are similar.

Separate AI domain: After establishing a PDU session, the agent registers over UP with the AI Domain Control/Management Functionality. The AI Domain verifies active PDU session status with the UDM, checks authorized capabilities, and registers the agent's Agent Card and skills.

An Agent Card serves as a dynamic capability profile representing a UE AI Agent's attributes, supported tools, and skills. The Agent Card contains description information detailing the specific skills, capabilities, and tools that an AI agent on a UE offers or is authorized to execute.

## Discovery

Discovery is establishing how a source AI agent on a User Equipment (UE) discovers one or more target AI agents across 6G networks.

NAS Signaling to PS Domain: The UE AI Agent transmits an AI Agent Discovery Request via Non-Access Stratum (NAS) signaling to the AI Agent Discovery Functionality (such as the AI Agent Control Function, ACF). The request specifies filter criteria, including: Target AI agent identifiers and target UE ID (e.g., GPSI); Required AI agent capabilities, skills, or tools; Expected service area and valid time window; Source UE AI agent identifier.

The ACF parses and authorizes the request, querying stored agent context from the Identity Management (IDM) function to identify and select matching target agents.

User Plane (UP) via PS Domain: Discovery requests are sent over an established PDU session via the User Plane. The request queries an Agent Repository Functionality (ARF) or ACF: o	ID-Based Discovery: When a target AI agent communication identifier is provided, the ARF locates the serving ACF/ARF and returns its address. Capability-Based Matching: When no target ID is supplied, the ARF/ACF evaluates requested capabilities/skills against registered profiles and selects matching target agents.

AF-Triggered Discovery An Application Function (AF) acts on behalf of the UE AI Agent, submitting a discovery request to the Network Exposure Function (NEF). The message includes the AF ID, source UE ID, source AI agent ID, and requested target agent capabilities. The NEF authorizes the AF and forwards the query to the discovery functionality. Target agent profiles and address information are returned via the NEF to the AF, which relays them back to the source UE AI agent.

Separate AI Domain Architecture: Agent Cards & Temporary IDs: The AI Domain Service Functionality acts as a capability registry. Over the user plane, it returns candidate Agent Cards (containing attributes, capabilities, and contact URIs) along with Temporary UE Agent IDs. Intent & Token Routing: Discovery can operate via intent matching (routing requests directly to agents offering matching skills) or through task-scoped autonomous IDs and Service Access Tokens with local entry-point routing.

## Agent Communication

One-to-One UE AI Agent Communication: The originating agent transmits a communication request to the AI Agent Control Function (ACF). The ACF verifies authorization with the Identity Management (IDM) function, queries stored profiles using the target's permanent ID to retrieve its associated UE ID (SUPI/GPSI), and verifies reachability via AMF/UDM before relaying the request.

Separate AI Domain Architecture: Stateless Token-Based Authorization: Agents communicate over dedicated PDU sessions established to an AI Domain Data Network Name (DNN). User-plane requests carry a Service Access Token, allowing the AI Domain Entry Point to perform per-message authorization without checking persistent central context storage. Direct User Plane Forwarding: The AI Domain Entry Point uses local context mappings to resolve target UE AI Agent IDs into active PDU session IP endpoints and forwards packets directly over the user plane

Group UE AI Agent Communication is also defined but it will not be further discussed.

User Plane (UP) Architecture within PS Domain Direct UP Signaling: AIMF (AI Agent Management Function): Allocates agent IDs/credentials and stores agent profiles over the User Plane. ACF: Handles agent selection and task-oriented communication session management (creation, modification, and deletion).

UP + Gateway Architecture: includes ARF (Agent Register Function): Control plane NF responsible for storing credentials, registering agent contexts, allocating communication IDs, and discovering serving ACFs. ACF & Gateway: The ACF manages session modes (transaction vs. long-term session), while the Gateway routes traffic and performs protocol translation between agents.






# Security Considerations {#security}

This document does not define a protocol. The considerations below concern the entities and the information that {{safe-operation}} relies on, each of which becomes something to attack once it exists.

An agent that can change NFs is a privileged entity in the core network. Its input comes from outside its control: intents from UEs and AFs, data read from NFs, and the results of tool invocations. Whoever can shape that input may be able to steer the agent, and the agent cannot be relied on to detect this. The requirements in {{safe-authority}} and {{safe-verification}} therefore do not depend on the agent behaving correctly: the grant limits what a steered agent can do (AUTH-2, AUTH-6), and the check does not rest only on information that the agent supplies (VER-1). Two values still come from the agent: the version of the state in VER-2 and the expected effect in VER-6. The enforcement point has to compare the first with the target, and operator policy has to bound the second, because an expected effect that is trivially met weakens the automatic reversion of RBK-3 and leaves only the health conditions set by the operator.

A grant is a credential. If another party can copy and use it, or if it can be reused for another task, the limits it expresses are lost. Grants therefore need to be bound to the agent that holds them and to be protected in transit, in addition to being short-lived (AUTH-3) and revocable (AUTH-4). {{safe-authority}} does not yet contain a requirement for this. Delegation adds the risk that an agent with little authority gets an agent with more authority to act for it. AUTH-5 addresses this only if the receiving agent acts under the derived grant and not under its own.

The other requirements depend on the enforcement point, so its compromise defeats them. It has to be separate from the agent ({{safe-verification}}), and access to its policy and configuration deserves at least the protection given to the targets. When the enforcement point cannot be reached, the actions of agents can be refused, deferred or applied unchecked. Refusing or deferring them is the safer default for security, at a cost in availability, which is one reason why the ability to fall back to procedures that do not use AI, proposed in clause 6.18.22 of {{TR23.801-01}}, matters for security as well as for operations.

The functions for stopping an agent and for reverting a plan (RBK-2, RBK-4) are powerful in their own right. A party that can invoke them without authority can undo legitimate changes or disable automation across the network. They need authentication and authorisation that do not depend on the agent, and their use needs to be recorded in the same way as changes made for an agent ({{safe-attribution}}). Automatic reversion (RBK-3) depends on measurements. A party that can falsify or suppress those measurements can cause changes to be reverted, or can keep a harmful change in place.

Records of changes contain configuration values, the identities of NFs and possibly information about subscribers. ATT-6 limits what the identifiers reveal, and ATT-7 lets the operator set who can read the records. An investigation after an incident relies on the same records, so a compromised agent has a reason to alter them. This is why the agent's own record is not sufficient evidence (ATT-2) and why alteration has to be detectable (ATT-4). The time source of ATT-5 needs protection for the same reason: with a wrong time, a change can no longer be related to its effect.

The key issues on AI agents in the 3GPP security study so far concern requests that enter the network from AFs and UEs. {{TR33.801-01}} has key issues on agentic exposure from the core network (clause 5.6.3.3), on intent-based exposure (clause 5.6.3.4) and on the authorisation of UE AI agents (clause 5.8.3.2). The threats they list include an agent obtaining permissions beyond its authorised scope, and one potential requirement is that authorisation information can be updated and revoked throughout the life cycle of a UE AI agent. The authors are not aware of a key issue in that study on what an agent inside the network is allowed to change. In its security area on UE AI agents, the aspects related to AI for 6G architecture are for further study (clause 5.8.1).

Version 0.8.0 of {{TR33.801-01}} fills in its annex on the AI-related security landscape (Annex I), which was a placeholder before. The annex extends the attacker model with manipulation at the semantic level over interfaces that are authenticated and protected, with privilege escalation through chains of delegated authorisation, and with the insertion of corrupt content into communication between agents. It states that authenticating the communicating entity and protecting the communication do not by themselves establish that the content is benign, or that an action induced by the content is authorised. It also notes that rate limiting, monitoring and the revocation of authorisation may not prevent all misuse that stays within the permissions granted to an agent. This adds to the second paragraph of this section: a grant limits what a steered agent can do, but harm is still possible with actions that stay within the grant. For UE AI agents, the annex describes an agent that repeats and modifies a request after it has been rejected, and notes that repeated rejected requests may remain unnoticed if they are not reported. AUTH-6 requires such a report. The annex lists risks that it places outside the scope of 3GPP, among them goal drift of a model, and its clause on the outcome is still empty.

The IETF mechanisms cited in {{safe-operation}} have their own security considerations, which apply when those mechanisms are used.


# IANA Considerations {#iana}

This document has no IANA actions.


--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
