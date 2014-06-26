## Someday, in the future . . . 

Someday, in the future, we will not program automated systems. We will advise them.

Our (software) profession is slowly moving from specifying 'how' things are done to specifying 'what' is to be done. While there will continue, for some time, to be a place for lower-level programming, we will gradually move from specifying 'how' to 'what' and eventually to 'why'.

This page is intended to help the reader understand how our industry might evolve to reach a future where software engineers are engaged in 'advising' rather than 'programming' software systems. 

### Automated Programming

Historically, 'programming' refers to defining a sequence of actions. The individual actions are typically named 'steps' or 'instructions' or 'tasks'. 

At the lowest level, the instructions for a programmable calculator (a binary computer) are represented by a strings of bits. For example, in a 'byte-code' the verb of the instruction is represented with an 'octet', of eight bits. Most instructions implicitly involve a verb and some nouns. In computer programming, the nouns typically reference registers, memory locations, and (where applicable) channels. Robotic 'numerically controlled' machines may add additional noun concepts to the primitive instructions.

### Automation - Automated Programming Assistants

Over time, we (programmers) have added more and more capability to our automated assistants. These assistants include assemblers, compilers, interpreters, linkers, operating systems, and user interface frameworks. Basically, we have been building more and more programming knowledge into those assistants. As the assistants become 'smarter', our programming work-load is gradually reduced. We are more frequently able to specify 'what' we want done and can leave the 'how' to the assistant.

### What is behind the arrow?

A sequence of instructions is the solution to a problem. It describes the 'how' but sometimes does not describe the 'what'. The sequence, in itself, does not represent the problem or goal. When program documentation is poor, incomplete, or lost, programmers all too frequently need to discover the purpose of a set of programs by reading the code and thereby intuiting the original intent. This process is euphemistically called 'design discovery'. 

If we think carefully about the process that leads to a specific sequence of instructions, we realize that each instruction satisfies a prerequisite subgoal which must be met before a another subgoal or final goal can be produced. Procedural language was designed to express 'how' rather than 'what' or 'how'. 

### The Tyranny of Algebra.

Programming culture is dominated by people whose interest is in computation rather than communication and collaboration. Historically, programming language evolution emphasizes computer programming languages based on algebraic syntax rather than English syntax (natural language syntax). Typically, programs written in these algebraic notations cannot be fully understood until you have also learned the quirks of each notation.

Two exceptions to the tyranny of algebra were COBOL and Smalltalk. COBOL was originally designed around the need for unit-record processing and self-documenting code. The COBOL run-time embedded the knowledge needed to operate unit-record peripherals (input-output devices). Smalltalk syntax enabled children (who have not yet learned algebra) to write programs. These languages emphasize communication and clarity over concision and formula.

To better express 'what' and 'why' over 'how' we need appropriate notations. While algebra may be concise (terse), the terseness places unnecessary ergonomic loads on the human reader. There are some simple tricks that allow us to base these notations on [[English]] syntax rather than Algebraic syntax. Writing programs in [[English]] should reduce the time required for future readers to understand the original author`s intent. This should reduce the difficulty of maintaining systems and reduce the time required to learn a software technology.

** CAUTION ** -- Just because a program looks like English does not mean that the interpreter 'understands' natural language. People who have no experience writing domain-specific languages sometimes say that there is no way to write unambiguous statements using English syntax. They are confusing the task of understanding natural language with the task of interpreting an artificial language that happens to look like natural language.