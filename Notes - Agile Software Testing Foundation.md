---

---

# 1. Agile Development

## 1.1 The Foundations of Agile Software Development

### 1.1.1 The Agile Manifesto

The *Agile* philosophy officially originated in the USA in 2001 when a team of 17 industry experts published the *Agile Manifesto*.

They are:
- **Kent Beck**: creator of *Extreme Programming (XP)* and pioneer of *Test-Driven Development (TDD)*.
- **Mike Beedle**: *Scrum* expert and co-author of texts on Agile.
- **Arie van Bennekum**: co-author of the Manifesto, with a background in *Dynamic Systems Development Method (DSDM)* and Agile methodologies.
- **Alistair Cockburn**: co-founder of the Agile movement; known for his work on effective use case writing.
- **Ward Cunningham**: inventor of the first Wiki site in history "*WikiWikiWeb*" and pioneer of XP patterns.
- **Martin Fowler**: Chief Scientist at *ThoughtWorks*, author of fundamental texts on Software Design and architecture.
- **James Grenning**: Agile consultant with experience in Embedded Software.
- **Jim Highsmith**: pioneer of *Adaptive Software Development (ASD)* and author of texts on Agile.
- **Andrew Hunt**: co-author of *The Pragmatic Programmer* and co-founder of *Pragmatic Bookshelf* (with Dave Thomas).
- **Ron Jeffries**: Leader of the XP community, coach on the first XP project and author of texts on XP.
- **Jon Kern**: Software development and Agile expert.
- **Brian Marick**: Software Testing and Software Quality expert, known for his contributions on Testing quadrants.
- **Robert C. Martin**: author of *Clean Code*, founder of *Object Mentor* and first Chairman of the *Agile Alliance*.
- **Steve Mellor**: pioneer of *Model-Driven Development* and object-oriented methods.
- **Ken Schwaber**: co-creator of the *Scrum* framework (with Jeff Sutherland).
- **Jeff Sutherland**: co-creator of *Scrum* (with Ken Schwaber).
- **Dave Thomas**: co-author of *The Pragmatic Programmer* and co-founder of *Pragmatic Bookshelf* (with Andrew Hunt).

The Manifesto rests on the following 4 fundamental Values:

- **More individuals and interactions, less processes and tools**  
    Agile places human resources and their continuous interaction with one another at the center of Software development.  
    Formal processes and Software tools are important, but communication between Teams remains a priority.
    
- **More working Software, less documentation**  
    Agile favors lightweight documentation and high-Quality, high-Value Software.  
    Available Software (not necessarily complete with all features) allows Teams to provide feedback more quickly, find solutions to open/uncertain problems, and introduce innovations.
    
- **More collaboration with the Customer, less contracts**  
    Agile focuses on continuous collaboration with the Customer to better specify the Software they need, discouraging the use of contracts that might not fully capture Business needs and ideas.
    
- **More flexibility, less plans**  
    Agile embraces change over the course of the project, which can be of various kinds: legislative aspects, competitors' activities, technological advances, economic resources... can strongly affect Software development activities.  
    Agile calls for flexibility, and not rigidity in following overly detailed plans.

The Manifesto defines the following 12 fundamental Principles of Agile development:

1. *Our highest priority is to satisfy the Customer by releasing valuable Software as early as possible and continuously.*
2. *We welcome changes in requirements, even in the advanced stages of development. Agile processes leverage change in favor of the Customer's competitive advantage.*
3. *Release working Software frequently, at intervals ranging from a couple of weeks to a couple of months, preferring shorter periods.*
4. *Business people and developers must work together daily throughout the duration of the project.*
5. *We build projects around motivated individuals. We give them the environment and support they need and trust in their ability to carry the work to completion.*
6. *A face-to-face conversation is the most efficient and effective method of conveying information with the Team and within the development Team.*
7. *Working Software is the primary measure of progress.*
8. *Agile processes promote sustainable development. Sponsors, developers, and users should be able to maintain a constant pace indefinitely.*
9. *Continuous attention to technical excellence and good design enhances agility.*
10. *Simplicity - the art of maximizing the amount of work not done - is essential.*
11. *The best architectures, requirements, and designs emerge from self-organizing Teams.*
12. *At regular intervals, the Team reflects on how to become more effective, then adjusts and adapts its behavior accordingly.*

The following table links together the Values and Principles of the Agile Manifesto:

| Value                                                       | Principles                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| :---------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| More individuals and interactions, less processes and tools | 5. We build projects around motivated individuals. We give them the environment and support they need and trust in their ability to carry the work to completion<br>6. A face-to-face conversation is the most efficient and effective method of conveying information with the Team and within the development Team<br>11. The best architectures, requirements, and designs emerge from self-organizing Teams                                                                                                                                                                                                              |
| More working Software, less documentation                   | 3. Release working Software frequently, at intervals ranging from a couple of weeks to a couple of months, preferring shorter periods<br>7. Working Software is the primary measure of progress                                                                                                                                                                                                                                                                                                                                                                                                                              |
| More collaboration with the Customer, less contracts        | 1. Our highest priority is to satisfy the Customer by releasing valuable Software as early as possible and continuously<br>4. Business people and developers must work together daily throughout the duration of the project                                                                                                                                                                                                                                                                                                                                                                                                 |
| More flexibility, less plans                                | 2. We welcome changes in requirements, even in the advanced stages of development. Agile processes leverage change in favor of the Customer's competitive advantage<br>8. Agile processes promote sustainable development. Sponsors, developers, and users should be able to maintain a constant pace indefinitely<br>10. Simplicity - the art of maximizing the amount of work not done - is essential<br>12. At regular intervals, the Team reflects on how to become more effective, then adjusts and adapts its behavior accordingly<br>9. Continuous attention to technical excellence and good design enhances agility |

### 1.1.2 Whole-Team Approach

Generally, a typical Team working in Agile is rather small, ideally composed of 3 to 9 people at most, and is supported by Business representatives (the *Customer*), product developers (*Software Developers*), and Software Testers.  
This type of organization is known as *Power of Three*.

*Whole Team* means breaking down communication barriers between the various Stakeholders of the project by involving all resources and sharing the entire available workspace.  
Continuous communication and collaboration among the various Stakeholders produce important synergies, product Quality becomes a collective responsibility, and the different skills within the Team benefit everyone.

### 1.1.3 Feedbacks

Unlike sequential approaches such as the classic *Waterfall*, Agile involves multiple short and frequent iterations in order to provide the Team with more early feedback and more Software to work on.
The advantages of early feedback are numerous and include integrating more changes to the product during its life cycle, focusing the Team on the activities with the highest Business value or associated risk, managing the Team better internally, organizing work over the course of the project, better understanding the Customer's requirements and requests, and detecting and resolving problems and defects in the code.

## 1.2 Aspects of Agile Approaches

### 1.2.1 Approaches to Agile Software Development

The main approaches employed in an Agile project based on Agile values and the principles of the Manifesto are essentially:

- **Extreme Programming (XP)**
	*Extreme Programming* is an Agile approach developed by Kent Beck in 1999. In XP, the following values that guide Software product development are defined: *communication*, *simplicity*, *feedback*, *courage* and *respect*.
	The XP principles that are promoted are *humanity*, *economy*, *mutual benefit*, *self-similarity*, *improvement*, *diversity*, *reflection*, *flow*, *opportunity*, *redundancy*, *failure*, *quality*, *small steps* and *responsibility*.
	XP also provides concrete working practices such as *sit together*, *whole-Team*, *informative workspace*, *energized work*, *sustainable pace*, *pair programming*, *User Story*, *weekly* and *quarterly cycles*, *slack*, *ten-minute Build*, *Continuous Integration*, *Test-first programming* and *incremental design*.
	
	Let us look at these aspects in more detail.
	
	The values of Extreme Programming:
	- <u>Communication</u>: direct *face-to-face* and frequent communication among all Stakeholders of the project, including the Customer.
	- <u>Simplicity</u>: design and implement what is needed now, avoiding *over-engineering*.
	- <u>Feedback</u>: it is essential to create a network of rapid and frequent feedbacks to adapt to changes, innovate, or report and correct defects.
	- <u>Courage</u>: honesty, being able to make difficult decisions and start over if necessary.
	- <u>Respect</u>: every Team member deserves to be respected as a human being before as a professional.
	
	The principles of Extreme Programming:
	- <u>Humanity</u>: recognize people's needs, the need for security and growth.
	- <u>Economy</u>: investment must be targeted where there is economic return, avoiding waste of resources.
	- <u>Mutual benefit</u>: every practice and choice must bring benefit to all parties involved, not just one.
	- <u>Self-similarity</u>: apply the same consolidated techniques at different scales.
	- <u>Improvement</u>: work processes and the product continuously improve by learning from mistakes.
	- <u>Diversity</u>: diversity of skills, perspectives and opinions enriches the project.
	- <u>Reflection</u>: The Team regularly reflects on how it is working (e.g. *retrospectives*) to identify areas for improvement.
	- <u>Flow</u>: Maintain a continuous flow of work avoiding interruptions, bottlenecks and excess work.
	- <u>Opportunity</u>: Problems and changes are learning opportunities.
	- <u>Redundancy</u>: A certain redundancy (e.g. cross-reviews, multiple Tests) is a Quality and safety technique.
	- <u>Failure</u>: Failing early helps improve as a Team.
	- <u>Quality</u>: Quality is fundamental; the goal is a well-made product with Tests and practices that guarantee it from the start.
	- <u>Small steps</u>: Proceed with small incremental steps that are easier to manage than large steps.
	- <u>Responsibility</u>: every Stakeholder is responsible for their own choices and the overall result. Responsibility is shared but clear.
	
	The techniques promoted by Extreme Programming:
	- <u>Sit together</u>: the Team works in a shared space to foster communication, collaboration and problem solving.
	- <u>Whole-Team</u>: all necessary skills (developers, Business, Testers, analysts etc...) are part of a single integrated Team that shares objectives and responsibilities. 
	- <u>Informative Workspace</u>: the workspace is such that the project status is visible to everyone.
	- <u>Energized Work</u>: work with energy and motivation, respecting people's rhythms.
	- <u>Sustainable Pace</u>: the Team maintains a sustainable and constant pace of work over time.
	- <u>Pair-programming</u>: developers work together on the same code in pairs, greatly increasing Quality. The same can be applied to Testers who work in pairs to write more Test cases and discover more defects.
	- <u>User story</u>: requirements are expressed as "short stories" from the User's point of view, which guide the work activities of analysis, planning, development and Testing.
	- <u>Weekly & quarterly cycle</u>: the project is organized in weekly cycles (short-term planning) and quarterly cycles (medium-term vision and objectives).
	- <u>Slack</u>: margin of free time in planning to handle the unforeseen.
	- <u>Ten-minute Build</u>: the system must be able to be compiled and Tested in about ten minutes, favoring rapid and frequent feedback.
	- <u>Continuous Integration</u>: code is frequently integrated into the main Repository, with automated *Build* and Tests.
	- <u>Test first programming</u>: *Test-Driven Development* practice, in which Test Cases are created first and then the code that satisfies them.
	- <u>Incremental Design</u>: the product's Software architecture emerges incrementally during development, instead of being fully defined in advance.

