
Overview
--------

This demo models a food item instruction and preparation task with an ABB dual-arm Yumi. The configuration is located at `config/src/test/java/edu/tufts/hrilab/config/YumiFoodOrderingMock.java`

The configuration models 3 agents: the left and right arms of the Yumi, and a human teammate fulfilling the role of a mobile manipulator. Interactions with the human are represented via two speech components, one of which ("brad") is a privileged user (able to define new items) and the other of which is a "front of house" ("front") user which has a more limited set of interactions that are permitted.


Running
-------

To run the configuration, cd to your DIARC_HOME and run:
`./gradlew launch -Pmain=edu.tufts.hrilab.config.nao.YumiFoodOrderingMock`

The configuration has a `test` argument, which allows it to be configured either for an associated integration test, or for running the mock version of the demo.

Demo Information
----------------

The demonstrated interaction with the robot consists of
* one-off goal instructions (both specific actions to be taken by individual arms, and state-based goals submitted for the team to achieve)
* introspection on queued and current tasks
* teaching of a new order item ("southwest bowl")
* preparation of a "southwest bowl" by the team, which includes prompts for the human to provide certain items which are out of reach of the robot
* teaching of a new order item ("Puerto Rican bowl") by analogy
* interruption of instruction to teach a new ingredient "plantain", which is required for the "Puerto Rican bowl"
* final preparation of the "Puerto Rican bowl"
