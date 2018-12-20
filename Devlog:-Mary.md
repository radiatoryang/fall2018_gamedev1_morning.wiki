**1 link to some code you wrote on GitHub... this should be something substantial and shipped in the game; if you need to explain your authorship, please write a sentence or two; **
**if I suspect you copy-and-pasted without any modification or understanding, then I will lower your grade and "make a note in your PERMANENT RECORD"**<br>
https://github.com/KevinRay17/Overcooked_Take2/blob/master/Assets/Scripts/MaryScripts/ContainerInventory.cs
<br>
**1 image of a model you made in Maya, with wireframe overlay enabled<br>**
<img href="https://imgur.com/a/XOzpPNF"/>
<br><br>
**__1 link to a page on your final project github wiki -- documentation that you wrote!__**
**__150+ words about how 1 "system" or feature of your game works<br>__**
Picking up and dropping objects:
Interacting with objects is handled mainly through the PlayerInventory script, which sometimes calls out to functions within other scripts such as ContainerInventory. In order to perform an action such as putting a tomato into the soup pot, the player will approach the vegetable and press the interact key. This will shoot a ray from the center of the player object and, assuming an object is hit, will check the tag against an array of acceptable tags. If the tag is acceptable, it will be set as a child of the player and saved into the CurrentlyHeldObject variable in the playerInventory script. An integer will also be saved to reflect the index of the object in the acceptable tags array. If the player presses the interact button again, PlayerInventory will check and notice that CurrentlyHeldObject is not null and run DropObjectCheck() to see if the player is trying to interact with another object. If the ray cast by DropObjectCheck() hits an acceptable tag, it will use that tag to determine what the next steps should be. If it does not hit an object with an acceptable tag, it will run the DropObject() function (which is very different from dropobjectcheck) and set currentlyheldobject to null, the index to null and the gameobject's parent to nothing. 
<br><br>
try to explain as if someone else had to recreate your system without seeing your code or scene; be detailed and specific and use plain language
examples: "how does damage work?", "how does this NPC AI work?", "how does movement work", "how does it know when to play X sound", "how does the intro cutscene work", etc.
it doesn't have to be about something you coded or built personally, it can be any game system or feature made by your team

<br><br>
---------------------------------------------------------

talk about one task you completed, and how long it took -- it probably took longer than you predicted... why? was anything surprisingly difficult or tricky?<br>
This week I was in charge of creating the fire. I initially thought it would be pretty easy and straightforward to implement. I had planned to add a 
<br>

talk about a mistake you made or a misunderstanding you had about the project... when did you realize it, and how did you resolve it?<br>
I had been trying to push to the old project for a week before I realized my mistake and had to catch up on the files. I even tried to submit a pull request, but didn't understand why it wasn't shohwing up. I only figured out my mistake in class when I tried to ask Robert for help. My team helped me catch up and sent a bunch of code over slack to make sure that my work was preserved.
<br>

emotionally, how do you feel about the project right now? are you depressed? worried? optimistic? excited? and why do you feel that way?
I'm still fairly confident about our group project because most of my team members have been very driven and on top of their work. We've ran into some issues, but have done a good job of identifying the problem and working to solve them. I think another huge component in my optimism is how well our group work together. It makes a huge difference to trust each other to pull our weight where we need to, even if we have to do more work than anticipated. They also seem to be able to fill the gaps in my knowledge, so I know I can rely on them to help me as well.<br>
talk about one specific problem that happened with the project, and how the group fixed it<br>
We had a fairly significant issue with my code and how it integrated with the rest of the game. Although my inventory system for the pot worked fine in my own test environment, the pots were suddenly nonresponsive when we tried to put it into the game. We spent some time looking over my code and trying to adjust it to work. I had to talk them through how I set up my system (which was not very intuitive) and we troubleshooted together to fix the issue.
<br><br>
how did code review go? did you learn / realize anything about any part of your project, or workflow?
I didn't get a chance to code review. I did realize that what works on my computer may not necessarily work on my teammates computers.
talk about one thing you are doing well
I continue to do surprisingly well in coding (relative to how I usually code). I think it is much easier for me to focus and think logically and linearly when I only have to focus on one aspect of the game. However, it also makes it much harder to take into account everything else that everyone is doing to the game that could mess with my weird system.