- **Scrum**
	The *Scrum* framework (from rugby sport) is very popular in Software development projects.
	Scrum was conceived and formalized by Ken Schwaber and Jeff Sutherland in 1995.

	Scrum is composed of the following core elements:
	- <u>User Story</u>: a brief, simple and User-centered description of a feature/need of the Software product, written in natural language and understandable to all project Stakeholders.
	- <u>Task</u>: a concrete and defined elementary unit of work that a Team member must perform to complete the User Story.
	- <u>Sprint</u>: the fundamental unit of the Scrum process: an iterative and incremental work cycle of fixed duration (usually 2-4 weeks but there can be variations) during which the Team develops a product increment. Each Sprint begins with a Sprint Planning and ends with a Sprint Review and Sprint Retrospective.
	- <u>Product Increment</u>: the concrete and tangible result delivered during a Sprint. It can be considered as the sum of all the Product Backlog items completed. It must be in a "potentially releasable" state, i.e. usable by the Customer even if it is not actually released.
	- <u>Product Backlog</u>: the ordered and prioritized list of all the features, requirements, improvements and fixes that might be needed for the product. It is managed directly by the Product Owner, is dynamic and continuously evolving.
	- <u>Sprint Backlog</u>: the subset of Product Backlog items selected to be developed during the current Sprint, together with the detailed plan on how to realize them. It is managed by the Product Owner and also by the Development Team.
	- <u>Definition of Done (DoD)</u>: the set shared by Stakeholders of criteria and requirements that a product increment must satisfy to be considered complete.
	- <u>Timeboxing</u>: the principle according to which every Scrum event and activity has a pre-established maximum duration that cannot be exceeded (*timebox*). If the available time ends, the activity concludes anyway, in any case.
	- <u>Transparency</u>: an empirical pillar where all significant aspects of the process must be visible and understandable to those responsible for the result.

	The typical Scrum roles are the following:
	- <u>Product Owner (PO)</u>: the figure who represents the Customer within the Team. They are responsible for managing and maximizing the product's value, defining the Product Backlog items. They are the only one who can decide what must be developed by establishing priorities.
	- <u>Scrum Master</u>: the facilitator of the Agile process. They help the Team understand and correctly apply Scrum, remove obstacles that hinder progress and protect the Team from external interference. They promote Scrum practices.
	- <u>Development Team</u>: the group of professionals among developers, Software Testers, Designers, analysts etc...) who concretely build the product. It is self-organizing and cross-functional, deciding autonomously how to carry out the work and possessing all the skills necessary to deliver a potentially releasable product increment at the end of each Sprint. It is usually composed of 3 to 9 people, but there are variations. Generally, Agile Teams are "small".

	Although Agile favors frequent and informal Meetings, Scrum also provides for several recurring ceremonies or *Scrum Reviews* in the project:
	- <u>Daily Scrum</u>: daily Team synchronization to update progress during the Sprint.
	- <u>Sprint Review</u>: official event at the end of the Sprint in which the Team presents the completed product increment.
	- <u>Sprint Retrospective</u>: closing event of the Sprint in which the Team inspects how it worked: processes, collaboration, tools. Concrete improvements to be implemented in the next iteration are identified.
	- <u>Backlog Refinement</u>: Meeting in which the Team and the Product Owner review, estimate and detail the Backlog items in view of the next Sprints. It supports *Release Planning*.
	- <u>Sprint Refinement</u>: planning of the next Sprint by freezing the baseline of User Stories to be completed, once they have all been approved and estimated. It supports *Iteration Planning*.
    
- **Kanban**
	*Kanban* was invented by Taiichi Ohno, a chief engineer at Toyota, in the late 1940s to improve the production efficiency of his automotive industry. It was later adapted to the world of Software development and project management (becoming part of the Agile movement) in the early 2000s thanks to David J. Anderson.
	The Kanban system is a Management approach whose goal is to visualize and optimize the workflow within a *Value-added Chain*.

	Kanban defines the following tools:
	- <u>Kanban Board</u>: the on-screen visual representation of the workflow. It consists of a board, physical or digital, divided into columns representing the process phases. Examples include "To do", "In progress", "In review", "Done". Each activity is represented by a Card that moves from one column to another as it advances through the flow, making the state of work, bottlenecks and overall load immediately visible.
	- <u>Work-In-Progress Limit</u>: the maximum number of activities that can be present simultaneously in a given phase of the flow (or in the entire system). This limit is agreed upon by the whole Team and serves to effectively manage work.
	- <u>Lead Time</u>: the total time that elapses between the moment an activity enters the system (is inserted into the Kanban Board) and the moment it is completed and delivered to the Customer. It is a fundamental metric for evaluating flow performance: it measures the speed of the system from the Customer's point of view. It is often distinguished from *Cycle Time*, which instead measures the time from when work actually started to when it finished.
<u></u>
	A simplified example of a Kanban Board is shown below.


```mermaid
kanban
  todo["To do"]
    id1["Customer requirements analysis"]@{ assigned: 'SW Tester A', priority: 'High' }
    id2["UX interface design"]@{ assigned: 'SW Developer B', priority: 'Low' }
  inprogress["In progress (WIP: 2)"]
    id3["Authentication API development"]@{ assigned: 'SW Developer C', priority: 'Very High' }
    id4["Database configuration"]@{ assigned: 'SW Developer D', priority: 'High' }
  review["In review (WIP: 1)"]
    id5["Unit tests for payments module"]@{ assigned: 'SW Tester E', priority: 'High' }
  done["Done"]
    id6["Git Repository setup"]@{ assigned: 'SW Developer F', priority: 'Low' }
    id7["Architecture definition"]@{ assigned: 'SW Developer G', priority: 'Very High' }
```


It is important to emphasize that Agile, in its essence, is a **Philosophy**.
As such, it does not prescribe practices of any kind, but is a collection of principles and values that can be applied to the project; Extreme Programming is a practical methodology, a set of technical practices related to Software engineering; Scrum is a true framework that defines roles, events, artifacts and rules to be applied; Kanban is a workflow management system that can be applied to the project.

**Two hybrid methods**
	There are also numerous hybrid Agile approaches, which combine various aspects, practices and techniques from the different Agile approaches.
	Two relevant examples are "*Scrumban*" and "*Water-Scrum-Fall*".
	*Scrumban* is a hybrid approach that arises from the union of the Scrum framework and the Kanban method. It retains from Scrum the structural elements such as roles, Sprints and planning and retrospective events, but adopts from Kanban the Kanban Board, Work-In-Progress Limits and attention to continuous flow.
	*Water-Scrum-Fall* is a hybrid model that combines the traditional waterfall approach (*Waterfall*) with Scrum practices, and is very widespread in large organizations. In practice, the project is framed by initial and final Waterfall-type phases (requirements gathering, analysis, initial planning and, at closing, system Testing, integration and formal release), while the central development phase is managed in an Agile way with Scrum.

### 1.2.2 Creating User Stories

User Stories are fundamental for establishing what the requirements (functional or non-functional) of the product are. In an Agile context, User Stories are written together by all project Stakeholders to project the points of view of the Customer, developers, Testers etc...
Unlike sequential models, which provide for the execution of formal Reviews to discuss and approve requirements, in Agile User Stories are created in more informal and frequent Meetings.

**Acceptance Criteria**
	A fundamental component of a User Story is the acceptance criterion.
	An Acceptance Criterion is an explicit and verifiable condition that a User Story must satisfy in order to be considered complete and accepted by the Product Owner.
	A User Story is considered finished when all its acceptance criteria are satisfied.

**Acceptance criterion vs Definition of Done**
	Pay attention to the difference between acceptance criterion and Definition of Done: acceptance criteria are specific to the individual User Story to which they refer and describe without ambiguity what the specific requirements are that the feature must satisfy in order to be able to claim it has been implemented correctly and as desired by the Product Owner; the Definition of Done is a global concept that embraces all User Stories, and describes the Quality criteria and standard activities that every work item must satisfy in order to be considered done (Done).
	Examples of DoD include static Tests on the source code passed, automated Tests passed, documentation reviewed, integration process completed, no defects found before release of the product increment etc...
	The Definition of Done falls within the sphere of *Software Quality Assurance* as it gives operational implementation, at the Team and increment level, to the process Quality standards.

**Test Condition**
	A Test Condition is a verifiable aspect of a Software component or system that is identified as a basis for Testing.
	A Test Condition can be a function, a transaction, a feature, an attribute or a structural element of the Software that can be Tested, which is the object of Testing.

**Test Condition vs Acceptance criterion**
	In an Agile context, Test conditions and acceptance criteria in practice often coincide expressing the same thing but on a conceptual level it must be highlighted that they are two completely different entities.
	<u></u>
	Below are the most substantial differences:
		- <u>Purpose</u>: the Test condition is a generic concept related to Testing, i.e. any verifiable aspect becomes the "target" of Test Cases, while the acceptance criterion is a Business and requirements concept, which objectively defines what must be achieved to claim that a User Story is complete.
		- <u>Origin</u>: the Test condition derives from the Test basis, therefore requirements, source code, identified risks, design choices, while the acceptance criterion is an agreement among Stakeholders to accept User Stories.
		- <u>Scope</u>: the Test condition can concern any aspect of the Software product, while the acceptance criterion is typically Business-oriented and therefore concerns functional/behavioral aspects of the product.
		- <u>Identification</u>: the Test condition is identified by the Software Tester, while the acceptance criterion is identified by the whole Agile Team.
		- <u>Test Cases</u>: the Test condition is the starting basis for generating Test Cases, while the acceptance criterion can support Test Cases.
		- <u>context</u>: the Test condition is universal and is defined in all life cycle models, while the acceptance criterion is typical of the Scrum framework.
		<u></u>
	Below is a summary table of the differences.

| Aspect                        | Test Condition                                                                            | Acceptance criterion                                                    |
| ------------------------------ | ----------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| **Purpose**                      | Define what must be verified technically                                                      | Define when the User Story is complete                                  |
| **Origin**                    | Derives from the Test basis (requirements, code, risks, design…)                                | Agreed with all Stakeholders on User Stories                    |
| **Scope**                   | Concerns any aspect (functional, non-functional, structural, white-box, performance…) | Functional/behavioral, oriented to Business value                 |
| **Identification**            | Software Tester/Test Team                                                                     | All Stakeholders collaborating                                         |
| **Relationship with Test Cases** | Is the direct basis for designing Test Cases                                                 | Allows deriving Test conditions, from which Test Cases are derived |
| **context**                   | Applies in any model                                                                     | Typical of Agile-Scrum                                                       |

**INVEST Technique**
	To validate a given User Story, it is possible to use an a posteriori *checklist-based* technique called *INVEST*, proposed by Bill Wake in 2003.
	<u></u>
	A User Story must be:
		- <u>Independent</u>: the User Story must be able to be developed and completed autonomously, without strictly depending on other stories.
		- <u>Negotiable</u>: the User Story must not be understood as a rigid contract, but as a communication tool among Stakeholders. Details can be discussed and refined during the conversation, leaving room for alternative solutions and dialogue.
		- <u>Valuable</u>: the User Story must bring concrete and recognizable value to the User or Customer.
		- <u>Estimable</u>: the User Story must be sufficiently clear and understood by the Team to be estimated in terms of effort, complexity or time.
		- <u>Small</u>: the User Story must have contained dimensions, so that it can be completed within a single Sprint. Stories that are too large must necessarily be broken down into smaller and easily manageable ones.
		- <u>Testable</u>: the User Story must be able to be verified objectively. There must be clear acceptance criteria that allow determining whether it has been implemented correctly.

