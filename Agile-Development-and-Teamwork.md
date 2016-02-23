In this tutorial like documentation, you can find our research results and comments regarding some software engineering issues. Additionally, we have some summaries and comments on some resources (mostly video) about software engineering and team management.

#### Contents
* [**Issues Regarding Software Development**](#issue_sofware)  
  * [Requirements](#issue_requirements)  
  * [Teamwork](#issue_teamwork)  
  * [Communication](#issue_communication)  
  * [Lifecycles](#issue_lifecycles)  
  * [Good and bad practices](#issue_good_bad_practices)  
* [**Resources Regarding Software Development**](#resource_software)  
  * [Five Dysfunctions of a Team](#five_dysfunctions)  
    * [_The Role of the Leader_](#role_leader)
  * [Scrum: A new perspective on agile development](#scrum)  
    * [_What is Scrum?_](#scrum_what)
    * [_Our Perspective on Scrum_](#scrum_perspective)
    * [_Conclusion_](#scrum_conclusion)
  * [The Puzzle of Motivation](#puzzle_motivation)  

## <a name="issue_software"></a>Issues Regarding Software Development
In this subsection, we discuss some of the fundamental concepts about software engineering.
### <a name="issue_requirements"></a>Requirements
Suppose we are part of a software team and have a brilliant idea. We want to write the code, build the project
and get it done. However, although having a brilliant idea about what to build is the first and maybe one of the
most important steps in software development, we should not get ahead of ourselves. Having a rough idea of what
to build generally doesn't translate itself into code immediately. In this case, we need some kind of a
specification of what we will be building. This is the part where software requirements come into play.

Here is the formal definition of software requirements taken from the related [Wikipedia page](https://en.wikipedia.org/wiki/Software_requirements):  
> Software Requirements is a field within software engineering that deals with establishing the needs of stakeholders that are to be solved by software. The IEEE Standard Glossary of Software Engineering Terminology defines a requirement as:  
* A condition or capability needed by a user to solve a problem or achieve an objective.  
* A condition or capability that must be met or possessed by a system or system component to satisfy a contract, standard, specification, or other formally imposed document.  
* A documented representation of a condition or capability as in 1 or 2.  

That was a bit abstract, isn't it? Let's try to make this definition more concrete by giving a real life 
example of where and how software requirements make our life easier as software developers.

Suppose we are part of a software team and we have a new idea about a mobile game where two players play a 
football game over the internet. This idea is our starting point on building the project. When we start working
on the project, we start to ask questions about the app such as what is the targeted platform, how many players
can play this game together, etc. Asking these questions is the most natural thing we can do at this point 
because we don't have a referable, agreed upon document specifying what should be included and excluded in our
project yet. Software requirements is exactly this: **a description of what this product should do, what its
features are going to be**. The process of gathering these requirements and specifying them in a formal way is called **requirement engineering**.


##### <a name="req_properties"></a>Ideal Properties of a Software Requirements
At first sight, requirement engineering might not seem daunting. What we should do is to simply specify what
we want in this product and what we don't. Well, not that easy as it turns out. The resulting specification describing our final product should have many properties:

* Clear
* Correct
* Consistent
* Coherent
* Comprehensible
* Modifiable
* Verifiable
* Prioritized
* Unambiguous
* Complete
* Traceable
* Credible source

Woah! Where did all these properties come up? Well, the resulting requirements document ideally should have
all of these properties. I say ideally because it turns out that not all resulting requirements documents have
all these properties. Some of the items in this list is especially difficult to achieve in a requirements
document, such as **unambiguous** and **complete**.

Writing complete requirements is difficult mainly because when the initial requirement document is being written, not all necessary information about the project is available. Some things get added later, some things get discarded, etc. As a result, a requirement document is not a read-only one. As the project develops, it is also
modified according to the needs of the project.

Writing unambiguous requirements is another main issue in requirement engineering. From a given description, different people understand different things and draw different conclusions. Thus, a being as formal and unambiguous as possible should be one of the main priorities when writing a requirements document.

##### Types of Requirements
Software requirements is categorized into two:

###### Functional Requirements
Functional requirements describe the functionality of our final product, i.e. what it should do. Both outer functionality which is visible from the user perspective of our product and inner functionality which is visible to the developers should be described.

###### Non-functional requirements
Non-functional requirements are not distinguishable at first sight of the product; they are more related to the software architecture of our product and affect the general behaviour of the system. Some examples to non-functional requirements are:  
* Security  
* Speed  
* Performance  
* Configuration  

##### Requirement Engineering Processes
Now that we have a general idea on what are software requirements and its properties, we will focus on how to gather them. As practical software developers, this is the main information we need after all. So, enough rambling:

Requirement engineering is a four step process:
* Feasibility Study  
* Requirement Gathering  
* Software Requirement Specification  
* Software Requirement Validation  

Let's go over these items one-by-one:

###### Feasibility Study
Feasibility study is the process of determining whether to develop our product around the initial idea is feasible. It requires a detailed study on how to implement the desired product, what the costs of the development process will be and so on. After the feasibility study, the team should have an idea about whether to start the project with its current desired features or make some modifications on the project idea.

###### Requirement Gathering
Requirement gathering is the process of gathering requirements from the customer of the product. If we are a software company, then we probably have customers other than ourselves but don't think that you cannot be your own customer, you can!

###### Software Requirement Specification
Software requirement specification is the resulting document after gathering the requirements and documenting them in a formal way. Software requirement specification should have the properties discussed [before](#req_properties).

###### Software Requirement Validation
After we get our requirement specification, we need to validate if  
* everything is correct and as we wanted  
* requirements are complete (for now at least)  
* if there are any ambiguities  

These above checks and the likes of them are checks on whether our specification fits the properties it should have. We also do some general checks such as:
* if there is any misunderstanding on any feature between the customers and the developers  
* if everything in the specification can be practically implemented  
* if there are any troublesome points in the requirement such as impracticalities or illegal requests  

##### Conclusion
After all these information on software requirements and how to gather them, I hope you have an understanding of software requirements that you can apply to your own projects as well. Good luck on your journey!

##### Further Reading
[Writing Quality Requirements - Karl E. Wiegers](http://www.processimpact.com/articles/qualreqs.html)  
[Wikipedia page on software requirements specification](https://en.wikipedia.org/wiki/Software_requirements_specification)  

##### Acknowledgements
[A really good read on software requirements](http://www.tutorialspoint.com/software_engineering/software_requirements.htm)  
[Wikipedia page on software requirements](https://en.wikipedia.org/wiki/Software_requirements)  

---
### <a name="issue_teamwork"></a>Teamwork

---
### <a name="issue_communication"></a>Communication

---
### <a name="issue_lifecycles"></a>Lifecycles
The term **lifecycle** (also known as **SDLC** - "Software Development Life Cycle")  in software engineering refers to the entire process of what happens to a software system from its conception and onward. This process is composed of several parts: planning, analysis, design, implementation, testing, and maintenance. The exact composition of these parts differs from one development methodology to the next, but the main idea is that this process is a _cycle_, so what happens in one step always affects the other steps eventually.

#### Parts of a Lifecycle
Let us now take a closer look at what a conventional SDLC looks like:

##### Planning
This is the most vital step regarding the whole SDLC. In this step, the problem, the objectives, and the resources at the team's disposal are defined. Different solutions to the given problem are considered. At the end of this phase, it should be clear whether a new system should be developed, or a current system should be improved (remember, this is a _cycle_, so it is entirely possible that we are reconsidering a readily functional system).

##### Analysis
In this step, project members define _what_ they are trying to solve - the objectives and [requirements](#issue_requirements). Furthermore, project senior members gather information from customers, conduct a market survey and meet with domain experts to conduct an overall feasibility study - i.e. if the task as hand is practical to accomplish given the current situation. When the analysis phase is complete, members and customers should have a clear, shared vision of what the product will look like in its final state.

##### Design
This step is the _how_ step. After all, knowing _what_ must be done does not necessarily mean that one knows _how_ one can best do it. This is where the hardware and software people come together and design the elements of the system: the components, the modules, the interfaces, and the architecture specifying how these different parts will interact with one another. By the end of this step, a **DDS** (Design Document Specification), agreed on by the chief stakeholders, should be at the ready. A good DDS is very detailed and leaves no questions as to how a certain part of the system will look like even for the most nitty-gritty of people.

##### Implementation & Deployment
This is the part where the code is actually written, and hardware is tuned, if necessary. If the design process was well thought-out and a good DDS came out, this part should be overcome with relative ease. Then the product is deployed, that is, made [alive](https://www.rivaliq.com/blog/wp-content/uploads/2015/03/its-alive-content.jpg) and ready to work on the customer's platform. When this step is done and over with, a customer is able to use the product, possibly after a certain time of training and orientation.

##### Testing
In this part of the lifecycle, the product is subjected to different inputs and its outputs are analyzed. Is the system working correctly? Is it fulfilling expectations? Did it actually meet the requirements it was supposed to meet (it is all too often the case that programmers forget about _what_ they were trying to do it when they are too focused on the _how_)? These questions are answered by customers, a specialized testing team, or automated testing tools.

##### Maintenance
This part of the lifecycle is there to make ensure that the product stays alive. Threats to the existence of a product include security attacks, changing standards, and obsolescence. The product might have been useful or safe when it was first deployed, but [times change](https://www.youtube.com/watch?v=QqvUz0HrNKY), and there is no telling whether it will still be so a month from now. Thus, continuous evaluation of performance, and modification of existing software/hardware is necessary.

Overall, the above is what a classic lifecycle looks like. As with any system though, this model has evolved and changed throughout time, in order to spend less time, money, or effort; or better adapt to customers' needs. The basic steps are always there (perchance under different guises) - what changes is the topology, i.e. which steps affect which ones in what order. Below are some methodologies and their different approaches to the lifecycle.

#### Example Lifecycle Models

##### Waterfall Lifecycle

##### Iterative Lifecycle

##### Agile Lifecycle

##### Acknowledgements
[An easy-to-read explanation of lifecycle parts](https://airbrake.io/blog/insight/what-is-system-development-life-cycle)  
[A slightly technical site on SDLC and different methodologies](http://www.tutorialspoint.com/sdlc/sdlc_overview.htm)


### <a name="issue_good_bad_practices"></a>Good and bad practices

## <a name="resource_software"></a>Resources Regarding Software Development

### <a name="five_dysfunctions"></a>Five Dysfunctions Of a Team
The talk "Five Dysfunctions of a Team" by Patrick Lencioni can be found [here](https://www.youtube.com/watch?v=6sqvWEI1CVg&spfreload=10).

##### <a name="role_leader"></a>The Role of the Leader

According to speaker, leaders are people who run teams.

We believe that one should not manage a team. Contrarily, he/she should definitely give an ability them to manage themselves on their own.

One of the fundamental factors in determining the success and failure of globally distributed software teams is trust.

One of te Five Dysfunctions Of a Team mentioned in the video is "Absence of TRUST". We have to generate trust in our team by helping people to make them feel comfortable and be not vulnerable.

In order to create an environment of trust, each people in a team must be able to say "Sorry", "I was wrong", "I made a mistake", "I need your help", "I admire you" etc..

Even just one member of the team has a trouble, he/she hurts the entire team. 

All team members should not forget that face-to-face communication is also critical for building trust and a sense of community. So make time to get out there and talk with team members in person.

---

### <a name="scrum"></a>Scrum: A new perspective on agile development
The video resource giving a short and fast introduction on Scrum can be found [here](https://www.youtube.com/watch?v=XU0llRltyFM).
##### <a name="scrum_what"></a>What is Scrum?
  
"Scrum is a management and control process that cuts through complexity to focus on building software that meets
business needs. Management and teams are able to get their hands around the requirements and technologies, never let go,
and deliver working software, incrementally and empirically. 

Scrum itself is a simple framework for effective team collaboration on complex software projects."

_From <https://www.scrum.org/Resources/What-is-Scrum>_

##### <a name="scrum_perspective"></a>Our Perspective on Scrum

###### The Backlog System
It is a platform used for the collection of user stories focusing on the ideas of the customers, developers and executives.  
	
###### The Roles of People Using Scrum

1. Product Owner
    * Represents users and customers of the product.
    * Decides which items will be chosen in the backlog.

2. Scrum Master 
    * Project manager checks if the project is progressing smoothly.
    * Decides on who is working on what.

3. Developer
4. Tester
5. Customer
6. Executives

###### Release Planning

* Choose some of the backlog that will be implemented which called as release backlog.
* Prioritize them and estimate the amount of the work that will be needed for each of them.
* Estimate work in hours.
* Put estimated hours in buckets like 2, 4 or 8 hours.
* For large amounts of backlogs, we may use day or month representations.
* And then we can estimate the total amount of time that will be spent on the project.
* Put those backlog items into sprints.
* At the end of each sprint, we have actually a milestone which means the product is ready to be shipped.
* Another important point is deadline because in the case of possible latency, we should be able to take an action on the system.
* This is possible with using burndown chart to estimate the necessary speed for finishing the project just in time.
* One can also use daily scrum meetings to make sure everything is on time.
* At the end of each sprint, one can look behind and improve the project which is called as sprint retrospective.


##### <a name="scrum_conclusion"></a>Conclusion

As a result of our debate, there are actually two methodologies regarding project development: Traditional and Agile.

In traditional methodology, one only can interfere in process after a case is completed; that's why it is difficult deal with a problem on time. On the other hand, i.e. in an agile methodology, in the case of a problem or a release, it is not needed to return back of the beginning of the process. For a detailed comparison of scrum and the traditional project management, check out these links:  
* [Scrum vs Traditional](https://qastation.wordpress.com/2010/09/02/how-scrum-methodology-is-different-from-the-traditional-methodology/)  
* [Scrum vs Traditional - Table comparison](http://www.scrumstudy.com/scrum-vs-traditional-PM.asp)

Since scrum uses an agile methodology, many companies especially the ones building large amounts of software projects prefer to use this system.

One can act as a vendor of the Scrum and set tasks to the all members of the project, therefore distribution of tasks can be done in an efficient manner.

When we take all the aspects of the Scrum into consideration, we decided to use it in our current software project.

---

### <a name="puzzle_motivation"></a>The Puzzle of Motivation
The talk "The Puzzle of Motivation" by Dan Pink can be found [here](https://www.youtube.com/watch?v=rrkrvAUbU9Y).

##### Introduction
The Puzzle of Motivation is a talk that discusses the ways of incentivizing people whose work involves some kind of creativity. The talker Dan Pink proves his points on motivations that drive people through experiment results and at the end, he suggests a new way of motivating employees so that they work better.

##### Experiments on Incentives
The experiments that Dan Pink shows are related to the functional fixedness which is a state of the mind that fixes the person to a single outcome and limits his/her creativity.

###### [The Candle Problem][candle]
Candle problem is a problem that doesn't have an immediate and obvious answer. Dan Pink uses the results of an experiment conducted by Sam Glucksberg using the candle problem to demonstrate that incentives don't work as anticipated.

###### [Experiment by Sam Glucksberg](https://en.wikipedia.org/wiki/Candle_problem#Glucksberg)
Experiment by Glucksberg is the real part where incentives play a big role. Here is a summary of the experiment:
* We have the previous candle problem.
* This time, we have two groups of people. Call them Group 1 and Group 2.
* Group 1 is told that:
  * Experiment is being conducted to measure the average time it takes for a person to solve the problem.
  * There is no competition.
  * There is no rewards of any kind given to the participants.
* Group 2 is told that:
  * We are going to measure everyone's time.
  * Whoever is in top 25%, we will give them 5$.
  * Whoever has the best time, we will give him/her 20$.

According to the above scenario the experiment is conducted and results are somewhat surprising: **The people in Group 2 has solved the problem in three and a half minutes more time than the people in Group 1 on average**.

Glucksberg has also conducted a modified version of this experiment in which the box in the candle problem is not filled. In this case, the results are as anticipated: **Group 2 solved the problem much faster than Group 1 on average**.

###### Conclusions Drawn From These Experiment Results
main conclusions here

###### Dan Pink's Solution to the Problem
proposed solutions here

##### Acknowledgments
[Functional fixedness on Wikipedia](https://en.wikipedia.org/wiki/Functional_fixedness)  
[Candle Problem on Wikipedia][candle]  
[candle]: (https://en.wikipedia.org/wiki/Candle_problem)