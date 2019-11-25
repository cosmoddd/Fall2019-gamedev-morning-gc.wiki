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

### Devlog 02
1. We use triangles instead of quads for “simplicity’s sake”. With three points in space, we can always draw a plane through it without complications. 

2. Painter’s Algorithm sorts the polygons it will fill first by distance, then it fills each one in order from farthest to nearest. Z-Buffer doesn’t sort the polygons first. Instead, what it does is go through every pixel and compares between its distance and infinity, then it will assign the lower of the two values that are being compared to be colored. In this case, it won’t draw unnecessary pixels which would be drawn over by a closer polygon.

3. The physical surface is the top of my desk. Its surface normal in Vector 3 would be Vector3.up since it is a flat horizontal desk surface.

4. I've never really thought about how texture mapping worked, but when they explained it I was like yeah that makes sense. However, what I wonder about now is how does the texture mapping scale with lower and higher pixel density.

### Devlog 03
1. I think the user makes renders during that section of the video so that they can understand how their object really looks at that point. Before rendering all the user knows is how their object looks in orthographic views. So, to find out how it really looks when in 3D, and interacts with light, the user has to render. We don’t regularly make renders because when we’re working in Blender, it’s basically being rendered in real-time.

2. 3DS 4 and Blender share the Boolean function/modifier, move button, rotate button, material editor function, and connect function.

3. 3D Studio 4 was released in 1994. Donkey Kong Country and Tekken also came out during that year.

4. I am soooo so so so so thankful for the advancements made to 3D Modeling software, and that I am learning it in 2019.

### Devlog 4
1. I believe step 6 is the most important out of them all because it’s about scoping. Sure all the other steps are good for working on the game, but ultimately you need to finish the game. That’s why step 6 is so important, you need to learn to let ideas go and scope down to complete the game, “Kill your babies.”

_"Kill your darlings" is the more, ah, appropriate way of putting it._

2. You are trapped between two crumbling dimensions, and the way out is an interdimensional portal at the far edge where these dimensions collide. The power to shift yourself and objects between these two dimensions is your tool to find a way towards safety.

3. You will wake up on a relatively safe platform, and straight ahead you can see the glow of the portal. However, the path in front of you appears to be falling apart. Suddenly the platform you’re on starts to collapse, and you’re forced to push forward. The world will be this one level, with the time length of the path about 2-3 minutes. I’ll most likely be able to build it all.

4. The hardest part to make will be the visual shader effect of “crossing dimensions” with the camera. I probably won’t be able to get the split-screen effect I want exactly, so I’ll compromise on the effect a bit. I’ll need to learn to work with shaders.

_I can guide you in this regard._

### Devlog 5
1. The part on “Progress is more apparent to myself” really describes how I’m feeling right now in terms of slowly progressing. I made a really big leap with what I have so far, but now it feels like I’m getting news things in too slow. That’s mostly due to me wanting a very specific controller feel, but it is a bit demoralizing as Pittman puts it. I think since it’s a bit short of a project, the devlog doesn’t scale as well for showing progression.

2. I worked on the player controller for movement and the third person camera. In addition, I made the first dissolve shader I needed for platforms, and I prototyped a Sphere cast to interact with the dissolving platforms. There is a small level blockout as well. Next, I want to refine the Spherecast, and blockout more of the level. I’m a bit concerned on the controller because I do want to tweak it to very specific standards. I feel that my progress was pretty good up till now, and I’m kind of stagnating a bit. Hopefully, I get a boost this week.

_This is a situation where the controller may just have to be 'good enough,' given the time constraints.  I'd still be curious as to what Bennett or Gabe would have to say on the subject.  If I were you, I'd focus on getting other aspects of the game in a good place, and save the controller for the end.  Otherwise it's going to send you down a rabbit hole - a risky place to be when you're on a tight deadline._

