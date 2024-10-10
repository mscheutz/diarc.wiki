DIARC uses a websocket + React based GUI to introspect and act on a running DIARC instance. Below is a quick outline of how to run it, as well as current functionality.

# Quick Start
Launch DIARC configuartion and GUI back end:
```bash
./gradlew launch -Pmain=path.to.DiarcConfiguration --args="-g"
```
Launch front end:
```bash
./gradlew launchGui
```

# More Details

## Back end
In order to launch the back end, simply pass the -g flag to your DIARC Configuration.

```bash
./gradlew launch -Pmain=path.to.DiarcConfiguration --args="-g"
```
```bash
./gradlew launch -Pyaml=/path/to/config.yaml --args="-g"
```

**OR**

you can launch the GuiManager in a new terminal while running a DIARC config. Note that is requires configuration your TRADE properties to allow multi-container configurations, which is not enabled by default.

```
./gradlew launch -Pmain=edu.tufts.hrilab.gui.GuiManager
```


The system will introspect on currently running components and generate appropriate GUIs for them. 

## Front end

To run the front end, run the following command in another terminal:

```./gradlew launchGui```

This will download node and all relevant JS components, so it may take a minute the first time you run it. It should start a local webserver that you can connect to via a browser on your localhost, or remotely through the machine's IP. 

## Supported GUIs

If a component is supported by a GUI, launching the back end will automatically attach the relevant GUI to the component, visible in the front end.

- Chat (DialogueCompoent): Provides a chat session for you to interact with various agents in natural language
- Belief (BeliefComponent/GoalManagerComponent): Allows you to see, query, assert, and retract an agent's beiefs.
- Goal Manager (GoalManagerComponent): Allows you to submit actions or goals, as well as view all currently known actions.
- Goal Viewer (GoalManagerComponent): Allows you to view and update the status of an agent's goals
- Action Programmer (GoalManagerComponent): Provides an interface for creating new actions by combining known ones
- Map (MapComponent): Provides an interface for viewing where a robot is on a map, as well as creating and navigating to new locations.
- TRADE Services (TradeServiceComponent): Allows you to see and call all available TRADE services.
- Vision (VisionComponent): Provides an interface for starting visual searches, as well as to generally see an agent's camera.
