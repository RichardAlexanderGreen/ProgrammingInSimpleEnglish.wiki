* In general, it is a simple matter to convert an action statement in Hum to a method signature or method call in an object oriented language. Steps:
<ol>
<li>Emit the statement as-is inside a one-line comment. (to document intent)</li>
<li>Convert the statement to camel-case or spaces as underlines to form the method name.</li>
<li>Convert the nouns in the statement to an argument list.</li>
<li>The infrastructure provides access to the blackboard and messenger.</li>
<li>Generate prefixes, suffixes, boilerplate, and punctuation from a template.</li>
</ol>
Slightly different strategies are needed to translate to Smalltalk or Erlang, but the basic procedure is much the same.

* [[Polymorphism]] in Hum requires that translating an instruction to another language
must first match to the appropriate definition 
before generating a call statement in the target language.
In other words, the original instruction may use subtypes and the appropriate definition will use a noun of some supertype.