# 4 Architecture Partitioning

## Sommaire

- [4 Architecture Partitioning](#4-architecture-partitioning)
- [4.1 Overview](#4.1-overview)
- [4.2 Applying Classification to Create Partitioned Architectures](#4.2-applying-classification-to-create-partitioned-architectures)
- [4.2.1 Activities within the Preliminary Phase](#4.2.1-activities-within-the-preliminary-phase)
- [4.3 Integration](#4.3-integration)

Chapter 4: Architecture Par titioning

#### 4.1 Overview

Partitions are used to simplify the development and management of the Enterprise Architecture.

Partitions lie at the foundation of Architecture Governance and are distinct from levels and the organizing concepts of the Architecture Continuum (see the TOGAF Standard — Architecture Content).

Architectures are partitioned because:

- Organizational unit architectures conflict with one another

- Different teams need to wor k on different elements of architecture at the same time and
partitions allow for specific groups of architects to own and develop specific elements of the architecture

- Effective architecture re-use requires modular architecture segments that can be taken and
incorporated into broader architectures and solutions

It is impractical to present a definitive partitioning model for architecture. Each enterprise needs to adopt a partitioning model that reflects its own operating model.

This chapter discusses the classification criteria that are generally applied to architectures and how these can be leveraged to partition the enterprise into a set of architectures with manageable complexity and effective governance.

#### 4.2 Applying Classification to Create Par titioned Architectures

For the reasons outlined in the previous section, it is valuable to partition and organize the Enterprise Continuum into a set of related solutions and architectures with:

- Manageable complexity for each individual architecture or solution

- Defined groupings

- Defined hierarchies and navigation structures

- Appropr iate processes, roles, and responsibilities attached to each grouping

The following table shows how suitable classification criteria can be used to support partitioning of solutions:

Applying Classification to Create Partitioned Architectures Architecture Partitioning

Characteristic Usage to Suppor t Solution Par titioning Subject Matter (Breadth) Solutions are naturally organized into groups to support operational management and control. Examples of solution partitions according to subject matter would include applications, departments, divisions, products, services, service centers, sites, etc.

Solution decomposition by subject matter is typically the fundamental technique for structur ing both solutions and the architectures that represent them. Time Solution lifecycles are typically organized around a timeline, which allows the impact of solution development, introduction, operation, and retirement to be managed against other business activity occurr ing in similar time periods. Maturity/Volatility The maturity and volatility of a solution will typically impact the speed of execution required for the solution lifecycle.

Additionally, volatility and maturity will shape investment prior ities. Solutions existing in highly volatile environments may be better suited to rapid, agile development techniques.

The following table shows how each classification criteria can be used to support partitioning of architectures:

Characteristic Usage to Suppor t Architecture Par titioning Depth The level of detail within an architecture has a strong correlation to the stakeholder groups that will be interested in the architecture.

Typically, less detailed architectures will be of interest to executive stakeholders. As architectures increase in detail, their relevance to implementation and operational personnel will also increase.

In practical terms, architecture discipline is used to support a number of different types of architecture that are used for different objectives. The classification criteria descr ibed above can be used in different ways to suppor t the achievement of each objective.

The following character istics are generally not used to partition an Architecture Landscape:

- Architectures used to describe the Architecture Landscape are generally not abstract

- Solution volatility generally prevents architectures from being defined that are far in the
future; volatility also reduces the accuracy of historic architectures over time, as the organization changes and adapts to new circumstances

Using the criteria above, architectures can be grouped into partitions.

### Tableau 1 (page 30)

### Tableau 2 (page 30)

Architecture Partitioning Applying Classification to Create Partitioned Architectures

##### 4.2.1 Activities within the Preliminary Phase

The key objective of the Preliminary Phase is to establish the Architecture Capability for the enterprise. In practical terms this activity will require the establishment of a number of architecture partitions, providing defined boundaries, governance, and ownership.

Generally speaking, each team carrying out architecture activity within the enterprise will own one or more architecture partitions and will execute the ADM to define, gover n, and realize their architectures.

If more than one team is expected to wor k on a single architecture, this can become problematic, as the precise responsibilities of each team are difficult to establish. For this reason, it is preferable to apply partitioning to the architecture until each architecture has one owning team.

Finally, it is wor th consider ing the distinction between standing capabilities of the enterprise and temporar y teams mobilized to support a particular change initiative. Although the remit of standing teams within the enterprise can be precisely defined, it is more difficult to anticipate and specify the responsibilities of (possibly unknown) temporar y architecture teams. In the cases of these temporar y teams, each team should come under the governance of a standing architecture team and there should be a process within the ADM cycle of these teams to establish appropriate architecture partitioning.

Steps within the Preliminary Phase to support architecture partitioning are as follows:

- Determine the organization structure for architecture within the enterprise: the
various standing teams that will create the architecture should be identified

For each of these teams, appropriate boundar ies should be established, including:

- Governance bodies that are applicable to the team

- Team membership

- Team reporting lines

- Determine the responsibilities for each standing architecture team: for each
architecture team, the responsibilities should be identified

This step applies partitioning logic to the Enterprise Architecture in order to firstly identify the scope of each team and secondly to partition the architecture under the remit of a single team. Once complete, this step should have partitioned the entire scope of the enterprise and should have assigned responsibility for each partitioned architecture to a single team. Par titioning should create a definition of each architecture that includes:

- Subject matter areas being covered

- Lev el of detail at which the team will wor k

- Time periods to be covered

- Stakeholders

- Determine the relationships between architectures:
once a set of partitioned architectures has been created, the relationships between architectures should be developed

This step allows governance relationships to be formalized and also shows where artifacts from one architecture are expected to be re-used within other architectures.

Applying Classification to Create Partitioned Architectures Architecture Partitioning

Areas of consideration include:

- Where do different architectures overlap/dovetail/dr ill-down?

- What are the compliance requirements between architectures?

Once the Preliminary Phase is complete, the teams conducting the architecture should be understood. Each team should have a defined scope and the relationships between teams and architecture should be understood. Allocation of teams to architecture scope is illustrated in

Subject Matter

Time Period

Team

Line of Business EA Function Segment EA Capability

Project Team

Enterprise

Line of Business EA Function

Level of Detail

Team

Team

Project Team

Segment Segment

Portfolio Team

Project Team

Project Team

Project Team

#### 4.3 Integration

The creation of partitioned architectures runs the risk of producing a fragmented and disjointed collection of architectures that cannot be integrated to form an overall big picture (see the TOGAF Standard — Architecture Development Method).

For large complex enterprises, federated architectures — independently developed, maintained, and managed architectures that are subsequently integrated within an integration framework — are typical. Federated architectures typically are used in governments and conglomerates, where the separate organizational units need separate architectures. Such a framework specifies the principles for interoperability, migration, and conformance. This allows specific business units to have architectures developed and governed as stand-alone architecture projects. More details and guidance on specifying the interoperability requirements for different solutions can be found in the TOGAF Standard — ADM Techniques.

In order to mitigate against this risk, standards for content integration should be defined and Architecture Governance should address content integration as a condition of architectural

### Tableau 1 (page 32)

### Tableau 2 (page 32)

### Tableau 3 (page 32)

### Tableau 4 (page 32)

### Tableau 5 (page 32)

### Tableau 6 (page 32)

compliance. Content frameworks, such as the TOGAF content framework (refer to the TOGAF Standard — Architecture Content) can be used to specify standard building blocks and artifacts that are the subject of content integration standards.

For example, a standard catalog of business processes can be agreed for an enterprise. Subsequent architectures can then ease integration by using the same process list and cross- referencing other aspects of the architecture to those standard processes.

Integration can be addressed from a number of dimensions:

- Integration across the architecture domains provides a cross-domain view of the state of a
segment of the enterprise for a point in time

- Integration across the organizational scope of the business provides a cross-segment view
of the enterprise

- The Architecture Vision provides an integrated summary of Architecture Definitions, which
provide an integrated summary of Transition Architectures

Organizational Scope

Architecture Domains

Segment 1 Vision

Segment 1 Vision

Enterprise Vision

Segment 1 Vision

Segment 1 Vision

Segment Business

Segment Data

Segment Applications

Segment Technology

Depth of Detail

Segment Business

Segment Data

Segment Applications

Enterprise Business

Enterprise Data

Enterprise Applications

Enterprise Technology

Segment Data

Segment Applications

Segment Technology

Transition Architectures Transition Architectures Transition Architectures Transition Architectures

Segment Business

Segment Data

Segment Applications

Segment Technology

### Tableau 1 (page 33)

Architecture Partitioning

Index

ADM iteration..................................................................................................3 applying the ADM.........................................................................................17 Architecture Capability....................................................................................5 architecture development............................................................................5, 9 architecture engagement................................................................................5 Architecture Governance................................................................................5 Architecture Landscape................................................................................17 architecture partitioning................................................................................21 architecture styles...........................................................................................1 baseline first....................................................................................................9 breadth..........................................................................................................19 Capability Architecture..................................................................................17 classification.................................................................................................21 depth.............................................................................................................19 iteration.........................................................................................................10 iteration cycles................................................................................................4 iteration of the ADM........................................................................................3 recency.........................................................................................................20 Segment Architecture...................................................................................17 Strategic Architecture....................................................................................17 target first........................................................................................................9 time...............................................................................................................19 Transition Planning..........................................................................................5

Index

## 4.1 Overview

Chapter 4: Architecture Par titioning

#### 4.1 Overview

Partitions are used to simplify the development and management of the Enterprise Architecture.

Partitions lie at the foundation of Architecture Governance and are distinct from levels and the organizing concepts of the Architecture Continuum (see the TOGAF Standard — Architecture Content).

Architectures are partitioned because:

- Organizational unit architectures conflict with one another

- Different teams need to wor k on different elements of architecture at the same time and
partitions allow for specific groups of architects to own and develop specific elements of the architecture

- Effective architecture re-use requires modular architecture segments that can be taken and
incorporated into broader architectures and solutions

It is impractical to present a definitive partitioning model for architecture. Each enterprise needs to adopt a partitioning model that reflects its own operating model.

This chapter discusses the classification criteria that are generally applied to architectures and how these can be leveraged to partition the enterprise into a set of architectures with manageable complexity and effective governance.

#### 4.2 Applying Classification to Create Par titioned Architectures

For the reasons outlined in the previous section, it is valuable to partition and organize the Enterprise Continuum into a set of related solutions and architectures with:

- Manageable complexity for each individual architecture or solution

- Defined groupings

- Defined hierarchies and navigation structures

- Appropr iate processes, roles, and responsibilities attached to each grouping

The following table shows how suitable classification criteria can be used to support partitioning of solutions:

Applying Classification to Create Partitioned Architectures Architecture Partitioning

Characteristic Usage to Suppor t Solution Par titioning Subject Matter (Breadth) Solutions are naturally organized into groups to support operational management and control. Examples of solution partitions according to subject matter would include applications, departments, divisions, products, services, service centers, sites, etc.

Solution decomposition by subject matter is typically the fundamental technique for structur ing both solutions and the architectures that represent them. Time Solution lifecycles are typically organized around a timeline, which allows the impact of solution development, introduction, operation, and retirement to be managed against other business activity occurr ing in similar time periods. Maturity/Volatility The maturity and volatility of a solution will typically impact the speed of execution required for the solution lifecycle.

Additionally, volatility and maturity will shape investment prior ities. Solutions existing in highly volatile environments may be better suited to rapid, agile development techniques.

The following table shows how each classification criteria can be used to support partitioning of architectures:

Characteristic Usage to Suppor t Architecture Par titioning Depth The level of detail within an architecture has a strong correlation to the stakeholder groups that will be interested in the architecture.

Typically, less detailed architectures will be of interest to executive stakeholders. As architectures increase in detail, their relevance to implementation and operational personnel will also increase.

In practical terms, architecture discipline is used to support a number of different types of architecture that are used for different objectives. The classification criteria descr ibed above can be used in different ways to suppor t the achievement of each objective.

The following character istics are generally not used to partition an Architecture Landscape:

- Architectures used to describe the Architecture Landscape are generally not abstract

- Solution volatility generally prevents architectures from being defined that are far in the
future; volatility also reduces the accuracy of historic architectures over time, as the organization changes and adapts to new circumstances

Using the criteria above, architectures can be grouped into partitions.

### Tableau 1 (page 30)

### Tableau 2 (page 30)

Architecture Partitioning Applying Classification to Create Partitioned Architectures

##### 4.2.1 Activities within the Preliminary Phase

The key objective of the Preliminary Phase is to establish the Architecture Capability for the enterprise. In practical terms this activity will require the establishment of a number of architecture partitions, providing defined boundaries, governance, and ownership.

Generally speaking, each team carrying out architecture activity within the enterprise will own one or more architecture partitions and will execute the ADM to define, gover n, and realize their architectures.

If more than one team is expected to wor k on a single architecture, this can become problematic, as the precise responsibilities of each team are difficult to establish. For this reason, it is preferable to apply partitioning to the architecture until each architecture has one owning team.

Finally, it is wor th consider ing the distinction between standing capabilities of the enterprise and temporar y teams mobilized to support a particular change initiative. Although the remit of standing teams within the enterprise can be precisely defined, it is more difficult to anticipate and specify the responsibilities of (possibly unknown) temporar y architecture teams. In the cases of these temporar y teams, each team should come under the governance of a standing architecture team and there should be a process within the ADM cycle of these teams to establish appropriate architecture partitioning.

Steps within the Preliminary Phase to support architecture partitioning are as follows:

- Determine the organization structure for architecture within the enterprise: the
various standing teams that will create the architecture should be identified

For each of these teams, appropriate boundar ies should be established, including:

- Governance bodies that are applicable to the team

- Team membership

- Team reporting lines

- Determine the responsibilities for each standing architecture team: for each
architecture team, the responsibilities should be identified

This step applies partitioning logic to the Enterprise Architecture in order to firstly identify the scope of each team and secondly to partition the architecture under the remit of a single team. Once complete, this step should have partitioned the entire scope of the enterprise and should have assigned responsibility for each partitioned architecture to a single team. Par titioning should create a definition of each architecture that includes:

- Subject matter areas being covered

- Lev el of detail at which the team will wor k

- Time periods to be covered

- Stakeholders

- Determine the relationships between architectures:
once a set of partitioned architectures has been created, the relationships between architectures should be developed

This step allows governance relationships to be formalized and also shows where artifacts from one architecture are expected to be re-used within other architectures.

## 4.2 Applying Classification to Create Partitioned Architectures

Chapter 4: Architecture Par titioning

#### 4.1 Overview

Partitions are used to simplify the development and management of the Enterprise Architecture.

Partitions lie at the foundation of Architecture Governance and are distinct from levels and the organizing concepts of the Architecture Continuum (see the TOGAF Standard — Architecture Content).

Architectures are partitioned because:

- Organizational unit architectures conflict with one another

- Different teams need to wor k on different elements of architecture at the same time and
partitions allow for specific groups of architects to own and develop specific elements of the architecture

- Effective architecture re-use requires modular architecture segments that can be taken and
incorporated into broader architectures and solutions

It is impractical to present a definitive partitioning model for architecture. Each enterprise needs to adopt a partitioning model that reflects its own operating model.

This chapter discusses the classification criteria that are generally applied to architectures and how these can be leveraged to partition the enterprise into a set of architectures with manageable complexity and effective governance.

#### 4.2 Applying Classification to Create Par titioned Architectures

For the reasons outlined in the previous section, it is valuable to partition and organize the Enterprise Continuum into a set of related solutions and architectures with:

- Manageable complexity for each individual architecture or solution

- Defined groupings

- Defined hierarchies and navigation structures

- Appropr iate processes, roles, and responsibilities attached to each grouping

The following table shows how suitable classification criteria can be used to support partitioning of solutions:

Applying Classification to Create Partitioned Architectures Architecture Partitioning

Characteristic Usage to Suppor t Solution Par titioning Subject Matter (Breadth) Solutions are naturally organized into groups to support operational management and control. Examples of solution partitions according to subject matter would include applications, departments, divisions, products, services, service centers, sites, etc.

Solution decomposition by subject matter is typically the fundamental technique for structur ing both solutions and the architectures that represent them. Time Solution lifecycles are typically organized around a timeline, which allows the impact of solution development, introduction, operation, and retirement to be managed against other business activity occurr ing in similar time periods. Maturity/Volatility The maturity and volatility of a solution will typically impact the speed of execution required for the solution lifecycle.

Additionally, volatility and maturity will shape investment prior ities. Solutions existing in highly volatile environments may be better suited to rapid, agile development techniques.

The following table shows how each classification criteria can be used to support partitioning of architectures:

Characteristic Usage to Suppor t Architecture Par titioning Depth The level of detail within an architecture has a strong correlation to the stakeholder groups that will be interested in the architecture.

Typically, less detailed architectures will be of interest to executive stakeholders. As architectures increase in detail, their relevance to implementation and operational personnel will also increase.

In practical terms, architecture discipline is used to support a number of different types of architecture that are used for different objectives. The classification criteria descr ibed above can be used in different ways to suppor t the achievement of each objective.

The following character istics are generally not used to partition an Architecture Landscape:

- Architectures used to describe the Architecture Landscape are generally not abstract

- Solution volatility generally prevents architectures from being defined that are far in the
future; volatility also reduces the accuracy of historic architectures over time, as the organization changes and adapts to new circumstances

Using the criteria above, architectures can be grouped into partitions.

### Tableau 1 (page 30)

### Tableau 2 (page 30)

Architecture Partitioning Applying Classification to Create Partitioned Architectures

##### 4.2.1 Activities within the Preliminary Phase

The key objective of the Preliminary Phase is to establish the Architecture Capability for the enterprise. In practical terms this activity will require the establishment of a number of architecture partitions, providing defined boundaries, governance, and ownership.

Generally speaking, each team carrying out architecture activity within the enterprise will own one or more architecture partitions and will execute the ADM to define, gover n, and realize their architectures.

If more than one team is expected to wor k on a single architecture, this can become problematic, as the precise responsibilities of each team are difficult to establish. For this reason, it is preferable to apply partitioning to the architecture until each architecture has one owning team.

Finally, it is wor th consider ing the distinction between standing capabilities of the enterprise and temporar y teams mobilized to support a particular change initiative. Although the remit of standing teams within the enterprise can be precisely defined, it is more difficult to anticipate and specify the responsibilities of (possibly unknown) temporar y architecture teams. In the cases of these temporar y teams, each team should come under the governance of a standing architecture team and there should be a process within the ADM cycle of these teams to establish appropriate architecture partitioning.

Steps within the Preliminary Phase to support architecture partitioning are as follows:

- Determine the organization structure for architecture within the enterprise: the
various standing teams that will create the architecture should be identified

For each of these teams, appropriate boundar ies should be established, including:

- Governance bodies that are applicable to the team

- Team membership

- Team reporting lines

- Determine the responsibilities for each standing architecture team: for each
architecture team, the responsibilities should be identified

This step applies partitioning logic to the Enterprise Architecture in order to firstly identify the scope of each team and secondly to partition the architecture under the remit of a single team. Once complete, this step should have partitioned the entire scope of the enterprise and should have assigned responsibility for each partitioned architecture to a single team. Par titioning should create a definition of each architecture that includes:

- Subject matter areas being covered

- Lev el of detail at which the team will wor k

- Time periods to be covered

- Stakeholders

- Determine the relationships between architectures:
once a set of partitioned architectures has been created, the relationships between architectures should be developed

This step allows governance relationships to be formalized and also shows where artifacts from one architecture are expected to be re-used within other architectures.

## 4.2.1 Activities within the Preliminary Phase

Architecture Partitioning Applying Classification to Create Partitioned Architectures

##### 4.2.1 Activities within the Preliminary Phase

The key objective of the Preliminary Phase is to establish the Architecture Capability for the enterprise. In practical terms this activity will require the establishment of a number of architecture partitions, providing defined boundaries, governance, and ownership.

Generally speaking, each team carrying out architecture activity within the enterprise will own one or more architecture partitions and will execute the ADM to define, gover n, and realize their architectures.

If more than one team is expected to wor k on a single architecture, this can become problematic, as the precise responsibilities of each team are difficult to establish. For this reason, it is preferable to apply partitioning to the architecture until each architecture has one owning team.

Finally, it is wor th consider ing the distinction between standing capabilities of the enterprise and temporar y teams mobilized to support a particular change initiative. Although the remit of standing teams within the enterprise can be precisely defined, it is more difficult to anticipate and specify the responsibilities of (possibly unknown) temporar y architecture teams. In the cases of these temporar y teams, each team should come under the governance of a standing architecture team and there should be a process within the ADM cycle of these teams to establish appropriate architecture partitioning.

Steps within the Preliminary Phase to support architecture partitioning are as follows:

- Determine the organization structure for architecture within the enterprise: the
various standing teams that will create the architecture should be identified

For each of these teams, appropriate boundar ies should be established, including:

- Governance bodies that are applicable to the team

- Team membership

- Team reporting lines

- Determine the responsibilities for each standing architecture team: for each
architecture team, the responsibilities should be identified

This step applies partitioning logic to the Enterprise Architecture in order to firstly identify the scope of each team and secondly to partition the architecture under the remit of a single team. Once complete, this step should have partitioned the entire scope of the enterprise and should have assigned responsibility for each partitioned architecture to a single team. Par titioning should create a definition of each architecture that includes:

- Subject matter areas being covered

- Lev el of detail at which the team will wor k

- Time periods to be covered

- Stakeholders

- Determine the relationships between architectures:
once a set of partitioned architectures has been created, the relationships between architectures should be developed

This step allows governance relationships to be formalized and also shows where artifacts from one architecture are expected to be re-used within other architectures.

## 4.3 Integration

Applying Classification to Create Partitioned Architectures Architecture Partitioning

Areas of consideration include:

- Where do different architectures overlap/dovetail/dr ill-down?

- What are the compliance requirements between architectures?

Once the Preliminary Phase is complete, the teams conducting the architecture should be understood. Each team should have a defined scope and the relationships between teams and architecture should be understood. Allocation of teams to architecture scope is illustrated in

Subject Matter

Time Period

Team

Line of Business EA Function Segment EA Capability

Project Team

Enterprise

Line of Business EA Function

Level of Detail

Team

Team

Project Team

Segment Segment

Portfolio Team

Project Team

Project Team

Project Team

#### 4.3 Integration

The creation of partitioned architectures runs the risk of producing a fragmented and disjointed collection of architectures that cannot be integrated to form an overall big picture (see the TOGAF Standard — Architecture Development Method).

For large complex enterprises, federated architectures — independently developed, maintained, and managed architectures that are subsequently integrated within an integration framework — are typical. Federated architectures typically are used in governments and conglomerates, where the separate organizational units need separate architectures. Such a framework specifies the principles for interoperability, migration, and conformance. This allows specific business units to have architectures developed and governed as stand-alone architecture projects. More details and guidance on specifying the interoperability requirements for different solutions can be found in the TOGAF Standard — ADM Techniques.

In order to mitigate against this risk, standards for content integration should be defined and Architecture Governance should address content integration as a condition of architectural

### Tableau 1 (page 32)

### Tableau 2 (page 32)

### Tableau 3 (page 32)

### Tableau 4 (page 32)

### Tableau 5 (page 32)

### Tableau 6 (page 32)

compliance. Content frameworks, such as the TOGAF content framework (refer to the TOGAF Standard — Architecture Content) can be used to specify standard building blocks and artifacts that are the subject of content integration standards.

For example, a standard catalog of business processes can be agreed for an enterprise. Subsequent architectures can then ease integration by using the same process list and cross- referencing other aspects of the architecture to those standard processes.

Integration can be addressed from a number of dimensions:

- Integration across the architecture domains provides a cross-domain view of the state of a
segment of the enterprise for a point in time

- Integration across the organizational scope of the business provides a cross-segment view
of the enterprise

- The Architecture Vision provides an integrated summary of Architecture Definitions, which
provide an integrated summary of Transition Architectures

Organizational Scope

Architecture Domains

Segment 1 Vision

Segment 1 Vision

Enterprise Vision

Segment 1 Vision

Segment 1 Vision

Segment Business

Segment Data

Segment Applications

Segment Technology

Depth of Detail

Segment Business

Segment Data

Segment Applications

Enterprise Business

Enterprise Data

Enterprise Applications

Enterprise Technology

Segment Data

Segment Applications

Segment Technology

Transition Architectures Transition Architectures Transition Architectures Transition Architectures

Segment Business

Segment Data

Segment Applications

Segment Technology

### Tableau 1 (page 33)

Architecture Partitioning

Index

ADM iteration..................................................................................................3 applying the ADM.........................................................................................17 Architecture Capability....................................................................................5 architecture development............................................................................5, 9 architecture engagement................................................................................5 Architecture Governance................................................................................5 Architecture Landscape................................................................................17 architecture partitioning................................................................................21 architecture styles...........................................................................................1 baseline first....................................................................................................9 breadth..........................................................................................................19 Capability Architecture..................................................................................17 classification.................................................................................................21 depth.............................................................................................................19 iteration.........................................................................................................10 iteration cycles................................................................................................4 iteration of the ADM........................................................................................3 recency.........................................................................................................20 Segment Architecture...................................................................................17 Strategic Architecture....................................................................................17 target first........................................................................................................9 time...............................................................................................................19 Transition Planning..........................................................................................5

Index