**Card, Conversation and Confirmation**
	An interesting model for defining and managing User Stories is the *3C model* introduced by Ron Jeffries in 2001.
	<u></u>
	A User Story is the combination of 3 main elements:
		- <u>Card</u>: Textual card that reports the description of the User Story, with identification of the required requirements, criticalities, expected development duration and acceptance criteria.
		- <u>Conversation</u>: the "conversation" is the documented or purely verbal act of conversation of the Team, in which the Business, the development Team and the Testers Team dialogue around the User Story adding details and refinements.
		- <u>Confirmation</u>: acceptance criteria confirmed and approved for the User Story.
<u></u>
	An example of a User Story defined using the 3C model is shown below.


```mermaid
flowchart LR
    subgraph 3C ["<b>3C Model - User Story #104</b>"]
        direction TB
        
        subgraph Card ["1. Card"]
            direction TB
            C*Desc["<b>Description</b><br/><br/>As a registered User, I want<br/> to retrieve my password via email,<br/>to access my account."]
            C*Meta["<b>Estimate:</b> 3 <i>Story Points</i><br/><b>Criticality:</b> High"]
        end

        subgraph Conv ["2. Conversation"]
            direction TB
            Conv*Note["<b>Alignment notes (PO, Devs, Testers)</b><br/><br/>• The reset link expires after 15 minutes.<br/>• Do not reveal whether the email exists (security).<br/>• Use the standard company email template."]
        end

        subgraph Conf ["3. Confirmation"]
            direction TB
            Conf*AC["<b>Acceptance Criteria (Gherkin)</b><br/><br/>✔ <b>Given</b> a User on the login page<br/>✔ <b>When</b> they enter their email and click 'Recover'<br/>✔ <b>Then</b> they receive a link valid for 15 minutes
            ✔ <b>And</b> the User can recover their account password<br/>"]
        end

        Card ==>|Dialogue & Refinement| Conv
        Conv ==>|Test Definition| Conf
    end

    style Card fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Conv fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style Conf fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```


**Epics**
	In general, if a functionality desired for the Software is complex or requires many iterations to implement it, it is possible to define several homogeneous/heterogeneous User Stories among themselves and group them into a coherent set called an *Epic*.
	An *Epic* is a set of related User Stories that cannot all be implemented in a single iteration but require multiple Agile iterations to be able to realize and Test all the desired features.
	<u></u>
	Important characteristics of Epics are listed below:
		- <u>Large scope</u>: describes a complex objective or feature, not an implementation detail like the individual User Story.
		- <u>Indirectly estimable</u>: it must be broken down until the child User Stories (also called *User Story Children*) are small enough to fit into a Sprint.
		- <u>Persistent</u>: it can span multiple Sprints and sometimes multiple Releases.
		- <u>Business-oriented</u>: it represents a benefit for the end User/Business.
		- <u>Traceable</u>: child User Stories always remain traced to the parent Epic to have visibility on overall progress.
<u></u>
	The typical hierarchy between Epic-User Story-Task is very simple: Epics are collections of User Stories, which are broken down into work units to be executed, namely Tasks.
<u></u>
	Below is an example of branching.


```mermaid
flowchart LR
    %% Root node: Epic
    Epic["<b>EPIC</b><br/>Authentication and User Profile Management"]

    %% Level 1: User Stories
    US1["<b>User Story 1</b><br/>As a User, I want to register<br/>with email and password"]
    US2["<b>User Story 2</b><br/>As a User, I want to log<br/>into my account"]
    US3["<b>User Story 3</b><br/>As a User, I want to recover<br/>my forgotten password"]

    %% Epic -> User Stories connections
    Epic --> US1
    Epic --> US2
    Epic --> US3

    %% Level 2: Tasks for US1
    T1*1["<b>Task 1.1</b><br/>Create Users table on DB"]
    T1*2["<b>Task 1.2</b><br/>Develop POST /register API"]
    T1*3["<b>Task 1.3</b><br/>Create registration UI form"]

    US1 --> T1*1
    US1 --> T1*2
    US1 --> T1*3

    %% Level 2: Tasks for US2
    T2*1["<b>Task 2.1</b><br/>Implement JWT token generation"]
    T2*2["<b>Task 2.2</b><br/>Create login UI screen"]

    US2 --> T2*1
    US2 --> T2*2

    %% Level 2: Tasks for US3
    T3*1["<b>Task 3.1</b><br/>Configure email sending service"]
    T3*2["<b>Task 3.2</b><br/>Develop password reset endpoint"]
    T3*3["<b>Task 3.3</b><br/>Write reset flow Unit Tests"]

    US3 --> T3*1
    US3 --> T3*2
    US3 --> T3*3

    %% Styles to distinguish hierarchical levels
    classDef epicStyle fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,color:#000
    classDef usStyle fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#000
    classDef taskStyle fill:#f5f5f5,stroke:#616161,stroke-width:1px,color:#000

    class Epic epicStyle
    class US1,US2,US3 usStyle
    class T1*1,T1*2,T1*3,T2*1,T2*2,T3*1,T3*2,T3*3 taskStyle

```


<u></u>
	Some advanced Agile frameworks may also introduce other hierarchical levels or levels of different function beyond Epic, User Story and Task.

### 1.2.3 Retrospectives

The *Retrospective* is a Meeting that takes place at the end of each Agile iteration to discuss what worked, what can be improved and how to incorporate improvements and maintain successes in future iterations, covering process, people, organization, relationships and tools.
Held regularly and followed by appropriate follow-up actions, they are fundamental for self-organization and continuous improvement of development and Testing, and can lead to improvement decisions related to Testing (effectiveness and productivity, Quality of Test Cases, Team satisfaction) as well as directing the testability of applications, User Stories, functions or interfaces and guiding Testing through *Root Cause Analysis* of defects.
The Team must implement only a few improvements per iteration for sustainable continuous improvement, while timing and organization depend on the Agile methodology followed, with Business representatives and development/Testing Team participating as participants and a facilitator who organizes and executes the Meeting (in some cases other participants may be invited).
Testers should play an important role by bringing their unique point of view, since Testing occurs in every Sprint and contributes decisively to success and all Team members can contribute to both Testing and non-analysis and development activities, all in a professional environment characterized by mutual trust, with success attributes equal to those of any other Agile Review.

### 1.2.4 Continuous Integration

*Continuous Integration* is a Software development practice in which developers frequently integrate their code changes into a shared and configured Repository, through an automated workflow.
Each integration is automatically verified through a *Build* and the execution of automated Tests (in particular Unit Tests and integration Tests) in a dedicated environment.

**Build**
	By *Build* we mean the automated process that transforms source code into an executable or distributable artifact, including at minimum code compilation (if the language requires it), dependency resolution, execution of Unit Tests and Integration Tests and packaging of the artifact.
	Since developers integrate their work by performing Builds and running Tests regularly, defects are detected very quickly, and this enables very rapid feedback on the Product Increment.

**Continuous Integration Process**
	When a change is executed, the CI process performs the following automated activities:
		- <u>Static code analysis</u>: execution of static analysis and reporting of results.
		- <u>Compilation</u>: compilation and linking of the code, with generation of executable files.
		- <u>Unit Test</u>: execution of Unit Tests, coverage verification and reporting of results.
		- <u>Deploy</u>: installation of the package in the Test or pre-production environment.
		- <u>Integration Testing</u>: execution of integration Tests and reporting of results.
		- <u>Reporting</u>: publication of the status of all these activities in a visible and shared place, or via email to the Team.
<u></u>
	Good coverage of automated non-regression Tests helps support the Build of large and integrated systems.
	When Regression Testing is automated, Agile Testers are free to focus on manual Testing of new features and implemented changes, as well as on confirmation Tests of defect fixes.
	In addition to automated Tests, organizations adopting Continuous Integration typically use Build tools to implement continuous *Quality Control*.
	In addition to running Unit Tests and integration Tests, such tools can run additional static and dynamic Tests, measure and profile performance, extract and format documentation from source code and facilitate manual Quality Assurance processes.
<u></u>
	Below is a basic diagram of the automated Continuous Integration Workflow.


```mermaid
flowchart TD
    
    A([Developer modifies the source code]) --> B[Commit & Push to the shared Repository]

    B --> |CI Trigger| D[1. Static code analysis]

    D -->|Success| E[2. Compilation & Linking]
    D -->|Failure| F1[Poor code Quality]

    E -->|Success| G[3. Unit Tests & Coverage]
    E -->|Failure| F2[Compilation error]

    G -->|Success| H[4. Deploy to pre-production environment]
    G -->|Failure| F3[Unit Tests failed]

    H -->|Success| I[5. Integration Tests]
    H -->|Failure| F4[Deploy error]

    I -->|Success| J[6. Status reporting]
    I -->|Failure| F5[Integration Tests not passed]

    J --> K([All checks passed: artifact ready for Deploy and feedback to the Team])
    F1 --> L([Integration blocked and feedback to the Team])
    F2 --> L
    F3 --> L
    F4 --> L
    F5 --> L

    K -. new cycle .-> A
    L -. correction .-> A

    classDef step fill:#ffffff,stroke:#1f4e79,stroke-width:2px,color:#1f4e79;
    classDef ok fill:#ffffff,stroke:#1e7b34,stroke-width:2px,color:#1e7b34;
    classDef ko fill:#ffffff,stroke:#a93226,stroke-width:2px,color:#a93226;
    classDef entry fill:#f2f2f2,stroke:#333333,stroke-width:2px,color:#333333;
    classDef blocked fill:#ffffff,stroke:#a93226,stroke-width:2px,stroke-dasharray:4 3,color:#a93226;

    class B entry;
    class D,E,G,H,I,J step;
    class K ok;
    class F1,F2,F3,F4,F5 ko;
    class L blocked;
```


**Advantages of Continuous Integration**
	Continuous Integration can provide the following benefits.
		- <u>Rapid problem detection</u>: allows early detection and easier execution of *Root Cause Analysis* of integration problems and inconsistent changes among themselves.
		- <u>Rapid and regular feedback</u>: provides the Team with regular feedback on code correctness and on decisions made to improve Quality and Tests.
		- <u>Product preservation</u>: maintains for one day the developed Software version that must be Tested.
		- <u>Reduced regression</u>: reduces the risk of regression associated with code refactoring thanks to the rapid repetition of Tests after each small change.
		- <u>Confidence in the product</u>: provides confidence that every development implemented daily is based on solid foundations.
		- <u>Tangible progress</u>: makes progress visible with respect to the completion of the product increment.
		- <u>Incremental integration</u>: eliminates scheduling risks associated with *big-bang* integration (integration of components in which all modules are unified into a single solution only at the end of the development process, without incremental steps).
		- <u>Available Software</u>: provides continuous availability of executable Software for Testing throughout the Sprint.
		- <u>Automated workflow</u>: reduces repetitive manual Testing activities.

**Disadvantages of Continuous Integration**
	Continuous Integration is also not immune to risks and issues, as listed below.
		- <u>Tool complexity</u>: Continuous Integration and Configuration Management tools must be introduced and maintained, which are generally quite complex and require specialized and expert personnel.
		- <u>Well-defined process</u>: the Continuous Integration process must be defined and established.
		- <u>Expensive Test Automation</u>: Test Automation requires many resources and can be complex to start at the beginning of the project.
		- <u>Maximum coverage</u>: total Tests coverage is not optional.
		- <u>Excessive trust</u>: the Team can sometimes rely excessively on Unit Tests and run too few system and acceptance Tests.

