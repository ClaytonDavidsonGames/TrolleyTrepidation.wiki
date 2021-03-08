# Project work and contributions
The following page shows and describes all of the work that I have put into our project each week. 

## Week 1
### Planning
I spent most of this week helping plan the initial concept of our game Trolley Trepidation. We went over our main ideas for the game and added them to the following design document.
"Link to design page in wiki"
We discussed the sort of gameplay we wanted in the game. Our main idea was that the player would be able to move around the map, collecting and returning trolleys for the supermarket. To make the game a fun experience for the player, we decided to add a drifting mechanic to the trolleys allowing the player to slide around the carpark. The player will also have to deal with problematic events as well as managing the trolley collection.
After spending time planning our initial idea, I spent some time setting up our project repository. At this point we had no name for our game. Blake suggested trolley panic, which I then improved to Trolley Trepidation. During my progress through Unity tutorials we found a [Project Design Document](Files/ProjectDesignTrolleyTrepidation.docx "Project Design for Trolley Trepidation") and decided to use that as well to help us plan.
### Tutorials
To become familiar with Unity, the game engine we will use for the project, I spent a lot of time this week doing Unity tutorials. I have been working my way through the Unit tutorials from Unity's website, teaching myself the fundamentals of Unity game development in preparation for next week.
### Asset Creation
Later on in the week I started designing our main character. After some initial designs of the player's head we decided not to make a human player but to have a robot player instead. I spent the rest of the day modelling the head of our player using blender.
<br><br>
[[/Images/ClaytonDavidson/Week1/RobotHeadFront.png|Front of robot head|height = 300px]]
[[/Images/ClaytonDavidson/Week1/RobotHeadBack.png|Back of robot head|height = 300px]]
### Issues
Over this week I did not encounter any problems that inhibited my progress.
### Next Week
Over the next week I want to finish the model of the player, and learn how to animate skeletal meshes in blender so I can create his animations. My goal for next week is to complete the player asset. I also want to have completed the tutorials I am working on and start helping my teammate work on the implementation of the trolley/player vehicle system. I will also help plan each individual part of the game helping to break down our project into smaller more manageable problems.
## Week 2
### Asset Creation
After finishing the player model last week, I started this week by adding materials to our robot model. I played around with glowing materials and did a test import into Unity to see how the model would look. The first set of materials that I created were far too dark after seeing them in Unity. I decided to make them lighter, and after reimporting I was happy with how the model looked.
<br><br>
[[/Images/ClaytonDavidson/Week2/MaterialsAdded.png|Robot with materials|height = 300px]]
[[/Images/ClaytonDavidson/Week2/UnityImport.png|Robot in Unity|height = 300px]]
### Study Via Experimentation
I spent a good amount of time reading over the wheel <a href="https://docs.unity3d.com/Manual/class-WheelCollider.html">Collider Docs</a> that Unity has. I needed to learn about the wheel collider so that I can use it for the player's wheels, the car wheels, and the trolley wheels. A large amount of our functionality relies on the wheel collider. After looking at the docs I decided to experiment with the wheel collider by following a <a href="https://docs.unity3d.com/Manual/WheelColliderTutorial.html">Tutorial</a> on the Unity docs website. The tutorial explained how to set up a rig for a four wheeled vehicle. It also described how to assign a mesh to each wheel.
<br><br>
[[/Images/ClaytonDavidson/Week2/WheelColliderTutorialProject.png|Wheel collider tutorial project|height = 400px]]
<br><br>
After successfully configuring vehicle with four wheel colliders, I went back to the docs and learnt about the friction physics that are a part of this component. Below is a diagram showing the build up of force on the tires of the vehicle until it reaches the extremum and loses traction. The asymptote is the amount of force provided by the tires after losing traction.
<br><br>
[[/Images/ClaytonDavidson/Week2/WheelFrictionCurve.png|Wheel friction curve|height = 200px]]
<br><br>
By using this to get my head around the settings in the Unity editor, I started playing with the friction values to get a vehicle that drifted. After a while I found out you could vary the physics of the drift by having different values on the front wheel compared to the back wheels. Using the following settings, I was able to create a reasonably believable drifting mechanic.
<br><br>
[[/Images/ClaytonDavidson/Week2/FrontWheelCollider.png|Front wheel settings|width = 300px]]
[[/Images/ClaytonDavidson/Week2/RearWheelCollider.png|Rear wheel settings|width = 300px]]
<br><br>
The result of these settings was a car where the rear wheels would swing around the corner as the front wheels pulled forward. Less traction on the rear and more on the front.
<br><br>
[[/Images/ClaytonDavidson/Week2/DriftingDemo.png|Car drifting around a cube|height = 400px]]
### Asset Cleanup
I spent some time today cleaning up the blender model for our player. I hadn't renamed a large amount of the meshes, or set them as children in the hierarchy. Having tidy naming conventions in our assets is crucial for our development of the project, but even more so for the future development of our project.
<br><br>
[[/Images/ClaytonDavidson/Week2/Hierarchy.png|Blender hierarchy|width = 300px]]
### Plan Cleanup
I also spent some time cleaning up the document that has our ideas and planning in it. At its current state it was just non coherent words and thoughts, which was a great way of quickly capturing our ideas and concepts, but would have been a nightmare later on. I turned it into a readable and professional plan that explained our ideas and some of the work we will be doing towards the project over the next couple of weeks. Some of it can be seen below, but the full plan is available in the documents section of our wiki (Project Plan and Ideas).
<br><br>
[[/Images/ClaytonDavidson/Week2/CleanPlan.png|Cleaned up plan document|height = 500px]]
### More Asset Fixes
I went back to our robot player realizing that I still haven't set the appropriate scale of our robot. The robot is currently 8m tall but it should realistically be ~2m tall. This is import for two reasons, physics in unity using realistic sizes, and modeling other assets without a uniform scale across the game. The difference in scale can be seen below. Left to right (8m, 2m, 1.77m) (Original, Current, Human average).
<br><br>
[[/Images/ClaytonDavidson/Week2/RobotScale.png|Robot size comparison|height = 400px]]
<br><br>
I also moved the origin to the robot's feet realizing that this would make spawning assets into the world easier knowing the location of the base of all assets. 
### Wiki
I decided to put some time into our wiki. A large part of this project is maintainability. Looking ahead to the possibility of new management of this project, I want to put myself in their shoes. I would want comprehensive planning, documentation, workflows, coding practices, commenting, directory structure and file management setup, so that I could just dive in. Today I have added code guidelines to keep the code consistent and project workflows for blender so that asset creation is consistent and every asset is named something meaningful.
<br><br>
[[/Images/ClaytonDavidson/Week2/CodeGuidelines.png|Our coding conventions|width = 420px]]
[[/Images/ClaytonDavidson/Week2/ProjectWorkflows.png|Our project workflows|width = 420px]]
### Issues
The only issue that I encountered this week was that I didn't know how to animate or rig our character. This prevented me from making any progress on animation this week.
### Next Week
Next week I will commit to learning how to rig my character with an inverse kinematic skeleton. After rigging I will also learn how to animate our character and have him completely animated, and setup, ready for import into Unity by the end of the week.