soggy bread x2.

**Devlog #2**

**Why do we rely on triangles instead of quads (squares) in 3D graphics?**

We rely on triangles instead of quads due to "simplicity". This is because given three points in space, you can always draw a plane through it, however this principal doesn't apply to 2 points, 4 points, etc. 

**What’s the difference between Painter’s Algorithm vs Z-Buffer?**

The difference between Painter's Algorithm vs. Z-Buffer is that Painter's Algorithm re configures polygons first by distance and then from farthest to nearest whereas Z-Buffer does not sort polygons first. Z-Buffer method does this by "maintaining a Z-buffer" and then goes through the first polygon, but doesn't color the polygon like Painter's Algorithm but rather checks the distance between the polygon and then records the lower of the two values. It continues to do this for each polygon, and if a polygon overlaps it accounts for that overlapping. 

**Look at a physical surface near you. What is it? If it were in a video game, what is its surface normal in Vector 3? Why?**

The physical surface near me is my floor. If my floor was in a video game, I think its surface normal would be Vector3(0,1,0); because my floor is a horizontal surface.

**Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"**

I did not know that the computational rounding errors of polygons resulted in the flickering effect (Z-fighting) in 3D games, I myself have noticed this effect in multiple fps games so to understand why that happens makes sense. 

--------------------------------------------------------------------------------------------------------------------------

soggy bread.  _It happens._

**Devlog #1**

**Which industry role(s) sound the best and/or worst to you?**

Network programmer seems to be the worst industry role, personally, due to the fact that they have to decide what all players can see and when, or if they can see the actions happening at the same time, or if they need the players to see it at different times, etc. It seems like a very precise yet tedious job, however after it is complete/programmed there may not be much to do until a problem shows up. If, using the example given, they needed to program the door opening so that all players can see it, they would have to account for every frame, sound associated, etc to show the entire player base, which seems very difficult to do, at least to me. 

_This role is more interesting when the game itself is rewarding for its network play.  Networking is difficult to implement, however, so I can understand that it would be an imposing job._

The best industry role, coming from a biased standpoint I would say, would be Concept artist. The reason why I think it would be the best role is because of the creative autonomy the role gives the designer. If a concept doesn't work, they can conceptualize different "doors"/ designs to fit what the art director is looking for. Concept artists do have there downsides, however, like getting creatively blocked or not being able to create something that fits, or not agreeing with the director on what concept works better. I still believe that it is the best job. 

_Creative differences with a director can make a great job much more challenging, and creative alignment can indeed make this a rewarding job.  It hinges on the relationship with another person and a two-way path of trust between you and them._

**Which role(s) was surprising, boring, easy, hard, cheap, expensive, superfluous, essential ____?**

I think people underestimate the importance of a Community Manager(s) when it comes to promoting a new game and managing it. The community manager, especially with games who have a strong fan base, is very important. I'll use Warframe as an example - the Community Manager(s) actively engage in play tests of the new updates and constantly communicate with their fan base to ensure that they know what is going on in the game, to address problems to be solved, and new exciting things that are coming. 

_Warframe is a Class-A example of good community management and should be studied by anyone interested in that facet of the business._

The Community Manager(s) basically build, for lack of better words, a community for the game where players (should) feel safe to express their love, concerns, and excitement for the game. It also helps members of the game's team to address what problems or features they need to fix/ add.

_It's a hard role, too, in that you're managing fans expectations, fostering healthy dialog, and keeping the trolls at bay._