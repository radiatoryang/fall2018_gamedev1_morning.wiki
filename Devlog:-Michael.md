Devlog 9/11

I was surprised at the large number of subsects for every given discipline of a game’s development. I usually assume that all facets of a game’s design are created by people in generalist positions, such as “game designers” or “programmers.” To simply see the position of “designer” divided into 6 different categories (Combat, UI, etc.), each tackling their own individuals issues, enforces the notion of specializing in one specific discipline in regards to getting a job in the game’s industry. Ideally, I would like to be the creative director of any game I work on, but I would settle for any position that specializes in the game’s design as oppose to its creation. 



Devlog 9/18

Triangles are used in place of quads in 3D modeling because a triangle represents the minimal number of points that constitute a plane. This places less strain on the computer when rendering graphics, as the more complex the shapes, the more processing power the computer will require. 

Effectively, the painter’s algorithm adds color to the polygons farthest away from the screen, then, every polygon in front of that original layer of polygons is colored in, coloring over the original layer. This process is repeated with every level of distance containing polygons until the scene is complete. Z-buffering, on the other hand, accounts for the spaces of polygons that will be colored over, and instead omits them. 

The table I’m sitting beside has a durface normal of (0,1,0) because the top of the table is facing upwards.

Anti-aliasing is something that I’ve noticed from time to time, but never really consciously considered why it was necessary. It’s interesting how some light coloration can make an object look so much smoother.


Devlog 9/25

Presumably, the user checks the renders at those times to ensure that there are no errors. With Maya, our 3D objects are rendered in real time, meaning we can notice any errors on the fly.
Both programs share the most standard tools, including basic shapes, lines, the ability to move/rotate/scale objects, and vertex manipulation. It seems like they share other similarities, but I’m not familiar with either product enough to say with certainty. 
3D Studio 4 was released in 1994, the same year that Doom II and the original Tekken were released. 

Devlog 10/2

Personally, I find steps 5 and 10 to be most applicable to me. It’s never particularly difficult for me to come up with concepts or cut features due to time constraints, but I have a really problem with finishing a product. My lack of coding experience (or so I like to think) greatly impedes my willingness to go the extra mile for a project, so I’ll generally submit something that’s sufficient.
A socially anxious conversation simulator. It will be a heavy emphasis on multitasking, wherein you must maintain eye contact and dig for conversation topics whilst paying attention to the person talking.
It will take place in a room, potentially at a party, with player movement being restricted to head rotation. It feels manageable. 
This won’t be necessarily difficult but I foresee a decent amount of writing. I also want the microgames to be intensive enough that the player doesn’t focus on the conversation.


Devlog 10/11

Out of those ten, I would say keeping a devlog to stay on schedule is what resonates with me most. I have poor time management skills— resulting from saying yes to too many people coupled with a proclivity to avoid my work when it becomes difficult. I’ve tried remediating this by buying a weekly schedule for my wall, and it’s helped a bit, but I don’t follow it religiously like I ought to. 
This week, I experienced a brain aneurysm for approximately 3 hours, not including breaks. I had a game-breaking bug that I could not solve. I spent a good amount of time researching under the assumption that it was a syntax error (as they generally are with me) and the rest of that time using brute force aggression trying to fix my code. It turns out I did figure out the issue at one point, but I didn’t realize it because I had broken my code in several other places in my efforts to fix the problem.
I also refamiliarized myself with and learned more about Maya. It took around an hour to make my human model. 
From here on out, it’s just content creation and aesthetics. The gameplay is all coded. 
I’m worried about my progress thus far. This was supposed to be a day dedicated entirely to this project, but issues arose with my capstone and, despite how much time I put in, I made virtually no progress on this project. 

Devlog 10/16

https://polycount.com/discussion/204523/portfolio-project-2018

The artist was trying to make a set of three candles for her portfolio. She began by hand-painting some candle assets (from what I can gather, without using any reference images), then translated them into her 3D modeling program (Marmoset). She then hand-painted a texture for the candles which she applied to their UV map.
The feedback she received was largely centered around the poly count she had. Apparently, she used far more triangles than was necessary, and the silhouettes of the candles were not very well defined. She then reduced the poly count by about 3,000, which was great, but people still thought she could go lower. They recommended she download some art assets from released games (i.e. Paladins) and see how many polygons pro artist use for their models.
Despite her asking about several things, everybody in the forum zeroed in on the candles, explaining how to optimize their polygon count, leading me to believe this was the most crucial feedback she received.


