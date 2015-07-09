# Navigating Issues (and Understanding Agile a little)

- _**Milestones**_ are big-picture **must delivers** that should be tagged  with a completion date. Because software, like most projects (perhaps more so) are unpredictable, the completion date serves as a *guiding principle* that is malleable instead of being super final.
- Here, we split Milestones up, 1 for User Stories and another for Tasks (will be explained below).
<br/>
<br/>
<br/>
- _**User Stories**_ are components that are needed to be delivered in order to deliver on the Milestone. It is in the form of "As a [someone], I want/need to [do something]".
- We define expectations in User Stories such as UX, data model, implementation strategy etc.
- Each User Story should contain one or more Tasks (or Dev Tasks).
- During the course of development, it is natural to receive feedback and iterate on the expectations in the User Stories, adding more Tasks as required.
<br/>
<br/>
<br/>
- _**Tasks (or Dev Tasks)**_ are atomic, well-defined programming tasks that a developer should perform to complete a User Story. A Task should contain one or more Commits.
- A Task should describe the implementation of a certain thing.
- An example task would be "Implement a delete dialog"
<br/>
<br/>
<br/>
- _**Commits**_ are a collection of code that has a single, well-defined purpose.
- Each commit should have a good commit message describing the "why", and in more complicated case, the "how".
- An example commit to a task of "Implement a delete dialog" could be "Hook up delete operation to controller". Another commit to the same task could be "Create delete dialog UI".
<br/>
<br/>
<br/>
- _**Estimates**_
- Estimates of User Stories and Tasks are in the unit of **Person Days (PD)**, each Person Day translates to **5 hours**. This assumes that the person is fully concentrated on the task and is not doing anything else.
- The lowest estimate is **0.5 PD**. (Half day work)
- The reason we use blocks of time instead of directly estimating the number of hours is because software is notoriously difficult to estimate. Working with blocks gives us a better idea of the *relative complexity* of each task instead of focusing too much on fine-grained estimates.
- Usually User Stories are estimated in *Person Weeks (PW)* instead of Person Days, but I think our project should be small enough to use Person Days for now. We can modify our strategy later on if needed.
<br/>
<br/>
<br/>
This is a brief introduction of the *project management strategy* we will use for this project. This is by no means an exhaustive list, but should be enough to get people started.
