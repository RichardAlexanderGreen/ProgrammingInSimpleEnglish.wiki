This example shows the Hum frames for baking a cake.

We start out with the root of the plan.

    ===
    Goal: Bake a cake per recipe.
    Preconditions:
    . Oven is preheated per recipe.
    . Batter is in bake-pan per recipe.
    Action:
    . Baker: Bake bake-pan in the oven per recipe.
    ===

Then we define plans for the preconditions until we have a complete plan.

    ===
    Goal: Oven is preheated per recipe.
    Preconditions:
    . Oven is cleared out.
    . Oven is on.
    . Oven temperature is set per recipe.
    Action:
    . Timer: Wait 5 minutes.
    ===