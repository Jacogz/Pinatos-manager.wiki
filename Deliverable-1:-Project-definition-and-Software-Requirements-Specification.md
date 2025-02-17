# Table of contents
 * [1. Introduction](#introduction)
   * [1.1 Purpose](#purpose)
   * [1.2 Scope](#scope)
   * [1.3 Product Overview](#product-overview)
     * [1.3.1 Product Perspective](#product-perspective)
     * [1.3.2 Product Functions](#product-functions)
     * [1.3.3 User Characteristics](#user-characteristics)
     * [1.3.4 Limitations](#limitations)
   * [1.4 Definitions](#definitions)
 * [2. References](#references)
 * [3. Specific Requirements](#specific-requirements)
   * [3.1 Functions](#functions)
   * [3.2 Usability Requirements](#usability-requirements)
   * [3.3 Performance Requirements](#performance-requirements)
   * [3.4 Logical Database Requirements](#logical-database-requirements)
   * [3.5 Design Constraints](#design-constraints)
 * [4. Video](#video)
 * [5. Project Management](#project-management)
  

# **Introduction**

 ## **Purpose**
The **Pinatos Management System** (PMS) is Product Lifecycle Management (PLM) tool being developed for the Pinatos clothing brand which is new to the market. In the fashion industry the production process involves a multitude of variables, stages and costs that are quite challenging to handle for entrepreneurs and rising brands, which often results in poor decision making, impaired logistics, loss of products or money and ultimately the financial demise of small clothing brands and companys. This particular system is being developed to smooth out operation challenges, monitor performance and overall provide for Pinatos, and other such fashion undertakings, room to grow and escalate their operations.

 ## **Scope**
PMS as a PLM software will allow for the creation, keeping and tracking of the digital and physical assets the fashion making and clothing production involves in its workings, which are cyclic in nature. Facilitating the keeping, categorizing and navigating of designs and collections; Monitoring of production processes for batches of garments through diverse processes (Often handled by third-party workshops); Keeping and handling of inventory (inputs, stock and outputs); and tracking of financial performance through sales and supply purchase registration. For this the system shall be thinked of and thus built as the integration of the next distinct modules or subsystems:
* Design Manager (DM): Subsystem that registers and groups designs and collections allowing for keeping and navigation of the different garments the company creates.
* Production Manager (PM): Subsystem that monitors production processes and monitors them in real time, through the handling of production batches and third-party workshops.
* Inventory Manager (IM): Subsystem that keeps track of product stock, updating from production (input) and sales (Output).
* Financial Manager (FM): Subsystem that registers the company's cash flow, managing sales, costumer and cost records.
* Report Generator (RG): Subsystem that produces personalized downloadable reports meant for the administrative staff to review the company's performance in different operative areas.
As such, the application being developed will allow the Pinatos team to have a continuous and updated overview on the company's performance and processes. This is intended to facilitate quick and effective decision making, historic and periodic performance evaluation and coordination between company employees.
 ## **Product Overview**

  ### **Product Perspective**
PMS Is a web app built using the Django framework for Python, taking full advantage of the built-in database services, object handling and view rendering functionalities. As a standalone product, it presents interdependency only with the web browsers users will use to access it's endpoints.

Due to possible media intensive data, mostly related to design functionality, a later update of the system might incorporate external database services to allow for faster response times.

  ### **Product Functions**
The web app will:
1. Keep track of design information and group them in collections.
2. Keep track of third-party service providers.
3. Keep track of production batches and monitor processes executed by third-partys.
4. Keep track of inventory inputs and outputs.
5. Keep track of costumers and sales.
6. Keep track of supply purchases.
7. Generate financial and production reports.

  ### **User Characteristics**
The personnel that will be using the web app are:
1. People with basic education level working in inventory and production.
2. People with high education level working at design and management.
3. Pinatos employees.
Given that the app will be employed as a tool for a reduced, intercommunicated group of people from a wide range of economic and educational backgrounds, key aspects for user accessibility are responsiveness, an intuitive user experience and workflow, eliminating the need for any technical expertise to operate the tool. The system is aimed to be approachable, so that a simple basic introduction would suffice for anyone to operate it.

  ### **Limitations**
Some limitations regarding the PMS:  
**a. Regulatory policies:** The system must comply with regulatory policies regarding data privacy and handling of user information as per stated by law.  
**b. Hardware limitations:** The PMS as it scales might encounter physical server-side boundaries in computational power that could impact its availability and performance.  
**c. Interfaces to other applications:** As of the first version there are no integrations with external software products that constraint the development. In later updates that might include electronic receipts, email notifications or OptiTex integration, new functionalities and interfaces shall be built according to the technical specifications of each external service.  
**d. Audit functions:** In order to stay up to industry standards the development process shall undergo continuous evaluation, use scrum agile and other management tools to keep a transparent and organized structure. This in order to identify security concerns and other vulnerabilities the development might need to iterate on to guarantee the product's quality.  
**e. Quality requirements:** The client's needs in scalability and reliability requires careful management of the app's development process.  
**f. Safety and security considerations:** Compliance with data policy and user authentication are the main concerns regarding safety and security, managing these might involve limitations in particular module designs and implementation.  

 ## **Definitions**
|**Term**|**Definition**|
|--------|--------------|
| Design | Is the technical information required to produce a garment, it is produced by a fashion designer containing crucial data such as fabric, processes involved in production, additional supplies, fabric consumption, etc.|
| Collection | Is a set of Designs released at a specific time with a specific theme.|
| Garment | Is a physical instance of a design. |
| Batch | Is a group of multiple garments that are produced at a specific time, through a specific sequence of processes. |
| Third-Party | Term used to refer to external organizations and workshops that partake in the production of garments, being hired to perform a specific task, or set of tasks, in the production process. |
| Costumer | Is a person that purchases one or more products from Pinatos. |
| Sale | Is the registry of a purchase made by a Costumer. |
| Production | Is the process through which raw materials are made into clothes. |
| Inventory | Is a registry of which products and how many of each are in storage and ready to be purchased by a Costumer. |
| PMS | Pinatos Management System. |
| DM | Design Manager. |
| PM | Production Manager. |
| IM | Inventory Manager. |
| FM | Financial Manager. |
| RG | Report Generator. |
| Supply | Raw material used in the production of Garments. |
| Receipt | Registry of a specific purchase made by a client or made to supply providers. |
| Product Lifecycle Management | Is a set of sustainable practices that allow for comprehensive, real-time monitoring of production cycles. |


# **References**
* For reference on Django web framework: https://docs.djangoproject.com/en/5.1/
* For reference on PLM: https://techpacker.com/blog/design/ebook-ultimate-guide-to-plm-for-fashion/
* The lifecycle of products: In the fashion industry a product goes through three distinct phases: ideation and design, production, commercialization. The management of the processes involved in this lifecycle is the main challenge PMS aims to tackle.
* Pinatos: Pinatos is a clothing brand newly stepping in the fashion market in the Medellín metropolitan Area, its goal is to provide fashionable, high quality and affordable garments for young woman. The Pinatos management team as many other entrepreneurs in fashion have to juggle and manage manually the lifecycle of their products, while worrying about administrative decisions, organization and keeping the business running. That's why they've embarked in the development of PMS.


# **Specific Requirements**

 ## **Functions**
|**Code**|**Functional Requirement**|
|-|-|
|FR-1|The system could provide users with the ability to sign in with a user profile using username and password.|
|FR-2|The system could provide admin users with the ability to create a user with specific permissions to access the information and functionality of any given subsystem|
|FR-3|The design manager shall provide permitted users with the ability to create, search, update and delete designs and collections.|
|FR-4|The production manager shall provide permitted users with the ability to create, search, update and delete garments using existing design information.|
|FR-5|The production manager shall provide permitted users with the ability to create batches of garments and assign them to a third party workshops for production.|
|FR-6|During the production of a batch the production manager should display the third-party workshop it was assigned to, the time of assignment and expected delivery time.|
|FR-7|The production manager shall provide admin users with the ability to register third party workshops with their detail and contact information.|
|FR-8|After a third party delivers a batch from production the production manager shall register the delivery and mark it as on time or delayed depending on the actual and expected delivery date.|
|FR-9|After a third party delivers a batch from production, the system shall provide permitted users with the ability to mark the batch as reviewed and specify the number of imperfect units.|
|FR-10|After a batch is reviewed the inventory manager shall register the input of corresponding units.|
|FR-11|The financial manager shall provide permitted users with the ability to create, search, update and delete clients.|
|FR-12|The financial manager shall provide permitted users with the ability to register and search sales specifying client, garments and other pertinent information|
|FR-13|As soon as a sale is completed the inventory manager shall deduct the sold units from inventory.|
|FR-14|The system should provide admin users with the ability to see the history of batches assigned to each third party workshop displaying the delivery and imperfect units details.|
|FR-15|The financial manager should be able to produce sales reports with information of interest given a beginning and end dates.|
|FR-16|The inventory manager should provide admin users to directly modify stocks.|
|FR-17|The production manager could provide permitted users with the ability to create, search, modify and delete supplies|
|FR-18|The financial manager could provide permitted users with the ability to create cost receipts indicating the purchasing of a given supply or set of supplies.|
|FR-19|The production manager could be able to generate production cost register from cross referencing supply, garment and batch information.|
|FR-20|After purchasing supplies the inventory manager could be able to register the input of said supplies.|

 ## **Usability Requirements**
|**Code**|**Requirement**|**Validation Criteria|
|-|-|-|
|UR-1|The system must count with an approachable and intuitive interface such as to minimize confusion and maximize adaptability of new users.|The system's interface and flow should be intuitive enough that a person with very basic experience interacting with digital products is able to infer the functionality of 70% of ui elements.|
|UR-2|The system must guarantee user authentication permissions allow controlled access as intended for each user.| The different modules of the application should be all accessible only to users with administrative permission.|
|UR-3|Descriptive error messages.|When an error occurs in the processing of any request the user must get feedback on which module failed and why.|
|UR-4|During use the system shall allow users to jump between options and functionalities easily| Any two functionalities of a single module shall be no more than 2 clicks away from each other|
|UR-5|While browsing the web page the response time of the system to any request should be fast and fluent.| Any request gets a response in no more than 2 seconds|

 ## **Performance Requirements**
|**Code**|**Requirement**|
|-|-|
|PR-1|The system Shall support up to 50 simultaneous users during peak usage time.|
|PR-2|Media heavy requests such as collection and design navigation shall load in under 5 seconds on average across different devices and browsers.|
|PR-3|Requests for reports spanning 1000 registers or less shall load in under 1 second during normal usage time.|
|PR-4|The system must achieve a minimum availability of 99% per month, excluding scheduled maintenance times.|
|PR-5|The system shall be able to handle jpg, jpeg and png image formats for design registry|

 ## **Logical Database Requirements**
|**Code**|**Requirement**|
|-|-|
|LDR-1|The system shall validate user input using predefined data validation rules before storing it
in the database.|
|LDR-2|The user table shall have a 1 to many relationship with the permission table to handle user access control.|
|LDR-3|The user passwords stored in the database shall be encrypted complying with industry encryption standards to ensure safe access control.|
|LDR-4|Design and receipt tables shall have a column with unique indexes per row to improve search response times and reduce database loads.|
|LDR-5|The receipt table shall have many to many relations with design and client tables to allow for data cross-referencing and optimize report generation.|

 ## **Design Constraints**
* The application shall be developed using Django's template view model architecture.
* The frontend of the application shall be developed using bootstrap's toolkit.
* The application's code must be structured, commented and documented according to industry standards. So that new developers can approach it easily.
 
# **Video**
Hello! My name is Jacobo, Im performing as product owner and developer in the making of the Pinatos Management System. Did you know the textile industry in Colombia has over a hundred years of trajectory? It's an ever-growing business, so high stakes and fast paced that entrepreneurs in the industry can hardly keep up with it while juggling trends, costs, production costs and logistics, branding, marketing... The devil wears prada said some sage sometime.   
Pinatos is looking to become one of those high quality, low cost, clothing brands friendly with students' and young adults' pockets, in our work towards impacting the life of these people with simple, reliable and fashionable garments we've found that the of making clothes entails complexities that quickly become hard to handle. This is why we've taken upon ourselves to develop a tool that supports production and management processes in an approachable manner, allowing for organized operations and traceable performance.  
Our management system will allow Pinatos and other small clothing brands to, within a single tool, manage designs and collections, trace production of garments in real time tracking third-party workshops involved in diverse production stages, and monitor finances through supply purchase and sales registry. 
Our top 12 functional requirements are:
|**Code**|**Requirement**|
|-|-|
|FR-3|The design manager shall provide permitted users with the ability to create, search, update and delete designs and collections.|
|FR-4|The production manager shall provide permitted users with the ability to create, search, update and delete garments using existing design information.|
|FR-5|The production manager shall provide permitted users with the ability to create batches of garments and assign them to a third party workshops for production.|
|FR-7|The production manager shall provide admin users with the ability to register third party workshops with their detail and contact information.|
|FR-8|After a third party delivers a batch from production the production manager shall register the delivery and mark it as on time or delayed depending on the actual and expected delivery date.|
|FR-10|After a batch is reviewed the inventory manager shall register the input of corresponding units.|
|FR-11|The financial manager shall provide permitted users with the ability to create, search, update and delete clients.|
|FR-12|The financial manager shall provide permitted users with the ability to register and search sales specifying client, garments and other pertinent information|
|FR-13|As soon as a sale is completed the inventory manager shall deduct the sold units from inventory.|
|FR-9|After a third party delivers a batch from production, the system should provide permitted users with the ability to mark the batch as reviewed and specify the number of imperfect units.|
|FR-6|During the production of a batch the production manager should display the third-party workshop it was assigned to, the time of assignment and expected delivery time.|
|FR-14|The system should provide admin users with the ability to see the history of batches assigned to each third party workshop displaying the delivery and imperfect units details.|
|FR-15|The financial manager should be able to produce sales reports with information of interest given a beginning and end dates.|