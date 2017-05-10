## Repository overview
The Cherry-project GitHub is made up of the following sub-projects :
* **cherryApp**
<br/>Android app to be used with Cherry
* **controller**
<br/>Orchestrator that drive the robot
* **robot**
<br/>Embed code in the robot
* **website**
<br/>Website part of the Cherry project
* **wiki**
<br/>Doc and HowTo's

## Teams overview
Three teams currently contribute to the Cherry project :
* **PRIMA**
<br/>The **product owner**. In charge of validating the new features.
* **SOGETI**
<br/>**Development team** working on the **website**, the **controller** and the **robot** sub-projects
* **EINSERB**
<br/>**Development team** working on the **cherryApp**, the **controller** and the **robot** sub-projects

## Workinhg method

### _Initial task_
* Both development teams must gather and merge their code for the **controller** and the **robot** sub-projects

### _Init local repository_
* Both development teams should fork the **controller** and the **robot** sub-projects into one repository
<br/>This repository will act as a team-specific _master_

### Daily work
* Both development teams work on their forked sub-projects (branch, pull, commit push, merge, _etc._) ;
* Developing a new feature often means creating a new branch ;
* Once development and tests are done, one should merge their work on the forked sub-projects.

### Merging
* The sprint review is the time for the product owner to validate the added features ;
* The team that developed the validated feature must do a push request toward the Cherry-project GitHub ; 
* The PRIMA team will accept the push request ;
* The team that did the push request must assist the PRIMA team in case merging generate conflicts.