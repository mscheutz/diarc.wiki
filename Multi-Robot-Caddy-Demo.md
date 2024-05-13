Multi Robot Caddy
-----------------

Overview
--------

This demo models a multi-robot medical kit packing and delivery scenario. The configuration models 3 robotic agents (a Fetch, a Spot, and a Temi) along with human interactors. The human(s) are represented via a speech input component.

Running
-------

To run the configuration, cd to your DIARC_HOME and run:
`./gradlew launch -Pmain=edu.tufts.hrilab.config.MultiRobotCaddyDemoMock`

To enable a SimSpeech GUI element to model human interaction, the argument `-nogui` may be removed from the arguments to the `simSpeechRec` component initialized in the configuration.


Demo Information
----------------

This demonstration consists of a medical assembly and delivery task. The demonstration includes
* the initial learning of the assembly task
* instruction to perform the task and detection of a missing item required for assembly
* notification of the human instructor of the problem and proactive generation of a plan to rectify the failure, along with an automatic plan assessment
* the execution of the alternative plan involving the Spot as a helper
* successful delivery of the assembled medical caddy with contributions from all three robots

A detailed overview of this demo can be found in Section 4 (Demonstration) in [Scheutz et. al. 2024](https://hrilab.tufts.edu/publications/scheutzetal24tahri).