### 1.2.5 Release Planning and Iteration Planning

In Agile projects, *Project Planning* is implemented at two organizational levels: release planning (*Release Planning*), long-term, and iteration planning (*Iteration Planning*), short-term.

**Release Planning**
	Release planning involves releasing the Software product into the production environment and making it available to end users, taking a long-term time horizon.
	<u></u>
	Planning a Release involves several activities:
		- Definition, cleaning and reworking of the Product Backlog.
		- Refinement of larger User Stories into smaller and manageable ones.
		- Prioritization of User Stories for the Release.
		- Creation of a Test Plan, which defines the overall Test strategy for the project.
		- Identification of project and product risks.
		- Estimation of total effort for the Release.
	<u></u>
	 The contribution of Testers to Release Planning is important as they allow defining testable User Stories by including acceptance criteria, participate in risk analysis highlighting Quality risks, estimate the effort for Testing associated with User Stories, define Test levels and plan activities in the Test Plan.

**Iteration Planning**
	Iteration planning begins after Release Planning and covers all activities to be performed for the individual current iteration.
	<u></u>
	Iteration Planning involves several activities:
		- Creation of the Sprint Backlog.
		- Elaboration of User Stories and risk analysis.
		- Estimation of the work needed to complete the Sprint.
		- Breakdown of User Stories into Tasks.
	<u></u>
	The contribution of Testers here too is very important, as they participate in the risk analysis of User Stories, evaluate the testability of User Stories, create acceptance Tests, participate in the breakdown of User Stories into Tasks, estimate the Sprint effort and support Test Automation.

**Planning Deltas**
	A Release Plan or an Iteration Plan is dynamic: changes are inevitable over the course of the project, and can be exogenous in nature, such as discovery of new markets and opportunities, new competitors, Business problems that can modify release objectives and/or dates..., or endogenous, such as release capacity, velocity, technical problems...
	Changes can entail several new challenges for the Test Team, as they must understand the overall picture of the Release for Test planning purposes, have an adequate Test basis and oracle available in each iteration, receive the requested information in advance and manage the change according to Agile principles.

---

# 2. Fundamental Principles, Rules and Processes of Agile Testing

## 2.1 The Differences Between Testing in the Traditional Approach and Testing in the Agile Approach

### 2.1.1 Test and Development Activities

To properly understand Testing when working with an Agile approach, one must first observe the key differences between the traditional Software life cycle (*Waterfall*) and the Agile one.

The following figure shows the basic workflow of a sequential model:


```mermaid
flowchart LR
    PLN["Project Planning"] --> REQ["Requirements<br>Analysis"]
    REQ --> DES["Design"]
    DES --> DEV["Development /<br>Implementation"]
    DEV --> INT["System<br>Integration"]
    INT --> TST["Final Testing<br>Verification and Validation"]
    TST --> REL["Single Software<br>Release"]

    classDef planning fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#01579b
    classDef execution fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#4a148c
    classDef Testing fill:#ffebee,stroke:#d32f2f,stroke-width:2px,color:#b71c1c
    classDef release fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20

    class PLN,REQ,DES planning
    class DEV,INT execution
    class TST Testing
    class REL release
```


The sequential approach is very simple: it starts in order with the project Planning process, followed by requirements analysis and the design of the product architecture, then follows the actual code implementation process, the Software is integrated with the target hardware, and only now is the system Testing performed.
Once all verification and validation activities have been performed, a single release of the product is made, complete with all features.
To be able to proceed from one process to another, precise entry and exit criteria must be satisfied, which are verified during formal Software Reviews among Stakeholders.
Among these criteria is the drafting of substantial and detailed documentation, which is inspected before and during a Software Review.

The following figure, instead, shows the workflow of the Agile approach.


```mermaid
flowchart LR
    RP["Release<br>Planning"] --> I1

    %% Iteration sequence
    subgraph I1 ["Iteration 1"]
        direction LR
        IP1["Iteration<br>Planning<br>(Scope & User Stories)"] --> DEV1["Development /<br>Implementation"]
        IP1 --> INT1["Continuous<br>Integration"]
        IP1 --> TST1["Continuous<br>Testing"]
        
        DEV1 & INT1 & TST1 --> REL1["Working Software<br>Release (Value)"]
    end

    I1 --> I2

    subgraph I2 ["Iteration 2"]
        direction LR
        IP2["Iteration<br>Planning<br>(Scope & User Stories)"] --> DEV2["Development /<br>Implementation"]
        IP2 --> INT2["Continuous<br>Integration"]
        IP2 --> TST2["Continuous<br>Testing"]
        
        DEV2 & INT2 & TST2 --> REL2["Working Software<br>Release (Value)"]
    end

    I2 --> I3["... Subsequent Iterations ..."]
    I3 --> I4["Release"]

    %% Styles to make the overlap and outputs clear
    classDef planning fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#01579b
    classDef parallel fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#e65100
    classDef release fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20

    class RP,IP1,IP2 planning
    class DEV1,INT1,TST1,DEV2,INT2,TST2 parallel
    class REL1,REL2 release
```


The difference is radical: instead of executing all processes one at a time following the precise order, the overall work is divided into short iterations, and Tested and working Software that satisfies certain requirements is released more frequently until completion in the last planned iteration.
Furthermore, given the dynamism of iterations, Agile favors more essential and lightweight documentation compared to the traditional model.

As regards Testing, therefore, in the traditional approach the product is subjected to Quality control only at the end of its life cycle, while in the Agile approach the product grows incrementally and is continuously Tested during all iterations.

A further fundamental component of Testing in the Agile context is automation: Test Automation at all Test levels is performed in many Agile Teams and a greater percentage of manual Testing tends to be performed using experience-based and defect-based techniques, such as Software attacks, exploratory Testing and *Error Guessing*.
Software Testers focus on creating automated integration, system and system integration Tests.
Moreover, in Agile projects massive use is made of Test Automation to create non-regression Tests that can cover as many features as possible before releasing the Product Increment into the Production environment.

### 2.1.2 Work Products

The typical documentation of a project in Agile mode, useful from the perspective of Software Testers, can be of three distinct types:
- <u>Business-oriented documentation</u>: requirements specifications, User Stories, User manuals...
- <u>Technical documentation</u>: Software architecture, internal/external interfaces, databases used...
- <u>Testware documentation</u>: Software Test Plan, Test Description, Test Reports, metrics...

In Agile, documentation is "as much as needed".
The focus must be on the Software product as stated in the Manifesto.

### 2.1.3 Test Levels

By Test *level* we mean an organizational and conceptual unit of the verification process, which identifies the entity Tested, the architectural granularity concerned, the Test executor and the objectives to be achieved in a specific phase of the Software life cycle.

The most recognized Test levels are listed and described, in general terms, below.
- <u>Unit Testing</u>: verification of the single basic code element (function, method, procedure, class) in isolation from the rest of the system. The objective is to ascertain that the unit correctly implements its detailed specification, often through *white-box* techniques and the use of *stubs* and *drivers* to simulate dependencies. It is typically the responsibility of developers and is placed at the lowest level of granularity.
- <u>Component Testing</u>: verification of a Software component, understood as an aggregated and cohesive unit (module, package, complex class) testable on its own, with its public interface and its observable behavior. In the ISTQB glossary, Component Testing is often used as a synonym for Unit Testing but in a broad sense it indicates the Testing of a cohesive component in isolation.
- <u>Integration Component Testing</u>: verification of interactions and interfaces between components within the same system or subsystem. The objective is to ascertain that the components, once combined, cooperate correctly by performing data exchange, respecting communication protocols and/or interface contracts and respecting control flows. It is executed with different strategies such as *top-down*, *bottom-up*, *sandwich* or *big-bang*, and it is the level at which interface defects emerge that Component Testing cannot detect.
- <u>System Testing</u>: verification of the complete and integrated system as a whole, with respect to functional and non-functional system requirements. The objective is to validate the *End-to-End* behavior of the system in its entirety, in an environment as representative as possible of the operational one. It is typically executed by an independent Test Team with predominantly *black-box* techniques, and also includes non-functional Tests.
- <u>Integration System Testing</u>: verification of interactions between distinct systems or sub-systems, such as for example different applications, services, external systems, third-party APIs. The objective is to ascertain that heterogeneous systems developed separately communicate and cooperate correctly at the level of interfaces, protocols, data formats and *End-to-End* flows.
- <u>Acceptance Testing</u>: verification of the system with respect to the needs and requirements of the User/Customer to decide whether it is acceptable for release. It is a validation Test as well as a verification one. It is executed by end users, Customer or client (or their representatives alternatively) and is articulated in forms such as *User Acceptance Testing (UAT)*.

**System Testing vs Acceptance Testing**
	Although they may seem very similar, System Testing and Acceptance Testing are two very different levels.
	<u></u>
	Below are the main differences between them:
		- <u>Perspective and Focus</u>: System Testing intends to verify at functional and non-functional level the entire system with respect to requirements, while Acceptance Testing aims to verify that the system satisfies the real needs of the User.
		- <u>Responsible and environment:</u> System Testing is executed by Software Testers in a controlled environment with Test data similar to real ones, while Acceptance Testing is executed by the Business or the end User directly in the Production environment. In this case the outcome is also binary in that the product is either rejected or accepted.
		- <u>Test basis</u>: for System Testing, the minimum documentation necessary to define Test Cases are the requirements and technical specifications. For Acceptance Testing, they are the acceptance criteria and the User's expectations.
		- <u>Types of Tests and scenarios</u>: in System Testing, *End-to-End* Tests are executed on features and interfaces, and all Quality characteristics of the product are evaluated. In Acceptance Testing, real usage scenarios, work processes and User-oriented *black-box* Tests are executed.
<u></u>
	Below is a table summarizing the key differences:

| Aspect                    | **System Testing**                                                               | Acceptance Testing                                                                                    |
| -------------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Objective**              | Verify that the complete system works correctly and satisfies the requirements | Verify that the system is acceptable to the User/Customer and satisfies their Business needs |
| **Who executes**             | Software Tester/Test Team                                                        | End User/Business                                                                                |
| **Perspective**            | Technical - conformity to requirements and specifications                              | Business/User - suitability for real use of the product                                                |
| **Question it answers** | "Does the system work as specified?"                                          | "Does the system do what the User/Customer expects and needs?"                                  |
| **Test basis**           | System requirements, specifications, Design                                         | Acceptance criteria, Business requirements, User needs                                        |
| **Environment**               | Similar to production, with fictitious data                              | Production environment with realistic data                                                            |
| **Timing**                | After integration Tests, before final User acceptance          | Final phase, before release                                                                       |
| **Outcome**                  | Technical defects and non-conformities                                                 | Acceptance or rejection of the system                                                                    |

In sequential life cycle models, Test levels are defined so that the exit criteria from one Testing process become the entry criteria of the next Testing process.


```mermaid
flowchart LR
    UT["Unit Testing"] -->|"exit → entry"| CT["Component Testing"]
    CT -->|"exit → entry"| IT["Integration Testing"]
    IT -->|"exit → entry"| ST["System Testing"]
    ST["System Testing"] --> |"exit → entry"| UAT["Acceptance Testing"]

    classDef Test fill:#e3f2fd,stroke:#1565c0,color:#000
    class UT,CT,IT,ST,UAT Test
```