### Devlog 6
[Studio Scene](https://polycount.com/discussion/212264/finished-ue4-studio)
So the thread I checked out was one where someone recreated an art studio scene based on concept art. I think this one in particular caught my attention because of the workflow, it really felt like a proper concept artist to Environment Artist pipeline. What the person did first was blockout the major objects with primitive shapes (kind of like our first scene assignment), and this helped them get a sense of the space and how lighting would hit in certain areas. After that initial blockout, they then went to work on each individual prop one by one. The feedback they got was mostly about the post processing and little details about the props. The comments on lighting and post processing were probably the most important, because if they’re not setup properly a lot of the mood is lost.

_This is an impressively detailed scene.  To the point where other artists are saying the painter's palette needs to be laid out in a more orderly fashion - wild how much detail is thrown around in the comments.  It makes me wonder what the framerate is like in a scene like this, especially if the artist is going for fidelity over performance.  One of my colleagues who uses Unreal laments that he literally can only show it on Laptops above a certain grade.  Still, impressive all the same._

### Devlog 7
I think for my midterm project, I pretty much got the effect how the shaders I wanted. However, it was to a point where I obsessed over the shaders and controls and kind of neglected the other parts of the game. I definitely would've stopped myself from being as critical as I was of the small details, and focused more on the actual game's design. I think what was surprising was how the desire to do a single kind of mechanic, the dissolving, influenced the game to become a platformer. A game I would like to clone would probably be a turn-based game, maybe something like Transistor's gameplay. One thing I would like to try making is the attack planning mechanic in Transistor. It seems really cool, and I haven't really dabbled in that kind of stuff yet.

_It's fascinating how a single idea can actually shape the entire game experience.  I took a similar approach with my own work and I think it's paid off - one good idea executed well is durable - and a good foundation for building more good ideas, piece by piece._  

### Devlog 9
1. To be honest, I’m feeling a bit burned out right now. I’m getting my work done, but I don’t feel as energetic about it.

2. This week I’m working on the weapon system. For now, things are going smoothly, but that doesn’t mean my code won’t crap out somewhere.

_Your code was like the equivalent of a well-stocked, impeccably organized refrigerator.  It's good and reads well._

3. From what I read, it would seem that Darklands suffered from a lack from player oriented design-thinking. There was lots of complexity, but no thought put into how to make the experience fluid for the player to immerse themselves in.

_I don't even think developers were considering fluidity of experience at all.  Just look at that barely legible font!_

4. I would’ve stripped down the character creator and the combat system down to more simple systems. It seems that the combat system had a lot of content to develop simply because of the realism that they wanted to implement. Having to make sure every weapon had unique interaction with different materials definitely would’ve hindered development of all the other content.
_It seems like you're saying the team went wide and not deep.  You'd prefer deep, or at the very least, deep enough, but not so simuluation-y.  THis reads to me like you would have preferred to keep the content of the world building.__

### Devlog 10

1. I feel like for the most part, I can do my work independent of the art team. I don’t really rely on the assets to make the mechanics. However, I do keep in mind that I have to include the framework for the art assets to be added in once they’re done. 

2. One thing that’s going well is my time management. I think I’m staying pretty on top of what needs to get done when.

3. One thing I feel I need to improve on is communicating more with the others. Even though, I don’t rely on them for my work to be done, I feel I should at least be up to date on what they are doing or done with. This just needs more effort from me.

_This is precisely what group meetings are for._

4. I especially like the part where he talks about layering. I think it's a good way to handle complex visual effects. Cause instinctively, I would want to just make a thing, just straight up make it. However, breaking it down to individual layers seems that it really helps the process.

_Your team is doing this in their own way - each member taking on a 'layer' of what the game needs.  This is just a high-level approach in a situational moment of the dev process.  Also, they had the luxury of time and money to really figure out their methodology._

5. I think I do want to be involved in this type of development. Everything they do is in a way pushing the envelope in games. I want to be presented with design challenges to solve, I want to be making things that push the medium forward. I feel like if you aren’t faced with challenges, then you’re not learning things. There’s nothing to push against. What is created might be good, but it won’t be anything ground-breaking or innovative.

_You're hired!_

### Devlog 11
1. To be honest, I don't feel any particular way about the project right now. I'm just cruising with it right now.

_Healthy detachment is good.  Eyes on the finish line._

2. I don't think we've had a major problem yet. I say yet because there is still time for things to go wrong, and they will go wrong. If I had to say one though, it would just be about the colliders,  that just needed adjustment of the physics rate/tick.

3. I think it's cool to clone Hotline Miami, but I'm definitely not as excited about it as the others might be. I hadn't played it until this project, and it's a fun game and I like it. However, I would've liked doing a game with maybe a more interesting/complex mechanic. Literally right after we started working I remembered Superhot existed, but at that point it was too late.

_Building systems is half the process - now it's about putting them all together, polishing them and adding other aspects that are required in the assignment.  There's always something to do, and if you're unsure and you feel your team leader isn't giving you direction you're after, see me._