talk about one thing you need to improve; how are you going to improve at it?
I definitely need to improve on simplifying my code, although I'm not sure how I would do it. Right now, the inventroy system is a series of checks between objects, but I'm not good at optimizing and often leave in multiple failsafes because I feel like I'm bound to mess up somewhere. I shoould ask robert what to do.

other than the giant Git mess this week, how else are you feeling?<br>
I feel pretty good about this project. I am working on the inventory system and it is a lot easier to manage because there is no physics involved. Before I started, Robert said that the inventory system was going to be difficult to manage, but it is turning out a lot easier than I anticipated. Granted, my current version is very simple and mostly involves adding numbers to arrays and setting parents for object transforms. I will add more complex checks as I work to give it more functionality. I'm fairly confident about implementing this system, so I am very happy with my progress.

what are you working on this week? is there anything you don't know how to do?<br>
This week I am continuing the inventory system and implementing the pot specific UI system if I have the time. I'm not entirely sure about how I should do the UI because it needs to follow the pot object and maintain a 2D perspective, but Kevin and Samina said they know how to do it, so I know I can ask them for help if needed. I will also be modelling the pots, plates and other kitchen utensils for the game. It should also be pretty straightforward because the items are just modified primitive shapes.
<br>
1. Example 1 is a look-feel prototype. It is meant to help users get a sense of how they should and could interact with the prototype so that the developers could make improvements to the form of the program for usability.
2. I believe example 10 is also a look-feel prototype, but also has some role function. The pizza box is meant to help researchers see how the shape of the object affects the way the user interacts with it. It is more concerned with form following function, rather than just function or implementation.
3. I think I am creating an implementation prototype. I'm working on the inventory function for the player and containers (pots, bowls). I am not worried about how the objects will animate and how the models will look rightnow. I'm just trying to make sure that the pot will register when a tomato is trying to be added into it and provide the right feedback. 
Which of the ports do you like most? What does the book say about it?<br>

<br>
What is an "esolang"? What's the point of an esolang?<br>

<br>
esolang(s) are programming languages specifically designed to be an experiment in computer science or art. They are generally used experimentally and not practically. However, they can result in practical applications.<br>
In this list of esolangs, which is your favorite / which is most interesting to you? Why?<br>
My favorite is Chef because it is cute and steers programming language into a different style. Usually programming languages feel like a robot trying to communicate in English. It's not very forgiving and a lot of the nuance is lost to me. 
It weirdly makes cooking more robotic but programming more natural, which is an interesting contrast.
What is the difference between platform studies and critical code studies?<br>
Platform studies is the study of the hardware while critical code looks at how the code itself is written and its intention<br>
In the “RND(1)” in 10PRINT, What does the “1” do?<br>
1 is the seed
What does the 10PRINT result resemble? How would you use it for a game?
The result looks like a map of some sort. It would be good for generating rooms or roads or any other path. It also can be made into a maze.

<br>
**_wk6._**
https://polycount.com/discussion/196817/wip-scifi-renaissance-dude-and-dog<br>
What kind of 3D asset did they make? What techniques did they use to make it?<br>
The work I chose is a model of a "scifi renaissance dude and a dog". Although I don't see the renaissance part, I do see the dog. The artist wanted to practice human anatomy and stylizing his characters, so he began by sketching his character in 2D. He then created a low poly model in Maya and imported that into ZBrush to detail. He also paid more detail to the styling of the models to make sure that different items are readable. 

What kind of feedback are they getting? What was the most important feedback?<br>
Most of the feedback was about the proportions of the models. I think this artist is experienced with 3D modeling, so he isn't getting as much technique pointers as some less popular posts. I found it interesting that people were so invested in helping this guy perfect his clothes wrinkles. One commenter even made a collage of relevant fabrics to illustrate his point. I think that was the most important comment because of how in depth the person went into explaining his concept. A lot of the other comments were jokes or compliments, so this guy's critique felt even more significant.
**_wk5._**

