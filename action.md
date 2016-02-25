An action is identified by an [[action-statement]] (an English imperative statement).

An action is defined by an [[action-frame]] in the [[ontology]].

Action-frames are collected under a [[role]]. They define what that role knows how to do.
The actions collected under a role define the role`s public API.

When an [[actor]] checks-in with the [[Dispatcher]], it tells the Dispatcher which roles it can perform.
When the an [[action]] needs to be performed, the Dispatcher assigns it to one of the actors that knows the role that defines the action.