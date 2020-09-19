This document details what we expect from something that is considered done. This is how do we define done. 

Done means released. If it is not delivered to the users, we cannot consider it done. But, in order to deliver
it to the users, we need to make sure that the new development has been done properly. From any new development,
this is what we expect. 

# Tests
We expect that the code will come along with tests that proofs the code works as expected. We expect there will
be tests at all levels of the test pyramid. We expect many unit tests covering all the possible cases as well as
integration tests which will test that the wiring of the different parts of the application work together properly.

We aim to maintain a test coverage which is close to 100%. We acknowledge that 100% is an unattainable goal but it
is worth pursuing in order to make sure proper testing is written.

# Pipeline
We expect that the new feature will not break the pipeline. We expect that if someone submits a piece of code that 
breaks the pipeline, a further commit will be done to fix the pipeline. This commit should not alter the acceptance tests 
(since those are addressed in the discovery phase) but it is OK to alter the step definitions (provided that this alteration is not
a hacky way to fix the pipeline). 

# Code quality
We expect any new code to be quality code. We expect that any other developer will be able to easily understand the
newly written code. We expect the code will adhere to our [architecture](https://github.com/venturedestination/Venture/wiki/Architecture)
principles. 
