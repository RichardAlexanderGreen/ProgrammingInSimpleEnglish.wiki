The [[Programmers Assistant]] has a component which we call the Critic (Code Critic). 
When source code is changed, the Critic analyzes the current frame with the current ontology and flags any situations that are problematic. 

For example, if a statement in the current frame is associated with a [[graph cycle]] in one of the ontology diagrams, the critic will make some complaint. If a statement has no known nouns, the critic will give a warning. If a noun in an instruction in an action block has no antecedent in the action, there is no obvious way to give it a value, and the critic will give a warning. If a noun in a precondition has no antecedent in the goal statement, the critic will give a warning. 


Following is from Smalltalk documentation:
(HumProgrammerAssistantTests-test300codeCriticFeatures)
	"The code critic generates errors and warnings for each type of frame."
	
	"General syntax in most frames:
	. Error: Statement should end with a period. (Instruction/Precondition/Action/Dictionary)
	. Error: Statement should end with a colon.  (If/Else/For)
	. Error: Response should end with period or question-mark. (vignette response)
	. Error: Parenthesis is not closed. 
	. Error: Bracket is not closed.
	. Error: Unknown frame-type. (Expecting Comment/Goal/Role/View/Context/Dictionary/Data)
	"
	"For statements in any frame:
	. Warning: Statement has no known nouns.
	. Warning: Noun '___' has no antecedent.
	. Warning: Statement is currently undefined. 
	. Warning: Role '____' is undefined.
	"
	"For plan frames:
	. Warning: Precondition is currently undefined. 
	. . (It is not marked [Assumed] and there is no goal-frame defining it.)
	. Warning: This goal is not invoked anywhere yet.
	. . (No vignette or precondition invokes it.)
	. Warning: This action is currently undefined.
	. Error: Action statements must have role prefix.
	. Error: There is a loop in the plan tree.
	"
	"For dictionary frames:
	. Error: Statement is not recognized. 
	. . (It does not match the Hum Dictionary DSL.)
	. Error: Entity '____' cannot be its own attribute. 
	. . (There is a cycle in the noun graph from this entity back to itself.)
	. Warning: Noun '____' has no known source.
	. . (The noun is not seen in any vignette-pattern, view, or giving-statement.) 
	"
	"For vignette frames:
	. Warning: Context '____' has no content yet.
	. Warning: Goal '____' is currently undefined.
	. Warning: View '____' is currently undefined.
	"
	"For widgets:
	. Error: Widget '[___]' is not recognized. 
	. . (The widget content does not match the Hum Widget DSL.)
	. Warning: Noun '____' is not defined.
	. . (The noun named in a widget does not appear in any dictionary statement.)
	"
	"For text markup in view and vignette:
	. Error: Bolding started with '*' is not closed.
	. Error: Italics started with '~' is not closed.
	. Error: Underline started with '_' is not closed.
	"
	
	