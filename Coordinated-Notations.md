A programming language is a set of coordinated notations.

The Hum Programming Language has:
* a notation for [[plans]]
* a notation for [[procedures]]
* a notation for [[dictionaries]]
* a notation for [[dialogs]]
* a notation for [[views]]
* a notation for [[messages]]
* a notation for [[temporal data]]
* a notation for [[statistical distributions]]

## History
Early programming languages were based on notations derived from algebra. (example: ForTran) These langauges were designed to communicate concepts and procedures for arithmetic computations in a area of mathematics known as [numerical analysis](http://en.wikipedia.org/wiki/Numerical_analysis). These languages typically contained at least three notations:

1. a notation for procedures
1. a notation for defining nouns (in terms of their [[data types]])
1. a notation for defining input and output data formats.

The ForTran framework provided a library of scientific functions and a standardized input-output system specific to each host environment.

However, business programming requires very little computation. It is mostly about record-keeping and communicating requests between collaborating agents. The agents represent different specialties in a business organization. The COBOL framework was designed for this context but it is very mechanistic. Basically, a COBOL program handles unit-record streams. The program documentation must describe how the stream are related back to business actors. Hum directly identifies roles and provides a way of assigning actions to actors (who know the roles) at run-time.

COBOL was also designed to be self-documenting if used properly. COBOL statements were written using a predefined set of English sentence templates. Unfortunately, the language was not designed to be extensible -- no new statement types or templates could be added to the language. The essential idea behind Hum is that it enables English statements to be added to a vocabulary with defined semantics.

COBOL included notations for procedures, data definition, data layout, report writing, identifying the program, and describing the intended run-time environment. Hum includes notations for defining nouns, procedures, plans, dialogs, and static views. A COBOL program typically defined a handler for a set of unit-record streams. COBOL programs were coordinated by job-control-language statements written in the platform`s command language. You had to read the programs and the job control decks (and/or coordinated documentation) to understand how the programs implemented business processes. Hum explicitly defines roles (actor protocols) and collects dictionary, plans, actions, dialogs, and views in a single "ontology" and provides a suitable IDE. In a COBOL environment, exploring an existing system is like archeology. In the Hum environment, it is more like reading a set of blueprints.
