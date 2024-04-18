The Goal Manager manages incoming goal submissions and action execution to achieve goals. Goals in DIARC, described in first order logic predicates (e.g. at(robot1, powerStation) which specifies robot1 need to be at he powerStation), represent desired states an agent should achieve. When the Goal Manager receives a goal, it creates an Action Interpreter which selects a sequence of one or more actions to execute. The Action Interpreter executes and maintains the action sequence until successful completion of the actions or a failure occurs.

[Performance Assessment](Performance Assessment)

# Actions

Actions within DIARC are stored in the Action Database and can be defined as ''primitive'' or ''scripts.'' An action primitive is a Java method annotated with the @Action and @TRADEService annotations. These are typically atomic capabillities provided by other components (e.g. moveTo(X) may be provided by a navigation component and 'lookFor(X)' may be provided by a vision component). Action scripts are defined using the Action Script Language (ASL) and are stored in '.asl' files located in the **resources/config/com/action/asl/** directory. Action scripts describe a sequence of instructions which can be primitive or other action scripts, operators (e.g +, -, log, ...) or control-flow elements (e.g. if, while, for, ...). An '.asl' file can contain multiple action script entries.

Actions are represented by its name, the input arguments, conditions, effects, and action steps (only for action scripts).

**Action Name** -- the name of the action

**Arguments** (also referred as roles) are defined similarly to method arguments in Java (Java Type argumentName)

* com.fol.Symbol ?argName
* Input arguments have to start with '?' and can have an optional default value (e.g. com.fol.Symbol ?direction = "up")
* Action scripts allow for declaration and use of local variables with the naming convention starting with '!' (e.g. com.fol.Symbol !localVarName)

**Conditions** \[optional\] are a set of predicates that must hold at certain points in time in order for an action to be executed. These predicates will be observed (if possible) or inferred using the StateMachine and the associated Belief Component.

* **Pre Conditions:** conditions that must hold before the execution of an action
* **Overall Conditions:** conditions that must hold during the execution of an action

**Effects** \[optional\] are a set of predicates that represent the result of an action, will be asserted into the action State Machine/Belief Component

* **Success Effects:** effects that are true at the end of an action if it succeeds.
* **Failure Effects:** effects that are true from the point in time when an action fails.

**Steps** -- Action scripts only

* Action and operator specifications (act: and op:) are used to invoke actions (or operators) in scripts.
* Action Steps:
  * Action names are either script names (actionName) or primitive (method) names
  * Syntax
    * act:actionName(?argument1, ?argument2);
    * ?returnvalue = act:actionName(?argument1, ?argument2);
    * (?returnvalue1, ?returnvalue2) = act:actionName(?argument1, ?argument2);
* Operator 
  * Operator names are the method names or symbols defined in com.action.operators
  * Syntax:
    * op:operatorName(?argument1, ?argument2);
    * ?returnvalue = op:operatorName(?argument1, ?argument2);
    * (?returnvalue1, ?returnvalue2) = op:operatorName(?argument1, ?argument2);
* For multi-agent actions, prefixing the agent name will indicate that an action has to be executed by the specified agent
  * ?actor.act:actionName(?argument1, ?argument2)
  * ?actor2.act:actionName(?argument1, ?argument2)
  * agentName.act:actionName(?argument1, ?argument2)

If you wish to create additional actions, you can add them to a pre-existing action script file or creating a new one. Let's use robotActions.asl as a template, which contains an example action seen below:

```
// robot exercises
() = exercise(){
    conditions : {
      pre : not(propertyOf(?actor,unhappy));
    }
    effects : {
      success : propertyOf(?actor,unhappy);
    }
    op:log("info", "?actor: Currently exercising.");
    act:raise(arms);
    act:lower(arms);
    //act:turn(right, ninety);
    //act:raise(rightarm);
    //act:raise(leftarm);
    //act:lower(rightarm);
    //act:lower(leftarm);
    //act:turn(left, ninety);
    act:crouchDown();
    act:standUp();
}
```

The action steps listed in the main body of this action are all from naodemo.asl. Note that some of these steps are commented out. Within an action,

# Action Execution

* Verify Constraints
* Verify Pre-Conditions
* Start overall observations
* Execute the action
  * primitive actions will execute the java code
  * Scripts will build out action steps
* Verify Effects

# Configuring the Goal Manager

An example of the GoalManager Component in the robotConfig.java demo config:

```
DiarcComponent.createInstance(com.action.GoalManagerImpl.class,
            "-editor -beliefg -beliefinitfile demos.pl -beliefinitfile agents.pl -dbfile core.asl naodemo.asl dialogue/core.asl dialogue/handleSemantics.asl");  
```

The files labeled as ".asl" in these arguments contain scripts for possible actions, which are contained in our Action Database. Here the "naoDemo.asl" file is specified, since the robotConfig demo uses nao robots. If you wish to work with another robot, you should use any action script files specific to that robot instead.

Comment some of them back in, add "robotActions.asl" to the GoalManager arguments after "-dbfile" in robotConfig.java, and run the demo.

You can either submit the "exercise" action directly from the GoalManager GUI, or you can command the robot from the Simspeech GUI (assuming that "exercise" has been entered into the Parser's dictionary file).

Try executing it a second time-- because the robot is now unhappy, it will be unable to perform the "exercise" action due to the condition in place.

Try creating a new action "dance" in this template with your own preconditions, effects, and steps. Then check to see how the robot performs and how Belief is updated.

[Next section: Simspeech](https://hrilab.tufts.edu:22280/ade/ade/-/wikis/Simspeech)\
[Previous section: Configs](https://hrilab.tufts.edu:22280/ade/ade/-/wikis/DIARC-Configurations)