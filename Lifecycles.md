  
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

![alt text](http://www.railshorde.com/system/blogs/avatars/000/000/017/original/waterfall_copy.jpg?1436695218 "Waterfall Lifecycle")  



##### Iterative Lifecycle  

![alt text](http://flylib.com/books/2/615/1/html/2/images/01kal01.jpg "Iterative Lifecycle")



##### Agile Lifecycle  

![alt text](http://sdc.net.au/media/1189/agile_lifecycle_large.png "Iterative Lifecycle")



* Acknowledgements  
[An easy-to-read explanation of lifecycle parts](https://airbrake.io/blog/insight/what-is-system-development-life-cycle)  
[A slightly technical site on SDLC and different methodologies](http://www.tutorialspoint.com/sdlc/sdlc_overview.htm)