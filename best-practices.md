# best practices


### Simple Made Easy

The video is called Simple Made Easy and it is about advantages of simplicity and examples how that applies in software development. 

The speaker in the video is trying to show/give the auditorium ideas and mindset on how to focus more on simplicity and not to mix simple with easy.

Most of the talk in the video is in the context of software development and how to apply simplicity in software development cycle which will lead to more reliable and better systems.

Software developers should focus on the quality of the software, if the software is doing what it suppose to be doing and if the software requirements can change over time.

All these things should be much more important than how the code looks like and what are the cultural indications.

There are many benefits when simplicity is implemented in software development, such as: easy understanding of the code, it is easy to change the code, more flexibility and it is easy to debug.

The speaker discusses how to build simpler systems by answering fundamental questions like what, who, when, where, why and how.

First software developer/s need to ask what needs to be accomplished, divide what needs to be accomplished into small parts, name all those parts, make specifications of those small parts, do not implement anything ate this point and think about how to be done later on.

Next developers needs to answer the who and how questions by deciding who gets to work on the software, how the implementation is done and who is involved in the implementation process.

Finally the speaker mentions that simplicity is a choice and software developers have a culture of complexity. They should try not to use tools that have complex outputs and if they find/see complexity in software development they should try to avoid it. 

--------------------------------------------------------------------------------------------------------------
### Ask What, Why, and How to gain Purpose and Perspective

The article is about a strategy for understanding purpose, perspective and impact. The author gives an example with software development where individuals or teams should ask three main questions before they start working on a project: 
- what: description of the work to be done
- why: purpose behind the work
- how: how the work will have an impact

When knowing the answer to those questions teams and individuals have better understanding of a task, know the purpose of a task, know what the impact of the task will be and avoid doing unnecessary work.

The author also discusses when these three questions are asked at a higher level where we have a team, company and customer. Answering those question at that level will benefit all stakeholders by gathering valuable information about a project.

When these questions are asked at individual level, the person should understand what needs to be done, should have clear understanding how to do it and the purpose of doing it. If the person does not know the answer to those questions then he/she should not start working on the task or project.

The above statement should also apply to teams. The whole team should work to achieve a common task and each member of the team should know what to work on.

When these question are applied from customer point of view, it will give teams or individuals better understanding what the customer wants and needs. 

The purpose of these questions is to guide us to understand and look the things from different point of view and help us develop the right mindset for approaching a problem or task. 

------------------------------------------------------------------------------------------------------------

### Simple made easy video discussion notes

- Simplicity - meaning of simple is un-untangled, not twisted together with something else, something near, reliable, easy to use, easy to understand  

- Easy - at hand, near to our understanding, familiar, comfortable 
 
- Change - analyze, impact, where to change  

- Development Speed - easy gives early speed, ignoring complexity will slow you down in long run
 
- Benefits of simplicity - easy of understanding, easy of change, easy debugging, flexibility 

- Making things easy - become familiar by learning and trying, make things near by simplifying them

- Programming is not about typing is about thinking 

- Information is simple 

- Simplicity is choice 

- Simplify the problem before you start 

### simplicity-a-prerequisite-for-reliability

The main idea about this article is simplicity and why it should be applied in the software development cycle. It also talks about how to create simple code and systems and how simplicity should not affect the way systems work. 

It tells us about some good practices about coding like unnecessary code should be deleted, code that it is not used should also be delete but not commented and code should be broken down to smaller pieces instead of using large pieces of code so this way complexity can be avoided. It also suggest that developers should write smaller and clear APIs so they can be easy to understand and manage.

The article also talks about versioning which is helpful for developers to be able to upgrade smaller pieces of the software rather that upgrading everything at once. The last thing that the article describes is big code changes. It suggest that instead of doing big releases and pull requests developers should do small releases and changes. Small releases are easier to manage, understand and if production goes on fire it is easier to go back to the previous version. 

### What is IAC

