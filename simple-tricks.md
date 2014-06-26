There are some **simple tricks** that allow one to write program statements in a notation that looks like [[English]].

### Hum statements look like English but they are not.
Hum statements may look like written [[English]] but they are not. They are actually an artificial language that happens to look like written English. 

Hum statements differ from written [[English]] in several ways:
* Words are recognized as nouns only if they have been defined in a Hum dictionary statement. While a word may be identified as a noun in some other dictionary, the word is just another word in Hum unless it is identified as a noun in the current [[ontology]].
* In written English, the same word may be interpreted as a verb, noun, or adjective depending on context. In Hum, a word that is identified as a noun in the ontology will always be interpreted as a noun, regardless of context.
* In written English, the entity instance to which a noun refers may be changed by inserting an adjective in front of the noun. In English, you can say: 'Replace the prior address with the new address.' In Hum, you need to use hyphenated nouns instead, and say: 'Replace the prior-address with the new-address.' 
* In written English, a comment (some words placed between parentheses) adds information that may alter the way that the human reader interprets a statement. In Hum, a comment is treated like 'documentation' in a computer program. The contents of the comment are ignored.
* In written English, punctuation may change how a statement is interpreted. In Hum statements, only parentheses, periods, and colons matter. A statement must end with a period. Colons are used to indicate sections of a program frame or conditional execution in a procedure. Parentheses allow you to insert comments. Words may be hyphenated, but dashes (hyphens by themselves) have no meaning. You may use other special characters (~!@#$%^&*`-=:'"|\<>?) in any way you wish. 
* Note: Quoted strings have no meaning in Hum. String constants are not currently part of the statement syntax. However, string constants may be added in the future. 

### Translation to Other Programming Languages

It may help some readers to know how a Hum action statement is translated to some other programming language. Basically the entire statement is converted to camel-case to form the name of a method. The nouns in the statement are then translated into an argument list.

`Replace customer billing-address with new-billing-address.`

might be translated to

`replaceCustomerBillingAddressWithNewBillingAddress( customer, billingAddress, newBillingAddress );`