In Agile, on the other hand, Test levels overlap with each other during the iteration and no precise rules apply.
Even more generally, it can be said that there is no precise pre-established order of activities in Agile.
Test levels can also overlap with requirements analysis, source code writing, system analyses etc...


```mermaid
flowchart TB
    subgraph INC["Increment / Iteration (same time period)"]
        direction LR
        UT["Unit Testing"]
        CT["Component Testing"]
        IT["Integration Testing"]
        ST["System Testing"]
        UAT["Acceptance Testing"]
    end

    classDef Test fill:#e3f2fd,stroke:#1565c0,color:#000
    class UT,CT,IT,ST,UAT Test
```

### 2.1.4 Test Management and Configuration Management

Agile projects require intensive use of automated tools to develop, Test and manage the Software: developers use static analysis, unit Tests and code coverage tools, continuously releasing source code and Tests into a *Configuration Management System* via check-in, with automated Builds and Test frameworks that enable Continuous Integration, static analysis and unit Tests run repeatedly at every new check-in.
Such automated Tests can also include functional Tests at integration and system level, created with functional Test harnesses, commercial or open-source tools for the User interface and integrated into the Continuous Integration framework.
Since some functional Tests are longer, they are often separated from unit Tests and executed less frequently (for example unit Tests at every check-in, functional Tests every few days).
One of the objectives is to confirm that the Build is working and installable: if an automated Test fails, the Team must fix the defect by the next check-in, which requires an investment in real-time Test reporting that offers good visibility on results.
This approach reduces the costly and inefficient *build-install-fail-rebuild-reinstall* cycles typical of many traditional projects, since changes that make the Build fail or cause installation errors are detected quickly, and Test and Build automation tools help manage the regression risk linked to the frequent changes of Agile projects.
However, relying excessively on automated unit Tests alone can be problematic, since they often have limited effectiveness in detecting defects, making automated Tests at integration and system level necessary anyway.

### 2.1.5 Independence in Software Testing

In Software Testing, *independence* is the degree of separation between the figure who writes the code and the Tester who performs the verification and validation activities.
Even more generally, it can also be defined as the degree of separation between the figure who creates some work artifact (broader than just code; artifact also includes documentation and any other product) and the resource who analyzes and Tests it.

In general terms, ISTQB defines 4 levels of independence as listed below:
- <u>Level 0</u>: no independence. Tests are executed by the same author of the code. This is typical when developers themselves execute unit Tests on their own code.
- <u>Level 1</u>: low independence. Tests are executed by a developer different from the code developer, but belonging to their same development Team. At level 1, there are not yet figures specialized in Testing.
- <u>Level 2</u>: medium independence. Tests are executed by Software Testers who work in a Team separate from the development one, but still belonging to the same organization (same company).
- <u>Level 3</u>: high independence. Tests are executed by Software Testers external to the organization, who are part of a totally external Test Team. Software Testers are engaged by means of a contract and execute the Testing activities in accordance with the project guidelines.

Independence is important because Software Testers more "distant" from the development Team find more defects compared to the developers themselves who Test their results, at least in principle.
However, independence creates an important problem: as the level increases, communication becomes less direct and less effective, and this brings with it numerous risks.

Note that the scale provided is a good general basis that sufficiently describes the concept of independence. Very often, however, it is possible to find more refined scales, depending on the context one is in.
For example, a further level could be defined in which the Tests are executed by a Test Team of the Customer's own organization.
In Safety-Critical contexts, a further level could be defined to indicate that a company totally external to the reference organization conducts certain verification and validation activities for the release of certifications (e.g. *DO-178C*).

## 2.2 Status of Testing in Agile Projects

### 2.2.1 Communicating the Status of Testing

In Agile Teams there is incremented and working Software at the end of each iteration.
To know when the goal is reached, the progress of all *Work Items* (i.e. work products) must be monitored both in the iteration and in the Release.
Software Testers record and communicate the status through various tools, then shared with the rest of the Team.
The status is disseminated through dashboards, wikis, e-mails or verbally in stand-up meetings. Some tools automatically generate status reports from Test results and activity progress, updating dashboards and e-mails by themselves (for example when automated non-regression Tests finish).
Burndown charts show the amount of work remaining compared to the expected time, for the Release and for each iteration.
Agile Task boards offer an instant and detailed visual representation of the Whole-Team status, Testing included: Story Cards, development Tasks, Test Tasks and other Tasks are moved between the columns *to do → work in progress → verify → done*.
The Agile Team regularly examines the Task Board (often during stand-up meetings) to verify that Tasks advance at an acceptable speed. Any problem is reported, discussed and resolved.
To improve Quality, many Agile Teams collect feedback through Customer satisfaction *surveys*, and combine classic metrics such as failed/passed Test rate, defect detection rates, confirmation and regression Test results, defect density, number of defects detected and fixed, requirements, risk and code coverage.
The fundamental rule is that metrics must be relevant and useful to decision-making, never used to reward, punish or isolate a Team member.

**Burndown vs Burnup Charts**
	A Burndown chart shows the amount of work remaining in the iteration compared to the time remaining to complete it.
	A Burnup chart, instead, is the complementary chart of the Burndown, as it shows the amount of work completed in the iteration compared to the time remaining to complete it entirely.
	Hence, the names Burndown and Burnup of the two diagrams.
<u></u>
	An example of a Burndown Chart is shown below. In yellow the actual trend of the Sprint is represented, while in blue the ideal trend in which all activities are completed constantly day by day.


```mermaid
xychart-beta
    title "Sprint Burndown Chart"
    x-axis "Sprint Day" [D0, D1, D2, D3, D4, D5, D6, D7, D8, D9, D10]
    y-axis "Remaining Work (Story Points)" 0 --> 45
    line "Ideal Trend" [40, 36, 32, 28, 24, 20, 16, 12, 8, 4, 0]
    line "Actual Remaining Work" [40, 38, 35, 35, 28, 22, 15, 12, 6, 2, 0]
```


The Burnup Chart counterpart is shown below.


```mermaid
xychart-beta
    title "Sprint Burnup Chart"
    x-axis "Sprint Day" [D0, D1, D2, D3, D4, D5, D6, D7, D8, D9, D10]
    y-axis "Story Points" 0 --> 50
    line "Ideal Trend" [0, 4.5, 9, 13.5, 18, 22.5, 27, 31.5, 36, 40.5, 45]
    line "Completed Work" [0, 2, 5, 5, 12, 18, 25, 28, 34, 40, 45]
```


### 2.2.2 Managing the Risk of Regressions

In the Agile context, the product grows iteration after iteration and with it the scope of Testing also grows: it is no longer enough to verify the changes made in the current iteration, but it is necessary to ensure that no regression has been introduced in the features developed and Tested previously.
The risk of regressions is high precisely because the code is intensively modified from one version to another and, in compliance with the principle of responding to change, interventions are also made on already released features to satisfy new Business needs.
To maintain speed without accumulating technical debt, it therefore becomes essential to invest in Test automation at all levels as early as possible, and to keep all Test assets updated at each iteration (automated Tests, manual Test Cases, Test data and other artifacts), preferably storing them in a Configuration Management tool that guarantees version control, facilitated access for the whole Team and preservation of history.
The complete repetition of all Tests is rarely possible, especially in projects with tight deadlines. Consequently, Testers must carve out time in each iteration to review the manual and automated Test Cases of previous and current iterations, selecting candidates for the regression Test suite and eliminating those no longer relevant.
Tests written in the early iterations almost certainly lose value when features change or new ones are added.
During meetings, Agile Team members should also evaluate adequacy for automation, with the goal of automating as many Tests as possible.
Automated regression Tests reduce risk with less effort than manual Testing and this saved effort allows Testers to delve deeper into the new features of the current iteration.
It is crucial that Testers know how to quickly identify and update the Test Cases of previous iterations or Releases impacted by current changes.
Already in the release planning phase, how the Team designs, writes and stores Test Cases must be defined, adopting good practices in advance applied consistently, because shorter Testing times and constant changes amplify the impact of poor practices.
Automation at all levels allows Agile Teams to obtain rapid feedback on product Quality, and well-written automated Tests even constitute dynamic documentation of the system's features: by verifying Tests and results in Configuration Management and aligned with the versioning of Builds, it is possible to review at any time what was Tested and with what outcomes for each Build.
Automated Unit Tests are executed before check-in of the code into the mainline to prevent changes from breaking the Build, and check-in should not be done until they are all green so as not to slow down the progress of the Whole-Team; however, they give immediate feedback on the code and Build Quality, not on product Quality.
Automated acceptance Tests, executed regularly as part of Continuous Integration on the complete Build at least daily (but not at every check-in, because slower than Unit Tests), provide feedback on regression compared to the last Build but not on the overall state of product Quality.
Immediately after installing a new Build in the Test environment, an initial subset of automated Tests should be executed, the *Build Verification Tests*, which cover critical features and integration points and give immediate feedback so as not to waste Teams' time on unstable Builds.
Automated Regression Tests generally run in the daily main Build in the Continuous Integration environment and also upon installation of a new Build in the Test environment.
As soon as one of them fails the Team stops and investigates, clearly.
In addition to Tests, activities such as the generation and loading of Test data into systems, the installation of Builds into Test environments, the restore of an environment Baseline (for example databases or data files of a website) and the comparison of output data can also be automated.
Automating these activities reduces the load and frees up time to dedicate to development and Testing of new features for the product.

## 2.3 Role and Skills of a Tester in an Agile Team

### 2.3.1 Skills of an Agile Tester

The minimum skills required of a Software Tester working in an Agile context are the following:
- Knowledge of Test Automation tools.
- Knowledge of *Test-Driven Development (TDD)* and *Acceptance Test-Driven Development (ATDD)*.
- Knowledge of white/black-box Testing methodologies and experience-based Testing techniques.

Qualities include:
- Positivity and solution orientation.
- Critical thinking, oriented to product and process Quality.
- Active acquisition of information from Stakeholders (not relying only on written specifications).
- Accurate evaluation and reporting of results, Test progress and product Quality.
- Collaboration with Stakeholders to define testable User Stories with acceptance criteria.
- Pair Testing with the Test Team.
- Rapid reaction to changes, modifying/adding/improving Test Cases.
- Self-organization of one's own work.

### 2.3.2 The Role of a Tester in an Agile Team

A Software Tester in Agile provides feedback on the status/progress of Tests, on product Quality and on the Quality of work processes (*Quality Assurance*).

The activities are numerous and include:
- Understanding, implementing and updating the Test strategy.
- Reporting Test coverage with respect to applicable criteria.
- Appropriate use of tools.
- Management of Test environments and data.
- Reporting defects and collaborating with the Team for the solution.
- Coaching other Team members on Testing aspects.
- Ensuring that Test activities are scheduled in Release and Iteration planning.
- Collaboration with developers and Business to clarify requirements.
- Proactive participation in Retrospectives.

In an Agile Team every member is responsible for product Quality and contributes to Test Tasks.

**Organizational risks**
	Agile organizations can encounter several risks in Testing: Testers might work so closely with developers as to "lose the right mindset"; Testers become tolerant or silent about inefficient, ineffective or low-Quality practices in the Team, or Testers fail to keep up with the changes required in iterations with tight deadlines.

