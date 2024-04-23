# What is a DIARC Configuration?
A DIARC Configuration is a way to configure and launch a collection of DIARC components. Configurations can be used for demos, studies, deployments, or any use case where you want to group together DIARC functionality in one launch file. In order to better understand configurations, let's take a look at one specific demo configuration and walk through it.

All configurations should be located in the `config` subproject. See the readme for more information on the directory structure. For now, let's look at an existing configuration located in `config/src/main/java/edu/tufts/hrilab/nao/TwoNaoDemo.java`.

# Two Nao Demo Overview
This particular DIARC configuration contains two NAO robots (named Dempster and Shafer), and two humans (named Evan and Ravenna). The two humans are represented by two speech input components, and these are used to drive the language based interaction with the two robots.

To run this configuration simply cd to your DIARC_HOME and run:

 `./gradlew launch -Pmain=edu.tufts.hrilab.config.nao.TwoNaoDemo`

# Configuration Breakdown

## Instantiating 
Configurations start by extending the DiarcConfiguration abstract class. This class takes care of the lifecycle of [DIARC components](./Writing-a-New-DIARC-Component). 

```
public class TwoNaoDemo extends DiarcConfiguration {
...
}
```

You're free to declare any flags or other members you want, as is done in this config. For example, `public boolean mockNao = true;` is used to enable the "mock" version of the NAO robots used in this demo, instead of needing the real (or simulated) robots.


## runConfiguration
Let's look at the runConfiguration() method. This method is where we declare all of the components we want to use in this configuration. We'll go one-by-one. If you need more information, each DiarcComponent has a -h flag that will list all the flags and a description of what they do.

A quick note: All of these components can have the `groups` flag. See [TRADE Overview](./TRADE-Overview) for more information on groups.

### Simspeech

A component that simulates human speech input, allowing you to click buttons to submit utterances instead of speaking into a microphone. This is useful for debugging, where you don't want to have to repeat yourself all the time. 

Flags:
- config: A path to your simspeech configuration specifying the pre-loaded utterances. See [Simspeech](./Simspeech)
- speaker: The name of the agent saying these utterances
- listener: The name of the agent hearing these utterances

You can see that two different simspeech components are being created here, one handling the speech input from each of the two humans.


### Sphinx

You can optionally, use Automatic Speech Recognition components for speech input instead of using the SimSpeech components. These are used for speaking to the robot(s) through a microphone.

Flags:
- mixer: Index of your audio device. For more information, pass the showmixers flag, and choose your device.
- nlp: passes recognized utterances to the natural language processing pipeline. 
- grammar: Sets the grammar file, which is used to aid in utterance recognition. File must be located in /resources/config/edu/tufts/hrilab/sphinx4/
- speaker: The name of the agent saying these utterances
- listener: The name of the agent hearing these utterances


### Listener
A component that waits to receive utterances from a speech input component for Natural Language Processing.

### TLDL Parser
A component that parses natural languages utterances into a logical form, or "semantics".

Flags:
- dict: Dictionary file(s) specifying parser rules. See [Parser](./Parser)

### Pragmatics
A component that extracts pragmatic meaning from semantics. See [Pragmatics](./Pragmatics)

Flags:
- pragrules: A file that describes a logic for extracting pragmatic meaning from semantics

### Reference Resolution
A component that binds references (e.g. "the cup") to concrete objects in the world (e.g. cup1:physobj)

### Dialogue
A component that keeps track of natural language interactions between agents. Mostly used for internal bookkeeping.

### Simple NLG
A component for natural language generation (NLG). Takes in semantics and produces a natural language response, e.g. holding(self,cup) -> I am holding the cup

### Nao
A component that connects to a NAO robot. Has functionality such as walking, pointing, and speaking.

Flags: 
- url: The url to the physical nao
- unsafe: ALlows move commands to ignore collision protection
- doNotWakeUp: Starts the nao in an inactivated mode
- voice: Sets the Nao's voice (can be low or high)  

You can see that two different NAO components are being created here, one for each NAO robot. You'll also notice the `groups` flag, which is used to distinguish these two components from one another, and is conceptually similar to the idea of a namespace.

### Mock Nao
The default settings of this configuration (mockNao=true) enable the use of "mock" NAO components instead of the real robots. The mock components implement the same interface as the real NaoComponents, and serve as a simplified stand-in when the real robots are not available. For the mock components here, only the groups information is needed, but we can optionally set some "sensing" flags.

Flags: 
- obstacle: set whether NAO sees an obstacle (default: false)
- floorSupport: set whether NAO sees floor support (default: true)

### Goal Manager
A component responsible for managing and executing the system's tasks. It carries out actions based on the state of the world, and keeps track of any changes. Includes functionality such as planning, low level execution, performance assessment, and goal/action verification. 

Flags:
- beliefinitfile: A path to prolog file(s), which contains semantic information useful to the system on startup, such as what agents exist in the world and rules about the relationships between these agents (e.g., supervisor, administrator, etc). See the [BeliefComponent](./Belief-Component)
- asl: A path to ASL (action script language) file(s), which describes actions that the robots can take. These actions often have additional semantic information related to them, such as preconditions and effects. See the [ASL page](./Action-Script-Language-(ASL))
- goal: A task to start with the system. In this case, we tell the system to start listening for user commands.

## Main

Main is the entry point when we call `./gradlew launch -Pmain=[config]`. It first instantiates an instance of the config class, and then calls runConfiguration(), creating all the components that we just outlined. The config should now be running.