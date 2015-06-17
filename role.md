A role has a collection of actions that it knows how to execute.

When a [[actor]] checks-in with a run-time [[Dispatcher]], it announces the roles that it knows.
When a plan or another actor needs to delegate an action, the Dispatcher will assign the action to an available actor that knows that role.