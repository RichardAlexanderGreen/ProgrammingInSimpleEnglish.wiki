A plan frame (goal frame) looks like this:

```hum  
Goal: Bake a cake per recipe.  
Preconditions:  
. Oven is preheated to recipe`s bake-temperature.  
. The cake batter, prepared according to the recipe, is in a cake pan.  
Actions:  
. Cook: Place cake pan in oven and bake for the recipe`s bake-time.  
``` 

The _action statements_ in a plan frame may be empty when the frame merely serves to provide a summary name for a goal or state. The goal is achieved without need for a transitional [[action]] as soon as all of the preconditions are met.

The preconditions in a plan frame may be empty when there are none. The goal is met after the actions have been performed.

If a precondition may be assumed to be true, an "[ASSUMED]" annotation should be appended  to the statement.
In the following example, the preconditions are assumed.
 
    Goal: Oven is preheated to recipe`s bake-temperature.
    Preconditions:
    . Oven is clean. [assumed]
    . Oven is empty. [assumed]
    Action:
    . Cook: Set oven-temperature to recipe`s bake-temperature.
    . Cook: Turn oven on.  