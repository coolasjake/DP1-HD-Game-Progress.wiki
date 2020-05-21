Sources:
* Haughey, D 2019, ‘MoSCoW Method’, ProjectSmart, viewed 21/5/2020, https://www.projectsmart.co.uk/moscow-method.php
* Grant, M 2019, Gant Chart Definition, Investopedia, viewed 21/5/2020, < https://www.investopedia.com/terms/g/gantt-chart.asp>
* ‘Sprint Backlog’, in Scrum 2020, What is a Sprint Backlog?, Scrum.org, viewed 21/05/2020, https://scrumorg-website-prod.s3.amazonaws.com/drupal/inline-images/2017-03/SprintBacklog_0.png
* ‘Moscow Prioritisation Categories’ in Product Plan 2020, What is MoSCow Prioritization? | Overview of the MoSCow Method, viewed 21/05/2020, https://www.productplan.com/uploads/2019/01/MoSCoW-Prioritization-1024x536.png
*  AWS, 2020, What is Continuous Integration?, Amazon Web Services, viewed 20/5/2020, https://aws.amazon.com/devops/continuous-integration/
* AgileAcademyAus 2011, Agile in Practice: Continuous Integration, April 28th, <https://www.youtube.com/watch?v=RcTFpNlkiUs>.


Team work and project management can be a negative and derailing experience. With proper research and the use of the correct management techniques, this can not only be avoided but the project can then be encouraged to reach new heights. This page briefly outlines the techniques used by the team throughout the project, and how useful it was. 

