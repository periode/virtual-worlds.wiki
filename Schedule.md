# outline

  - [1 - introduction](#1---introduction)
  - [2 - ways of worldmaking](#2---ways-of-worldmaking)
  - [3 - environmental storytelling](#3---environmental-storytelling)
  - [4 - responsive spaces](#4---responsive-spaces)
  - [5 - design approaches](#5---design-approaches)
  - [6 - idea presentation](#6---idea-presentation)
  - [7 - procedural rhetoric](#7---procedural-rhetoric)
  - [8 - network embrace](#8---network-embrace)
  - [9 - framing and presenting](#9---framing-and-presenting)
  - [10 - testing and feedback](#10---testing-and-feedback)
  - [final - presentations](#final---presentations)

---

## 1 - introduction

__prelude__

- read a couple of the sections from italo calvino's [invisible cities](https://github.com/periode/virtual-worlds/blob/main/resources/readings/calvino_invisible_cities.pdf). pick one or two and write down why you liked it, highlighting the *main idea* of the city, and how it's concretely manifested (in its architecture, practices, location, social groups, etc.).

post your responses on [the discourse topic](https://discourse.imany.io/t/vw-prelude-1-invisible-cities/285)

__topics__

This session will introduce the themes, tools and structure of the class. The lecture will initiate discussions about the role of fiction, imagination and society.

- class overview
- example projects
- first exercise: **real world fiction**

__technical__

- Recap of Unity
- Getting to walk around in a first-person view.

__homework__

Get up and running in Unity. Start by having a flat plane and a camera that allows you to move around. You will need to parent the main camera to a GameObject, and then add a script on that GameObject which will make the GameObject move and look around.

- (normal) be able to move up, down, right, left and rotate around. Use `Transform.Translate()` for movement and `Transform.RotateAround()` for rotation.
- (extra) add a camera control with the mouse, and use a `CharacterController` component for more realistic movement.

## 2 - ways of worldmaking

__prelude__

Think of a story from your respective communities: which are the dominant narratives? which are the hidden ones? what are some exhibits that one could show in order to support the hidden narratives?

[post your responses on the discourse topic](https://discourse.imany.io/t/vw-prelude-2-hidden-narratives/293)

__topics__

This session will introduce the concepts of worldmaking, fiction and diction. By exploring the difference between poetics and aesthetics, we will develop a better grasp of how form and content can give birth to meaning in spoken, written and visual media.

- worldmaking
- fiction vs. diction
- literacies (visual, textual)

__technical__

- Importing external assets in Unity.
- Working with images, sounds and models.

__homework__

The point of the homework is to focus on gathering media elements, building on the concept of visual literacy. Start by gathering media elements (images, sounds, 3d models, videos) related to your hidden narrative discussed in class. Then, lay them out in Unity using Sprites, Objects, VideoPlayer components and AudioSource components such that they can be inspected by walking around with your character controller made in your previous homework.

- (normal) add images as sprites, 3d models and sounds. include one image that you've modified with Photoshop to create a "fake evidence".
- (extra) add multiple sounds, pipe them into unity's audio mixer to fine tune a soundscape

## 3 - environmental storytelling

__prelude__

find a random place on google maps (e.g. [https://random-ize.com/random-map/](https://random-ize.com/random-map/)), pick a space and create a story out of it:

- imagine that something crucial in a group of people's lives happened here, but all traces of it have been cleaned up. describe what happened, what was cleaned up, and describe what new elements could be added/built in order to highlight this past story.

post your responses on [the discourse topic](https://discourse.imany.io/t/vw-prelude-3-environmental-storytelling/294)

__topics__

This session will focus on how spatial design can act as a communicative tools, building from techniques of level design, environmental storytelling and emergent narratives. We will examine how physical structures, objects, negative space, scale and lighting can express both emotions and histories.

- environmental storytelling
- psychogeography
- images of the city
- scenography

__technical__

- Prefabs, transforms and instantiation
- Animations

__homework__

The point of the homework is to think about expressive spaces (spaces that are based around an idea, around a concept, a symbol), as well as about game objects, movement, manipulations in unity, and moving around, camera, etc. Depending on the idea/concept/symbol/emotion you choose, think of how big the rooms should be, how they relate to each other, what colors are the walls, whether you can see outside, whether you can access them easily, etc.

- (normal) build a 3D environment using only primitive game objects, building at least 3 different "rooms"
- (extra) create a prefab from a group of parented GameObjects representing a "pattern" of the chosen idea/concept, and instantiate them across the space.

## 4 - responsive spaces

__prelude__

Think of a time you've interacted in a museum. What kind of interaction was it? With what? How did it contribute to your visit and experience? If the interaction was limited, can you think of an interaction which would have improved the visit?

post your responses on the [discourse topic](https://discourse.imany.io/t/vw-prelude-3-museum-actions/298)

__topics__

This session will focus on interaction as a means of storytelling. Whether by explicitly communicating concepts, by evoking emotions or by encouraging certain behaviors, interactions are an integral part to how one *exists* in the world. After looking at how interactions can be broadly categorized, we'll discuss how they augment existing spaces and objects, and how they reinforce our fictions.

- augmented reality
- implicit and explicit interactions
- poetics of interactions

__technical__

- Working with triggers and colliders
- Lighting in Unity

__homework__

The point of the homework is to focus on spatial interactivity and scenography: movement as a trigger and light/animation as a means of attention/persuasion.

- (normal) add one trigger to change the lighting of the scene/of an element of the scene. try to trigger emotions with light: is it dramatic? cozy? industrial?
- (extra) use additional Unity lighting elements (skybox, global illumination, environmental probes, camera post-processing) to further support your desired atmosphere.

## 5 - design approaches

__prelude__

pick one area of life and imagine alternatives to and developments from it by using [geoff mulgan's tools for creativity](https://github.com/periode/virtual-worlds/blob/master/resources/readings/mulgan_the_imaginary_crisis_web.pdf). pick at least three tools and write a couple of sentence about the situation that these tools would generate.

tools:

- *inversion* (invert a relationship between actors)
- *integration* (integrate other areas into your area)
- *extension* (extend the domain of your area to other actors, other areas, other times, etc.)
- *differentiation* (separate your area into sub-areas, for different moments, different groups, different places, etc.)
- *addition* (add one aspect, such as a technology, a belief, a group, which would change the dynamic of your area)
- *substraction* (add one aspect, such as a technology, a belief, a group, which would change the dynamic of your area)
- *translation* (apply the characteristics of your area to another area, and think of how both of these areas could change as a result)
- *grafting* (include an aspect of an area into your area)
- *exaggeration* (dramatically change one aspect of your area, making something completely dominant, or completely disappear)

possible areas of inquiry could include (but are not limited to): urban mobility, international mobility, voting, education, healthcare, leisure, sports, socializing, integration, bureaucracy, trade, ...

post your responses on the discourse topic - (upcoming)

__topics__

Since next week will be dedicated to developing your final project, this session will present ideation and brainstorming techniques for social imagination and worldbuilding. We will investigate how we can come up with new perspectives on over-arching narratives, and practice with short exercises.

- social imaginations
- presentation of imagination techniques
  - three horizons for the future
  - what kind of ancestors?
- diegetic interfaces
- in-class brainstorm session

__technical__

- Advanced scripting
- Working with UI

__homework__

The point of the homework is to come up with an alternative worldview (based on design exercise during class), and then to implement it exclusively through UI elements (no other gameobject than a flat plane, screen space UI and world space UI), in a roughly interactive digital collage. Some examples of worldviews-as-interface include [it is as if you were doing work](https://pippinbarr.github.io/itisasifyouweredoingwork/), [windows 93](https://www.windows93.net), or [papers, please](https://www.youtube.com/watch?v=TDD5OOAcTUg).

- (normal) use images and texts and buttons. you are expected to change the default fonts, colors and background-images that Unity provides.
- (extra) use additional interaction elements (scrollbars, dropdowns, toggles)

## 6 - idea presentation

__prelude__

Read the [final assignment](https://github.com/periode/virtual-worlds/wiki/FinalAssignment) page and prepare __two__ ideas for your final project, including inspirations and moodboards. Come ready to present and discuss them in class.

Think about how the future world differs from the current state of things: how is it differently weighed? is anything added or removed from it? are some things combined or split apart?

Think about how you explain the evolution of the situation between now and 500 years later? What are some of the landmarks? Some of the dramatic changes? What are some of the slower developments?

Think about some of the second and third order consequences of your proposed world? How would people, organizations and environments react and adapt to it? How would they react and adapt to those adaptations and reactions?

post your responses on [the discourse topic](https://discourse.imany.io/t/vw-6-ideas-presentation/302)

__topics__

This session will allow students to present their ideas for their final project, from the concept to the proposed implementation. Students will be encouraged to provide feedback to each other during and after the presentations.

- project presentations
- planning and production
- build systems

__technical__

- EventSystem
- Raycasting
- SceneManagement and Building

__homework - final project__

- Write down a list of all the assets you would need to communicate the story of your world (images, sounds, 3d models). Note which ones you probably expect to find after some research, and which ones you will probably have to create.
- Start planning out what you would need to do each day in order to conclude your project on Friday, including things such as:
- - laying out the environment (how many rooms or space, what kind of walls, lights, textures, decorations, etc.)
- - organizing the objects and exhibits (images, videos, texts to be written, audio to be played)
- - writing and describing what kind of interactions could happen

__homework - technical__

The point of the homework is to think of _subtle_ interactions, interactions of the gaze, at a distance. Implement some raycasting to change the scene layout or elements based on where the player is looking. Feel free to use this homework as a playground for an interaction you want to have in your final project. Additionally, think of what it means to *look at* something, whether it's inspecting, inquiring, staring, reacting, etc. Finally, *build your project to WebGL* and upload it to [itch.io](https://itch.io) to get familiar with the build process.

- (normal) one raycasting which allows you to change the state/behaviour/appearance of a game object at a distance.
- (extra) one raycasting which allows you to create a mark on another game object (graffiti, signature, sticker, etc.).

## 7 - procedural rhetoric

__prelude__

Layout the spatial environment of your world. Think of the narrative development: where does the visitor start, where do they go? Think of the overall mood of the space: what is the scale of the world, the color of the light, the skybox?

Build the result to [WebGL](https://www.youtube.com/watch?v=GrhZXEDxrFk&list=PLyQtZRmg0ogd2EDmaPrW6o7XmvTKCis5Q&index=8) and upload it to itch.io.

Post screenshots and the links to the build on [the discourse topic](https://discourse.imany.io/t/vw-7-spatial-layout-and-itch-io-links/303)

__topics__

Beyond strict written and visual media as conveyors of arguments, this session will explore how algorithms can be designed and implemented in order to suggest possibilities, courses of actions, and worldviews upon their audiences.

- procedural rhetoric
- morals and ethics in videogames
- seeing in a computer

__technical__

- Coroutines
- Messages and Events

__homework - final project__

Start laying out the media elements you will need to communicate your virtual worlds.

Where do you put images, text, [videos](https://docs.unity3d.com/Manual/class-VideoPlayer.html) and 3D objects? How are they grouped together to make sense? How are these groups representing some key aspects of the world the visitor is in?

During this process, which assets do you realize are missing? Will you create them yourself, or find them online?

__homework - technology__

The point of the homework is to highlight _distributed agency_, how some items might connect to others, using Unity's `Event` system. Additionally, the homeworks could be touching on the concept and possibilities of _emergence_.

- (normal) Create 30+ instances of one (or more) prefabs. Include an event listener script to listen for any interactions from the player and trigger a behaviour at that moment. Think of what are some common (and less common) collections of object we have around us (light bulbs in a warehouse, stars in the sky, several phones ringing, etc.)
- (extra) Explore emergence by adding *simple* inhabitants to the world, using [Flocking](http://wiki.unity3d.com/index.php/Flocking), as also mentioned in the [Nature Of Code](https://natureofcode.com/book/chapter-6-autonomous-agents/) tutorials. Think of why these inhabitants would be attracted to/repulsed by something in your world.
- (extra)(extra) dig into [ML Agents](https://unity.com/products/machine-learning-agents) for machine learning-powered inhabitants.

## 8 - network embrace

__prelude__

Think of a moment that you had online, in which you had an unexpected encounter online. What made it special? to what extent did you connect with someone? to what extent did you not?

post your responses on [the discourse topic](https://discourse.imany.io/t/vw-8-remote-interaction/304)

__topics__

This session will focus on the inclusion of networked media within spaces (both virtual and physical). From network art to the smart city, we will explore how connections, flows, distance and proximity can influence certain approaches of our world.

- networked art
- internets of things
- relational aesthetics

__technical__

- HTTP connections
- Multiplayer networking

__homework__

Continue making progress on your final project. Make sure that you include at least 10 different objects in total. Include some text UI, set in world space, and think of how you can make it diegetic.

Build and upload a version of your project to itch.io. Add your link to the build [here](https://github.com/periode/virtual-worlds/discussions/14). If you feel like your project is in a decent shape, reach out to the other section members, send them your link and have them test it!

## 9 - framing and presenting

__prelude__

Think of how you are going to present your project. What is the name of the museum/world? What is a two-sentence description of the world? Who's speaking? To whom?

Visually speaking, what are the dominant color palettes? What are some fonts you're interested in? What about one visual which would sum up your world.

Start to think of how you're going to be customizing and laying out your itch.io webpage.

Post your responses to the [discourse post](https://discourse.imany.io/t/vw-9-framing-and-presenting/306)

__topics__

This session will focus on building, publishing and presenting your projects. An artwork doesn't exist in a void; we will see how it is possible, and desirable, to display this artwork within a given context to facilitate the audience's engagement with the artwork.

- making an artwork work
- transmedia storytelling

__technical__

- Build process
- itch.io and webdesign

__homework__

Layout a simple `itch.io` page for your build. Think of which elements you can re-use from your 3D world to put them on the 2D space of a webpage, in order to keep it all as coherent as possible.

## 10 - testing and feedback

__prelude__

Put on the finishing touches on your project. Prioritize the remaining elements of your project, and get in touch with James or Pierre in order to address some last issues you might have. Upload the latest version of your project on itch.io.

__topics__

This session will be dedicated to presenting your projects to your classmates, incorporating feedback and perspectives into your virtual space for the program-wide presentations on Saturday. We'll also recap the class and discuss potential next steps.

__homework__

Finish your final project. Update it on `itch.io`, share the link, video and documentation on the Discussions page (link upcoming) and record a video of a walkthrough.

## final - show and tell

Project presentation to the whole program.
