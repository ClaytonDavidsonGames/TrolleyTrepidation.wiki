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
## Week 3
### Animation
Today I rigged a skeleton armature for our robot player character. After rigging this skeleton, I learnt about inverse kinematic skeletons which allow me to move entire legs and arms using a target point. This makes animation much easier because you don't have to rotate individual bones.
<br><br>
[[/Images/ClaytonDavidson/Week3/InverseKinematicSkeleton.png|Inverse kinematic skeleton|width = 450px]]
<br><br>
After rigging the skeleton I spent the day creating four different animations for our character. The player would start in an idle state where the robot is just standing and shifting its weight slightly. Then the player presses the forward key and the robot pushes off of one foot. After push off the player starts skating on alternating legs. Then if the player lets off the forward key the robot coasts to a stop.
<br><br>
[[/Images/ClaytonDavidson/Week3/IdleAnimation.png|Robot idle|width = 600px]]
[[/Images/ClaytonDavidson/Week3/PushOffAnimation.png|Robot push off|width = 600px]]
[[/Images/ClaytonDavidson/Week3/SkatingAnimation.png|Robot skating|width = 600px]]
[[/Images/ClaytonDavidson/Week3/CoastingAnimation.png|Robot coasting|width = 600px]]
### Project Management
I spent some time today setting up a project and some issues in the repo so that we can show what we are working on currently. This helps us to prevent work overlap and shows that the other person is making progress toward something this week. I also added some branches, like one dedicated specifically to 3D asset creation.
<br><br>
[[/Images/ClaytonDavidson/Week3/GithubProject.png|Github project|width = 700px]]
[[/Images/ClaytonDavidson/Week3/GithubIssues.png|Github issues|width = 600px]]
### Unity Robot Setup
After setting up stuff in the repo, I imported our robot asset into unity. I setup an animation state machine for the robot allowing him to transition between his four animations. 
<br><br>
[[/Images/ClaytonDavidson/Week3/AnimationStateMachine.png|Animation state machine|width = 600px]]
<br><br>
I also gave him wheel colliders so that he can move around the world. I had to give him six wheel colliders to make it work because with two colliders he just falls over. The back colliders are training wheels for balance (frictionless and motionless). The middle colliders are the motors which drive the movement of the robot and the front colliders are steering wheels.
<br><br>
[[/Images/ClaytonDavidson/Week3/WheelColliders.png|Robot with colliders|width = 450px]]
<br><br>
After setting the main things up, I programmed transitions into the animation state machine and incorporated them into the player controller script. This makes it so that the player can only transition between animations if certain conditions are met, mostly whether or not the forward arrow is pressed.
<br><br>
[[/Images/ClaytonDavidson/Week3/Transitions.png|Animation state transitions|width = 600px]]
### Tweaking Lighting
Today I tried to improve the lighting of our game. I figured out how to increase the indirect lighting to make the shadows not so dark. I also learnt that to apply indirect lighting to the dynamic objects in the scene you have to use light probes. I will consider doing this later on when we have a scene set up.
### Changing Robot Physics System
Blake and I decided that the wheel colliders didn't give our game the right feel, and the player was simply to difficult to control. There was also this really annoying jittery movement when the player wasn't moving. I started redoing all of the physics for the robot. I ended up deciding to remove the wheel colliders all together. The player will use regular colliders and have translation applied directly to the rigidbody. This makes movement much smoother and more simple. The new collider layout can be seen below.
<br><br>
[[/Images/ClaytonDavidson/Week3/RobotColliders.png|New collider layout|width = 450px]]
<br><br>
To make the robot accelerate I used the code below. It makes the robot accelerate to max speed, and if the player stops accelerating the robot will eventually coast to a stop with fake friction.
<br><br>
[[/Images/ClaytonDavidson/Week3/RobotSpeedSystem.png|Code for robot movement|width = 500px]]
<br><br>
Because we were no longer using the wheel collider, we had to make the robot loose speed on collisions manually. To do that I made use of the built in collider detection.
<br><br>
[[/Images/ClaytonDavidson/Week3/CollisionsP1.png|Code for collisions|width = 500px]]
[[/Images/ClaytonDavidson/Week3/CollisionsP2.png|Code for collisions|width = 500px]]
<br><br>
The only issue I discovered was if you drove into a wall and stopped moving the player would get stuck in the skating animation. This was caused by a missing transition, because I assumed that the speed lost would be gradual, not instant.
<br><br>
[[/Images/ClaytonDavidson/Week3/Transition.png|New animation state transition|width = 600px]]
### Physics Test
Today I tested the cone asset with the physics that I had programmed to make sure that it works. I was glad to see that the player can interact and knock over cones. After checking this I made some prefabs of completed assets so that their settings won't get lost and so they can be easily recreated.
<br><br>
[[/Images/ClaytonDavidson/Week3/Cones.png|Player knocking over cones|width = 600px]]
### Car Model
I also started and finished the model for the first car to be added into our carpark. It's a low-poly hatchback based on a car that is similar to Blake's car.
<br><br>
[[/Images/ClaytonDavidson/Week3/HatchBackFront.png|Font of hatch back model|width = 450px]]
[[/Images/ClaytonDavidson/Week3/HatchBackRear.png|Back of hatch back model|width = 450px]]
### Issues
This week my main struggle was to get collisions to work without using wheel colliders. I had to figure out how to stop the player accelerating when they have collided with a wall. This was difficult, but after a lot of experimenting I have a solution that I think is the least buggy and most effective. I think that the player will see it as a normal collision system, not a buggy one. Other than that, everything went smoothly.
### Next week
I am going to spend most of next week doing asset creation. If we can create a large bank of assets, then in the following weeks we can bring out lots of features and gameplay essential systems. This will be much faster than alternating modelling/programming daily. Hopefully by the end of the week I will have made most of the carpark, cars, and people.
## Week 4
### Asset Creation
Today I was modelling another asset for our game. So I spent the time creating another car for our carpark.
<br><br>
[[/Images/ClaytonDavidson/Week4/CoupeFront.png|Font of coupe back model|width = 450px]]
[[/Images/ClaytonDavidson/Week4/CoupeRear.png|Back of coupe back model|width = 450px]]
### Research
We discussed what we wanted to achieve next as a group and decided that we wanted to prioritize functionality over asset creation. I spent a large amount of this time researching how unity handles 3D path finding so that I can give our car models the ability to navigate the carpark. 
<br><br>
[[/Images/ClaytonDavidson/Week4/NavMesh.png|Nav mesh documentation in unity docs|width = 550px]]
### Asset Creation
After looking at the documentation for nav meshes, I made a basic car park so I can start trialing path finding with the cars.
<br><br>
[[/Images/ClaytonDavidson/Week4/Carpark.png|Carpark model|width = 450px]]
### Improvements
I spent some time today improving aspects of our game. I recreated the collisions for our player so that they are smooth and are no longer buggy. By doing this our character can now go up steps or lips on the ground like the curb or footpath. This will be important later on. I also tried to make the trolley collection system work better than it currently is. I managed to make some improvements.
<br><br>
[[/Images/ClaytonDavidson/Week4/SimplifiedCollisions.png|Capsule collision system|width = 450px]]
[[/Images/ClaytonDavidson/Week4/TrolleyCollection.png|Trolley collection system|width = 450px]]
### Issues
When modelling the second car, I accidentally made it have a noticeable amount more polygons than the other car. I fixed this quite easily by using the limited dissolve tool in blender.
### Next Week
Next week I want to have a basic path finding system completed. That will be my main focus for the week.
## Week 5
### Path Finding
This week I spent all of my project time working on and learning about Unity path finding. I learnt about the main navigation system and also about the more recent component based navigation system where you can implement navigation on game objects using script based components. I made all of the obstacles into children of the carpark mesh so that I could generate the navigation mesh on the carpark.
<br><br>
[[/Images/ClaytonDavidson/Week5/NavMesh.png|Navigation Surface Mesh|width = 900px]]
<br><br>
After baking the NavMesh, I created a NavAgent to navigate the mesh. This tells the car where it can and can't fit on the nav mesh based on it's size and rules.
<br><br>
[[/Images/ClaytonDavidson/Week5/NavAgent.png|Navigation Agent Car|width = 500px]]
<br><br>
Now that I have a NavMesh and NavAgent, I created a target location for the NavAgent to reach, using a sphere to represent its location. What I will end up doing is creating nodes throughout the carpark for the car to navigate to. This will increase the precision of the car movement and make it move to multiple locations instead of trying to go straight to the end destination.
<br><br>
[[/Images/ClaytonDavidson/Week5/Navigation.png|Car Navigation to Sphere Target|width = 900px]]
<br><br>
### Issues
There is one major issue that has come up. None of our blender models have imported correctly into unity. They all have ridiculous amounts of scaling. If at any point we need to scale things programmatically this will be a serious issue. Another issue is Unity's defaults for components added are based on the Unity scale. Say you have a collision box and the Unity scale is 100x, The default shape could be perfect but it's going to be 100x to big in every direction. I figured out how to stop this from happening by setting the apply scalings option to FBX All. I'm going to have to go through and re-export all of the models to fix their scale.
### Next Week
Next week I am going to use what I have created as a part of a more complicated navigation system. I will place nodes in the carpark and the cars will traverse the nodes by targeting the closest node. My goal is to create a believable car movement that doesn't look like the cars are sliding around.
## Week 6
### Asset Creation
Because most of our game activity revolves around the carpark, I decided that it would be an important asset to make. I also wanted to have something to setup car navigation in. I spent some time this week modelling this asset.
<br><br>
[[/Images/ClaytonDavidson/Week6/CarparkModel.png|Model of our carpark|width = 900px]]
### Asset Fixes
I spent the rest of this week fixing our assets. There isn't a lot of documentation when it comes to modelling in blender then exporting to Unity. This means that the settings are set to "guess and hope that it works". Everything we imported seemed to be working, however Unity was automatically adjusting object scale to make the objects seem the right size. In reality the objects we were importing into unity were extremely small and scaled up ridiculous amounts. This means that if we want to change the scale programmatically we can't. It also makes default gameobject components go crazy. I found out through some research that if we change the scaling setting when exporting to fbx all then our objects import with 1:1:1 scale. I went through everything we had created so far, deleted the model in unity, re-exported the model from blender, and re-imported the model into Unity.
### Issues
Other than the model scale issue, we also had a massive issue with Github merging. This was due to the binary based files in Unity that lack git support. We had to manually take our branches back to the most viable commit before any new progress could be made. To stop this happening in the future we are going to avoid committing Scene files to Github. We have also tried using the Git addon for Unity, which has kind of helped to improve Git.
### Next Week
Next week I want to have completed vehicle navigation in our carpark so that I can help Blake with core gameplay mechanics. I want the cars to be able to navigate through the carpark on the left side of the road, while trying to avoid each other, and following a path of nodes instead of cutting straight to the exit.
## Week 7
### Model Texturing
After basing our carpark on an aerial view of Countdown's carpark in Dunedin, I made a texture using that aerial snapshot and a UV map I generated using blender. 
<br><br>
[[/Images/ClaytonDavidson/Week7/Countdown.png|Google maps screenshot of Countdown|width = 300px]]
[[/Images/ClaytonDavidson/Week7/UVLayout.png|UV Layout generated by blender|width = 300px]]
[[/Images/ClaytonDavidson/Week7/CarparkTexture.png|Finished carpark texture|width = 300px]]
### Car Navigation
I spent the rest of my time this week making the cars navigate through a path of nodes using the NavMesh features built into Unity. Each node in the path has a list of nodes that the vehicle can move to after reaching it. When the vehicle reaches the node it chooses the next node out of those possibilities, taking into account which node is closest to the finish node using vector distance calculations. 
<br><br>
[[/Images/ClaytonDavidson/Week7/Pathfinding.png|Car pathfinding through our carpark|width = 900px]]
### Issues
The only issue I've come across this week was I accidentally made the carparks too small. At the start of next week, I'll just need to quickly make them bigger.
### Next week
Next week I want to help Blake work on the main trolley collection game mechanics for our game. After some discussion we have decided to implement a snake type gameplay where the player is a chain that gets longer and longer. So hopefully by the end of next week we will have an implementation of this.
## Week 8
### Large Scale Re-Write
This week we decided to re-write the code for our physics objects, (the player and the cars), because of all the physics issues we have been running into. We are making our game mechanics more like the game of snake. I have re-written the player movement to be four directional and moved the camera to above the player, locking onto the player's position. After finishing the player I moved on to re-writing the cars. I have taught my self how to use coroutines and will use those for the step by step process of parking and unparking the cars in our carpark. I am also abandoning the navmesh Unity components and just programming the path finding myself. I have got the cars to reverse and pull out of the car parks, now I just need to program the path finding.
## Week 9
### Car spawner
I finished rewriting the code for our vehicles using coroutines instead of the nav mesh. This means that the player cannot interfere with the cars as much. It also resolved a lot of physics related bugs. After completing the rewrite of the movement code, I wrote code to implement a car spawner that randomly fills carparks, and tells cars to leave the carpark at random intervals. When the car reaches the exit they immediately despawn. Later on we can polish the despawning to make it less noticeable for the player.
<br><br>
[[/Images/ClaytonDavidson/Week9/CarSpawner.png|Carpark with spawned cars in parks|height = 300px]]
### Issues
I had some difficulties using the coroutines at first, but after some practice using them in my projects I was able to fix the issues in this project.
### Next Week
Next week I want to give the cars a form of giveway so that they don't crash into each other as much. At the moment there are cars that will try and drive through an entire section of parked cars. Because of this the car park gets very messy very quickly.
## Week 10
### Car giveway system
At the moment our cars where smashing into each other when their paths intersected. I needed to implement some sort of give-way system to reduce the amount of crashes. I gave each car a three part give-way system. When reversing the car will check directly behind it for traffic, if it detects a car it gives-way.
<br><br>
[[/Images/ClaytonDavidson/Week10/ReverseGiveway.png|Car reversing with giveway check|height = 300px]]
<br><br>
After the car has left the park, the car sends out a burst of rays to find a node on the path it can reach without crashing into parked cars.
<br><br>
[[/Images/ClaytonDavidson/Week10/FindPathGiveway.png|Car finding path node with giveway check|height = 300px]]
<br><br>
The car then follows the path using two rays to detect other moving cars. One directly ahead to check if the path is blocked, and one on a angle to the left, to check for cars leaving parks and traffic at intersections.
<br><br>
[[/Images/ClaytonDavidson/Week10/MoveGiveway.png|Car moving with giveway check|height = 300px]]
### Issues
The only issue I had trying to get the giveway system to work was that I have never used raycasts in Unity before. After a quick look at the docs and some forums, I was able to figure it out.
### Next Week
Although the cars aren't quite finished, (the cars have difficulty parking in the parks), I want to start working on something else. I have been working on the car system for a large number of weeks and I don't think that I can make any more progress on them at the moment. Car parking is a very difficult problem to solve because the position of the car at the time of parking is often not where you expect. This means you have to program a parking system without being able to guarantee the cars location. Blake and I will discuss what I will be working on next, at our next class.
## Week 11
### UI
This week I have been creating and implementing sprites for our game UI. I created several icons for the UI that help make it more interesting and explain what the values are on the screen. The top left has a counter that displays the percentage of trolleys that the store has left based on how many trolley icons are displayed. Below the counter is a display of the player's current score, which is a value of cash they have earnt. Below that is the amount of trolleys the player is currently pushing. In the middle of the top of the screen is the time of day/night. To the right of that is the time the player's shift ends indicated by a punch card. The UI for day and night can be seen below.
<br><br>
[[/Images/ClaytonDavidson/Week11/UIDay.png|UI during the day|width = 1200px]]
[[/Images/ClaytonDavidson/Week11/UINight.png|UI during the night|width = 1200px]]
### Issues
I had no issues this week.
### Next Week
Next week I will implement a script that modifies the UI giving it functionality. I also want to start setting up the scene and the lighting for our carpark.
## Week 12
### Level setup
This week, instead of working on a script to interact with the UI, I decided that I should set up the main game scene instead. There's no point doing the UI script now because the main core game elements are not quite finished. I spent the week tweaking the car park texture, removing unneeded park nodes, placing light prefabs and trolley return area prefabs. I also created a store model with a little bay that can be used for returning trollies.
<br><br>
[[/Images/ClaytonDavidson/Week12/CarParkSetup.png|Main Scene layout|width = 1200px]]
### Car Spawns
To fix the issue of the cars not parking correctly, I decided that it would be easier if we just make cars spawn in the player's blind spot so that they line up perfectly with their allocated parking space. I talked to my team mate about this decision and we came to the conclusion that because the game is top down and the main focus of the game is not the cars. The player will most-likely not notice cars popping into the carpark.
<br><br>
[[/Images/ClaytonDavidson/Week12/CarSpawn.png|Car spawn into car park|width = 1200px]]
### Issues
To solve the issue of determining what is within sight of the player (for car spawning), I just used a constant distance that places the objects outside the FOV. This was my only issue this week.
### Next Week
Next week I am most likely going to be helping implement core game mechanics, UI integration and day/night cycles.
## Week 13
### Day and Night Cycle
This week I have been working on a day and night cycle that will allow us to change the time of day during gameplay. I have setup two different light sources, one for the sun and one for the moon. All I need to do now is tweak the lighting so that the player has more visibility at night time.
<br><br>
[[/Images/ClaytonDavidson/Week13/DayNightCycle.png|Day and night cycle|width = 1800px]]
### Issues
The main issue that is still unresolved is the lighting gets too dark at nighttime. To fix this I want to learn about lighting nodes that store a sample of baked light rays and project an estimated light ray onto nearby dynamic objects. I don't think that this will provide enough ambient lighting however, so I will also be learning how to improve scene lighting and general appearance using the post processing stack.
### Next Week
Next week I want to implement lighting nodes, post processing and connect the day and night cycle to the clock on the UI.