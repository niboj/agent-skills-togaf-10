# 3 Architectural Artifacts

## Sommaire

- [3 Architectural Artifacts](#3-architectural-artifacts)
- [3.1 Basic Concepts](#3.1-basic-concepts)
- [3.1.1 Simple Example of an Architecture Viewpoint and Architecture View](#3.1.1-simple-example-of-an-architecture-viewpoint-and-architecture-view)
- [3.2 Developing Architecture Views in the ADM](#3.2-developing-architecture-views-in-the-adm)
- [3.2.1 General Guidelines](#3.2.1-general-guidelines)
- [3.2.2 Architecture View Creation Process](#3.2.2-architecture-view-creation-process)
- [3.3 Views, Tools, and Languages](#3.3-views-tools-and-languages)
- [3.3.1 Overview](#3.3.1-overview)
- [3.4 Architecture Views and Architecture Viewpoints](#3.4-architecture-views-and-architecture-viewpoints)
- [3.4.1 Example of Architecture Views and Architecture Viewpoints](#3.4.1-example-of-architecture-views-and-architecture-viewpoints)
- [3.4.2 Architecture Views and Architecture Viewpoints in Enterprise Architecture](#3.4.2-architecture-views-and-architecture-viewpoints-in-enterprise-architecture)
- [3.4.3 Need for a Common Language and Interoperable Tools for Architecture Description](#3.4.3-need-for-a-common-language-and-interoperable-tools-for-architecture-description)
- [3.5 Conclusions](#3.5-conclusions)
- [3.6 Architectural Artifacts by ADM Phase](#3.6-architectural-artifacts-by-adm-phase)
- [3.6.1 Preliminary Phase](#3.6.1-preliminary-phase)
- [3.6.2 Phase A: Architecture Vision](#3.6.2-phase-a-architecture-vision)
- [3.6.3 Phase B: Business Architecture](#3.6.3-phase-b-business-architecture)
- [3.6.4 Phase C: Data Architecture](#3.6.4-phase-c-data-architecture)
- [3.6.5 Phase C: Application Architecture](#3.6.5-phase-c-application-architecture)
- [3.6.6 Phase D: Technology Architecture](#3.6.6-phase-d-technology-architecture)
- [3.6.7 Phase E: Opportunities and Solutions](#3.6.7-phase-e-opportunities-and-solutions)
- [3.6.8 Requirements Management](#3.6.8-requirements-management)

This chapter discusses the concepts surrounding architecture artifacts and then describes the artifacts that are recommended to be created for each phase within the ADM.

#### 3.1 Basic Concepts

Architectural artifacts are created in order to describe a system, solution, or state of the enterprise. The concepts discussed in this section have been adapted from more formal definitions contained in ISO/IEC/IEEE 42010: 2011 and ISO/IEC/IEEE 15288: 2015. They are illustrated in Figure 3-1.

The "environment" of a system is the context determining the setting and circumstances of all influences upon a system. The environment of a system includes developmental, technological, business, operational, organizational, political, economic, legal, regulatory, ecological, and social influences.

A "system" is a combination of interacting elements organized to achieve one or more stated purposes.

The "architecture" of a system is the fundamental concepts or properties of a system in its environment embodied in its elements, relationships, and in the principles of its design and evolution.

An "Architecture Description" is a work product used to express an architecture; a collection of architecture views and models that together document the architecture.

"Stakeholders" are individuals, teams, organizations, or classes thereof, having an interest in a system.

"Concerns" are interests in a system relevant to one or more of its stakeholders. Concerns may pertain to any aspect of the system’s functioning, development, or operation, including considerations such as performance, reliability, security, distribution, and evolvability and may determine the acceptability of the system.

An "architecture view" is a representation of a system from the perspective of a related set of concerns. It consists of one or more architecture models of the system.

An "Architecture Model" is a representation of a subject of interest. A model provides a smaller scale, simplified, and/or abstract representation of the subject matter.

In capturing or representing the design of a system architecture, the architect will typically create one or more architecture models, possibly using different tools. An architecture view will comprise selected parts of one or more models, chosen so as to demonstrate to a particular stakeholder or group of stakeholders that their concerns are being adequately addressed in the design of the system architecture.

exhibits

Architecture

expresses

has interests in

1..*

Architecture Description

identifies

Stakeholder

1..*

1..*

has

1..*

1..*

Concern

1..*

1..*

frames

1..*

1..*

1..*

1..*

Architecture Viewpoint

Architecture View

governs

1..* 1..*

1..*

1..*

Architecture Model

governs

Model Kind

1..*

An "architecture viewpoint" is a specification of the conventions for a particular kind of architecture view. It can also be called the definition or schema for that kind of architecture view. It establishes the conventions for constructing, interpreting, and using an architecture view to address a specific concern (or set of concerns) about a system-of-interest.

A "Model Kind" establishes conventions for a type of modeling.

An architecture viewpoint references one or more model kinds; an architecture view incorporates one or more models.

A "viewpoint librar y" is a collection of the specifications of architecture viewpoints contained in the Reference Library portion of the Architecture Repository.

- An architecture view is what you see; an architecture viewpoint is where you are looking
from — the vantage point or perspective that determines what you see

- Architecture viewpoints are generic, and can be stored in librar ies for re-use; an
architecture view is always specific to the architecture for which it is created

- Every architecture view has an associated architecture viewpoint that describes it, at least
implicitly

ISO/IEC/IEEE 42010: 2011 encourages architects to define architecture viewpoints explicitly. Making this distinction between the content and schema of a view may seem at first to be an unnecessary overhead, but it provides a mechanism for re-using architecture viewpoints across different architectures.

In summary, then, architecture views are representations of the overall architecture in terms meaningful to stakeholders. They enable the architecture to be communicated to and understood by the stakeholders, so they can verify that the system will address their concerns.

Concerns are often related to requirements. A concern can be a general requirement type, such as availability. It may lead to the definition of several particular requirements. It may be an interest related to some goal of a stakeholder. Identifying concerns helps ensure stakeholders’ interests are addressed and requirements are identified. Associating concerns with general artifact types helps architects to select and develop particular artifacts for presentation to stakeholders.

##### 3.1.1 Simple Example of an Architecture Viewpoint and Architecture View

For many architectures, a useful architecture viewpoint is that of business domains, which can be illustrated by an example from The Open Group itself.

The architecture viewpoint is specified as follows:

Architecture Viewpoint Element Description Stakeholders Management Board, Chief Executive Officer Concerns Show the top-level relationships between US/UK geographical sites and business functions. Modeling technique Nested boxes diagram. Outer boxes = locations; inner boxes = business functions. Semantics of nesting = functions performed in the locations.

The corresponding architecture view of The Open Group (in 2017) is shown in Figure 3-2.

| Architecture Viewpoint Element | Description | | --- | --- | | Stakeholders | Management Board, Chief Executive Officer | | Concerns | Show the top-level relationships between US/UK geographical sites and business functions. | | Modeling technique | Nested boxes diagram. Outer boxes = locations; inner boxes = business functions. Semantics of nesting = functions performed in the locations. |

#### 3.2 Developing Architecture Views in the ADM

##### 3.2.1 General Guidelines

The choice of which particular architecture views to develop is one of the key decisions that the architect has to make.

The architect has a responsibility for ensuring the completeness (fitness-for-purpose) of the architecture, in terms of adequately addressing all the pertinent concerns of its stakeholders; and the integrity of the architecture, in terms of connecting all the various views to each other, satisfactorily reconciling the conflicting concerns of different stakeholders, and showing the trade-offs made in so doing (as between security and performance, for example).

The choice has to be constrained by considerations of practicality, and by the principle of fitness- for-purpose (i.e., the architecture should be developed only to the point at which it is fit-for- purpose, and not reiterated ad infinitum as an academic exercise).

As explained in the TOGAF Standard — Architecture Development Method, the development of architecture views is an iterative process. The typical progression is from business to technology, using a technique such as business scenarios (see the TOGAF® Series Guide: Business

![Image extraite page 44](./images/image-004.jpeg)

Scenarios) to properly identify all pertinent concerns; and from high-level overview to lower-level detail, continually referring back to the concerns and requirements of the stakeholders throughout the process.

Moreover, each of these progressions has to be made for two distinct environments: the existing environment (referred to as the baseline in the ADM) and the target environment. The architect must develop pertinent architecture views of both the Baseline Architecture and the Target Architecture. This provides the context for the gap analysis at the end of Phases B, C, and D of the ADM, which establishes the elements of the Baseline Architecture to be carried forward and the elements to be added, removed, or replaced.

This whole process is explained in the TOGAF Standard — ADM Techniques.

##### 3.2.2 Architecture View Creation Process

As mentioned above, the TOGAF framework encourages but does not mandate the use of ISO/IEC/IEEE 42010: 2011. The following description therefore covers both the situation where ISO/IEC/IEEE 42010: 2011 has been adopted and where it has not.

ISO/IEC/IEEE 42010: 2011 itself does not require any specific process for developing architecture viewpoints or creating views from them. Where ISO/IEC/IEEE 42010: 2011 has been adopted and become well-established practice within an organization, it will often be possible to create the required views for a particular architecture by following these steps:

1. Refer to an existing librar y of architecture viewpoints

2. Select the appropriate architecture viewpoints (based on the stakeholders and concerns that need to be covered by views)

3. Generate views of the system by using the selected architecture viewpoints as templates

This approach can be expected to bring the following benefits:

- Less wor k for the architects (because the architecture viewpoints have already been
defined and therefore the views can be created faster)

- Better comprehensibility for stakeholders (because the architecture viewpoints are already
familiar)

- Greater confidence in the validity of the views (because their architecture viewpoints have
a known track record)

However, situations can always arise in which an architecture view is needed for which no appropriate architecture viewpoint has been predefined. This is also the situation, of course, when an organization has not yet incorporated ISO/IEC/IEEE 42010: 2011 into its architecture practice and established a librar y of architecture viewpoints.

In each case, the architect may choose to develop a new architecture viewpoint that will cover the outstanding need, and then generate an architecture view from it. (This is ISO/IEC/IEEE 42010: 2011 recommended practice.) Alternatively, a more pragmatic approach can be equally successful: the architect can create an ad hoc architecture view for a specific system and later consider whether a generalized form of the implicit architecture viewpoint should be defined explicitly and saved in a librar y, so that it can be re-used. (This is one way of establishing a librar y of architecture viewpoints initially.)

Whatever the context, the architect should be aware that every architecture view has an

architecture viewpoint, at least implicitly, and that defining the architecture viewpoint in a systematic way (as recommended by ISO/IEC/IEEE 42010: 2011) will help in assessing its effectiveness; i.e., does the architecture viewpoint cover the relevant stakeholder concerns?

#### 3.3 Views, Tools, and Languages

The need for architecture views, and the process of developing them following the ADM, is explained above. This section describes the relationships between architecture views, the tools used to develop and analyze them, and a standard language enabling interoperability between the tools.

##### 3.3.1 Overview

In order to achieve the goals of completeness and integrity in an architecture, architecture views are usually developed, visualized, communicated, and managed using a tool.

In the current state of the market, different tools normally have to be used to develop and analyze different views of the architecture. It is highly desirable that an Architecture Description be encoded in a standard language, to enable a standard approach to the description of architecture semantics and their re-use among different tools.

An architecture viewpoint is also normally developed, visualized, communicated, and managed using a tool, and it is also highly desirable that standard architecture viewpoints (i.e., templates or schemas) be developed, so that different tools that deal in the same views can interoperate, the fundamental elements of an architecture can be re-used, and the Architecture Description can be shared among tools.

Issues relating to the evaluation of tools for architecture wor k are discussed in detail in the TOGAF Standard — Architecture Development Method.

#### 3.4 Architecture Views and Architecture Viewpoints

##### 3.4.1 Example of Architecture Views and Architecture Viewpoints

To illustrate the concepts of architecture views and architecture viewpoints, consider the example of a ver y simple airpor t system with two different stakeholders: the pilot and the air traffic controller.

One architecture view can be developed from the architecture viewpoint of the pilot, which addresses the pilot’s concerns. Equally, another architecture view can be developed from the architecture viewpoint of the air traffic controller. Neither architecture view completely describes the system in its entirety, because the architecture viewpoint of each stakeholder constrains (and reduces) how each sees the overall system.

The architecture viewpoint of the pilot comprises some concerns that are not relevant to the controller, such as passengers and fuel, while the architecture viewpoint of the controller comprises some concerns not relevant to the pilot, such as other planes. There are also elements shared between the two architecture viewpoints, such as the communication model between the pilot and the controller, and the vital information about the plane itself.

An architecture viewpoint is a model (or description) of the information contained in a view. In

Architectural Artifacts Architecture Views and Architecture Viewpoints

our example, one architecture viewpoint is the description of how the pilot sees the system, and the other architecture viewpoint is how the controller sees the system.

Pilots describe the system from their perspective, using a model of their position and vector toward or away from the runway. All pilots use this model, and the model has a specific language that is used to capture information and populate the model.

Controllers describe the system differently, using a model of the airspace and the locations and vectors of aircraft within the airspace. Again, all controllers use a common language derived from the common model in order to capture and communicate information per tinent to their architecture viewpoint.

Fortunately, when controllers talk with pilots, they use a common communication language. (In other words, the models representing their individual architecture viewpoints partially intersect.) Part of this common language is about location and vectors of aircraft, and is essential to safety.

So, in essence, each architecture viewpoint is an abstract model of how all the stakeholders of a particular type — all pilots, or all controllers — view the airpor t system.

Tools exist to assist stakeholders, especially when they are interacting with complex models such as the model of an airspace, or the model of air flight.

The interface to the human user of a tool is typically close to the model and language associated with the architecture viewpoint. The unique tools of the pilot are fuel, altitude, speed, and location indicators. The main tool of the controller is radar. The common tool is a radio.

To summar ize from the above example, we can see that an architecture view can subset the system through the perspective of the stakeholder, such as the pilot versus the controller. This subset can be described by an abstract model called an architecture viewpoint, such as an air flight versus an air space model. This description of the architecture view is documented in a partially specialized language, such as "pilot-speak" versus "controller-speak". Tools are used to assist the stakeholders, and they interface with each other in terms of the language derived from the architecture viewpoint ("pilot-speak" versus’ "controller-speak").

When stakeholders use common tools, such as the radio contact between pilot and controller, a common language is essential.

##### 3.4.2 Architecture Views and Architecture Viewpoints in Enterprise Architecture

Now let us map this example to the Enterprise Architecture. Consider two stakeholders in a new small computing system: the users and the developers.

The users of the system have an architecture viewpoint that reflects their concerns when interacting with the system, and the developers of the system have a different architecture viewpoint. Architecture views that are developed to address either of the two architecture viewpoints are unlikely to exhaustively describe the whole system, because each perspective reduces how each sees the system.

The architecture viewpoint of the user is comprised of all the ways in which the user interacts with the system, not seeing any details such as applications or Database Management Systems (DBMS).

The architecture viewpoint of the developer is one of productivity and tools, and doesn’t include things such as actual live data and connections with consumers.

However, there are things that are shared, such as descriptions of the processes that are

Architecture Views and Architecture Viewpoints Architectural Artifacts

enabled by the system and/or communications protocols set up for users to communicate problems directly to development.

In this example, one architecture viewpoint is the description of how the user sees the system, and the other architecture viewpoint is how the developer sees the system. Users describe the system from their perspective, using a model of availability, response time, and access to information. All users of the system use this model, and the model has a specific language.

Developers describe the system differently than users, using a model of software connected to hardware distributed over a networ k, etc. However, there are many types of developers (database, security, etc.) of the system, and they do not have a common language derived from the model.

##### 3.4.3 Need for a Common Language and Interoperable Tools for Architecture
Description

Tools exist for both users and developers. Tools such as online help are there specifically for users, and attempt to use the language of the user. Many different tools exist for different types of developers, but they suffer from the lack of a common language that is required to bring the system together. It is difficult, if not impossible, in the current state of the tools market to have one tool interoperate with another tool.

Issues relating to the evaluation of tools for architecture wor k are discussed in detail in the TOGAF Standard — Architecture Development Method.

#### 3.5 Conclusions

This section attempts to deal with views in a structured manner, but this is by no means a complete treatise on views.

In general, the TOGAF framework embraces the concepts and definitions presented in ISO/IEC/IEEE 42010: 2011, specifically the concepts that help guide the development of an architecture view and make the architecture view actionable. These concepts can be summar ized as:

- Selecting a key stakeholder

- Understanding their concerns and generalizing/documenting those concerns

- Understanding how to model and deal with those concerns

#### 3.6 Architectural Artifacts by ADM Phase

Catalog, Matrix, and Diagram Concept

The Enterprise Metamodel is used as a technique to structure architectural information in an ordered way so that it can be processed to meet the stakeholder needs. The majority of architecture stakeholders do not actually need to know what the architecture metamodel is and are only concerned with specific issues, such as "what functionality does this application suppor t?", "which processes will be impacted by this project?", etc. In order to meet the needs of these stakeholders, the TOGAF concepts of building blocks, catalogs, matrices, and diagrams are used.

Building blocks are entities of a particular type within the metamodel (for example, a business service called "Purchase Order"). Building blocks carry metadata according to the metamodel, which supports query and analysis. For example, business services have a metadata attribute for owner, which allows a stakeholder to query all business services owned by a particular organization. Building blocks may also include dependent or contained entities as appropriate to the context of the architecture (for example, a business service called "Purchase Order" may implicitly include a number of processes, data entities, application components, etc.).

Catalogs are lists of building blocks of a specific type, or of related types, that are used for governance or reference purposes (for example, an organization chart, showing locations and actors). As with building blocks, catalogs carry metadata according to the metamodel, which suppor ts quer y and analysis.

Matr ices are grids that show relationships between two or more model entities. Matr ices are used to represent relationships that are list-based rather than graphical in their usage (for example, a CRUD matr ix showing which applications Create, Read, Update, and Delete a particular type of data is difficult to represent visually).

Diagrams are renderings of architectural content in a graphical format to allow stakeholders to retr ieve the required information. Diagrams can also be used as a technique for graphically populating architecture content or for checking the completeness of information that has been collected. The TOGAF Content Framework defines a set of architecture diagrams to be created (e.g., organization chart). Each of these diagrams may be created several times for an architecture with different style or content coverage to suit stakeholder concerns.

Building blocks, catalogs, matrices, and diagrams are all concepts that are well supported by leading Enterprise Architecture tools. In environments where tools are used to model the architecture, such tools typically support mechanisms to search, filter, and query the Architecture Repository.

On-demand querying of the Architecture Repository (such as the business service ownership example mentioned above) can be used to generate ad hoc catalogs, matrices, and diagrams of the architecture. As this type of query is by nature required to be flexible, it is therefore not restr icted or defined within the Enterprise Metamodel.

The interactions between metamodel, building blocks, diagrams, and stakeholders are shown in Metamodel.

Architectural Artifacts by ADM Phase Architectural Artifacts

![Image extraite page 50](./images/image-005.jpeg)

Architectural Artifacts Architectural Artifacts by ADM Phase

The recommended artifacts for production in each ADM phase are as follows.

3.6.1

The following describes catalogs, matrices, and diagrams that may be created within the Preliminary Phase, as descr ibed in the TOGAF Standard — Architecture Development Method.

Principles Catalog

The Principles catalog captures principles of the Business and Architecture Principles that descr ibe what a "good" solution or architecture should look like. Principles are used to evaluate and agree an outcome for architecture decision points. Principles are also used as a tool to assist in architectural governance of change initiatives.

The Principles catalog contains the following metamodel entities:

- Pr inciple

![Image extraite page 51](./images/image-006.png)

Architectural Artifacts by ADM Phase Architectural Artifacts

##### 3.6.2 Phase A: Architecture Vision

The following describes catalogs, matrices, and diagrams that may be created within Phase A (Architecture Vision) as described in the TOGAF Standard — Architecture Development Method.

Stakeholder Catalog

The purpose of the Stakeholder catalog is to identify the stakeholders for the architecture engagement, their influence over the engagement, and their key questions, issues, or concerns that must be addressed by the architecture framework.

Understanding stakeholders and their requirements allows an architect to focus effort in areas that meet the needs of stakeholders (see the TOGAF Standard — ADM Techniques).

Due to the potentially sensitive nature of stakeholder mapping information and the fact that the Architecture Vision phase is intended to be conducted using informal modeling techniques, no specific metamodel entities will be used to generate a Stakeholder catalog.

A Value Chain diagram provides a high-level orientation view of an enterprise and how it interacts with the outside wor ld. In contrast to the more formal organization map developed within Phase B (Business Architecture), the Value Chain diagram focuses on presentational impact.

The purpose of this diagram is to quickly on-board and align stakeholders for a particular change initiative, so that all participants understand the high-level functional and organizational context of the architecture engagement.

A Solution Concept diagram provides a high-level orientation of the solution that is envisaged in order to meet the objectives of the architecture engagement. In contrast to the more formal and detailed architecture diagrams developed in the following phases, the solution concept represents a "pencil sketch" of the expected solution at the outset of the engagement.

This diagram may embody key objectives, requirements, and constraints for the engagement and also highlight wor k areas to be investigated in more detail with formal architecture modeling.

Its purpose is to quickly on-board and align stakeholders for a particular change initiative, so that all participants understand what the architecture engagement is seeking to achieve and how it is expected that a particular solution approach will meet the needs of the enterprise.

A model describing the rationale for how an enterprise creates, delivers, and captures value.

Architectural Artifacts Architectural Artifacts by ADM Phase

A diagram that shows the business capabilities that an enterprise needs to meet its purposes.

A diagram representing an end-to-end collection of value-adding activities that create an overall result for a customer, stakeholder, or end user.

##### 3.6.3 Phase B: Business Architecture

The following describes catalogs, matrices, and diagrams that may be created within Phase B (Business Architecture) as described in the TOGAF Standard — Architecture Development Method.

Organization/Actor Catalog

The purpose of the Organization/Actor catalog is to capture a definitive listing of all participants that interact with IT, including users and owners of IT systems.

The Organization/Actor catalog can be referenced when developing requirements in order to test for completeness.

For example, requirements for an application that services customers can be tested for completeness by verifying exactly which customer types need to be supported and whether there are any particular requirements or restrictions for user types.

The Organization/Actor catalog contains the following metamodel entities:

- Organization Unit

- Actor

- Location (may be included in this catalog if an independent Location catalog is not
maintained)

Driver/Goal/Objective Catalog

The purpose of the Driver/Goal/Objective catalog is to provide a cross-organizational reference of how an organization meets its drivers in practical terms through goals, objectives, and (optionally) measures.

Publishing a definitive breakdown of drivers, goals, and objectives allows change initiatives within the enterprise to identify synergies across the organization (e.g., multiple organizations attempting to achieve similar objectives), which in turn allow stakeholders to be identified and related change initiatives to be aligned or consolidated.

The Driver/Goal/Objective catalog contains the following metamodel entities:

- Organization Unit

- Driver

- Goal

- Objective

Architectural Artifacts by ADM Phase Architectural Artifacts

- Measure (may optionally be included)

Role Catalog

The purpose of the Role catalog is to provide a listing of all authorization levels or zones within an enterprise. Frequently, application security or behavior is defined against locally understood concepts of authorization that create complex and unexpected consequences when combined on the user desktop.

If roles are defined, understood, and aligned across organizations and applications, this allows for a more seamless user exper ience and generally more secure applications, as administrators do not need to resort to wor karounds in order to enable users to carry out their jobs.

In addition to supporting security definition for the enterprise, the Role catalog also forms a key input to identifying organizational change management impacts, defining job functions, and executing end-user training.

As each role implies access to a number of business functions, if any of these business functions are impacted then change management will be required, organizational responsibilities may need to be redefined, and retraining may be needed.

The Role catalog contains the following metamodel entities:

- Role

Business Service/Function Catalog

The purpose of the Business Service/Function catalog is to provide a functional decomposition in a form that can be filtered, reported on, and queried, as a supplement to graphical Functional Decomposition diagrams.

The Business Service/Function catalog can be used to identify capabilities of an organization and to understand the level that governance is applied to the functions of an organization. This functional decomposition can be used to identify new capabilities required to support business change or may be used to determine the scope of change initiatives, applications, or technology components.

The Business Service/Function catalog contains the following metamodel entities:

- Organization Unit

- Business Function

- Business Service

- Application Service (may optionally be included here)

Location Catalog

The Location catalog provides a listing of all locations where an enterprise carr ies out business operations or houses architecturally relevant assets, such as data centers or end-user computing equipment.

Maintaining a definitive list of locations allows change initiatives to quickly define a location scope and to test for completeness when assessing current landscapes or proposed target solutions. For example, a project to upgrade desktop operating systems will need to identify all locations where desktop operating systems are deployed.

Similarly, when new systems are being implemented a diagram of locations is essential in order

Architectural Artifacts Architectural Artifacts by ADM Phase

to develop appropriate deployment strategies that comprehend both user and application location and identify location-related issues, such as internationalization, localization, timezone impacts on availability, distance impacts on latency, networ k impacts on bandwidth, and access.

The Location catalog contains the following metamodel entities:

- Location

Process/Event/Control/Product Catalog

The Process/Event/Control/Product catalog provides a hierarchy of processes, events that tr igger processes, outputs from processes, and controls applied to the execution of processes. This catalog provides a supplement to any Process Flow diagrams that are created and allows an enterprise to filter, repor t, and query across organizations and processes to identify scope, commonality, or impact.

For example, the Process/Event/Control/Product catalog allows an enterprise to see relationships of processes to sub-processes in order to identify the full chain of impacts resulting from changing a high-level process.

The Process/Event/Control/Product catalog contains the following metamodel entities:

- Process

- Event

- Control

- Product

Contract/Measure Catalog

The Contract/Measure catalog provides a listing of all agreed service contracts and the measures attached to those contracts. It forms the master list of service levels agreed to across the enterprise.

The Contract/Measure catalog contains the following metamodel entities:

- Business Service

- Application Service (optionally)

- Contract

- Measure

A listing of abilities that a business may possess to achieve specific purposes.

A listing of end-to-end collections of value-adding activities that create an overall result for a customer, stakeholder, or end user.

Architectural Artifacts by ADM Phase Architectural Artifacts

A listing of end-to-end collections of the different stages for the value-adding activities that create an overall result for customer, stakeholder, or end user.

The Value Stream Stages catalog includes the following metamodel entities:

- Business Capability

- Value Stream

This catalog contains the name and unambiguous description of all elements contained in or interacting with the Enterprise Architecture.

Optional information could include element enterprise synonyms, abbreviations/acronyms, and relationships with other elements. This catalog provides the semantics to be used by all analysts (e.g., business, information, and system) for their architecture products, including information/data models, and evolves throughout the ADM.

The purpose of this matrix is to depict the relationship interactions between organizations and business functions across the enterprise.

Understanding business interaction of an enterprise is important as it helps to highlight value chain and dependencies across organizations.

The Business Interaction matrix shows the following metamodel entities and relationships:

- Organization

- Business Function

- Business Service

- Business Service communicates with Business Service relationships

- Business Service is dependent on Business Service relationships

Actor/Role Matrix

The purpose of this matrix is to show which actors perform which roles, suppor ting definition of security and skills requirements.

Understanding Actor-to-Role relationships is a key suppor ting tool in definition of training needs, user security settings, and organizational change management.

The Actor/Role matrix shows the following metamodel entities and relationships:

- Actor

- Role

- Actor performs Role relationships

Architectural Artifacts Architectural Artifacts by ADM Phase

Value Stream/Capability Matrix

The purpose of this matrix is to show the capabilities required to support each stage of a value stream.

Strategy/Capability Matrix

The purpose of this matrix is to show the capabilities required to support specific strategy statements.

Capability/Organization Matrix

The purpose of this matrix is to show the organization elements that implement each capability. The Capability/Organization matrix includes the following metamodel entities:

- Business Capability

- Value Stream

- Organization Unit

A Business Footpr int diagram descr ibes the links between business goals, organizational units, business functions, and services, and maps these functions to the technical components deliver ing the required capability.

A Business Footpr int diagram provides a clear traceability between a technical component and the business goal that it satisfies, while also demonstrating ownership of the services identified.

A Business Footpr int diagram demonstrates only the key facts linking organization unit functions to deliver y services and is utilized as a communication platform for senior-level (CxO) stakeholders.

Business Service/Information Diagram

The Business Service/Information diagram shows the information needed to support one or more business services. The Business Service/Information diagram shows what data is consumed by or produced by a business service and may also show the source of information.

The Business Service/Information diagram shows an initial representation of the information present within the architecture and therefore forms a basis for elaboration and refinement within Phase C (Data Architecture).

The purpose of the Functional Decomposition diagram is to show on a single page the capabilities of an organization that are relevant to the consideration of an architecture. By examining the capabilities of an organization from a functional perspective, it is possible to quickly develop models of what the organization does without being dragged into extended debate on how the organization does it.

Once a basic Functional Decomposition diagram has been developed, it becomes possible to layer heat maps on top of this diagram to show scope and decisions. For example, the capabilities to be implemented in different phases of a change program.

Architectural Artifacts by ADM Phase Architectural Artifacts

This diagram shows the possible state transitions of a business product, from its creation or receipt to its sale, disposal, or destruction.

The product may be a product of any kind (physical, software, or service).

Goal/Objective/Business Service Diagram

The purpose of a Goal/Objective/Business Service diagram is to define the ways in which a business service contributes to the achievement of a business vision or strategy.

Business services are associated with the drivers, goals, objectives, and measures that they suppor t, allowing the enterprise to understand which business services contribute to similar aspects of business performance. The Goal/Objective/Business Service diagram also provides qualitative input on what constitutes high performance for a particular business service.

A Business Use-Case diagram displays the relationships between consumers and providers of business services. Business services are consumed by actors or other business services and the Business Use-Case diagram provides added richness in describing business capability by illustrating how and when that capability is used.

The purpose of the Business Use-Case diagram is to help to describe and validate the interaction between actors and their roles to processes and functions. As the architecture progresses, the use-case can evolve from the business level to include data, application, and technology details. Architectural business use-cases can also be re-used in systems design work.

An Organization Decomposition diagram descr ibes the links between actor, roles, and location within an organization tree.

An organization map should provide a chain of command of owners and decision-makers in the organization. Although it is not the intent of the Organization Decomposition diagram to link goal to organization, it should be possible to intuitively link the goals to the stakeholders from the Organization Decomposition diagram.

The purpose of the Process Flow diagram is to depict all models and mappings related to the process metamodel entity.

Process Flow diagrams show sequential flow of control between activities and may utilize swim- lane techniques to represent ownership and realization of process steps. For example, the application that supports a process step may be shown as a swim-lane.

In addition to showing a sequence of activity, process flows can also be used to detail the controls that apply to a process, the events that trigger or result from completion of a process, and also the products that are generated from process execution.

Process Flow diagrams are useful in elaborating the architecture with subject specialists, as they allow the specialist to describe "how the job is done" for a particular function. Through this process, each process step can become a more fine-grained function and can then in turn be elaborated as a process.

Architectural Artifacts Architectural Artifacts by ADM Phase

The purpose of the Business Event diagram is to depict the relationship between events and process.

Cer tain ev ents — such as arrival of certain information (e.g., customer submits sales order) or a cer tain point in time (e.g., end of fiscal quarter) — cause wor k and certain actions need to be under taken within the business. These are often referred to as "business events" or simply "events" and are considered as triggers for a process. It is important to note that the event has to tr igger a process and generate a business response or result.

A diagram that shows the business capabilities that an enterprise needs to meet its purposes.

Business capabilities may be decomposed into sub-capabilities.

A diagram representing an end-to-end collection of value-adding activities that create an overall result for a customer, stakeholder, or end user.

The value stream map includes the following metamodel entities:

- Business Capability

- Value Stream

Organization Map

A diagram showing the relationships between the primary entities that make up the enterprise, its partners, and stakeholders.

Information Map

A collection of information concepts and their relationships to one another. Information concepts, in effect, reflect the business vocabular y; e.g., client, account, or product. Mapping information in the Business Architecture starts with listing those elements that matter most to the business as well as how they are described in business terms.

##### 3.6.4 Phase C: Data Architecture

The following describes catalogs, matrices, and diagrams that may be created within Phase C (Data Architecture) as described in the TOGAF Standard — Architecture Development Method.

Data Entity/Data Component Catalog

This catalog identifies and maintains a list of the data used across the enterprise, relating data entities to data components showing how data entities are structured.

Its purpose is to:

- Identify all data used in the enterprise

- Encourage effective data use

The Data Entity/Data Component catalog contains the following metamodel entities:

Architectural Artifacts by ADM Phase Architectural Artifacts

- Data Entity

- Logical Data Component

- Physical Data Component

Data Entity/Business Function Matrix

The purpose of the Data Entity/Business Function matrix is to depict the relationship between data entities and business functions within the enterprise. Business functions are supported by business services with explicitly defined boundaries and will be supported and realized by business processes. The mapping of the Data Entity-Business Function relationship enables the following to take place:

- Assign ownership of data entities to organizations

- Understand the data and information exchange requirements business services

- Suppor t the gap analysis and determine whether any data entities are missing and need to
be created

- Define application of origin, application of record, and application of reference for data
entities

- Enable development of data governance programs across the enterprise (establish data
steward, develop data standards pertinent to the business function, etc.)

The Data Entity/Business Function matrix shows the following entities and relationships:

- Data Entity

- Business Function

- Data Entity relationship to owning Organization Unit

Application/Data Matrix

The purpose of the Application/Data matrix is to depict the relationship between applications (i.e., application components) and the data entities that are accessed and updated by them.

Applications will create, read, update, and delete specific data entities that are associated with them. For example, a Customer Relationship Management (CRM) application will create, read, update, and delete customer entity information.

The data entities in a package/packaged services environment can be classified as master data, reference data, transactional data, content data, and historical data. Applications that operate on the data entities include transactional applications, information management applications, and business warehouse applications.

The mapping of the Application Component-Data Entity relationship is an important step as it enables the following to take place:

- Assign access of data to specific applications in the organization

- Understand the degree of data duplication within different applications, and the scale of the
data lifecycle

- Understand where the same data is updated by different applications

Architectural Artifacts Architectural Artifacts by ADM Phase

- Suppor t the gap analysis and determine whether any of the applications are missing and
as a result need to be created

The Application/Data matrix is a two-dimensional table with Logical Application Component on one axis and Data Entity on the other axis.

The key purpose of the Conceptual Data diagram is to depict the relationships between critical data entities within the enterprise. This diagram is developed to address the concerns of business stakeholders.

Techniques used include:

- Entity relationship models

- Simplified UML class diagrams

The key purpose of the Logical Data diagram is to show logical views of the relationships between critical data entities within the enterprise. This diagram is developed to address the concerns of:

- Application developers

- Database designers

The purpose of the Data Dissemination diagram is to show the relationship between data entity, business service, and application components. The diagram shows how the logical entities are to be physically realized by application components. This allows effective sizing to be carried out and the IT footprint to be refined. Moreover, by assigning business value to data, an indication of the business criticality of application components can be gained.

Additionally, the diagram may show data replication and application ownership of the master reference for data. In this instance, it can show two copies and the master-copy relationship between them. This diagram can include services; that is, services encapsulate data and they reside in an application, or services that reside on an application and access data encapsulated within the application.

This diagram shows which data is accessed by which roles, organization units, and applications. It may be shown as a diagram or presented as a matrix.

Its purpose is to:

- Demonstrate compliance with data privacy laws and regulations

- Show security threats arising as a result of data access

- Show which parties outside of the organization have access to data

- Show security measures applied to data access

Architectural Artifacts by ADM Phase Architectural Artifacts

This diagram shows how data is extracted from baseline or source location(s) and loaded into target location(s). It may show where data is transformed and/or cleansed on the way. In Phase C of the ADM, the diagram is likely to be at an overview level. Later, it may be elaborated to show which source data items map to which target data items.

The Data Lifecycle diagram is an essential part of managing business data throughout its lifecycle from conception until disposal within the constraints of the business process.

The data is considered as an entity in its own right, decoupled from business process and activity. Each change in state is represented on the diagram which may include the event or rules that trigger that change in state.

The separation of data from process allows common data requirements to be identified which enables resource sharing to be achieved more effectively.

##### 3.6.5 Phase C: Application Architecture

The following describes catalogs, matrices, and diagrams that may be created within Phase C (Application Architecture) as described in the TOGAF Standard — Architecture Development Method.

Application Por tfolio Catalog

The purpose of this catalog is to identify and maintain a list of all the applications in the enterprise. This list helps to define the horizontal scope of change initiatives that may impact particular kinds of applications. An agreed Application Por tfolio allows a standard set of applications to be defined and governed.

The Application Por tfolio catalog provides a foundation on which to base the remaining matrices and diagrams. It is typically the start point of the Application Architecture phase.

The Application Por tfolio catalog contains the following metamodel entities:

- Application Service

- Logical Application Component

- Physical Application Component

Interface Catalog

The purpose of the Interface catalog is to scope and document the interfaces between applications to enable the overall dependencies between applications to be scoped as early as possible.

Applications will create, read, update, and delete data within other applications; this will be achieved by some kind of interface, whether via a batch file that is loaded periodically, a direct connection to another application’s database, or via some form of API or web service.

The mapping of the Application Component-Application Component entity relationship is an important step as it enables the following to take place:

Architectural Artifacts Architectural Artifacts by ADM Phase

- Understand the degree of interaction between applications, identifying those that are
central in terms of their dependencies on other applications

- Understand the number and types of interfaces between applications

- Understand the degree of duplication of interfaces between applications

- Identify the potential for simplification of interfaces when considering the target Application
Portfolio

- Suppor t the gap analysis and determine whether any of the applications are missing and
as a result need to be created

The Interface catalog contains the following metamodel entities:

- Logical Application Component

- Physical Application Component

- Application communicates with application relationship

Application/Organization Matrix

The purpose of this matrix is to depict the relationship between applications and organizational units within the enterprise.

Business operations are performed by organizational units. Some of the operations and services performed by those organizational units will be supported by applications. The mapping of the Application Component-Organization Unit relationship is an important step as it enables the following to take place:

- Assign usage of applications to the organization units that perform business operations

- Understand the application support requirements of the business services and processes
carr ied out by an organization unit

- Suppor t the gap analysis and determine whether any of the applications are missing and
as a result need to be created

- Define the application set used by a particular organization unit

The Application/Organization matrix is a two-dimensional table with Logical/Physical Application Component on one axis and Organization Unit on the other axis.

The relationship between these two entities is a composite of a number of metamodel relationships that need validating:

- Organization Units own Ser vices

- Actors that belong to Organization Units use Ser vices

- Ser vices are realized by Logical/Physical Application Components

Architectural Artifacts by ADM Phase Architectural Artifacts

Role/Application Matrix

The purpose of the Role/Application matrix is to depict the relationship between applications and the business roles that use them within the enterprise.

People in an organization interact with applications. Dur ing this interaction, these people assume a specific role to perform a task; for example, product buyer.

The mapping of the Application Component-Role relationship is an important step as it enables the following to take place:

- Assign usage of applications to the specific roles in the organization

- Understand the application security requirements of the business services and processes
suppor ting the function, and check these are in line with current policy

- Suppor t the gap analysis and determine whether any of the applications are missing and
as a result need to be created

- Define the application set used by a particular business role; essential in any move to role-
based computing

The Role/Application matrix is a two-dimensional table with Logical Application Component on one axis and Role on the other axis.

Application/Function Matrix

The purpose of the Application/Function matrix is to depict the relationship between applications and business functions within the enterprise.

Business functions are performed by organizational units. Some of the business functions and services will be supported by applications. The mapping of the Application Component-Function relationship is an important step as it enables the following to take place:

- Assign usage of applications to the business functions that are supported by them

- Understand the application support requirements of the business services and processes
carr ied out

- Suppor t the gap analysis and determine whether any of the applications are missing and
as a result need to be created

- Define the application set used by a particular business function

The Application/Function matrix is a two-dimensional table with Logical Application Component on one axis and Function on the other axis.

The relationship between these two entities is a composite of a number of metamodel relationships that need validating:

- Function is bounded by Ser vice

- Ser vices are realized by Logical/Physical Application Components

Architectural Artifacts Architectural Artifacts by ADM Phase

The purpose of the Application Interaction matrix is to depict communications relationships between applications.

The mapping of the application interactions shows in matrix form the equivalent of the Interface Catalog or an Application Communication diagram.

The Application Interaction matrix is a two-dimensional table with Application Service, Logical Application Component, and Physical Application Component on both the rows and the columns of the table.

The relationships depicted by this matrix include:

- Application Service consumes Application Service

- Logical Application Component communicates with Logical Application Component

- Physical Application Component communicates with Physical Application Component

The purpose of the Application Communication diagram is to depict all models and mappings related to communication between applications in the metamodel entity.

It shows application components and interfaces between components. Interfaces may be associated with data entities where appropriate. Applications may be associated with business services where appropriate. Communication should be logical and should only show intermediary technology where it is architecturally relevant.

Application and User Location Diagram

The Application and User Location diagram shows the geographical distribution of applications. It can be used to show where applications are used by the end user; the distribution of where the host application is executed and/or delivered in thin client scenarios; the distribution of where applications are developed, tested, and released; etc.

Analysis can reveal opportunities for rationalization, as well as duplication and/or gaps.

The purpose of this diagram is to clearly depict the business locations from which business users typically interact with the applications, but also the hosting location of the application infrastr ucture.

The diagram enables:

- Identification of the number of package instances needed to sufficiently support the user
population that may be spread out geographically

- Estimation of the number and type of user licenses for the package or other software

- Estimation of the level of suppor t needed for the users and the location of the support
center

- Selection of system management tools, str ucture, and management system required to
suppor t the enterprise users/customers/partners both locally and remotely

- Appropr iate planning for the technological components of the business, namely server
sizing and networ k bandwidth, etc.

Architectural Artifacts by ADM Phase Architectural Artifacts

- Performance considerations while implementing application and technology architecture
solutions

Users typically interact with applications in a variety of ways; for example:

- To suppor t the operations of the business day-to-day

- To participate in the execution of a business process

- To access information (look-up, read)

- To dev elop the application

- To administer and maintain the application

An Application Use-Case diagram displays the relationships between consumers and providers of application services. Application services are consumed by actors or other application services and the Application Use-Case diagram provides added richness in describing application functionality by illustrating how and when that functionality is used.

The purpose of the Application Use-Case diagram is to help to describe and validate the interaction between actors and their roles with applications. As the architecture progresses, the use-case can evolve from functional information to include technical realization detail.

Application use-cases can also be re-used in more detailed systems design wor k.

The Enterprise Manageability diagram shows how one or more applications interact with application and technology components that support the operational management of a solution.

This diagram is really a filter on the Application Communication diagram, specifically for enterprise management class software.

Analysis can reveal duplication and gaps, and opportunities in the IT service management operation of an organization.

Process/Application Realization Diagram

The purpose of the Process/Application Realization diagram is to clearly depict the sequence of ev ents when multiple applications are involved in executing a business process.

It enhances the Application Communication diagram by augmenting it with any sequencing constraints, and hand-off points between batch and real-time processing.

It would identify complex sequences that could be simplified, and identify possible rationalization points in the architecture in order to provide more timely information to business users. It may also identify process efficiency improvements that may reduce interaction traffic between applications.

Architectural Artifacts Architectural Artifacts by ADM Phase

The Software Engineering diagram breaks applications into packages, modules, services, and operations from a development perspective.

It enables more detailed impact analysis when planning migration stages, and analyzing oppor tunities and solutions.

It is ideal for application development teams and application management teams when managing complex dev elopment environments.

The Application Migration diagram identifies application migration from baseline to target application components. It enables a more accurate estimation of migration costs by showing precisely which applications and interfaces need to be mapped between migration stages.

It would identify temporar y applications, staging areas, and the infrastr ucture required to support migrations (for example, parallel run environments, etc).

The Software Distribution diagram shows how application software is structured and distributed across the estate. It is useful in systems upgrade or application consolidation projects.

This diagram shows how physical applications are distributed across physical technology and the location of that technology.

This enables a clear view of how the software is hosted, but also enables managed operations staff to understand how that application software is maintained once installed.

##### 3.6.6 Phase D: Technology Architecture

The following section describes catalogs, matrices, and diagrams that may be created within Phase D (Technology Architecture) as described in the TOGAF Standard — Architecture Development Method.

The Technology Standards catalog documents the agreed standards for technology across the enterprise covering technologies, and versions, the technology lifecycles, and the refresh cycles for the technology.

Depending upon the organization, this may also include location or business domain-specific standards information.

This catalog provides a snapshot of the enterprise standard technologies that are or can be deployed, and also helps identify the discrepancies across the enterprise.

The Technology Standards catalog contains the following metamodel entities:

- Technology Service

- Logical Technology Component

Architectural Artifacts by ADM Phase Architectural Artifacts

- Physical Technology Component

If technology standards are currently in place, apply these to the Technology Por tfolio catalog to gain a baseline view of compliance with technology standards.

Technology Por tfolio Catalog

The purpose of this catalog is to identify and maintain a list of all the technology in use across the enterprise, including hardware, infrastr ucture software, and application software. An agreed technology portfolio supports the lifecycle management of technology products and versions and also forms the basis for the definition of technology standards.

The Technology Por tfolio catalog provides a foundation on which to base the remaining matrices and diagrams. It is typically the start point of the Technology Architecture phase.

Technology registries and repositories also provide input into this catalog from a baseline and target perspective.

Technologies in the catalog should be classified against the defined taxonomy in use in the enterprise, such as the TOGAF TRM — see the TOGAF® Series Guide: The TOGAF® Technical Reference Model (TRM) — adapted as necessary to fit the classification of technology products in use.

The Technology Por tfolio catalog contains the following metamodel entities:

- Technology Service

- Logical Technology Component

- Physical Technology Component

Application/Technology Matrix

The Application/Technology matrix documents the mapping of applications to technology platform.

This matrix should be aligned with and complement one or more platform decomposition diagrams.

The Application/Technology matrix shows:

- Logical/Physical Application Components

- Ser vices, Logical Technology Components, and Physical Technology Components

- Physical Technology Component realizes Physical Application Component relationships

Environments and Locations Diagram

The Environments and Locations diagram depicts which locations host which applications, identifies what technologies and/or applications are used at which locations, and finally identifies the locations from which business users typically interact with the applications.

This diagram should also show the existence and location of different deployment environments, including non-production environments, such as development and pre-production.

Architectural Artifacts Architectural Artifacts by ADM Phase

The Platform Decomposition diagram depicts the technology platform that supports the operations of the Information Systems Architecture. The diagram covers all aspects of the infrastr ucture platform and provides an overview of the enterprise’s technology platform. The diagram can be expanded to map the technology platform to appropriate application components within a specific functional or process area. This diagram may show specification details, such as product versions, number of CPUs, etc. or simply could be an informal "eye- chart" providing an overview of the technical environment.

The diagram should clearly show the enterprise applications. The technology platform for each application area can further be decomposed as follows:

- Hardware:

- Logical Technology Components (with attributes)

- Physical Technology Components (with attributes)

- Software:

- Logical Technology Components (with attributes)

- Physical Technology Components (with attributes)

Depending upon the scope of the Enterprise Architecture wor k, additional technology cross- platform information (e.g., communications, telco, and video information) may be addressed.

Processing Diagram

The Processing diagram focuses on deployable units of code/configuration and how these are deployed onto the technology platform. A deployment unit represents the grouping of business capability, service, or application components. The Processing diagram addresses the following:

- Which set of application components need to be grouped to form a deployment unit

- How one deployment unit connects/interacts with another (LAN, WAN, and the applicable
protocols)

- How application configuration and usage patterns generate load or capacity requirements
for different technology components

The organization and grouping of deployment units depends on separation concerns of the presentation, business logic, and data store layers and service-level requirements of the components. For example, the presentation layer deployment unit is grouped based on the following:

- Application components that provide user interface or user access functions

- Application components that are differentiated by location and user roles

There are several considerations to determine how application components are grouped together. Each deployment unit is made up of sub-units, such as:

- Installation: part that holds the executable code or package configuration (in case of
packages)

- Execution: application component with its associated state at run time

Architectural Artifacts by ADM Phase Architectural Artifacts

- Persistence: data that represents the persistent state of the application component

Finally, these deployment units are deployed on either dedicated or shared technology components (wor kstation, web ser ver, application server, or database server, etc.). It is important to note that technology processing can influence and have implications on the services definition and granular ity.

Networked Computing/Hardware Diagram

Star ting with the transformation to client-server systems from mainframes and later with the advent of e-Business and J2EE, large enterprises moved predominantly into a highly networ k- based distributed networ k computing environment with firewalls and demilitarized zones. Currently, most of the applications have a web front-end and, looking at the deployment architecture of these applications, it is ver y common to find three distinct layers in the networ k landscape; namely a web presentation layer, a business logic or application layer, and a back- end data store layer. It is common practice for applications to be deployed and hosted in a shared and common infrastr ucture environment.

So it becomes highly critical to document the mapping between logical applications and the technology components (e.g., server) that supports the application both in the development and production environments. The purpose of this diagram is to show the "as deployed" logical view of logical application components in a distributed networ k computing environment. The diagram is useful for the following reasons:

- Enable understanding of which application is deployed where in the distributed networ k
computing environment

- Establishing authorization, security, and access to these technology components

- Understand the Technology Architecture that supports the applications during problem
resolution and troubleshooting

- Isolate performance problems encountered by applications, determine whether it is
application code-related or technology platform-related, and perform necessary upgrade to specific physical technology components

- Identify areas of optimization as and when newer technologies are available which will
ev entually reduce cost

- Enable application/technology auditing and prove compliance with enterprise technology
standards

- Ser ve as an important tool to introduce changes to the Technology Architecture, thereby
suppor ting effective change management

- Establish traceability and changing application end-point address while moving application
either from a shared environment to a dedicated environment or vice versa

The scope of the diagram can be appropriately defined to cover a specific application, business function, or the entire enterprise. If chosen to be developed at the enterprise level, then the networ k computing landscape can be depicted in an application-agnostic way as well.

Architectural Artifacts Architectural Artifacts by ADM Phase

Network and Communications Diagram

The Network and Communications diagram descr ibes the means of communication — the method of sending and receiving information — between these assets in the Technology Architecture; insofar as the selection of package solutions in the preceding architectures put specific requirements on the communications between the applications.

The Network and Communications diagram will take logical connections between client and ser ver components and identify networ k boundar ies and networ k infrastr ucture required to physically implement those connections. It does not describe the information format or content, but will address protocol and capacity issues.

##### 3.6.7 Phase E: Opportunities and Solutions

The following section describes catalogs, matrices, and diagrams that may be created within Phase E (Opportunities & Solutions) as described in the TOGAF Standard — Architecture Development Method.

A Project Context diagram shows the scope of a work package to be implemented as a part of a broader transformation roadmap. The Project Context diagram links a work package to the organizations, functions, services, processes, applications, data, and technology that will be added, removed, or impacted by the project.

The Project Context diagram is also a valuable tool for project portfolio management and project mobilization.

Benefits Diagram

The Benefits diagram shows opportunities identified in an architecture definition, classified according to their relative size, benefit, and complexity. This diagram can be used by stakeholders to make selection, prior itization, and sequencing decisions on identified oppor tunities.

##### 3.6.8 Requirements Management

The following section describes catalogs, matrices, and diagrams that may be created within the Requirements Management phase as described in the TOGAF Standard — Architecture Development Method.

Requirements Catalog

The Requirements catalog captures things that the enterprise needs to do to meet its objectives. Requirements generated from architecture engagements are typically implemented through change initiatives identified and scoped during Phase E (Opportunities & Solutions). Requirements can also be used as a quality assurance tool to ensure that a particular architecture is fit-for-purpose (i.e., the architecture can meet all identified requirements).

The Requirements catalog contains the following metamodel entities:

Architectural Artifacts by ADM Phase Architectural Artifacts

- Requirement

- Assumption

- Constraint

- Gap

## 3.1 Basic Concepts

This chapter discusses the concepts surrounding architecture artifacts and then describes the artifacts that are recommended to be created for each phase within the ADM.

#### 3.1 Basic Concepts

Architectural artifacts are created in order to describe a system, solution, or state of the enterprise. The concepts discussed in this section have been adapted from more formal definitions contained in ISO/IEC/IEEE 42010: 2011 and ISO/IEC/IEEE 15288: 2015. They are illustrated in Figure 3-1.

The "environment" of a system is the context determining the setting and circumstances of all influences upon a system. The environment of a system includes developmental, technological, business, operational, organizational, political, economic, legal, regulatory, ecological, and social influences.

A "system" is a combination of interacting elements organized to achieve one or more stated purposes.

The "architecture" of a system is the fundamental concepts or properties of a system in its environment embodied in its elements, relationships, and in the principles of its design and evolution.

An "Architecture Description" is a work product used to express an architecture; a collection of architecture views and models that together document the architecture.

"Stakeholders" are individuals, teams, organizations, or classes thereof, having an interest in a system.

"Concerns" are interests in a system relevant to one or more of its stakeholders. Concerns may pertain to any aspect of the system’s functioning, development, or operation, including considerations such as performance, reliability, security, distribution, and evolvability and may determine the acceptability of the system.

An "architecture view" is a representation of a system from the perspective of a related set of concerns. It consists of one or more architecture models of the system.

An "Architecture Model" is a representation of a subject of interest. A model provides a smaller scale, simplified, and/or abstract representation of the subject matter.

In capturing or representing the design of a system architecture, the architect will typically create one or more architecture models, possibly using different tools. An architecture view will comprise selected parts of one or more models, chosen so as to demonstrate to a particular stakeholder or group of stakeholders that their concerns are being adequately addressed in the design of the system architecture.

exhibits

Architecture

expresses

has interests in

1..*

Architecture Description

identifies

Stakeholder

1..*

1..*

has

1..*

1..*

Concern

1..*

1..*

frames

1..*

1..*

1..*

1..*

Architecture Viewpoint

Architecture View

governs

1..* 1..*

1..*

1..*

Architecture Model

governs

Model Kind

1..*

An "architecture viewpoint" is a specification of the conventions for a particular kind of architecture view. It can also be called the definition or schema for that kind of architecture view. It establishes the conventions for constructing, interpreting, and using an architecture view to address a specific concern (or set of concerns) about a system-of-interest.

A "Model Kind" establishes conventions for a type of modeling.

An architecture viewpoint references one or more model kinds; an architecture view incorporates one or more models.

A "viewpoint librar y" is a collection of the specifications of architecture viewpoints contained in the Reference Library portion of the Architecture Repository.

- An architecture view is what you see; an architecture viewpoint is where you are looking
from — the vantage point or perspective that determines what you see

- Architecture viewpoints are generic, and can be stored in librar ies for re-use; an
architecture view is always specific to the architecture for which it is created

- Every architecture view has an associated architecture viewpoint that describes it, at least
implicitly

ISO/IEC/IEEE 42010: 2011 encourages architects to define architecture viewpoints explicitly. Making this distinction between the content and schema of a view may seem at first to be an unnecessary overhead, but it provides a mechanism for re-using architecture viewpoints across different architectures.

In summary, then, architecture views are representations of the overall architecture in terms meaningful to stakeholders. They enable the architecture to be communicated to and understood by the stakeholders, so they can verify that the system will address their concerns.

Concerns are often related to requirements. A concern can be a general requirement type, such as availability. It may lead to the definition of several particular requirements. It may be an interest related to some goal of a stakeholder. Identifying concerns helps ensure stakeholders’ interests are addressed and requirements are identified. Associating concerns with general artifact types helps architects to select and develop particular artifacts for presentation to stakeholders.

##### 3.1.1 Simple Example of an Architecture Viewpoint and Architecture View

For many architectures, a useful architecture viewpoint is that of business domains, which can be illustrated by an example from The Open Group itself.

The architecture viewpoint is specified as follows:

Architecture Viewpoint Element Description Stakeholders Management Board, Chief Executive Officer Concerns Show the top-level relationships between US/UK geographical sites and business functions. Modeling technique Nested boxes diagram. Outer boxes = locations; inner boxes = business functions. Semantics of nesting = functions performed in the locations.

The corresponding architecture view of The Open Group (in 2017) is shown in Figure 3-2.

| Architecture Viewpoint Element | Description | | --- | --- | | Stakeholders | Management Board, Chief Executive Officer | | Concerns | Show the top-level relationships between US/UK geographical sites and business functions. | | Modeling technique | Nested boxes diagram. Outer boxes = locations; inner boxes = business functions. Semantics of nesting = functions performed in the locations. |

## 3.1.1 Simple Example of an Architecture Viewpoint and Architecture View

- Architecture viewpoints are generic, and can be stored in librar ies for re-use; an
architecture view is always specific to the architecture for which it is created

- Every architecture view has an associated architecture viewpoint that describes it, at least
implicitly

ISO/IEC/IEEE 42010: 2011 encourages architects to define architecture viewpoints explicitly. Making this distinction between the content and schema of a view may seem at first to be an unnecessary overhead, but it provides a mechanism for re-using architecture viewpoints across different architectures.

In summary, then, architecture views are representations of the overall architecture in terms meaningful to stakeholders. They enable the architecture to be communicated to and understood by the stakeholders, so they can verify that the system will address their concerns.

Concerns are often related to requirements. A concern can be a general requirement type, such as availability. It may lead to the definition of several particular requirements. It may be an interest related to some goal of a stakeholder. Identifying concerns helps ensure stakeholders’ interests are addressed and requirements are identified. Associating concerns with general artifact types helps architects to select and develop particular artifacts for presentation to stakeholders.

##### 3.1.1 Simple Example of an Architecture Viewpoint and Architecture View

For many architectures, a useful architecture viewpoint is that of business domains, which can be illustrated by an example from The Open Group itself.

The architecture viewpoint is specified as follows:

Architecture Viewpoint Element Description Stakeholders Management Board, Chief Executive Officer Concerns Show the top-level relationships between US/UK geographical sites and business functions. Modeling technique Nested boxes diagram. Outer boxes = locations; inner boxes = business functions. Semantics of nesting = functions performed in the locations.

The corresponding architecture view of The Open Group (in 2017) is shown in Figure 3-2.

| Architecture Viewpoint Element | Description | | --- | --- | | Stakeholders | Management Board, Chief Executive Officer | | Concerns | Show the top-level relationships between US/UK geographical sites and business functions. | | Modeling technique | Nested boxes diagram. Outer boxes = locations; inner boxes = business functions. Semantics of nesting = functions performed in the locations. |

## 3.2 Developing Architecture Views in the ADM

#### 3.2 Developing Architecture Views in the ADM

##### 3.2.1 General Guidelines

The choice of which particular architecture views to develop is one of the key decisions that the architect has to make.

The architect has a responsibility for ensuring the completeness (fitness-for-purpose) of the architecture, in terms of adequately addressing all the pertinent concerns of its stakeholders; and the integrity of the architecture, in terms of connecting all the various views to each other, satisfactorily reconciling the conflicting concerns of different stakeholders, and showing the trade-offs made in so doing (as between security and performance, for example).

The choice has to be constrained by considerations of practicality, and by the principle of fitness- for-purpose (i.e., the architecture should be developed only to the point at which it is fit-for- purpose, and not reiterated ad infinitum as an academic exercise).

As explained in the TOGAF Standard — Architecture Development Method, the development of architecture views is an iterative process. The typical progression is from business to technology, using a technique such as business scenarios (see the TOGAF® Series Guide: Business

![Image extraite page 44](./images/image-004.jpeg)

Scenarios) to properly identify all pertinent concerns; and from high-level overview to lower-level detail, continually referring back to the concerns and requirements of the stakeholders throughout the process.

Moreover, each of these progressions has to be made for two distinct environments: the existing environment (referred to as the baseline in the ADM) and the target environment. The architect must develop pertinent architecture views of both the Baseline Architecture and the Target Architecture. This provides the context for the gap analysis at the end of Phases B, C, and D of the ADM, which establishes the elements of the Baseline Architecture to be carried forward and the elements to be added, removed, or replaced.

This whole process is explained in the TOGAF Standard — ADM Techniques.

##### 3.2.2 Architecture View Creation Process

As mentioned above, the TOGAF framework encourages but does not mandate the use of ISO/IEC/IEEE 42010: 2011. The following description therefore covers both the situation where ISO/IEC/IEEE 42010: 2011 has been adopted and where it has not.

ISO/IEC/IEEE 42010: 2011 itself does not require any specific process for developing architecture viewpoints or creating views from them. Where ISO/IEC/IEEE 42010: 2011 has been adopted and become well-established practice within an organization, it will often be possible to create the required views for a particular architecture by following these steps:

1. Refer to an existing librar y of architecture viewpoints

2. Select the appropriate architecture viewpoints (based on the stakeholders and concerns that need to be covered by views)

3. Generate views of the system by using the selected architecture viewpoints as templates

This approach can be expected to bring the following benefits:

- Less wor k for the architects (because the architecture viewpoints have already been
defined and therefore the views can be created faster)

- Better comprehensibility for stakeholders (because the architecture viewpoints are already
familiar)

- Greater confidence in the validity of the views (because their architecture viewpoints have
a known track record)

However, situations can always arise in which an architecture view is needed for which no appropriate architecture viewpoint has been predefined. This is also the situation, of course, when an organization has not yet incorporated ISO/IEC/IEEE 42010: 2011 into its architecture practice and established a librar y of architecture viewpoints.

In each case, the architect may choose to develop a new architecture viewpoint that will cover the outstanding need, and then generate an architecture view from it. (This is ISO/IEC/IEEE 42010: 2011 recommended practice.) Alternatively, a more pragmatic approach can be equally successful: the architect can create an ad hoc architecture view for a specific system and later consider whether a generalized form of the implicit architecture viewpoint should be defined explicitly and saved in a librar y, so that it can be re-used. (This is one way of establishing a librar y of architecture viewpoints initially.)

Whatever the context, the architect should be aware that every architecture view has an

## 3.2.1 General Guidelines

#### 3.2 Developing Architecture Views in the ADM

##### 3.2.1 General Guidelines

The choice of which particular architecture views to develop is one of the key decisions that the architect has to make.

The architect has a responsibility for ensuring the completeness (fitness-for-purpose) of the architecture, in terms of adequately addressing all the pertinent concerns of its stakeholders; and the integrity of the architecture, in terms of connecting all the various views to each other, satisfactorily reconciling the conflicting concerns of different stakeholders, and showing the trade-offs made in so doing (as between security and performance, for example).

The choice has to be constrained by considerations of practicality, and by the principle of fitness- for-purpose (i.e., the architecture should be developed only to the point at which it is fit-for- purpose, and not reiterated ad infinitum as an academic exercise).

As explained in the TOGAF Standard — Architecture Development Method, the development of architecture views is an iterative process. The typical progression is from business to technology, using a technique such as business scenarios (see the TOGAF® Series Guide: Business

![Image extraite page 44](./images/image-004.jpeg)

## 3.2.2 Architecture View Creation Process

Scenarios) to properly identify all pertinent concerns; and from high-level overview to lower-level detail, continually referring back to the concerns and requirements of the stakeholders throughout the process.

Moreover, each of these progressions has to be made for two distinct environments: the existing environment (referred to as the baseline in the ADM) and the target environment. The architect must develop pertinent architecture views of both the Baseline Architecture and the Target Architecture. This provides the context for the gap analysis at the end of Phases B, C, and D of the ADM, which establishes the elements of the Baseline Architecture to be carried forward and the elements to be added, removed, or replaced.

This whole process is explained in the TOGAF Standard — ADM Techniques.

##### 3.2.2 Architecture View Creation Process

As mentioned above, the TOGAF framework encourages but does not mandate the use of ISO/IEC/IEEE 42010: 2011. The following description therefore covers both the situation where ISO/IEC/IEEE 42010: 2011 has been adopted and where it has not.

ISO/IEC/IEEE 42010: 2011 itself does not require any specific process for developing architecture viewpoints or creating views from them. Where ISO/IEC/IEEE 42010: 2011 has been adopted and become well-established practice within an organization, it will often be possible to create the required views for a particular architecture by following these steps:

1. Refer to an existing librar y of architecture viewpoints

2. Select the appropriate architecture viewpoints (based on the stakeholders and concerns that need to be covered by views)

3. Generate views of the system by using the selected architecture viewpoints as templates

This approach can be expected to bring the following benefits:

- Less wor k for the architects (because the architecture viewpoints have already been
defined and therefore the views can be created faster)

- Better comprehensibility for stakeholders (because the architecture viewpoints are already
familiar)

- Greater confidence in the validity of the views (because their architecture viewpoints have
a known track record)

However, situations can always arise in which an architecture view is needed for which no appropriate architecture viewpoint has been predefined. This is also the situation, of course, when an organization has not yet incorporated ISO/IEC/IEEE 42010: 2011 into its architecture practice and established a librar y of architecture viewpoints.

In each case, the architect may choose to develop a new architecture viewpoint that will cover the outstanding need, and then generate an architecture view from it. (This is ISO/IEC/IEEE 42010: 2011 recommended practice.) Alternatively, a more pragmatic approach can be equally successful: the architect can create an ad hoc architecture view for a specific system and later consider whether a generalized form of the implicit architecture viewpoint should be defined explicitly and saved in a librar y, so that it can be re-used. (This is one way of establishing a librar y of architecture viewpoints initially.)

Whatever the context, the architect should be aware that every architecture view has an

## 3.3 Views, Tools, and Languages

architecture viewpoint, at least implicitly, and that defining the architecture viewpoint in a systematic way (as recommended by ISO/IEC/IEEE 42010: 2011) will help in assessing its effectiveness; i.e., does the architecture viewpoint cover the relevant stakeholder concerns?

#### 3.3 Views, Tools, and Languages

The need for architecture views, and the process of developing them following the ADM, is explained above. This section describes the relationships between architecture views, the tools used to develop and analyze them, and a standard language enabling interoperability between the tools.

##### 3.3.1 Overview

In order to achieve the goals of completeness and integrity in an architecture, architecture views are usually developed, visualized, communicated, and managed using a tool.

In the current state of the market, different tools normally have to be used to develop and analyze different views of the architecture. It is highly desirable that an Architecture Description be encoded in a standard language, to enable a standard approach to the description of architecture semantics and their re-use among different tools.

An architecture viewpoint is also normally developed, visualized, communicated, and managed using a tool, and it is also highly desirable that standard architecture viewpoints (i.e., templates or schemas) be developed, so that different tools that deal in the same views can interoperate, the fundamental elements of an architecture can be re-used, and the Architecture Description can be shared among tools.

Issues relating to the evaluation of tools for architecture wor k are discussed in detail in the TOGAF Standard — Architecture Development Method.

#### 3.4 Architecture Views and Architecture Viewpoints

##### 3.4.1 Example of Architecture Views and Architecture Viewpoints

To illustrate the concepts of architecture views and architecture viewpoints, consider the example of a ver y simple airpor t system with two different stakeholders: the pilot and the air traffic controller.

One architecture view can be developed from the architecture viewpoint of the pilot, which addresses the pilot’s concerns. Equally, another architecture view can be developed from the architecture viewpoint of the air traffic controller. Neither architecture view completely describes the system in its entirety, because the architecture viewpoint of each stakeholder constrains (and reduces) how each sees the overall system.

The architecture viewpoint of the pilot comprises some concerns that are not relevant to the controller, such as passengers and fuel, while the architecture viewpoint of the controller comprises some concerns not relevant to the pilot, such as other planes. There are also elements shared between the two architecture viewpoints, such as the communication model between the pilot and the controller, and the vital information about the plane itself.

An architecture viewpoint is a model (or description) of the information contained in a view. In

Architectural Artifacts Architecture Views and Architecture Viewpoints

our example, one architecture viewpoint is the description of how the pilot sees the system, and the other architecture viewpoint is how the controller sees the system.

Pilots describe the system from their perspective, using a model of their position and vector toward or away from the runway. All pilots use this model, and the model has a specific language that is used to capture information and populate the model.

Controllers describe the system differently, using a model of the airspace and the locations and vectors of aircraft within the airspace. Again, all controllers use a common language derived from the common model in order to capture and communicate information per tinent to their architecture viewpoint.

Fortunately, when controllers talk with pilots, they use a common communication language. (In other words, the models representing their individual architecture viewpoints partially intersect.) Part of this common language is about location and vectors of aircraft, and is essential to safety.

So, in essence, each architecture viewpoint is an abstract model of how all the stakeholders of a particular type — all pilots, or all controllers — view the airpor t system.

Tools exist to assist stakeholders, especially when they are interacting with complex models such as the model of an airspace, or the model of air flight.

The interface to the human user of a tool is typically close to the model and language associated with the architecture viewpoint. The unique tools of the pilot are fuel, altitude, speed, and location indicators. The main tool of the controller is radar. The common tool is a radio.

To summar ize from the above example, we can see that an architecture view can subset the system through the perspective of the stakeholder, such as the pilot versus the controller. This subset can be described by an abstract model called an architecture viewpoint, such as an air flight versus an air space model. This description of the architecture view is documented in a partially specialized language, such as "pilot-speak" versus "controller-speak". Tools are used to assist the stakeholders, and they interface with each other in terms of the language derived from the architecture viewpoint ("pilot-speak" versus’ "controller-speak").

When stakeholders use common tools, such as the radio contact between pilot and controller, a common language is essential.

##### 3.4.2 Architecture Views and Architecture Viewpoints in Enterprise Architecture

Now let us map this example to the Enterprise Architecture. Consider two stakeholders in a new small computing system: the users and the developers.

The users of the system have an architecture viewpoint that reflects their concerns when interacting with the system, and the developers of the system have a different architecture viewpoint. Architecture views that are developed to address either of the two architecture viewpoints are unlikely to exhaustively describe the whole system, because each perspective reduces how each sees the system.

The architecture viewpoint of the user is comprised of all the ways in which the user interacts with the system, not seeing any details such as applications or Database Management Systems (DBMS).

The architecture viewpoint of the developer is one of productivity and tools, and doesn’t include things such as actual live data and connections with consumers.

However, there are things that are shared, such as descriptions of the processes that are

## 3.3.1 Overview

architecture viewpoint, at least implicitly, and that defining the architecture viewpoint in a systematic way (as recommended by ISO/IEC/IEEE 42010: 2011) will help in assessing its effectiveness; i.e., does the architecture viewpoint cover the relevant stakeholder concerns?

#### 3.3 Views, Tools, and Languages

The need for architecture views, and the process of developing them following the ADM, is explained above. This section describes the relationships between architecture views, the tools used to develop and analyze them, and a standard language enabling interoperability between the tools.

##### 3.3.1 Overview

In order to achieve the goals of completeness and integrity in an architecture, architecture views are usually developed, visualized, communicated, and managed using a tool.

In the current state of the market, different tools normally have to be used to develop and analyze different views of the architecture. It is highly desirable that an Architecture Description be encoded in a standard language, to enable a standard approach to the description of architecture semantics and their re-use among different tools.

An architecture viewpoint is also normally developed, visualized, communicated, and managed using a tool, and it is also highly desirable that standard architecture viewpoints (i.e., templates or schemas) be developed, so that different tools that deal in the same views can interoperate, the fundamental elements of an architecture can be re-used, and the Architecture Description can be shared among tools.

Issues relating to the evaluation of tools for architecture wor k are discussed in detail in the TOGAF Standard — Architecture Development Method.

#### 3.4 Architecture Views and Architecture Viewpoints

##### 3.4.1 Example of Architecture Views and Architecture Viewpoints

To illustrate the concepts of architecture views and architecture viewpoints, consider the example of a ver y simple airpor t system with two different stakeholders: the pilot and the air traffic controller.

One architecture view can be developed from the architecture viewpoint of the pilot, which addresses the pilot’s concerns. Equally, another architecture view can be developed from the architecture viewpoint of the air traffic controller. Neither architecture view completely describes the system in its entirety, because the architecture viewpoint of each stakeholder constrains (and reduces) how each sees the overall system.

The architecture viewpoint of the pilot comprises some concerns that are not relevant to the controller, such as passengers and fuel, while the architecture viewpoint of the controller comprises some concerns not relevant to the pilot, such as other planes. There are also elements shared between the two architecture viewpoints, such as the communication model between the pilot and the controller, and the vital information about the plane itself.

An architecture viewpoint is a model (or description) of the information contained in a view. In

## 3.4 Architecture Views and Architecture Viewpoints

architecture viewpoint, at least implicitly, and that defining the architecture viewpoint in a systematic way (as recommended by ISO/IEC/IEEE 42010: 2011) will help in assessing its effectiveness; i.e., does the architecture viewpoint cover the relevant stakeholder concerns?

#### 3.3 Views, Tools, and Languages

The need for architecture views, and the process of developing them following the ADM, is explained above. This section describes the relationships between architecture views, the tools used to develop and analyze them, and a standard language enabling interoperability between the tools.

##### 3.3.1 Overview

In order to achieve the goals of completeness and integrity in an architecture, architecture views are usually developed, visualized, communicated, and managed using a tool.

In the current state of the market, different tools normally have to be used to develop and analyze different views of the architecture. It is highly desirable that an Architecture Description be encoded in a standard language, to enable a standard approach to the description of architecture semantics and their re-use among different tools.

An architecture viewpoint is also normally developed, visualized, communicated, and managed using a tool, and it is also highly desirable that standard architecture viewpoints (i.e., templates or schemas) be developed, so that different tools that deal in the same views can interoperate, the fundamental elements of an architecture can be re-used, and the Architecture Description can be shared among tools.

Issues relating to the evaluation of tools for architecture wor k are discussed in detail in the TOGAF Standard — Architecture Development Method.

#### 3.4 Architecture Views and Architecture Viewpoints

##### 3.4.1 Example of Architecture Views and Architecture Viewpoints

To illustrate the concepts of architecture views and architecture viewpoints, consider the example of a ver y simple airpor t system with two different stakeholders: the pilot and the air traffic controller.

One architecture view can be developed from the architecture viewpoint of the pilot, which addresses the pilot’s concerns. Equally, another architecture view can be developed from the architecture viewpoint of the air traffic controller. Neither architecture view completely describes the system in its entirety, because the architecture viewpoint of each stakeholder constrains (and reduces) how each sees the overall system.

The architecture viewpoint of the pilot comprises some concerns that are not relevant to the controller, such as passengers and fuel, while the architecture viewpoint of the controller comprises some concerns not relevant to the pilot, such as other planes. There are also elements shared between the two architecture viewpoints, such as the communication model between the pilot and the controller, and the vital information about the plane itself.

An architecture viewpoint is a model (or description) of the information contained in a view. In

Architectural Artifacts Architecture Views and Architecture Viewpoints

our example, one architecture viewpoint is the description of how the pilot sees the system, and the other architecture viewpoint is how the controller sees the system.

Pilots describe the system from their perspective, using a model of their position and vector toward or away from the runway. All pilots use this model, and the model has a specific language that is used to capture information and populate the model.

Controllers describe the system differently, using a model of the airspace and the locations and vectors of aircraft within the airspace. Again, all controllers use a common language derived from the common model in order to capture and communicate information per tinent to their architecture viewpoint.

Fortunately, when controllers talk with pilots, they use a common communication language. (In other words, the models representing their individual architecture viewpoints partially intersect.) Part of this common language is about location and vectors of aircraft, and is essential to safety.

So, in essence, each architecture viewpoint is an abstract model of how all the stakeholders of a particular type — all pilots, or all controllers — view the airpor t system.

Tools exist to assist stakeholders, especially when they are interacting with complex models such as the model of an airspace, or the model of air flight.

The interface to the human user of a tool is typically close to the model and language associated with the architecture viewpoint. The unique tools of the pilot are fuel, altitude, speed, and location indicators. The main tool of the controller is radar. The common tool is a radio.

To summar ize from the above example, we can see that an architecture view can subset the system through the perspective of the stakeholder, such as the pilot versus the controller. This subset can be described by an abstract model called an architecture viewpoint, such as an air flight versus an air space model. This description of the architecture view is documented in a partially specialized language, such as "pilot-speak" versus "controller-speak". Tools are used to assist the stakeholders, and they interface with each other in terms of the language derived from the architecture viewpoint ("pilot-speak" versus’ "controller-speak").

When stakeholders use common tools, such as the radio contact between pilot and controller, a common language is essential.

##### 3.4.2 Architecture Views and Architecture Viewpoints in Enterprise Architecture

Now let us map this example to the Enterprise Architecture. Consider two stakeholders in a new small computing system: the users and the developers.

The users of the system have an architecture viewpoint that reflects their concerns when interacting with the system, and the developers of the system have a different architecture viewpoint. Architecture views that are developed to address either of the two architecture viewpoints are unlikely to exhaustively describe the whole system, because each perspective reduces how each sees the system.

The architecture viewpoint of the user is comprised of all the ways in which the user interacts with the system, not seeing any details such as applications or Database Management Systems (DBMS).

The architecture viewpoint of the developer is one of productivity and tools, and doesn’t include things such as actual live data and connections with consumers.

However, there are things that are shared, such as descriptions of the processes that are

## 3.4.1 Example of Architecture Views and Architecture Viewpoints

architecture viewpoint, at least implicitly, and that defining the architecture viewpoint in a systematic way (as recommended by ISO/IEC/IEEE 42010: 2011) will help in assessing its effectiveness; i.e., does the architecture viewpoint cover the relevant stakeholder concerns?

#### 3.3 Views, Tools, and Languages

The need for architecture views, and the process of developing them following the ADM, is explained above. This section describes the relationships between architecture views, the tools used to develop and analyze them, and a standard language enabling interoperability between the tools.

##### 3.3.1 Overview

In order to achieve the goals of completeness and integrity in an architecture, architecture views are usually developed, visualized, communicated, and managed using a tool.

In the current state of the market, different tools normally have to be used to develop and analyze different views of the architecture. It is highly desirable that an Architecture Description be encoded in a standard language, to enable a standard approach to the description of architecture semantics and their re-use among different tools.

An architecture viewpoint is also normally developed, visualized, communicated, and managed using a tool, and it is also highly desirable that standard architecture viewpoints (i.e., templates or schemas) be developed, so that different tools that deal in the same views can interoperate, the fundamental elements of an architecture can be re-used, and the Architecture Description can be shared among tools.

Issues relating to the evaluation of tools for architecture wor k are discussed in detail in the TOGAF Standard — Architecture Development Method.

#### 3.4 Architecture Views and Architecture Viewpoints

##### 3.4.1 Example of Architecture Views and Architecture Viewpoints

To illustrate the concepts of architecture views and architecture viewpoints, consider the example of a ver y simple airpor t system with two different stakeholders: the pilot and the air traffic controller.

One architecture view can be developed from the architecture viewpoint of the pilot, which addresses the pilot’s concerns. Equally, another architecture view can be developed from the architecture viewpoint of the air traffic controller. Neither architecture view completely describes the system in its entirety, because the architecture viewpoint of each stakeholder constrains (and reduces) how each sees the overall system.

The architecture viewpoint of the pilot comprises some concerns that are not relevant to the controller, such as passengers and fuel, while the architecture viewpoint of the controller comprises some concerns not relevant to the pilot, such as other planes. There are also elements shared between the two architecture viewpoints, such as the communication model between the pilot and the controller, and the vital information about the plane itself.

An architecture viewpoint is a model (or description) of the information contained in a view. In

## 3.4.2 Architecture Views and Architecture Viewpoints in Enterprise Architecture

Architectural Artifacts Architecture Views and Architecture Viewpoints

our example, one architecture viewpoint is the description of how the pilot sees the system, and the other architecture viewpoint is how the controller sees the system.

Pilots describe the system from their perspective, using a model of their position and vector toward or away from the runway. All pilots use this model, and the model has a specific language that is used to capture information and populate the model.

Controllers describe the system differently, using a model of the airspace and the locations and vectors of aircraft within the airspace. Again, all controllers use a common language derived from the common model in order to capture and communicate information per tinent to their architecture viewpoint.

Fortunately, when controllers talk with pilots, they use a common communication language. (In other words, the models representing their individual architecture viewpoints partially intersect.) Part of this common language is about location and vectors of aircraft, and is essential to safety.

So, in essence, each architecture viewpoint is an abstract model of how all the stakeholders of a particular type — all pilots, or all controllers — view the airpor t system.

Tools exist to assist stakeholders, especially when they are interacting with complex models such as the model of an airspace, or the model of air flight.

The interface to the human user of a tool is typically close to the model and language associated with the architecture viewpoint. The unique tools of the pilot are fuel, altitude, speed, and location indicators. The main tool of the controller is radar. The common tool is a radio.

To summar ize from the above example, we can see that an architecture view can subset the system through the perspective of the stakeholder, such as the pilot versus the controller. This subset can be described by an abstract model called an architecture viewpoint, such as an air flight versus an air space model. This description of the architecture view is documented in a partially specialized language, such as "pilot-speak" versus "controller-speak". Tools are used to assist the stakeholders, and they interface with each other in terms of the language derived from the architecture viewpoint ("pilot-speak" versus’ "controller-speak").

When stakeholders use common tools, such as the radio contact between pilot and controller, a common language is essential.

##### 3.4.2 Architecture Views and Architecture Viewpoints in Enterprise Architecture

Now let us map this example to the Enterprise Architecture. Consider two stakeholders in a new small computing system: the users and the developers.

The users of the system have an architecture viewpoint that reflects their concerns when interacting with the system, and the developers of the system have a different architecture viewpoint. Architecture views that are developed to address either of the two architecture viewpoints are unlikely to exhaustively describe the whole system, because each perspective reduces how each sees the system.

The architecture viewpoint of the user is comprised of all the ways in which the user interacts with the system, not seeing any details such as applications or Database Management Systems (DBMS).

The architecture viewpoint of the developer is one of productivity and tools, and doesn’t include things such as actual live data and connections with consumers.

However, there are things that are shared, such as descriptions of the processes that are

## 3.4.3 Need for a Common Language and Interoperable Tools for Architecture Description

Architecture Views and Architecture Viewpoints Architectural Artifacts

enabled by the system and/or communications protocols set up for users to communicate problems directly to development.

In this example, one architecture viewpoint is the description of how the user sees the system, and the other architecture viewpoint is how the developer sees the system. Users describe the system from their perspective, using a model of availability, response time, and access to information. All users of the system use this model, and the model has a specific language.

Developers describe the system differently than users, using a model of software connected to hardware distributed over a networ k, etc. However, there are many types of developers (database, security, etc.) of the system, and they do not have a common language derived from the model.

##### 3.4.3 Need for a Common Language and Interoperable Tools for Architecture
Description

Tools exist for both users and developers. Tools such as online help are there specifically for users, and attempt to use the language of the user. Many different tools exist for different types of developers, but they suffer from the lack of a common language that is required to bring the system together. It is difficult, if not impossible, in the current state of the tools market to have one tool interoperate with another tool.

Issues relating to the evaluation of tools for architecture wor k are discussed in detail in the TOGAF Standard — Architecture Development Method.

#### 3.5 Conclusions

This section attempts to deal with views in a structured manner, but this is by no means a complete treatise on views.

In general, the TOGAF framework embraces the concepts and definitions presented in ISO/IEC/IEEE 42010: 2011, specifically the concepts that help guide the development of an architecture view and make the architecture view actionable. These concepts can be summar ized as:

- Selecting a key stakeholder

- Understanding their concerns and generalizing/documenting those concerns

- Understanding how to model and deal with those concerns

## 3.5 Conclusions

Architecture Views and Architecture Viewpoints Architectural Artifacts

enabled by the system and/or communications protocols set up for users to communicate problems directly to development.

In this example, one architecture viewpoint is the description of how the user sees the system, and the other architecture viewpoint is how the developer sees the system. Users describe the system from their perspective, using a model of availability, response time, and access to information. All users of the system use this model, and the model has a specific language.

Developers describe the system differently than users, using a model of software connected to hardware distributed over a networ k, etc. However, there are many types of developers (database, security, etc.) of the system, and they do not have a common language derived from the model.

##### 3.4.3 Need for a Common Language and Interoperable Tools for Architecture
Description

Tools exist for both users and developers. Tools such as online help are there specifically for users, and attempt to use the language of the user. Many different tools exist for different types of developers, but they suffer from the lack of a common language that is required to bring the system together. It is difficult, if not impossible, in the current state of the tools market to have one tool interoperate with another tool.

Issues relating to the evaluation of tools for architecture wor k are discussed in detail in the TOGAF Standard — Architecture Development Method.

#### 3.5 Conclusions

This section attempts to deal with views in a structured manner, but this is by no means a complete treatise on views.

In general, the TOGAF framework embraces the concepts and definitions presented in ISO/IEC/IEEE 42010: 2011, specifically the concepts that help guide the development of an architecture view and make the architecture view actionable. These concepts can be summar ized as:

- Selecting a key stakeholder

- Understanding their concerns and generalizing/documenting those concerns

- Understanding how to model and deal with those concerns

## 3.6 Architectural Artifacts by ADM Phase

#### 3.6 Architectural Artifacts by ADM Phase

Catalog, Matrix, and Diagram Concept

The Enterprise Metamodel is used as a technique to structure architectural information in an ordered way so that it can be processed to meet the stakeholder needs. The majority of architecture stakeholders do not actually need to know what the architecture metamodel is and are only concerned with specific issues, such as "what functionality does this application suppor t?", "which processes will be impacted by this project?", etc. In order to meet the needs of these stakeholders, the TOGAF concepts of building blocks, catalogs, matrices, and diagrams are used.

Building blocks are entities of a particular type within the metamodel (for example, a business service called "Purchase Order"). Building blocks carry metadata according to the metamodel, which supports query and analysis. For example, business services have a metadata attribute for owner, which allows a stakeholder to query all business services owned by a particular organization. Building blocks may also include dependent or contained entities as appropriate to the context of the architecture (for example, a business service called "Purchase Order" may implicitly include a number of processes, data entities, application components, etc.).

Catalogs are lists of building blocks of a specific type, or of related types, that are used for governance or reference purposes (for example, an organization chart, showing locations and actors). As with building blocks, catalogs carry metadata according to the metamodel, which suppor ts quer y and analysis.

Matr ices are grids that show relationships between two or more model entities. Matr ices are used to represent relationships that are list-based rather than graphical in their usage (for example, a CRUD matr ix showing which applications Create, Read, Update, and Delete a particular type of data is difficult to represent visually).

Diagrams are renderings of architectural content in a graphical format to allow stakeholders to retr ieve the required information. Diagrams can also be used as a technique for graphically populating architecture content or for checking the completeness of information that has been collected. The TOGAF Content Framework defines a set of architecture diagrams to be created (e.g., organization chart). Each of these diagrams may be created several times for an architecture with different style or content coverage to suit stakeholder concerns.

Building blocks, catalogs, matrices, and diagrams are all concepts that are well supported by leading Enterprise Architecture tools. In environments where tools are used to model the architecture, such tools typically support mechanisms to search, filter, and query the Architecture Repository.

On-demand querying of the Architecture Repository (such as the business service ownership example mentioned above) can be used to generate ad hoc catalogs, matrices, and diagrams of the architecture. As this type of query is by nature required to be flexible, it is therefore not restr icted or defined within the Enterprise Metamodel.

The interactions between metamodel, building blocks, diagrams, and stakeholders are shown in Metamodel.

Architectural Artifacts by ADM Phase Architectural Artifacts

![Image extraite page 50](./images/image-005.jpeg)

Architectural Artifacts Architectural Artifacts by ADM Phase

The recommended artifacts for production in each ADM phase are as follows.

3.6.1

The following describes catalogs, matrices, and diagrams that may be created within the Preliminary Phase, as descr ibed in the TOGAF Standard — Architecture Development Method.

Principles Catalog

The Principles catalog captures principles of the Business and Architecture Principles that descr ibe what a "good" solution or architecture should look like. Principles are used to evaluate and agree an outcome for architecture decision points. Principles are also used as a tool to assist in architectural governance of change initiatives.

The Principles catalog contains the following metamodel entities:

- Pr inciple

![Image extraite page 51](./images/image-006.png)

Architectural Artifacts by ADM Phase Architectural Artifacts

##### 3.6.2 Phase A: Architecture Vision

The following describes catalogs, matrices, and diagrams that may be created within Phase A (Architecture Vision) as described in the TOGAF Standard — Architecture Development Method.

Stakeholder Catalog

The purpose of the Stakeholder catalog is to identify the stakeholders for the architecture engagement, their influence over the engagement, and their key questions, issues, or concerns that must be addressed by the architecture framework.

Understanding stakeholders and their requirements allows an architect to focus effort in areas that meet the needs of stakeholders (see the TOGAF Standard — ADM Techniques).

Due to the potentially sensitive nature of stakeholder mapping information and the fact that the Architecture Vision phase is intended to be conducted using informal modeling techniques, no specific metamodel entities will be used to generate a Stakeholder catalog.

A Value Chain diagram provides a high-level orientation view of an enterprise and how it interacts with the outside wor ld. In contrast to the more formal organization map developed within Phase B (Business Architecture), the Value Chain diagram focuses on presentational impact.

The purpose of this diagram is to quickly on-board and align stakeholders for a particular change initiative, so that all participants understand the high-level functional and organizational context of the architecture engagement.

A Solution Concept diagram provides a high-level orientation of the solution that is envisaged in order to meet the objectives of the architecture engagement. In contrast to the more formal and detailed architecture diagrams developed in the following phases, the solution concept represents a "pencil sketch" of the expected solution at the outset of the engagement.

This diagram may embody key objectives, requirements, and constraints for the engagement and also highlight wor k areas to be investigated in more detail with formal architecture modeling.

Its purpose is to quickly on-board and align stakeholders for a particular change initiative, so that all participants understand what the architecture engagement is seeking to achieve and how it is expected that a particular solution approach will meet the needs of the enterprise.

A model describing the rationale for how an enterprise creates, delivers, and captures value.

Architectural Artifacts Architectural Artifacts by ADM Phase

A diagram that shows the business capabilities that an enterprise needs to meet its purposes.

A diagram representing an end-to-end collection of value-adding activities that create an overall result for a customer, stakeholder, or end user.

##### 3.6.3 Phase B: Business Architecture

The following describes catalogs, matrices, and diagrams that may be created within Phase B (Business Architecture) as described in the TOGAF Standard — Architecture Development Method.

Organization/Actor Catalog

The purpose of the Organization/Actor catalog is to capture a definitive listing of all participants that interact with IT, including users and owners of IT systems.

The Organization/Actor catalog can be referenced when developing requirements in order to test for completeness.

For example, requirements for an application that services customers can be tested for completeness by verifying exactly which customer types need to be supported and whether there are any particular requirements or restrictions for user types.

The Organization/Actor catalog contains the following metamodel entities:

- Organization Unit

- Actor

- Location (may be included in this catalog if an independent Location catalog is not
maintained)

Driver/Goal/Objective Catalog

The purpose of the Driver/Goal/Objective catalog is to provide a cross-organizational reference of how an organization meets its drivers in practical terms through goals, objectives, and (optionally) measures.

Publishing a definitive breakdown of drivers, goals, and objectives allows change initiatives within the enterprise to identify synergies across the organization (e.g., multiple organizations attempting to achieve similar objectives), which in turn allow stakeholders to be identified and related change initiatives to be aligned or consolidated.

The Driver/Goal/Objective catalog contains the following metamodel entities:

- Organization Unit

- Driver

- Goal

- Objective

Architectural Artifacts by ADM Phase Architectural Artifacts

- Measure (may optionally be included)

Role Catalog

The purpose of the Role catalog is to provide a listing of all authorization levels or zones within an enterprise. Frequently, application security or behavior is defined against locally understood concepts of authorization that create complex and unexpected consequences when combined on the user desktop.

If roles are defined, understood, and aligned across organizations and applications, this allows for a more seamless user exper ience and generally more secure applications, as administrators do not need to resort to wor karounds in order to enable users to carry out their jobs.

In addition to supporting security definition for the enterprise, the Role catalog also forms a key input to identifying organizational change management impacts, defining job functions, and executing end-user training.

As each role implies access to a number of business functions, if any of these business functions are impacted then change management will be required, organizational responsibilities may need to be redefined, and retraining may be needed.

The Role catalog contains the following metamodel entities:

- Role

Business Service/Function Catalog

The purpose of the Business Service/Function catalog is to provide a functional decomposition in a form that can be filtered, reported on, and queried, as a supplement to graphical Functional Decomposition diagrams.

The Business Service/Function catalog can be used to identify capabilities of an organization and to understand the level that governance is applied to the functions of an organization. This functional decomposition can be used to identify new capabilities required to support business change or may be used to determine the scope of change initiatives, applications, or technology components.

The Business Service/Function catalog contains the following metamodel entities:

- Organization Unit

- Business Function

- Business Service

- Application Service (may optionally be included here)

Location Catalog

The Location catalog provides a listing of all locations where an enterprise carr ies out business operations or houses architecturally relevant assets, such as data centers or end-user computing equipment.

Maintaining a definitive list of locations allows change initiatives to quickly define a location scope and to test for completeness when assessing current landscapes or proposed target solutions. For example, a project to upgrade desktop operating systems will need to identify all locations where desktop operating systems are deployed.

Similarly, when new systems are being implemented a diagram of locations is essential in order

Architectural Artifacts Architectural Artifacts by ADM Phase

to develop appropriate deployment strategies that comprehend both user and application location and identify location-related issues, such as internationalization, localization, timezone impacts on availability, distance impacts on latency, networ k impacts on bandwidth, and access.

The Location catalog contains the following metamodel entities:

- Location

Process/Event/Control/Product Catalog

The Process/Event/Control/Product catalog provides a hierarchy of processes, events that tr igger processes, outputs from processes, and controls applied to the execution of processes. This catalog provides a supplement to any Process Flow diagrams that are created and allows an enterprise to filter, repor t, and query across organizations and processes to identify scope, commonality, or impact.

For example, the Process/Event/Control/Product catalog allows an enterprise to see relationships of processes to sub-processes in order to identify the full chain of impacts resulting from changing a high-level process.

The Process/Event/Control/Product catalog contains the following metamodel entities:

- Process

- Event

- Control

- Product

Contract/Measure Catalog

The Contract/Measure catalog provides a listing of all agreed service contracts and the measures attached to those contracts. It forms the master list of service levels agreed to across the enterprise.

The Contract/Measure catalog contains the following metamodel entities:

- Business Service

- Application Service (optionally)

- Contract

- Measure

A listing of abilities that a business may possess to achieve specific purposes.

A listing of end-to-end collections of value-adding activities that create an overall result for a customer, stakeholder, or end user.

Architectural Artifacts by ADM Phase Architectural Artifacts

A listing of end-to-end collections of the different stages for the value-adding activities that create an overall result for customer, stakeholder, or end user.

The Value Stream Stages catalog includes the following metamodel entities:

- Business Capability

- Value Stream

This catalog contains the name and unambiguous description of all elements contained in or interacting with the Enterprise Architecture.

Optional information could include element enterprise synonyms, abbreviations/acronyms, and relationships with other elements. This catalog provides the semantics to be used by all analysts (e.g., business, information, and system) for their architecture products, including information/data models, and evolves throughout the ADM.

The purpose of this matrix is to depict the relationship interactions between organizations and business functions across the enterprise.

Understanding business interaction of an enterprise is important as it helps to highlight value chain and dependencies across organizations.

The Business Interaction matrix shows the following metamodel entities and relationships:

- Organization

- Business Function

- Business Service

- Business Service communicates with Business Service relationships

- Business Service is dependent on Business Service relationships

Actor/Role Matrix

The purpose of this matrix is to show which actors perform which roles, suppor ting definition of security and skills requirements.

Understanding Actor-to-Role relationships is a key suppor ting tool in definition of training needs, user security settings, and organizational change management.

The Actor/Role matrix shows the following metamodel entities and relationships:

- Actor

- Role

- Actor performs Role relationships

Architectural Artifacts Architectural Artifacts by ADM Phase

Value Stream/Capability Matrix

The purpose of this matrix is to show the capabilities required to support each stage of a value stream.

Strategy/Capability Matrix

The purpose of this matrix is to show the capabilities required to support specific strategy statements.

Capability/Organization Matrix

The purpose of this matrix is to show the organization elements that implement each capability. The Capability/Organization matrix includes the following metamodel entities:

- Business Capability

- Value Stream

- Organization Unit

A Business Footpr int diagram descr ibes the links between business goals, organizational units, business functions, and services, and maps these functions to the technical components deliver ing the required capability.

A Business Footpr int diagram provides a clear traceability between a technical component and the business goal that it satisfies, while also demonstrating ownership of the services identified.

A Business Footpr int diagram demonstrates only the key facts linking organization unit functions to deliver y services and is utilized as a communication platform for senior-level (CxO) stakeholders.

Business Service/Information Diagram

The Business Service/Information diagram shows the information needed to support one or more business services. The Business Service/Information diagram shows what data is consumed by or produced by a business service and may also show the source of information.

The Business Service/Information diagram shows an initial representation of the information present within the architecture and therefore forms a basis for elaboration and refinement within Phase C (Data Architecture).

The purpose of the Functional Decomposition diagram is to show on a single page the capabilities of an organization that are relevant to the consideration of an architecture. By examining the capabilities of an organization from a functional perspective, it is possible to quickly develop models of what the organization does without being dragged into extended debate on how the organization does it.

Once a basic Functional Decomposition diagram has been developed, it becomes possible to layer heat maps on top of this diagram to show scope and decisions. For example, the capabilities to be implemented in different phases of a change program.

Architectural Artifacts by ADM Phase Architectural Artifacts

This diagram shows the possible state transitions of a business product, from its creation or receipt to its sale, disposal, or destruction.

The product may be a product of any kind (physical, software, or service).

Goal/Objective/Business Service Diagram

The purpose of a Goal/Objective/Business Service diagram is to define the ways in which a business service contributes to the achievement of a business vision or strategy.

Business services are associated with the drivers, goals, objectives, and measures that they suppor t, allowing the enterprise to understand which business services contribute to similar aspects of business performance. The Goal/Objective/Business Service diagram also provides qualitative input on what constitutes high performance for a particular business service.

A Business Use-Case diagram displays the relationships between consumers and providers of business services. Business services are consumed by actors or other business services and the Business Use-Case diagram provides added richness in describing business capability by illustrating how and when that capability is used.

The purpose of the Business Use-Case diagram is to help to describe and validate the interaction between actors and their roles to processes and functions. As the architecture progresses, the use-case can evolve from the business level to include data, application, and technology details. Architectural business use-cases can also be re-used in systems design work.

An Organization Decomposition diagram descr ibes the links between actor, roles, and location within an organization tree.

An organization map should provide a chain of command of owners and decision-makers in the organization. Although it is not the intent of the Organization Decomposition diagram to link goal to organization, it should be possible to intuitively link the goals to the stakeholders from the Organization Decomposition diagram.

The purpose of the Process Flow diagram is to depict all models and mappings related to the process metamodel entity.

Process Flow diagrams show sequential flow of control between activities and may utilize swim- lane techniques to represent ownership and realization of process steps. For example, the application that supports a process step may be shown as a swim-lane.

In addition to showing a sequence of activity, process flows can also be used to detail the controls that apply to a process, the events that trigger or result from completion of a process, and also the products that are generated from process execution.

Process Flow diagrams are useful in elaborating the architecture with subject specialists, as they allow the specialist to describe "how the job is done" for a particular function. Through this process, each process step can become a more fine-grained function and can then in turn be elaborated as a process.

Architectural Artifacts Architectural Artifacts by ADM Phase

The purpose of the Business Event diagram is to depict the relationship between events and process.

Cer tain ev ents — such as arrival of certain information (e.g., customer submits sales order) or a cer tain point in time (e.g., end of fiscal quarter) — cause wor k and certain actions need to be under taken within the business. These are often referred to as "business events" or simply "events" and are considered as triggers for a process. It is important to note that the event has to tr igger a process and generate a business response or result.

A diagram that shows the business capabilities that an enterprise needs to meet its purposes.

Business capabilities may be decomposed into sub-capabilities.

A diagram representing an end-to-end collection of value-adding activities that create an overall result for a customer, stakeholder, or end user.

The value stream map includes the following metamodel entities:

- Business Capability

- Value Stream

Organization Map

A diagram showing the relationships between the primary entities that make up the enterprise, its partners, and stakeholders.

Information Map

A collection of information concepts and their relationships to one another. Information concepts, in effect, reflect the business vocabular y; e.g., client, account, or product. Mapping information in the Business Architecture starts with listing those elements that matter most to the business as well as how they are described in business terms.

##### 3.6.4 Phase C: Data Architecture

The following describes catalogs, matrices, and diagrams that may be created within Phase C (Data Architecture) as described in the TOGAF Standard — Architecture Development Method.

Data Entity/Data Component Catalog

This catalog identifies and maintains a list of the data used across the enterprise, relating data entities to data components showing how data entities are structured.

Its purpose is to:

- Identify all data used in the enterprise

- Encourage effective data use

The Data Entity/Data Component catalog contains the following metamodel entities:

Architectural Artifacts by ADM Phase Architectural Artifacts

- Data Entity

- Logical Data Component

- Physical Data Component

Data Entity/Business Function Matrix

The purpose of the Data Entity/Business Function matrix is to depict the relationship between data entities and business functions within the enterprise. Business functions are supported by business services with explicitly defined boundaries and will be supported and realized by business processes. The mapping of the Data Entity-Business Function relationship enables the following to take place:

- Assign ownership of data entities to organizations

- Understand the data and information exchange requirements business services

- Suppor t the gap analysis and determine whether any data entities are missing and need to
be created

- Define application of origin, application of record, and application of reference for data
entities

- Enable development of data governance programs across the enterprise (establish data
steward, develop data standards pertinent to the business function, etc.)

The Data Entity/Business Function matrix shows the following entities and relationships:

- Data Entity

- Business Function

- Data Entity relationship to owning Organization Unit

Application/Data Matrix

The purpose of the Application/Data matrix is to depict the relationship between applications (i.e., application components) and the data entities that are accessed and updated by them.

Applications will create, read, update, and delete specific data entities that are associated with them. For example, a Customer Relationship Management (CRM) application will create, read, update, and delete customer entity information.

The data entities in a package/packaged services environment can be classified as master data, reference data, transactional data, content data, and historical data. Applications that operate on the data entities include transactional applications, information management applications, and business warehouse applications.

The mapping of the Application Component-Data Entity relationship is an important step as it enables the following to take place:

- Assign access of data to specific applications in the organization

- Understand the degree of data duplication within different applications, and the scale of the
data lifecycle

- Understand where the same data is updated by different applications

Architectural Artifacts Architectural Artifacts by ADM Phase

- Suppor t the gap analysis and determine whether any of the applications are missing and
as a result need to be created

The Application/Data matrix is a two-dimensional table with Logical Application Component on one axis and Data Entity on the other axis.

The key purpose of the Conceptual Data diagram is to depict the relationships between critical data entities within the enterprise. This diagram is developed to address the concerns of business stakeholders.

Techniques used include:

- Entity relationship models

- Simplified UML class diagrams

The key purpose of the Logical Data diagram is to show logical views of the relationships between critical data entities within the enterprise. This diagram is developed to address the concerns of:

- Application developers

- Database designers

The purpose of the Data Dissemination diagram is to show the relationship between data entity, business service, and application components. The diagram shows how the logical entities are to be physically realized by application components. This allows effective sizing to be carried out and the IT footprint to be refined. Moreover, by assigning business value to data, an indication of the business criticality of application components can be gained.

Additionally, the diagram may show data replication and application ownership of the master reference for data. In this instance, it can show two copies and the master-copy relationship between them. This diagram can include services; that is, services encapsulate data and they reside in an application, or services that reside on an application and access data encapsulated within the application.

This diagram shows which data is accessed by which roles, organization units, and applications. It may be shown as a diagram or presented as a matrix.

Its purpose is to:

- Demonstrate compliance with data privacy laws and regulations

- Show security threats arising as a result of data access

- Show which parties outside of the organization have access to data

- Show security measures applied to data access

Architectural Artifacts by ADM Phase Architectural Artifacts

This diagram shows how data is extracted from baseline or source location(s) and loaded into target location(s). It may show where data is transformed and/or cleansed on the way. In Phase C of the ADM, the diagram is likely to be at an overview level. Later, it may be elaborated to show which source data items map to which target data items.

The Data Lifecycle diagram is an essential part of managing business data throughout its lifecycle from conception until disposal within the constraints of the business process.

The data is considered as an entity in its own right, decoupled from business process and activity. Each change in state is represented on the diagram which may include the event or rules that trigger that change in state.

The separation of data from process allows common data requirements to be identified which enables resource sharing to be achieved more effectively.

##### 3.6.5 Phase C: Application Architecture

The following describes catalogs, matrices, and diagrams that may be created within Phase C (Application Architecture) as described in the TOGAF Standard — Architecture Development Method.

Application Por tfolio Catalog

The purpose of this catalog is to identify and maintain a list of all the applications in the enterprise. This list helps to define the horizontal scope of change initiatives that may impact particular kinds of applications. An agreed Application Por tfolio allows a standard set of applications to be defined and governed.

The Application Por tfolio catalog provides a foundation on which to base the remaining matrices and diagrams. It is typically the start point of the Application Architecture phase.

The Application Por tfolio catalog contains the following metamodel entities:

- Application Service

- Logical Application Component

- Physical Application Component

Interface Catalog

The purpose of the Interface catalog is to scope and document the interfaces between applications to enable the overall dependencies between applications to be scoped as early as possible.

Applications will create, read, update, and delete data within other applications; this will be achieved by some kind of interface, whether via a batch file that is loaded periodically, a direct connection to another application’s database, or via some form of API or web service.

The mapping of the Application Component-Application Component entity relationship is an important step as it enables the following to take place:

Architectural Artifacts Architectural Artifacts by ADM Phase

- Understand the degree of interaction between applications, identifying those that are
central in terms of their dependencies on other applications

- Understand the number and types of interfaces between applications

- Understand the degree of duplication of interfaces between applications

- Identify the potential for simplification of interfaces when considering the target Application
Portfolio

- Suppor t the gap analysis and determine whether any of the applications are missing and
as a result need to be created

The Interface catalog contains the following metamodel entities:

- Logical Application Component

- Physical Application Component

- Application communicates with application relationship

Application/Organization Matrix

The purpose of this matrix is to depict the relationship between applications and organizational units within the enterprise.

Business operations are performed by organizational units. Some of the operations and services performed by those organizational units will be supported by applications. The mapping of the Application Component-Organization Unit relationship is an important step as it enables the following to take place:

- Assign usage of applications to the organization units that perform business operations

- Understand the application support requirements of the business services and processes
carr ied out by an organization unit

- Suppor t the gap analysis and determine whether any of the applications are missing and
as a result need to be created

- Define the application set used by a particular organization unit

The Application/Organization matrix is a two-dimensional table with Logical/Physical Application Component on one axis and Organization Unit on the other axis.

The relationship between these two entities is a composite of a number of metamodel relationships that need validating:

- Organization Units own Ser vices

- Actors that belong to Organization Units use Ser vices

- Ser vices are realized by Logical/Physical Application Components

Architectural Artifacts by ADM Phase Architectural Artifacts

Role/Application Matrix

The purpose of the Role/Application matrix is to depict the relationship between applications and the business roles that use them within the enterprise.

People in an organization interact with applications. Dur ing this interaction, these people assume a specific role to perform a task; for example, product buyer.

The mapping of the Application Component-Role relationship is an important step as it enables the following to take place:

- Assign usage of applications to the specific roles in the organization

- Understand the application security requirements of the business services and processes
suppor ting the function, and check these are in line with current policy

- Suppor t the gap analysis and determine whether any of the applications are missing and
as a result need to be created

- Define the application set used by a particular business role; essential in any move to role-
based computing

The Role/Application matrix is a two-dimensional table with Logical Application Component on one axis and Role on the other axis.

Application/Function Matrix

The purpose of the Application/Function matrix is to depict the relationship between applications and business functions within the enterprise.

Business functions are performed by organizational units. Some of the business functions and services will be supported by applications. The mapping of the Application Component-Function relationship is an important step as it enables the following to take place:

- Assign usage of applications to the business functions that are supported by them

- Understand the application support requirements of the business services and processes
carr ied out

- Suppor t the gap analysis and determine whether any of the applications are missing and
as a result need to be created

- Define the application set used by a particular business function

The Application/Function matrix is a two-dimensional table with Logical Application Component on one axis and Function on the other axis.

The relationship between these two entities is a composite of a number of metamodel relationships that need validating:

- Function is bounded by Ser vice

- Ser vices are realized by Logical/Physical Application Components

Architectural Artifacts Architectural Artifacts by ADM Phase

The purpose of the Application Interaction matrix is to depict communications relationships between applications.

The mapping of the application interactions shows in matrix form the equivalent of the Interface Catalog or an Application Communication diagram.

The Application Interaction matrix is a two-dimensional table with Application Service, Logical Application Component, and Physical Application Component on both the rows and the columns of the table.

The relationships depicted by this matrix include:

- Application Service consumes Application Service

- Logical Application Component communicates with Logical Application Component

- Physical Application Component communicates with Physical Application Component

The purpose of the Application Communication diagram is to depict all models and mappings related to communication between applications in the metamodel entity.

It shows application components and interfaces between components. Interfaces may be associated with data entities where appropriate. Applications may be associated with business services where appropriate. Communication should be logical and should only show intermediary technology where it is architecturally relevant.

Application and User Location Diagram

The Application and User Location diagram shows the geographical distribution of applications. It can be used to show where applications are used by the end user; the distribution of where the host application is executed and/or delivered in thin client scenarios; the distribution of where applications are developed, tested, and released; etc.

Analysis can reveal opportunities for rationalization, as well as duplication and/or gaps.

The purpose of this diagram is to clearly depict the business locations from which business users typically interact with the applications, but also the hosting location of the application infrastr ucture.

The diagram enables:

- Identification of the number of package instances needed to sufficiently support the user
population that may be spread out geographically

- Estimation of the number and type of user licenses for the package or other software

- Estimation of the level of suppor t needed for the users and the location of the support
center

- Selection of system management tools, str ucture, and management system required to
suppor t the enterprise users/customers/partners both locally and remotely

- Appropr iate planning for the technological components of the business, namely server
sizing and networ k bandwidth, etc.

Architectural Artifacts by ADM Phase Architectural Artifacts

- Performance considerations while implementing application and technology architecture
solutions

Users typically interact with applications in a variety of ways; for example:

- To suppor t the operations of the business day-to-day

- To participate in the execution of a business process

- To access information (look-up, read)

- To dev elop the application

- To administer and maintain the application

An Application Use-Case diagram displays the relationships between consumers and providers of application services. Application services are consumed by actors or other application services and the Application Use-Case diagram provides added richness in describing application functionality by illustrating how and when that functionality is used.

The purpose of the Application Use-Case diagram is to help to describe and validate the interaction between actors and their roles with applications. As the architecture progresses, the use-case can evolve from functional information to include technical realization detail.

Application use-cases can also be re-used in more detailed systems design wor k.

The Enterprise Manageability diagram shows how one or more applications interact with application and technology components that support the operational management of a solution.

This diagram is really a filter on the Application Communication diagram, specifically for enterprise management class software.

Analysis can reveal duplication and gaps, and opportunities in the IT service management operation of an organization.

Process/Application Realization Diagram

The purpose of the Process/Application Realization diagram is to clearly depict the sequence of ev ents when multiple applications are involved in executing a business process.

It enhances the Application Communication diagram by augmenting it with any sequencing constraints, and hand-off points between batch and real-time processing.

It would identify complex sequences that could be simplified, and identify possible rationalization points in the architecture in order to provide more timely information to business users. It may also identify process efficiency improvements that may reduce interaction traffic between applications.

Architectural Artifacts Architectural Artifacts by ADM Phase

The Software Engineering diagram breaks applications into packages, modules, services, and operations from a development perspective.

It enables more detailed impact analysis when planning migration stages, and analyzing oppor tunities and solutions.

It is ideal for application development teams and application management teams when managing complex dev elopment environments.

The Application Migration diagram identifies application migration from baseline to target application components. It enables a more accurate estimation of migration costs by showing precisely which applications and interfaces need to be mapped between migration stages.

It would identify temporar y applications, staging areas, and the infrastr ucture required to support migrations (for example, parallel run environments, etc).

The Software Distribution diagram shows how application software is structured and distributed across the estate. It is useful in systems upgrade or application consolidation projects.

This diagram shows how physical applications are distributed across physical technology and the location of that technology.

This enables a clear view of how the software is hosted, but also enables managed operations staff to understand how that application software is maintained once installed.

##### 3.6.6 Phase D: Technology Architecture

The following section describes catalogs, matrices, and diagrams that may be created within Phase D (Technology Architecture) as described in the TOGAF Standard — Architecture Development Method.

The Technology Standards catalog documents the agreed standards for technology across the enterprise covering technologies, and versions, the technology lifecycles, and the refresh cycles for the technology.

Depending upon the organization, this may also include location or business domain-specific standards information.

This catalog provides a snapshot of the enterprise standard technologies that are or can be deployed, and also helps identify the discrepancies across the enterprise.

The Technology Standards catalog contains the following metamodel entities:

- Technology Service

- Logical Technology Component

Architectural Artifacts by ADM Phase Architectural Artifacts

- Physical Technology Component

If technology standards are currently in place, apply these to the Technology Por tfolio catalog to gain a baseline view of compliance with technology standards.

Technology Por tfolio Catalog

The purpose of this catalog is to identify and maintain a list of all the technology in use across the enterprise, including hardware, infrastr ucture software, and application software. An agreed technology portfolio supports the lifecycle management of technology products and versions and also forms the basis for the definition of technology standards.

The Technology Por tfolio catalog provides a foundation on which to base the remaining matrices and diagrams. It is typically the start point of the Technology Architecture phase.

Technology registries and repositories also provide input into this catalog from a baseline and target perspective.

Technologies in the catalog should be classified against the defined taxonomy in use in the enterprise, such as the TOGAF TRM — see the TOGAF® Series Guide: The TOGAF® Technical Reference Model (TRM) — adapted as necessary to fit the classification of technology products in use.

The Technology Por tfolio catalog contains the following metamodel entities:

- Technology Service

- Logical Technology Component

- Physical Technology Component

Application/Technology Matrix

The Application/Technology matrix documents the mapping of applications to technology platform.

This matrix should be aligned with and complement one or more platform decomposition diagrams.

The Application/Technology matrix shows:

- Logical/Physical Application Components

- Ser vices, Logical Technology Components, and Physical Technology Components

- Physical Technology Component realizes Physical Application Component relationships

Environments and Locations Diagram

The Environments and Locations diagram depicts which locations host which applications, identifies what technologies and/or applications are used at which locations, and finally identifies the locations from which business users typically interact with the applications.

This diagram should also show the existence and location of different deployment environments, including non-production environments, such as development and pre-production.

Architectural Artifacts Architectural Artifacts by ADM Phase

The Platform Decomposition diagram depicts the technology platform that supports the operations of the Information Systems Architecture. The diagram covers all aspects of the infrastr ucture platform and provides an overview of the enterprise’s technology platform. The diagram can be expanded to map the technology platform to appropriate application components within a specific functional or process area. This diagram may show specification details, such as product versions, number of CPUs, etc. or simply could be an informal "eye- chart" providing an overview of the technical environment.

The diagram should clearly show the enterprise applications. The technology platform for each application area can further be decomposed as follows:

- Hardware:

- Logical Technology Components (with attributes)

- Physical Technology Components (with attributes)

- Software:

- Logical Technology Components (with attributes)

- Physical Technology Components (with attributes)

Depending upon the scope of the Enterprise Architecture wor k, additional technology cross- platform information (e.g., communications, telco, and video information) may be addressed.

Processing Diagram

The Processing diagram focuses on deployable units of code/configuration and how these are deployed onto the technology platform. A deployment unit represents the grouping of business capability, service, or application components. The Processing diagram addresses the following:

- Which set of application components need to be grouped to form a deployment unit

- How one deployment unit connects/interacts with another (LAN, WAN, and the applicable
protocols)

- How application configuration and usage patterns generate load or capacity requirements
for different technology components

The organization and grouping of deployment units depends on separation concerns of the presentation, business logic, and data store layers and service-level requirements of the components. For example, the presentation layer deployment unit is grouped based on the following:

- Application components that provide user interface or user access functions

- Application components that are differentiated by location and user roles

There are several considerations to determine how application components are grouped together. Each deployment unit is made up of sub-units, such as:

- Installation: part that holds the executable code or package configuration (in case of
packages)

- Execution: application component with its associated state at run time

Architectural Artifacts by ADM Phase Architectural Artifacts

- Persistence: data that represents the persistent state of the application component

Finally, these deployment units are deployed on either dedicated or shared technology components (wor kstation, web ser ver, application server, or database server, etc.). It is important to note that technology processing can influence and have implications on the services definition and granular ity.

Networked Computing/Hardware Diagram

Star ting with the transformation to client-server systems from mainframes and later with the advent of e-Business and J2EE, large enterprises moved predominantly into a highly networ k- based distributed networ k computing environment with firewalls and demilitarized zones. Currently, most of the applications have a web front-end and, looking at the deployment architecture of these applications, it is ver y common to find three distinct layers in the networ k landscape; namely a web presentation layer, a business logic or application layer, and a back- end data store layer. It is common practice for applications to be deployed and hosted in a shared and common infrastr ucture environment.

So it becomes highly critical to document the mapping between logical applications and the technology components (e.g., server) that supports the application both in the development and production environments. The purpose of this diagram is to show the "as deployed" logical view of logical application components in a distributed networ k computing environment. The diagram is useful for the following reasons:

- Enable understanding of which application is deployed where in the distributed networ k
computing environment

- Establishing authorization, security, and access to these technology components

- Understand the Technology Architecture that supports the applications during problem
resolution and troubleshooting

- Isolate performance problems encountered by applications, determine whether it is
application code-related or technology platform-related, and perform necessary upgrade to specific physical technology components

- Identify areas of optimization as and when newer technologies are available which will
ev entually reduce cost

- Enable application/technology auditing and prove compliance with enterprise technology
standards

- Ser ve as an important tool to introduce changes to the Technology Architecture, thereby
suppor ting effective change management

- Establish traceability and changing application end-point address while moving application
either from a shared environment to a dedicated environment or vice versa

The scope of the diagram can be appropriately defined to cover a specific application, business function, or the entire enterprise. If chosen to be developed at the enterprise level, then the networ k computing landscape can be depicted in an application-agnostic way as well.

Architectural Artifacts Architectural Artifacts by ADM Phase

Network and Communications Diagram

The Network and Communications diagram descr ibes the means of communication — the method of sending and receiving information — between these assets in the Technology Architecture; insofar as the selection of package solutions in the preceding architectures put specific requirements on the communications between the applications.

The Network and Communications diagram will take logical connections between client and ser ver components and identify networ k boundar ies and networ k infrastr ucture required to physically implement those connections. It does not describe the information format or content, but will address protocol and capacity issues.

##### 3.6.7 Phase E: Opportunities and Solutions

The following section describes catalogs, matrices, and diagrams that may be created within Phase E (Opportunities & Solutions) as described in the TOGAF Standard — Architecture Development Method.

A Project Context diagram shows the scope of a work package to be implemented as a part of a broader transformation roadmap. The Project Context diagram links a work package to the organizations, functions, services, processes, applications, data, and technology that will be added, removed, or impacted by the project.

The Project Context diagram is also a valuable tool for project portfolio management and project mobilization.

Benefits Diagram

The Benefits diagram shows opportunities identified in an architecture definition, classified according to their relative size, benefit, and complexity. This diagram can be used by stakeholders to make selection, prior itization, and sequencing decisions on identified oppor tunities.

##### 3.6.8 Requirements Management

The following section describes catalogs, matrices, and diagrams that may be created within the Requirements Management phase as described in the TOGAF Standard — Architecture Development Method.

Requirements Catalog

The Requirements catalog captures things that the enterprise needs to do to meet its objectives. Requirements generated from architecture engagements are typically implemented through change initiatives identified and scoped during Phase E (Opportunities & Solutions). Requirements can also be used as a quality assurance tool to ensure that a particular architecture is fit-for-purpose (i.e., the architecture can meet all identified requirements).

The Requirements catalog contains the following metamodel entities:

Architectural Artifacts by ADM Phase Architectural Artifacts

- Requirement

- Assumption

- Constraint

- Gap

## 3.6.1 Preliminary Phase

Architectural Artifacts Architectural Artifacts by ADM Phase

The recommended artifacts for production in each ADM phase are as follows.

3.6.1

The following describes catalogs, matrices, and diagrams that may be created within the Preliminary Phase, as descr ibed in the TOGAF Standard — Architecture Development Method.

Principles Catalog

The Principles catalog captures principles of the Business and Architecture Principles that descr ibe what a "good" solution or architecture should look like. Principles are used to evaluate and agree an outcome for architecture decision points. Principles are also used as a tool to assist in architectural governance of change initiatives.

The Principles catalog contains the following metamodel entities:

- Principle

![Image extraite page 51](./images/image-006.png)

## 3.6.2 Phase A: Architecture Vision

Architectural Artifacts by ADM Phase Architectural Artifacts

##### 3.6.2 Phase A: Architecture Vision

The following describes catalogs, matrices, and diagrams that may be created within Phase A (Architecture Vision) as described in the TOGAF Standard — Architecture Development Method.

Stakeholder Catalog

The purpose of the Stakeholder catalog is to identify the stakeholders for the architecture engagement, their influence over the engagement, and their key questions, issues, or concerns that must be addressed by the architecture framework.

Understanding stakeholders and their requirements allows an architect to focus effort in areas that meet the needs of stakeholders (see the TOGAF Standard — ADM Techniques).

Due to the potentially sensitive nature of stakeholder mapping information and the fact that the Architecture Vision phase is intended to be conducted using informal modeling techniques, no specific metamodel entities will be used to generate a Stakeholder catalog.

A Value Chain diagram provides a high-level orientation view of an enterprise and how it interacts with the outside wor ld. In contrast to the more formal organization map developed within Phase B (Business Architecture), the Value Chain diagram focuses on presentational impact.

The purpose of this diagram is to quickly on-board and align stakeholders for a particular change initiative, so that all participants understand the high-level functional and organizational context of the architecture engagement.

A Solution Concept diagram provides a high-level orientation of the solution that is envisaged in order to meet the objectives of the architecture engagement. In contrast to the more formal and detailed architecture diagrams developed in the following phases, the solution concept represents a "pencil sketch" of the expected solution at the outset of the engagement.

This diagram may embody key objectives, requirements, and constraints for the engagement and also highlight wor k areas to be investigated in more detail with formal architecture modeling.

Its purpose is to quickly on-board and align stakeholders for a particular change initiative, so that all participants understand what the architecture engagement is seeking to achieve and how it is expected that a particular solution approach will meet the needs of the enterprise.

A model describing the rationale for how an enterprise creates, delivers, and captures value.

## 3.6.3 Phase B: Business Architecture

Architectural Artifacts Architectural Artifacts by ADM Phase

A diagram that shows the business capabilities that an enterprise needs to meet its purposes.

A diagram representing an end-to-end collection of value-adding activities that create an overall result for a customer, stakeholder, or end user.

##### 3.6.3 Phase B: Business Architecture

The following describes catalogs, matrices, and diagrams that may be created within Phase B (Business Architecture) as described in the TOGAF Standard — Architecture Development Method.

Organization/Actor Catalog

The purpose of the Organization/Actor catalog is to capture a definitive listing of all participants that interact with IT, including users and owners of IT systems.

The Organization/Actor catalog can be referenced when developing requirements in order to test for completeness.

For example, requirements for an application that services customers can be tested for completeness by verifying exactly which customer types need to be supported and whether there are any particular requirements or restrictions for user types.

The Organization/Actor catalog contains the following metamodel entities:

- Organization Unit

- Actor

- Location (may be included in this catalog if an independent Location catalog is not
maintained)

Driver/Goal/Objective Catalog

The purpose of the Driver/Goal/Objective catalog is to provide a cross-organizational reference of how an organization meets its drivers in practical terms through goals, objectives, and (optionally) measures.

Publishing a definitive breakdown of drivers, goals, and objectives allows change initiatives within the enterprise to identify synergies across the organization (e.g., multiple organizations attempting to achieve similar objectives), which in turn allow stakeholders to be identified and related change initiatives to be aligned or consolidated.

The Driver/Goal/Objective catalog contains the following metamodel entities:

- Organization Unit

- Driver

- Goal

- Objective

Architectural Artifacts by ADM Phase Architectural Artifacts

- Measure (may optionally be included)

Role Catalog

The purpose of the Role catalog is to provide a listing of all authorization levels or zones within an enterprise. Frequently, application security or behavior is defined against locally understood concepts of authorization that create complex and unexpected consequences when combined on the user desktop.

If roles are defined, understood, and aligned across organizations and applications, this allows for a more seamless user exper ience and generally more secure applications, as administrators do not need to resort to wor karounds in order to enable users to carry out their jobs.

In addition to supporting security definition for the enterprise, the Role catalog also forms a key input to identifying organizational change management impacts, defining job functions, and executing end-user training.

As each role implies access to a number of business functions, if any of these business functions are impacted then change management will be required, organizational responsibilities may need to be redefined, and retraining may be needed.

The Role catalog contains the following metamodel entities:

- Role

Business Service/Function Catalog

The purpose of the Business Service/Function catalog is to provide a functional decomposition in a form that can be filtered, reported on, and queried, as a supplement to graphical Functional Decomposition diagrams.

The Business Service/Function catalog can be used to identify capabilities of an organization and to understand the level that governance is applied to the functions of an organization. This functional decomposition can be used to identify new capabilities required to support business change or may be used to determine the scope of change initiatives, applications, or technology components.

The Business Service/Function catalog contains the following metamodel entities:

- Organization Unit

- Business Function

- Business Service

- Application Service (may optionally be included here)

Location Catalog

The Location catalog provides a listing of all locations where an enterprise carr ies out business operations or houses architecturally relevant assets, such as data centers or end-user computing equipment.

Maintaining a definitive list of locations allows change initiatives to quickly define a location scope and to test for completeness when assessing current landscapes or proposed target solutions. For example, a project to upgrade desktop operating systems will need to identify all locations where desktop operating systems are deployed.

Similarly, when new systems are being implemented a diagram of locations is essential in order

Architectural Artifacts Architectural Artifacts by ADM Phase

to develop appropriate deployment strategies that comprehend both user and application location and identify location-related issues, such as internationalization, localization, timezone impacts on availability, distance impacts on latency, networ k impacts on bandwidth, and access.

The Location catalog contains the following metamodel entities:

- Location

Process/Event/Control/Product Catalog

The Process/Event/Control/Product catalog provides a hierarchy of processes, events that tr igger processes, outputs from processes, and controls applied to the execution of processes. This catalog provides a supplement to any Process Flow diagrams that are created and allows an enterprise to filter, repor t, and query across organizations and processes to identify scope, commonality, or impact.

For example, the Process/Event/Control/Product catalog allows an enterprise to see relationships of processes to sub-processes in order to identify the full chain of impacts resulting from changing a high-level process.

The Process/Event/Control/Product catalog contains the following metamodel entities:

- Process

- Event

- Control

- Product

Contract/Measure Catalog

The Contract/Measure catalog provides a listing of all agreed service contracts and the measures attached to those contracts. It forms the master list of service levels agreed to across the enterprise.

The Contract/Measure catalog contains the following metamodel entities:

- Business Service

- Application Service (optionally)

- Contract

- Measure

A listing of abilities that a business may possess to achieve specific purposes.

A listing of end-to-end collections of value-adding activities that create an overall result for a customer, stakeholder, or end user.

Architectural Artifacts by ADM Phase Architectural Artifacts

A listing of end-to-end collections of the different stages for the value-adding activities that create an overall result for customer, stakeholder, or end user.

The Value Stream Stages catalog includes the following metamodel entities:

- Business Capability

- Value Stream

This catalog contains the name and unambiguous description of all elements contained in or interacting with the Enterprise Architecture.

Optional information could include element enterprise synonyms, abbreviations/acronyms, and relationships with other elements. This catalog provides the semantics to be used by all analysts (e.g., business, information, and system) for their architecture products, including information/data models, and evolves throughout the ADM.

The purpose of this matrix is to depict the relationship interactions between organizations and business functions across the enterprise.

Understanding business interaction of an enterprise is important as it helps to highlight value chain and dependencies across organizations.

The Business Interaction matrix shows the following metamodel entities and relationships:

- Organization

- Business Function

- Business Service

- Business Service communicates with Business Service relationships

- Business Service is dependent on Business Service relationships

Actor/Role Matrix

The purpose of this matrix is to show which actors perform which roles, suppor ting definition of security and skills requirements.

Understanding Actor-to-Role relationships is a key suppor ting tool in definition of training needs, user security settings, and organizational change management.

The Actor/Role matrix shows the following metamodel entities and relationships:

- Actor

- Role

- Actor performs Role relationships

Architectural Artifacts Architectural Artifacts by ADM Phase

Value Stream/Capability Matrix

The purpose of this matrix is to show the capabilities required to support each stage of a value stream.

Strategy/Capability Matrix

The purpose of this matrix is to show the capabilities required to support specific strategy statements.

Capability/Organization Matrix

The purpose of this matrix is to show the organization elements that implement each capability. The Capability/Organization matrix includes the following metamodel entities:

- Business Capability

- Value Stream

- Organization Unit

A Business Footpr int diagram descr ibes the links between business goals, organizational units, business functions, and services, and maps these functions to the technical components deliver ing the required capability.

A Business Footpr int diagram provides a clear traceability between a technical component and the business goal that it satisfies, while also demonstrating ownership of the services identified.

A Business Footpr int diagram demonstrates only the key facts linking organization unit functions to deliver y services and is utilized as a communication platform for senior-level (CxO) stakeholders.

Business Service/Information Diagram

The Business Service/Information diagram shows the information needed to support one or more business services. The Business Service/Information diagram shows what data is consumed by or produced by a business service and may also show the source of information.

The Business Service/Information diagram shows an initial representation of the information present within the architecture and therefore forms a basis for elaboration and refinement within Phase C (Data Architecture).

The purpose of the Functional Decomposition diagram is to show on a single page the capabilities of an organization that are relevant to the consideration of an architecture. By examining the capabilities of an organization from a functional perspective, it is possible to quickly develop models of what the organization does without being dragged into extended debate on how the organization does it.

Once a basic Functional Decomposition diagram has been developed, it becomes possible to layer heat maps on top of this diagram to show scope and decisions. For example, the capabilities to be implemented in different phases of a change program.

Architectural Artifacts by ADM Phase Architectural Artifacts

This diagram shows the possible state transitions of a business product, from its creation or receipt to its sale, disposal, or destruction.

The product may be a product of any kind (physical, software, or service).

Goal/Objective/Business Service Diagram

The purpose of a Goal/Objective/Business Service diagram is to define the ways in which a business service contributes to the achievement of a business vision or strategy.

Business services are associated with the drivers, goals, objectives, and measures that they suppor t, allowing the enterprise to understand which business services contribute to similar aspects of business performance. The Goal/Objective/Business Service diagram also provides qualitative input on what constitutes high performance for a particular business service.

A Business Use-Case diagram displays the relationships between consumers and providers of business services. Business services are consumed by actors or other business services and the Business Use-Case diagram provides added richness in describing business capability by illustrating how and when that capability is used.

The purpose of the Business Use-Case diagram is to help to describe and validate the interaction between actors and their roles to processes and functions. As the architecture progresses, the use-case can evolve from the business level to include data, application, and technology details. Architectural business use-cases can also be re-used in systems design work.

An Organization Decomposition diagram descr ibes the links between actor, roles, and location within an organization tree.

An organization map should provide a chain of command of owners and decision-makers in the organization. Although it is not the intent of the Organization Decomposition diagram to link goal to organization, it should be possible to intuitively link the goals to the stakeholders from the Organization Decomposition diagram.

The purpose of the Process Flow diagram is to depict all models and mappings related to the process metamodel entity.

Process Flow diagrams show sequential flow of control between activities and may utilize swim- lane techniques to represent ownership and realization of process steps. For example, the application that supports a process step may be shown as a swim-lane.

In addition to showing a sequence of activity, process flows can also be used to detail the controls that apply to a process, the events that trigger or result from completion of a process, and also the products that are generated from process execution.

Process Flow diagrams are useful in elaborating the architecture with subject specialists, as they allow the specialist to describe "how the job is done" for a particular function. Through this process, each process step can become a more fine-grained function and can then in turn be elaborated as a process.

## 3.6.4 Phase C: Data Architecture

Architectural Artifacts Architectural Artifacts by ADM Phase

The purpose of the Business Event diagram is to depict the relationship between events and process.

Cer tain ev ents — such as arrival of certain information (e.g., customer submits sales order) or a cer tain point in time (e.g., end of fiscal quarter) — cause wor k and certain actions need to be under taken within the business. These are often referred to as "business events" or simply "events" and are considered as triggers for a process. It is important to note that the event has to tr igger a process and generate a business response or result.

A diagram that shows the business capabilities that an enterprise needs to meet its purposes.

Business capabilities may be decomposed into sub-capabilities.

A diagram representing an end-to-end collection of value-adding activities that create an overall result for a customer, stakeholder, or end user.

The value stream map includes the following metamodel entities:

- Business Capability

- Value Stream

Organization Map

A diagram showing the relationships between the primary entities that make up the enterprise, its partners, and stakeholders.

Information Map

A collection of information concepts and their relationships to one another. Information concepts, in effect, reflect the business vocabular y; e.g., client, account, or product. Mapping information in the Business Architecture starts with listing those elements that matter most to the business as well as how they are described in business terms.

##### 3.6.4 Phase C: Data Architecture

The following describes catalogs, matrices, and diagrams that may be created within Phase C (Data Architecture) as described in the TOGAF Standard — Architecture Development Method.

Data Entity/Data Component Catalog

This catalog identifies and maintains a list of the data used across the enterprise, relating data entities to data components showing how data entities are structured.

Its purpose is to:

- Identify all data used in the enterprise

- Encourage effective data use

The Data Entity/Data Component catalog contains the following metamodel entities:

Architectural Artifacts by ADM Phase Architectural Artifacts

- Data Entity

- Logical Data Component

- Physical Data Component

Data Entity/Business Function Matrix

The purpose of the Data Entity/Business Function matrix is to depict the relationship between data entities and business functions within the enterprise. Business functions are supported by business services with explicitly defined boundaries and will be supported and realized by business processes. The mapping of the Data Entity-Business Function relationship enables the following to take place:

- Assign ownership of data entities to organizations

- Understand the data and information exchange requirements business services

- Suppor t the gap analysis and determine whether any data entities are missing and need to
be created

- Define application of origin, application of record, and application of reference for data
entities

- Enable development of data governance programs across the enterprise (establish data
steward, develop data standards pertinent to the business function, etc.)

The Data Entity/Business Function matrix shows the following entities and relationships:

- Data Entity

- Business Function

- Data Entity relationship to owning Organization Unit

Application/Data Matrix

The purpose of the Application/Data matrix is to depict the relationship between applications (i.e., application components) and the data entities that are accessed and updated by them.

Applications will create, read, update, and delete specific data entities that are associated with them. For example, a Customer Relationship Management (CRM) application will create, read, update, and delete customer entity information.

The data entities in a package/packaged services environment can be classified as master data, reference data, transactional data, content data, and historical data. Applications that operate on the data entities include transactional applications, information management applications, and business warehouse applications.

The mapping of the Application Component-Data Entity relationship is an important step as it enables the following to take place:

- Assign access of data to specific applications in the organization

- Understand the degree of data duplication within different applications, and the scale of the
data lifecycle

- Understand where the same data is updated by different applications

Architectural Artifacts Architectural Artifacts by ADM Phase

- Suppor t the gap analysis and determine whether any of the applications are missing and
as a result need to be created

The Application/Data matrix is a two-dimensional table with Logical Application Component on one axis and Data Entity on the other axis.

The key purpose of the Conceptual Data diagram is to depict the relationships between critical data entities within the enterprise. This diagram is developed to address the concerns of business stakeholders.

Techniques used include:

- Entity relationship models

- Simplified UML class diagrams

The key purpose of the Logical Data diagram is to show logical views of the relationships between critical data entities within the enterprise. This diagram is developed to address the concerns of:

- Application developers

- Database designers

The purpose of the Data Dissemination diagram is to show the relationship between data entity, business service, and application components. The diagram shows how the logical entities are to be physically realized by application components. This allows effective sizing to be carried out and the IT footprint to be refined. Moreover, by assigning business value to data, an indication of the business criticality of application components can be gained.

Additionally, the diagram may show data replication and application ownership of the master reference for data. In this instance, it can show two copies and the master-copy relationship between them. This diagram can include services; that is, services encapsulate data and they reside in an application, or services that reside on an application and access data encapsulated within the application.

This diagram shows which data is accessed by which roles, organization units, and applications. It may be shown as a diagram or presented as a matrix.

Its purpose is to:

- Demonstrate compliance with data privacy laws and regulations

- Show security threats arising as a result of data access

- Show which parties outside of the organization have access to data

- Show security measures applied to data access

## 3.6.5 Phase C: Application Architecture

Architectural Artifacts by ADM Phase Architectural Artifacts

This diagram shows how data is extracted from baseline or source location(s) and loaded into target location(s). It may show where data is transformed and/or cleansed on the way. In Phase C of the ADM, the diagram is likely to be at an overview level. Later, it may be elaborated to show which source data items map to which target data items.

The Data Lifecycle diagram is an essential part of managing business data throughout its lifecycle from conception until disposal within the constraints of the business process.

The data is considered as an entity in its own right, decoupled from business process and activity. Each change in state is represented on the diagram which may include the event or rules that trigger that change in state.

The separation of data from process allows common data requirements to be identified which enables resource sharing to be achieved more effectively.

##### 3.6.5 Phase C: Application Architecture

The following describes catalogs, matrices, and diagrams that may be created within Phase C (Application Architecture) as described in the TOGAF Standard — Architecture Development Method.

Application Por tfolio Catalog

The purpose of this catalog is to identify and maintain a list of all the applications in the enterprise. This list helps to define the horizontal scope of change initiatives that may impact particular kinds of applications. An agreed Application Por tfolio allows a standard set of applications to be defined and governed.

The Application Por tfolio catalog provides a foundation on which to base the remaining matrices and diagrams. It is typically the start point of the Application Architecture phase.

The Application Por tfolio catalog contains the following metamodel entities:

- Application Service

- Logical Application Component

- Physical Application Component

Interface Catalog

The purpose of the Interface catalog is to scope and document the interfaces between applications to enable the overall dependencies between applications to be scoped as early as possible.

Applications will create, read, update, and delete data within other applications; this will be achieved by some kind of interface, whether via a batch file that is loaded periodically, a direct connection to another application’s database, or via some form of API or web service.

The mapping of the Application Component-Application Component entity relationship is an important step as it enables the following to take place:

Architectural Artifacts Architectural Artifacts by ADM Phase

- Understand the degree of interaction between applications, identifying those that are
central in terms of their dependencies on other applications

- Understand the number and types of interfaces between applications

- Understand the degree of duplication of interfaces between applications

- Identify the potential for simplification of interfaces when considering the target Application
Portfolio

- Suppor t the gap analysis and determine whether any of the applications are missing and
as a result need to be created

The Interface catalog contains the following metamodel entities:

- Logical Application Component

- Physical Application Component

- Application communicates with application relationship

Application/Organization Matrix

The purpose of this matrix is to depict the relationship between applications and organizational units within the enterprise.

Business operations are performed by organizational units. Some of the operations and services performed by those organizational units will be supported by applications. The mapping of the Application Component-Organization Unit relationship is an important step as it enables the following to take place:

- Assign usage of applications to the organization units that perform business operations

- Understand the application support requirements of the business services and processes
carr ied out by an organization unit

- Suppor t the gap analysis and determine whether any of the applications are missing and
as a result need to be created

- Define the application set used by a particular organization unit

The Application/Organization matrix is a two-dimensional table with Logical/Physical Application Component on one axis and Organization Unit on the other axis.

The relationship between these two entities is a composite of a number of metamodel relationships that need validating:

- Organization Units own Ser vices

- Actors that belong to Organization Units use Ser vices

- Ser vices are realized by Logical/Physical Application Components

Architectural Artifacts by ADM Phase Architectural Artifacts

Role/Application Matrix

The purpose of the Role/Application matrix is to depict the relationship between applications and the business roles that use them within the enterprise.

People in an organization interact with applications. Dur ing this interaction, these people assume a specific role to perform a task; for example, product buyer.

The mapping of the Application Component-Role relationship is an important step as it enables the following to take place:

- Assign usage of applications to the specific roles in the organization

- Understand the application security requirements of the business services and processes
suppor ting the function, and check these are in line with current policy

- Suppor t the gap analysis and determine whether any of the applications are missing and
as a result need to be created

- Define the application set used by a particular business role; essential in any move to role-
based computing

The Role/Application matrix is a two-dimensional table with Logical Application Component on one axis and Role on the other axis.

Application/Function Matrix

The purpose of the Application/Function matrix is to depict the relationship between applications and business functions within the enterprise.

Business functions are performed by organizational units. Some of the business functions and services will be supported by applications. The mapping of the Application Component-Function relationship is an important step as it enables the following to take place:

- Assign usage of applications to the business functions that are supported by them

- Understand the application support requirements of the business services and processes
carr ied out

- Suppor t the gap analysis and determine whether any of the applications are missing and
as a result need to be created

- Define the application set used by a particular business function

The Application/Function matrix is a two-dimensional table with Logical Application Component on one axis and Function on the other axis.

The relationship between these two entities is a composite of a number of metamodel relationships that need validating:

- Function is bounded by Ser vice

- Ser vices are realized by Logical/Physical Application Components

Architectural Artifacts Architectural Artifacts by ADM Phase

The purpose of the Application Interaction matrix is to depict communications relationships between applications.

The mapping of the application interactions shows in matrix form the equivalent of the Interface Catalog or an Application Communication diagram.

The Application Interaction matrix is a two-dimensional table with Application Service, Logical Application Component, and Physical Application Component on both the rows and the columns of the table.

The relationships depicted by this matrix include:

- Application Service consumes Application Service

- Logical Application Component communicates with Logical Application Component

- Physical Application Component communicates with Physical Application Component

The purpose of the Application Communication diagram is to depict all models and mappings related to communication between applications in the metamodel entity.

It shows application components and interfaces between components. Interfaces may be associated with data entities where appropriate. Applications may be associated with business services where appropriate. Communication should be logical and should only show intermediary technology where it is architecturally relevant.

Application and User Location Diagram

The Application and User Location diagram shows the geographical distribution of applications. It can be used to show where applications are used by the end user; the distribution of where the host application is executed and/or delivered in thin client scenarios; the distribution of where applications are developed, tested, and released; etc.

Analysis can reveal opportunities for rationalization, as well as duplication and/or gaps.

The purpose of this diagram is to clearly depict the business locations from which business users typically interact with the applications, but also the hosting location of the application infrastr ucture.

The diagram enables:

- Identification of the number of package instances needed to sufficiently support the user
population that may be spread out geographically

- Estimation of the number and type of user licenses for the package or other software

- Estimation of the level of suppor t needed for the users and the location of the support
center

- Selection of system management tools, str ucture, and management system required to
suppor t the enterprise users/customers/partners both locally and remotely

- Appropr iate planning for the technological components of the business, namely server
sizing and networ k bandwidth, etc.

Architectural Artifacts by ADM Phase Architectural Artifacts

- Performance considerations while implementing application and technology architecture
solutions

Users typically interact with applications in a variety of ways; for example:

- To suppor t the operations of the business day-to-day

- To participate in the execution of a business process

- To access information (look-up, read)

- To dev elop the application

- To administer and maintain the application

An Application Use-Case diagram displays the relationships between consumers and providers of application services. Application services are consumed by actors or other application services and the Application Use-Case diagram provides added richness in describing application functionality by illustrating how and when that functionality is used.

The purpose of the Application Use-Case diagram is to help to describe and validate the interaction between actors and their roles with applications. As the architecture progresses, the use-case can evolve from functional information to include technical realization detail.

Application use-cases can also be re-used in more detailed systems design wor k.

The Enterprise Manageability diagram shows how one or more applications interact with application and technology components that support the operational management of a solution.

This diagram is really a filter on the Application Communication diagram, specifically for enterprise management class software.

Analysis can reveal duplication and gaps, and opportunities in the IT service management operation of an organization.

Process/Application Realization Diagram

The purpose of the Process/Application Realization diagram is to clearly depict the sequence of ev ents when multiple applications are involved in executing a business process.

It enhances the Application Communication diagram by augmenting it with any sequencing constraints, and hand-off points between batch and real-time processing.

It would identify complex sequences that could be simplified, and identify possible rationalization points in the architecture in order to provide more timely information to business users. It may also identify process efficiency improvements that may reduce interaction traffic between applications.

## 3.6.6 Phase D: Technology Architecture

Architectural Artifacts Architectural Artifacts by ADM Phase

The Software Engineering diagram breaks applications into packages, modules, services, and operations from a development perspective.

It enables more detailed impact analysis when planning migration stages, and analyzing oppor tunities and solutions.

It is ideal for application development teams and application management teams when managing complex dev elopment environments.

The Application Migration diagram identifies application migration from baseline to target application components. It enables a more accurate estimation of migration costs by showing precisely which applications and interfaces need to be mapped between migration stages.

It would identify temporar y applications, staging areas, and the infrastr ucture required to support migrations (for example, parallel run environments, etc).

The Software Distribution diagram shows how application software is structured and distributed across the estate. It is useful in systems upgrade or application consolidation projects.

This diagram shows how physical applications are distributed across physical technology and the location of that technology.

This enables a clear view of how the software is hosted, but also enables managed operations staff to understand how that application software is maintained once installed.

##### 3.6.6 Phase D: Technology Architecture

The following section describes catalogs, matrices, and diagrams that may be created within Phase D (Technology Architecture) as described in the TOGAF Standard — Architecture Development Method.

The Technology Standards catalog documents the agreed standards for technology across the enterprise covering technologies, and versions, the technology lifecycles, and the refresh cycles for the technology.

Depending upon the organization, this may also include location or business domain-specific standards information.

This catalog provides a snapshot of the enterprise standard technologies that are or can be deployed, and also helps identify the discrepancies across the enterprise.

The Technology Standards catalog contains the following metamodel entities:

- Technology Service

- Logical Technology Component

Architectural Artifacts by ADM Phase Architectural Artifacts

- Physical Technology Component

If technology standards are currently in place, apply these to the Technology Por tfolio catalog to gain a baseline view of compliance with technology standards.

Technology Por tfolio Catalog

The purpose of this catalog is to identify and maintain a list of all the technology in use across the enterprise, including hardware, infrastr ucture software, and application software. An agreed technology portfolio supports the lifecycle management of technology products and versions and also forms the basis for the definition of technology standards.

The Technology Por tfolio catalog provides a foundation on which to base the remaining matrices and diagrams. It is typically the start point of the Technology Architecture phase.

Technology registries and repositories also provide input into this catalog from a baseline and target perspective.

Technologies in the catalog should be classified against the defined taxonomy in use in the enterprise, such as the TOGAF TRM — see the TOGAF® Series Guide: The TOGAF® Technical Reference Model (TRM) — adapted as necessary to fit the classification of technology products in use.

The Technology Por tfolio catalog contains the following metamodel entities:

- Technology Service

- Logical Technology Component

- Physical Technology Component

Application/Technology Matrix

The Application/Technology matrix documents the mapping of applications to technology platform.

This matrix should be aligned with and complement one or more platform decomposition diagrams.

The Application/Technology matrix shows:

- Logical/Physical Application Components

- Ser vices, Logical Technology Components, and Physical Technology Components

- Physical Technology Component realizes Physical Application Component relationships

Environments and Locations Diagram

The Environments and Locations diagram depicts which locations host which applications, identifies what technologies and/or applications are used at which locations, and finally identifies the locations from which business users typically interact with the applications.

This diagram should also show the existence and location of different deployment environments, including non-production environments, such as development and pre-production.

Architectural Artifacts Architectural Artifacts by ADM Phase

The Platform Decomposition diagram depicts the technology platform that supports the operations of the Information Systems Architecture. The diagram covers all aspects of the infrastr ucture platform and provides an overview of the enterprise’s technology platform. The diagram can be expanded to map the technology platform to appropriate application components within a specific functional or process area. This diagram may show specification details, such as product versions, number of CPUs, etc. or simply could be an informal "eye- chart" providing an overview of the technical environment.

The diagram should clearly show the enterprise applications. The technology platform for each application area can further be decomposed as follows:

- Hardware:

- Logical Technology Components (with attributes)

- Physical Technology Components (with attributes)

- Software:

- Logical Technology Components (with attributes)

- Physical Technology Components (with attributes)

Depending upon the scope of the Enterprise Architecture wor k, additional technology cross- platform information (e.g., communications, telco, and video information) may be addressed.

Processing Diagram

The Processing diagram focuses on deployable units of code/configuration and how these are deployed onto the technology platform. A deployment unit represents the grouping of business capability, service, or application components. The Processing diagram addresses the following:

- Which set of application components need to be grouped to form a deployment unit

- How one deployment unit connects/interacts with another (LAN, WAN, and the applicable
protocols)

- How application configuration and usage patterns generate load or capacity requirements
for different technology components

The organization and grouping of deployment units depends on separation concerns of the presentation, business logic, and data store layers and service-level requirements of the components. For example, the presentation layer deployment unit is grouped based on the following:

- Application components that provide user interface or user access functions

- Application components that are differentiated by location and user roles

There are several considerations to determine how application components are grouped together. Each deployment unit is made up of sub-units, such as:

- Installation: part that holds the executable code or package configuration (in case of
packages)

- Execution: application component with its associated state at run time

Architectural Artifacts by ADM Phase Architectural Artifacts

- Persistence: data that represents the persistent state of the application component

Finally, these deployment units are deployed on either dedicated or shared technology components (wor kstation, web ser ver, application server, or database server, etc.). It is important to note that technology processing can influence and have implications on the services definition and granular ity.

Networked Computing/Hardware Diagram

Star ting with the transformation to client-server systems from mainframes and later with the advent of e-Business and J2EE, large enterprises moved predominantly into a highly networ k- based distributed networ k computing environment with firewalls and demilitarized zones. Currently, most of the applications have a web front-end and, looking at the deployment architecture of these applications, it is ver y common to find three distinct layers in the networ k landscape; namely a web presentation layer, a business logic or application layer, and a back- end data store layer. It is common practice for applications to be deployed and hosted in a shared and common infrastr ucture environment.

So it becomes highly critical to document the mapping between logical applications and the technology components (e.g., server) that supports the application both in the development and production environments. The purpose of this diagram is to show the "as deployed" logical view of logical application components in a distributed networ k computing environment. The diagram is useful for the following reasons:

- Enable understanding of which application is deployed where in the distributed networ k
computing environment

- Establishing authorization, security, and access to these technology components

- Understand the Technology Architecture that supports the applications during problem
resolution and troubleshooting

- Isolate performance problems encountered by applications, determine whether it is
application code-related or technology platform-related, and perform necessary upgrade to specific physical technology components

- Identify areas of optimization as and when newer technologies are available which will
ev entually reduce cost

- Enable application/technology auditing and prove compliance with enterprise technology
standards

- Ser ve as an important tool to introduce changes to the Technology Architecture, thereby
suppor ting effective change management

- Establish traceability and changing application end-point address while moving application
either from a shared environment to a dedicated environment or vice versa

The scope of the diagram can be appropriately defined to cover a specific application, business function, or the entire enterprise. If chosen to be developed at the enterprise level, then the networ k computing landscape can be depicted in an application-agnostic way as well.

## 3.6.7 Phase E: Opportunities and Solutions

Architectural Artifacts Architectural Artifacts by ADM Phase

Network and Communications Diagram

The Network and Communications diagram descr ibes the means of communication — the method of sending and receiving information — between these assets in the Technology Architecture; insofar as the selection of package solutions in the preceding architectures put specific requirements on the communications between the applications.

The Network and Communications diagram will take logical connections between client and ser ver components and identify networ k boundar ies and networ k infrastr ucture required to physically implement those connections. It does not describe the information format or content, but will address protocol and capacity issues.

##### 3.6.7 Phase E: Opportunities and Solutions

The following section describes catalogs, matrices, and diagrams that may be created within Phase E (Opportunities & Solutions) as described in the TOGAF Standard — Architecture Development Method.

A Project Context diagram shows the scope of a work package to be implemented as a part of a broader transformation roadmap. The Project Context diagram links a work package to the organizations, functions, services, processes, applications, data, and technology that will be added, removed, or impacted by the project.

The Project Context diagram is also a valuable tool for project portfolio management and project mobilization.

Benefits Diagram

The Benefits diagram shows opportunities identified in an architecture definition, classified according to their relative size, benefit, and complexity. This diagram can be used by stakeholders to make selection, prior itization, and sequencing decisions on identified oppor tunities.

##### 3.6.8 Requirements Management

The following section describes catalogs, matrices, and diagrams that may be created within the Requirements Management phase as described in the TOGAF Standard — Architecture Development Method.

Requirements Catalog

The Requirements catalog captures things that the enterprise needs to do to meet its objectives. Requirements generated from architecture engagements are typically implemented through change initiatives identified and scoped during Phase E (Opportunities & Solutions). Requirements can also be used as a quality assurance tool to ensure that a particular architecture is fit-for-purpose (i.e., the architecture can meet all identified requirements).

The Requirements catalog contains the following metamodel entities:

Architectural Artifacts by ADM Phase Architectural Artifacts

- Requirement

- Assumption

- Constraint

- Gap

## 3.6.8 Requirements Management

Architectural Artifacts Architectural Artifacts by ADM Phase

Network and Communications Diagram

The Network and Communications diagram descr ibes the means of communication — the method of sending and receiving information — between these assets in the Technology Architecture; insofar as the selection of package solutions in the preceding architectures put specific requirements on the communications between the applications.

The Network and Communications diagram will take logical connections between client and ser ver components and identify networ k boundar ies and networ k infrastr ucture required to physically implement those connections. It does not describe the information format or content, but will address protocol and capacity issues.

##### 3.6.7 Phase E: Opportunities and Solutions

The following section describes catalogs, matrices, and diagrams that may be created within Phase E (Opportunities & Solutions) as described in the TOGAF Standard — Architecture Development Method.

A Project Context diagram shows the scope of a work package to be implemented as a part of a broader transformation roadmap. The Project Context diagram links a work package to the organizations, functions, services, processes, applications, data, and technology that will be added, removed, or impacted by the project.

The Project Context diagram is also a valuable tool for project portfolio management and project mobilization.

Benefits Diagram

The Benefits diagram shows opportunities identified in an architecture definition, classified according to their relative size, benefit, and complexity. This diagram can be used by stakeholders to make selection, prior itization, and sequencing decisions on identified oppor tunities.

##### 3.6.8 Requirements Management

The following section describes catalogs, matrices, and diagrams that may be created within the Requirements Management phase as described in the TOGAF Standard — Architecture Development Method.

Requirements Catalog

The Requirements catalog captures things that the enterprise needs to do to meet its objectives. Requirements generated from architecture engagements are typically implemented through change initiatives identified and scoped during Phase E (Opportunities & Solutions). Requirements can also be used as a quality assurance tool to ensure that a particular architecture is fit-for-purpose (i.e., the architecture can meet all identified requirements).

The Requirements catalog contains the following metamodel entities:

Architectural Artifacts by ADM Phase Architectural Artifacts

- Requirement

- Assumption

- Constraint

- Gap
