# Devlog 11
About Goose Game:
I try to make my script accessible to others, so when I wrote them I had left dedicated places/functions for everything that I think others might want to change. I think that works, except for variable that I don't know why I forgot.

At first I did not understand rigging very well; so the animation is terrible, and Raveena had to redo the enemy model. I think that's entirely my fault, and I hope now I that I know more, this kind of thing will not happen again...

_Sounds like you learned something new from the process.  Good!_

About Dead Space:
I like how he first made some rules to keep the project in one direction. I feel like that's something Dead Space 2 and 3 failed to do, which lead to them being...less focused? Maybe I will try to also make some rules for my project, so I will not make something entirely different (and probably much worse) than the original concept.

_I personally loved DS1, and found DS2 a bit too easy and compromised by upper-management to be more linear and fan-service-y._

I like any kind of development challenge. Probably the satisfaction of solving these challenges is the only reason I did not give up making bad games in high school. I think the most exciting part in game dev is when I have a challenge. I remember when I'm making a pathfinding system for my other project, I sometimes forgot to eat or sleep, just because it's so fun to make something I have no idea how to make. Maybe that's another reason I want to be a solo developer; that way I will have more dev challenges, which means more fun.



# Devlog 10
About goose game:
I'm feeling pretty well about this project. This week I figured out the overall structure of the AI behavior system. What I don't know about is 3D humanoid animation. I had only done 2D animation before and I guess 3D animation is on a whole new level...

About Darklands
According to the article, Darklands failed because it was too ambitious. Or, maybe it's because it was so ambitious that the team did not have time to make their innovative ideas enjoyable to the player?

About things I will change
I think that depends on how much the game cares about making money. If making money is its only goal, than I will probably change it to a flight simulator in middle age, so that the game will still have the same audience and market.
But if the game doesn't care about money that much, I will keep everything as it is. There are still people writing about Darklands 27 years after its release; I would say that's a successful game even though the it did not sell much.

_I think this is an interesting attitude, and it's shared by others who consider Darklands to be worthy of legacy status 27 years after release.  It all comes down to influence.  Some games are not great, by certain obvious metrics, but they're influential, and often in ways that their creators could never have predicted.  Hindsight is always 20/20._

# Devlog7
About Midterm:

- I'm glad that it's finished, but ultimately I'm not very satisfied. I should have spend a decent amount of time on puzzle design, but instead I focused too much on polish and the ending.

_I think with enough time and play-testing, you could polish this into something that will meet your standards, but I also imagine a possibility where your standards keep rising as you continue to iterate on this game._

About cloning:

- That depends on what's the definition of clone in the context of this class. Do we have to make a game that looks and plays exactly like another game? Or do we only need to clone the core system of the game and can freely add level design/new mechanics on top of it? If latter is the case, then I really want to make dark souls but with low poly abstract shapes, or Sci-fi Rock of Ages, or a roguelike version of Masters of Anima.

- But if we need to clone the game strictly, making our project be as similar as possible, then I think there is no game I really want to clone... Or maybe I should say I have no preference. I feel like genre won't really make a difference If I know exactly what a project will be like when it's finished.



#
_This scene is just so cool.  The idea of using skulls and bones as part of a material is extremely inventive and just makes me want to try doing that on my own.  Very inspiring.  Composition of the scene is great if the camera is fixed and the scene is static, but if this were an actual Dark Souls level, you'd probably be focusing on... the live skeleton(s) trying to take you down!  Lights in the level itself would mainly be used for guidance or ambience._

# Devlog6
https://polycount.com/discussion/211392/wip-catacombs-corridor

The designer is making a scene in a catacomb. For me, the interesting part is that he is making a lot of element with material, including the skulls and bones on the wall. I never know that material can be used in this way. He also got a lot of feedback about scenery. Someone said that the scene is too busy and there is nothing to focus on. looking through the progress I realized that the designer is intentionally adding or reducing elements to make the scene more clear.



# Devlog5
- I think it's the motivation part. I struggle with losing motivation a lot. Every 3-4 month I start a new project because I don't want to continue working on the previous one...I do think one of the reason is that I often feel "thankless" when doing those solo project, knowing that I still have a lot to learn so the projects I'm doing right now can't be anything good.

- About my midterm project:
The project I have right now is so different than the original concept. I prototyped a functional version of the survival game concept on Saturday, but I feel like it's not interesting enough. Also, I do want to make an action/platformer game that's not that system driven. So I take the "use laptop to change environment" concept and make a puzzle platformer in which the player can program every platform?
- I think this new prototype has even more problems. Right now the game feels more like a sandbox than a puzzle. Maybe I can change the programing part to simply changing gravity for each platforms to make it more like traditional puzzle game, but I do want to spend a bit more time seeing where this goes...
- In terms of progress, the framework is done, I can easily make some levels with what I have; my only concern is the puzzle design...

# Devlog4
- For the game jam steps, I think the most important one is step 4. personally speaking, I can only be motivated by projects that I like. If I start playing my own game and see the ugly graphics and clunky movements, I tend to lose hope on the project no matter how insane the idea behind is. So no matter I'm doing a game jam or working on a semesters-long project, I always polish my prototype as soon as possible to please myself in order to develop it further.

- For the midterm project, it's likely to be a survival game about game dev?
- The player will have to make games, draw assets, and play games, to keep their sanity and existence.
- Right now I'm imagine the entire game is happening on a laptop screen, and the gameplay is opening different apps to stay alive.
- Right now I'm using render texture for the laptop screen, as it's a completely new thing to me, but it has some issues with resolution and screen size. So maybe I need to find another way to make the screen. Maybe I'll use Canvas, but Canvas cannot interacts with light and shadow...I still haven't figure it out.


# Devlog3
- I think it's because rendering is an expensive process. And the software back then can not afford to render very often.
- It has a function similar to modifier in blender, which can duplicate objects in a pattern. It's also similar to the spin function. There is also smoothing.
- It's from 1994; Games: The Need For Speed, System Shock
- I can't answer that question, since at that time 3D modeling is probably something very advanced in terms of technology, and because of that I might have a different view on it.

# Devlog2
- 3 it's the minimal (and only) amount of points needed to decide a definite surface.
- Painter's algorithm renders each surface from back to front, while Z-Buffer renders each pixel according to the surface it is on that have the lowest stored Z value.
- the surface of my keyboard (that surface I pressed) is facing upward, which should have surface normal (0,1,0)
- I don't think the video explained texture mapping thoroughly. The process in the video can be done to individual surface, but the process can't be simply repeated for each surface if the texture is continuous. Or, maybe the texture image has already been processed and divided into small chunks to fit each surface of the mesh in advance. But then, how about those really wired meshed that cannot be flattened perfectly?

# Devlog1
Well, that’s one reason I don’t like the industry very much. I cannot “own” the door I contribute to no matter which role I am. I might be an environment artist modeling the door and then seeing it ruined by an animator with a different vision; or a programmer coding a door that I do not like, or when I personally do not think that doors should exist at all. I’m just not that motivated when I’m working on someone else’s idea or project. If that’s the case, maybe I can only be a programmer, as I think programmers only need to focus on the mechanical stuff like structure and system, but don’t need to put their souls into something that doesn’t belong to themselves.

_This is going into the project assuming everyone wants something different from a door, but what if everyone is, in fact, on the same page with it.  Then there's a shared mission and a shared sense of ownership.  But if you do really want to just code and design your own door from scratch, without assistance, that's a valid option - but not for the final project of this class._