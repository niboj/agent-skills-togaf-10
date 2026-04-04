# 4 Value Stream Mapping Scenarios

## Sommaire

- [4 Value Stream Mapping Scenarios](#4-value-stream-mapping-scenarios)
- [4.1 Baseline Example](#4.1-baseline-example)
- [4.2 Mapping Value Streams to Business Capabilities](#4.2-mapping-value-streams-to-business-capabilities)
- [4.3 Heat Mapping Scenario](#4.3-heat-mapping-scenario)

#### 4.1 Baseline Example

In this section, we apply the methods and framework outlined previously to a specific example, then put that example into action using business scenarios and heat maps.

We start with an external stakeholder value stream — the Acquire Retail Product value stream introduced in Figure 1. A more comprehensive scenario that includes heat-mapping and decision-making processes uses the Recruit Employee value stream that was first introduced in the TOGAF® Series Guide to Business Capabilities.

The first step is to define the value stream, as discussed in Section 2.1:

Description The activities involved in looking for, selecting, and obtaining a desired retail product.

Stakeholder A retail shopper wishing to purchase a product.

Value Customers are able to locate desired products and obtain them in a timely manner.

The second step involves decomposing the value stream into a sequence of value-creating stages. Table 1 lists the key elements of each value stream stage, including a description, the participating stakeholders, entry criteria, exit criteria, and the value delivered from each stage. This retail example deals with physical storefronts as well as online sites, so the terms used could apply to either channel or type of customer interaction.

Table 1: Acquire Retail Product Value Stream Stages

Participating Stakeholders

Entrance Criteria

Advertise Channels

The act of making customers aware of the company's products.

Store or Website Owner Marketing

Customer searches for product

Customer selects channel

Retail channel available to customer

TOGAF® Series Guide (2022)

### Tableau 1 (page 18)

| Name | Acquire Retail Product | | --- | --- | | Description | The activities involved in looking for, selecting, and obtaining a desired retail product. | | Stakeholder | A retail shopper wishing to purchase a product. | | Value | Customers are able to locate desired products and obtain them in a timely manner. |

### Tableau 2 (page 18)

| Value Stream |  | Participating | Entrance | Exit |  | | --- | --- | --- | --- | --- | --- | |  | Description |  |  |  | Value Items | | Stage |  | Stakeholders | Criteria | Criteria |  | | Advertise Channels | The act of making customers aware of the company's products. | Store or Website Owner Marketing | Customer searches for product | Customer selects channel | Retail channel available to customer |

![Image extraite page 18](./images/image-001.jpeg)

Participating Stakeholders

Entrance Criteria

Display Merchandise

The act of presenting products in a physical or searchable digital form.

Customer selects channel

Customer views products

Product options provided to customer

Enable Selection

The act of enabling filtering and assessments of the best product(s) matched to the customer’s needs.

Customer views products

Customer selects product

Desired product located

Process Payment

The act of taking and processing payment from the customer.

Customer selects product

Charges paid

Delivery commitment

Charges paid Product

Deliver Merchandise

The act of getting the product into the customer's hands.

Product in user's possession

delivered

#### 4.2 Mapping Value Streams to Business Capabilities

The second example focuses on creating internal business value via the activity of recruiting employees to join the business. It provides a more detailed example of mapping value stream stages to business capabilities and performing a gap analysis.

Description The activities involved in identifying and hiring suitably qualified employees.

Stakeholder A Hiring Manager looking to fill a specific position.

Value A new employee with good fit for the job, hired rapidly, and working productively.

How would a business determine whether this was an important value stream, worth the effort to model and apply to business decisions? It may result from a specific need or pain point that the business is currently suffering such as inefficiencies associated with disparate activities related to recruitment, or it may be part of a strategic assessment at an enterprise level to identify and document all of the core value streams for the company.

Once the need to model a value stream has been identified, pull together the right business stakeholders and subject matter experts to map out a draft value stream. Identify the major activities or stages that deliver chunks of business value, but without specifying the underlying processes, roles, information, or technologies that are required to execute that stage. The value stream diagram describes the value stream stages that generate the desired business impact, independent of the business capabilities required to perform it or assessments on whether it is performing optimally in the current state.

Value Streams

### Tableau 1 (page 19)

| Value Stream |  | Participating | Entrance | Exit |  | | --- | --- | --- | --- | --- | --- | |  | Description |  |  |  | Value Items | | Stage |  | Stakeholders | Criteria | Criteria |  | | Display Merchandise | The act of presenting products in a physical or searchable digital form. | Store Employees Inventory Manager Web Designer | Customer selects channel | Customer views products | Product options provided to customer | | Enable Selection | The act of enabling filtering and assessments of the best product(s) matched to the customer’s needs. | Store Employees Web Designer Retail Shopper | Customer views products | Customer selects product | Desired product located | | Process Payment | The act of taking and processing payment from the customer. | Cashier Financial Entities Retail Shopper | Customer selects product | Charges paid | Delivery commitment | | Deliver Merchandise | The act of getting the product into the customer's hands. | Warehousing Transportation Retail Shopper | Charges paid | Product delivered | Product in user's possession |

### Tableau 2 (page 19)

| Name | Recruit Employee | | --- | --- | | Description | The activities involved in identifying and hiring suitably qualified employees. | | Stakeholder | A Hiring Manager looking to fill a specific position. | | Value | A new employee with good fit for the job, hired rapidly, and working productively. |

This first round of modeling may expose the fact that key experts who can cover the full, end-to- end value stream are missing from the room, so the modeling process will have to be done iteratively. As further refinement and alignment is achieved (usually with guidance from the Business Architect to ensure adherence to proven principles and rules), a value stream diagram such as the example shown in Figure 3 emerges.

The next iteration involves the same experts developing clear definitions for each value stream stage, identifying the participating stakeholder(s) for each, and the value delivered at each stage (as shown in Table 2).

Table 2: Recruit Employee Value Stream Stages

Participating Stakeholders

Entrance Criteria

Define Position

The act of determining the need for staffing, identifying skills and qualifications, and documenting them.

Staffing changes identified

Recruitment needs identified

Time and expense saved on search for candidates

Recruiter Recruitment needs identified

Communicate Position

The act of advertising, posting, or sending requisition information to available portals and recruitment events.

Positions communi- cated

High likelihood of finding qualified candidates

Assess Responses

The act of receiving, logging, distributing, and scoring candidate responses and additional checks.

Positions communi- cated

Qualified responses selected

Efficient use of interview time and costs

Interview Candidates

The act of communicating with candidates, arranging transport, and scheduling and conducting interviews.

Qualified responses selected

Hiring decision

Selection of the best employee

TOGAF® Series Guide (2022)

### Tableau 1 (page 20)

| Value Stream |  | Participating | Entrance | Exit |  | | --- | --- | --- | --- | --- | --- | |  | Description |  |  |  | Value Items | | Stage |  | Stakeholders | Criteria | Criteria |  | | Define Position | The act of determining the need for staffing, identifying skills and qualifications, and documenting them. | Hiring Manager HR Recruitment Lead | Staffing changes identified | Recruitment needs identified | Time and expense saved on search for candidates | | Communicate Position | The act of advertising, posting, or sending requisition information to available portals and recruitment events. | Recruiter | Recruitment needs identified | Positions communi- cated | High likelihood of finding qualified candidates | | Assess Responses | The act of receiving, logging, distributing, and scoring candidate responses and additional checks. | Hiring Manager Recruiter | Positions communi- cated | Qualified responses selected | Efficient use of interview time and costs | | Interview Candidates | The act of communicating with candidates, arranging transport, and scheduling and conducting interviews. | Hiring Manager Candidate Employee | Qualified responses selected | Hiring decision | Selection of the best employee |

![Image extraite page 20](./images/image-002.jpeg)

Participating Stakeholders

Entrance Criteria

Onboard Employee

The act of making an offer, then triggering the embedded value stream for all activities involved in integrating the employee into the work environment.

Hiring decision

Employee onboarded

Productive workforce, meeting business commitments

Finally, the group of experts (guided by the Business Architect) uses the company’s business capability model to map the enabling business capabilities to each value stream stage. The process involves focusing on each stage (in order), and then selecting the business capabilities that are most critical to enabling that stage. The level of detail, or how far down to go in the capability hierarchy, is driven by clarity on the specific capabilities in the company that contribute directly to supporting that stage and business value.

If every level 2 capability within a level 1 (parent) capability has a direct role in enabling that stage, then the mapping only needs to show the level 1 entry. For example, under the Interview Candidates value stream stage, if the level 2 child capabilities under HR Management comprise the complete set, then showing the level 1 capability is sufficient. As shown in Figure 4, if only certain level 2 capabilities are included (or even lower levels), then each of those lower levels needs to be shown explicitly.

Note that most of these business capabilities are supporting capabilities, in the nomenclature of the three tiers introduced in the TOGAF® Series Guide to Business Capabilities. They focus on the ability to manage key functions inside the business (in contrast to market customer-facing capabilities or strategic planning capabilities). Value streams relating to products or services sold by the business (such as the Acquire Retail Product value stream used in the earlier example) will typically map to more capabilities in the other tiers.

Value Streams

### Tableau 1 (page 21)

| Value Stream |  | Participating | Entrance | Exit |  | | --- | --- | --- | --- | --- | --- | |  | Description |  |  |  | Value Items | | Stage |  | Stakeholders | Criteria | Criteria |  | | Onboard Employee | The act of making an offer, then triggering the embedded value stream for all activities involved in integrating the employee into the work environment. | Employee HR Security Facilities Finance IT | Hiring decision | Employee onboarded | Productive workforce, meeting business commitments |

![Image extraite page 21](./images/image-003.jpeg)

#### 4.3 Heat Mapping Scenario

Our fictional company has been hiring in response to growing market demand. The acceptance rate has been trending down, and the buzz on social media suggests that the company has not been treating new employees well. HR initiates a business capability and value stream analysis to determine how that could be happening.

The Recruitment Director assembles a cross-functional team including Program Management, Finance, Asset Management, and the company’s lead Business Architect. The Business Architect takes the team through the Recruit Employee value stream and helps them to refine it to better represent their company’s approach in the future. The Business Architect also guides the team in mapping their business capabilities to the value stream stages of the target or future- state value stream, resulting in the value stream-to-capability cross-mapping shown in Figure 4.

Next, the Recruitment Director provides a description of the problem, specifically the growing issue with employee acceptance rates. Using the subject matter expertise within the room, the Business Architect looks at how well each business capability supports the required value to be delivered from the respective value stream stage (looking vertically up the value stream map), with a focus on the issues around offer acceptance. This results in an initial heat map showing a couple of reds (significant gaps between what is needed to deliver business value and how it works today) and a few yellows (some shifts needed). The Program Manager is insistent that the biggest problem lies in how long it takes to provide new employees with a computer, network access, and mobile devices, but the HR Director and Business Architect suspect that the issue isn’t that simple and recommend using the heat map as a focus for gathering more detailed information about each of the gap areas before reaching a conclusion.

A week later, the team reconvenes with more information in hand. As each representative relays their findings along with a deeper understanding of cause and effect, a key theme emerges. It turns out that an employee in IT, who retired four months back, used to manually track the onboarding sequence from start date through orientation, security processing and identification, office space allocation, asset provisioning, and turning on network and system access for the employee. IT had assigned a person to perform that task because a lack of computing assets had been called out as a critical failure in the past. The root cause was the lack of a role to track the whole onboarding sequence. Since this person retired and nobody else had taken on the role, new employees had been experiencing much longer delays from onboarding to reach full productivity.

The team updated the heat map to that shown in Figure 5, making two critical changes. First, the team recognized that Policy Dissemination was a key capability enabling this value stream, and added it to the first value stream stage. Second, the gaps were recognized as driving a need for a new subordinate value stream to recognize the broad set of functions, systems, and roles touching employee onboarding, with the subsequent need for a value stream owner to improve company recruitment.

TOGAF® Series Guide (2022)

Value Streams

![Image extraite page 23](./images/image-004.png)

## 4.1 Baseline Example

#### 4.1 Baseline Example

In this section, we apply the methods and framework outlined previously to a specific example, then put that example into action using business scenarios and heat maps.

We start with an external stakeholder value stream — the Acquire Retail Product value stream introduced in Figure 1. A more comprehensive scenario that includes heat-mapping and decision-making processes uses the Recruit Employee value stream that was first introduced in the TOGAF® Series Guide to Business Capabilities.

The first step is to define the value stream, as discussed in Section 2.1:

Description The activities involved in looking for, selecting, and obtaining a desired retail product.

Stakeholder A retail shopper wishing to purchase a product.

Value Customers are able to locate desired products and obtain them in a timely manner.

The second step involves decomposing the value stream into a sequence of value-creating stages. Table 1 lists the key elements of each value stream stage, including a description, the participating stakeholders, entry criteria, exit criteria, and the value delivered from each stage. This retail example deals with physical storefronts as well as online sites, so the terms used could apply to either channel or type of customer interaction.

Table 1: Acquire Retail Product Value Stream Stages

Participating Stakeholders

Entrance Criteria

Advertise Channels

The act of making customers aware of the company's products.

Store or Website Owner Marketing

Customer searches for product

Customer selects channel

Retail channel available to customer

TOGAF® Series Guide (2022)

### Tableau 1 (page 18)

| Name | Acquire Retail Product | | --- | --- | | Description | The activities involved in looking for, selecting, and obtaining a desired retail product. | | Stakeholder | A retail shopper wishing to purchase a product. | | Value | Customers are able to locate desired products and obtain them in a timely manner. |

### Tableau 2 (page 18)

| Value Stream |  | Participating | Entrance | Exit |  | | --- | --- | --- | --- | --- | --- | |  | Description |  |  |  | Value Items | | Stage |  | Stakeholders | Criteria | Criteria |  | | Advertise Channels | The act of making customers aware of the company's products. | Store or Website Owner Marketing | Customer searches for product | Customer selects channel | Retail channel available to customer |

![Image extraite page 18](./images/image-001.jpeg)

## 4.2 Mapping Value Streams to Business Capabilities

Participating Stakeholders

Entrance Criteria

Display Merchandise

The act of presenting products in a physical or searchable digital form.

Customer selects channel

Customer views products

Product options provided to customer

Enable Selection

The act of enabling filtering and assessments of the best product(s) matched to the customer’s needs.

Customer views products

Customer selects product

Desired product located

Process Payment

The act of taking and processing payment from the customer.

Customer selects product

Charges paid

Delivery commitment

Charges paid Product

Deliver Merchandise

The act of getting the product into the customer's hands.

Product in user's possession

delivered

#### 4.2 Mapping Value Streams to Business Capabilities

The second example focuses on creating internal business value via the activity of recruiting employees to join the business. It provides a more detailed example of mapping value stream stages to business capabilities and performing a gap analysis.

Description The activities involved in identifying and hiring suitably qualified employees.

Stakeholder A Hiring Manager looking to fill a specific position.

Value A new employee with good fit for the job, hired rapidly, and working productively.

How would a business determine whether this was an important value stream, worth the effort to model and apply to business decisions? It may result from a specific need or pain point that the business is currently suffering such as inefficiencies associated with disparate activities related to recruitment, or it may be part of a strategic assessment at an enterprise level to identify and document all of the core value streams for the company.

Once the need to model a value stream has been identified, pull together the right business stakeholders and subject matter experts to map out a draft value stream. Identify the major activities or stages that deliver chunks of business value, but without specifying the underlying processes, roles, information, or technologies that are required to execute that stage. The value stream diagram describes the value stream stages that generate the desired business impact, independent of the business capabilities required to perform it or assessments on whether it is performing optimally in the current state.

Value Streams

### Tableau 1 (page 19)

| Value Stream |  | Participating | Entrance | Exit |  | | --- | --- | --- | --- | --- | --- | |  | Description |  |  |  | Value Items | | Stage |  | Stakeholders | Criteria | Criteria |  | | Display Merchandise | The act of presenting products in a physical or searchable digital form. | Store Employees Inventory Manager Web Designer | Customer selects channel | Customer views products | Product options provided to customer | | Enable Selection | The act of enabling filtering and assessments of the best product(s) matched to the customer’s needs. | Store Employees Web Designer Retail Shopper | Customer views products | Customer selects product | Desired product located | | Process Payment | The act of taking and processing payment from the customer. | Cashier Financial Entities Retail Shopper | Customer selects product | Charges paid | Delivery commitment | | Deliver Merchandise | The act of getting the product into the customer's hands. | Warehousing Transportation Retail Shopper | Charges paid | Product delivered | Product in user's possession |

### Tableau 2 (page 19)

| Name | Recruit Employee | | --- | --- | | Description | The activities involved in identifying and hiring suitably qualified employees. | | Stakeholder | A Hiring Manager looking to fill a specific position. | | Value | A new employee with good fit for the job, hired rapidly, and working productively. |

This first round of modeling may expose the fact that key experts who can cover the full, end-to- end value stream are missing from the room, so the modeling process will have to be done iteratively. As further refinement and alignment is achieved (usually with guidance from the Business Architect to ensure adherence to proven principles and rules), a value stream diagram such as the example shown in Figure 3 emerges.

The next iteration involves the same experts developing clear definitions for each value stream stage, identifying the participating stakeholder(s) for each, and the value delivered at each stage (as shown in Table 2).

Table 2: Recruit Employee Value Stream Stages

Participating Stakeholders

Entrance Criteria

Define Position

The act of determining the need for staffing, identifying skills and qualifications, and documenting them.

Staffing changes identified

Recruitment needs identified

Time and expense saved on search for candidates

Recruiter Recruitment needs identified

Communicate Position

The act of advertising, posting, or sending requisition information to available portals and recruitment events.

Positions communi- cated

High likelihood of finding qualified candidates

Assess Responses

The act of receiving, logging, distributing, and scoring candidate responses and additional checks.

Positions communi- cated

Qualified responses selected

Efficient use of interview time and costs

Interview Candidates

The act of communicating with candidates, arranging transport, and scheduling and conducting interviews.

Qualified responses selected

Hiring decision

Selection of the best employee

TOGAF® Series Guide (2022)

### Tableau 1 (page 20)

| Value Stream |  | Participating | Entrance | Exit |  | | --- | --- | --- | --- | --- | --- | |  | Description |  |  |  | Value Items | | Stage |  | Stakeholders | Criteria | Criteria |  | | Define Position | The act of determining the need for staffing, identifying skills and qualifications, and documenting them. | Hiring Manager HR Recruitment Lead | Staffing changes identified | Recruitment needs identified | Time and expense saved on search for candidates | | Communicate Position | The act of advertising, posting, or sending requisition information to available portals and recruitment events. | Recruiter | Recruitment needs identified | Positions communi- cated | High likelihood of finding qualified candidates | | Assess Responses | The act of receiving, logging, distributing, and scoring candidate responses and additional checks. | Hiring Manager Recruiter | Positions communi- cated | Qualified responses selected | Efficient use of interview time and costs | | Interview Candidates | The act of communicating with candidates, arranging transport, and scheduling and conducting interviews. | Hiring Manager Candidate Employee | Qualified responses selected | Hiring decision | Selection of the best employee |

![Image extraite page 20](./images/image-002.jpeg)

Participating Stakeholders

Entrance Criteria

Onboard Employee

The act of making an offer, then triggering the embedded value stream for all activities involved in integrating the employee into the work environment.

Hiring decision

Employee onboarded

Productive workforce, meeting business commitments

Finally, the group of experts (guided by the Business Architect) uses the company’s business capability model to map the enabling business capabilities to each value stream stage. The process involves focusing on each stage (in order), and then selecting the business capabilities that are most critical to enabling that stage. The level of detail, or how far down to go in the capability hierarchy, is driven by clarity on the specific capabilities in the company that contribute directly to supporting that stage and business value.

If every level 2 capability within a level 1 (parent) capability has a direct role in enabling that stage, then the mapping only needs to show the level 1 entry. For example, under the Interview Candidates value stream stage, if the level 2 child capabilities under HR Management comprise the complete set, then showing the level 1 capability is sufficient. As shown in Figure 4, if only certain level 2 capabilities are included (or even lower levels), then each of those lower levels needs to be shown explicitly.

Note that most of these business capabilities are supporting capabilities, in the nomenclature of the three tiers introduced in the TOGAF® Series Guide to Business Capabilities. They focus on the ability to manage key functions inside the business (in contrast to market customer-facing capabilities or strategic planning capabilities). Value streams relating to products or services sold by the business (such as the Acquire Retail Product value stream used in the earlier example) will typically map to more capabilities in the other tiers.

Value Streams

### Tableau 1 (page 21)

| Value Stream |  | Participating | Entrance | Exit |  | | --- | --- | --- | --- | --- | --- | |  | Description |  |  |  | Value Items | | Stage |  | Stakeholders | Criteria | Criteria |  | | Onboard Employee | The act of making an offer, then triggering the embedded value stream for all activities involved in integrating the employee into the work environment. | Employee HR Security Facilities Finance IT | Hiring decision | Employee onboarded | Productive workforce, meeting business commitments |

![Image extraite page 21](./images/image-003.jpeg)

## 4.3 Heat Mapping Scenario

#### 4.3 Heat Mapping Scenario

Our fictional company has been hiring in response to growing market demand. The acceptance rate has been trending down, and the buzz on social media suggests that the company has not been treating new employees well. HR initiates a business capability and value stream analysis to determine how that could be happening.

The Recruitment Director assembles a cross-functional team including Program Management, Finance, Asset Management, and the company’s lead Business Architect. The Business Architect takes the team through the Recruit Employee value stream and helps them to refine it to better represent their company’s approach in the future. The Business Architect also guides the team in mapping their business capabilities to the value stream stages of the target or future- state value stream, resulting in the value stream-to-capability cross-mapping shown in Figure 4.

Next, the Recruitment Director provides a description of the problem, specifically the growing issue with employee acceptance rates. Using the subject matter expertise within the room, the Business Architect looks at how well each business capability supports the required value to be delivered from the respective value stream stage (looking vertically up the value stream map), with a focus on the issues around offer acceptance. This results in an initial heat map showing a couple of reds (significant gaps between what is needed to deliver business value and how it works today) and a few yellows (some shifts needed). The Program Manager is insistent that the biggest problem lies in how long it takes to provide new employees with a computer, network access, and mobile devices, but the HR Director and Business Architect suspect that the issue isn’t that simple and recommend using the heat map as a focus for gathering more detailed information about each of the gap areas before reaching a conclusion.

A week later, the team reconvenes with more information in hand. As each representative relays their findings along with a deeper understanding of cause and effect, a key theme emerges. It turns out that an employee in IT, who retired four months back, used to manually track the onboarding sequence from start date through orientation, security processing and identification, office space allocation, asset provisioning, and turning on network and system access for the employee. IT had assigned a person to perform that task because a lack of computing assets had been called out as a critical failure in the past. The root cause was the lack of a role to track the whole onboarding sequence. Since this person retired and nobody else had taken on the role, new employees had been experiencing much longer delays from onboarding to reach full productivity.

The team updated the heat map to that shown in Figure 5, making two critical changes. First, the team recognized that Policy Dissemination was a key capability enabling this value stream, and added it to the first value stream stage. Second, the gaps were recognized as driving a need for a new subordinate value stream to recognize the broad set of functions, systems, and roles touching employee onboarding, with the subsequent need for a value stream owner to improve company recruitment.

TOGAF® Series Guide (2022)

Value Streams

![Image extraite page 23](./images/image-004.png)
