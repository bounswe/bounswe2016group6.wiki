In this tutorial like documentation, you can find our research results and comments regarding some software engineering issues. Additionally, we have some summaries and comments on some resources (mostly video) about software engineering and team management.

#### Contents
* [**Issues Regarding Software Development**](#issue_sofware)  
  * [Requirements](https://github.com/bounswe/bounswe2016group6/wiki/Requirements)  
  * [Teamwork](https://github.com/bounswe/bounswe2016group6/wiki/Teamwork)  
  * [Communication](https://github.com/bounswe/bounswe2016group6/wiki/Communication)  
  * [Lifecycles](https://github.com/bounswe/bounswe2016group6/wiki/Lifecycles)  
  * [Good and Bad Practices](https://github.com/bounswe/bounswe2016group6/wiki/Good-and-Bad-Practices)  
* [**Resources Regarding Software Development**](#resource_software)  
  * [Five Dysfunctions of a Team](https://github.com/bounswe/bounswe2016group6/wiki/Five-Dysfunctions-Of-a-Team)  
  * [Scrum: A new perspective on agile development](https://github.com/bounswe/bounswe2016group6/wiki/Scrum:-A-new-perspective-on-agile-development)  
  * [The Puzzle of Motivation](https://github.com/bounswe/bounswe2016group6/wiki/The-Puzzle-of-Motivation)
  * [Toyota Production System - 5S Just, Just in Time, Kaisen](https://github.com/bounswe/bounswe2016group6/wiki/Toyota-Production-System---5S-Just,-Just-in-Time,-Kaisen)


## <a name="issue_software"></a>Issues Regarding Software Development
In this subsection, we discuss some of the fundamental concepts about software engineering.

---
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

####What is teamwork?
Teamwork is the process of working collaboratively with a group of people in order to achieve a goal. Like the great Ken Blanchard said "None of us is as smart as all of us." In order to understand teamwork, we should look into the concept of a team.

####What is a team?
A team is a small group of people with complimentary skills who are committed to a common purpose and goals and approach for which they hold themselves and each other accountable. Here are shared aspects of the team members:

##### Complimentary Skills

Complimentary skills are important for a team. Necessary skills include: technical, problem-solving, decision-making and interpersonal skills. Technical skills are needed to provide the expertise to meet the goals of the team. The other skills are necessary for the team to work effectively together.

##### Commitment

High performance teams must make a strong commitment to a common purpose and goals. A common, meaningful purpose sets the tone and aspirations of the team. The team's purpose must then be translated into specific, measurable goals, often called milestones. The milestones help to focus the team and make it more productive. Meeting milestones also gives the team small victories that are crucial to its commitment and morale. This combination of purpose and goals is important for the success of the team.

##### Common Approach

The members of a real team must also make a commitment to a common approach. What are the standards of behavior? How will the team go about its tasks? Who will perform which task? How will schedules be assigned and how are decisions made? These are the nuts-and-bolts issues that need to be agreed upon by all members of the team.

##### Accountability

The members of the team must also share a sense of mutual accountability. In other words, they must hold themselves and each other answerable for meeting the team's goals. All of them must know what they are responsible for both individually and as a team.


####Phases of the team
During the development of the project, teams often go through some phases. In 1965 Bruce Tuckman developed a model of phases to describe how the members of small groups(like ours) tend to act as the team develops. These phases are: forming, storming, norming and performing.

##### Forming
This phase occurs when a team first comes together, or when membership changes. Sometimes this phase is called the "honeymoon" period because everyone is so nice to each other. Team members are usually cautious and polite with each other, while exploring their new circumstances. A good way to expedite this phase is to have "icebreaker" activities that allow team members to understand each member's capabilities and motivations.

##### Storming
During this phase, team members begin challenging and disagreeing with one another. They often jockey for position and use their expertise as weapons. Teams can get stuck in this phase and then fail. They key to moving quickly through this phase is explicitly defining the roles and responsibilities of each team member.

##### Norming
In this phase, team members start offering ideas and suggestions, sometimes using humor to get their points across. They reveal their preferences for performing tasks. Standards of behavior and team processes are defined. By defining team processes, one can move on to performing.

##### Performing
This phase is the ideal phase for a team. They work hard and play hard together, using humor to help ease tensions. Team members anticipate problems, changes in direction and each other's moves. The focus of the team is on accomplishing their goals and not on blaming each other.

---

### <a name="issue_communication"></a>Communication
Communication is the act of transmitting information between individuals. The need to communicate effectively pervades software development, operations, and support. Developers and end users must communicate with one another. Developers and operations staff must communicate. Developers and management must communicate. And so on.

In this article I explore the issues surrounding communication, and in particular focus on how to become more agile in your documentation efforts. For many people modeling and documentation go hand in hand, a concept that I argue is questionable at best, and therefore is a topic that needs to be addressed. This article is organized into the following sections:

* [How do we communicate?](#how-do-we-communicate)  
* [Factors effecting communication](#factors-effecting-communication)  
* [Communication and Agile Modeling](#communication-and-agile-modeling) 
* [Effective communication](#effective-communucation) 

####How Do We Communicate?

In Agile Software Development Alistair Cockburn describes various modes of communication that people may choose to apply when working together (this work was based on Media Richness Theory). Figure 1, modified from that book, shows a graph comparing the effectiveness of these modes of communication with the richness of the communication channel employed. The two arcs are interesting, the left-most one listing communications options for when you are documenting (paper includes electronic media such as HTML that could be rendered to paper) and the other communication options for when you are modeling. These relative value of these options are of course dependent on the situational: perhaps video conversation, typically referred to as video conferencing, is more effective between you and John than a face-to-face conversation whereas the exact opposite is true between you and Sally.

**Figure 1.Modes of Communication.**
![alt text](http://agilemodeling.com/images/communicationModes.gif "Figure 1")


Cockburn contends that the most effective communication is person-to-person, face-to-face, particularly when enhanced by a shared modeling medium such as a plain old whiteboard (POW), flip chart, paper, or index cards. As you move away from this situation, perhaps by removing the shared medium or by no longer being face-to-face you experience a drop in communication effectiveness. As the richness of your communication channel cools you lose physical proximity and the conscious and subconscious clues that such proximity provides. You also lose the benefit of multiple modalities, the ability to communicate through techniques other than words such as gestures and facial expressions. The ability to change vocal inflection and timing is also lost, people not only communicate via the words they say but how they say those words. Cockburn points out that a speaker may emphasize what they are saying, thus changing the way they are communicating, by speeding up, slowing down, pausing, or changing tones. Finally, the ability to answer questions in real time, the point that distinguishes the modeling options curve from the documentation options curve, are important because questions provide insight into how well the information is being understood by the listener.

**Implications of Figure 1:**

* **Strive to follow the most effective communication technique applicable to your situation.** If you're working together with someone in the same room, it's likely best that you discuss something with them face-to-face at a whiteboard than to write them a document which you eventually hand-off to them. If you're working with someone at another location, then you'll want to set up regular video conference calls with them, have a shared information repository, and email regularly -- flying them in every so often so you can work face-to-face would be a great idea too. See Figure 2 and the article Choose the Right Communication Techniqu for more thoughts.
* **Be prepared to vary your approach throughout a project.** Team dynamics will change throughout a project, so the communication strategy that worked well for you yesterday may not work well today. The daily conference call which you introduced three months ago to address communication challenges between distributed team members may no longer be needed now that people have built up a rapport and are now using a shared wiki and chat software and are making impromptu calls when needed. The implication is that you should regularly question the ways that you're communicating, a good option is to do so at the end of each iteration during a process improvement retrospective.

**Figure 2. Implication of the modes of communication. **

![alt text](http://agilemodeling.com/images/communicationModesImplications.jpg "Figure 2")

The Ambysoft 2008 Agile Principles and Practices survey, amongst many issues, explored the concepts captured in Figure 1. Two of the questions explored the effectiveness of communication strategies between developers within an agile software development team and between team members and stakeholders. The results are summarized in Table 1, with answers rated on a range of -5 (very ineffective) to +5 (very effective), aligning fairly well with what Figure 1 predicts. It is interesting to note that overview documentation was perceived as being reasonably effective although detailed documentation was not. Also, online chat was thought to be effective between developers but not with stakeholders, likely a reflection of cultural differences and experiences between the two communities. 

**Table 1. Effectiveness of communication strategies on agile development teams.** 

| Communication Strategy | Within Team | With Stakeholders |
| ---------------------- |:-----------:| -----------------:|
| Face to face           | 4.25        | 4.06              |
| F2F at Whiteboard      | 4.24        | 3.46              |
| Overview diagrams      | 2.54        | 1.89              |  
| Online chat            | 2.10        | 0.15              |
| Overview documentation | 1.84        | 1.86              |
| Teleconference calls   | 1.42        | 1.51              |
| Videoconferencing      | 1.34        | 1.62              |
| Email                  | 1.08        | 1.32              |
| Detailed Documentation | -0.34       | 0.16              |

#### Factors Effecting Communication

There are several factors that effect communication, including:

* **Physical proximity.** The closer people are to one another the greater the opportunities for communication. At one end of the spectrum two people can be working side-by-side pair programming at the same workstation and at the other end of the spectrum two people can be in different buildings.

* **Temporal proximity.** Whether or not two people are working at the same time affects communication. You may be separated from some of your co-workers by several time zones, it is quite common for North American firms to outsource development work to Asian or European companies, or even simply by different personal schedules. I once commuted from Toronto to San Francisco to work on a development contract, spending four days a week in San Francisco. I quickly learned that I couldn't continually be changing my internal clock to match the time zone that I was in, there is a three hour difference between the cities, so decided to stay on Toronto time. Being a morning person I was waking up at 3 in the morning San Francisco time, however, many of my co-workers were night people and would typically work until 3 or 4 in the morning. We found this quite effective: I would work during the day and stay at the office until they started to arrive, talking face-to-face with them as needed. I then left for my hotel, slept, and started dealing with email immediately upon waking, allowing me to find out what they had worked on during the night and then helping out via email where needed. It wasn't ideal but we made it work.

* **Amicability.** Cockburn believes that amicability, the willingness of someone to hear the thoughts of another person with good will and to speak without malice, is an important success factor. The greater the amicability a greater amount and quality of information will be communicated and less will be concealed. Amicability is closely by the trust that people have for one another and the sense of community that they share. Cockburn reports that sometimes amicability can run too high, people can be so worried about offending their colleagues that they are afraid to disagree with them or be afraid to take the initiative for fear of being perceived as glory seekers.

When people are working close together, both physically and temporally, there exists an opportunity for what Cockburn calls osmotic communication: indirect information transfer through overhearing conversations or simply noticing things happening around you. Osmotic communication can often be beneficial, I've lost track of the number of times I was working away and subconsciously picked up valuable information such as finding out that someone was finished their current task, that something wasn't working as expected, or even that management was thinking about canceling the project. Osmotic communication can often be harmful, particularly if another group of people is being rowdy near your or if you're picking up false rumors such as management is thinking about canceling the project.

####Communication and Agile Modeling

Effective communication is a fundamental requirement for agile modeling. You need to recognize that you have several communication options available to you, as Figure 1 shows, and that you want to pick the best communication option for your current situation. Sometimes that will be email, sometimes it will be face-to-face communication, and sometimes it will be writing a document. Furthermore, you want to use technology effectively, as always the practice Use The Simplest Tools applies. Table 2 describes several types of communication technologies that you have available to you, and web sites such as www.collaboration-tools.com are an excellent resource if you are looking for new collaboration tools and techniques. 

**Table 2. Communication Technologies.**

| Technology    | Description                                                               | 
| --------------|:-------------------------------------------------------------------------:|
| Collaborative modeling tools  | Software-based modeling tools (SBMTs), also known as computer aided software engineering (CASE) tools, that enable several developers to simultaneously work on one or models with real-time updates of those models. These tools are typically browser-based and hosted via a SAAS strategy. 
| Collaborative writing tools    | Word processing tools that enable several people to simultaneously write a document with real-time updates of that document. Wikis and Google Docs are examples of this. 
| Discussion tools | Tools such as email, newsgroups, mailing lists, instant messaging, and chat rooms that enable transmission of text messages, and potentially other attachments, between people. 
| Inclusive Modeling Tools | Simple tools such as whiteboards, sheets of paper, sticky notes and so on. 
| Personal video | Many laptops, workstations, and phones now have cameras and software built in that enable videoconferencing. 
Version control tools | Software tools used to check in/out, define, and manage versions of project artifacts.
Virtual meeting tools | Tools that enable communication between several people who are in different physical locations. 

####Effective Communucation

When is communication most effective? When people are willing to work together and do what it takes to get the job done. This is why AM's principle of Open and Honest Communication is important because if you don't trust the information that you are receiving, or for that matter the people that are providing it to you, then your goal of effective communication is lost. I believe that the concept that everyone can learn from everyone else is critical to your success because it defines a mindset that enables communication: someone who believes they can learn something from the person(s) they are communicating with are much more receptive than someone who believes otherwise. This principle has it's roots in AM's value of Humility, a value that time and again proves to be a significant success factor for developers.

Effective communicators realize that the goal is to share information, and that this information sharing is typically a two-way street. For example, I recently attended a meeting where members of my development team were meeting with members of the team that operated another system that we needed to integrate with. Our goal was to define a contract model that described the interface to this system, something that ended up being a simple file transfer. The two groups met, as usually happens many of the people involved knew each other from previous efforts, and we very quickly got down to business. For the most part talked and drew diagrams on the POW, my team had brought a deployment diagram with us that depicted how we currently believed the two systems would work together, and as a group we negotiated changes to the overall approach. Both teams came to the meeting wanting to work together. We knew that we needed this other team and the other team knew that their job was to support groups like mine. Everyone was focused on working together, and that meant that we needed to communicate well. Attitude counts.

Another important success factor is your ability to pick the right mode of communication. In the example above we chose to get the right people in a room to discuss the issue face-to-face and work things out together. When we needed to we drew on the POW, we even drew on our initial deployment diagram, and most importantly we talked and we listened. Yes, we could have taken a different approach. I have no doubt that we could have emailed back and forth to one another. We could also have written documents and sent them back and forth to each other. The point is that we chose not to. We had the opportunity to use a superior form of communication: face-to-face communication at a POW: and we used that technique. It was fast, it was effective, it was agile.

Finally, you need a positive view of documentation. Documentation can either be good or bad, therefore you should strive to stick with the good and avoid the bad. Documentation can come in many forms, including both paper and video recordings, as you saw in Figure 1. The point is that you shouldn't forget that documentation can often be versatile and perhaps not even very painful to create. Agile Modeling's fundamental message regarding documentation is that you should write it only when it's your best choice and only when it adds the best possible value to your project.

####Source
* [www.agilemodeling.com](http://www.agilemodeling.com/essays/communication.htm)

####Further Reading
There are many other documents about it but I prefer a topic to read and I think it is very important to read.
* [10 Reasons Development Teams Don’t Communicate](http://blog.smartbear.com/management/10-reasons-development-teams-dont-communicate/)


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
Software development is a sophisticated process involving many steps. As software grew and get complex over time, software developers learned some lessons in this long journey. Life is not simple and static, so is software development. Unexpected things happen, requirements change,  The way embraced in the software development process, directly influences the quality of code, hence the quality of the resulting product. Therefore, to keep the development going safe and sound, then hopefully qualify for a successful project in the end, there are some “good and bad practices” which should be taken into account by any software development team. These practices are not necessarily "must-do" kind of things, but it helps the planning process, a list that reflects the cumulative experience built over time. 
##### Prerequisites  
Before coding starts, it is important to ensure that all necessary prerequisites have been completed (or have at least progressed far enough to provide a solid foundation for coding). If the various prerequisites are not satisfied then the software is likely to be unsatisfactory, even if it is completed.

Here is what the [Wikipedia article](https://en.wikipedia.org/wiki/Best_coding_practices#Prerequisites) enlists about the issues addressing prerequisites
> From Meek & Heath: "What happens before one gets to the coding stage is often of crucial importance to the success of the project."  
The prerequisites outlined below cover such matters as:
* how is development structured? ([Lifecycle](#issue_lifecycles))
* what is the software meant to do? ([Requirements](#issue_requirements))
* the overall structure of the software system (architecture)
* more detailed design of individual components (design)
* choice of programming language(s)  

##### Agile Development principles
In February 2001, 17 software developers met at the Snowbird resort in Utah to discuss lightweight development methods. They published [the Manifesto for Agile Software Development](http://agilemanifesto.org/), in which they said that by "uncovering better ways of developing software by doing it and helping others do it," they have come to value Individuals and interactions over Processes and tools, Working software over Comprehensive documentation, Customer collaboration over Contract negotiation, and Responding to change over Following a plan.  

The Agile Manifesto is based on [twelve principles](http://agilemanifesto.org/principles.html): 
* Customer satisfaction by early and continuous delivery of valuable software
* Welcome changing requirements, even in late development
* Working software is delivered frequently (weeks rather than months)
* Close, daily cooperation between business people and developers
* Projects are built around motivated individuals, who should be trusted
* Face-to-face conversation is the best form of communication (co-location)
* Working software is the principal measure of progress
* Sustainable development, able to maintain a constant pace
* Continuous attention to technical excellence and good design
* Simplicity—the art of maximizing the amount of work not done—is essential
* Best architectures, requirements, and designs emerge from self-organizing teams
* Regularly, the team reflects on how to become more effective, and adjusts accordingly

The aim of these principles and practices is to achieve a flexibility in the development period. This way the team will be responsive to the changing environment (new features, enhancements and bugfixes etc.) without harming the current state of the project and the system. 
These points mentioned above improves not only code quality but the quality of product itself and the quality of the software development experience. By following these best practices, you have a better chance of completing your project successfully.

A further reading : [Best practices by Thomas David](https://github.com/thomasdavis/best-practices)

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

### <a name="toyota_production_system"></a>Toyota Production System - 5S Just, Just in Time, Kaisen
The talk "Toyota Production System - 5S Just, Just in Time, Kaisen" can be found [here](https://www.youtube.com/watch?v=kce2L23yLcw).

##### **Definition of the Toyota Production System (TPS)**

The Toyota Production System (TPS) is an integrated socio-technical system, developed by Toyota, that comprises its management philosophy and practices. The TPS organizes manufacturing and logistics for the automobile manufacturer, including interaction with suppliers and customers.

The system contains 5 core values:

* Challenge (We form a long-term vision, meeting challenges with courage and creativity to realize our dreams.)
* Kaizen (We improve our business operations continuously, always driving for innovation and evolution.)
* Genchi Genbutsu (Go to the source to find the facts to make correct decisions.)
* Respect (We respect others, make every effort to understand each other, take responsibility and do our best to build mutual trust.)
* Teamwork (We stimulate personal and professional growth, share the opportunities of development and maximize individual and team performance.)

All team members share all these values.

##### **Concept of TPS**

* Just-in-time - meaning "Making only what is needed, only when it is needed, and only in the amount that is needed"
* Jidoka - (Autonomation) meaning "Automation with a human touch"

##### **5S Methodology in Toyota**

1. Sort
2. Set in order
3. Shine
4. Standardize
5. Sustain

##### **Our Perspective To Toyota Production System**

In this system, all team members are invited to give their opinions and share suggestions for any improvements. There are meetings leading to encouraging teamwork. 
TPS has also been named as the thinking people system because it relies on total commitment from everyone involved. Team members are requested to play an active role on keeping work environment clean by employing 5S methodology. 
In addition to these, safety is also play an important role in this system. All team members work within respected standards in a safe and healthy environment.
To conclude that, a cooperation can only have a worldwide reputation together with the great understanding of "Stronger Together".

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
* Conventional reward-punish mechanism do not work as expected in all cases. The main reason for this phenomenon is that using a reward-punish mechanism to incentivize people narrows down their focus and keeps them focused on a very small subset of things they should do.
* Narrowing down our focus may be beneficial if the task we are trying to accomplish involves only mechanical skills and not much creativity.
* However, narrowing down our focus is not always the necessary thing we need to accomplish a task. When the work to be done requires some creativity, we need a much wider focus so that we can see solutions of many different kinds, see the big picture and make the necessary connections between different parts of the problem in order to solve it.
* Since most, maybe nearly all, of engineering tasks require some level of creativity, using a reward-punishment mechanism to incentivize engineers do their jobs better may not be a good idea.
* Although the above results are scientifically well-established, business generally ignores them and goes down the traditional approach of reward-punishment mechanism. This is the main problem Dan Pink is trying to adhere and propose a solution.

###### Dan Pink's Solution to the Problem
Dan Pink proposes the fundamental concepts of a possible operating system to incentivize people on tasks requiring creativity. The three fundamentals are:
* **Autonomy**: "Urge to direct our own lives"
* **Mastery**: "Desire to get better and better at particular tasks"
* **Purpose**: "Yearning to work in the service of something greater than ourselves"  
all described in his own words.

Although he admits that his proposal may seem utopic, he suggests the following example as the proof of his proposed operating system working:
  
| Wikipedia                                 | Encarta                           |
| ----------------------------------------- | --------------------------------- |
| Community driven                          | Traditional management approach   |
| Non-profit                                | Hire professional and pay them    |
| Do it for fun                             | Get paid for the effort           |
| Intrinsic motivation                      | Extrinsic motivation              |
| The most well-known encyclopedia on Earth | Heard its name for the first time |


##### Acknowledgments
[Functional fixedness on Wikipedia](https://en.wikipedia.org/wiki/Functional_fixedness)  
[Candle Problem on Wikipedia][candle]  
[candle]: https://en.wikipedia.org/wiki/Candle_problem