The Pragmatics Component extracts both literal and non-literal meaning from the existing semantics in the parsed utterance, using files of rulesets specified in the configuration file:

```
DiarcComponent.createInstance(com.slug.pragmatics.PragmaticsComponentImpl.class, "-pragrules demos.prag -recursive demospiecemeal.prag -gen demosgen.prag -belief -dialogue -nlg");
```

Each of these files contains different rules. The first, demos.prag, should contain any pragrules that transform semantics into a format recognized by the Dialogue Component:

```
STATEMENT(A,B,X,Z) := wantBel(A,B,X)							
QUESTIONWH(A,B,X,Z) := itk(A,X)		
QUESTIONYN(A,B,X,Z) := itk(A,X)					
INSTRUCT(A,B,X,Z) := want(A,X)					
GREETING(A,B,X,Z) := greeting(A,B,X)
```

Any rule in this format (i.e. the term name of the right-hand side is one of those specified above) is only applied non-recursively, and only the first time that pragmatics is called on the utterance. Put rules that have this format into the file specified by the -pragrules flag in your config file, e.g. demos.prag

Any rule in a different format is applied recursively, or in other words, can be applied to any sub-portion of the semantic expression. The file for NLP recursive rules should be specified by the -recursive flag, and the file for NLG recursive rules should be specified by the -gen flag.

If for any reason you wish one rule to take precedence over another, it should be placed closer to the top of the file.

The rule may extract two separate meanings. In this example non-recursive ruleset:
```
NEW-SET
RULES
QUESTIONYN(A,B,can(X),Z) := itk(A,capableOf(X)); want(A,X)			
END-SET
```
The sentence "can you X" can mean directly "are you capable of X", but it also carries the indirect pragmatic meaning of "i want you to X". Thus, both meanings are included. The direct meaning always come first, and then if there is one, the indirect meaning, separated by a semicolon.

##Contexts

Contexts are used to specify special circumstances under which rules can apply.

Let's look at an example that could be added to demos.prag as a non-recursive ruleset.

```
NEW-SET
(utterance,0,QUESTIONYN(B,A,itk(B,X)))
RULES
ACK(A,B,ack(yes),Z) := wantBel(A,B,X)
ACK(A,B,ack(no),Z) := wantBel(A,B,not(X))		
END-SET
```

This ruleset must be non-recursive because it formats the semantics into a "wantBel" expression. It also contains a "context", "(utterance,0,QUESTIONYN(B,A,itk(B,X)))", which is an expression that must be confirmed as true before the rules in that set can be applied. This particular context, being labeled with "utterance", signifies that Dialogue History should be consulted about the most recent utterance in the conversation (the index of 0 specifies the index of the desired utterance in the Dialogue History, with 0 being most recent). The rules in the set cannot be applied unless the context is confirmed, so these rules will only apply if the most recent utterance was a yes or no question in the form specified in the context.

Let's look at another example, this time one that could be added to demospiecemeal.prag as a recursive ruleset.

```
NEW-SET
(property,propertyOf(D,X))
(property,propertyOf(E,Y))
(on(X,Y,J,K))
(property,propertyOf(L,J))
(property,propertyOf(M,K))
RULES
INSTRUCT(A,B,put(B,D,E),Z) := put(B,L,M)
END-SET
```

The contexts here labeled as "property" signify that Reference Resolution should be consulted. The context without a label signifies that Belief should be queried. In both cases, if the variables in these contexts can be given bindings by Reference Resolution or Belief respectively, then the rule can apply, and those bindings are also applied to the final semantics to fill in any missing variables.

To summarize, the construction of a prag ruleset is roughly as follows:
```
NEWSET
<context>
RULES
<utterance> := <desired direct semantics>; <desired indirect semantics>
ENDSET
```

[Previous section: Parser](https://hrilab.tufts.edu:22280/ade/ade/-/wikis/Parser)