**which of those 10 things resonates with yo*
<br><br>Not being able to estimate tasks. I have a horrible habit of overestimating my ability to get work done, which often bites me back in the butt. In my mind, coding a simple platforming game and creating assets shouldn't take more than 2 weeks tops. I forget that I don't actually know how to code a lot of the physics, Unity doesn't always work the way I imagine it to, and that I need to sleep at night. It wouldn't be so bad on its own, but I also have no sense of scope. I end up taking up too much in too short of a time and I end up with a terrible product and exhaustion. It is one of the biggest things I need to keep in mind for this project and not let myself get too excited about doing everything. 

**write a 100-150 word devlog entry about your midterm project**
**what did you do last week?**
**what are you going to do next? do you have any concerns?**
**how do you feel about your progress so far?**

Last week, I focused on improving the movement of the player. I initially thought coding movements would be pretty simple, especially with Robert's examples as a guide. However, I quickly realized that I couldn't rely wholly on his script. First, my game is 2.5D and only moves in 2 axises. The physics in his examples also didn't fit my game, so I had to experiment with different ways of moving and different physic materials. Finally, I found that jumping was incredibly hard to get right. 
<br><br>I began by trying to move the player by changing its vector. It worked well for horizontal movement and allowed me to implement quick breaks so the player didn't slide around. However, it became a disaster when the Y axis was involved. Because I was setting the object's vector directly, I ended up hard coding the Y vector and overriding its physics calculations. When the player moved vertically, it drifted slowly down instead of accelerating into a free fall. 
<br><br>
The next step I took was to change the physics to a force based system. Instead of directly changing the vectors, I applied forces in whichever direction I wanted the player to move in. I still kept the vector based changes to force the player into a complete stop when the movement keys were released. I also made the player and platforms super slippery so that the player didn't stick to things when it jumped. 
<br><br>MY next steps are to design the level and models. I am somewhat concerned because I am not great at level design and so far, my game seems super boring. Getting from place to place is quite simple and there is very little feedback when hitting enemies or reward points. I did implement a picture taking reward system where the player can look at the pictures they've managed to take at the end of the game, which I am quite proud of. <br><br>Other than that, I am pretty concerned about making my game "fun". If I have time, I'd like to make the enemies and rewards more responsive (ex. pushing player back when hit, particles maybe).
Overall, I am quite happy with where I am at this stage. As I mentioned before, I tend to have a horrible sense of scope and time management, and end up piling too much on my plate. This time, I made a real effort to keep my game simple and manageable, which let me keep on top of my work. The work I've done so far is pretty solid in comparison to my work in the past, so I am very pleased.

_**wk4.**_

**which of Michael Brough's steps seem most important to you? why?**
<br><br>I think step 4 is the most important in terms of morale and actually having a finished product. It's discouraging to see little progress on something that you put a lot of effort into, so "tricking" yourself into seeing progress is pretty important. I also think step 5 is very important for the quality of the game. It would be hard to judge how good the game is without playing it.

**so... what is your midterm game concept? (2-3 sentences maximum)**<br><br>
My game is about going to Yellowstone and trying to beat the crowd to popular scenic spots to take pictures. The player will have to jump around platforms to scale the mountains and reach the designated picture taking area before their phone runs out of power.

**what will happen in it? how big will your game world be? can you build all that?**
<br><br>The player will start at the base of the mountain and must follow the designated trail of platforms to get to all the scenic spots for photos. Along the way, there will be minor hazards like sharp rocks and wolves that the player must avoid by jumping over them. My game will only be played on the X and Y axis and will be 30x15 units (roughly). I also envision a vast sprawling background that is visible but not reachable in the distance, but that will depend on how much time I have. I want to build the mountain by creating a giant mountain with a flat face to attach the platforms onto. To give it depth, I want to model some tall rocks and scale them to create the mountainside. I'm not sure how long it will take, so my backup plan is to just have the flat mountain and platforms.

