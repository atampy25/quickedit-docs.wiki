# Tutorials
This houses tutorials to help you through the basics of QuickEdit.

## A simple mission
This tutorial will walk you through creating a very basic mission in QuickEdit - a version of World of Tomorrow, but pacifying De Santis instead of killing her.
Let's start!

First off, we need to set up the mission. Click on Mission Configuration to access the core mission settings.
![A screenshot of QuickEdit's Mission Configuration area.](https://hitman-resources.github.io/doc-images/1.png)
Here you can edit quite a few things - most of them self-explanatory. Refer to the Mission Configuration docs for more info.

Once the mission is configured, add an objective. Set it to Kill, then type Silvio Caruso for target and don't touch anything else.
![A screenshot of a kill objective for Silvio Caruso.](https://hitman-resources.github.io/doc-images/2.png)

Then, create another objective. This time, set it to Flow-based. Add a new Event node and set it to `Player pacified NPC`. Then, create a Condition node with its `Equals` value set to `$convert_repo Francesca De Santis`. `$convert_repo` is a special function that changes everything after it to a Repository ID. Finally, add a Complete node to complete the mission when the requirements are met. Link all of the nodes together like so:
![A screenshot of a Flow-based objective for Francesca De Santis.](https://hitman-resources.github.io/doc-images/3.png)

Type an appropriate title for the objective in `Objective text` and press Create Objective.

Now hit Save Mod. If everything is right, you should be given a dialog for where to save your .rpkg file. Load the rpkg up, and your mission should be in game!