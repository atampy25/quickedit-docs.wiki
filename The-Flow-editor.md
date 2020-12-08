# The Flow editor
The Flow editor is very powerful, allowing almost any objective you want to be created. However, it can be difficult to understand for new users. This guide explains how it works and gives a few examples.

## States
The Flow editor starts off with a single State called "Start". "Start" is a state that the Hitman 2 engine automatically starts running at the start of the game.

States are like modes for your objective. A single State is active at any point in time. Events and Timers only run when their State is active. For example, if you wanted to start a 60 second timer after the player trespassed, you would use the following configuration:
![A Flow configuration](https://hitman-resources.github.io/doc-images/4.png)

When the player trespasses, the objective transitions to the "TimerState" State. Rather than listening for the player trespassing like the "Start" State, TimerState starts a 60 second timer, after which it fails the objective.

## Events
Events 'listen' for when events happen in-game. If the event they are assigned happens, they run through any Listeners they have, checking any Conditions they are given. If those are also true, the Listener performs the action it is given. As soon as a Listener is satisfied, the Event stops running and performs the action.

![A Flow configuration](https://hitman-resources.github.io/doc-images/5.png)

## Listeners
Listeners are connected to Events, and have Conditions and an Action. If all conditions are satisfied when a Listener is activated, the Action is run.

## Timers
Timers are a simpler kind of Event. They trigger their assigned action as soon as the amount of seconds they are assigned passes. To restrict a Timer from starting automatically, connect the timer to a separate State and transition to that State when you want the timer to start

**Note**: A timer connected to the Start State starts running as soon as the intro cutscene begins. To have it start when the mission begins, like in escalations, connect the timer to a separate State and transition to said State on the event "Mission began", which triggers when the intro cutscene ends.

## Actions
There are three kinds of Actions: Complete, Fail and Transition nodes. Complete and Fail nodes complete or fail the objective, with Transition nodes transitioning the objective into their assigned State.

## Conditions
Conditions specify whether an event should perform its action based on certain characteristics of said event. For example, instead of wanting to complete an objective when ANY person is killed, you probably want a specific person. The Condition in this scenario is one comparing the Repo ID of the person killed to the Repo ID of the target:
![A Flow configuration](https://hitman-resources.github.io/doc-images/6.png)

The `$convert_repo` in the picture above is a special function which converts whatever you put in to its Repository ID. `Silvio Caruso` is converted to `0dfaea51-3c36-4722-9eff-f1e7ef139878`, his Repo ID.

## Logic
Sometimes you might want to specify multiple conditions. This is done with Logic nodes. For example, you might specify that the player has to kill Silvio Caruso with an unsilenced weapon. You would do that by connecting an AND node to the Event and connecting both the Repo ID condition and the Unsilenced condition to the AND node:
![A Flow configuration](https://hitman-resources.github.io/doc-images/7.png)

**Warning**: Do not connect multiple conditions directly to the Event. Only one node is allowed to be connected to the Event's Condition slot.