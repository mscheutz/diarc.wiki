
## Overview

This tutorial will walk you through how to set up a custom DIARC component with your own action script and parse rule. By the end of it, you should understand how to load components and actions by using a DIARC configuration, and how to use those actions with basic natural language. For more in depth information on specific components, please consult the rest of the wiki.

The tutorial is laid out as follows:

1. [Setup](#Setup)
2. [Adding DIARC Components](#Adding-DIARC-Components)
3. [Adding Actions](#Adding-Actions)
4. [Adding Parse Rules](#Adding-Parse-Rules)

## Setup

DIARC configs live in the `config` gradle subproject, in the directory of the same name. Let's make a new file at:
`config/src/main/java/edu/tufts/hrilab/config/example/ExampleConfig.java`

Let's start with declaring a new class that extends `DiarcConfiguration` abstract class, which requires we implement the `void runConfiguration()` method.

```
package edu.tufts.hrilab.config.example;
import edu.tufts.hrilab.diarc.DiarcConfiguration;  
  
public class ExampleConfig extends DiarcConfiguration {  
    @Override  
    public void runConfiguration() {  
		// TODO
    }  
}
```

 We'll also add a `main` to instantiate and call this configuration, and a `Logger` to log print to the terminal. Remember to import with `import org.slf4j.Logger` and `import org.slf4j.LoggerFactory`.
  
```
	// Get the logger for this configuration
	protected static Logger log = LoggerFactory.getLogger(ExampleConfig.class);  
    
    // start the configuration  
    public static void main(String[] args) {  
        DiarcConfiguration config = new ExampleConfig();  
        config.runConfiguration();  
    }  
```

Now let's add a bit to `runConfiguration`, just to check everything is working.

```
		log.info("Hello world!")
```

Your final class should look like:

```
package edu.tufts.hrilab.config.example;  
  
import edu.tufts.hrilab.diarc.DiarcConfiguration;  
import org.slf4j.Logger;  
import org.slf4j.LoggerFactory;  
  
public class ExampleConfig extends DiarcConfiguration {  
    
  protected static Logger log = LoggerFactory.getLogger(ExampleConfig.class);  
    
  @Override  
  public void runConfiguration() {  
    log.info("Hello world!");  
  }  
  
  public static void main(String[] args) {  
    DiarcConfiguration config = new ExampleConfig();  
    config.runConfiguration();  
  }  
}
```

You can run this configuration with the method outlined in the DIARC readme, namely:
 `./gradlew launch -Pmain=edu.tufts.hrilab.config.example.ExampleConfig`

You should see the following output:
```
> Task :config:launch
10:39:59.743 [main] INFO edu.tufts.hrilab.config.example.ExampleConfig -- Hello world!
10:39:59.747 [Thread-0] INFO edu.tufts.hrilab.diarc.DiarcConfiguration -- Shutting down...
```

## Adding DIARC Components

From here, we can add whatever [DIARC components](./Writing-a-New-DIARC-Component) we want such as robots, language, vision, etc. In order to do this, we simply need to call `createInstance` on any DIARC component in the codebase. Let's start with the `GoalManager`.

In `runConfiguration` let's add:

```
	createInstance(GoalManagerImpl.class, "-editor -beliefinitfile agents/agents.pl");
```

Remember to import with `import edu.tufts.hrilab.action.GoalManagerImpl;`. 

Running this should bring up the Goal Manager gui, from which you can see what actions the robot has available by default. Let's add an arm via `MockMoveItComponent`. 

```
	createInstance(MockMoveItComponent.class);
```

Remember to import with import `edu.tufts.hrilab.moveit.MockMoveItComponent`. 

You should now be able to see various actions added by the MoveIt component, such as opening the gripper and moving the arm.

Your final class should look like:

```
package edu.tufts.hrilab.config.example;  
  
import edu.tufts.hrilab.action.GoalManagerImpl;
import edu.tufts.hrilab.diarc.DiarcConfiguration;  
import edu.tufts.hrilab.moveit.MockMoveItComponent;
import org.slf4j.Logger;  
import org.slf4j.LoggerFactory;  
  
public class ExampleConfig extends DiarcConfiguration {  
    
  protected static Logger log = LoggerFactory.getLogger(ExampleConfig.class);  
    
  @Override  
  public void runConfiguration() {  
    createInstance(MockMoveItComponent.class, "");  
	createInstance(GoalManagerImpl.class, "-editor -beliefinitfile agents/agents.pl");
  }  
  
  public static void main(String[] args) {  
    DiarcConfiguration config = new ExampleConfig();  
    config.runConfiguration();  
  }  
}
```


## Adding Actions

We can add additional actions by creating an [action script](./Action-Script-Language-(ASL)). Action scripts live in the `core` gradle subproject, in the directory of the same name. Let's make a new file at:
`core/src/main/resources/config/edu/tufts/hrilab/action/asl/example/exampleScript.asl`

We can now write a simple action:

```
import edu.tufts.hrilab.fol.Symbol;  
  
() = myAction["?actor executes this custom action"](Symbol ?pose) {  
    op:log("info", "?actor received ?pose");  
    act:openGripper("arm");  
    act:goToPose(?pose);  
}
}
```

Let's add this to the Goal Manager. In `ExampleConfig.java`, update it to match the following:

```
createInstance(GoalManagerImpl.class, "-editor -beliefinitfile agents/agents.pl -dbfile example/exampleScript.asl ");
```

Now, when you `launch`, you should see your action in the GUI. You can call this action from the GUI by typing `myAction(self,hello)` in the "Submit Action" field. You should see "self:agent received pose1" being logged.

Please note that this GUI is largely for developer/debugging use. 

## Adding Parse Rules

Let's work on calling this action with natural language. We'll start by adding a few components to `ExampleConfig.java` BEFORE the Goal manager. For a breakdown on what all of these components do, please see [the config walkthrough](./Writing-a-New-DIARC-Config).

```
createInstance(edu.tufts.hrilab.slug.listen.ListenerComponent.class);  
createInstance(TLDLParserComponent.class, "-dict templatedict.dict");  
createInstance(PragmaticsComponent.class, "-pragrules demos.prag");  
createInstance(ReferenceResolutionComponent.class);  
createInstance(edu.tufts.hrilab.slug.dialogue.DialogueComponent.class);  
createInstance(SimpleNLGComponent.class);  
createInstance(SimSpeechProductionComponent.class);  
createInstance(SimSpeechRecognitionComponent.class, "-speaker marlow");
```

We also need to add some actions and beliefs relevant to these components by updating the Goal Manager args:

```
createInstance(GoalManagerImpl.class,  
        "-beliefinitfile agents/agents.pl demos.pl " +  
        "-dbfile example/exampleScript.asl " +  
        "core.asl " +  
        "dialogue/nlg.asl " +  
        "dialogue/handleSemantics.asl " +  
        "dialogue/nlu.asl " +  
        "-goal listen(self) "  
);
```

Running this spawns a new GUI with an empty text entry box at the bottom. Type "hello" into it. It should log "Hello Marlow".

Let's write some new language rules for our new custom action by adding a dictionary file. These also live in `core`, so let's make a new one at:
`core/src/main/resources/config/edu/tufts/hrilab/slug/parsing/tldl/exampleLanguage.dict`

We'll add some language to tell the robot to go to a pose.

```
pose1; POSE; pose1  
go to; C/POSE; #x.myAction(?ADDRESSEE, $x)
```

The first line here defines a new pose, and the second defines an utterance "go to" that expects a pose, which corresponds to our action. For more information on writing parse rules, please see [Parser](./Parser)

We can now add this to our parser args:

```
createInstance(TLDLParserComponent.class, "-dict templatedict.dict exampleLanguage.dict");
```

When we run our config again, typing "go to pose1" should now execute our action, which should log: `self:agent received pose1`

Your final class should look like:
```
package edu.tufts.hrilab.config.example;  
  
import edu.tufts.hrilab.action.GoalManagerImpl;  
import edu.tufts.hrilab.diarc.DiarcConfiguration;  
import edu.tufts.hrilab.moveit.MockMoveItComponent;  
import edu.tufts.hrilab.simspeech.SimSpeechProductionComponent;  
import edu.tufts.hrilab.simspeech.SimSpeechRecognitionComponent;  
import edu.tufts.hrilab.slug.dialogue.DialogueComponent;  
import edu.tufts.hrilab.slug.listen.ListenerComponent;  
import edu.tufts.hrilab.slug.nlg.SimpleNLGComponent;  
import edu.tufts.hrilab.slug.parsing.tldl.TLDLParserComponent;  
import edu.tufts.hrilab.slug.pragmatics.PragmaticsComponent;  
import edu.tufts.hrilab.slug.refResolution.ReferenceResolutionComponent;  
import org.slf4j.Logger;  
import org.slf4j.LoggerFactory;  
  
public class ExampleConfig extends DiarcConfiguration {  
  
  protected static Logger log = LoggerFactory.getLogger(ExampleConfig.class);  
  
  @Override  
  public void runConfiguration() {  
    createInstance(MockMoveItComponent.class);  
	  
	createInstance(ListenerComponent.class);  
	createInstance(TLDLParserComponent.class, "-dict templatedict.dict exampleLanguage.dict");  
	createInstance(PragmaticsComponent.class, "-pragrules demos.prag");  
	createInstance(ReferenceResolutionComponent.class);  
	createInstance(DialogueComponent.class);  
	createInstance(SimpleNLGComponent.class);  
	createInstance(SimSpeechProductionComponent.class);  
	createInstance(SimSpeechRecognitionComponent.class, "-speaker marlow");
  
    createInstance(GoalManagerImpl.class,  
            "-beliefinitfile agents/agents.pl demos.pl " +  
            "-dbfile example/exampleScript.asl " +  
            "core.asl " +  
            "dialogue/nlg.asl " +  
            "dialogue/handleSemantics.asl " +  
            "dialogue/nlu.asl " +  
            "-goal listen(self) "  
    );  
  }  
  
  public static void main(String[] args) {  
    DiarcConfiguration config = new ExampleConfig();  
    config.runConfiguration();  
  }  
}
```

## Wrapping up

There may be some configuration files that were not explained in this tutorial, such as `nlg.asl` or `demos.pl`. If there is a specific component you would like more information on, please check the rest of the wiki for component-specific documentation. We also have a [walkthrough of an existing config](./two-nao-demo), which goes through more flags and their uses.