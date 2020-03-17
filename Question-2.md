## Question 2

_**You are assigned to a major project that will attempt to abstract and consolidate similar business logic from 2**_
_**different applications. While each application serves a different market and user, each application has some**_
_**shared functionality. Currently the implementation is written separately, but some functions could be abstracted**_
_**to a single implementation. How would you determine which functionality should be abstracted and used by both**_
_**applications. Which tools (languages, cloud services, etc.) would you choose to accomplish your**_
_**implementation?**_

In order to determine what functionality could be extracted, refactoring code individually in each project would be a good place to start. Second, redefining data  considering work from question 1. This, will mean to create more abstract schemas (tables, objects) across the system when possible. Also, decoupling shared features into separate code would be necessary for the case of monorepos.

For the implementation, there could be 2 approaches or a combination of both that would help  accomplish this. 

**Microservices**: Creating microservices dedicated to serve agnostic requests to be able to isolate functionality that can be shared across projects (web apps, clients etc) regardless of the type of data, industry and so on. Microservices examples could be restful endpoints, queuing or pub-sub. 

**Monorepos**: This option is good for sharing code across projects in the form of module dependencies that are installable by the projects. 

For microservices, I would design lambda functions on AWS because it's a managed infrastructure that is easily scalable and devop interaction is minimal. The serverless framework is a good tool to develop these. 

