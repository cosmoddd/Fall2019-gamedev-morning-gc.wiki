Devlog 10 - November 10th:

Overall, I think I'm feeling pretty good about the project. I feel like I have a good handle of the things that I'm supposed to be working on right now. The only thing I'm concerned about is the work of bringing everything together. It seems like everything is a little disorganized right now just with everyone working very isolated from each other.

_Bringing everything together is deceptively difficult and you should focus on doing that ASAP._

My next goal for the project is to finish up the actions which Mario can take in Super Mario Galaxy. In particular, I'll have to implement the spinning action you can do by swinging the Wii remote. After that, I'll probably be working with Alex to produce the enemy AI; I believe that he has a handle on the actual sort of AI parts but I'm the one who has figured out gravity in the game so there's no reason to do it twice.

_Collaborating with him on this is a good idea, if you haven't done it already.  I can help you on this score as well._

In terms of Darklands, it seems to me that no one ever really stopped to consider what is fun about games if that makes any sense? As a developer of mostly flight simulators, MicroProse seemed to think that it was important to put incredible detail into certain things like the combat system and character creation, but it doesn't really sound like that kind of stuff would be fun. If I were to be working on that project I think I would scrap a lot of the intense simulation aspects. The idea of a medieval RPG that focuses more on "what if the beliefs of the middle ages were real?" seems like a cool idea that hasn't necessarily been explored, even today, but that should be the focus. This game should revolve around those things and not around the realism or precision in how deep a weapon is able to pierce an enemy.

_I agree with you here, and it seems like what has made the game endure isn't necessarily its over-crunchy systems, the likes of which have fared better in modern games, but it's commitment to a unique theme and world unlike any other._

***

Devlog 7 - October 27th:

I think the thing that went the best for me was the aesthetic. I feel like I managed to make everything look alright given the amount of time I had and I think I did a good job at differentiating the sort of feeling of the inside and outside spaces.

_Your environmental design was strong all around.  I see a lot of promising pathways in continuing to hone in your own visual language there._

I spent a lot of time on things that weren't really related to gameplay. If I would do anything differently it probably would have been centered around created a little bit of a more malleable system in my scripts. Right now there's just a lot of code checking for a specific event and then recording that it happened, and I think if I were to choose to make this a larger project I would need to simplify my code so that it has a few repeated methods which check things like different clicks and events.

_I think we truly realize how to best to scale up our projects once we've brushed up against the limitations of scale in our current project.  I have to imagine this game showed you a path to making a more durable 'framework' for making more games of this type._

In terms of what I'd like to clone, I'm not entirely sure yet. I would be interested to work on feeling related things, like the way the game can make you feel powerful. I'd be interested to try and create something like a simple version of combat in the latest God of War game.

***

_While Zbrush is a notrious framerate killer for game engines, I imagine if the artist involved really wanted to make the model run in Unity or Unreal, they could decimate the mesh in ways that would preserve the overall shape.  Typically, most of my models have between 5k to 20k triangles.  Ellie from Last Of Us had 15k tris.  Tripple-A games in 2019 seem to be pushing towards 30 to 50k tris, even w fancy shader and material tricks.  They look great, but are part of the reason Red Dead 2 is asking for 150gb of hard drive space.  For my money, if you put in the work, you can make an expressive model and get the point across in under-10k tris.  Even this tiefling model, cool as it is, would be fine in under 10k tris._

Devlog 6 - October 13th:

https://polycount.com/discussion/214448/wip-tiefling-rogue

So I'm not 100% confident that this thread is the best one for this assignment but I really like it so I'm doing it.

The user is working on a character model of a Tiefling Rogue from D&D. Their focus appears to be to work on their pipeline and process while working to sort of maximize efficiency without giving up their aesthetic appearance and ideas. They're apparently working ZBrush and a big thing I think they're working with it multiple levels of detail and their modeling everything in a higher topology than they plan to finish in so their working on maintaining simpler shapes and using textures and such to bring out details.

Most of the feedback they're getting is just encouragement but other than that a lot of people are bringing up the ideas of keeping polygon counts low enough to run on whatever platform the creator is planning to use this in. It doesn't particularly seem like the original poster is making this model for anything in particular so there isn't really like a limit for technical reasons but I do think they're trying to keep it reasonable so that they have the experience of making a model which could be used in a game.

***

