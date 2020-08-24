We believe that the best way to carry out the development of a big software project is by following an Agile
methodology. We embrace the technical practices that came from the XP movement and we choose Kanban as our 
way to take development forward. 

# What is Kanban?
Kanban is a methodology that focuses on throughput of stories in the system. The idea is that there are a set 
amount of stories in development at a particular time but, at the same time, there are some stories in discovery. 
The idea is to find as much as possible for any particular story before we commit to its completion. 

Each story is represented as an issue. In order to have a proper visibility of stories, we assign a flight level
to the story and the story enters our backlog. These are the different stages a story goes through up to its 
completion. 

- **Backlog** A story in the backlog is a story that has entered the system. At that time, we don't know whether
the story is going to be done or it is going to be discarded. 

- **Input Queue** When a story goes to the input queue, we have already figured out why the story is important for
the overall system. At that point, we have committed to go through the discovery process to figure out what the 
best way to solve the problem is. The queue is here to control the flow of stories through the board and therefore
control the throughput. 

- **Discovery**

    * **What** When a story reaches what what we want to do is to figure out a solution to the problem in the story at
a functional level. Here is where the requirements are agreed upon. Acceptance criteria are turned into Gherkin 
files which are run by the pipeline. 

    * **How** Once we know what to do at a functional level, we figure out how we should make it. This phase is to 
find out what the challenges are in order to develop a piece of software and figure out the architecture to follow.

- **Development**
    * **Development** The code for the story is actually being worked on.

    * **Validation** The code for a particular story has been completed. The story is validated in order to make
    sure the acceptance criteria are met and that it works as expected.

    * **Ready for release** At this point the story has been validated but it is waiting to be released.

- **Released** The story is now available for users to use in any flavour of the application.

- **Discarded** This stage is for stories that has been discarded. We keep a record of those just in case they 
come back again.

