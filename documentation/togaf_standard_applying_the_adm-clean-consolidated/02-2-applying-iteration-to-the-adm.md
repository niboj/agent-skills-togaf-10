# 2 Applying Iteration to the ADM

## Sommaire

- [2 Applying Iteration to the ADM](#2-applying-iteration-to-the-adm)
- [2.1 Overview](#2.1-overview)
- [2.2 Iteration Cycles](#2.2-iteration-cycles)
- [2.3 Classes of Architecture Engagement](#2.3-classes-of-architecture-engagement)
- [2.4 Approaches to Architecture Development](#2.4-approaches-to-architecture-development)
- [2.5 Iteration Considerations](#2.5-iteration-considerations)
- [2.5.1 Iteration between ADM Cycles](#2.5.1-iteration-between-adm-cycles)
- [2.5.2 Iteration within an ADM Cycle](#2.5.2-iteration-within-an-adm-cycle)
- [2.6 Conclusions](#2.6-conclusions)

#### 2.1 Overview

The graphical representation of the TOGAF ADM and the description of the ADM phases discretely in order, as shown in the TOGAF Standard — Architecture Development Method, can be read to imply a deterministic waterfall methodology. This method of presentation is provided for the purpose of quickly communicating the basics of architecture development and the architecture development cycle. In practice, two key concepts are used to manage the complexity of developing an Enterprise Architecture and managing its lifecycle — iteration and levels (see Chapter 3). The two concepts are tightly linked.

The ADM supports a number of concepts that are character ized as iteration. First, iteration descr ibes the process of describing a comprehensive Architecture Landscape through multiple ADM cycles based upon individual initiatives bound to the scope of the Request for Architecture Work. Second, iteration describes the integrated process of developing an architecture where the activities described in different ADM phases interact to produce an integrated architecture. In order to concisely describe the activity and outputs, this latter iteration is described in sequential ter ms. Third, iteration describes the process of managing change to the organization’s Architecture Capability.

Iteration to develop a comprehensive Architecture Landscape:

- Projects will exercise through the entire ADM cycle, commencing with Phase A

Each cycle of the ADM will be bound by a Request for Architecture Work. The architecture output will populate the Architecture Landscape, either extending the landscape described, or changing the landscape where required.

- Separate projects may operate their own ADM cycles concurrently, with relationships
between the different projects

- One project may trigger the initiation of another project

Typically, this is used when higher-level architecture initiatives identify opportunities or solutions that require more detailed architecture, or when a project identifies landscape impacts outside the scope of its Request for Architecture Work.

Iteration within an ADM cycle (Architecture Development iteration):

- Projects may operate multiple ADM phases concurrently

Typically, this is used to manage the inter-relationship between Business Architecture, Information Systems Architecture, and Technology Architecture.

- Projects may cycle between ADM phases, in planned cycles covering multiple phases

Typically, this is used to converge on a detailed Target Architecture when higher-level

Overview Applying Iteration to the ADM

architecture does not exist to provide context and constraint.

- Projects may retur n to previous phases to update work products with new information

Typically, this is used to converge on an executable Architecture Roadmap or Implementation and Migration Plan, when the implementation details and scope of change tr igger a change or re-prior itization of stakeholder requirements.

Iteration to manage the Architecture Capability (Architecture Capability iteration):

- Projects may require a new iteration of the Preliminary Phase to (re-)establish aspects of
the Architecture Capability identified in Phase A to address a Request for Architecture Work

- Projects may require a new iteration of the Preliminary Phase to adjust the organization’s
Architecture Capability as a result of identifying new or changed requirements for Architecture Capability as a result of a Change Request in Phase H

#### 2.2 Iteration Cycles

The suggested iteration cycles for the TOGAF ADM are shown in Figure 2-1, and can be used to effectively group related architectural activities to achieve a specific purpose. These iteration cycles are referenced in Section 2.3 and Section 2.5.

Preliminary

A. Architecture Vision H. Architecture Change Management

B. Business Architecture

C. Information Systems Architectures

G. Implementation Governance

Requirements Management

F. Migration Planning

D. Technology Architecture

E. Opportunities and Solutions

Applying Iteration to the ADM Iteration Cycles

- Architecture Capability iterations support the creation1 and evolution of the required
Architecture Capability

This includes the initial mobilization of the architecture activity for a given purpose or architecture engagement type by establishing or adjusting the architecture approach, principles, scope, vision, and governance.

- Architecture Development iterations allow the creation of architecture content by cycling
through, or integrating, Business, Information Systems, and Technology Architecture phases

These iterations ensure that the architecture is considered as a whole. In this type of iteration stakeholder reviews are typically broader. As the iterations converge on a target, extensions into the Opportunities & Solutions and Migration Planning phases ensure that the architecture’s implementability is considered as the architecture is finalized.

- Transition Planning iterations support the creation of formal change roadmaps for a
defined architecture

- Architecture Governance iterations support governance of change activity progressing
towards a defined Target Architecture

#### 2.3 Classes of Architecture Engagement

An architecture function or services organization may be called upon to assist an enterprise in a number of different contexts, as the architectures developed can range from summary to detail, broad to narrow coverage, and current state to future state. In these contexts the concept of iteration should be used in developing the architecture.

Typically, there are three areas of engagement for architects:

- Identification of Required Change: outside the context of any change initiative,
architecture can be used as a technique to provide visibility of the IT capability in order to suppor t strategic decision-making and alignment of execution

- Definition of Change: where a need to change has been identified, architecture can be
used as a technique to define the nature and extent of change in a structured fashion

Within large-scale change initiatives, architectures can be developed to provide detailed Architecture Definition for change initiatives that are bounded by the scope of a program or por tfolio.

- Implementation of Change: architecture at all levels of the enterprise can be used as a
technique to provide design governance to change initiatives by providing big-picture visibility, supplying structural constraints, and defining criteria on which to evaluate technical decisions

1. Guidance on how to use a full ADM cycle for initially establishing an organization’s Architecture Capability is found in the TOGAF Standard — Enterprise Architecture Capability and Governance.

Classes of Architecture Engagement Applying Iteration to the ADM

Identification of Required Change Definition of Change

The business strategy identifies a need to change where the target is not understood

Architectural Definition of Foundational Change Initiatives

Aspects of large change initiatives require their own architectures

Implementation of the architecture must be governed

The business strategy sets priority for the portfolio

The business strategy sets priority for the portfolio

The business strategy identifies need to change where the target  is well understood

Architectural Definition of Bounded Change Initiatives

Portfolio assessment identifies specific need to change

Implementation of Change

Implementation of the architecture must be governed

Architectural Portfolio Management of the Landscape

Escalated issues influence the portfolio

The portfolio provides context for governance Architectural Portfolio Management of Projects

Architectural Governance of Change Implementation

Architecture activities that support the identification of a need to change.

Architecture activities that support the definition of how change can be achieved.

Architecture activities that govern the implementation of change.

Each of these architecture engagement types is described in the table below.

Area of Architecture Engagement Engagement Description Identification of Required Change Suppor ting Business Strategy As the business strategies, objectives, goals, and drivers change, it is necessary for the enterprise to change in order to maintain alignment.

The creation of new business strategies can be supported by Enterprise Architecture by:

- Providing visibility of change
oppor tunities

- Providing elaboration on the practical
impacts of a particular strategic choice

- Providing tests on the feasibility or
viability of a particular strategic direction

### Tableau 1 (page 14)

### Tableau 2 (page 14)

Applying Iteration to the ADM Classes of Architecture Engagement

Area of Architecture Engagement Engagement Description Architectural Portfolio Management of the Landscape

It is common practice across large organizations for a service management organization to provide operational reporting and management of the IT portfolio.

Enterprise Architecture can add a further dimension to service management reporting, by suppor ting a linkage between operational performance and the strategic need for IT.

Using the traceability between IT and business inherent in Enterprise Architecture, it is possible to evaluate the IT portfolio against operational performance data and business needs (e.g., cost, functionality, availability, responsiveness) to determine areas where misalignment is occurring and change needs to take place. Architectural Portfolio Management of Projects

It is common practice across large organizations for a program management organization to provide operational reporting and management of the change portfolio.

Enterprise Architecture can add a further dimension to project portfolio management repor ting, by suppor ting a linkage between project scope, architectural impact, and business value.

Architectural factors can be added to other quantitative project factors to support strategic decision-making on project prior ity and funding levels. Definition of Change Architectural Definition of Foundational Change Initiatives

Foundational change initiatives are change efforts that have a known objective, but are not str ictly scoped or bounded by a shared vision or requirements.

In foundational change initiatives, the initial pr ior ity is to understand the nature of the problem and to bring structure to the definition of the problem.

Once the problem is more effectively understood, it is possible to define appropriate solutions and to align stakeholders around a common vision and purpose.

### Tableau 1 (page 15)

Classes of Architecture Engagement Applying Iteration to the ADM

Area of Architecture Engagement Engagement Description Architectural Definition of Bounded Change Initiatives

Bounded change initiatives are change efforts that typically arise as the outcome of a prior architectural strategy, evaluation, or vision.

In bounded change initiatives, the desired outcome is already understood and agreed upon. The focus of architectural effort in this class of engagement is to effectively elaborate a baseline solution that addresses the identified requirements, issues, drivers, and constraints. Implementation of Change Architectural Governance of Change Implementation

Once an architectural solution model has been defined, it provides a basis for design and implementation.

In order to ensure that the objectives and value of the defined architecture are appropriately realized, it is necessary for continuing Architecture Governance of the implementation process to support design review, architecture refinement, and issue escalation.

Different classes of architecture engagement at different levels of the enterprise will require focus in specific areas, as shown below.

Engagement Type Focus Iteration Cycles Scope Focus Suppor ting Business Strategy Architecture Capability

Broad, shallow consideration given to the Architecture Landscape in order to address a specific strategic question and define terms formore detailed architecture efforts to address strategy realization. Architectural Por tfolio Management of the Landscape

Architecture Development (Baseline First)

Focus on physical assessment of baseline applications and technology infrastr ucture to identify improvement oppor tunities, typically within the constraints of maintaining business as usual. Architectural Por tfolio Management of Projects

Architecture Capability

Architecture Development (Baseline First)

Transition Planning

Focus on projects, project dependencies, and landscape impacts to align project sequencing in a way that is architecturally optimized.

Architecture Governance

### Tableau 1 (page 16)

### Tableau 2 (page 16)

Applying Iteration to the ADM Classes of Architecture Engagement

Engagement Type Focus Iteration Cycles Scope Focus Architectural Definition of Foundational Change Initiatives

Architecture Capability

Focus on elaborating a vision through definition of baseline and identifying what needs to change to transition the baseline to the target.

Architecture Development (Baseline First)

Transition Planning

Architectural Definition of Bounded Change Initiatives

Focus on elaborating the target to meet a previously defined and agreed vision, scope, or set of constraints. Use the target as a basis for analysis to avoid perpetuation of baseline, sub- optimal architectures. Architectural Governance of Change Implementation

Architecture Development (Target First)

Transition Planning

Architecture Governance Use the Architecture Vision, constraints, principles, requirements, Target Architecture definition, and transition roadmap to ensure that projects realize their intended benefit, are aligned with each other, and are aligned with wider business need.

#### 2.4 Approaches to Architecture Development

Tw o approaches can be adopted within the ADM for the development of architectures:

- Baseline First: in this style, an assessment of the baseline landscape is used to identify
problem areas and improvement opportunities

This process is most suitable when the baseline is complex, not clearly understood, or agreed upon. This approach is common where organizational units have had a high degree of autonomy.

- Targ et First: in this style, the target solution is elaborated in detail and then mapped back
to the baseline, in order to identify change activity

This process is suitable when a target state is agreed at a high level and where the enterprise wishes to effectively transition to the target model.

Typically, if the baseline is broadly understood a higher value will be obtained focusing on the target first then baseline to the extent necessary to identify changes.

In practical terms, an architecture team will always give informal consideration to the baseline when analyzing the target (and vice versa). In situations where baseline and target are expected to be considered in parallel by stakeholders, it is recommended that the architecture team focuses prior ity on one state in order to maintain focus and consistency of execution.

### Tableau 1 (page 17)

Iteration Considerations Applying Iteration to the ADM

#### 2.5 Iteration Considerations

Some iteration cycles can be executed once, whereas others have a natural minimum number of cycles. For some iteration cycles, each iteration follows the same process; where there is more than one iteration within a cycle, the process differs slightly for each of the iterations.

When considering the usage of iteration cycles, it is also necessary to consider where to place appropriate checkpoints within the process. If the expected level of stakeholder involvement is high, it may be sensible to carry out ver y frequent but informal checkpoints to ensure that the process is moving in the intended direction. If stakeholders are less closely involved, then checkpoints may be less frequent but more formal. Checkpoints at the completion of each iteration cycle, or at the end of several iteration cycles, are common.

##### 2.5.1 Iteration between ADM Cycles

Each iteration completes an ADM cycle at a single level of Architecture Description. This approach to the ADM uses Phase F (Migration Planning) to initiate new more detailed architecture development projects. This approach is illustrated in Figure 2-3. This type of iteration highlights the need for higher-level architecture to guide and constrain more detailed architecture. It also highlights that the complete Architecture Landscape is developed by multiple ADM iterations.

Applying Iteration to the ADM Iteration Considerations

Strategic Architecture

Preliminary

A. Architecture Vision H. Architecture Change Management

Segment Architecture

B. Business Architecture

Preliminary

C. Information Systems Architectures

G. Implementation Governance

Requirements Management

A. Architecture Vision H. Architecture Change Management

F. Migration Planning

D. Technology Architecture

B. Business Architecture

E. Opportunities and Solutions

C. Information Systems Architectures

G. Implementation Governance

Requirements Management

F. Migration Planning

D. Technology Architecture

E. Opportunities and Solutions

Capability Architecture

Preliminary

A. Architecture Vision H. Architecture Change Management

B. Business Architecture

C. Information Systems Architectures

G. Implementation Governance

Requirements Management

F. Migration Planning

D. Technology Architecture

E. Opportunities and Solutions

### Tableau 1 (page 19)

### Tableau 2 (page 19)

Iteration Considerations Applying Iteration to the ADM

##### 2.5.2 Iteration within an ADM Cycle

Each iteration cycle crosses multiple TOGAF ADM phases. The following tables show at a high level which phases should be completed for which iteration cycle, showing activity that is core (i.e., the primary focus of the iteration), activity that is light (i.e., the secondary focus of the iteration), and activity that may be informally conducted (i.e., some activity may be carr ied out, but it is not explicitly mentioned in the ADM).

Iteration 1 Iteration 2 Iteration n Iteration 1 Iteration n Iteration 1 Iteration n

TOGAF Phase

Light

Preliminary

Informal

Informal

Light

Architecture Vision

Informal

Informal

Light

Core

Light

Core

Baseline

Business Architecture

Informal

Informal

Informal

Light

Core

Core

Target

Informal

Informal

Light

Core

Light

Core

Baseline

Application Architecture

Informal

Informal

Informal

Light

Core

Core

Target

Informal

Informal

Light

Light

Core

Core

Baseline

Data Architecture

Informal

Informal

Informal

Light

Core

Core

Target

Informal

Informal

Light

Light

Core

Core

Baseline

Technology Architecture

Informal

Informal

Informal

Light

Core Core

Target

Informal

Informal

Light

Light

Light

Core

Core

Opportunities and Solutions

Informal

Informal

Light

Light

Light

Core

Core

Migration Planning

Informal

Informal

Core

Core

Implementation Governance

Core

Core

Change Management

Core: primary focus activity for the iteration

Light: secondary focus activity for the iteration

Informal: potential activity for the iteration, not formally mentioned in the method

Applying Iteration to the ADM Iteration Considerations

Iteration 1 Iteration 2 Iteration n Iteration 1 Iteration n Iteration 1 Iteration n

TOGAF Phase

Preliminary

Light

Architecture Vision

Informal

Informal

Light

Core

Informal

Core

Baseline

Informal

Informal

Light

Business Architecture

Core

Light

Core

Target

Informal

Informal

Light

Informal

Core

Core

Baseline

Informal

Informal

Light

Application Architecture

Core

Light

Core

Target

Informal

Informal

Light

Core

Informal

Core

Baseline

Informal

Informal

Light

Data Architecture

Core

Light

Core

Target

Informal

Informal

Light

Informal

Core

Core

Baseline

Informal

Informal

Light

Technology Architecture

Core

Light

Core

Target

Informal

Informal

Light

Opportunities and Solutions

Light

Core

Core

Informal

Informal

Light

Light

Migration Planning

Light

Light

Core

Core

Informal

Informal

Light

Implementation Governance

Core

Core

Informal

Informal

Change Management

Core

Core

Core: primary focus activity for the iteration

Light: secondary focus activity for the iteration

Informal: potential activity for the iteration, not formally mentioned in the method

The suggested iteration cycles mapped to the TOGAF phases are described in the following table:

Iteration Cycle Iteration Purpose Description Iteration 1 Architecture Development (Baseline First)

Define the Baseline Architecture. This iteration comprises a pass through the Business Architecture, Information Systems Architecture, and Technology Architecture phases of the ADM, focusing on definition of the baseline.

Oppor tunities, solutions, and migration plans are also considered to drive out the focus for change and test feasibility.

### Tableau 1 (page 21)

Iteration Considerations Applying Iteration to the ADM

Iteration Cycle Iteration Purpose Description Iteration 2 Define the Target Architecture and gaps.

This iteration comprises a pass through the Business Architecture, Information Systems Architecture, and Technology Architecture phases of the ADM, focusing on definition of the target and analyzing gaps against the baseline.

Oppor tunities, solutions, and migration plans are also considered to test viability. Iteration n Refine baseline, target, and gaps. Subsequent Architecture Development iterations attempt to correct and refine the target to achieve an outcome that is beneficial, feasible, and viable. Iteration 1 Architecture Development (Target First)

Define the Target Architecture. This iteration comprises a pass through the Business Architecture, Information Systems Architecture, and Technology Architecture phases of the ADM, focusing on definition of the target.

Oppor tunities, solutions, and migration plans are also considered to drive out the focus for change and test feasibility. Iteration 2 Define the Baseline Architecture and gaps.

This iteration comprises a pass through the Business Architecture, Information Systems Architecture, and Technology Architecture phases of the ADM, focusing on definition of the baseline and analyzing gaps against the target.

Oppor tunities, solutions, and migration plans are also considered to test viability. Iteration n Refine baseline, target, and gaps. Subsequent Architecture Development iterations attempt to correct and refine the target to achieve an outcome that is beneficial, feasible, and viable.

### Tableau 1 (page 22)

Applying Iteration to the ADM Iteration Considerations

Iteration Cycle Iteration Purpose Description Iteration 1 Transition Planning Define and agree a set of improvement oppor tunities, aligned against a provisional Transition Architecture.

The initial iteration of Transition Planning seeks to gain buy-in to a por tfolio of solution oppor tunities in the Oppor tunities & Solutions phase of ADM.

This iteration also delivers a provisional Migration Plan. Iteration n Agree the Transition Architecture, refining the identified improvement oppor tunities to fit.

Subsequent iterations of Transition Planning seek to refine the Migration Plan, feeding back issues into the Oppor tunities & Solutions phase for refinement. Iteration 1 Architecture Governance Mobilize Architecture Governance and change management processes.

The initial Architecture Governance iteration establishes a process for governance of change and also puts in place the appropriate people, processes, and technology to support managed access to and change of the defined architecture. Iteration n Carr y out Architecture Governance and change control.

Subsequent iterations of the Architecture Governance cycle focus on periodic reviews of change initiatives to resolve issues and ensure compliance. Results of a Change Request may trigger another phase to be revisited; for example, feeding back a new requirement to the Preliminary Phase to improve the Architecture Capability, or a new requirement for the architecture into the Architecture Development phases.

#### 2.6 Conclusions

All of these techniques are valid applications of the ADM. Combined together, they represent how the ADM can be used in practice. The ADM should always be used in an iterative process. How this process is exercised is dependent upon organizational factors. Par ticular factors for consideration include:

- The formality and nature of established process checkpoints within the organization

Does the organization mandate that certain groups of activities are carried out between

### Tableau 1 (page 23)

Conclusions Applying Iteration to the ADM

checkpoints? Does the organization mandate that certain activities must be finalized before other activities can be carried out?

- The level of stakeholder involvement expected within the process

Are stakeholders expecting to be closely involved within the development of a solution, or are they expecting to see a complete set of deliverables for review and approval?

- The number of teams involved and the relationships between different teams

Is the entire architecture being developed by a specific team, or is there a hierarchy of teams with governance relationships between them?

- The maturity of the solution area and the expected amount of rework and refinement
required to arrive at an acceptable solution

Can the solution be achieved in a single pass, or does it require extensive proof-of-concept and prototyping wor k to evolve a suitable outcome?

- Attitude to risk

Does the organizational culture react negatively to partially complete work products being circulated? Does the organizational culture require solutions to be proved in a trial environment before they can be implemented formainstream application?

- The class of engagement

What is the context for development of the Enterprise Architecture?

## 2.1 Overview

#### 2.1 Overview

The graphical representation of the TOGAF ADM and the description of the ADM phases discretely in order, as shown in the TOGAF Standard — Architecture Development Method, can be read to imply a deterministic waterfall methodology. This method of presentation is provided for the purpose of quickly communicating the basics of architecture development and the architecture development cycle. In practice, two key concepts are used to manage the complexity of developing an Enterprise Architecture and managing its lifecycle — iteration and levels (see Chapter 3). The two concepts are tightly linked.

The ADM supports a number of concepts that are character ized as iteration. First, iteration descr ibes the process of describing a comprehensive Architecture Landscape through multiple ADM cycles based upon individual initiatives bound to the scope of the Request for Architecture Work. Second, iteration describes the integrated process of developing an architecture where the activities described in different ADM phases interact to produce an integrated architecture. In order to concisely describe the activity and outputs, this latter iteration is described in sequential ter ms. Third, iteration describes the process of managing change to the organization’s Architecture Capability.

Iteration to develop a comprehensive Architecture Landscape:

- Projects will exercise through the entire ADM cycle, commencing with Phase A

Each cycle of the ADM will be bound by a Request for Architecture Work. The architecture output will populate the Architecture Landscape, either extending the landscape described, or changing the landscape where required.

- Separate projects may operate their own ADM cycles concurrently, with relationships
between the different projects

- One project may trigger the initiation of another project

Typically, this is used when higher-level architecture initiatives identify opportunities or solutions that require more detailed architecture, or when a project identifies landscape impacts outside the scope of its Request for Architecture Work.

Iteration within an ADM cycle (Architecture Development iteration):

- Projects may operate multiple ADM phases concurrently

Typically, this is used to manage the inter-relationship between Business Architecture, Information Systems Architecture, and Technology Architecture.

- Projects may cycle between ADM phases, in planned cycles covering multiple phases

Typically, this is used to converge on a detailed Target Architecture when higher-level

## 2.2 Iteration Cycles

Overview Applying Iteration to the ADM

architecture does not exist to provide context and constraint.

- Projects may retur n to previous phases to update work products with new information

Typically, this is used to converge on an executable Architecture Roadmap or Implementation and Migration Plan, when the implementation details and scope of change tr igger a change or re-prior itization of stakeholder requirements.

Iteration to manage the Architecture Capability (Architecture Capability iteration):

- Projects may require a new iteration of the Preliminary Phase to (re-)establish aspects of
the Architecture Capability identified in Phase A to address a Request for Architecture Work

- Projects may require a new iteration of the Preliminary Phase to adjust the organization’s
Architecture Capability as a result of identifying new or changed requirements for Architecture Capability as a result of a Change Request in Phase H

#### 2.2 Iteration Cycles

The suggested iteration cycles for the TOGAF ADM are shown in Figure 2-1, and can be used to effectively group related architectural activities to achieve a specific purpose. These iteration cycles are referenced in Section 2.3 and Section 2.5.

Preliminary

A. Architecture Vision H. Architecture Change Management

B. Business Architecture

C. Information Systems Architectures

G. Implementation Governance

Requirements Management

F. Migration Planning

D. Technology Architecture

E. Opportunities and Solutions

## 2.3 Classes of Architecture Engagement

Applying Iteration to the ADM Iteration Cycles

- Architecture Capability iterations support the creation1 and evolution of the required
Architecture Capability

This includes the initial mobilization of the architecture activity for a given purpose or architecture engagement type by establishing or adjusting the architecture approach, principles, scope, vision, and governance.

- Architecture Development iterations allow the creation of architecture content by cycling
through, or integrating, Business, Information Systems, and Technology Architecture phases

These iterations ensure that the architecture is considered as a whole. In this type of iteration stakeholder reviews are typically broader. As the iterations converge on a target, extensions into the Opportunities & Solutions and Migration Planning phases ensure that the architecture’s implementability is considered as the architecture is finalized.

- Transition Planning iterations support the creation of formal change roadmaps for a
defined architecture

- Architecture Governance iterations support governance of change activity progressing
towards a defined Target Architecture

#### 2.3 Classes of Architecture Engagement

An architecture function or services organization may be called upon to assist an enterprise in a number of different contexts, as the architectures developed can range from summary to detail, broad to narrow coverage, and current state to future state. In these contexts the concept of iteration should be used in developing the architecture.

Typically, there are three areas of engagement for architects:

- Identification of Required Change: outside the context of any change initiative,
architecture can be used as a technique to provide visibility of the IT capability in order to suppor t strategic decision-making and alignment of execution

- Definition of Change: where a need to change has been identified, architecture can be
used as a technique to define the nature and extent of change in a structured fashion

Within large-scale change initiatives, architectures can be developed to provide detailed Architecture Definition for change initiatives that are bounded by the scope of a program or por tfolio.

- Implementation of Change: architecture at all levels of the enterprise can be used as a
technique to provide design governance to change initiatives by providing big-picture visibility, supplying structural constraints, and defining criteria on which to evaluate technical decisions

1. Guidance on how to use a full ADM cycle for initially establishing an organization’s Architecture Capability is found in the TOGAF Standard — Enterprise Architecture Capability and Governance.

Classes of Architecture Engagement Applying Iteration to the ADM

Identification of Required Change Definition of Change

The business strategy identifies a need to change where the target is not understood

Architectural Definition of Foundational Change Initiatives

Aspects of large change initiatives require their own architectures

Implementation of the architecture must be governed

The business strategy sets priority for the portfolio

The business strategy sets priority for the portfolio

The business strategy identifies need to change where the target  is well understood

Architectural Definition of Bounded Change Initiatives

Portfolio assessment identifies specific need to change

Implementation of Change

Implementation of the architecture must be governed

Architectural Portfolio Management of the Landscape

Escalated issues influence the portfolio

The portfolio provides context for governance Architectural Portfolio Management of Projects

Architectural Governance of Change Implementation

Architecture activities that support the identification of a need to change.

Architecture activities that support the definition of how change can be achieved.

Architecture activities that govern the implementation of change.

Each of these architecture engagement types is described in the table below.

Area of Architecture Engagement Engagement Description Identification of Required Change Suppor ting Business Strategy As the business strategies, objectives, goals, and drivers change, it is necessary for the enterprise to change in order to maintain alignment.

The creation of new business strategies can be supported by Enterprise Architecture by:

- Providing visibility of change
oppor tunities

- Providing elaboration on the practical
impacts of a particular strategic choice

- Providing tests on the feasibility or
viability of a particular strategic direction

### Tableau 1 (page 14)

### Tableau 2 (page 14)

Applying Iteration to the ADM Classes of Architecture Engagement

Area of Architecture Engagement Engagement Description Architectural Portfolio Management of the Landscape

It is common practice across large organizations for a service management organization to provide operational reporting and management of the IT portfolio.

Enterprise Architecture can add a further dimension to service management reporting, by suppor ting a linkage between operational performance and the strategic need for IT.

Using the traceability between IT and business inherent in Enterprise Architecture, it is possible to evaluate the IT portfolio against operational performance data and business needs (e.g., cost, functionality, availability, responsiveness) to determine areas where misalignment is occurring and change needs to take place. Architectural Portfolio Management of Projects

It is common practice across large organizations for a program management organization to provide operational reporting and management of the change portfolio.

Enterprise Architecture can add a further dimension to project portfolio management repor ting, by suppor ting a linkage between project scope, architectural impact, and business value.

Architectural factors can be added to other quantitative project factors to support strategic decision-making on project prior ity and funding levels. Definition of Change Architectural Definition of Foundational Change Initiatives

Foundational change initiatives are change efforts that have a known objective, but are not str ictly scoped or bounded by a shared vision or requirements.

In foundational change initiatives, the initial pr ior ity is to understand the nature of the problem and to bring structure to the definition of the problem.

Once the problem is more effectively understood, it is possible to define appropriate solutions and to align stakeholders around a common vision and purpose.

### Tableau 1 (page 15)

Classes of Architecture Engagement Applying Iteration to the ADM

Area of Architecture Engagement Engagement Description Architectural Definition of Bounded Change Initiatives

Bounded change initiatives are change efforts that typically arise as the outcome of a prior architectural strategy, evaluation, or vision.

In bounded change initiatives, the desired outcome is already understood and agreed upon. The focus of architectural effort in this class of engagement is to effectively elaborate a baseline solution that addresses the identified requirements, issues, drivers, and constraints. Implementation of Change Architectural Governance of Change Implementation

Once an architectural solution model has been defined, it provides a basis for design and implementation.

In order to ensure that the objectives and value of the defined architecture are appropriately realized, it is necessary for continuing Architecture Governance of the implementation process to support design review, architecture refinement, and issue escalation.

Different classes of architecture engagement at different levels of the enterprise will require focus in specific areas, as shown below.

Engagement Type Focus Iteration Cycles Scope Focus Suppor ting Business Strategy Architecture Capability

Broad, shallow consideration given to the Architecture Landscape in order to address a specific strategic question and define terms formore detailed architecture efforts to address strategy realization. Architectural Por tfolio Management of the Landscape

Architecture Development (Baseline First)

Focus on physical assessment of baseline applications and technology infrastr ucture to identify improvement oppor tunities, typically within the constraints of maintaining business as usual. Architectural Por tfolio Management of Projects

Architecture Capability

Architecture Development (Baseline First)

Transition Planning

Focus on projects, project dependencies, and landscape impacts to align project sequencing in a way that is architecturally optimized.

Architecture Governance

### Tableau 1 (page 16)

### Tableau 2 (page 16)

## 2.4 Approaches to Architecture Development

Applying Iteration to the ADM Classes of Architecture Engagement

Engagement Type Focus Iteration Cycles Scope Focus Architectural Definition of Foundational Change Initiatives

Architecture Capability

Focus on elaborating a vision through definition of baseline and identifying what needs to change to transition the baseline to the target.

Architecture Development (Baseline First)

Transition Planning

Architectural Definition of Bounded Change Initiatives

Focus on elaborating the target to meet a previously defined and agreed vision, scope, or set of constraints. Use the target as a basis for analysis to avoid perpetuation of baseline, sub- optimal architectures. Architectural Governance of Change Implementation

Architecture Development (Target First)

Transition Planning

Architecture Governance Use the Architecture Vision, constraints, principles, requirements, Target Architecture definition, and transition roadmap to ensure that projects realize their intended benefit, are aligned with each other, and are aligned with wider business need.

#### 2.4 Approaches to Architecture Development

Tw o approaches can be adopted within the ADM for the development of architectures:

- Baseline First: in this style, an assessment of the baseline landscape is used to identify
problem areas and improvement opportunities

This process is most suitable when the baseline is complex, not clearly understood, or agreed upon. This approach is common where organizational units have had a high degree of autonomy.

- Targ et First: in this style, the target solution is elaborated in detail and then mapped back
to the baseline, in order to identify change activity

This process is suitable when a target state is agreed at a high level and where the enterprise wishes to effectively transition to the target model.

Typically, if the baseline is broadly understood a higher value will be obtained focusing on the target first then baseline to the extent necessary to identify changes.

In practical terms, an architecture team will always give informal consideration to the baseline when analyzing the target (and vice versa). In situations where baseline and target are expected to be considered in parallel by stakeholders, it is recommended that the architecture team focuses prior ity on one state in order to maintain focus and consistency of execution.

### Tableau 1 (page 17)

## 2.5 Iteration Considerations

Iteration Considerations Applying Iteration to the ADM

#### 2.5 Iteration Considerations

Some iteration cycles can be executed once, whereas others have a natural minimum number of cycles. For some iteration cycles, each iteration follows the same process; where there is more than one iteration within a cycle, the process differs slightly for each of the iterations.

When considering the usage of iteration cycles, it is also necessary to consider where to place appropriate checkpoints within the process. If the expected level of stakeholder involvement is high, it may be sensible to carry out ver y frequent but informal checkpoints to ensure that the process is moving in the intended direction. If stakeholders are less closely involved, then checkpoints may be less frequent but more formal. Checkpoints at the completion of each iteration cycle, or at the end of several iteration cycles, are common.

##### 2.5.1 Iteration between ADM Cycles

Each iteration completes an ADM cycle at a single level of Architecture Description. This approach to the ADM uses Phase F (Migration Planning) to initiate new more detailed architecture development projects. This approach is illustrated in Figure 2-3. This type of iteration highlights the need for higher-level architecture to guide and constrain more detailed architecture. It also highlights that the complete Architecture Landscape is developed by multiple ADM iterations.

Applying Iteration to the ADM Iteration Considerations

Strategic Architecture

Preliminary

A. Architecture Vision H. Architecture Change Management

Segment Architecture

B. Business Architecture

Preliminary

C. Information Systems Architectures

G. Implementation Governance

Requirements Management

A. Architecture Vision H. Architecture Change Management

F. Migration Planning

D. Technology Architecture

B. Business Architecture

E. Opportunities and Solutions

C. Information Systems Architectures

G. Implementation Governance

Requirements Management

F. Migration Planning

D. Technology Architecture

E. Opportunities and Solutions

Capability Architecture

Preliminary

A. Architecture Vision H. Architecture Change Management

B. Business Architecture

C. Information Systems Architectures

G. Implementation Governance

Requirements Management

F. Migration Planning

D. Technology Architecture

E. Opportunities and Solutions

### Tableau 1 (page 19)

### Tableau 2 (page 19)

Iteration Considerations Applying Iteration to the ADM

##### 2.5.2 Iteration within an ADM Cycle

Each iteration cycle crosses multiple TOGAF ADM phases. The following tables show at a high level which phases should be completed for which iteration cycle, showing activity that is core (i.e., the primary focus of the iteration), activity that is light (i.e., the secondary focus of the iteration), and activity that may be informally conducted (i.e., some activity may be carr ied out, but it is not explicitly mentioned in the ADM).

Iteration 1 Iteration 2 Iteration n Iteration 1 Iteration n Iteration 1 Iteration n

TOGAF Phase

Light

Preliminary

Informal

Informal

Light

Architecture Vision

Informal

Informal

Light

Core

Light

Core

Baseline

Business Architecture

Informal

Informal

Informal

Light

Core

Core

Target

Informal

Informal

Light

Core

Light

Core

Baseline

Application Architecture

Informal

Informal

Informal

Light

Core

Core

Target

Informal

Informal

Light

Light

Core

Core

Baseline

Data Architecture

Informal

Informal

Informal

Light

Core

Core

Target

Informal

Informal

Light

Light

Core

Core

Baseline

Technology Architecture

Informal

Informal

Informal

Light

Core Core

Target

Informal

Informal

Light

Light

Light

Core

Core

Opportunities and Solutions

Informal

Informal

Light

Light

Light

Core

Core

Migration Planning

Informal

Informal

Core

Core

Implementation Governance

Core

Core

Change Management

Core: primary focus activity for the iteration

Light: secondary focus activity for the iteration

Informal: potential activity for the iteration, not formally mentioned in the method

Applying Iteration to the ADM Iteration Considerations

Iteration 1 Iteration 2 Iteration n Iteration 1 Iteration n Iteration 1 Iteration n

TOGAF Phase

Preliminary

Light

Architecture Vision

Informal

Informal

Light

Core

Informal

Core

Baseline

Informal

Informal

Light

Business Architecture

Core

Light

Core

Target

Informal

Informal

Light

Informal

Core

Core

Baseline

Informal

Informal

Light

Application Architecture

Core

Light

Core

Target

Informal

Informal

Light

Core

Informal

Core

Baseline

Informal

Informal

Light

Data Architecture

Core

Light

Core

Target

Informal

Informal

Light

Informal

Core

Core

Baseline

Informal

Informal

Light

Technology Architecture

Core

Light

Core

Target

Informal

Informal

Light

Opportunities and Solutions

Light

Core

Core

Informal

Informal

Light

Light

Migration Planning

Light

Light

Core

Core

Informal

Informal

Light

Implementation Governance

Core

Core

Informal

Informal

Change Management

Core

Core

Core: primary focus activity for the iteration

Light: secondary focus activity for the iteration

Informal: potential activity for the iteration, not formally mentioned in the method

The suggested iteration cycles mapped to the TOGAF phases are described in the following table:

Iteration Cycle Iteration Purpose Description Iteration 1 Architecture Development (Baseline First)

Define the Baseline Architecture. This iteration comprises a pass through the Business Architecture, Information Systems Architecture, and Technology Architecture phases of the ADM, focusing on definition of the baseline.

Oppor tunities, solutions, and migration plans are also considered to drive out the focus for change and test feasibility.

### Tableau 1 (page 21)

Iteration Considerations Applying Iteration to the ADM

Iteration Cycle Iteration Purpose Description Iteration 2 Define the Target Architecture and gaps.

This iteration comprises a pass through the Business Architecture, Information Systems Architecture, and Technology Architecture phases of the ADM, focusing on definition of the target and analyzing gaps against the baseline.

Oppor tunities, solutions, and migration plans are also considered to test viability. Iteration n Refine baseline, target, and gaps. Subsequent Architecture Development iterations attempt to correct and refine the target to achieve an outcome that is beneficial, feasible, and viable. Iteration 1 Architecture Development (Target First)

Define the Target Architecture. This iteration comprises a pass through the Business Architecture, Information Systems Architecture, and Technology Architecture phases of the ADM, focusing on definition of the target.

Oppor tunities, solutions, and migration plans are also considered to drive out the focus for change and test feasibility. Iteration 2 Define the Baseline Architecture and gaps.

This iteration comprises a pass through the Business Architecture, Information Systems Architecture, and Technology Architecture phases of the ADM, focusing on definition of the baseline and analyzing gaps against the target.

Oppor tunities, solutions, and migration plans are also considered to test viability. Iteration n Refine baseline, target, and gaps. Subsequent Architecture Development iterations attempt to correct and refine the target to achieve an outcome that is beneficial, feasible, and viable.

### Tableau 1 (page 22)

## 2.5.1 Iteration between ADM Cycles

Iteration Considerations Applying Iteration to the ADM

#### 2.5 Iteration Considerations

Some iteration cycles can be executed once, whereas others have a natural minimum number of cycles. For some iteration cycles, each iteration follows the same process; where there is more than one iteration within a cycle, the process differs slightly for each of the iterations.

When considering the usage of iteration cycles, it is also necessary to consider where to place appropriate checkpoints within the process. If the expected level of stakeholder involvement is high, it may be sensible to carry out ver y frequent but informal checkpoints to ensure that the process is moving in the intended direction. If stakeholders are less closely involved, then checkpoints may be less frequent but more formal. Checkpoints at the completion of each iteration cycle, or at the end of several iteration cycles, are common.

##### 2.5.1 Iteration between ADM Cycles

Each iteration completes an ADM cycle at a single level of Architecture Description. This approach to the ADM uses Phase F (Migration Planning) to initiate new more detailed architecture development projects. This approach is illustrated in Figure 2-3. This type of iteration highlights the need for higher-level architecture to guide and constrain more detailed architecture. It also highlights that the complete Architecture Landscape is developed by multiple ADM iterations.

Applying Iteration to the ADM Iteration Considerations

Strategic Architecture

Preliminary

A. Architecture Vision H. Architecture Change Management

Segment Architecture

B. Business Architecture

Preliminary

C. Information Systems Architectures

G. Implementation Governance

Requirements Management

A. Architecture Vision H. Architecture Change Management

F. Migration Planning

D. Technology Architecture

B. Business Architecture

E. Opportunities and Solutions

C. Information Systems Architectures

G. Implementation Governance

Requirements Management

F. Migration Planning

D. Technology Architecture

E. Opportunities and Solutions

Capability Architecture

Preliminary

A. Architecture Vision H. Architecture Change Management

B. Business Architecture

C. Information Systems Architectures

G. Implementation Governance

Requirements Management

F. Migration Planning

D. Technology Architecture

E. Opportunities and Solutions

### Tableau 1 (page 19)

### Tableau 2 (page 19)

## 2.5.2 Iteration within an ADM Cycle

Iteration Considerations Applying Iteration to the ADM

##### 2.5.2 Iteration within an ADM Cycle

Each iteration cycle crosses multiple TOGAF ADM phases. The following tables show at a high level which phases should be completed for which iteration cycle, showing activity that is core (i.e., the primary focus of the iteration), activity that is light (i.e., the secondary focus of the iteration), and activity that may be informally conducted (i.e., some activity may be carr ied out, but it is not explicitly mentioned in the ADM).

Iteration 1 Iteration 2 Iteration n Iteration 1 Iteration n Iteration 1 Iteration n

TOGAF Phase

Light

Preliminary

Informal

Informal

Light

Architecture Vision

Informal

Informal

Light

Core

Light

Core

Baseline

Business Architecture

Informal

Informal

Informal

Light

Core

Core

Target

Informal

Informal

Light

Core

Light

Core

Baseline

Application Architecture

Informal

Informal

Informal

Light

Core

Core

Target

Informal

Informal

Light

Light

Core

Core

Baseline

Data Architecture

Informal

Informal

Informal

Light

Core

Core

Target

Informal

Informal

Light

Light

Core

Core

Baseline

Technology Architecture

Informal

Informal

Informal

Light

Core Core

Target

Informal

Informal

Light

Light

Light

Core

Core

Opportunities and Solutions

Informal

Informal

Light

Light

Light

Core

Core

Migration Planning

Informal

Informal

Core

Core

Implementation Governance

Core

Core

Change Management

Core: primary focus activity for the iteration

Light: secondary focus activity for the iteration

Informal: potential activity for the iteration, not formally mentioned in the method

Applying Iteration to the ADM Iteration Considerations

Iteration 1 Iteration 2 Iteration n Iteration 1 Iteration n Iteration 1 Iteration n

TOGAF Phase

Preliminary

Light

Architecture Vision

Informal

Informal

Light

Core

Informal

Core

Baseline

Informal

Informal

Light

Business Architecture

Core

Light

Core

Target

Informal

Informal

Light

Informal

Core

Core

Baseline

Informal

Informal

Light

Application Architecture

Core

Light

Core

Target

Informal

Informal

Light

Core

Informal

Core

Baseline

Informal

Informal

Light

Data Architecture

Core

Light

Core

Target

Informal

Informal

Light

Informal

Core

Core

Baseline

Informal

Informal

Light

Technology Architecture

Core

Light

Core

Target

Informal

Informal

Light

Opportunities and Solutions

Light

Core

Core

Informal

Informal

Light

Light

Migration Planning

Light

Light

Core

Core

Informal

Informal

Light

Implementation Governance

Core

Core

Informal

Informal

Change Management

Core

Core

Core: primary focus activity for the iteration

Light: secondary focus activity for the iteration

Informal: potential activity for the iteration, not formally mentioned in the method

The suggested iteration cycles mapped to the TOGAF phases are described in the following table:

Iteration Cycle Iteration Purpose Description Iteration 1 Architecture Development (Baseline First)

Define the Baseline Architecture. This iteration comprises a pass through the Business Architecture, Information Systems Architecture, and Technology Architecture phases of the ADM, focusing on definition of the baseline.

Oppor tunities, solutions, and migration plans are also considered to drive out the focus for change and test feasibility.

### Tableau 1 (page 21)

Iteration Considerations Applying Iteration to the ADM

Iteration Cycle Iteration Purpose Description Iteration 2 Define the Target Architecture and gaps.

This iteration comprises a pass through the Business Architecture, Information Systems Architecture, and Technology Architecture phases of the ADM, focusing on definition of the target and analyzing gaps against the baseline.

Oppor tunities, solutions, and migration plans are also considered to test viability. Iteration n Refine baseline, target, and gaps. Subsequent Architecture Development iterations attempt to correct and refine the target to achieve an outcome that is beneficial, feasible, and viable. Iteration 1 Architecture Development (Target First)

Define the Target Architecture. This iteration comprises a pass through the Business Architecture, Information Systems Architecture, and Technology Architecture phases of the ADM, focusing on definition of the target.

Oppor tunities, solutions, and migration plans are also considered to drive out the focus for change and test feasibility. Iteration 2 Define the Baseline Architecture and gaps.

This iteration comprises a pass through the Business Architecture, Information Systems Architecture, and Technology Architecture phases of the ADM, focusing on definition of the baseline and analyzing gaps against the target.

Oppor tunities, solutions, and migration plans are also considered to test viability. Iteration n Refine baseline, target, and gaps. Subsequent Architecture Development iterations attempt to correct and refine the target to achieve an outcome that is beneficial, feasible, and viable.

### Tableau 1 (page 22)

## 2.6 Conclusions

Applying Iteration to the ADM Iteration Considerations

Iteration Cycle Iteration Purpose Description Iteration 1 Transition Planning Define and agree a set of improvement oppor tunities, aligned against a provisional Transition Architecture.

The initial iteration of Transition Planning seeks to gain buy-in to a por tfolio of solution oppor tunities in the Oppor tunities & Solutions phase of ADM.

This iteration also delivers a provisional Migration Plan. Iteration n Agree the Transition Architecture, refining the identified improvement oppor tunities to fit.

Subsequent iterations of Transition Planning seek to refine the Migration Plan, feeding back issues into the Oppor tunities & Solutions phase for refinement. Iteration 1 Architecture Governance Mobilize Architecture Governance and change management processes.

The initial Architecture Governance iteration establishes a process for governance of change and also puts in place the appropriate people, processes, and technology to support managed access to and change of the defined architecture. Iteration n Carr y out Architecture Governance and change control.

Subsequent iterations of the Architecture Governance cycle focus on periodic reviews of change initiatives to resolve issues and ensure compliance. Results of a Change Request may trigger another phase to be revisited; for example, feeding back a new requirement to the Preliminary Phase to improve the Architecture Capability, or a new requirement for the architecture into the Architecture Development phases.

#### 2.6 Conclusions

All of these techniques are valid applications of the ADM. Combined together, they represent how the ADM can be used in practice. The ADM should always be used in an iterative process. How this process is exercised is dependent upon organizational factors. Par ticular factors for consideration include:

- The formality and nature of established process checkpoints within the organization

Does the organization mandate that certain groups of activities are carried out between

### Tableau 1 (page 23)

Conclusions Applying Iteration to the ADM

checkpoints? Does the organization mandate that certain activities must be finalized before other activities can be carried out?

- The level of stakeholder involvement expected within the process

Are stakeholders expecting to be closely involved within the development of a solution, or are they expecting to see a complete set of deliverables for review and approval?

- The number of teams involved and the relationships between different teams

Is the entire architecture being developed by a specific team, or is there a hierarchy of teams with governance relationships between them?

- The maturity of the solution area and the expected amount of rework and refinement
required to arrive at an acceptable solution

Can the solution be achieved in a single pass, or does it require extensive proof-of-concept and prototyping wor k to evolve a suitable outcome?

- Attitude to risk

Does the organizational culture react negatively to partially complete work products being circulated? Does the organizational culture require solutions to be proved in a trial environment before they can be implemented formainstream application?

- The class of engagement

What is the context for development of the Enterprise Architecture?
