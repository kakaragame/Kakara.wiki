# Requirements
1. Java 11 JDK installed
2. Intellij
3. Patience. 
# Creating and setting the project. 
1. Create a new project cloning Kakara. 
2. Add a new remote inside the git setting for the original Kakara project. This will allow you to reset your code easily. 
# Setting up the Client 
1. inside the client module create a new folder called test.
2. Create a new Run  Configuration. 
   1. Create a Jar Application inside giving it the path to the jar produced by the mvn clean install client
   2. Add before Launch step to run Maven: clean install
   3. Set the working directory to the test folder.
3. inside the test folder you will need to create the following. 
   1. Another folder called test
      1. Inside that folder create a file named test.properties
      2. and a folder called mods. Install any mods you want to use during testing. 
# Setting Up the Server
//TODO Server has not been started yet.