---

# 3. Methodologies, Techniques and Tools of an Agile Tester

## 3.1 Agile Testing Methodologies

### 3.1.1 Test-Driven Development, Acceptance Test-Driven Development and Behaviour-Driven Development

**Test-Driven Development (TDD)**
	A practice in which automated Unit Test Cases are written first and only afterwards is the code that satisfies these Tests implemented.
	Test-Driven Development is a coding technique promoted by Extreme Programming that became popular in the Agile context.
	<u></u>
	Applying TDD consists of the practice of 4 activities repeated cyclically (*Red-Green-Refactor* cycle), schematized in the following diagram.


```mermaid
flowchart TD
    Start([New feature]) --> AddTest["1. Add a Test that <br/>captures a part of the<br/> desired behavior"]
    
    AddTest --> RunFail{"2. Run the Test<br/>(RED Phase)"}
    RunFail -- "Fails (Expected: missing code)" --> WriteCode["3. Write the minimum<br/>necessary code"]
    RunFail -- "Passes (Test error)" --> AddTest
    
    WriteCode --> RunPass{"Run the Test<br/>(GREEN Phase)"}
    RunPass -- "Fails" --> WriteCode
    RunPass -- "Passed" --> Refactor["4. Perform Refactoring<br/>(Optimization and cleanup)"]
    
    Refactor --> RunAll{"Re-run all Tests<br/>new and previous"}
    RunAll -- "Fails (Regression)" --> Refactor
    RunAll -- "All passed" --> Next["5. Repeat the cycle for the<br/>next small piece of code to be implemented"]
    
    Next --> AddTest
    RunAll -.-> CI(["Continuous Integration (CI)<br/>Automated execution"])

    style RunFail fill:#ffcccc,stroke:#cc0000,color:#000
    style RunPass fill:#ccffcc,stroke:#009900,color:#000
    style Refactor fill:#cce5ff,stroke:#0066cc,color:#000
```
<u></u>
	<u></u>
		1. Add a Unit Test that captures the programmer's idea of the desired behavior of a small piece of code.
		2. Immediately run the Unit Test, which theoretically should <u>fail</u> because the code does not exist yet.
		3. Write the source code and run the Test Case, repeating it until it is passed.
		4. Refactor the code after the Test is passed, re-running it to ensure it stays positive.
		5. Repeat the process for the next small piece of code, running both the previous and the new Tests.
<u></u>
	Test-Driven Development focuses on the Quality of the source code and is a typical practice carried out by developers.

**Acceptance Test-Driven Development (ATDD)**
	A practice in which the acceptance criteria and the Tests to be executed for the User Story are defined first, and only afterwards is the code that satisfies the requirements created.
	The advantages of this practice are evident: reusable Tests can be created for Regression Testing, it supports the creation and execution of Tests (often in Continuous Integration), it allows rapid resolution of defects and validation of the behavior of features, and it helps determine whether the feature's acceptance criteria are satisfied.

**Behaviour-Driven Development**
	A practice in which the User Story's acceptance criteria are first written in *Gherkin* functional format (*given/when/then*), and afterwards the code that satisfies the requirements is created.
	Behaviour-Driven Development is often implemented through automated tools in which all Stakeholders collaborate to define acceptance criteria in functional form (what the product must do, how it must behave, what output it must produce...) using the *Gherkin* syntax, and subsequently the tool generates a skeleton of Test Cases (complete automatic generation does not occur; this remains the task of the Test Team) that guide code development.

**Differences between Acceptance Test-Driven Development and Behaviour-Driven Development**
	ATDD and BDD are very similar because both are Acceptance criteria-first and collaborative approaches, where the whole Agile Team is involved.
	In both methods the acceptance criteria are defined during the creation of User Stories and implementation is performed only after the Test Cases have been created, which can be used in Regression Testing and can be integrated into Continuous Integration.
	<u></u>
	Some substantial differences are listed below.
		- <u>Focus</u>: ATDD focuses on acceptance criteria and acceptance Tests, while BDD focuses on the expected behavior of the Software, expressed in a language understandable to the whole Team (*Gherkin*).
		- <u>Objective</u>: ATDD has the objective of verifying that the implemented features satisfy the agreed acceptance criteria, while BDD has the objective of improving communication between technical and Business Stakeholders.
		- <u>Format</u>: ATDD does not prescribe a specific format for writing acceptance Tests, while BDD, through specific tools, generates a skeleton of Test Cases to follow.
		- <u>Orientation</u>: ATDD is oriented to criteria and acceptance Tests, while BDD is oriented to communication and shared language.
<u></u>
	Below is a summary table of the differences between the two approaches.

| **Aspect**          | **Acceptance Test-Driven Development**                                                      | **Behaviour-Driven Development**                                                        |
| -------------------- | ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| **Focus**            | Acceptance criteria and acceptance Tests                                             | Expected behavior of the Software, expressed in a language understandable to the whole Team |
| **Objective**        | Verify that the implemented features satisfy the agreed acceptance criteria | Improve communication between Stakeholders                                            |
| **Test Format** | Does not prescribe a specific format for writing acceptance Tests                | Through specific tools, generates a skeleton of Test Cases to follow            |
| **Orientation**     | Oriented to criteria and acceptance Tests                                             | Oriented to communication and shared language                                  |

### 3.1.2 The Test Pyramid

The Test pyramid, first introduced by Mike Cohn in 2009, is a theoretical pyramid-shaped schematization of Test levels.

The pyramid is constructed as follows, from bottom to top:
- <u>Tier 0 (foundation)</u>: Unit Testing
- <u>Tier 1</u>: Integration Tests
- <u>Tier 2</u>: System Tests
- <u>Tier 3 (top)</u>: Acceptance Tests

The concept the pyramid expresses is very simple: at the base of the pyramid there are a large number of Test Cases and, moving up to the higher levels, the number of Tests executed decreases. This is a simple representation of the principle of early Testing, i.e. identifying and eliminating defects in the early phases of the Software life cycle.
The Test pyramid is a conceptual model, and must not be understood as an operational tool.

### 3.1.3 The Testing Quadrants

A conceptual diagram related to Software Testing theory, like the Test pyramid seen above, which helps ensure that all important Test types and levels are included in the product life cycle and which provides a way to differentiate and describe Test types for all Stakeholders (developers, Testers, Business) is the "Testing Quadrants", introduced by Brian Marick in 2003.

Below is a representation of the quadrants and a description of them.


```mermaid
quadrantChart
    title Testing Quadrants
    x-axis Technology --> Business
    y-axis Supports the Team's work --> Critique / Verify the product
    quadrant-1 Q3 - Business / Critique
    quadrant-2 Q4 - Technology / Critique
    quadrant-3 Q1 - Technology / Supports
    quadrant-4 Q2 - Business / Supports
    Unit Test: [0.15, 0.20]
    System Test: [0.75, 0.30]
    System Test or UAT: [0.80, 0.80]
    System Test or OAT: [0.20, 0.80]
```


The Cartesian space is defined by two orthogonal axes: the horizontal axis indicates the concept of "Test orientation" to the reference Stakeholder. The values considered are "Technology" (Developer) or "Business" (Customer/User).
The vertical axis indicates the concept of "purpose/objective" of the Test. The values considered are "Supports the Team's work" and "Critique/verification of the product".

This outlines 4 quadrants in which to place the Test levels:
- **Quadrant 1 — Technology / Team Support → Unit Test**
    Testing on the source code executed by developers, ideally automated and included in the Continuous Integration process.
- **Quadrant 2 — Business / Team Support → System Tests**
    Functional Testing, examples, User Story analysis, verification of acceptance criteria, User Experience prototypes, simulations.
    They can be manual or automated; useful for creating automated regression Test suites.
- **Quadrant 3 — Business / Product Critique → System Tests or User Acceptance Test**
    Exploratory Tests, scenarios, process flows, usability Tests, UAT, Alpha/Beta Tests.
    Often manual and User-oriented.
- **Quadrant 4 — Technology / Product Critique → System Tests or Operational Acceptance Test**
    Non-functional Tests: performance, load, stress, scalability, security, maintainability, memory management, compatibility, interoperability, data migration, infrastructure, recovery. Often automated.

### 3.1.4 The Role of a Tester

**Teamwork**
	Teamwork is naturally a fundamental component of Agile development: the whole-Team approach sees developers, Testers and Business representatives working together.
	Organizational and behavioral best practices in Scrum Teams include cross-functional cooperation to transfer skills and create synergies, Team self-organization without leaders, working on-site together with all Stakeholders, continuous collaboration, collective responsibility for decisions made, constructive criticism of the product and work processes, continuous feedback and resilience to change.
	<u></u>
	These Best Practices maximize the probability of effective Testing in Scrum projects.

**Sprint Zero**
	Sprint Zero is the first iteration, in which the main preparation activities are carried out. During this iteration the Software Tester collaborates with the Team on identifying the project scope (Product Backlog); creating an initial system architecture and high-level prototypes; planning, acquiring and installing the necessary tools (Test Management, Defect Management, Test Automation, Continuous Integration); creating an initial Test strategy for all Test levels, addressing scope, technical risks, Test types and coverage objectives; performing an initial Quality risk analysis; defining Test metrics to measure the Test process, progress and product Quality; specifying the Definition of Done; creating the Task Board; defining when to continue or stop Testing before release to the Customer.
<u></u>
	Sprint Zero indicates the direction for Testing objectives and how to achieve them during the other Sprints.

**Integration**
	In Agile projects the objective is to release value to the Customer continuously.
	The integration strategy must consider both design and Testing.
	To enable continuous Testing of the features to be delivered, it is important to identify all dependencies between functions and underlying characteristics.

**Test Planning**
	Since Testing is fully integrated into the Agile Team, Test planning begins during the release planning session and is updated at each Sprint. Furthermore, Sprint planning translates into a series of Tasks on the Task board, each ideally one or two days of work. Testing issues must be tracked to monitor and manage the workflow.

**Agile Test Practices**
	Some useful practices for Software Testers in an Agile-Scrum Team are the following: pair work (Test pairing), incremental Test design and the use of mind maps as a useful tool to identify the Testing sessions to be executed, visualize Test strategies and describe Test data.

## 3.2 Assessing Quality Risks and Estimating the Effort of a Test

Risk is the probability that something negative or undesired happens during the activities.
Risks can be of two macro-types: project or product.
<u></u>
**Project risks**
	Project risks undermine the success of the project, and mainly concern aspects related to planning (costs, time, organization).
	<u></u>
	Some notable examples:
		- <u>Erroneous estimates</u>: underestimating the complexity of a feature can cause delays in product release.
		- <u>Personnel turnover</u>: loss of key skills in the Team. For example, the only Software Tester experienced in automation who leaves the project.
		- <u>External dependencies</u>: a supplier or a third-party API late with deliveries or that does not offer the requested service.
		- <u>Unstable requirements</u>: continuous changes make it almost impossible to execute a successful Sprint.
		- <u>Environments/tools</u>: Test environment unavailable, unreliable Continuous Integration tools.
		- <u>Missing skills</u>: Team without experience on an essential technology.
		- <u>Communication</u>: misunderstandings between Business and technical Stakeholders.

