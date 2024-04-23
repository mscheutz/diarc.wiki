## Overview
The BeliefComponent is the logical knowledge base in DIARC. All knowledge is stored in the form of predicates that can be asserted, retracted, or queried. Rules (in the form of Horn clauses) can also be manipulated in this way, and will be used when querying. The underlying reasoner for the BeliefComponent is, by default, prolog. 

The GoalManager automatically starts a BeliefComponent, which is registered with TRADE.

## Init files
If there is information you would like in your knowledgebase on startup, you can make a prolog file and pass it into the Goal Manager (see [Two Nao Demo](./two-nao-demo). This prolog file can contain any predicates, but some the used system wide:

```object(name, type).```
This defines a semantically typed object. Often used in planning.

```
role([agentName],supervisor(X)):-diarcAgent(X).
role([agentName],admin(X)):-diarcAgent(X).
``` 
Relates the role between agentName and X. "admin" and "supervisor" are used to allow diarcAgents to accept commands from said agents.

These are just two examples of prolog facts and rules. For more information, please consult the [prolog docs](https://prolog.readthedocs.io/_/downloads/en/latest/pdf/)