The article describes the difference between managing infrastructure manually and using infrastructure as code (IaC) and all the advantages that IaC has over manual management. IaC uses high level and descriptive language to write code to provision, configure and manage for example a server. This way even developers can write infrastructure as code using programming language they are familiar with. 

The whole process of provisioning, configuring and managing resources can be done even easier with deployment and virtualization tools like Vagrant, Docker, Ansible and Puppet.  With those tools we can run configurations many times and if the configuration achieve its goal it will not run again. Those tools can be run on any machine they are installed and configured all the machines that we are targeting. 

Version control is another useful property of IaC that allows us to track all the changes in our environment which makes it easy for us to roll back configurations to previous working configuration if there is a problem. Configurations can be ran on physical and virtual machines as well as the cloud. 

There are some drawbacks in IaC like the need to plan before configuring, choosing the right tool for the right purpose, bad configurations would cause bad results and configuration drift where the configuration template is different than the configurations done on the server itself. Even with these drawbacks the benefits of IaC outweigh the drawbacks.

### IaC - why is important?

In the video the speaker describes what is infrastructure as code (IaC) and why is it important. It compares how traditional infrastructure is managed and provision versus IaC.

At traditional infrastructure the process of provisioning, configuring and managing resources is done manually which is fine if you don’t have to manage a lot of infrastructure. When the infrastructure is bigger, manual management is almost impossible because it will take too much time, human resources and it will be challenging. 
To resolve all those issues companies are moving their data centers into the cloud where the process of provisioning, configuring and managing infrastructure is done automatically thorough IaC. All the manual work with clicking is converted into automated work by code. This way the whole process  of provisioning, configuring and managing infrastructure is much easier. We can use only the infrastructure that we need it at the time we need it. 

The speaker also mentions about versioning control where all the code changes and infrastructure description are documented. This way if a new version release doesn’t work properly we can go back to the previous working version. This is another advantage over manual management where documentation is poorly defined and there is a lack of versioning.

### What is immutable infrastructure 

The article describes what is immutable infrastructure, differences between mutable and immutable infrastructure and advantages of immutable infrastructure. 

In mutable infrastructure servers are managed and configured manually. For example all updates, package installation and configuration changes are performed remotely by administrator. In this approach all changes are done after the server is created. 

On other hand in immutable infrastructure servers are never modified after they’ve been deployed. If server administrator needs to do any configurations in immutable infrastructure he creates a new server with the desired changes and replaces the old server with the newly created server. Using this approach makes the infrastructure simpler, reliable and allows for faster deployment of resources.
These are two different concepts where the main difference between them is that in mutable infrastructure servers are modified after they are created and in immutable infrastructure servers are never modified but are replaced with new ones with new configurations. 

In practice mutable infrastructure consisted only of physical servers which are expensive, time consuming to setup and required manual changes which makes immutable infrastructure unpractical for virtualization and cloud computing. 

After virtualization and cloud computing was introduced server creation, configuration and management became much easier. This led to new techniques, tools, workflows and cloud APIs to provision new servers very fast and very cheap which makes immutable infrastructure very practical for virtualization and cloud computing. 
Cloud computing introduced completely new concept on how to interact with servers. They can be easily replaced with new servers very fast and that will not affect the overall infrastructure dramatically. Where in traditional data center settings physical servers cannot be replaced until they die which makes them unique machines and if one fails it affects the whole infrastructure dramatically. 

Immutable infrastructure has many advantages over mutable infrastructure, it is more simple, reliable and consistent. In immutable infrastructure when a new server is created it can be tested before deployed in production which makes the deployment process more reliable and there is no downtime. Also we use version control which allows for easy tracking of changes and the path to the current version is always known. 
Implementing immutable infrastructure is not an easy process and if anyone wants to move to immutable infrastructure it can use the article to implement some of the information shared here.

### Immutable infrastructure

The article is about why we should building immutable infrastructure, the different components and concepts about immutable infrastructure. 