what will be hard to make? foresee any difficulties? what do you need to learn to do?
I think it will be medium hard to make. I have been struggling a little with the basic movement code already but the basic concept of the game is very simple, so I think it will get easier from here on out. I imagine coding the "hazards" would be a little bit difficult because hazards will take off chunks of time. I also think modeling the mountain will be very time consuming. I need to find out if Maya has a randomize height function like Blender. It would help me make the mountainside much faster. The movement code still needs some work, so I'll also need to learn to code a better jumping system.

wk3.
Why do you think the user make renders at 2:22 and 3:18? Why do you think we don’t regularly make renders when working in Maya today?
I think the user made a render at 2:22 to check that the model is solid. I'm not sure if he/she intended to only look at the silhouette or wasn't as concerned with lighting during that time, but the render at 3:18 shows the cup with lighting. It proves that the cup is a solid object and that it is reflecting shadows correctly. We don't do that anymore because rendering is time and resource consuming. Each adjustment in the scene will need to be rendered, which is unnecessary. 

Which functions / buttons from 3DS 4 are in Maya too? Name at least 3 similarities.
bonus: in Maya, the Lathe tool is called "Revolve"... here's a tutorial on how to use it: https://www.youtube.com/watch?v=JYTCtUn_WGc
1. Mirror
2. Helix
3. Scale
4. Bevel
5. Shapes (box/rectangle, cylinder, sphere)

What year is 3DS 4 from? Google / name two 3D games from that year.
1994, System Shock and Earthworm Jim

Do you wish you were alive making 3D back then, or are you thankful you are learning 3D in 2018?
I kind of wish I was making 3D back then because it seems a lot more straightforward. Although 3D modeling apps are more powerful now, they seem very bloated. They're intimidating and a little hard to pick up, which is unfortunate since a lot of 3D modeling is manipulating primitive shapes. I am very glad I don't have to deal with all the lighting toggles in 3DS 4r (although I might just not know it yet) in today's apps. 
I guess the best case scenario would be to pick up 3D around 2000 - 2010 so that all these new features would be easier to digest as they are released. 

wk2.

Why do we rely on triangles instead of quads (squares) in 3D graphics?

Triangles are the simplest 2D shapes, which means it has the minimum amount of points that a computer needs to define a plane. The plane is also unambiguously 2D, making it easier to define.

What’s the difference between Painter’s Algorithm vs Z-Buffer?

The painter's algorithm renders polygons by first sorting them in highest to lowest distance to the screen. The polygons are then rendered in that order, allowing the closer polygons to overlap the further ones. Z-Buffer works by comparing the distance of each pixel against a stored value, the default being infinity. The value that signifies a smaller distance to the screen will be the pixel that is rendered. 

Look at a physical surface near you. What is it? If it were in a video game, what is its surface normal in Vector3? Why?

The closest surface to me is my cotton comforter. Its normal would be all over the place because it is very wrinkled and I'm moving my legs around. But the general normal would be perpendicular to the ground because it is mostly flat on top of my bed. the vector3 would be 0, 1, 0

Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"

Z fighting really opened my eyes to a lot of the issues I've been encountering while 3D modeling and playing games. When I first began using Blender, I didn't know that polygons shouldn't overlap each other. As a result, most of my models had weird black patches, or just wouldn't render. I found the answer online, but didn't realize that it was called Z Fighting and was the result of both polygons being rendered at the same time. I thought the computer would just be so confused that it didn't bother rendering at all. I think 


wk1. The Door Problem
- Which industry role(s) sound the best and/or worst to you?
The best sounds like the Creative Director or Concept Artist. I'd love to get paid to ok some doors. I also do like drawing scenes and creative work.
The worst sounds like Core Engine Programmer. It seems like a lot of stress to have the weight of 1024 doors resting on your shoulders. 
 
- Which role(s) was surprising, boring, easy, hard, cheap, expensive, or ____?
I think I was the most surprised about the UX role. I assumed there would be some sort of system in place for getting playtesters, but apparently Craigslist is just as good. I also didn't realize that there are so many different shades of engineers.

https://whotookmycake.itch.io/subway-2d