## MoSCow & Product Backlog 
![MoSCoW](https://user-images.githubusercontent.com/61999686/82567965-77418f00-9bc1-11ea-8a3c-ecc2d795dbb9.png)

According to Haughey (2020) MoSCoW is an acronym for the following:
* M - Must have this requirement to meet the business needs
* S - Should have this requirement if possible, but project success does not rely on it
* C - Could have this requirement if it does not affect anything else on the project
* W - Would like to have this requirement later, but delivery won't be this time

With the two lower case ‘o’s added to make the world pronounceable, this helps group members assess the priority of the tasks that make up a product backlog or iteration. 

Product backlogs are a way of representing tasks associated with a project in an organized, hierarchical list. Product backlogs may seem simple however they are highly effective way for group members to quickly refer to a visual queue to quickly see which tasks are of the highest priority as well as which tasks have been completed or are still yet to have been finished. 
![Sprint BackLog Example](https://user-images.githubusercontent.com/61999686/82568041-917b6d00-9bc1-11ea-9c7c-4f83c918d92f.png)

We implemented product backlogs heavily throughout our project using a tool called Trello. Trello allowed us to quickly create and edit backlogs on the fly with easy drag and drop in browser functionality and customizable tasks and subtasks.
Please refer to our [Trello Board](https://trello.com/invite/b/DkLbf8x9/302bd8883d6de298b59c97e0322a6d27/wiki-documentation). More information on backlogs and MoSCoW can be found [here](https://drive.google.com/open?id=1LSHUqt7SbLYxid894Se2JaD1TksMTqtk).

![Trello Board](https://user-images.githubusercontent.com/61999686/82568098-a7892d80-9bc1-11ea-8864-d9c6eb537185.png)
## Documentation 
Whilst at first the concept of documentation seemed like a hassle and consuming more time than it was worth for a project that had not yet defined a clear vision – as the project and product progressed the documentation became increasingly useful and important. Due to the added complexity of the later iterations it was made clear to the members of the group why documentation can be so important when trying to understand other members contributions and changes on a collaborative project. 

Our wiki also gave us a quick way for members to refer to the methodologies being used within the project as all of us are University students who were implementing many of these for the first time into our work.
Nearing the end of the project we had established a thorough documentation library on the teams GitHub repository with 31 pages created and added to at the time of writing this document in Week 10.

## Iterative Process & Retrospective
The Iteration Process is an agile methodology involving breaking down a greater software project into small steps or increments over time. This allows teams to break down larger projects into smaller related components to avoid being overwhelmed as well as providing a tight-knit structure to what features should be implemented with each iteration. 
Each iteration also allows for an iteration retrospective where team members meet and discuss what worked well within the last iteration versus what did not work well so that they can make changes to improve the environment for the next iteration. 

Using the iteration process and iteration retrospectives was highly effective for our project as we did not have a fully defined end product in mind and using iterations with features such as “create player movement” & “create player inventory” for our first iteration allowed us time to complete features we would need regardless whilst also forming our ideas and features for later iterations. 

Iteration retrospectives allowed us to also take a step back and look at what worked and didn’t whilst we were not in the midst of an iteration and our judgement and perception were not clouded by stress and needing to finish certain tasks on time. The final Iteration Process & Retrospective can be found [here](https://github.com/coolasjake/DP1-HD-Game-Progress/wiki/Project-and-Process-Reflection).
## The Unified Process
The overall project progression can be best described by [The Unified Process](https://github.com/coolasjake/DP1-HD-Game-Progress/wiki/The-Unified-Process). Although the team was require to adjust the technique to better suit the project requirements, we more or less adhered to the spirit of the linked technique. 

## Test Driven Development
 The team tried to use [Test Driven Development](https://github.com/coolasjake/DP1-HD-Game-Progress/wiki/Test-Driven-Development) where ever possible. We found that it definitely made for more secure code and ensured quality of the product. This has been further discussed [here](https://github.com/coolasjake/DP1-HD-Game-Progress/wiki/Test-Driven-Development).

## Continuous integration 
Closely supported by TDD, the team also heavily used [Continuous Integration](https://github.com/coolasjake/DP1-HD-Game-Progress/wiki/Continuous-Integration) to propel the project forward. Whilst we were not able to directly unit test in the traditional sense for our game due to the nature of constantly changing physics, events and player inputs we did make sure to play test and manually test the objects created within the program. One particular tool we made use of was Debub.log() which allowed us to enter text into the console when a function was called – making it easy for us to see. 

## Scrum Sprint
[Scrum Sprints](https://github.com/coolasjake/DP1-HD-Game-Progress/wiki/Scrum-Sprint), like iterations are phases within a products lifecycle containing small iterations or implementations to a greater whole product. Scrum Sprints are defined by having a set deliverable or goal at the end of them such as an early prototype, a certain level of functionality or a finished product.
We had 3 scrum sprints throughout our product:
## Initial Iteration - Alpha
This sprint revolved around developing the basic features of our game including the following: 
* Player movement (WASD, Mouse Camera)
* A bare environment to walk around on
* Basic folder/file structure
* Invisible walls on edge of island
Which we successfully completed on time with an Alpha Release as the final product.
## Initial Iteration - Beta
The Beta sprint sought to build off the foundations of our alpha and improve the depth of gameplay. This version included the following:
* Player Jump
* Gravity
* Improved Environment
* Interactable Items
* Player Pickup System
This sprint was concluded with the completion of our deliverable product version titled Beta Release.
## Second Iteration
The final sprint was the final and ultimately optional sprint of the project – with the team proud of their work they decided that if they decided it was worthwhile they would implement the following features:
* Sprint
* Inventory System
* Food & Water System
* Player House
* AI
The team followed several more scrum sprint styled management techniques during the second iteration of the project as outline in [Scrum Sprints](https://github.com/coolasjake/DP1-HD-Game-Progress/wiki/Scrum-Sprint) documentation.

## Gantt Charts
Simply put, a Gantt chart is a graphical depiction of a project’s schedule (Grant, 2019). Gantt charts are widely used within project management and are a useful tool for simplifying complex projects for team members. They can take into account deadlines, resources, dependencies & due dates among other things.

Gantt charts within this project were ineffective and somewhat of a waste of time as unlike in the software development industry member of this group have other commitments such as casual jobs, other subjects & assessments and changing schedules which often lead to variable deadlines and progress.
We created 2 Gantt Charts early on in our project, one for the product schedule and one for the project schedule, however the time frames on tasks ended up being inaccurate.
 
As our project also did not have a defined end point and features early on it made it difficult to create a Gantt chart for features and tasks we could not predict, yet the start of the project is probably the most useful time for the Gantt chart to be used so we decided to keep updating the Gantt Chart as the project went. However, we did not end up referring to the Gannt chart much at all – instead, referring to our Trello board. 

A detailed discussion of our Gantt Chart can be found [here](https://github.com/coolasjake/DP1-HD-Game-Progress/wiki/Scheduling).

