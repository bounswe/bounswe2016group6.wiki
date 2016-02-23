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