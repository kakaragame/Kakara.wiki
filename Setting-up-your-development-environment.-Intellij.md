# Requirements
1. Java 11 JDK installed
2. Intellij
3. Patience. 
# Creating and setting the project.
1. Create a new project cloning Kakara. 
2. Add a new remote inside the git setting for the original Kakara project. This will allow you to reset your code easily. 
# Setting up the Client [Recommended Way]
# Setting up the Client [Without using `mvn install`]
It is highly recommended you do not do it this way.
1. inside the client module create a new folder called `test`.
2. Create a new Run Configuration.
   1. Go to `Run > Edit Configuration(s)`.
   2. Click the + button at the top left and select Jar Application.
   3. Set `Path to JAR:` to the location of `{...}\Kakara\out\artifacts\kakara.jar` where `{...}` is the directory that your Kakara project is located in.
   4. Set `VM options:` to `-Dkakara.pool.size=2`.
   5. Set `Working directory:` to `{...}\Kakara\client\test`  
   6. Click the `Apply` then `Ok` button. 
   (The figure below represents steps iii-vi).  
   ![Figure showing steps iii through vi](https://i.imgur.com/ojQ6cOd.png)
3. Create a new Build Artifact.
   1. Do `Ctrl + Alt + Shift + S` or `File > Project Structure`
   2. Go to the `Artifacts` in the Project Settings.
   3. Click the + button and create a new artifact from `Jar > From module with dependencies`.
   4. Select the `Module` to be `kakara`.
   5. Select the main class to be `org.kakara.client.Main`.  
   ![An image showing what the Create JAR from Modules window is suppose to display](https://i.imgur.com/WkZLFBo.png)
   7. Hit ok.
   8. Click and drag the `client` section from the Available Elements to the other column (see example gif.)
   ![Showing step 8](https://i.imgur.com/2QSlwll.gif)
   9. Click `Apply` and `Ok`.
   10. Reopen the Run Configuration from step 2 (`Run > Edit Configuration(s)`).
   11. Click the + button under the `Before launch: Maven Goal, Build Artifacts, Activate tool window` and select `Build Artifacts`.
   12. Click the `kakara:jar` artifact then ok.
4. inside the test folder you will need to create the following. 
   1. Another folder called `test`
      1. Inside that folder create a file named `test.properties` (`test.properties` is an empty file).
      2. and a folder called mods. Install any mods you want to use during testing.  
![Image showcasing the the folder layout specified in step 3.](https://i.imgur.com/Kyj6WaG.png) 
# Setting Up the Server
//TODO Server has not been started yet.