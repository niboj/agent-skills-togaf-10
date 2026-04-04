# 10 Architecture Alternatives and Trade-Offs

## Sommaire

- [10 Architecture Alternatives and Trade-Offs](#10-architecture-alternatives-and-trade-offs)
- [10.1 Concept](#10.1-concept)
- [10.2 Method](#10.2-method)
- [10.2.1 Criteria](#10.2.1-criteria)
- [10.2.2 Identify Alternatives](#10.2.2-identify-alternatives)
- [10.2.3 Choose from Alternatives and Define in Detail](#10.2.3-choose-from-alternatives-and-define-in-detail)

This chapter describes a technique to identify alternative Target Architectures and perform trade-offs between the alternatives.

#### 10.1 Concept

There is often more than one possible Target Architecture that would conform to the Architecture Vision, Architecture Principles, and Requirements. It is important to identify alternative Target Architectures and build understanding of different possibilities and identify trade-offs between the alter natives. Creating an architecture normally requires trade-offs among competing forces. Presenting different alternatives and trade-offs to stakeholders helps architects to extract hidden agendas, principles, and requirements that could impact the final Target Architecture.

#### 10.2 Method

It is most common that a single alternative does not exist that will meet all stakeholders’ concerns. The TOGAF Standard supports a technique to investigate different alternatives and to discuss these with the stakeholders. Commonly, alter natives are defined per domain. This is done to simplify the analysis of the different alternatives. Of course, the alternatives per domain can be merged into on overall analysis of the alternatives for the whole architecture.

Method Architecture Alternatives and Trade-Offs

Alternatives

Select

Selected Alternative

The first part of the method uses the vision, principles, requirements, and other information to select sets of criteria fitting for different alternatives.

This second part of the method defines alternatives based on the criteria and builds understanding of each.

The third part of this method will either select one of the alternatives, or else combine features from more than one, to create the proposed alternative. Perform the following activities in just enough detail to support that decision. The method can be used for any phase at any level of an architecture.

10.2.1 Criteria

The criteria are used for the different alternatives and are derived from many different inputs to the architecture. Consider the influence of architecture principles, requirements, vision, and stakeholder concerns.

Each alternative will have distinct advantages or disadvantages that will need to be discussed and agreed with stakeholders. Additional viewpoints and views may be needed to allow stakeholders to explore the alternatives and understand any dependencies, risks, and uncer tainties.

Architecture Alternatives and Trade-Offs Method

Typical examples of alternative types (based on criteria) include:

- Flexible alternative

- Time and cost of realizing the alternative, including any transitions and plateaus ("islands
of stability")

- Time period over which estimated benefits of the alternative will be achieved

- Adherence to architecture styles or guidelines

- Solution deliver y method (e.g., re-use, dev elop, buy)

- Minimal impact on business capabilities during implementation of the alternative

- Minimized risk associated with the alternative and any mitigating actions needed

- etc., . . .

10.2.2 Identify Alternatives

Identify a set of possible alternatives using the Architecture Vision, Principles, and Requirements.

For each alternative:

1. Define the overview criteria for the alternative

Use the Architecture Vision, Principles, and Requirements to define the criteria for the alter native. The criteria can be applied at different abstraction levels and ADM phases to identify different architecture alternatives.

2. Describe the architecture for the alternative

Create a set of necessary architecture views to reach a proper understanding of the impact of the alternative. Add any other needed information. Do not go into too much detail. It is important, however, to carr y out a good impact assessment and identify inter- dependencies between alternatives and the existent landscape and have a complete picture of the implications of the alternative implementation.

3. Estimate gaps between the baseline and this alternative

Based on current understanding of the baseline state, outline the gaps that exist between the baseline and this alternative. If the baseline has not yet been defined, this gap analysis will be informal. More detail on how to do gap analysis appears in Chapter 5.

4. Understand the impacts and trade-offs of the alternative across the Architecture Landscape:

- Identify the impact that the alternative will have on any existing architectures, and on
any Transition Architecture within the Architecture Landscape

- Identify the impact the alternative
will have on any running or planned implementation projects

- Identify constraints imposed on this alternative by any running or planned
implementation projects

Method Architecture Alternatives and Trade-Offs

- Identify impacts on architecture in other ADM phases in this architecture project

- Identify Architecture Requirements/Change Requests from this architecture that will
constrain other architectures

- Identify the final value delivered by the alternative, to what extent it covers the gap
to reach the future state, and the purpose of the iteration

10.2.3 Choose from Alternatives and Define in Detail

This step draws on the alternatives to select or define an alternate alternative. Use trade-off analysis to resolve conflicts between alternatives:

1. Understand the strengths and weaknesses of each alternative

2. Compare the alternatives based on how well they align with the defined criteria

3. Select the most suitable alternative or combine features from more than one of the alter natives, to define an alternate alternative in collaboration with stakeholders

4. Assemble the alternative:

- Finalize the description of the alternative

- Ensure that all the architecture viewpoints identified have been wor ked through for
the alternative

- Ensure that the alternative is defined in enough detail to support decision-making

5. Resolve impacts across the Architecture Landscape

6. Conduct formal stakeholder review to determine alter native decision and funding

The impact analysis of the alternatives was done in just enough detail to choose between them.

Index

ABB...............................................................................................................39 application principles examples...................................................................................................16 architecture alternatives................................................................................73 Architecture Continuum................................................................................42 architecture pattern.................................................................................39, 41 content......................................................................................................40 Architecture Principles....................................................................................3 character istics.............................................................................................4 components.................................................................................................4 cr iter ia.........................................................................................................5 architecture view.....................................................................................22, 42 architecture viewpoint...................................................................................22 BTEP.......................................................................................................59-60 Readiness Rating Scheme........................................................................64 Business Continuity Plan..............................................................................70 business principles examples.....................................................................................................7 Business Transformation Readiness Assessment........................................59 concern.........................................................................................................22 COTS............................................................................................................16 data principles examples...................................................................................................11 Degrees of Interoperability............................................................................56 design pattern...............................................................................................41 enterprise operating model...........................................................................55 enterprise principles.......................................................................................3 gap analysis..................................................................................................45 GOTS............................................................................................................16 governance...................................................................................................70 Hillside Group...............................................................................................42 idiom.............................................................................................................42 initial risk assessment...................................................................................68 interoperability categor ies..................................................................................................53 refining......................................................................................................55 requirements.............................................................................................53 Java..............................................................................................................16 matur ity model..............................................................................................62 Migration Planning........................................................................................66 patter n resources..........................................................................................42 patter ns home page......................................................................................42 patter ns-discussion FA Q...............................................................................42 readiness factors...........................................................................................60

Index

readiness planning........................................................................................66 residual risk assessment..............................................................................70 risk assessment............................................................................................68 risk classification...........................................................................................68 risk identification...........................................................................................68 risk management..........................................................................................67 best practice..............................................................................................69 Risk Management Plan.................................................................................68 risk monitoring..............................................................................................70 SANS Institute..............................................................................................11 SBB...............................................................................................................39 SMART.........................................................................................................55 stakeholder...................................................................................................22 stakeholder management.............................................................................21 process steps............................................................................................22 steward.........................................................................................................13 technology principles examples...................................................................................................17 transformation readiness assessment..........................................................60 TRM..............................................................................................................46 tr ustee...........................................................................................................13

## 10.1 Concept

This chapter describes a technique to identify alternative Target Architectures and perform trade-offs between the alternatives.

#### 10.1 Concept

There is often more than one possible Target Architecture that would conform to the Architecture Vision, Architecture Principles, and Requirements. It is important to identify alternative Target Architectures and build understanding of different possibilities and identify trade-offs between the alter natives. Creating an architecture normally requires trade-offs among competing forces. Presenting different alternatives and trade-offs to stakeholders helps architects to extract hidden agendas, principles, and requirements that could impact the final Target Architecture.

#### 10.2 Method

It is most common that a single alternative does not exist that will meet all stakeholders’ concerns. The TOGAF Standard supports a technique to investigate different alternatives and to discuss these with the stakeholders. Commonly, alter natives are defined per domain. This is done to simplify the analysis of the different alternatives. Of course, the alternatives per domain can be merged into on overall analysis of the alternatives for the whole architecture.

Method Architecture Alternatives and Trade-Offs

Alternatives

Select

Selected Alternative

The first part of the method uses the vision, principles, requirements, and other information to select sets of criteria fitting for different alternatives.

This second part of the method defines alternatives based on the criteria and builds understanding of each.

The third part of this method will either select one of the alternatives, or else combine features from more than one, to create the proposed alternative. Perform the following activities in just enough detail to support that decision. The method can be used for any phase at any level of an architecture.

10.2.1 Criteria

The criteria are used for the different alternatives and are derived from many different inputs to the architecture. Consider the influence of architecture principles, requirements, vision, and stakeholder concerns.

Each alternative will have distinct advantages or disadvantages that will need to be discussed and agreed with stakeholders. Additional viewpoints and views may be needed to allow stakeholders to explore the alternatives and understand any dependencies, risks, and uncer tainties.

Architecture Alternatives and Trade-Offs Method

Typical examples of alternative types (based on criteria) include:

- Flexible alternative

- Time and cost of realizing the alternative, including any transitions and plateaus ("islands
of stability")

- Time period over which estimated benefits of the alternative will be achieved

- Adherence to architecture styles or guidelines

- Solution deliver y method (e.g., re-use, dev elop, buy)

- Minimal impact on business capabilities during implementation of the alternative

- Minimized risk associated with the alternative and any mitigating actions needed

- etc., . . .

10.2.2 Identify Alternatives

Identify a set of possible alternatives using the Architecture Vision, Principles, and Requirements.

For each alternative:

1. Define the overview criteria for the alternative

Use the Architecture Vision, Principles, and Requirements to define the criteria for the alter native. The criteria can be applied at different abstraction levels and ADM phases to identify different architecture alternatives.

2. Describe the architecture for the alternative

Create a set of necessary architecture views to reach a proper understanding of the impact of the alternative. Add any other needed information. Do not go into too much detail. It is important, however, to carr y out a good impact assessment and identify inter- dependencies between alternatives and the existent landscape and have a complete picture of the implications of the alternative implementation.

3. Estimate gaps between the baseline and this alternative

Based on current understanding of the baseline state, outline the gaps that exist between the baseline and this alternative. If the baseline has not yet been defined, this gap analysis will be informal. More detail on how to do gap analysis appears in Chapter 5.

4. Understand the impacts and trade-offs of the alternative across the Architecture Landscape:

- Identify the impact that the alternative will have on any existing architectures, and on
any Transition Architecture within the Architecture Landscape

- Identify the impact the alternative
will have on any running or planned implementation projects

- Identify constraints imposed on this alternative by any running or planned
implementation projects

Method Architecture Alternatives and Trade-Offs

- Identify impacts on architecture in other ADM phases in this architecture project

- Identify Architecture Requirements/Change Requests from this architecture that will
constrain other architectures

- Identify the final value delivered by the alternative, to what extent it covers the gap
to reach the future state, and the purpose of the iteration

10.2.3 Choose from Alternatives and Define in Detail

This step draws on the alternatives to select or define an alternate alternative. Use trade-off analysis to resolve conflicts between alternatives:

1. Understand the strengths and weaknesses of each alternative

2. Compare the alternatives based on how well they align with the defined criteria

3. Select the most suitable alternative or combine features from more than one of the alter natives, to define an alternate alternative in collaboration with stakeholders

4. Assemble the alternative:

- Finalize the description of the alternative

- Ensure that all the architecture viewpoints identified have been wor ked through for
the alternative

- Ensure that the alternative is defined in enough detail to support decision-making

5. Resolve impacts across the Architecture Landscape

6. Conduct formal stakeholder review to determine alter native decision and funding

The impact analysis of the alternatives was done in just enough detail to choose between them.

Index

ABB...............................................................................................................39 application principles examples...................................................................................................16 architecture alternatives................................................................................73 Architecture Continuum................................................................................42 architecture pattern.................................................................................39, 41 content......................................................................................................40 Architecture Principles....................................................................................3 character istics.............................................................................................4 components.................................................................................................4 cr iter ia.........................................................................................................5 architecture view.....................................................................................22, 42 architecture viewpoint...................................................................................22 BTEP.......................................................................................................59-60 Readiness Rating Scheme........................................................................64 Business Continuity Plan..............................................................................70 business principles examples.....................................................................................................7 Business Transformation Readiness Assessment........................................59 concern.........................................................................................................22 COTS............................................................................................................16 data principles examples...................................................................................................11 Degrees of Interoperability............................................................................56 design pattern...............................................................................................41 enterprise operating model...........................................................................55 enterprise principles.......................................................................................3 gap analysis..................................................................................................45 GOTS............................................................................................................16 governance...................................................................................................70 Hillside Group...............................................................................................42 idiom.............................................................................................................42 initial risk assessment...................................................................................68 interoperability categor ies..................................................................................................53 refining......................................................................................................55 requirements.............................................................................................53 Java..............................................................................................................16 matur ity model..............................................................................................62 Migration Planning........................................................................................66 patter n resources..........................................................................................42 patter ns home page......................................................................................42 patter ns-discussion FA Q...............................................................................42 readiness factors...........................................................................................60

Index

readiness planning........................................................................................66 residual risk assessment..............................................................................70 risk assessment............................................................................................68 risk classification...........................................................................................68 risk identification...........................................................................................68 risk management..........................................................................................67 best practice..............................................................................................69 Risk Management Plan.................................................................................68 risk monitoring..............................................................................................70 SANS Institute..............................................................................................11 SBB...............................................................................................................39 SMART.........................................................................................................55 stakeholder...................................................................................................22 stakeholder management.............................................................................21 process steps............................................................................................22 steward.........................................................................................................13 technology principles examples...................................................................................................17 transformation readiness assessment..........................................................60 TRM..............................................................................................................46 tr ustee...........................................................................................................13

## 10.2 Method

This chapter describes a technique to identify alternative Target Architectures and perform trade-offs between the alternatives.

#### 10.1 Concept

There is often more than one possible Target Architecture that would conform to the Architecture Vision, Architecture Principles, and Requirements. It is important to identify alternative Target Architectures and build understanding of different possibilities and identify trade-offs between the alter natives. Creating an architecture normally requires trade-offs among competing forces. Presenting different alternatives and trade-offs to stakeholders helps architects to extract hidden agendas, principles, and requirements that could impact the final Target Architecture.

#### 10.2 Method

It is most common that a single alternative does not exist that will meet all stakeholders’ concerns. The TOGAF Standard supports a technique to investigate different alternatives and to discuss these with the stakeholders. Commonly, alter natives are defined per domain. This is done to simplify the analysis of the different alternatives. Of course, the alternatives per domain can be merged into on overall analysis of the alternatives for the whole architecture.

Method Architecture Alternatives and Trade-Offs

Alternatives

Select

Selected Alternative

The first part of the method uses the vision, principles, requirements, and other information to select sets of criteria fitting for different alternatives.

This second part of the method defines alternatives based on the criteria and builds understanding of each.

The third part of this method will either select one of the alternatives, or else combine features from more than one, to create the proposed alternative. Perform the following activities in just enough detail to support that decision. The method can be used for any phase at any level of an architecture.

10.2.1 Criteria

The criteria are used for the different alternatives and are derived from many different inputs to the architecture. Consider the influence of architecture principles, requirements, vision, and stakeholder concerns.

Each alternative will have distinct advantages or disadvantages that will need to be discussed and agreed with stakeholders. Additional viewpoints and views may be needed to allow stakeholders to explore the alternatives and understand any dependencies, risks, and uncer tainties.

Architecture Alternatives and Trade-Offs Method

Typical examples of alternative types (based on criteria) include:

- Flexible alternative

- Time and cost of realizing the alternative, including any transitions and plateaus ("islands
of stability")

- Time period over which estimated benefits of the alternative will be achieved

- Adherence to architecture styles or guidelines

- Solution deliver y method (e.g., re-use, dev elop, buy)

- Minimal impact on business capabilities during implementation of the alternative

- Minimized risk associated with the alternative and any mitigating actions needed

- etc., . . .

10.2.2 Identify Alternatives

Identify a set of possible alternatives using the Architecture Vision, Principles, and Requirements.

For each alternative:

1. Define the overview criteria for the alternative

Use the Architecture Vision, Principles, and Requirements to define the criteria for the alter native. The criteria can be applied at different abstraction levels and ADM phases to identify different architecture alternatives.

2. Describe the architecture for the alternative

Create a set of necessary architecture views to reach a proper understanding of the impact of the alternative. Add any other needed information. Do not go into too much detail. It is important, however, to carr y out a good impact assessment and identify inter- dependencies between alternatives and the existent landscape and have a complete picture of the implications of the alternative implementation.

3. Estimate gaps between the baseline and this alternative

Based on current understanding of the baseline state, outline the gaps that exist between the baseline and this alternative. If the baseline has not yet been defined, this gap analysis will be informal. More detail on how to do gap analysis appears in Chapter 5.

4. Understand the impacts and trade-offs of the alternative across the Architecture Landscape:

- Identify the impact that the alternative will have on any existing architectures, and on
any Transition Architecture within the Architecture Landscape

- Identify the impact the alternative
will have on any running or planned implementation projects

- Identify constraints imposed on this alternative by any running or planned
implementation projects

Method Architecture Alternatives and Trade-Offs

- Identify impacts on architecture in other ADM phases in this architecture project

- Identify Architecture Requirements/Change Requests from this architecture that will
constrain other architectures

- Identify the final value delivered by the alternative, to what extent it covers the gap
to reach the future state, and the purpose of the iteration

10.2.3 Choose from Alternatives and Define in Detail

This step draws on the alternatives to select or define an alternate alternative. Use trade-off analysis to resolve conflicts between alternatives:

1. Understand the strengths and weaknesses of each alternative

2. Compare the alternatives based on how well they align with the defined criteria

3. Select the most suitable alternative or combine features from more than one of the alter natives, to define an alternate alternative in collaboration with stakeholders

4. Assemble the alternative:

- Finalize the description of the alternative

- Ensure that all the architecture viewpoints identified have been wor ked through for
the alternative

- Ensure that the alternative is defined in enough detail to support decision-making

5. Resolve impacts across the Architecture Landscape

6. Conduct formal stakeholder review to determine alter native decision and funding

The impact analysis of the alternatives was done in just enough detail to choose between them.

Index

ABB...............................................................................................................39 application principles examples...................................................................................................16 architecture alternatives................................................................................73 Architecture Continuum................................................................................42 architecture pattern.................................................................................39, 41 content......................................................................................................40 Architecture Principles....................................................................................3 character istics.............................................................................................4 components.................................................................................................4 cr iter ia.........................................................................................................5 architecture view.....................................................................................22, 42 architecture viewpoint...................................................................................22 BTEP.......................................................................................................59-60 Readiness Rating Scheme........................................................................64 Business Continuity Plan..............................................................................70 business principles examples.....................................................................................................7 Business Transformation Readiness Assessment........................................59 concern.........................................................................................................22 COTS............................................................................................................16 data principles examples...................................................................................................11 Degrees of Interoperability............................................................................56 design pattern...............................................................................................41 enterprise operating model...........................................................................55 enterprise principles.......................................................................................3 gap analysis..................................................................................................45 GOTS............................................................................................................16 governance...................................................................................................70 Hillside Group...............................................................................................42 idiom.............................................................................................................42 initial risk assessment...................................................................................68 interoperability categor ies..................................................................................................53 refining......................................................................................................55 requirements.............................................................................................53 Java..............................................................................................................16 matur ity model..............................................................................................62 Migration Planning........................................................................................66 patter n resources..........................................................................................42 patter ns home page......................................................................................42 patter ns-discussion FA Q...............................................................................42 readiness factors...........................................................................................60

Index

readiness planning........................................................................................66 residual risk assessment..............................................................................70 risk assessment............................................................................................68 risk classification...........................................................................................68 risk identification...........................................................................................68 risk management..........................................................................................67 best practice..............................................................................................69 Risk Management Plan.................................................................................68 risk monitoring..............................................................................................70 SANS Institute..............................................................................................11 SBB...............................................................................................................39 SMART.........................................................................................................55 stakeholder...................................................................................................22 stakeholder management.............................................................................21 process steps............................................................................................22 steward.........................................................................................................13 technology principles examples...................................................................................................17 transformation readiness assessment..........................................................60 TRM..............................................................................................................46 tr ustee...........................................................................................................13

## 10.2.1 Criteria

Method Architecture Alternatives and Trade-Offs

Alternatives

Select

Selected Alternative

The first part of the method uses the vision, principles, requirements, and other information to select sets of criteria fitting for different alternatives.

This second part of the method defines alternatives based on the criteria and builds understanding of each.

The third part of this method will either select one of the alternatives, or else combine features from more than one, to create the proposed alternative. Perform the following activities in just enough detail to support that decision. The method can be used for any phase at any level of an architecture.

10.2.1 Criteria

The criteria are used for the different alternatives and are derived from many different inputs to the architecture. Consider the influence of architecture principles, requirements, vision, and stakeholder concerns.

Each alternative will have distinct advantages or disadvantages that will need to be discussed and agreed with stakeholders. Additional viewpoints and views may be needed to allow stakeholders to explore the alternatives and understand any dependencies, risks, and uncer tainties.

## 10.2.2 Identify Alternatives

Architecture Alternatives and Trade-Offs Method

Typical examples of alternative types (based on criteria) include:

- Flexible alternative

- Time and cost of realizing the alternative, including any transitions and plateaus ("islands
of stability")

- Time period over which estimated benefits of the alternative will be achieved

- Adherence to architecture styles or guidelines

- Solution deliver y method (e.g., re-use, dev elop, buy)

- Minimal impact on business capabilities during implementation of the alternative

- Minimized risk associated with the alternative and any mitigating actions needed

- etc., . . .

10.2.2 Identify Alternatives

Identify a set of possible alternatives using the Architecture Vision, Principles, and Requirements.

For each alternative:

1. Define the overview criteria for the alternative

Use the Architecture Vision, Principles, and Requirements to define the criteria for the alter native. The criteria can be applied at different abstraction levels and ADM phases to identify different architecture alternatives.

2. Describe the architecture for the alternative

Create a set of necessary architecture views to reach a proper understanding of the impact of the alternative. Add any other needed information. Do not go into too much detail. It is important, however, to carr y out a good impact assessment and identify inter- dependencies between alternatives and the existent landscape and have a complete picture of the implications of the alternative implementation.

3. Estimate gaps between the baseline and this alternative

Based on current understanding of the baseline state, outline the gaps that exist between the baseline and this alternative. If the baseline has not yet been defined, this gap analysis will be informal. More detail on how to do gap analysis appears in Chapter 5.

4. Understand the impacts and trade-offs of the alternative across the Architecture Landscape:

- Identify the impact that the alternative will have on any existing architectures, and on
any Transition Architecture within the Architecture Landscape

- Identify the impact the alternative
will have on any running or planned implementation projects

- Identify constraints imposed on this alternative by any running or planned
implementation projects

## 10.2.3 Choose from Alternatives and Define in Detail

Method Architecture Alternatives and Trade-Offs

- Identify impacts on architecture in other ADM phases in this architecture project

- Identify Architecture Requirements/Change Requests from this architecture that will
constrain other architectures

- Identify the final value delivered by the alternative, to what extent it covers the gap
to reach the future state, and the purpose of the iteration

10.2.3 Choose from Alternatives and Define in Detail

This step draws on the alternatives to select or define an alternate alternative. Use trade-off analysis to resolve conflicts between alternatives:

1. Understand the strengths and weaknesses of each alternative

2. Compare the alternatives based on how well they align with the defined criteria

3. Select the most suitable alternative or combine features from more than one of the alter natives, to define an alternate alternative in collaboration with stakeholders

4. Assemble the alternative:

- Finalize the description of the alternative

- Ensure that all the architecture viewpoints identified have been wor ked through for
the alternative

- Ensure that the alternative is defined in enough detail to support decision-making

5. Resolve impacts across the Architecture Landscape

6. Conduct formal stakeholder review to determine alter native decision and funding

The impact analysis of the alternatives was done in just enough detail to choose between them.

Index

ABB...............................................................................................................39 application principles examples...................................................................................................16 architecture alternatives................................................................................73 Architecture Continuum................................................................................42 architecture pattern.................................................................................39, 41 content......................................................................................................40 Architecture Principles....................................................................................3 character istics.............................................................................................4 components.................................................................................................4 cr iter ia.........................................................................................................5 architecture view.....................................................................................22, 42 architecture viewpoint...................................................................................22 BTEP.......................................................................................................59-60 Readiness Rating Scheme........................................................................64 Business Continuity Plan..............................................................................70 business principles examples.....................................................................................................7 Business Transformation Readiness Assessment........................................59 concern.........................................................................................................22 COTS............................................................................................................16 data principles examples...................................................................................................11 Degrees of Interoperability............................................................................56 design pattern...............................................................................................41 enterprise operating model...........................................................................55 enterprise principles.......................................................................................3 gap analysis..................................................................................................45 GOTS............................................................................................................16 governance...................................................................................................70 Hillside Group...............................................................................................42 idiom.............................................................................................................42 initial risk assessment...................................................................................68 interoperability categor ies..................................................................................................53 refining......................................................................................................55 requirements.............................................................................................53 Java..............................................................................................................16 matur ity model..............................................................................................62 Migration Planning........................................................................................66 patter n resources..........................................................................................42 patter ns home page......................................................................................42 patter ns-discussion FA Q...............................................................................42 readiness factors...........................................................................................60

Index

readiness planning........................................................................................66 residual risk assessment..............................................................................70 risk assessment............................................................................................68 risk classification...........................................................................................68 risk identification...........................................................................................68 risk management..........................................................................................67 best practice..............................................................................................69 Risk Management Plan.................................................................................68 risk monitoring..............................................................................................70 SANS Institute..............................................................................................11 SBB...............................................................................................................39 SMART.........................................................................................................55 stakeholder...................................................................................................22 stakeholder management.............................................................................21 process steps............................................................................................22 steward.........................................................................................................13 technology principles examples...................................................................................................17 transformation readiness assessment..........................................................60 TRM..............................................................................................................46 tr ustee...........................................................................................................13
