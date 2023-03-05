# Business Requirements Specification (BRS) v1.0 03/04/2023



***



# Table of Contents

* [List of Figures](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#list-of-figures)

* [List of Tables](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#list-of-tables)

* [Definitions](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#definitions)

* [References](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#references)

* [Acronyms and Abbreviations](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#acronyms-and-abbreviations)

* [System Definition](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#system-definition)

  * [System Requirements](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#system-requirements)

  * [System Objectives](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#system-objectives)

  * [Target Environment](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#target-environment)

  * [Constraints](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#constraints)

  * [Assumptions](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#assumptions)

  * [Nonfunctional Requirements](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#nonfunctional-requirements)



* 1 [Introduction](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#1-introduction)

  * 1.1 [Business Purpose](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#11-business-purpose)

  * 1.2 [Business Scope](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#12-business-scope)

  * 1.3 [Business Overview](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#13-business-overview)

  * 1.4 [Major Stakeholders](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#14-major-stakeholders)


* 2 [Business Management Requirements](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#2-business-management-requirements)

  * 2.1 [Business Environment](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#21-business-environment)

  * 2.2 [Mission, Goals, and Objectives](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#22-mission-goals-and-objectives)

  * 2.3 [Business Model](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#23-business-model)

  * 2.4 [Information Environment](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#24-information-environment)


* 3 [Business Operational Requirements](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#3-business-operational-requirements)

  * 3.1 [Business Processes](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#31-business-processes)

  * 3.2 [Business Operational Policies and Rules](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#32-business-operational-policies-and-rules)

  * 3.3 [Business Operational Constraints](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#33-business-operational-constraints)

  * 3.4 [Business Operational Modes](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#34-business-operational-modes)

  * 3.5 [Business Operational Quality](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#35-business-operational-quality)

  * 3.6 [Business Structure](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#36-business-structure)


* 4 [Preliminary Operational Concept of Proposed System](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#4-preliminary-operational-concept-of-proposed-system)

  * 4.1 [Preliminary Operational Concept](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#41-preliminary-operational-concept)

  * 4.2 [Preliminary Operational Scenarios](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#42-preliminary-operational-scenarios)


* 5 [Other Preliminary Lifecycle Concepts](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#5-other-preliminary-lifecycle-concepts)

  * 5.1 [Preliminary Acquisition Concept](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#51-preliminary-acquisition-concept)

  * 5.2 [Preliminary Deployment Concept](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#52-preliminary-deployment-concept)

  * 5.3 [Preliminary Support Concept](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#53-preliminary-support-concept)

  * 5.4 [Preliminary Retirement Concept](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#54-preliminary-retirement-concept)


* 6 [Project Constraints](https://github.com/Brett-Anderson-Software-Solutions/JustFixIt-App-Project/wiki/Business-Requirements-Specification-(BRS)#6-project-constraints)



***



# List of Figures

* Figure 1 - Potential products and services page design of the proposed system.
* Figure 2 - Potential estimate request form design of the proposed system.
* Figure 3 - Potential home page design of the proposed system.



***



# List of Tables



***



# Definitions

* Estimate - Planning the job and providing a potential price for the project to a potential client.
* Bid - The potential price of the home improvement project.
* Project Outline - The complete list of activities to be completed, signifying the project is complete.



***



# References
  * Brad Johnson (Business Owner) at JustFixIt.
  * All business information was communicated by word of mouth as the business does not possess any official documentation for business policies, procedures, operations or objectives.
  * External References:
    * Florida Building Code Online. (n.d.). Retrieved March 4, 2023, from https://www.floridabuilding.org/bc/bc_default.aspx 



***



# Acronyms and Abbreviations



***



# System Definition


## System Requirements
* The system will provide a single point-of-access messaging platform to enable clients (current or new) to communicate directly with the business owner and receive a response within 24 hours.

* The system will display available products and services for clients to browse.

![Wireframe Products and Services](https://user-images.githubusercontent.com/67702118/222939036-e5322f5f-d10e-4254-984a-65a5947d0c2c.png)

Figure 1 - Potential products and services page design of the proposed system.


* The system will allow clients (current or new) to submit an estimate request and receive a response from the business owner within 24 hours.

![Wireframe Estimate Request](https://user-images.githubusercontent.com/67702118/222939145-9520ac1b-0d79-44d3-9556-c47225ab096e.png)

Figure 2 - Potential estimate request form design of the proposed system.


* The system will allow all users to create an account and log in to maintain their communication history.

![Wireframe Home Page](https://user-images.githubusercontent.com/67702118/222939282-c0c0097d-7dae-44d1-99a1-581d2a31cba8.png)

Figure 3 - Potential home page design of the proposed system.


* The system will display photos of previous projects completed by JustFixIt to enable potential clients to see the quality of their work.


## System Objectives
The proposed system aims to automate business operations for JustFixIt from presentation of products and services to communicating with clients. The system will save the business time and resources by centralizing the primary operations of the business on a single platform. Through this single platform, clients (current and new) can browse available products and services of the business and can reach out directly to the business owner if they are interested in pursuing a project. The business owner can then use the same platform to respond to any requests or messages from clients, effectively keeping all the work in one place. This will help to avoid miscommunications with clients as well as communications getting lost in transit. This will greatly improve the organization and efficiency of all communications within the business. 


## Target Environment
The system will operate within the day-to-day operations of the business, being used as the primary communication tool between the business and clients. The business owner and supervisors will work directly with the system to respond to client concerns and requests throughout the day. Clients will work with the system directly to discover products and services and request services from the business. The platform will be able to be accessed from anywhere.


## Constraints
* The system needs to be deployed and operational by 2024.
* The system must be able to be accessed from anywhere at any time.
* The system will need to be available at all times.


## Assumptions
* People that have purchased smartphones, laptops, or tablets are capable and intending to use them to communicate and look at products and services online.
* Typical day-to-day operations and existing projects will not be affected by a possible recession in the near future.
* The average age of clients or the targeted age group will not change in the near future.
* The amount of ongoing projects will continue to grow, requiring more extensive communication efforts.
* The business will grow substantially in the wake of Hurricane Ian as restoration needs are extensive in Southwest Florida.


## Nonfunctional Requirements
* The system will deliver requests and messages within 5 minutes.
* The system will load content for a page within 1 second.
* The system will not go offline for more than 5 minutes at any time.



***



# 1 Introduction
## 1.1 Business Purpose
  * JustFixIt is a residential remodeling company local to Southwest Florida. The business consistently has multiple jobs at different stages happening simultaneously. Due to this, the business has much of its resources spread among various job sites, trailers, a central shop, etc. at any given time. Typically, when supplies are requested on a job site, the site supervisor makes a trip to the nearest hardware store to pick up these supplies. Most of the new supplies being purchased on a daily basis are readily available within the company's inventory, yet there is currently no available method for employees to check the company's inventory from a single point of access. This causes much of the available inventory to get "buried" or become lost or forgotten, therefore causing these in-house supplies to not be completely consumed. This reduces efficiency and increase costs. The business needs a central, single point of access inventory management system to reduce operating costs, increase efficiency of supply usage, and increase overall operational productivity.
## 1.2 Business Scope
  * The domain of operation is residential remodeling, or more generally, construction. The acquisition, storage, and deployment of resources and supplies to various job sites is a large part of ensuring operational efficiency of the business. Employees on the various job sites can get jobs done faster if resources are readily available and their location is known. The proposed system will provide a single point of access to the company's inventory at any given time, allowing employees to track and record inventory as it moves. This will allow supervisors to make informed decisions on how to source supplies as they are needed, making the process of sourcing supplies more efficient and cost effective.
## 1.3 Business Overview
  * The owner of the business as well as the site supervisors participate directly in the process of sourcing supplies for the various job sites on a daily basis. There is a constant issue of operations halting due to lack of resources to complete jobs. Therefore, there is a repeated cycle of supervisors constantly going to hardware stores to puchase new supplies rather than sourcing them from the business' inventory.
## 1.4 Major Stakeholders 
  * The business owner would like the system to reduce costs and increase operational efficiency of the business.
  * The site supervisors would like the system to reduce miscommunications and increase job site productivity.
  * The employees would like the system to be simple and efficient to use.
  * The clients (current and new) would like the system to improve response times for communications with the business.
# 2 Business Management Requirements
## 2.1 Business Environment
  * The nature of the business is influenced by state and local laws and building codes that regulate the construction industry including the Florida Building Code.
## 2.2 Mission, Goals, and Objectives
  * The proposed system will reduce supply costs and increase operational efficiency on job sites. The system will also improve productivity of the site supervisors as they will spend less time going to hardware stores to purchase supplies.
## 2.3 Business Model
  * Better planning from the start of each job and throughout the duration of the project until completion, performed by the supervisors using the inventory management system. This will ensure in-house supplies are used first and used to completion before purchasing new supplies. Employees will use the system to identify what supplies they have readily available around them and to log locations and amounts used of materials when storing them.
## 2.4 Information Environment
  * A single point of access database will store all conversations between the business and clients as well as products and services data.
# 3 Business Operational Requirements
## 3.1 Business Processes
  * Bidding potential jobs - This involves the business owner or a supervisor going to a client's home to provide a bid for a potential project.
  * Job preparation - This involves acquiring necessary supplies and readying the job site for a new project to begin.
  * Completing the job - This involves completing the actual work involved in the project.
  * Generating invoices for completed jobs - This involves requesting payment from clients for completed services.
## 3.2 Business Operational Policies and Rules
  * This business does not have a documented policies and procedures manual as it is a small, local business.
## 3.3 Business Operational Constraints
## 3.4 Business Operational Modes
## 3.5 Business Operational Quality
## 3.6 Business Structure
  * Business Owner
  * Supervisor
  * Site supervisors
  * Employees (Laborers)
# 4 Preliminary Operational Concept of Proposed System
## 4.1 Preliminary Operational Concept
* Operational Policies and Constraints
  * In accordance with business operational policies, the system will ensure same day communication with clients. The business operates strictly within Southwest Florida, particularly Collier and Lee counties. The platform will inform potential clients on these geographical limits before allowing them to request an estimate or begin communications with the business.
* Description of the Proposed System
  * The system will consist of a single-point-of-access platform that showcases products and services offered. The platform will also enable open communication between the business and clients and will be the primary communication method for clients. The system will facilitate opening new projects as clients will be able to request estimates through the platform.
* Modes of System Operation
  * The system will have the following modes of operation:
    * Discovery - Users will explore products and services offered on the platform.
    * Communication - Users will be able to communicate directly with the business through the platform.
    * Scheduling/Requests - Users can request estimates from the business and request a specific date and time preferred.
* User Classes and Other Involved Personnel
  * The primary user class will be clients of the business as they will use the platform for discovery, communication, and requests. The owner and supervisors of the business will also use the platform for communication with clients and evaluating estimate requests for scheduling purposes.
* Support Environment
  * The development firm (I) will provide support throughout employee training for use of the system. The firm will also provide long-term support and maintenance for the system throughout the life of the system.
## 4.2 Preliminary Operational Scenarios
1. Client Discovery
  * Potential clients will browse the products and service offered on the platform to see if the company is a good fit for their home improvement project. If the potential client decides to move forward with the company for their project, they can initiate an estimate request through the platform, requesting the business to come to their home and provide a bid for the desired home improvement project. The business owner can then confirm scheduling or respond to their request through the platform.
2. Communication Between Business Owner and Client
  * A client wants to add painting of the full interior of their home to an ongoing project. The client uses the platform to send a message to the business owner requesting an estimate for this addition to the project. The business owner responds the same day informing the client of a price and updated timeline for the addition to the project. The client responds confirming they would like to move forward with this addition to the project. The business owner sends a confirmation message and updated invoice to the client the same day and adds the addition to the project outline.
3. Important Project Updates
  * The business underestimated how long a certain portion of the project would take to complete, and now they are running behind schedule. The business owner needs to inform the client of this change to the timeline and potential additional costs. The business owner immediately sends a message to the client via the platform to inform them of this update. The client responds immediately indicating that they would like to terminate the project due to increased costs and timeline. The business owner can now negotiate the price to try to retain the project or confirm the termination and pull any employees from the project site before any unpaid work is performed.
# 5 Other Preliminary Lifecycle Concepts
## 5.1 Preliminary Acquisition Concept
  * Stakeholders involved in the process of solution development will include the business owner, development firm (me), current clients of the business, supervisors, and employees. The solution and requirements will be sourced from collaboration through meetings and dicussions as well as elicitation through surveys and interviews. Once formed, the solution will be developed by the developing firm (me) while all stakeholders will participate in design decisions throughout the development process. Verification will be implemented by testing on the system (performed by the development firm) as well as frequent deliveries of working software that can be validated by all of the stakeholders.
## 5.2 Preliminary Deployment Concept
  * The developing firm will deliver working software frequently (every 2 weeks) that is discussed with and validated by the stakeholders. Feeedback will be provided and changes will be implemented in the next delivery, if possible. As these deliveries are validated, they will be moved into the production environment iteratively.
## 5.3 Preliminary Support Concept
  * The developmeent firm (myself) will provide direct training to the business owner and employees as well as some current clients. There will be an overview video available as well providing the best ways to use the system effectively. Maintenance support will be performed by the development firm for the life of the system. Engineering and operating support will also be managed by the development firm for the life of the system. No additional support personnel will be required. The business will be able to reach out to the development firm directly for support as needed.
## 5.4 Preliminary Retirement Concept
  * The system will be removed from the production environment when the development firm can no longer support the system or the business requires new methods of attracting business or communicating with customers. The development firm will handle retiring the system by removing access to it from the business slowly as temporary solutions are put in place to replace it.
# 6 Project Constraints
  * The system needs to be deployed and operational by 2024, therefore simplicity will be key in evaluating solutions as there may not be time to create extensive features. Costs of system development will not play a factor in this project as it is being completed at no cost to the business. The business will need to consider server and other hosting costs for the life of the system (if it is deployed on the web).
