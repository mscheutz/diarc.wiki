# What is a DIARC Config?
A DIARC Config is a collection of connected components. Configs can be used for demos, studies, deployments, or any use case where you want to group together DIARC functionality in one launch file. In order to better understand configs, we'll be taking a look at one specific demo and walking through it.

All configs should be located in the `config` subproject. See the readme for more information on the directory structure. For now, let's look at an existing config located in config/peruserfiles/evan/TwoNaoDemo.java.


# Config Breakdown

## Instantiating 
Configs start by extending the DiarcConfiguration abstract class. This class takes care of the lifecycle of [DIARC components](./Writing-a-New-DIARC-Component). 

```
public class TwoNaoDemo extends DiarcConfiguration {
...
}
```

You're free to declare any flags or other members you want, as is done in this config. For example, `public boolean mockNao = true;` is used to enable the "mock" version of the Naos used in this demo.


## runConfiguration
Let's look at the runConfiguration() method. This method is where we declare all of the components we want to use in this config. We'll go one-by-one. If you need more information, each DiarcComponent has a -h flag that will list all the flags and a description of what they do.

A quick note: All of these components can have the `groups` flag. See [TRADE Overview](./TRADE-Overview) for more information on groups.

### Simspeech

A component that simulates a speech utterance, allowing you to click buttons to submit utterances. This is useful for debugging, where you don't want to have to repeat yourself all the time. 

Flags:
- config: A path to your simspeech config. See [Simspeech](./Simspeech)
- speaker: The name of the agent saying these utterances
- listener: The name of the agent hearing these utterances

You can see that two different simspeech components are being created here, meaning the demo will have two speaking agents (humans). They will be associated with their given groups, and cannot access information from components associated with other groups.


### Sphinx

An Automatic Speech Recognition component. Used for speaking to the robot(s) through some sort of microphone.

Flags:
- mixer: Index of your audio device. For more information, pass the showmixers flag, and choose your device.
- nlp: passes recognized utterances to the natural language processing pipeline. 
- grammar: Sets the grammar file, which is used to aid in utterance recognition. File must be located in /resources/config/edu/tufts/hrilab/sphinx4/
- speaker: The name of the agent saying these utterances
- listener: The name of the agent hearing these utterances

### Firebase
Deprecated.

### Listener
A component that waits to receive utterances for NLP processing.

### TLDL Parser
A component that parses natural languages utterances into a logical form, or "semantics".

Flags:
- dict: A dictionary file. See [Parser](./Parser)
- homophone: Registers similar words as homophones. Useful for catching common ASR errors.

### Pragmatics
A component that extracts meaning from semantics. See [Pragmatics](./Pragmatics)

Flags:
- pragrules: A file that describes a logic for extracting pragmatic meaning from semantics

### Reference Resolution
A component that binds references (e.g. "the cup") to concrete objects in the world (e.g. cup1:physobj)

### Dialogue
A component that keeps track of natural language interactions between agents. Mostly used for bookkeeping.

### Simple NLG
A component for natural language generation (NLG). Takes in a semantics and produces a natural language response, e.g. holding(self,cup) -> I am holding the cup

### Vision
A component that handles machine vision in DIARC. Functionality includes sensing using cameras and depth sensors, recognizing and tracking objects, and creating logical forms for these objects to be reasoned with. See [vision] for more information about vision flags. 

### Nao
A component that connects to a Nao. Has functionality such as moving to locations, pointing, and speaking. 

Flags: 
- url: The url to the physical nao
- unsafe: ALlows move commands to ignore collision protection
- doNotWakeUp: Starts the nao in an inactivated mode
- voice: Sets the Nao's voice (can be low or high)  

You can see that two different Nao components are being created here, meaning the demo will have two Nao agents. They will be associated with their given groups, and cannot access information from components associated with other groups.

### Goal Manager
A component responsible for managing the system's tasks. It carries out actions based on the state of the world, and keeps track of any changes. Includes functionality such as planning, low level execution, performance assessment, and goal/action verification. 

Flags:
- beliefinitfile: A path to a prolog file, which contains semantic information useful to the system on startup, such as what objects exist in the world and rules about these objets.
- asl: A path to an asl (action script language) file, which describes actions that the robots can take. These actions often have additional semantic information related to them, such as preconditions and effects. See the [ASL page](./Action-Script-Language-(ASL))
- goal: A task to start with the system. In this case, we tell the system to start listening for user commands (handled by the listen component we created earlier.)

## Main

Main is the entry point when we call `./gradlew launch [config]`. It first instantiates an instance of the config class, and then calls runConfiguration(), creating all the components that we just outlined. The config should now be running.