Immutable infrastructure consists of immutable parts that are changed before every deployment instead of changing them after deployment. Those immutable parts are taken from a common image  that is tested and approved. Immutable infrastructure is best used in cloud or virtual environment.

Immutable infrastructure allows to build new images and servers that have applications installed and the entire environment when we want to deploy them. In this case the deployment does not depends on the previous status of the server and the results can be more predictable. 

There are tools like Chef, Puppet and  CFEngine that can be used to build images but these tools are not designed for immutable infrastructure workflow. These tools are more complex than necessary and they are designed to deal with very complex problems.

The article suggest approach where we can have a repository that stores base images and then we can use those base images to install desired applications for deployment. Once the image and its desired applications are ready for deployment we can create a history of the image versions and go back in case of failure. 

Once we have the environment and images created we can test them and experiment with them so if there are any issues with the infrastructure or the image we can resolve it. For example if we are testing a new release and if it does not work we can go back to the previous version of the release. That way we are also testing roll back process.

In immutable infrastructure we can create an external central log location where we can store all of the infrastructure and system logs. If there are any issues with the systems we can review the logs  and debug the issue. The logs can be store for long period of time and de3bugging can be done if let say a server is replaced long time ago.

The author suggest that immutable components of the infrastructure allow to reduce inconsistency, improve the deployment process and make management of the infrastructure more easier. Teams are expected to isolate data  and expect failure when building infrastructure in the cloud or in general. This expected failure helps in building simple and independent components that are easy to deploy.

These days many small and big companies are building immutable infrastructure by using tools like Packer which make the whole process very easy. With combination of the cloud Packer allows building better and safer infrastructure pretty easy.

### Monitoring-and-observability

The article describes the difference between monitoring and observability and why it matters. The author talks about how the IT industry likes to use new buzzwords and one of those new words is observability. 

Before we start talking about observability we need to first talk about monitoring. Monitoring from IT point of view is determining the state and performance of an application or system. It monitors those applications and systems to find problems and unusual behavior. Then we need to find what caused those problems and prevent them from happening again.

Monitoring is also applied in application development and cloud architects where developers use monitoring to associate coding practices and outcomes and architects monitor cloud patterns and models that delivers the most values for the money.

Now knowing what is monitoring we can talk about observability. Observability in sense of IT is how system internal state has a knowledge about its external outputs or in other words observability is about system property. 

These days observability is important part of application delivery and the speed at which they are released. It is very important to implement observability into delivery and  production pipelines so we can have better understanding of the properties of an application.

There are many tools and products that are used towards observability. Some of those tools for example can determine the performance of an application and the services that the application is delivering.
 
Observability also can be implemented to watch all components of a certain application like mobile and web front end and infrastructure. This gives better understanding and more information on how web and mobile apps are used. 

The last part of the article is about the human factor which means if observability tools are not applied in the way they are designed to work those tools will be in no benefit to the people who are using them. 
To avoid this happening, people who are using observability tools should be trained well so they can make their systems observable or even implement observability training when hiring new people.

### 12 factor app

The article is about the twelve factor app methodology for building software as service apps (SaaS). Such apps use declarative format to enable automation, lower cost and minimize time. 

SaaS apps can be deployed on cloud platforms avoiding the need for servers and their administration. They can be scaled up very fast without making big changes on development practices, architecture and tools. 

The first factor of the list is codebase which talks about version control systems and app deployment. Codebase consist of single or many code repositories in centralized or decentralized version control systems like Git or Subversion. 

Every app can have only one codebase and multiple apps cannot share the same code because it violates twelve factor methodology. At the same time we can have multiple codebases which is distributed system in which system every component is app. 

The second factor that the article talks about is dependencies. All dependencies use dependency declaration manifest to be declared and dependency isolation for execution. This two specifications are used in development and production. Regardless of the programming tools and language dependency declaration and isolation have to be used together which is beneficial for development and production.

