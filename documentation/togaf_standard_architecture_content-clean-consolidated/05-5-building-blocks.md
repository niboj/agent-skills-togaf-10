# 5 Building Blocks

## Sommaire

- [5 Building Blocks](#5-building-blocks)
- [5.1 Overview](#5.1-overview)
- [5.2 Introduction to Building Blocks](#5.2-introduction-to-building-blocks)
- [5.2.1 Overview](#5.2.1-overview)
- [5.2.2 Generic Characteristics](#5.2.2-generic-characteristics)
- [5.2.3 Architecture Building Blocks](#5.2.3-architecture-building-blocks)
- [5.2.4 Solution Building Blocks](#5.2.4-solution-building-blocks)
- [5.3 Building Blocks and the ADM](#5.3-building-blocks-and-the-adm)
- [5.3.1 Basic Principles](#5.3.1-basic-principles)
- [5.3.2 Building Block Specification Process in the ADM](#5.3.2-building-block-specification-process-in-the-adm)

This chapter explains the concept of building blocks.

#### 5.1 Overview

This section is intended to explain and illustrate the concept of building blocks in architecture.

Following this overview, there are two main parts:

- Introduction to Building Blocks (see Section 5.2), discusses the general concepts of
building blocks, and explains the differences between ABBs and SBBs

- Building Blocks and the ADM (see Section 5.3), summarizes the stages at which building
block design and specification occurs within the TOGAF ADM

#### 5.2 Introduction to Building Blocks

This section is an introduction to the concept of building blocks.

##### 5.2.1 Overview

This section describes the character istics of building blocks. The use of building blocks in the ADM is described separately in Section 5.3.

##### 5.2.2 Generic Characteristics

Building blocks have gener ic character istics as follows:

- A building block is a package of functionality defined to meet the business needs across an
organization

- A building block nor mally has a type that corresponds to the metamodel (such as actor,
business service, application, or data entity)

- A building block has a defined boundary and is generally recognizable as "a thing" by
domain exper ts

- A building block may interoperate with other, inter-dependent building blocks.

- A good building block has the following character istics:

- It considers implementation and usage, and evolves to exploit technology and
standards

Introduction to Building Blocks Building Blocks

- It may be assembled from other building blocks

- It may be a subassembly of other building blocks

- Ideally a building block is re-usable and replaceable, and well specified

A building block’s boundar y and specification should be loosely coupled to its implementation; i.e., it should be possible to realize a building block in sev eral different ways without impacting the boundary or specification of the building block. The way in which assets and capabilities are assembled into building blocks will var y widely between individual architectures. Every organization must decide for itself what arrangement of building blocks wor ks best for it. A good choice of building blocks can lead to improvements in legacy system integration, interoperability, and flexibility in the creation of new systems and applications.

Systems are built up from collections of building blocks, so most building blocks have to interoperate with other building blocks. Wherever that is true, it is important that the interfaces to a building block are published and reasonably stable.

Building blocks can be defined at various levels of detail, depending on what stage of architecture development has been reached.

For instance, at an early stage, a building block can simply consist of a name or an outline description. Later on, a building block may be decomposed into multiple supporting building blocks and may be accompanied by a full specification.

The level of detail to which a building block should be specified is dependent on the objectives of the architecture and, in some cases, less detail may be of greater value (for example, when presenting the capabilities of an enterprise, a single clear and concise picture has more value than a dense 100-page specification).

The Object Management Group® (OMG®) has developed a standard for Re-usable Asset Specification (RAS),1 which provides a good example of how building blocks can be formally descr ibed and managed.

##### 5.2.3 Architecture Building Blocks

Architecture Building Blocks (ABBs) relate to the Architecture Continuum (see Section 6.4.1), and are defined or selected as a result of the application of the ADM.

###### 5.2.3.1 Character istics

ABBs:

- Capture architecture requirements; e.g., Business, Data, Application, and Technology
requirements

- Direct and guide the development of SBBs

1. Refer to www.omg.org/spec/RAS.

#### Liens (page 90)

- [http://www.omg.org/spec/RAS/](http://www.omg.org/spec/RAS/)

Building Blocks Introduction to Building Blocks

###### 5.2.3.2 Specification Content

ABB specifications include the following as a minimum:

- Fundamental functionality and attributes: semantic, unambiguous, including security
capability and manageability

- Interfaces: chosen set, supplied

- Interoperability and relationship with other building blocks

- Dependent building blocks with required functionality and named user interfaces

- Map to business/organizational entities and policies

##### 5.2.4 Solution Building Blocks

Solution Building Blocks (SBBs) relate to the Solutions Continuum (see Section 6.4.2), and may be either procured or developed.

###### 5.2.4.1 Character istics

SBBs:

- Define what products and components will implement the functionality

- Define the implementation

- Fulfil business requirements

- Are product or vendor-aware

###### 5.2.4.2 Specification Content

SBB specifications include the following as a minimum:

- Specific functionality and attributes

- Interfaces; the implemented set

- Required SBBs used with required functionality and names of the interfaces used

- Mapping from the SBBs to the IT topology and operational policies

- Specifications of attributes shared across the environment (not to be confused with
functionality) such as security, manageability, localizability, scalability

- Performance, configurability

- Design drivers and constraints, including the physical architecture

- Relationships between SBBs and ABBs

Building Blocks and the ADM Building Blocks

#### 5.3 Building Blocks and the ADM

##### 5.3.1 Basic Principles

This section focuses on the use of building blocks in the ADM. General considerations and character istics of building blocks are described in Section 5.2.

###### 5.3.1.1 Building Blocks in Architecture Design

An architecture is a set of building blocks depicted in an architectural model, and a specification of how those building blocks are connected to meet the overall requirements of the business.

The various building blocks in an architecture specify the scope and approach that will be used to address a specific business problem.

There are some general principles underlying the use of building blocks in the design of specific architectures:

- An architecture need only contain building blocks that are relevant to the business problem
that the architecture is attempting to address

- Building blocks may have complex relationships to one another

One building block may suppor t multiple building blocks or may partially suppor t a single building block (for example, the business service of "complaint handling" would be supported by many data entities and possibly multiple application components)

- Building blocks should conform to standards relevant to their type, the principles of the
enterprise, and the standards of the enterprise

###### 5.3.1.2 Building Block Design

The process of identifying building blocks includes looking for collections of capabilities or assets that interact with one another and then drawing them together or making them different:

- Consider three classes of building blocks:

- Re-usable building blocks, such as legacy items

- Building blocks to be the subject of development, such as new applications

- Building blocks to be the subject of purchase; i.e., Commercial Off-The-Shelf (COTS)
applications

- Use the desired level of integration to bind or combine functions into building blocks; for
instance, legacy elements could be treated as large building blocks to avoid breaking them apart

In the early stages and during views of the highest-level enterprise, the building blocks are often kept at a broad integration definition. It is during these exercises that the services definitions can often be best viewed. As implementation considerations are addressed, more detailed views of building blocks can often be used to address implementation decisions, focus on the critical strategic decisions, or aid in assessing the value and future impact of commonality and re- usability.

Building Blocks Building Blocks and the ADM

##### 5.3.2 Building Block Specification Process in the ADM

The process of building block definition takes place gradually as the ADM is followed, mainly in Phases A, B, C, and D. It is an evolutionar y and iterative process because as definition proceeds, detailed information about the functionality required, the constraints imposed on the architecture, and the availability of products may affect the choice and the content of building blocks.

The key phases and steps of the ADM at which building blocks are evolved and specified are summar ized in Figure 5-1. The major wor k in these steps consists of identifying the ABBs required to meet the business goals and objectives. The selected set of ABBs is then refined in an iterative process to arrive at a set of SBBs which can either be bought off-the-shelf or custom developed.

B. Business Architecture C. Data/Application Architecture D. Technology Architecture Step 1: Select Reference Models, Viewpoints, and Tools Step 2: Develop Baseline Architecture Description

A. Architecture Vision • High-level model of candidate building blocks

High-level model of existing building blocks, re-using definitions from the Architecture Repository where they are available

•

Step 3: Develop Target Architecture Description

Develop view of required building blocks through the creation of catalogs, matrices, and diagrams of the architecture Fully document each building block Document rationale for building block decisions in architecture document Identify the impacted building blocks, checking against a library of building blocks within the Architecture Repository and re-using where appropriate Where necessary, define new building blocks Select standards for each building block, re-using as much as possible from reference models selected from the Architecture Continuum Document final mapping of the building blocks to the Architecture Landscape From selected building blocks, identify those that might be re-used, and publish as standards or reference models via the Architecture Repository

•

A. Architecture Vision H. Architecture Change Management

• •

B. Business Architecture

•

• •

C. Information Systems Architectures

G. Implementation Governance

Requirements Management

•

•

Step 4: Perform Gap Analysis

F. Migration Planning

D. Technology Architecture

Identify building blocks carried over dentify eliminated building blocks Identify new building blocks Identify gaps and determine realization approach (e.g., to be developed or to be procured)

• • I • •

E. Opportunities and Solutions

Step 5: Define Candidate Roadmap Components Step 6: Resolve Impacts across the Architecture Landscape Step 7: Formal Stakeholder Review Step 8: Finalize the Architecture Step 9: Create the Architecture Definition Document

E. Opportunities and Solutions • Associate building block gaps with work packages that will address the gaps

Building Blocks

## 5.1 Overview

This chapter explains the concept of building blocks.

#### 5.1 Overview

This section is intended to explain and illustrate the concept of building blocks in architecture.

Following this overview, there are two main parts:

- Introduction to Building Blocks (see Section 5.2), discusses the general concepts of
building blocks, and explains the differences between ABBs and SBBs

- Building Blocks and the ADM (see Section 5.3), summarizes the stages at which building
block design and specification occurs within the TOGAF ADM

#### 5.2 Introduction to Building Blocks

This section is an introduction to the concept of building blocks.

##### 5.2.1 Overview

This section describes the character istics of building blocks. The use of building blocks in the ADM is described separately in Section 5.3.

##### 5.2.2 Generic Characteristics

Building blocks have gener ic character istics as follows:

- A building block is a package of functionality defined to meet the business needs across an
organization

- A building block nor mally has a type that corresponds to the metamodel (such as actor,
business service, application, or data entity)

- A building block has a defined boundary and is generally recognizable as "a thing" by
domain exper ts

- A building block may interoperate with other, inter-dependent building blocks.

- A good building block has the following character istics:

- It considers implementation and usage, and evolves to exploit technology and
standards

Introduction to Building Blocks Building Blocks

- It may be assembled from other building blocks

- It may be a subassembly of other building blocks

- Ideally a building block is re-usable and replaceable, and well specified

A building block’s boundar y and specification should be loosely coupled to its implementation; i.e., it should be possible to realize a building block in sev eral different ways without impacting the boundary or specification of the building block. The way in which assets and capabilities are assembled into building blocks will var y widely between individual architectures. Every organization must decide for itself what arrangement of building blocks wor ks best for it. A good choice of building blocks can lead to improvements in legacy system integration, interoperability, and flexibility in the creation of new systems and applications.

Systems are built up from collections of building blocks, so most building blocks have to interoperate with other building blocks. Wherever that is true, it is important that the interfaces to a building block are published and reasonably stable.

Building blocks can be defined at various levels of detail, depending on what stage of architecture development has been reached.

For instance, at an early stage, a building block can simply consist of a name or an outline description. Later on, a building block may be decomposed into multiple supporting building blocks and may be accompanied by a full specification.

The level of detail to which a building block should be specified is dependent on the objectives of the architecture and, in some cases, less detail may be of greater value (for example, when presenting the capabilities of an enterprise, a single clear and concise picture has more value than a dense 100-page specification).

The Object Management Group® (OMG®) has developed a standard for Re-usable Asset Specification (RAS),1 which provides a good example of how building blocks can be formally descr ibed and managed.

##### 5.2.3 Architecture Building Blocks

Architecture Building Blocks (ABBs) relate to the Architecture Continuum (see Section 6.4.1), and are defined or selected as a result of the application of the ADM.

###### 5.2.3.1 Character istics

ABBs:

- Capture architecture requirements; e.g., Business, Data, Application, and Technology
requirements

- Direct and guide the development of SBBs

1. Refer to www.omg.org/spec/RAS.

#### Liens (page 90)

- [http://www.omg.org/spec/RAS/](http://www.omg.org/spec/RAS/)

Building Blocks Introduction to Building Blocks

###### 5.2.3.2 Specification Content

ABB specifications include the following as a minimum:

- Fundamental functionality and attributes: semantic, unambiguous, including security
capability and manageability

- Interfaces: chosen set, supplied

- Interoperability and relationship with other building blocks

- Dependent building blocks with required functionality and named user interfaces

- Map to business/organizational entities and policies

##### 5.2.4 Solution Building Blocks

Solution Building Blocks (SBBs) relate to the Solutions Continuum (see Section 6.4.2), and may be either procured or developed.

###### 5.2.4.1 Character istics

SBBs:

- Define what products and components will implement the functionality

- Define the implementation

- Fulfil business requirements

- Are product or vendor-aware

###### 5.2.4.2 Specification Content

SBB specifications include the following as a minimum:

- Specific functionality and attributes

- Interfaces; the implemented set

- Required SBBs used with required functionality and names of the interfaces used

- Mapping from the SBBs to the IT topology and operational policies

- Specifications of attributes shared across the environment (not to be confused with
functionality) such as security, manageability, localizability, scalability

- Performance, configurability

- Design drivers and constraints, including the physical architecture

- Relationships between SBBs and ABBs

## 5.2 Introduction to Building Blocks

This chapter explains the concept of building blocks.

#### 5.1 Overview

This section is intended to explain and illustrate the concept of building blocks in architecture.

Following this overview, there are two main parts:

- Introduction to Building Blocks (see Section 5.2), discusses the general concepts of
building blocks, and explains the differences between ABBs and SBBs

- Building Blocks and the ADM (see Section 5.3), summarizes the stages at which building
block design and specification occurs within the TOGAF ADM

#### 5.2 Introduction to Building Blocks

This section is an introduction to the concept of building blocks.

##### 5.2.1 Overview

This section describes the character istics of building blocks. The use of building blocks in the ADM is described separately in Section 5.3.

##### 5.2.2 Generic Characteristics

Building blocks have gener ic character istics as follows:

- A building block is a package of functionality defined to meet the business needs across an
organization

- A building block nor mally has a type that corresponds to the metamodel (such as actor,
business service, application, or data entity)

- A building block has a defined boundary and is generally recognizable as "a thing" by
domain exper ts

- A building block may interoperate with other, inter-dependent building blocks.

- A good building block has the following character istics:

- It considers implementation and usage, and evolves to exploit technology and
standards

Introduction to Building Blocks Building Blocks

- It may be assembled from other building blocks

- It may be a subassembly of other building blocks

- Ideally a building block is re-usable and replaceable, and well specified

A building block’s boundar y and specification should be loosely coupled to its implementation; i.e., it should be possible to realize a building block in sev eral different ways without impacting the boundary or specification of the building block. The way in which assets and capabilities are assembled into building blocks will var y widely between individual architectures. Every organization must decide for itself what arrangement of building blocks wor ks best for it. A good choice of building blocks can lead to improvements in legacy system integration, interoperability, and flexibility in the creation of new systems and applications.

Systems are built up from collections of building blocks, so most building blocks have to interoperate with other building blocks. Wherever that is true, it is important that the interfaces to a building block are published and reasonably stable.

Building blocks can be defined at various levels of detail, depending on what stage of architecture development has been reached.

For instance, at an early stage, a building block can simply consist of a name or an outline description. Later on, a building block may be decomposed into multiple supporting building blocks and may be accompanied by a full specification.

The level of detail to which a building block should be specified is dependent on the objectives of the architecture and, in some cases, less detail may be of greater value (for example, when presenting the capabilities of an enterprise, a single clear and concise picture has more value than a dense 100-page specification).

The Object Management Group® (OMG®) has developed a standard for Re-usable Asset Specification (RAS),1 which provides a good example of how building blocks can be formally descr ibed and managed.

##### 5.2.3 Architecture Building Blocks

Architecture Building Blocks (ABBs) relate to the Architecture Continuum (see Section 6.4.1), and are defined or selected as a result of the application of the ADM.

###### 5.2.3.1 Character istics

ABBs:

- Capture architecture requirements; e.g., Business, Data, Application, and Technology
requirements

- Direct and guide the development of SBBs

1. Refer to www.omg.org/spec/RAS.

#### Liens (page 90)

- [http://www.omg.org/spec/RAS/](http://www.omg.org/spec/RAS/)

Building Blocks Introduction to Building Blocks

###### 5.2.3.2 Specification Content

ABB specifications include the following as a minimum:

- Fundamental functionality and attributes: semantic, unambiguous, including security
capability and manageability

- Interfaces: chosen set, supplied

- Interoperability and relationship with other building blocks

- Dependent building blocks with required functionality and named user interfaces

- Map to business/organizational entities and policies

##### 5.2.4 Solution Building Blocks

Solution Building Blocks (SBBs) relate to the Solutions Continuum (see Section 6.4.2), and may be either procured or developed.

###### 5.2.4.1 Character istics

SBBs:

- Define what products and components will implement the functionality

- Define the implementation

- Fulfil business requirements

- Are product or vendor-aware

###### 5.2.4.2 Specification Content

SBB specifications include the following as a minimum:

- Specific functionality and attributes

- Interfaces; the implemented set

- Required SBBs used with required functionality and names of the interfaces used

- Mapping from the SBBs to the IT topology and operational policies

- Specifications of attributes shared across the environment (not to be confused with
functionality) such as security, manageability, localizability, scalability

- Performance, configurability

- Design drivers and constraints, including the physical architecture

- Relationships between SBBs and ABBs

## 5.2.1 Overview

This chapter explains the concept of building blocks.

#### 5.1 Overview

This section is intended to explain and illustrate the concept of building blocks in architecture.

Following this overview, there are two main parts:

- Introduction to Building Blocks (see Section 5.2), discusses the general concepts of
building blocks, and explains the differences between ABBs and SBBs

- Building Blocks and the ADM (see Section 5.3), summarizes the stages at which building
block design and specification occurs within the TOGAF ADM

#### 5.2 Introduction to Building Blocks

This section is an introduction to the concept of building blocks.

##### 5.2.1 Overview

This section describes the character istics of building blocks. The use of building blocks in the ADM is described separately in Section 5.3.

##### 5.2.2 Generic Characteristics

Building blocks have gener ic character istics as follows:

- A building block is a package of functionality defined to meet the business needs across an
organization

- A building block nor mally has a type that corresponds to the metamodel (such as actor,
business service, application, or data entity)

- A building block has a defined boundary and is generally recognizable as "a thing" by
domain exper ts

- A building block may interoperate with other, inter-dependent building blocks.

- A good building block has the following character istics:

- It considers implementation and usage, and evolves to exploit technology and
standards

## 5.2.2 Generic Characteristics

This chapter explains the concept of building blocks.

#### 5.1 Overview

This section is intended to explain and illustrate the concept of building blocks in architecture.

Following this overview, there are two main parts:

- Introduction to Building Blocks (see Section 5.2), discusses the general concepts of
building blocks, and explains the differences between ABBs and SBBs

- Building Blocks and the ADM (see Section 5.3), summarizes the stages at which building
block design and specification occurs within the TOGAF ADM

#### 5.2 Introduction to Building Blocks

This section is an introduction to the concept of building blocks.

##### 5.2.1 Overview

This section describes the character istics of building blocks. The use of building blocks in the ADM is described separately in Section 5.3.

##### 5.2.2 Generic Characteristics

Building blocks have gener ic character istics as follows:

- A building block is a package of functionality defined to meet the business needs across an
organization

- A building block nor mally has a type that corresponds to the metamodel (such as actor,
business service, application, or data entity)

- A building block has a defined boundary and is generally recognizable as "a thing" by
domain exper ts

- A building block may interoperate with other, inter-dependent building blocks.

- A good building block has the following character istics:

- It considers implementation and usage, and evolves to exploit technology and
standards

## 5.2.3 Architecture Building Blocks

Introduction to Building Blocks Building Blocks

- It may be assembled from other building blocks

- It may be a subassembly of other building blocks

- Ideally a building block is re-usable and replaceable, and well specified

A building block’s boundar y and specification should be loosely coupled to its implementation; i.e., it should be possible to realize a building block in sev eral different ways without impacting the boundary or specification of the building block. The way in which assets and capabilities are assembled into building blocks will var y widely between individual architectures. Every organization must decide for itself what arrangement of building blocks wor ks best for it. A good choice of building blocks can lead to improvements in legacy system integration, interoperability, and flexibility in the creation of new systems and applications.

Systems are built up from collections of building blocks, so most building blocks have to interoperate with other building blocks. Wherever that is true, it is important that the interfaces to a building block are published and reasonably stable.

Building blocks can be defined at various levels of detail, depending on what stage of architecture development has been reached.

For instance, at an early stage, a building block can simply consist of a name or an outline description. Later on, a building block may be decomposed into multiple supporting building blocks and may be accompanied by a full specification.

The level of detail to which a building block should be specified is dependent on the objectives of the architecture and, in some cases, less detail may be of greater value (for example, when presenting the capabilities of an enterprise, a single clear and concise picture has more value than a dense 100-page specification).

The Object Management Group® (OMG®) has developed a standard for Re-usable Asset Specification (RAS),1 which provides a good example of how building blocks can be formally descr ibed and managed.

##### 5.2.3 Architecture Building Blocks

Architecture Building Blocks (ABBs) relate to the Architecture Continuum (see Section 6.4.1), and are defined or selected as a result of the application of the ADM.

###### 5.2.3.1 Character istics

ABBs:

- Capture architecture requirements; e.g., Business, Data, Application, and Technology
requirements

- Direct and guide the development of SBBs

1. Refer to www.omg.org/spec/RAS.

#### Liens (page 90)

- [http://www.omg.org/spec/RAS/](http://www.omg.org/spec/RAS/)

## 5.2.4 Solution Building Blocks

Building Blocks Introduction to Building Blocks

###### 5.2.3.2 Specification Content

ABB specifications include the following as a minimum:

- Fundamental functionality and attributes: semantic, unambiguous, including security
capability and manageability

- Interfaces: chosen set, supplied

- Interoperability and relationship with other building blocks

- Dependent building blocks with required functionality and named user interfaces

- Map to business/organizational entities and policies

##### 5.2.4 Solution Building Blocks

Solution Building Blocks (SBBs) relate to the Solutions Continuum (see Section 6.4.2), and may be either procured or developed.

###### 5.2.4.1 Character istics

SBBs:

- Define what products and components will implement the functionality

- Define the implementation

- Fulfil business requirements

- Are product or vendor-aware

###### 5.2.4.2 Specification Content

SBB specifications include the following as a minimum:

- Specific functionality and attributes

- Interfaces; the implemented set

- Required SBBs used with required functionality and names of the interfaces used

- Mapping from the SBBs to the IT topology and operational policies

- Specifications of attributes shared across the environment (not to be confused with
functionality) such as security, manageability, localizability, scalability

- Performance, configurability

- Design drivers and constraints, including the physical architecture

- Relationships between SBBs and ABBs

## 5.3 Building Blocks and the ADM

Building Blocks and the ADM Building Blocks

#### 5.3 Building Blocks and the ADM

##### 5.3.1 Basic Principles

This section focuses on the use of building blocks in the ADM. General considerations and character istics of building blocks are described in Section 5.2.

###### 5.3.1.1 Building Blocks in Architecture Design

An architecture is a set of building blocks depicted in an architectural model, and a specification of how those building blocks are connected to meet the overall requirements of the business.

The various building blocks in an architecture specify the scope and approach that will be used to address a specific business problem.

There are some general principles underlying the use of building blocks in the design of specific architectures:

- An architecture need only contain building blocks that are relevant to the business problem
that the architecture is attempting to address

- Building blocks may have complex relationships to one another

One building block may suppor t multiple building blocks or may partially suppor t a single building block (for example, the business service of "complaint handling" would be supported by many data entities and possibly multiple application components)

- Building blocks should conform to standards relevant to their type, the principles of the
enterprise, and the standards of the enterprise

###### 5.3.1.2 Building Block Design

The process of identifying building blocks includes looking for collections of capabilities or assets that interact with one another and then drawing them together or making them different:

- Consider three classes of building blocks:

- Re-usable building blocks, such as legacy items

- Building blocks to be the subject of development, such as new applications

- Building blocks to be the subject of purchase; i.e., Commercial Off-The-Shelf (COTS)
applications

- Use the desired level of integration to bind or combine functions into building blocks; for
instance, legacy elements could be treated as large building blocks to avoid breaking them apart

In the early stages and during views of the highest-level enterprise, the building blocks are often kept at a broad integration definition. It is during these exercises that the services definitions can often be best viewed. As implementation considerations are addressed, more detailed views of building blocks can often be used to address implementation decisions, focus on the critical strategic decisions, or aid in assessing the value and future impact of commonality and re- usability.

Building Blocks Building Blocks and the ADM

##### 5.3.2 Building Block Specification Process in the ADM

The process of building block definition takes place gradually as the ADM is followed, mainly in Phases A, B, C, and D. It is an evolutionar y and iterative process because as definition proceeds, detailed information about the functionality required, the constraints imposed on the architecture, and the availability of products may affect the choice and the content of building blocks.

The key phases and steps of the ADM at which building blocks are evolved and specified are summar ized in Figure 5-1. The major wor k in these steps consists of identifying the ABBs required to meet the business goals and objectives. The selected set of ABBs is then refined in an iterative process to arrive at a set of SBBs which can either be bought off-the-shelf or custom developed.

B. Business Architecture C. Data/Application Architecture D. Technology Architecture Step 1: Select Reference Models, Viewpoints, and Tools Step 2: Develop Baseline Architecture Description

A. Architecture Vision • High-level model of candidate building blocks

High-level model of existing building blocks, re-using definitions from the Architecture Repository where they are available

•

Step 3: Develop Target Architecture Description

Develop view of required building blocks through the creation of catalogs, matrices, and diagrams of the architecture Fully document each building block Document rationale for building block decisions in architecture document Identify the impacted building blocks, checking against a library of building blocks within the Architecture Repository and re-using where appropriate Where necessary, define new building blocks Select standards for each building block, re-using as much as possible from reference models selected from the Architecture Continuum Document final mapping of the building blocks to the Architecture Landscape From selected building blocks, identify those that might be re-used, and publish as standards or reference models via the Architecture Repository

•

A. Architecture Vision H. Architecture Change Management

• •

B. Business Architecture

•

• •

C. Information Systems Architectures

G. Implementation Governance

Requirements Management

•

•

Step 4: Perform Gap Analysis

F. Migration Planning

D. Technology Architecture

Identify building blocks carried over dentify eliminated building blocks Identify new building blocks Identify gaps and determine realization approach (e.g., to be developed or to be procured)

• • I • •

E. Opportunities and Solutions

Step 5: Define Candidate Roadmap Components Step 6: Resolve Impacts across the Architecture Landscape Step 7: Formal Stakeholder Review Step 8: Finalize the Architecture Step 9: Create the Architecture Definition Document

E. Opportunities and Solutions • Associate building block gaps with work packages that will address the gaps

Building Blocks

## 5.3.1 Basic Principles

Building Blocks and the ADM Building Blocks

#### 5.3 Building Blocks and the ADM

##### 5.3.1 Basic Principles

This section focuses on the use of building blocks in the ADM. General considerations and character istics of building blocks are described in Section 5.2.

###### 5.3.1.1 Building Blocks in Architecture Design

An architecture is a set of building blocks depicted in an architectural model, and a specification of how those building blocks are connected to meet the overall requirements of the business.

The various building blocks in an architecture specify the scope and approach that will be used to address a specific business problem.

There are some general principles underlying the use of building blocks in the design of specific architectures:

- An architecture need only contain building blocks that are relevant to the business problem
that the architecture is attempting to address

- Building blocks may have complex relationships to one another

One building block may suppor t multiple building blocks or may partially suppor t a single building block (for example, the business service of "complaint handling" would be supported by many data entities and possibly multiple application components)

- Building blocks should conform to standards relevant to their type, the principles of the
enterprise, and the standards of the enterprise

###### 5.3.1.2 Building Block Design

The process of identifying building blocks includes looking for collections of capabilities or assets that interact with one another and then drawing them together or making them different:

- Consider three classes of building blocks:

- Re-usable building blocks, such as legacy items

- Building blocks to be the subject of development, such as new applications

- Building blocks to be the subject of purchase; i.e., Commercial Off-The-Shelf (COTS)
applications

- Use the desired level of integration to bind or combine functions into building blocks; for
instance, legacy elements could be treated as large building blocks to avoid breaking them apart

In the early stages and during views of the highest-level enterprise, the building blocks are often kept at a broad integration definition. It is during these exercises that the services definitions can often be best viewed. As implementation considerations are addressed, more detailed views of building blocks can often be used to address implementation decisions, focus on the critical strategic decisions, or aid in assessing the value and future impact of commonality and re- usability.

## 5.3.2 Building Block Specification Process in the ADM

Building Blocks Building Blocks and the ADM

##### 5.3.2 Building Block Specification Process in the ADM

The process of building block definition takes place gradually as the ADM is followed, mainly in Phases A, B, C, and D. It is an evolutionar y and iterative process because as definition proceeds, detailed information about the functionality required, the constraints imposed on the architecture, and the availability of products may affect the choice and the content of building blocks.

The key phases and steps of the ADM at which building blocks are evolved and specified are summar ized in Figure 5-1. The major wor k in these steps consists of identifying the ABBs required to meet the business goals and objectives. The selected set of ABBs is then refined in an iterative process to arrive at a set of SBBs which can either be bought off-the-shelf or custom developed.

B. Business Architecture C. Data/Application Architecture D. Technology Architecture Step 1: Select Reference Models, Viewpoints, and Tools Step 2: Develop Baseline Architecture Description

A. Architecture Vision • High-level model of candidate building blocks

High-level model of existing building blocks, re-using definitions from the Architecture Repository where they are available

•

Step 3: Develop Target Architecture Description

Develop view of required building blocks through the creation of catalogs, matrices, and diagrams of the architecture Fully document each building block Document rationale for building block decisions in architecture document Identify the impacted building blocks, checking against a library of building blocks within the Architecture Repository and re-using where appropriate Where necessary, define new building blocks Select standards for each building block, re-using as much as possible from reference models selected from the Architecture Continuum Document final mapping of the building blocks to the Architecture Landscape From selected building blocks, identify those that might be re-used, and publish as standards or reference models via the Architecture Repository

•

A. Architecture Vision H. Architecture Change Management

• •

B. Business Architecture

•

• •

C. Information Systems Architectures

G. Implementation Governance

Requirements Management

•

•

Step 4: Perform Gap Analysis

F. Migration Planning

D. Technology Architecture

Identify building blocks carried over dentify eliminated building blocks Identify new building blocks Identify gaps and determine realization approach (e.g., to be developed or to be procured)

• • I • •

E. Opportunities and Solutions

Step 5: Define Candidate Roadmap Components Step 6: Resolve Impacts across the Architecture Landscape Step 7: Formal Stakeholder Review Step 8: Finalize the Architecture Step 9: Create the Architecture Definition Document

E. Opportunities and Solutions • Associate building block gaps with work packages that will address the gaps

Building Blocks