**Product risks**
	Product risks undermine the Quality of the Software product and manifest as its defects.
	<u></u>
	Some notable examples:
		- <u>Functional</u>: incorrect calculations in a report, malfunctions, login that accepts wrong passwords.
		- <u>Non-functional</u>:
			- *Performance*: slow response under load, server timeout.
			- *Security*: vulnerability to SQL injection, data exposed without authorization.
			- *Usability*: confusing interface, incomprehensible error messages.
			- *Reliability*: intermittent crashes, data loss.
			- *Compatibility*: malfunction on a specific browser or device.
	    - <u>Data</u>: migration that corrupts data, inconsistency between Databases.

**Risk level and risk matrix**
	A risk can be associated with its risk level, defined as the product of the probability that the event can occur and the impact that the event would have if it occurred:

$$
\boxed{L_{risk} \triangleq P_{risk} \, \times \, I_{risk}} 
$$
<u></u>
	To mathematically quantify the risk level, Stakeholders must agree on the numerical scales to be used for risk probability and negative impact.
	A simplified example can be that of defining a three-level scale for both probability and impact: "Low (1) - Medium (2) - High (3)". The risk level would range between 1 and 9, where 1 is the minimum value and 9 the critical one.
	It is also possible to create risk matrices (using categories) to be able to visualize the risk levels associated with each identified product or project risk.
<u></u>
	For example, using the following value map:
		- **L = 1–2 $\to$ Low** (🟢)
		- **L = 3–4 $\to$ Medium** (🟡)
		- **L = 6–9 $\to$ High** (🔴)
<u></u>
	The overall risk matrix would appear in this form:

| P \ I         | Low (1) | Medium (2) | High (3) |
| ------------- | --------- | --------- | -------- |
| **Low (1)** | 🟢 1      | 🟢 2      | 🟡 3     |
| **Medium (2)** | 🟢 2      | 🟡 4      | 🔴 6     |
| **High (3)**  | 🟡 3      | 🔴 6      | 🔴 9     |
<u></u>
	Once the matrix has been created, the level of the identified risk must be placed in the appropriate cell and a mitigation strategy must then be outlined.
<u></u>
	It can be noted that the matrix is symmetric by geometric construction: in this formulation, risks that have a low probability of occurring but catastrophic impact have the same risk level as those that have a high probability of occurring but mild impact.
	This is a conceptual limitation of the matrix: in Safety-Critical contexts, for example, it is absolutely unacceptable to place high-impact risks at low or medium levels even if the probabilities are nevertheless low.
	For this reason, there are different mathematical formulations of the risk level that promote the asymmetry of the matrix, and it is furthermore possible to also adopt different quantitative scales in which the impact takes larger values than the probability so as to have greater weight in the multiplication.
<u></u>
	For example, using an alternative formulation of the risk level in which the impact has greater weight: $L_{risk} = P_{risk} \, \times I_{risk}^{2}$ and adapting the scales as reported:
		- **L = 1–2-3 $\to$ Low** (🟢)
		- **L = 4–8-9 $\to$ Medium** (🟡)
		- **L = 12–18-27 $\to$ High** (🔴)
<u></u>
	The risk matrix would become antisymmetric, emphasizing impact at the expense of probability:

| P \ I         | Low (1) | Medium (2) | High (3) |
| ------------- | --------- | --------- | -------- |
| **Low (1)** | 🟢 1      | 🟡 4      | 🟡 9     |
| **Medium (2)** | 🟢 2      | 🟡 8      | 🔴 18    |
| **High (3)**  | 🟢 3      | 🔴 12     | 🔴 27    |
<u></u>
	Defining the risk levels of the Software product is an effective way to prioritize Testing where most needed.

### 3.2.1 Assessing Quality Risks in Agile Projects

The selection, allocation and prioritization of Test conditions is fundamental for effective Testing.
Risk identification, analysis and mitigation strategies help Agile Testers determine an acceptable number of Test Cases, even though interacting constraints and variables require compromises.
<u></u>
In general, risk analysis takes place during Release planning, where Business representatives provide a high-level overview, and during iteration planning, in which the complete Team identifies and assesses product Quality risks.

**Risk analysis process**
	During iteration planning, the following recipe can be followed to identify and analyze product risks, as well as define a mitigation strategy:
		1. Gather the Agile Team members (including Software Testers).
		2. List all Product Backlog items for the iteration.
		3. Identify the Quality risks associated with each item, considering all relevant characteristics.
		4. Assess each risk by categorizing them and determining the risk level based on impact and probability of defects.
		5. Determine the extent of Testing proportional to the risk level.
		6. Select the appropriate Test techniques for mitigation, based on risk, level and Quality characteristics.

### 3.2.2 Content- and Risk-Based Testing Estimation

During Release or iteration planning, the complete Agile Team estimates the effort to complete all scheduled User Stories by assigning, to each User Story, a numerical weight called *Story Points*.
This weight must take into account the development of the source code, the Testing activities necessary to cover all Test conditions and satisfy the acceptance criteria and the product risk level associated with the User Story.

**Fibonacci Planning Poker**
	The most widespread and common technique is that of weighting User Stories using the Fibonacci scale: the Agile Team members discuss, and finally assign a value from the Fibonacci scale to the User Story.
	The sum of all Story Points can represent the overall effort for the Sprint or the Release.
	The use of the Fibonacci scale is effective because the numbers reflect the uncertainty that grows proportionally with the size of the User Story.
	A high estimate usually indicates that the User Story is not well understood or must be broken down into smaller and manageable User Stories.

**User Story estimation process**
	Below is reported the estimation process of a User Story during Release or Sprint planning:
		1. The estimators discuss the feature and ask questions to the Product Owner.
		2. Each estimator secretly chooses a weight. Then all weights are revealed simultaneously.
		3. If everyone has chosen the same value the estimate is accepted.
		4. Otherwise the differences are discussed and the round is repeated until agreement (by consensus or by rules, by median or highest score).

## 3.3 Techniques in Agile Projects

### 3.3.1 Acceptance Criteria and Coverage

**Test Basis**
	By *Test Basis* we mean all the available documentation from which the requirements of a component or of the entire Software system can be deduced.
	The Test basis is the starting material from which all the information necessary to perform Testing is derived.
	From the Test basis it is possible to identify the Test conditions, from which the Test Cases are derived, as observed in the diagram below.


```mermaid
flowchart TD
    A["Test Basis<br/>Starting material<br/>(User Story, acceptance criteria,<br/>specifications, risks, code…)"]
    B["Test Conditions<br/>What to Test<br/>(verifiable aspects)"]
    C["Test Case<br/>How to Test<br/>(input, steps, expected result)"]
    D["Test Procedures<br/>Execution order<br/>(sequence of Test Cases)"]
    E["Test Suite<br/>Organized set<br/>(Test Cases + procedures)"]

    A --> B --> C --> D --> E
```

<u></u>
	User Stories and the attached acceptance criteria represent the most important and substantial portion of the Test basis in Agile, and represent the starting point of Testing.
	<u></u>
	Other contributions to the Test basis are:
		- Experience from previous projects, existing functions/features/Quality characteristics of the system.
		- Code, architecture and design.
		- User Profiles (context, configurations, behavior).
		- Information on defects from the current or previous project.
		- Categorization of defects in a taxonomy.
		- Applicable standards (example: *DO-178C* for avionic Safety-Critical Software).
		- Quality risks.

**Testability of acceptance criteria**
	Below are highlighted the most important elements that allow creating a complete and testable acceptance criterion for a given User Story:
		- <u>Functional behavior</u>: behavior observable from the outside with User actions; inputs under specific configurations.
		- <u>Quality characteristics</u>: how the system performs the behavior; Quality attributes / non-functional requirements, performance, reliability, usability…)
		- <u>Scenarios (use cases)</u>: interaction between User and system.
		- <u>Business rules</u>: activities executable only under conditions defined by external constraints/procedures.
		- <u>External interfaces</u>: connections and interaction between the product and other external Software systems.
		- <u>Constraints</u>: design/implementation restrictions; dimensions, weight, connections for embedded...
		- <u>Data definition</u>: format, type, allowed values and defaults of a data element.

**Definition of Done (DoD) per Test level**
The Definition of Done is defined as the set of generic and specific conditions agreed with Stakeholders that allow a process to be officially completed (Agile analogue of *Exit Criteria*).
The DoD allows preventing any work activity from being considered complete when in reality unfinished parts remain.
While acceptance criteria are specific to a single User Story, defining the required features, the DoD is more global and concerns all User Stories, defining the required work process (*Quality Assurance*).

Below is a mapping between DoD elements for the Test levels in the following table.

| **Level**                                   | **Definition of Done**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Unit Testing**                            | • 100% decision coverage where possible, with Reviews of infeasible paths<br>• Static analysis on all code  <br>• No important unresolved defects  <br>• No known and unacceptable Technical Debt  <br>• Review of code, unit Tests and results  <br>• All unit Tests automated  <br>• Important characteristics within limits (e.g. performance)                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Integration Testing**                     | • All functional requirements Tested (positive and negative), number of Tests based on size, complexity and risks  <br>• All interfaces between components Tested  <br>• All Quality risks covered according to the agreed extent  <br>• No important unresolved defects  <br>• All defects tracked  <br>• Automated Regression Tests in a common Repository                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **System Testing**                          | • End-to-End Tests of User Stories, features and functions  <br>• Coverage of all *Personas* (plausible representations of types of Users who use the product)<br>• Most important Quality characteristics covered (performance, robustness, reliability)  <br>• Testing in an environment similar to production (hardware/Software for all supported configurations)  <br>• All Quality risks covered  <br>• Automated Regression Tests in common Repository  <br>• Defects tracked and possibly fixed; no important unresolved defects                                                                                                                                                                                                                                                                                |
| **User Story**                              | • Selected User Stories complete, understood by the Team and with detailed and testable acceptance criteria  <br>• All specified elements, subjected to Review (including acceptance Tests) and completed  <br>• Tasks identified and estimated by the Team                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Feature** (multiple User Stories or Epic) | • All component User Stories defined and approved by the Customer  <br>• Complete design, without Technical Debt  <br>• Complete code, without Technical Debt or incomplete Refactoring  <br>• Unit Tests executed and coverage levels reached  <br>• Integration and system Tests executed according to coverage criteria<br>• No important defects to fix  <br>• Complete documentation (release notes, User manuals, help on line)                                                                                                                                                                                                                                                                                                                                                                                   |
| **Iteration**                               | • All features ready and Tested individually  <br>• Every non-critical non-fixable defect added to the Product Backlog and prioritized  <br>• Integration of all features completed and Tested  <br>• Documentation written, reviewed and approved  <br>• The Software is potentially releasable, but not all iterations lead to a release                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Release** (multiple iterations)           | • <u>Coverage</u>: all relevant elements of the Test basis covered; adequacy determined by what is new/modified, complexity, size and failure risks  <br>• <u>Quality</u>: defect intensity and density within acceptable limits; estimated number of remaining defects acceptable; consequences of unresolved defects understood and acceptable; residual risk level for each identified risk understood and acceptable  <br>• <u>Timing</u>: if the planned date is reached, consider the Business evaluations related to the release or non-release <br>• <u>Costs</u>: the estimated life cycle costs serve to calculate the *ROI* (development and maintenance costs well below expected sales); most of the life cycle cost is often due to post-release maintenance, because of defects released into production |

### 3.3.2 Applying Acceptance Test-Driven Development

