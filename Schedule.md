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

- install [Unity](https://unity3d.com/get-unity/download) through the Unity Hub. I will be using version 2020.1.6, but you can choose any of the 2021 versions.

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
- (extra) add a camera control with the mouse, and use a [`CharacterController`](https://docs.unity3d.com/Manual/class-CharacterController.html) component and the corresponding [`CharacterController.Move()`](https://docs.unity3d.com/ScriptReference/CharacterController.Move.html) function for more realistic movement.

## 2 - ways of worldmaking

__prelude__

Think of a story from your respective communities: which are the dominant narratives, the one that seem obvious, and that everyone usually mentions casually? which are the hidden ones, the ones that you're don't hear about so often? what are some exhibits that one could show in order to support the hidden narratives?

[post your responses on the discourse topic](https://discourse.imany.io/t/vw-prelude-2-hidden-narratives/293)

Read [Geoff Mulgan - The Imaginary Crisis](https://github.com/periode/virtual-worlds/blob/main/resources/readings/mulgan_the_imaginary_crisis_web.pdf)

__topics__

This session will introduce the concepts of worldmaking, fiction and diction. By exploring the difference between poetics and aesthetics, we will develop a better grasp of how form and content can give birth to meaning in spoken, written and visual media. As a prelude to next week’s project, this session will present ideation and brainstorming techniques for social imagination and worldbuilding. We will investigate how we can come up with new perspectives on over-arching narratives, and practice with short exercises.

- worldmaking
- fiction vs. diction
- literacies (visual, textual)
- social imaginations
- presentation of imagination techniques
  - three horizons for the future
  - what kind of ancestors?

__technical__

- Importing external assets in Unity.
- Working with images, sounds and models.

__homework__

The point of the homework is to focus on gathering media elements, building on the concept of visual literacy. Start by gathering media elements (images, sounds, 3d models, videos) related to your hidden narrative discussed in class. Then, lay them out in Unity using Sprites, Objects, VideoPlayer components and AudioSource components such that they can be inspected by walking around with your character controller made in your previous homework.

- (normal) add images as sprites, 3d models and sounds. include one image that you've modified with Photoshop to create a "fake evidence".
- (extra) add multiple sounds, pipe them into unity's audio mixer to fine tune a soundscape

## 3 - ideas presentation

__prelude__

Start sketching out ideas for your [final assignment](https://github.com/periode/virtual-worlds/wiki/FinalAssignment): what kind of future would you like to represent? What technological, political, economic and cultural changes will your project document? Gather some visual references for how the world would look like, and outline some interactions that you would like to implement in order to communicate your point to the visitors of that world.

Think about how the future world differs from the current state of things: how is it differently weighed? is anything added or removed from it? are some things combined or split apart?

Think about how you explain the evolution of the situation between now and 500 years later? What are some of the landmarks? Some of the dramatic changes? What are some of the slower developments?

Think about some of the second and third order consequences of your proposed world? How would people, organizations and environments react and adapt to it? How would they react and adapt to those adaptations and reactions?

post your responses on [the discourse topic](https://discourse.imany.io/t/vw-prelude-3-environmental-storytelling/294)

__topics__

This session will allow students to present their ideas for their final project, from the concept to the proposed implementation. Students will be encouraged to provide feedback to each other during and after the presentations.

__technical__

- Prefabs, transforms and instantiation
- Animations

__homework__

The point of the homework is to think about expressive spaces (spaces that are based around an idea, around a concept, a symbol), as well as about game objects, movement, manipulations in unity, and moving around, camera, etc. Depending on the idea/concept/symbol/emotion you choose, think of how big the rooms should be, how they relate to each other, what colors are the walls, whether you can see outside, whether you can access them easily, etc.

- (normal) build a 3D environment using only primitive game objects, building at least 3 different "rooms"
- (extra) create a prefab from a group of parented GameObjects representing a "pattern" of the chosen idea/concept, and instantiate them across the space.

## 4 - environmental storytelling

__prelude__

Which virtual world are you deciding to work on? Post it on the discourse topic, along with the names of all people working on it, and any notable changes you've decided on.

post your responses on the [discourse topic](https://discourse.imany.io/t/vw-prelude-3-museum-actions/298)

__topics__

After presenting the ideas that you've decided to work on, this session will focus on how spatial design can act as a communicative tools, building from techniques of level design, environmental storytelling and emergent narratives. We will examine how physical structures, objects, negative space, scale and lighting can express both emotions and histories.

- environmental storytelling
- psychogeography
- images of the city
- scenography

__technical__

- Working with triggers and colliders
- Lighting in Unity
- UI - Basics

__homework__

The point of the homework is to focus on spatial interactivity and scenography: movement as a trigger and light/animation as a means of attention/persuasion.

- (normal) add one trigger to change the lighting of the scene/of an element of the scene. try to trigger emotions with light: is it dramatic? cozy? industrial?
- (extra) use additional Unity lighting elements (skybox, global illumination, environmental probes, camera post-processing) to further support your desired atmosphere.

## 5 - responsive spaces

__prelude__

none

__topics__

This session will survey how spaces communicate concepts in the traditions of installation art, exhibition design and architecture. This will provide us with a more theoretical and historical overview of attempts at manifesting ideas through constructions. A special emphasis will be on the interactive components of these works.

- diegetic interfaces
- ideas presentation

__technical__

- Advanced scripting
- UI - Advanced
- Unity Collab

__homework__

The homework is to come up with an alternative worldview (based on design exercise during class), and then to implement it exclusively through UI elements (no other gameobject than a flat plane, screen space UI and world space UI), in a roughly interactive digital collage. Some examples of worldviews-as-interface include [it is as if you were doing work](https://pippinbarr.github.io/itisasifyouweredoingwork/), [windows 93](https://www.windows93.net), or [papers, please](https://www.youtube.com/watch?v=TDD5OOAcTUg).

- (normal) use images and texts and buttons. you are expected to change the default fonts, colors and background-images that Unity provides.
- (extra) use additional interaction elements (scrollbars, dropdowns, toggles)

## 6 - procedural rhetoric 1

__prelude__

read [the rhetoric of video games](https://github.com/periode/politics-of-code/blob/master/assets/readings/04-modeling/RhetoricVideoGames.pdf)

__topics__

Beyond strict written and visual media as conveyors of arguments, this session will explore how algorithms can be designed and implemented in order to suggest possibilities, courses of actions, and worldviews upon their audiences.

- raycasting

__technical__

- EventSystem
- Raycasting
- SceneManagement and Building

__homework - technical__

The point of the homework is to think of _subtle_ interactions, interactions of the gaze, at a distance. Implement some raycasting to change the scene layout or elements based on where the player is looking. Feel free to use this homework as a playground for an interaction you want to have in your final project. Additionally, think of what it means to *look at* something, whether it's inspecting, inquiring, staring, reacting, etc. Finally, *build your project to WebGL* and upload it to [itch.io](https://itch.io) to get familiar with the build process.

- (normal) one raycasting which allows you to change the state/behaviour/appearance of a game object at a distance.
- (extra) one raycasting which allows you to create a mark on another game object (graffiti, signature, sticker, etc.).

## 7 - procedural rhetoric 2

__prelude__

Layout the spatial environment of your world. Think of the narrative development: where does the visitor start, where do they go? Think of the overall mood of the space: what is the scale of the world, the color of the light, the skybox?

Build the result to [WebGL](https://www.youtube.com/watch?v=GrhZXEDxrFk&list=PLyQtZRmg0ogd2EDmaPrW6o7XmvTKCis5Q&index=8) and upload it to itch.io.

Post screenshots and the links to the build on [the discourse topic](https://discourse.imany.io/t/vw-7-spatial-layout-and-itch-io-links/303)

__topics__

Continuing on the previous day, this session will have students implement a meaningful interaction which tells a story about their world. We will start by thinking of the design of the interaction, its elements and outcomes, and then work together to implement it.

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

## 8 - network embrace

__prelude__

Think of a moment that you had online, in which you had an unexpected encounter with either an individual, or a content, synchronously or asynchronously. What made it special? to what extent did you connect with somiteone? to what extent did you not?

post your responses on [the discourse topic](https://discourse.imany.io/t/vw-8-remote-interaction/304)

__topics__

This session will focus on the inclusion of networked media within spaces (both virtual and physical). From network art to the smart city, we will explore how connections, flows, distance and proximity can influence certain approaches of our world.

- networked art
- internets of things
- relational aesthetics

__technical__

- HTTP and UDP connections in Unity

__homework__

Continue making progress on your final project.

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
- guest lecture by [lucas gutierrez](https://lucasgutierrez.com)

__technical__

- Build process
- itch.io and webdesign

__homework__

Layout a simple `itch.io` page for your build. Think of which elements you can re-use from your 3D world to put them on the 2D space of a webpage, in order to keep it all as coherent as possible.

## 10 - class presentations

__prelude__

Put on the finishing touches on your project. Prioritize the remaining elements of your project, and get in touch with Enrique or Pierre in order to address some last issues you might have. Upload the latest version of your project on itch.io.

__topics__

This session will be dedicated to presenting your projects to your classmates, incorporating feedback and perspectives into your virtual space for the program-wide presentations the next day. We'll also recap the class and discuss potential next steps.

__homework__

Finish your final project. Update it on `itch.io`, share the link, video and documentation on the Discussions page (link upcoming) and record a video of a walkthrough.

## final - show and tell

Project presentation to the whole program.
