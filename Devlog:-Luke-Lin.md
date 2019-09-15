# This is my page.

## Homework #1
[Unity Scene Assignment](https://replex49.itch.io/unity-scene)
### Devlog 01
I would say the industry role that sounds the best has to be Gameplay Programmer. It’s a lot of work, and problem-solving, but to be the one that takes the design written on paper and actually make it work in-game sounds super satisfying.
Personally, the role of Community Manager sounds the worst to me. I say Community Manager and not PR because it seems that PR simply posts for the game on social media platforms. However, if PR messes up and the players of the game become irritated or angry due to the contents of a post, then it’s left to the Community Manager to deal with the negative response. 

_PR is a bit of an art.  Community management is a bit of a science.  One is about writing and theatrics, the other is psychology and fan management.   Some people love both and PR people get paid well to push their products._

In general, the Community Manager seems to take the brunt of the hit whenever a game’s community is outraged with anything.
From the examples of “The Door Problem”, the Director roles appeared surprisingly simple compared to my expectations. 
The Monetization Designer role was news to me, I had thought monetization was handled by the publishers.
_Depends on the game, genre and platform.  Pubs play a role, but some games have monetization ingrained in their DNA._

## Devlog 02
Why do we rely on triangles instead of quads (squares) in 3D graphics?
We use triangles instead of quads for “simplicity’s sake”. With three points in space, we can always draw a plane through it without complications. 
What’s the difference between Painter’s Algorithm vs Z-Buffer?
Painter’s Algorithm sorts the polygons it will fill first by distance, then it fills each one in order from farthest to nearest. Z-Buffer doesn’t sort the polygons first. Instead, what it does is go through every pixel and compares between its distance and infinity, then it will assign the lower of the two values that are being compared to be colored. In this case, it won’t draw unnecessary pixels which would be drawn over by a closer polygon.
Look at a physical surface near you. What is it? If it were in a video game, what is its surface normal in Vector3? Why?
The physical surface is the top of my desk. Its surface normal in Vector 3 would be Vector3.up since it is a flat horizontal desk surface.
Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"
I've never really thought about how texture mapping worked, but when they explained it I was like yeah that makes sense. However, what I wonder about now is how does the texture mapping scale with lower and higher pixel density.