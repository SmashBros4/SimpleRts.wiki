# Introduction
I will be going over a brief example of Unit Selection in RTS to ensure we're on the same page regarding how the system works and what kinds of feedback the user will be receiving.

# Specifically having a selection system and highlighting the units in some way to indicate which ones are selected
## I will be first talking about how users can see which units are selected and which ones aren't simply by noticing which units have some kind of highlight on them (selected), and which ones don't (not selected).

## One Unit Selected:
![StarCraft Unit Selection Example. Selecting a single thor out of 7 thors lined up.](https://i.imgur.com/1RThvVH.png)

Here we have a line-up of 7 Thors from Starcraft2 and we see that one Thor has a green highlight underneath it. This is the indication of the StarCraft 2 game of which unit(s) are currently selected. Note that none of the other Thors have green highlights on them. This indicates they are not selected.

## Two Unit Selected:
![StarCraft Unit Selection Example. Selecting two thors out of 7 thors lined up.](https://i.imgur.com/mza6Jnn.png)

This is just another image to further demonstrate what the unit selection looks like with two Thors selected.

# Combination of Unit Highlight that we talked about before and a bottom preview pane that shows you which units are selected.
## Now I'll be talking about a new aspect, the "Bottom Panel", that shows which units are present in your selection. This is useful if any number of units in your selection are currently outside your field of view.

## One Unit Selected with Bottom Panel:
![StarCraft Unit Selection Example. Selecting one thor out of 7 thors lined up. It shows a bottom panel that shows a thor icon.](https://i.imgur.com/iEHHWaW.png)

Here we can see the bottom panel. This is showing a detailed informational view of the unit "Thor". Here we can see many things like how many kills it has, it's rank, and more. And notice the green Icon above the green 400/400. That's the icon for the "Thor" unit.

## Two Units Selected With Bottom Panel:
![StarCraft Unit Selection Example. Selecting two thors out of 7 thors lined up. It shows a bottom panel that shows two thor icons.](https://i.imgur.com/QoL1nNy.png)

You'll notice here that we no longer get the detailed information view we had before. Instead it's replaced with a view that provides us two bits of information.

1. Tells us the type of each unit by indicating a different icon for each unit. (We'll see that in a bit.)
2. Tells us how many of each type we have selected by multiple instances of the same icon. For example, we have two units of type Thor selected so, correspondingly, there are two Thor Icons listed below. The amount of icons of a type shown indicates how many units of that type you have selected.

### Other Unit Type Icons
Before we get into the rest of the explanation, let's see some of the other unit type icons so we know what they represent.

#### Hellbat Icon:
![StarCraft Unit Selection Example. Selecting one hellbat. It shows a bottom panel that has a detailed view of Hellbat with it's icon, hwo many kills it has, and more.](https://i.imgur.com/mQc4MzE.png)

#### Hellion Icon:
![StarCraft Unit Selection Example. Selecting one hellion. It shows a bottom panel that has a detailed view of the Hellion with it's icon, hwo many kills it has, and more.](https://i.imgur.com/zprfFBJ.png)

## Multiple Units Selected with Multiple Unit Types with Bottom Panel:
![StarCraft Unit Selection Example. Selecting one thor, one hellbat, and one hellion It shows a bottom panel that shows one  thor icon, one hellion icon, and one hellbat icon.](https://i.imgur.com/DYjMuTO.png)

Now that we see what the icons are for hellbats and hellions, we can look at this final image. This is a better example of the first point I made of the information given by the bottom panel. Specifically the ability to see different unit types you have selected. As we can see with this image, we have three units selected on the bottom panel and if we remember the icons for hellbats, hellions, and thors, we can tell which icon represents which unit.

## Last Note
Just wanted to make it clear what the usage is of the selection. When you have units selected, issuing a move command or attack command will be acted out by the units you've selected. This is useful if you only want some of your units to attack or some of your units to move back to safety.



