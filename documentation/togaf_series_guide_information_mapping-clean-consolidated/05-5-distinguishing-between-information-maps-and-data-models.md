# 5 Distinguishing between Information Maps and Data Models

## Sommaire

- [5 Distinguishing between Information Maps and Data Models](#5-distinguishing-between-information-maps-and-data-models)

Distinguishing between Information Maps and Data Models

To provide examples with familiar content, Figure 1 and Figure 2 are limited to information that could be broken into conceptual data types and, given appropriate Data Architecture practices, resolved into a data schema that can be communicated, used, and stored. Limiting key information concepts only to those captured in data models, however, could lead to significant gaps and wasted investments trying to solve the wrong problem. The data architect will want to use business-focused Information Maps as a source to map into conceptual data, but should understand they are not the same.

For example, a critical type of customer information may be Customer Perception; a characterization of their viewpoint in relation to a specific topic. Another critical type of information for your business may be Product Offering, which has a relationship to Customer Perception where your business needs to know that perception of that product to inform internal planning. A Sales Lead (stakeholder) has the ability to assess customer needs (Customer Analysis — a business capability), which includes the subjective ability (not in a form reducible to a data field), through experience, to assess Customer Perception. The Sales Lead, armed with stored data such as previous sales volume in a customer relationship management system and product characteristics in a product data management system, makes a final recommendation on product development based on their subjective view of Customer Perception. A sample of this relationship is shown in Figure 3.

Customer

Product

is based on

Customer Perception

Product Offering

Information Type

Stakeholder

evaluates establishes impacts the outcome of

Business Capability

Sales Force

Customer Mgmt.

has the ability

Sales

Customer

Lead

Analysis

Usually, however, many types of business information lend themselves to being characterized as data, as long as the reason that the information matters to the business and the relevant relationships are understood first. This includes structured data that lends itself to conventional Data Architecture methods, and unstructured data that modern technologies can consume to provide actionable input if based on sound architecture and well-understood business logic.

TOGAF® Series Guide (2022)

### Tableau 1 (page 16)

| Customer | is based on | Product |  | | --- | --- | --- | --- | | Customer Perception |  | Product Offering |  | | evaluates |  |  | establishes | | Sales Force |  | Customer Mgmt. |  | | Sales Lead |  | Customer Analysis |  | |  |  |  |  |
