**_Week 3_**

**_Week 2_**
* **Why do we rely on triangles instead of quads (squares) in 3D graphics?**
Triangles are the smallest, most minimal shape possible using points - 2 points just make a line. Triangles are also unambiguously a flat plane without dimension, whereas other shapes with more points may not be completely flat. 

* **What’s the difference between Painter’s Algorithm vs Z-Buffer?**
Painter's Algorithm does polygon rendering via sorting the polygons based on their distance from the camera, and renders from the background to the foreground, similar to how painters work. Z-Buffer instead checks the polygon values against a list of values in its matrix, and renders polygons based on which values are lowest. 

* **Look at a physical surface near you. What is it? If it were in a video game, what is its surface normal in Vector3? Why?**
It's a table. If it were in a video game, its surface normal would be (0f, 1f, 0f), because the light is shining down directly onto it from the overhead lights.

* **Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"**
Z-Buffer is sort of unintuitive, but it does seem like a much faster way to render stuff. The side effect of Z-Fighting is unfortunate though.

**_Week 1_**
* **Which industry role(s) sound the best and/or worst to you?**
After reading through "The Door Problem," the roles of concept artist, animator, and character artist sound the most appealing to me. The creation of assets to dictate the visual design of a game always seemed like the most fun part of game design to me - the roles of concept artist and character artist afford me that opportunity. It's amazing to be able to go from sketches to a polished, finished product that's satisfying to look at, and good animation is a keystone of modern games. The roles of core engine programmer, tools programmer, and release engineer all seem kind of terrible. While they're all incredibly important in the making of a game - the tools programmer and core engine programmer especially for large, triple A games - I wouldn't know where to start with the process. 

* **Which role(s) was surprising, boring, easy, hard, cheap, expensive, or ____?**
The role of audio engineer can be especially difficult, trying to balance all the audio that comes with a big environment in order to make something that still sounds good without excluding any other audio. Trying to achieve that delicate balance sounds like a nightmare. The role of producer feels a little cheap, in that they're holding back content for sales purposes, but it's necessary sometimes to turn a profit and guarantee sales. I didn't even know UX/usability researcher was a role at all, although thinking about it it seems obvious - the playtesters need someone to report to. Of course, the easiest job is seemingly CEO. What a dream. 