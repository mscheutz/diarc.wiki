Action Script Language (ASL) is the custom DIARC language for writing action scripts. These files are loaded into the GoalManger DIARC component and define the set of actions available to an instance of DIARC. This page offers a (non-exhaustive) crash course in writing ASL and is intended to serve as a reference for syntax and to demonstrate the kinds of things that can be done with ASL. Note that a single .asl file can contain 1 or more actions.

[ASL Actions](#asl-actions)

- [Action signature](#asl-action-signature)
- [Pre Conditions](#pre-condition-examples)
- [Overall Conditions](#overall-condition-examples)
- [Success Effects](#success-effects-examples)
- [Action body](#asl-body)
    - [ASL Operators](#operators-op)
    - [ASL Actions](#actions-act)
    - [ASL Goals](#goals-goal)
    - [ASL Observations](#observations-obs)
    - [ASL Control Flow](#control-flow)

[Observers](#observers)

[Recovery policies](#recovery-policies)

# ASL actions

Skeleton of a single ASL action.

```
    import edu.tufts.hrilab.fol.Symbol; 


    (Symbol ?optionalReturnArg1, Symbol ?optionalReturnArg2) = action_name(Symbol ?inputArg1, Symbol ?inputArg2) {
      Symbol !localArg1;
      Symbol !localArg2;

      conditions : {
        // ...
      }

      effects : {
        // ...
      }

      // ASL body
    }
```

## ASL action signature

```
(Symbol ?optionalReturnArg1, Symbol ?optionalReturnArg2) = action_name(Symbol ?inputArg1, Symbol ?inputArg2)
```
The argument types (e.g., Symbol) in ASL are normal Java classes. Symbol (actually edu.tufts.hrilab.fol.Symbol) is a common class used
in the DIARC logical representation (others include Variable, Predicate).

**NOTE: Every action automatically has an implicit `Symbol ?actor` as the first argument that defines the actor executing the action.**


## Pre-condition examples

Pre-conditions must hold before the body of an action can execute. If one or more pre-conditions
fail, the action fails and the body is not execute.

```
    conditions : {
      pre infer : not(holding(?actor, ?obj));  // "infer" --> look up in state machine
      pre obs : at(?actor, ?loc);              // "obs" --> execute action to observe state
    }
```

## Overall-condition examples

Overall conditions must hold for the duration of the action body. If one or more overall conditions
is not met during action execution, the action fails.

```
    conditions : {
      overall obs : camera(?actor,on);
      or : {                                   // disjunctive overall condition using infer and obs
        overall obs : not(see(?actor,?obj));
        overall infer: not(propertyOf(?obj,solid)));
      }
    }
```

## Success effect examples

Effects are checked after the body of an action is executed. If one or more effects is not met,
the action fails. There are also failure effects and non-performance effects which are not covered here.

```
    effects : {
      success infer : at(?actor, ?obj);       // "infer" --> look up in state machine
      success obs : holding(?actor, ?obj);    // "obs" --> execute action to observe state
    }
```


## ASL body

An ASL body is composed of operators(op:), actions(act:), observations(obs:), goals(goal:), and control
flow (if, while, for, foreach, try/catch/finally, etc).

### Operators (op:)

Operators are used to call arithmetic, comparison, and logical operators, standard java methods,
and other miscellaneous operators (log, sleep, etc). This is a non-exhaustive list of examples.

```
    // op example 1
    while (op:lt(?i, 10)) {
      op:log("info", "i=?i");
      ?i = op:++(?i);
    }
```

```
    // op examples 2 -- calling static Java method and assigning result to ?failCond
    ?failCond = op:invokeStaticMethod("com.fol.Factory", "createPredicate", "not(propertyOf(?actor,moving))");
```

### Actions (act:)

Actions are used to call primitive actions and other ASL actions. If an action step in an ASL script fails,
the failure is propagated much like an exception, and can optionally be handled with try/catch/finally.

```
    // ?actor picks up ?obj
    act:pick_up(?obj);
```

```
    // change the actor executing the action (for multi-agent scenarios)
    // ?otherActor picks up ?obj
    ?otherActor.act:pick_up(?obj);
```

```
    // using an action in a conditional prevents the action script from failing if the isMoving action is not successful
    // (~ here is negation)
    if (~act:isMoving()) {
      op:log("info", "?actor is not moving");
    }
```

### Observations (obs:)

Observations are used to call observer actions that observe if some state S is true/false. Similar to actions,
if an observation is not made, the action script fails.

```
    // ?actor observes if touching(?otherActor, ?obj) is true
    obs:touching(?otherActor, ?obj);
```

```
    // using obs in a conditional prevents the action from failing if the observation is not successful
    if (obs:touching(?otherActor, ?obj))) {
      op:log("info", "touching ?boj observed");
    } else {
      op:log("info", "touching ?obj NOT observed");
    }
```

### Goals (goal:)

Goals are used to submit sub-goals which can dynamically use a task planner to plan the action(s) to execute
to achieve state S. Similar to actions and observations, goals that fail to be achieved, cause the action script to fail.

```
    // submit sub-goal to achieve state S
    goal:at(?actor, ?location);
```

```
    // using goal in a conditional prevents the action from failing
    if (goal:at(?actor, ?location)) {
      op:log("info", "goal achieved");
    } else {
      op:log("info", "goal failed");
    }
```

### Control flow

Other ASL control flow examples:

```
    // explicit exit with failure, setting the failure status, and failure justification
    if (~act:isMoving()) {
      !failCond = op:invokeStaticMethod("com.fol.Factory", "createPredicate", "not(moving(?actor))");
      exit(FAIL, !failCond);
    }
```

```
    // return from an action script body without failure. This will still execute the effect checks, which could
    // still lead to failure/success.
    if (~act:isMoving()) {
      op:log("info", "?actor is not moving");
      return;
    }
```

```
    // try/catch/finally example
    // possible catch options are the ActionStatus options
    try {
      act:walkForward();
    } catch(FAIL_PRECONDITIONS, !error) {
      op:log("info", "Cannot walk forward: !error");
    } catch(FAIL_OVERALLCONDITIONS, !error) {
      op:log("info", "Cannot keep walking: !error");
    } finally {
      act:stopMoving();
      op:log("info", "In finally block.");
    }
```

# Recovery policies

Recovery policies are a special kind of ASL action that define what to do when an action or goal fails, and when a particular recovery policy can be applied. This is the basic recovery policy syntax with a single example below.

```
// all recovery policies must have this signature (name can be different)
() = recoveryPolicy(Predicate ?failedActionSignature, List ?failureReasons, Predicate ?failedGoal) {

  // define the constraints specifying when this policy is applicable
  // all of these fields are optional
  recovery: {
    goals: {...}
    excludedGoals: {...}
    failedActions: {...}
    excludedFailedActions: {...}
    failureReasons: {...}
    excludedFailureReasons: {...}
    actionStatuses: {}
  }

  // define body of recovery policy here -- uses same syntax as normal ASL scripts
}
```


Example:

```
// if grasping post-cond failed --> stop visual searches, move arm out of the way
// and then re-plan for top-level goal which happens automatically after a recovery policy is executed
() = executeGraspFailurePolicy(Predicate ?failedActionSignature, List ?failureReasons, Predicate ?failedGoal) {

  recovery: {
    failureReasons: {grasping(X,Y,Z)}
    actionStatuses: {FAIL_POSTCONDITIONS}
  }

  op:log("debug", "executing recovery policy to repair failed condition in execution for condition: ?failureReasons");
  act:stopAllSearches();
  act:goToPose(carry);
}
```

# Observers

An observer is a special kind of action that attempts to observe some state S (defined by the input argument). An observer must implement a specific action signature and use a special "observes" tag in the action, used to advertise the state(s) that can be observed.

If state S is observed, the (potentially empty) bindings of the observation are returned, and if the state is not observed, an empty list is returned.

```
(java.util.List ?return) = checkFor(Predicate ?predicate) {
  java.util.Map !bindings;
  Symbol !x;

  observes : see(?actor,!x);

  // define body of observer here -- uses same syntax as normal ASL scripts
}
```