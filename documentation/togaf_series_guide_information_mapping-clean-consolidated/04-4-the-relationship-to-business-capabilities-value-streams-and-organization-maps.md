# 4 The Relationship to Business Capabilities, Value Streams, and Organization Maps

## Sommaire

- [4 The Relationship to Business Capabilities, Value Streams, and Organization Maps](#4-the-relationship-to-business-capabilities-value-streams-and-organization-maps)

The Relationship to Business Capabilities, Value Streams, and Organization Maps

While data is often considered an IT domain, business information is the baseline from which business knowledge evolves. Business Architecture requires a way to talk about business information concepts unhindered by the restrictions of IT systems. For example, in Business Architecture it is appropriate to talk about “customer motivation”, a domain concept that is not realizable in an IT system because it is not possible to directly read the mind of a customer.

As covered above, there are multiple acceptable methods to initially develop the Information Map. When relating the concepts to other aspects of Business Architecture, however, the first step is generally linking information to business capabilities. The Information Map is most closely tied to the business capability map, where information concepts are used by business capabilities when designing future-state Business Architectures as well as subsequent information systems. Business capabilities typically establish information concepts.

For example, the Investment Management capability can be defined as the “ability to identify, develop, analyze, valuate, exchange, acquire, dispose of, and report on any type of monetary asset purchased with the idea that the asset will provide income in the future or will be sold at a higher price for a profit”. While the primary information concept for this capability is Investment, additional information concepts are used by Investment Management and, conversely, Investment information is used by other capabilities. A subset of capability-to- information cross-mappings involved in framing an Investment are represented in Figure 2. A more comprehensive mapping would include Agreement, Partner, and other capabilities and information concepts.

TOGAF® Series Guide (2022)

![Image extraite page 14](./images/image-001.png)

Each capability in Figure 2 requires and modifies information concepts directly related to that capability, such as Investment Management, which modifies Investment information. In addition, Investment Management requires Financial Instrument information as well as information on the Financial Transaction marking the execution of the trade. Similarly, Payment Management requires Investment Information, and Financial Transaction Management requires Investment and Payment information. Notice that in each of these examples the business artifacts can be characterized and related without assuming specific implementations, such as data repositories and business systems. This mapping allows many approaches for assigning roles to execute processes, more powerful architectural assessments, and a broader array of solutions.

The relationship of information to value streams is subtler and more indirect. The use of information concepts is through the business capabilities that modify information content through outcomes. This is a key distinction since using value streams directly to drive usage of information probably indicates the architect is really modeling the implemented business process, not the value-delivering activities at a more abstract level. Value streams, however, do provide the value measurement that drives the assessment of business capability gaps,1 which in turn are assessed through business information (as well as roles, processes, and resources such as technologies).

Finally, Information Maps have a relationship to stakeholder maps. If your business already has a stakeholder map, it can be used to help define information concepts in the Information Map. In order to derive the most value from the Information Map, it is important to maintain independence from the organization map. Relationships of information to business unit, partner, or collaborative team (in the organization map) are discoverable by tracing to business capabilities. Then the architect traces usage of information concepts to those business capabilities as part of building a framework (the Business Architecture foundation) or as part of solving a specific set of business problems.

1 See the example in the referenced TOGAF Series Guide: Value Streams, page 13.

Information Mapping