Config is the third factor from the list and it differs between stages, production and developer environment. Sometime config is stored as constant in code which violates the twelve factor methodology and it needs to be separated from the code. Config is usually stored in environmental variables which are easy to deploy and change without affecting any code.

Backing services is a service that app uses over a network for its operations. This include databases, messaging and caching system. Backing services are treated as resources. For example databases, if you have one instance of the database it is treated as one resources, two databases are two resources. These databases are treated as attached storage and it can be deployed and replaced very easy.

Built, release and run are the next factor and the twelve factor app strictly separates them. Built is the process of converting the repository code into executable package. Release is the process of combining the executable package and config and making it available for execution in execution environment. Run is the process of running the app in the execution environment.

The sixth factor is processes, which executes the app in the executable environment like one or more processes. Processes are stateless and they do not share any backing services like database. 

The next factor is port binding where services The document is about HashiCorp community and the rules that every member of the community must follow. The document gives general overview of the community, talks about members behavior, how to handle incidents, disciplinary actions and how to appeal those actions if a person is punished.

We need this document because we need to have clear set of rules what is allowed, what is not allowed and what are the consequences when the rules are violated and the actions taken. Since the community consists of many people from different backgrounds and levels of knowledge that diversity can cause challenges and  this is where the community rules come into play. The document also teaches us to be respectful, professional, friendly and patient all the time with everyone no matter what kind of situation arises.

My role in the community is to collaborate with every member of the community to get better understanding of HashiCorp tools and vision and apply those understandings to HashiCorp customers and corporate clients. My role will also tech me to be professional who is more polite, respectful, patient and use the right tools to solve complex issues.  

The ability to adapt is critical to innovation. are exported through port binding and web app export HTTP as service by binding to a port. Almost any server software can be run through port binding.

Concurrency is scaling out using processes factor. When we run a computer program we are running one or more processes. For example PHP process run as child process of Apache. The process model is beneficial when we need to scale out. 

The ninth factor is disposability which means that processes can be started or stopped at any moment. This allows for fast scaling, deployment of code and config changes. Also processes should have short start up time for better scaling. They should also be robust against any dying caused by hardware failure. 

The tenth factor is dev/prod parity which means that development and production should work as close as possible allowing smooth continuous deployment. This factor suggest that the time between deployments should be reduced to hours instead of weeks, the people who write the code and the people who deploys it should be tested together and resolve any issues together and finally development and production environments should be as similar as possible. 

The method suggest that development and production should not be using different backing services  because if the code is tested on one backing service in development may not work in production if they are using different backing service. 

The next factor is logs, which are used to keep track of an app performance. When an app is running it generate logs which are stored in text format and it shows events about the running app in a timely manner.
The last factor of the list is admin processes. These processes should be run and tested in exact same environment as the regular processes. For example when running database migration, console or one time scripts, admin processes are run to perform maintenance tasks for an app. Admin processes are also run against an app release using the same repository as any regular process runs against that release.

-----------------------------------------------------------------------------------------------------------
### Cloud-computing-is-now-a-complex-beast

The article is about how cloud computing evolved over the years and what are the new challenges that organizations are facing. 
One of the biggest advantage
s when cloud computing arrived was its simplicity. As time goes by the cloud became more complex and challenging for many organizations.

In recent survey of 46 CIOs, 32% are planing to use multiple vendors for creating private cloud and 27% are planing to create hybrid cloud. This shows that merging in house data centers with cloud services creates more complexity which results in higher IT spending. 

To be able to solve some of this complex issues business and IT leaders need to come together and work on a strategy how to reduce complexity and recognize the necessity of partnership between organization units. 
Perfect example of complexity is when an organization is using multiple cloud vendors and also has private infrastructure. Such organization needs to look on all of those infrastructures as a centralize group of infrastructures instead of looking on them as one by one, this way the organization can use  a similar tool to manage all those infrastructures as one. 