Devlog 5 - October 6th - Time to get Spoopy:

Of those ten points, I think the ones that resonate the most with me are "Keeping a devlog forces me to schedule my time better," "My progress is more apparent to myself," and "This game is still exciting to me." I often find myself excited about a project that I want to start working on but I'm not really sure what I'm doing or where I'm going with it and I end up getting distracted by other ideas and don't follow through on things.

This past week I spent a lot of time working on the look of the game. I've done a decent bit of 3D modeling of assets and trying to figure out how to get my baked lighting to work better. I was having an issue where my lights were really lighting things up quite as much as I wanted. It seems that things are just naturally a lot darker than I thought and I had to increase a few variables in the Lighting menu to get the light to bounce around more and bring out more of the actual color of the environment. Things look a good bit better now I think and I've set myself up to continue working.

This next week I want to start focusing mostly on the puzzles of the game. I have a loose idea of the story of the game but I think I need to step away from the game engine to start planning puzzles and environmental story beats a little better. As with most things which are on a schedule, I'm a little concerned with having enough time to get everything done, but I think I should be able to get it all done if I just make sure that everything I put into the game works that way I can create some kind of ending or cliffhanger or something along those lines.

_Seems like you're on the right track, and you know your own pace and workflow.  Keep it up!_

***

Devlog 4 - September 29th:

Step 6 is by far the most important to me. In my experience at game jams its always a good idea to start with a massive idea and then scale back to what seems reasonable within your time after you've gotten a sense of how difficult each step of your original idea would have taken.

An environmental first-person puzzle game which gives the player a sense of unease and discomfort.

The player will begin in a hallway and then walk into their small one-room apartment. After they sleep they will find themselves locked in until they can find a way out. Everything else is bonuses. I think I can make everything as long as I'm alright with a bit more of a stylized look than a completely realistic look.

Modeling everything and testing puzzles can be challenging. It's always difficult to create puzzles which can be solved within reason but aren't completely obvious. I'm also not the best at 3D modeling so everything I make will probably have to be sort of simplistic and stylized rather than real looking.

***

Devlog 3 - September 22nd:

I assume the reason the user made renders at those points was to assure that the model was faced the right way. It's pretty easy for us to accidentally create back-facing faces in modern Blender so I can't imagine how it must have been working with only wireframes in such old software. I assume the reason we don't have to render so much in Blender is that our computers are powerful enough to be constantly showing us more details without having to fully render everything.

Both 3DS 4R and Blender seem to have the ability to work with points and lines and move each of these features individually to affect the model. Additionally, both have the ability to apply different materials and smoothings to the model to improve quality without having to actually create a perfectly smoothed or textured surface with polygons.

I believe 3DS 4 was released in 1994. While it is technically a 2D game, Donkey Kong Country came out that year and its 2D graphics were images of 3D models. That year also saw the release of System Shock.

I don't really wish I was alive back then. I'm glad computers are more capable now and that almost anyone can begin to work in 3D modeling. 

***

Devlog 2 - September 15th:

3D graphics are made up of triangles because they provide a definite shape of a plane. With only three points, you can calculate the exact position of a plane no matter how it is rotated and you can only generate one plane from those three points. A quad would not define a definite plane and would allow for strange warped shapes.

In a painter's algorithm, the computer draws every object in the scene by starting with the furthest object from the viewpoint and completely drawing it, and then continuing on to each other object in the order of furthest to closest. A z-buffer instead creates a matrix of all the pixels on the screen and goes through each object and checks that pixel in the matrix. If it's closer than whatever other object has already been stored in that pixel, it is overwritten.

A nearby surface would be the print bed of my 3D printer. It's normal in a Y-up system would be (0,1,0) because it is a flat horizontal surface.

I never actually knew what anti-aliasing was. It makes a lot of sense and I knew that things were smoothed liked that but I guess I never knew the name for it.

***

Devlog 1 - September 8th:

To me, the most interesting roles described in "The Door Problem" are probably the creative director, designer, and writer. They just seem to align with my personal interests than any of the others. I'm a big fan of being in charge of thinking about how the player will actually interact with the game and how each element will affect them.  

_Which element do you think would effect them the most?  The writing?  The design? The feel?_

I was most surprised by the inclusion of the less game design related parts of the project like the player, legal and those type. I forget sometimes about what those parts of the process and how important they are.