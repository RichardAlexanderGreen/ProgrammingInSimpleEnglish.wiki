The relationships recorded in the ontology can be interpreted and displayed in several diagrams. 
A diagram is a kind of graph. If a graph connection has some "direction" (an arrow), and the arrows in a graph can be connected to form a loop, the loop is called a "cycle" in math terms. 

In Hum, certain relationship graphs should not contain cycles. For example:
<ul>
<li> A noun should not be found in its own list of supertypes.   </li>
<li> A precondition should not be a precondition of itself.      </li>
<li> Recursion within a role's action statements are not allowed.</li>
</ul>
However, cycles may be permitted in other cases. For example, dialogs are allowed to loop.