Organizations also need to establish a clear business and IT strategies on what is the goal of adopting the cloud, why do we need the cloud and how are we going to implement and manage the cloud infrastructure.

---------------------------------------------------------------------------------------------------------
### Crossing the River by Feeling the Stones - Simon Wardley

The author of the video Crossing the River by Feeling the Stones talks about when a person or company is exploring a new field/idea without having any prior experience or knowledge about the field/idea. In cases like this we do not know if the direction we are taking is right or wrong and we do know where it will lead us to. It is like crossing a river for first time and you do not know how deep it is and what is on the bottom of the river.

For example if a company wants to adopt new IT practices and policies they should have a clear strategy how to adopt those new IT practices and policies. They should also be aware of the new trends, techniques and technologies in the market and take the right approach how to implement new IT practices and policies.

Companies need to constantly evolve to stay competitive in the market they are operating in. They need to have direction where they are going and where they want to be in couple of years. They need to set up a time frame to accomplish their strategic goals and what methods to use for accomplishing those goals. 

The author also talks about situational awareness and how it applies to technology. Companies need to identify their strengths, opportunities, weaknesses and threads so they can learn patterns of change and be able to accomplish their goals. 

------------------------------------------------------------------------------------------------------------
### Complexity Bias: Why we prefer complicated to simple 

The author of the article talks about complexity bias, why people prefer complexity over simplicity and how to understand complexity bias. 

To be able to understand complexity bias the author suggest that a person needs to be familiar with three terms that are associated with it complexity, simplicity and chaos.                             

Cambridge dictionary defines complexity as "the state of having many parts and being difficult to understand and find an answer to." Simplicity is "something that is easy to understand or do." Chaos is "state of total confusion with no order."

People usually have the tendency to face complex problems than simple ones, meaning that they tend to turn simple tasks/questions/problems into complex ones. Usually this happens because of the way a person thinks. If a person thinks something is hard and complex but at the same time it is not, then that something becomes hard and complex because we already told our mind to see it as hard and complex. The whole point is that it all depends on your attitude and approach towards the problem or task.

The author suggest that very often when a person understands the basics of a particular task, it will get most of the task done just by understanding those basics. 
 
Another good point that the author makes is that when people face randomness they see it as complexity. This is because psychologists discovered that people prefer middle level of complexity. They do not like too simple things because it makes them bored and at the same time they do not like too complex things because it makes them confused.

The best level of complexity according to the psychologists is a moving/flexible level of complexity. This means that the more familiar a person becomes with certain subject the more complexity that person prefers from the subject.

The author also talks about how politicians mix complexity and language so they can sound smarter and purposefully confuse people.  For example politicians use technical and complex terms when they can use simpler ones so their audience do not question them for fear of looking stupid. Complexity bias is a serious issue in politics which is used to prevent people from criticizing politicians and keep them accountable for their mistakes.  

The last part of the article is about how to overcome complexity bias. The author suggest that the most effective way to do that is to use Occam's razor which is a problem solving principle used to eliminate unlikely options in given situation. Occam's razor suggest that the simplest solution is usually the correct one.

--------------------------------------------------------------------------------------------------------------
### The Rule of Seven

The article Rule of Seven is about an old marketing concept, which states that potential buyers should see or hear the marketing message at least seven times before they buy it. The important thing in this rule is not the number, but the message. 

People will not buy something from you from the first time because they do not know you and they cannot trust you. That is why it is important to to be repetitive and consistent when sending your message to potential buyers. 

These days we live in a world with a lot of information that is coming in our way and very often we get overloaded with that information. To be able to pass your marketing message these days you need to come up with some special strategies and repeat your marketing message until you get the attention of your potential buyers.

Sometime customers may not need the product you are selling them so you need to keep your marketing message visible and available to them all the time. Another time the price might be too high so you will need to convince your customers that the price is right and show them a value in your product. Also the more people hear about your product the more they know you and more likely they will buy your product.
