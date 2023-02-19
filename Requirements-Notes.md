# General Requirement Statement Notes

* Software Requirement: A property that must be exhibited by a system to solve some problem in the real world 

* Requirements come from different stakeholders in organization 

* Requirements need to be verifiable 

  * Within available resource constraints 

* Priority ratings for requirements for tradeoffs 

* Status values for progress monitoring 

* Unique identifiers for tracking throughout project 

* Software projects are vulnerable when requirements activities are not done properly

* Requirements should be clear, unambiguous, and quantitative when possible


## Product and Process Requirements

A product requirement is a need or constraint on the actual software product's behavior while a process requirement is a constraint on the development process used to create the software product. A product requirement directly affects the end product while a process requirement affects the approach that developers take to create the product and implement product requirements.


## Functional and Nonfunctional Requirements

A functional requirement describes the actual behavior of a specific aspect of the system and that behavior is directly testable for the desired result. A nonfunctional requirement constrains how these behaviors are carried out in terms of performance, security, reliability and various other factors.


## Requirements Construct

Requirements should be composed using explicit syntax and should include very specific attributes. Requirements should include the subject, measurable conditions, actions, constraints, and assumptions. The requirements should be verifiable through direct testing or measurement and should satisfy a single stakeholder concern. Requirements should use specific keywords to make them easily identifiable such as "shall" for mandatory binding provisions. Requirements should follow a specific template or structure in the following order: condition, subject, action, object, constraint of action or alternatively subject, action, constraint of action. Conditions provide the quantifiable and measurable attributes that can be directly validated and verified for accuracy. Constraints provide bounds for implementing the functionality, specifying what limitations must be accounted for such as existing systems the solution needs to fit into, project duration, budget, user capabilities, and many other external factors. Requirements should be ranked to establish priority levels across the project.

**Source:** “29148-2018 - ISO/IEC/IEEE International Standard - Systems and 
              Software Engineering -- Life Cycle Processes -- Requirements 
              Engineering - IEEE Standard.” Ieee.org, 2018, 
              ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8559686.


## Characteristics of Individual Requirements

Requirements should be necessary to the system to carry out a specific function so that if the requirement were not present, the system would not be able to perform this function properly. Requirements should include appropriate detail without imposing architecture or design constraints. They should be unambiguous such that they can only be interpreted in one way. They should be complete such that no other information is needed to understand the requirement. They should be singular such that they describe only one aspect or behavior of the system. They should be feasible such that they can be implemented within the established constraints. They should be verifiable such that they can be measured directly or tested in some way. They should be correct such that they are accurate in the context of the whole system. They should be conforming such that they adhere to established standards for structure, style, and content.

**Source:** “29148-2018 - ISO/IEC/IEEE International Standard - Systems and 
              Software Engineering -- Life Cycle Processes -- Requirements 
              Engineering - IEEE Standard.” Ieee.org, 2018, 
              ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8559686.


## Requirements Language Criteria

Requirements should use specific language and should avoid unbounded, vague, general and ambiguous terms. This way verifiability and single interpretation are ensured. Requirements should describe what is needed for a system and should not describe how it will be implemented. Decisions about design or architecture should be left out of requirements specification. The requirements, architecture, and design processes can be revisited throughout the project to ensure they are continually aligned. Any assumptions and definitions associated with a requirement should be documented in the requirement's attributes.

**Source:** “29148-2018 - ISO/IEC/IEEE International Standard - Systems and 
              Software Engineering -- Life Cycle Processes -- Requirements 
              Engineering - IEEE Standard.” Ieee.org, 2018, 
              ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8559686.


## Requirements Attributes

Requirements should have the following attributes associated with them. They should have identification such that they can be uniquely identified from others with a number, name, etc. to facilitate tracking of requirements. Requirements should have a version number such that the most current version and history can be tracked and the amount of volatility of the requirement is indicated. They should have an owner who manages status, approves changes, and maintains the requirement. They should have stakeholder priority such that each requirement is ranked within a defined system facilitating trade-offs and balancing of changes later in the project. They should have risk such that values are assigned to each requirement based on factors from syntax and structure to feasibility and attainability. They should have rationale describing the reason why the requirement is necessary in the context of the system, with evidence as applicable. They should have difficulty such that a difficulty value is given to each requirement facilitating cost forecasting and time allocation. They should have a type such that they can be categorized into groups of defined types such as functional, quality or interface requirements facilitating organization, tracking and documentation of requirements.

**Source:** “29148-2018 - ISO/IEC/IEEE International Standard - Systems and 
              Software Engineering -- Life Cycle Processes -- Requirements 
              Engineering - IEEE Standard.” Ieee.org, 2018, 
              ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8559686.


# Sample Requirement Statement

When a user submits the Estimate Request Form, the system shall deliver the request to the business owner within 1 minute.


## Characteristics of this Individual Requirement

* **Necessary:** This requirement defines an essential capability to the system as if the estimate requests are not delivered to the business owner, there will be a deficiency in the system as a whole.

* **Appropriate:** This requirement uses an appropriate amount of detail and abstraction and does not inflict any architecture or design constraints on the system.

* **Unambiguous:** This requirement is stated simply and concisely, and can be interpreted in only one way.

* **Complete:** This requirement includes all necessary information to understand it and completely describes the associated system behavior.

* **Singular:** This requirement describes one specific behavior or function of the system and cannot be broken down further into separate requirements.

* **Feasible:** This requirement can be implemented within established constraints as the condition can be easily met with many architectures and designs with low cost and man hours.

* **Verifiable:** This requirement is able to be tested on the grounds that the request is successfully delivered within the allotted time (1 minute), therefore making it measurable as well.

* **Correct:** This requirement accurately represents the need of the system for estimate requests to be delivered from users to the business owner.

* **Conforming:** This requirement uses approved standard keywords and syntax as defined in 29148-2018 5.2.4: Requirements Construct.


## Requirements Language Criteria

This requirement clearly states what behavior is needed out of the system and does not include any design or architecture considerations or constraints. The requirement does not specify how the behavior should be implemented, it only specifies what should be done by the system. There are no vague, general, ambiguous, or unbounded terms used in the requirement as defined in 29148-2018 5.2.7: Requirement Language Criteria.


## Requirements Attributes

* **Identification:** Estimate_Request.Submit

* **Stakeholder Priority:**
  * Scale: 1-5. 1 = Highest Priority. 5 = Lowest Priority
  * Priority Rating: 1
  * Status Value: 0%

* **Type:** This requirement is a product requirement as it specifies specific behavior that the software product should exhibit, and does not include any information about the process developers should take to implement this behavior. This requirement is also a functional requirement as it describes a specific behavior of one aspect of the system and is directly testable for its intended result.
