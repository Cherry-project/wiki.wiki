# Server
The Controller is a Java application using a Tomcat server encapsulated in Spring Boot Application using Gradle for dependencies.

## Installation

### Eclipse or Spring (under windows or linux)[Download page](https://www.eclipse.org/downloads/)
- install eclipse neon or STS (Spring Tool Suite)
- go to help/markeplace & install Buildship Gradle then Restart Eclipse
- go to help/markeplace & Spring IDE then Restart Eclipse (if eclipse neon installed)
- go to Window/Perspective/Open Perspective/Other.../Spring then click OK
- Open the server/ folder into eclipse
- Or Follow Usage to import the project (development environment)

### Gradle (in commande line under linux)
- install gradle 3.4.1 : (Not by apt-get)
    1. curl -s "https://get.sdkman.io" | bash
    2. sudo apt install unzip
    3. source "$HOME/.sdkman/bin/sdkman-init.sh"
    4. sdk install gradle 3.4.1
Done !

## Usage 

### Eclipse or Spring (under windows or linux)
Equivalent of gradle build :
- File / import / Gradle / Existing Gradle Project / Next / Add root directory server / Finish
- To build a new version in build.gradle change 
```
jar {
    baseName = 'cherry-rest-service'
    version =  '0.1.2'
}
```
- And in Window / Show View / Gradle / Gradle Tasks
- In Gradle Task View / server / build / right click on build / Run Gralde Tasks
- And the new version is in build/libs

To run the project : 
- right click on project 
- run as java application 
- choose Cherry.application(NOT tomcat !)

Or with shortcut :
- Select the root folder of the project
- Ctrl + Alt + X 
- Just release on the right bottom you will see a list of options
- Then type C
- Choose Cherry Application

Be careful to stop the server to avoid address already in use
Done !!

### Run in command prompt under windows without Eclipse or STS
- Install bash for windows 10 [Tutorial page](http://www.windowsfun.fr/tutoriel/2016/04/10931_tuto-windows-10-comment-installer-linux-bash)
- cd to server/
- java -jar build/libs/cherry-rest-service-X.X.X.jar

### Gradle (Creating a runnable jar then running it)(under linux)

- cd to server/
- gradle clean
- gradle build
- java -jar build/libs/cherry-rest-service-X.X.X.jar
- Ctrl+C to stop
Done 

- Open your favorite web browser ( not Internet Explorer plz... )
- go to localhost:8080

That's it !!

## What we add

### The apphandlers package

- Get the list of primitives

- Start a primitive

- Start a list of primitive to execute one by one

- Start a list of speak primitives to execute one by one

- Possibility for the app to forbid others to make a request on the chosen robot

- Stop the current running primitive

### Possibility to deploy the server over internet 

- Robots can be connected to the controller via SSH port forwarding

- Double tunnel communication between the server and the robots using ssh -R and ssh -L

### END POINTS

COMMING SOON !!! 

# Swagger JSON
This is a swagger JSON built by the [swagger-codegen](https://github.com/swagger-api/swagger-codegen) project.

## View the yaml file 
- https://app.swaggerhub.com/api/mlollo/Request-Poppy-Primitive/1.0.1
## Step Swaggerhub
1. https://app.swaggerhub.com
2. Sign in with github
3. Start a new API yaml or json
4. Change the default value like the url of the serveur
5. The resulted document is implemented on the right online
6. You can send a REST Request with this document directly and retrieve the serveur response



















# MERGE review
This is a document where every components was reviewed

## Package Cherry
Files are the same

## Package Cherry.apphandlers.web
Files are the same

## Package Cherry.chatterbot.service
Files are the same

## Package Cherry.chatterbot.web
Files are the same

## Package Cherry.crmhandlers.web
Files are the same

## Package Cherry.crmhandlers.service
Files are the same

## Package Cherry.gamehandlers.web
Files are the same

## Package Cherry.gamehandlers.web
Files are the same

## Package Cherry.robothandlers.service
Files diff

### HttpConnection.java

#### Components Added

##### sendGetCode(String url) :

- Fork of existing methods : sendGet(String url)

- Same as sendGet but return response code http

- Use in Components added like startBehaviorPrimitive in LaunchPrimitive.java

##### sendPostJson(String url,JSONObject json) :

- Fork of existing methods : sendPost(String url,String urlParameters)

- Same as sendPost but take JSONObject argument and send a Json response

- Use in Components added like startSpeakPrimitive in LaunchPrimitive.java

### LaunchPrimitive.java

#### Components Added

##### startBehaviorPrimitive(String behavior, String url) :

- Fork of existing methods : startBehaviorPrimitive(String behavior)

- Method to start "behave" primitives with a robot targeted

- Use in Components like appBehave in AppController.java

- Use in Components like behaveFinished in RobotController.java

##### stopPrimitive(String behavior, String url) :

- Fork of existing methods : stopPrimitive(String behavior)

- Method to stop "behave" primitives with a robot targeted

- Not use but intended to be used in AppController.java

##### startSpeakPrimitive(String txt, String url) :

- Fork of existing methods startBehaviorPrimitive(String behavior, String url)

- Method to start "speak" primitive with a robot targeted

- Use in Components like appSpeech in AppController.java

- Use in Components like speakFinished in RobotController.java

##### getPrimitiveList(String url) :

- Fork of existing methods : getRunningPrimitiveList()

- Method get all primitives not only running ones with a robot targeted

- Use in Components like appPrimitives in AppController.java

### Robot.java

#### Components Added

##### isTaken

- Fork of existing components : isMoving

- Method that is true if a CherryApp is using the robot

- Use in Components like appIsTaken in AppController.java

##### primList

- Method that store a String List of primitives to execute

- Use in Components like appChore in AppController.java

##### speechList

- Method that store a String List of phrases to execute

- Use in Components like appSpeech in AppController.java

##### toString

## Package Cherry.robothandlers.web
Files diff

### RobotController.java

#### Components Modified

##### speakFinished :

##### behaveFinished :

#### Components Added

##### robotTaken :

- set the isTaken to true in Robot.java

##### robotRelease :

- set the isTaken to false in Robot.java

### SetupController.java

#### Components Added

##### getRobot(String name) :

- Go throw the list of robot (robotList Component) to find the good one
