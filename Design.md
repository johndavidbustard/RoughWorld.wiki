## State to describe an instance in time (information that can be sensed by a machine, i.e. not mental state)
* Rooms
* Portals (that link rooms)
* Items
* Character/Item state (necessary to explain human behaviour, e.g. hunger, cold, dirty etc.)
* Poses or characters or items
* Sounds
* Statements (things people say)
* Digital objects and actions (like objects but within a computer e.g. programs, actions 'like saving' etc. where a person's pose is not that informative but a computer could infer activity from looking at a screen or running some monitoring software on the pc/phone etc.)
* Larger scale groupings e.g. buildings and garden etc., residential block, city centre, city

## Properties of items that might affect how they are used (material made of, temperature etc.)
* Relations between items (e.g. spatial, such as ontopof/under infrontof/behind)
* Actions (which link poses together and could have motion captured animation)

## Physical representation and Language representation
Games and other simulations have simple abstract representations of named classes of things with relations between them. They also have mathematical physics simulations where things have precise positions, rotations and volumes in space that are used for rendering a scene and simulating physics. Ultimately the objective is to have multiple examples of each item, pose, etc. in different representations that can be used to create both a abstract name-relation representation and eventually more realistic physics simulations or images/sounds. When examples of items/poses etc. are stored they can be expanded with references to other representations.

## Example states (real examples used to teach an AI to enable it to predict hidden information from partial information it has sensed in the world)
For example a real example of a real room with all the objects in it and their state
An AI could use this by using computer vision to detect a few objects e.g. a cooker and a cupboard and then guess that this is probably a kitchen and that the cupboards might contain crockery and that the kitchen was a room in a house.

## Stories (real examples used to learn how to predict what could have happened in the future or what might happen next and thus how to make plans)
State 'movies' describing real examples of human activities, in terms of changes in state and poses of characters
For example in the kitchen case an AI could guess that people within it might have relatively empty stomachs and were about to cook or eat food. 

## Stored in a scalable format that can be easily read by a computer and understood by a human
The output of this project is both some software and a set of data. The goal is that the data is structured in a way that others can use it to build AI programs using it and that it can be added to with the least effort. It is important that people can use the data even after everyone who worked on it is no longer involved
We want to create a simple human and machine readable format for this information in terms of folders for categories and then a folder for each class of thing e.g. Door, cup etc.
There should also be some metadata for the named thing to enable it to be linked to other knowledge representations in the form of text files with properties name=value on each line

In each folder we want example real sensed instances of a class e.g. images of real doors/cups etc.
Each example should have a text file with metadata information which might include specific properties of that instance
Examples could include game-like assets e.g. 3d model examples of each (with associated metadata) or sounds, joint angles for a pose of a person etc.
The project would be 'finished' when all objects and human activities were defined and had sufficient game assets to create a photorealistic virtual simulation of them and their use. As with Wikipedia this is a goal that will never be reached but it can be worked towards in a reasonable way with useful intermediate results.

## Generalisations of states/stories
Many terms and concepts in english refer to a generalisation e.g. Kitchen
A kitchen is not a specific thing but a way of referring to any room that has certain items and is used by people in a certain way. In our minds we generalise from a set of real examples to produce these concepts
A lot of learning is grouping specific examples to produce a general concept
Planning and recognition can then use these general concepts
There are many ways of creating generalisations, some are automatic and some are manual and it is an active research area to find effective ways of doing this. 
The main objective for this project is to define generalised concepts used in language and to represent them in a game like way with specific examples so that other people can build AI systems using this information.
We may create some simplified AI programs to demonstrate how this can be done but the main focus is on describing the world and the objective of the AI rather than necessarily solving the whole problem at once.
In addition to classes there are also adjectives which are assessments on an aspect of a class  e.g. a tidy kitchen. These don't have their own classes but are properties or tags that might exist in the metadata of instances of a class and could be used to create an automated judgement of the class when it is sensed.
There are two main methods of generalising:
* Identification of a class or property
* These are basically functions that take a state and return whether or not that represents the class e.g. is a room a kitchen
* Generative model of a class possibly with a property
* Generative models are very useful, they take parameters as input and produce specific instances of a class (like procedural levels in a computer game)

Existing academic datasets like this one represent these models by defining challenges (sometimes with timed competitions) where academics try to produce algorithms to recognise or generate instances of a class e.g. identifying which images are of kitchens or creating a scene that looks like a kitchen or creating a plausible human activity in a kitchen etc.. As part of defining classes and instances of classes we would also like to identify challenges that would reveal if an AI system had successfully created a model. Taken together these challenges are like our 'Turing Test' for common sense understanding of the world.