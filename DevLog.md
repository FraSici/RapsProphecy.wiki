11/10/2022
Here we go, let's start this devlog. I guess it's been a long time coming and rather late on top of that.
Why making a devlog? I had a kind of serendipitous moment at work. It's been the end of an intense period during which I joined a task force
to try and fulfill a tight requirement in time for a deadline (do you really want the details? It's bo-oring). In this task force, a colleague from
the R&D department worked with us. I already knew her during back when I was doing my internship and I enjoyed having her on my side to solve these issues.
By the time she finished her mission period, she had to file a report summarising the activities she performed; she was kind of hesitant because according
to her, the bulk of the activity consisted in "listening to the other engineers discuss of possible solution and throw a phrase in there once or twice".
Notwithstanding the fact that it's not true, she concretely helped us with some tools developed in her department, I explained that even simply the act
of expressing a fresh point of view and asking questions, no matter if naive or not, still helps reasoning and making the gears in my head turn.

It is kind of true though that many times the "discussion" involved me talking to myself out loud and listening to the answers as an echo. I then thought
"why not do the same when I work on my game?", sadly I do not have anyone whom I can talk to when it comes to game development (except for all the people
and cats on the internet). Putting thoughts to words also helps expressing concretely about the issue your are facing, visualise it. Asking the right
questions is already a hint towards the solution!

What is the problem I am facing now: UI. I hate UI. But good UI is amazing. It all boils down to a bunch of menus, but sometimes developers manage to 
properly disguised them as if they are a continuity of the game itself and not just a dull list of elements with anonymous beeping sounds. Imagine a 
FPS game where accessing the menu is represented by the character looking at its high-tech, holographic wrist watch (or a pocket watch for a more 
steampunk vibe). Dead Space has been praised for camouflaging its HUDs and UIs for how they are rooted in the environment itself. On the other
side of the spectrum there's plenty of examples, the first that came to mind is the whole lot of menus in Final Fantasy VIII. navigating through them 
always felt like a great hassle, even though I loved the game. Still, how much effort should one put in something that should be considered "ancillary"?
In my humble opinion, it depends on 1) how much resources do you have to invest in this, obviously, and 2) how much time will player spend in these 
menus? Are they an integral part of the game experience? Just a window to tweak the settings? Is there an inventory displaying all the cool stuff that
the players found? And how exactly will the players would interact with this stuff? 
I try as most as I can to abide by the rule "if it is worth doing it, it is worth doing it well", and since I am working alone and creating everything
from scratches, my resources are infinite! (or Zero! Let's look at the bright side though), I want to try and make something pleasant.

The features I would like to have are:
	- It does not have to break the immersion in the game,
	- It is mostly used to store notes, like a diary of the adventurer,
	- So far, I am even questioning having items, don't see the purpose,
	- Same idea for the skill trees, the evolution is handled by implicit parameters, the player does not need to know them,
	- Perhaps a main page resuming the situation (to be confirmed)
	
	Let's take every point one by one: I do not want a simple scroll down, rectangular menu. It looks really bland. The overall feel of the game should 
	reflect the awe of wandering on an unknown land and at the same time escaping from shadows from the past. It feels to me that pausing the game to stare
	at a wall of text will break the spell. First idea that popped-up: The character opens their diary. It does not break the wheel, but I think it goes
	in the right direction: Despite the latest turn of events in the adventurer's life, they are still a scholar and an explorer in the first place. 
	It goes without saying, then, that a notebook in the bag is a must, in order to record the new phenomena they will witness on their path.
	
	I have already seen this kind of exploit, camouflaged as grimoires, scrolls, maps and whatnot and I liked how they delivered, the important thing though
	is the transition between game time and UI time.
	
	29/11/22
	Where have we been? The barebones of the UI are now in place. B-A-R-E but still working. After a small stint playing around with a large boss prototype,
	I decided to check if the cutscenes I had in mind have a nice visual effect, like the one I have in my head. Coming from drawing comic books, I wanted an
	outlet in which I could just be free to draw without constraints related to game design. The idea is a simple slide show, a series of hand-drawn panels,
	some music in the background, some element of the image slowly moving to give a bit of a dynamism. The draft cutscene does its dirty job. The issue(s) arrived
	when I wanted to inject it in the demo: A typical sequence would be
	
	1- The player approaches a trigger zone (before a boss fight)
	2- The trigger starts the cutscene (created with Timeline)
	3- The game is paused
	4- The cutscene runs to its end
	5- The game resumes
	
	It was funny then, seeing how, once the cutscene ended, my player was already on the brink of death, the boss pounding on him for a good full minute!
	The discussion in my head about how to fix this issue led to two possible alternatives:
		1 - I find a way to pause the game without pausing the cutscene
		2 - I create a dedicated scene for cutscene(s), load it and jump back in the previous scene
		
	At first, I thought option 2 more viable, load the scene and get back there. However, something told me I was missing something... Yup, how do i get 
	back to where I was when I first loaded the cutscene? That is, how the hell do I save my game?
	Saving the game is indoubtedly something I always had in my mind but never really faced. What is the best way to save my game?
	Should it be automatic? Then I should be careful about pacing the autosaves and especially avoid soft blocks here and there, don't want my players 
	stuck in the island (I mean, I do, but still able to roam free within the boundaries of the island!).
	Simpler still would just be let the player save whenever he pleases. There would be the problem of save spamming then: Maybe they would reload ad infinitum 
	in order to get some optimal outcome. In truth I do not fear this that much, I do not foresee that many situations requiring luck or anything as such.
	The underlying question however is how to technically implement the saving system.
	What are the information to retain?
	
	Scene: The current and previous one.
	
	Player: I would need its position, inventory (at least the notes, perhaps nothing else will be required, health potions?), aspect of choice, EXP (intended as progression with the 
	aspect currently equipped); do I need to store its health? How do I want the player to recover health?

	Enemies: I don't mind a respawn of enemies, but maybe I need at least to get rid of the ones killed in the current zone occupied by the player. Bosses if killed have to remain dead, clearly. Also, since they may spawn randomly, the dead/incapacitated ones should be taken out of the list of available invasions.
	
	Items: Notes, health packs.. Do I want anything else? I got kind of tired of all of the useless items in videogames. Funny idea/parody: Let the player find a mortar/crafting kit, with a description like "I do not even know what to do with this" à la Bloodborne shields!
	
	Decisions: This might be tricky. I'd love to give the chance to players to spare the bosses and also be mindful of how they interact with the wildlife. I was considering using a scoring system to measure the outcomes based on how much stuff do you kill and also a separate counter to establish the 
	reactions of the flora/fauna. A cool trick would be to create separate scoring systems, one for each group of animals/plants/others. Each group element will take a decision by looking at the score in its group.
	If the score is high, a defensive response will ensue. If low, a natural behavior (still potentially negative if aggressive by nature). The score will then be compounded into one to have an overall kill count. Hey that is nice!

	Another thing I want to investigate is how to take a snapshot of the scene and use it as icon for the save data, so cool!	
	
	06/12/2022
	Ok I also managed to make the enemy pick from a set of weapons so that it can change attack randomly (I guess I could even make so that it follows a random sequence, might be interesting).
	There is no way around it, gotta make the save system. Looking at a tutorial online I saw that an interesting method to do so is using the "observer approach": Simply put, there is an obserber that sits in the background while the game runs; as soon as something that it should be aware of occurs, it takes note.
	Easy! I could just create a static element always present that will look at some data and upon calling a Save method, it would store such data and convert it into a file to be saved. Then, if I want to load, I would call a Load method so that the saved data will be retrieved and plugged in the game and replace the default
	data. The tutorial I mentioned relied elegantly on ScriptableObjects, teeny tiny things based on a C# script that persist in the game, similarly to a static object. You can then program them however you want and each acts as a blue print for an actual in-game object.
	For instance, I could say that the player's health is based on a float value; now, this float value could be stored in a ScriptableObject, let's call it "PlayerHealth". PlayerHealth in its turn is based on the ScriptableObject class "Float"; this class stores a default float value and a "stored" value: At the beginning of the session, the game will look at the stored value first, if it has been updated (i.e. I saved a former value in it), it will update the health of the player with the updated value, otherwise it will just set it to default. Very strong stuff!
	The ability to code whatever you feel like in the ScriptableObject class allows lot of flexibility, but for my current situation, a simple system of default and updated values should suffice.
	The issue I am faced with, is one of inexperience, let's backtrack a bit. Sometime ago, I managed to build a demo of my game, very ugly but with almost everything I wanted. I proceeded to show it to a friend who happens to be master student in game development and well, he said that indeed it was working, but on pretty unstable bases. In a less edulcorated traduction, it was built like ass. The code overall looked like a Frankenstein-ish product made of heterogeneous parts glued together to give the apperance of unity but really lacking an organic construction. If I would have stayed the course, I would have quite a few problems of modularity, corrections of past mistakes would have been tough as everything was weirdly interconnected. Unmitigated mess in short (but it worked!).
	After recollecting the crashed fragments of my pride, I trashed the demo and restarted from scratch. In truth the guy was kind and sweet when explaining me the issues, the drama helps my motivation. 
	A problem still persisted though: I have no experience. I do not know how to layout a solid foundation scripting-wise. I really wanted to do everything on my own, the idea of programming a videogame came from a wish to put to test my newly acquired programming skills.
	But after all, one can only learn so much as a self-taught. This led to the compromise that yes, I will do MOST of the game on my own, but at least I will base it on a solid foundation. After a short search through the Unity asset store, I've found what I was looking for: MoreMountain's Top-Down Engine. The asset consisted of a bundle of content reproducing, as the name suggests, an "engine" for top down 2D and 3D games. It is nothing short of wonderful: Meticolously scripted, with many (maaany) features already built in and ready to use, but barebones enough to allow me to play around with my scripts. Caught two birds with one stone, since not only I have the solid base I was looking for, but also let me give a peek behind the curtains and see how a game's scripts are properly written (as far as my understanding and mastery of scripting goes at least, but they look pretty darn proper to me!).
	Considering that I built back all the demo in less than one year, after learning the ropes of the Engine, I am satisfied. 
	
	Back to now: The problem is that in order to not diverge too much from the programming philosophy of the asset, I want to find the right way to seamlessly extend the existing classes of the Top-Down Engine while fulfilling my needs. A practical example: The first thing I want to try is to store the position of the player from the last save. I could have stored a simple transform, but a checkpoints system already exists in the Engine, so why not make use of it? This however results in investigating the structure of the scripts, see what is called where and thus where to act the modification.
	It truly is interesting and I enjoy it, but it is relatively time-consuming for a noob like me!

15/12/2022
Well, turned out that implementing a Save/Load system was not that complex, once I figure out how to create the database of parameters I needed to store. The solution was (drum rolls) Scriptable Objects, of course! In the end the amount of scripts I needed to extend was not enormous and it also helped troubleshoot some components I created, for instance now the boss cutscene does not necessarily play every time I fight the boss, I could create a record to play it only the first time. The Scriptable Objects I created could be divided in "records" and "values".
A record would be for instance a Boolean value, related to anything really: Is boss XX dead? Had the cutscene been played already? Another example of record is a string, for instance the name of the current Scene the player is in, or the nature of the player's power-up (spoilers alert!).
Values instead are just what I just said: numbers. A vector 3 value could be the player position, a float could be the experience, an integer the amount of something discrete or a score.
By documenting a bit about scriptable objects I realised that among the vast ocean of information that is Game Development, static classes are somehting that I am not exploiting that much. I should keep that in mind if the need arises. What is a static Class? Concerning Game Development, it is something that persists throughout all your project, in a few, potentially insufficient words.

The save system is done then! What's next on the menu? This last achievement determine the end of Phase 2 of the demo creation. Phase 3 is supposed to give a polish to everything to make the demo more visually appealing and conveying a crisp feel. This in my head meant that the core of the game would be finished and I could have moved over to the artistic side, my favourite. Is the core complete then? Sadly, no. The ToDo list I devised for the different phases stemmed from what I thought were the most important feature the game should have. As you go on to develop stuff, however, you realise that there are many little things that you considered secondary, not too complex or simply neglected. Some of those remain little and simple or negligible, others reveal themselves as a more insidious obstacle to overcome. The beast I am confronting now is how to let my enemies attack with combos. It was a secondary issue in my eyes because in the base asset I use, there is already a Combo mechanic ready to use for the player, so I thought "What would it take to extend it to be used by the AI? Perhaps it is even already implemented!". But Murphy's law came to bite me in the butt. The mechanic is indeed kind of applicable to AI, but only for certain kind of attacks, i.e. melee attacks. It does not like very much to deal with ranged weapons using projectiles. The problem seems to be related to the fact that the script cannot initialise the Pool from which to draw the projectiles that will be instantiated.

10/01/2023
New year, same resolutions! The christmas holidays put a brake on my gamedev activities and the wish to release the demo by 2022 flew out of the window with my physical conditioning, thanks southern italian cuisine!
Staying far from the project at least let me do some refresh and now I am back at it full speed. There are still some features that are missing and that will consitute and important part of the game, first that comes to mind is a combo system for the AI, but the list goes on. Regardless of the things to do, I decided to put on hold what is still there to do in order to polish what I already have. The focus is on the visuals, and I waited for it a long time. The objective is first to redraw all the sprites for the main character, then I will create a bunch of more diverse enemies, each with different attacks of sort, followed by the re-design of the first boss. Once the cast is ready, it will be time for the environment, which I find to be the toughest challenge from my perspective.

Let's say that my artist side is, and never will be, happy with my end results, that best I can get is "acceptable", however I can at least say that the base characters are easily identifiable and aren't an eyesore. When it comes to environment though, the first adjective that my world ispires is ... Dull. 
I am working with Unity Tilemaps together with some irregural elements drawn separately. This creates the first source of dissatisfaction: Despite the constraints of pixel art, you can still aspire to simulate complex geometries and intricate forms, however with square tiles I find myself severely limited in conveying much. Yes I can create pretty enough textures and diversify them, however seeing square angles in a natural environment makes me uncomfortable. 
The workaround I am considering is to still base the level on tilemaps, but create ad hoc drawings for some iconic environments: The vast and continuous land of a desert will be rendered via tilemaps, whereas the borders of the small oasis within will be drawn on a separate set of sprites unique to the oasis. If I am not sold on this solution is simply that as with many other things I fear to overuse it and thus delay the project because I end up drawing every little thing separately.

17/01/2023
The redrawing of the sprites is still going on, despite delays and distractions popping out everyday like Mario's mushrooms from the mistery boxes. The basic sprites for the main character are done, must say I am rather happy with the result, especially as compared to the previous set. Most of the work right now is geared toward fine tuning the animations of the attacks. The attack placeholder was a bland straight punch with a red overcoat of the arm, the objective now is to make a neat 3-hit sequence. This kind of attack should be kind of the base for all the core combat mechanics of the game, as it is the most straightforward to pull off. This means that the animation should be on par, does not have to bother and at the same time cannot be something too flashy. My haphasard approach to create the sequence is:
1- Imagine it in your head: This, I basically do again and again without getting tired, and I did indeed daydreamed about it too many times. In the end, the initial power will be represented by the main character in the form of a "liquid whip that can solidify".
2- Define the scope of the attacks: Should it be slow, screen-wracking onslaught? A flash combo that lets float like butterly and sting like a bee? From this many aspect of the animations derive, such as the length of each part of the animation. I watched a video once in which they described in a wonderful way how an attack animation could be divided in 'anticipation', 'attack', 'follow through'; these were not the actual names used in the video, I forgot them but the idea is that there is a first part of preparing the attack, a middle part in which the attack is performed (and when game wise the damage is inflicted) and a final part during which the character recoils after the attack. A fast attack would have an almost non-existent first part, whereas a powerful attack would normally take time to charge. Of course this is nowhere as to be a sacred rule, for instance I could imagine that some incredible sorcerer could use a tremendous light-speed blast that leaves them out of breath for a while, and here a fast powerful attack. The important is to balance it: If it is a giga-powa-super-fast attack that does not have any recoil, what does prevent the player to spam it ad infinitum and crush through the game? If it is this powerful, either you need to prepare for it, leave you temporarily incapacitated or both! 
The end decision, in line with a whip kind of weapon, is to have it place somewhere in the middle, balanced for a starting style. The attacks will have a small amount of frames of anticipation and a little bit of follow through. 
3- Start with sketching each main pose: This is optional according to the complexity of the animation in my opinion, but in short, before delving in color and composition, just try and make a stick-man figure in the positions that you are aiming for, just to see how the translate in pixel format. I personally think this to be a very helpful step to visualize before hand some issues before having committed too much time in the animation already. Since I am not very wise, I cannot even manage to follow my own suggestions, I always get to step 4 after 2 minutes!
4- Start drawing! Usually my approach is to find the most "telling" view and see how I like it. I decided to start by animating the whole combo with the character facing right. Due to my limited time (sadly) I will use this same animation also for the left-facing attacks by simply mirroring each frame vertically. This means that I roughly get to see this animation twice as much as the animations for the attacks facing up and the ones facing down, therefore these ones should be relatively prioritary, "telling" as I said before. 

After roughly five hours of work I managed to finish the side attacks animation and being happy with the end result (I especially like how the liquid whip retracts in the sleeve after the attack). I think that this is the first animation I've done that I consider very close to the final product, something that could show in a demo. For sure it is the most complex animation I have done so far, so I have some debriefing remarks:
- The approach I use to animate when dealing with a series of poses is to separate the parts of the body (body intended as ensemble of the figure, we could be talking of human bodies as well as, I don't know, a jelly-beans-filled fountain) in as much layer as I deem necessary; this helps me keeping things tidy, defining what is in the fore-ground, middle-ground and back-ground and respect the conservation of surface of each part. This method is quite effective for static images or for animations that involve minimal variations. The variation of the sprites in the idle animations boils down to some part going up and down, to simulate breathing.
Using this same approach for a more dynamic and evolving animation seemed to me more time consuming that it could have been. An other important plus value is that if there is a mistake in one layer, it is more easily fixable and especially you lose less information as you go on with the drawing. On the other hand though, I was thinking that each sprite only has a few elements that need to stand out and be precise, opening then more possibilities to a more sped-up drawing with fewer layers, one containing the main bulk of the sprite and some more containing the details. 
In this way, instead of creating layers for arms, legs, clothes, chest and head, I could have had simply created an upper body, lower body and head layers. In this case, the head layer would be the one containing the most detail, as the position of the face and its features change during the movement. I will try this alternative with the next attacks, facing down!