ATDD is one of the popular Test-first approaches in the Agile context in which the acceptance Tests of the User Story are created first and afterwards the source code is implemented.
Acceptance Tests are created by the whole Agile Team (developers, Software Testers and Business) and can be manual or automated.
Applying ATDD essentially consists of an initial workshop in which the User Story, still in "raw" format, is analyzed to resolve ambiguities, incompleteness or errors.
Subsequently, the complete Agile Team creates the Tests that verify the satisfaction of the acceptance criteria and that will guide code development.
The Tests are expressed in natural language understandable to all Stakeholders (it should not contain too many technical elements).

**Example of applying ATDD**
	Consider the following User Story "Password Recovery":
		*"As a registered User I want to recover my forgotten password, so that I can re-access my account".*
<u></u>
	This User Story cannot be Tested because numerous Test conditions are missing.
	The Team works together to further refine the User Story.
<u></u>
	Some open points to clarify and discuss are:
		- Does the reset link expire? After how long?
		- What happens if the email is not registered? What output must the Software system return?
		- Can the same link be reused more than once? If so, how many times?
		- Is there a limit of requests per User?
<u></u>
	Once these points have been clarified, the User Story is more complete and the Test cases emerge naturally.
<u></u>
	The Agile Team writes the Test Cases in natural language, understandable to everyone.
<u></u>
	A possible set is the following:
	<u></u>
	**Positive Tests**
		- **E1**: given a registered User, when they request the Reset, then they receive an email with a valid link.
		- **E2**: given a valid link, when the User sets a new password compliant with the requirements, then the password is updated and they can log in.
	**Negative Tests**
		- **E3**: given an unregistered email address, when the reset is requested, then the system shows a generic message (without revealing whether the email exists).
		- **E4**: given an expired link (over 24h), when the User uses it, then they see an error message and can request a new one.
		- **E5**: given an already used link, when the User reuses it, then it is rejected.
	**Non-functional attributes**
		- **E6**: the Reset email must be sent within 30 seconds.
		- **E7**: the Reset screen must be usable with a screen reader (accessibility).
<u></u>
	A Business representative reviews and validates the Test Cases and confirms that they cover all the characteristics of the User Story and that they add nothing undocumented (outside the Test basis).
<u></u>
	Only now do the developers implement the code to make the defined Test Cases pass.
	The Tests can be manual or automated and are executed to verify that the User Story is correctly implemented.

**BDD variant**
	Let us return again to the same User Story:
		*"As a registered User I want to recover my forgotten password, so that I can re-access my account".*
		<u></u>
	Behaviour-Driven Development is a variant of Acceptance Test-Driven Development.
	Once the open points of the User Story have been resolved, the Test Cases are expressed as in ATDD, but this time BDD provides for the *Gherkin* "functional" format (*Given/When/Then*) that highlights the expected behavior of the system.
	<u></u>
	The password recovery feature can be described in *Gherkin* format as shown below:


```markdown
Feature: Password recovery

  Scenario: Reset request with registered email
    - Given: a registered User with email "mario@example.com"
    - When: the User requests the password reset
    - Then: they receive an email with a valid reset link

  Scenario: Reset with compliant new password
    - Given: a valid reset link
    - When: the User sets the password "NewPwd123!"
    - Then: the password is updated
    - And: the User can log in with the new password

  Scenario: Unregistered email
    - Given: an unregistered email address
    - When: the User requests the reset
    - Then: the system shows a generic message
    - And: does not reveal whether the email exists

  Scenario: Expired link
    - Given: an expired reset link (over 24 hours)
    - When: the User uses it
    - Then: they see an error message
    - And: they can request a new link

  Scenario: Already used link
    - Given: an already used reset link
    - When: the User reuses it
    - Then: the request is rejected

  Scenario: Email sending time
    - Given: a registered User
    - When: they request the reset
    - Then: the email is sent within 30 seconds
```

Using a BDD framework now, a tool generates the initial skeleton of Test Cases that the developer can link directly to the source code.

### 3.3.3 Black-Box Test Design

Unlike rigid sequential methods, Testing is performed in parallel with coding activities and employs *black-box* techniques (source code not visible) known in the *ISTQB Foundation* as equivalence partitioning (valid and invalid inputs), boundary value analysis, decision table Testing, state transition Testing.

### 3.3.4 Exploratory Testing

Exploratory Testing is an approach that does not arise directly with Agile but is widely used by Software Testers due to the limited time and details available.

**Test Charter**
	A *Test Charter* is a guiding document for an exploratory Testing session that contains the Test conditions to be covered during a time-limited Testing session (*Time-Boxed* session).
	A Test Charter defines what to Test and how to orient oneself without prescribing a specific method or an order of steps to be executed.
<u></u>
	The content of a Test Charter typically contains the following elements:
		- <u>Actor</u>: the User of the system.
		- <u>Purpose</u>: the theme of the Charter, the objective that the actor wants to achieve.
		- <u>Setup</u>: what must be ready to be able to start the session.
		- <u>Priority</u>: relative importance, based on the User Story priority or the risk level.
		- <u>References</u>: specifications, risks or other sources of the Test basis.
		- <u>Data</u>: which data are needed to perform the exploratory Testing.
		- <u>Activities</u>: list of ideas on what the actor can execute (e.g. "Login as super user") and what is of interest to Test (positive and negative).
		- <u>Notes on the oracle</u>: how to evaluate the product to determine the correct results.
		- <u>Variations</u>: alternative actions and complementary evaluations to the activities.

**Session-Based Test Management (SBTM)**
	*Session-Based Test Management* is a method for organizing and managing exploratory Testing through sessions.
	Each Testing session involves uninterrupted exploration of the system under examination for 60-120 minutes (typically), guided by a Test Charter and documentation of the results obtained.
	<u></u>
	The notable session types in Agile are:
		- <u>Survey session</u>: the system is "surveyed" to learn its features.
		- <u>Analysis session</u>: the system's features are evaluated.
		- <u>Detail coverage session</u>: Testing more focused on edge cases, scenarios and more complex iterations.
<u></u>
	In practice, for each exploratory Testing session a Test Charter guide is defined based on the User Stories, risks and implementation priorities; the Software Tester executes the session within the constraints established by the Test Charter; the results obtained during the session are recorded and documented; the results are analyzed and, if necessary, the other sessions are replanned based on the outputs obtained.

**Documentation of outputs**
	The documentation of the results obtained during exploratory Testing is fundamental.
	<u></u>
	Some indispensable elements are listed below.
		- <u>Test coverage</u>: which inputs were used, how many Tests were executed, feature coverage and how much remains.
		- <u>Evaluation notes</u>: observations, system stability, defects detected, next steps to be executed.
		- <u>Risk/strategy list</u>: risks covered and remaining, whether to follow the initial strategy or modify it.
		- <u>Problems, questions and anomalies</u>: unforeseen behaviors, questions on the approach, concerns about environment/data/scripts, misunderstandings.
		- <u>Current behavior</u>: recording of the behavior to be saved (video, screenshots, output files)
<u></u>
	The information must be captured and processed in *Status Management* tools (*Test Management*, *Task Management*, *Task Board*), so that Stakeholders easily understand the current status of Testing.

## 3.4 Tools in Agile Projects

### 3.4.1 Tools for Task Management and Tracking

Tools such as *Story/Task Boards* or *Application Life-Cycle Management* Software (all-in-one Tool) are used to:
	- Store relevant development and Test User stories and Tasks, to ensure that nothing is lost during the Sprint.
	- Capture Team members' estimates on Tasks and automatically calculate the effort to implement a User Story, supporting efficient iteration planning sessions.
	- Associate development Tasks and Test Tasks of the same User Story, to have a complete picture of the Team effort required to implement it.
	- Aggregate developer and Tester updates on the status of Tasks when they complete the work, automatically providing a snapshot of the status of each User Story, the iteration and the overall Release.
	- Provide a visual representation (metrics, charts, dashboards) of the current status of User Stories, iteration and Release, allowing all Stakeholders (including in geographically distributed Teams) to quickly verify the status.
	- Integrate with Configuration Management tools, which can allow automatic tracking of code check-in and Builds with respect to Tasks and, in some cases, automatically update the status of Tasks.

### 3.4.2 Tools for Communication and Information Sharing

In addition to e-mails, documents and verbal communications, Agile Teams often use wikis (*shared knowledge*), instant messaging and desktop sharing.
These tools should be used to complete and extend, not replace, *face-to-face* communication in Agile Teams.

### 3.4.3 Tools for Software Build and Distribution

Daily Software Build and distribution is a fundamental practice in Agile Teams.
This requires the use of Continuous Integration tools and Build distribution tools.

### 3.4.4 Configuration Management Tools

In an Agile Team, Configuration Management tools can be used not only to store source code and automated Tests, but often manual Tests and other Test work products are stored in the same Repository as the product's source code.
This provides traceability between the Software versions that have been Tested and the particular versions of the Tests, and allows rapid changes without losing historical information.
The main types of version control systems include centralized source code control systems and distributed version control systems.
The size, structure and distribution of the Team, and the integration requirements with other tools will determine which version control system is suitable for a particular Agile project.

### 3.4.5 Tools for Test Design, Implementation and Execution

Some tools are useful to Agile Software Testers at specific moments of the Testing process.

Although most are not new or specific, they provide important functionality supporting the rapid changes typical of Agile projects:
- <u>Test design</u>: tools such as mind maps have become more popular for quickly designing and defining the Tests of a new feature.
- <u>Test Case management</u>: they can be part of the *Application Lifecycle Management* tool or the *Task Management* tool used by the whole Team.
- <u>Test data preparation and generation</u>: they generate data to populate an application's Database; they are very useful when many data and combinations are needed to Test the application. Furthermore, they help redefine the Database structure when the product changes during an Agile project; they allow the Refactoring of Scripts to generate the data, allowing rapid updating of Test data as soon as changes occur; some use production data as a source basis, with Scripts to delete or anonymize sensitive data; others help validate input and output of large data sets.
- <u>Test data loading</u>: after generation the data must be loaded into the application. Manual entry is slow and error-prone while the use of loading tools makes the process reliable and efficient. Many generation tools include an integrated loading component; some tools allow massive loading via *Database Management* systems.
- <u>Automated Test execution</u>: there are tools more suited to Agile Testing, commercial or *Open Source*, to support the Test-first BDD, TDD, ATDD approaches; they allow Software Testers and Business to express the expected behavior of the system in tables or natural language through specific keywords.
- <u>Exploratory Testing</u>: they capture and store the activities performed on an application during an exploratory Test session; they record the actions performed; when a defect is detected, they capture the actions preceding the failure, useful for reporting it to developers. Furthermore, the storing of steps can be useful if the Test is later included in the automated Regression Test Suite.

### 3.4.6 Cloud Computing and Virtualization Tools

Virtualization allows a single physical resource (*Server*) to operate as many smaller and separate resources.
When using *Virtual Machines* or *Cloud* instances, Agile Teams have a greater number of Servers available for development and Testing.
This can help avoid delays associated with waiting for physical servers.
The *Provisioning* of a new Server or the restore of a Server is more efficient with the *Snapshot* features integrated in most virtualization tools.
Some Test Management tools now use virtualization technologies to take snapshots of servers at the moment a failure is detected, allowing Testers to share the Snapshot with developers to investigate the failure.

---