Devlog 10/23
Software studies “generally emphasizes the investigation of process, focusing on function, form and cultural context”. Platform studies “focuses on the lower computational levels, the plaforms on which code runs.” 
Using “1” in RND(1) ensures that the value produced by RND will always be 0.185564016. The next invocation will be the same, regardless of what commodore 64 is used. 
The 10 print result looks like a maze, which makes sense considering the book’s first chapter is centered around mazes. Outside of that, I could potentially use it as a texture or sprite, but I don’t see too many practical applications for this pattern. 

Devlog 10/30
I would say the ASCII Perl is my favorite port. Why? Because I know that everybody is going to select the Unicode Perl. Why wouldn’t they? The Unicode’s looks so intentional and more maze like.  Whatever. 10Print is not a critical line of code. The ASCII Perl wasn’t designed to represent it, and I appreciate its best attempt at approximating the pattern. It isn’t the ASCII Perl’s fault that the kerning wasn’t tailored to 10Print, so I don’t blame it for being ugly. 
“Esoteric languages” are programming languages that prioritize a code’s aesthetic properties as oppose to functionality. They are intended to test the limits of programming language design. 
My favorite esolanguage is Piet. Most of the esolanguages listed here feel like they’re trying too hard to be funny or quirky, but Piet actually produces nice abstract art, giving it purpose beyond a one-use gag. 

Devlog 11/6
Example 2 is a look-and-feel prototype. The purpose of a look-and-feel prototype is to gauge whether or not the program is aesthetically satisfying with strong visual feedback.   

Example 10 is also primarily a look-and-feel prototype, with some emphasis on role as well. Students were tasked with creating portable computers for architects to use on the job. They made prototypes in the shape of pizza boxes to see how the architects would hold and use their computers on site, and learned that they should explore beyond standard rectilinear shapes. 

My prototype is most similar to Example 3, as we are, for the most part, recreating a 3D space using very basic 3D models.



Devlog 11/13 -- **Crap, I forgot to post this two weeks ago**
My task for this project is to handle the UI for the game. It’s consists of four elements: The timer, katamari size display, player animations, and a display that shows the last object picked up. 
I’ve already completed the functionality for the last-object-picked display, and I doubt the timer will cause me any real trouble, but I am concerned about the character animations and katamari size display. 
I have no experience with animation, let alone with 3D models, but hopefully that will be more time consuming than conceptually difficult.
I have no clue how I’ll create the katamari size display. My only idea is to add the diameter of each collected object to the size display, but that wouldn’t be an accurate measure of the katamari’s diameter—it would just be the collective sum of each collected object’s diameter. I don’t know where to begin, so I expect a good amount of research is ahead of me. 


Devlog 11/27
I unfortunately missed the code review, so I can’t really comment on that. 
Coding is frustrating in that the few simple finished lines of code oftentim
es don’t demonstrate all of the effort put into finding those few lines. I experimented a while before learning Bounds existed, and even after that, it took a few hours to get it functional for our game. In that respect, I’m doing well in that I managed to produce functional code in spite of being a woefully inexperienced code. It probably still needs tweaking, but I’ll deal with those problems as they arise.
As to what I’m doing poorly, I still haven’t started on the player’s animations. There have been a slew of issues getting my ream’s models, as I’m using a different version of Maya, so I’ve been putting off the animation work until I get the team’s current player model. But the deadline is approaching, and there’s no reason I can’t just create my own character models from scratch and animate those. 

Devlog 12/4
Emotionally, I’m very overwhelmed, though not solely as a result of this project. I have 4 final projects due on Tuesday, and 1 on Monday, so I’m not sure how I’ll manage to complete it all—I assume with mediocre results across the board.

Honestly, there aren’t too many problems experienced amongst the group—everybody deals with their individual portions of the project, which are all relatively disparate (UI, level layout, movement, camera). The major prevailing issue is that I’m still struggling to import the Maya models, and every week we encounter a new obstacle that inhibits my doing so. The group has been extremely helpful and understanding about the issues, so we have the collaborative spirit, just not the results. 

Devlog 12/11

My white whale throughout this project was writing code that would gather the Katamari ball’s diameter and display it in the UI. My method of attack was getting the bounds of the ball, and having each object added to it expand its bounds. It took a confusingly long time to get it even barely function. Code that seemed perfectly fine to me would make it expand to ludicrous sizes. I don’t even fully the code that got it largely functional—I just brute forced code until something worked. 

I would say my biggest mistake was directly correlated with the bounds code. I was trying to write some sleek and sexy code that would make the display scale directly to the diameter of the ball. I eventually had to come to terms with the fact that I am neither sleek nor sexy, and had to write some simple code that has it pretty functional, but far from perfect—reading the ball’s mass instead of its diameter. 


 





