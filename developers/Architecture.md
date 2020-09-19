As an Agile team, we don't believe in the Big Design Upfront (BDUF) approach, however, in order to be able to 
maintain the system and be consistent with the rest of the application we want to provide a guideline to follow
when making decisions regarding how to architect any piece of code. 

# Principles
We believe that the fact that Venture destinations is a multiplatform application is just a detail. We also
believe that the persistence is also a detail. We believe we should focus on the business rules of the application.

We believe that decisions ought to be made when we have all the information, so we want to defer decisions as much
as possible until it is clear as to what is the right decision to make. 

We believe that the best way to maintain an application is preventing the code to rot. That's why we want our
architecture to adhere to the principles of object-oriented design. 

# Clean architecture
We have chosen clean architecture because it meets all the principles listed in the previous point. 
![Clean Architecture diagram](https://herbertograca.files.wordpress.com/2017/04/cleanarchitecturedesign.png?w=1100)

The central point of the architecture is the use case which is implemented as the interactor. This interactor is
a piece of functionality in the application such as register user or create experience. The interactor captures 
the application specific business rules. Those are the rules that govern a particular action and they are true for
the system that interactor belongs to. For application independent business rules we use the entities. Those are 
rules that are valid independent of the system the rule is used. For example, a credit card number validity will
be a rule that is true for the system as a whole. 

The interactor is a class that extends an input boundary and uses an output boundary. We want to create a hard
architectural boundary with the UI. The UI is a plug in to the interactor. We want to be able to change them
independently. The UI will have some kind of controller class which will trigger the use cases and a presenter
which will transform the response given by the use case so that it can be printed in the UI (whatever that is).
The view is just a tiny class that receives stuff from the presenter and updates the UI in accordance to the 
response.

An interactor also uses entity gateways. Those represents a weak architectural boundary with the persistence
mechanism. The implementation of the entity gateways take stuff from different performance mechanisms such as
in memory, flat files or database and turns them into entities the use case can use. The entity gateways will
also do the reverse, which is turning an entity into a record in a database, a line in a flat file or put the
entity in memory.
