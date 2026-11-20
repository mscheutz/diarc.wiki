This page will walk through the DIARC configuration for the Ava robot: how to run it, what it is made of, and how to write a new robot component for it. The configuration is located at `config/src/main/java/edu/tufts/hrilab/config/tr/SocialAvaConfig.java`.

In this configuration the Ava is given instructions in natural language, either spoken or typed. It can be told to drive to named locations, to remember new ones, to go back to its dock and charge, to follow a person, and to sit and stand using its lift. It can also escort a person or deliver something to a location, patrol a set of locations, run tasks on a schedule, measure wifi signal strength and temperature at its locations, answer questions about itself, learn new tasks, and play videos and show images on its display.

The page is laid out as follows:

1. [Running the Configuration](#running-the-configuration)
2. [Configuration Breakdown](#configuration-breakdown)
3. [Media Playback](#media-playback)
4. [How the Robot Is Used](#how-the-robot-is-used)
5. [Writing a New Robot Component](#writing-a-new-robot-component)
6. [Adding Your Component to the Configuration](#adding-your-component-to-the-configuration)

## Running the Configuration

You can run the configuration without a robot by using the "mock" version of the robot component. To run it, cd to your DIARC_HOME and run:

```bash
./gradlew launch -Pmain=edu.tufts.hrilab.config.tr.SocialAvaConfig --args="-mock -showGuis -llmEndpoint <llm-url>"
```

NOTE: be sure to change the `<llm-url>` to point to your LLM model hosted on an OpenAI compatible API (e.g., `-llmEndpoint http://my.llm.com:8080`).

Flags:
- mock: Use MockAvaComponent instead of the real robot.
- showGuis: Opens a window where you can type to the robot instead of speaking to it (see [Simspeech](./Simspeech)), and shows the robot's display in a window instead of full screen.
- locationRefs: The file of named locations for the mock robot. The default is `refs/locations.json`, located in `core/src/main/resources/config/edu/tufts/hrilab/map/`.
- disableDisplay: Run without the robot's display, for a machine with no screen.
- mediaDir: The name of the directory in `$HOME/.diarc` where the videos and images for the display are stored. The default is `ava`.
- videoAudioDevice: The ALSA audio device videos are played through. The default is the system default.
- llmEndpoint: The base URL of the OpenAI compatible API your LLM model is hosted on.

Once it's running, you can type commands for the robot into the text box, for example "go to the kitchen".

The configuration uses an LLM as part of its language pipeline. It interprets conversational input and targets DIARC semantics, which the rest of the configuration then acts on. It is also used to generate natural language responses from semantics (see [Calling an LLM with DIARC](./LLM-Component)). The llmEndpoint should be the base URL of the OpenAI compatible API your LLM model is hosted on, and DIARC adds `/v1/chat/completions` to it. The configuration is set up for a Qwen model, and the model name it asks the API for is the `model` field at the top of SocialAvaConfig. If your API needs a key, set `OPENAI_API_KEY` in your `.env` file (see [Environment Variables](./Environment-Variables)).

The configuration also has a wake word and speech recognition pipeline for spoken input, and a streaming text-to-speech path that uses Kokoro for spoken output. Both use services that run alongside DIARC. A DIARC update that makes them easier to use from the public repository is coming soon. The steps on this page use typed input.

## Configuration Breakdown

Like any DIARC configuration, SocialAvaConfig extends DiarcConfiguration and creates its components in `runConfiguration()` (see [Writing a New DIARC Config](./Writing-a-New-DIARC-Config)). The main components are:

- AvaHybridParserComponent: Parses what is said to the robot into semantics. It tries its cache, pattern matching and dictionary (`socialavadict.dict`) before the LLM. See [Parser](./Parser)
- PragmaticsComponent, ReferenceResolutionComponent, DialogueComponent, ListenerComponent: The usual language components. See the [config walkthrough](./two-nao-demo)
- AvaHybridNLGComponent: Generates the robot's replies. It tries its cache and templates before the LLM.
- SocialAvaLLMServiceProvider, LLMComponent: SocialAvaLLMServiceProvider builds the prompts for the LLM, which include the robot's actions and the locations it knows. LLMComponent sends the requests.
- SimSpeechRecognitionComponent: Typed input, created by the showGuis flag.
- MaryTTSComponent: Speech output.
- MapComponent: Keeps the robot's named locations.
- AvaDisplayComponent: The screen on the robot. It also plays videos and shows images (see [Media Playback](#media-playback)).
- AvaComponent: The robot. With the mock flag, MockAvaComponent is created instead.
- GoalManagerComponent: Manages and executes the robot's goals and actions.

The Goal Manager is started with these flags:

- beliefinitfile: `demos.pl`, `agents/ava.pl` and `domains/ava.pl`. The robot is the agent named `ava`. See [Belief Component](./Belief-Component)
- dbfile: The [action scripts](./Action-Script-Language-(ASL)). The ones in the `ava/` directory are the ones that use the robot component.
- goal: `listen(self)` starts listening for commands, `monitorBattery(ava)` monitors the battery level, and `listenForWWandASR(ava)` starts speech input.

## Media Playback

AvaDisplayComponent plays videos and shows images on the robot's display. When it starts, it reads them from these directories in `$HOME/.diarc/ava/` (or the directory given with the mediaDir flag):

- `videos/`: The videos that can be played.
- `userImages/`: The images that can be shown.
- `idleImages/`: The images the display cycles through when no video is playing and no image is being shown.

Videos are played with VLC, so VLC needs to be installed.

The names of the videos and images are included in the prompt for the LLM, so the robot can be asked for one by name. The actions are in `avaMedia.asl`:

- `playNextVideo()`: Plays the next video in the list.
- `playSpecificVideo(?videoName)`: Plays the video with the given name.
- `displayNamedImage(?imageName)` and `displayNamedImageForDuration(?imageName, ?duration)`: Show the image with the given name.
- `setVideoVolume(?volume)`, `lowerVideoVolume()` and `raiseVideoVolume()`: Change the volume videos are played at, from 0 to 100.

The video actions wait until the video is done. If they are canceled, suspended or resumed, the video is stopped, paused or resumed.

Each of the video and image actions also has a version that ends in `AtLocation`, which drives to a location first by calling `goToLocation`. That is the only thing media playback uses the robot component for.

## How the Robot Is Used

The robot component is called from the action scripts in `core/src/main/resources/config/edu/tufts/hrilab/action/asl/ava/`. The calls for driving, docking, the battery and the lift come from these actions in `ava.asl`:

- `goToLocation(?location)`: Finds out where the robot is with the `at(?actor,?location)` observer, and then calls `goToLocation(desiredLocation, initialLocation)` on the robot component. It calls `stop()` if it is canceled or suspended.
- `goHome()`: If the robot is not already docked (`isDocked()`), drives to the dock location (`getDockRefId()`) and then calls `goHomePrimitive()` to dock.
- `getCurrentLocation()`: Returns where the robot is, using the `at(?actor,?location)` observer.
- `chargeAtHome()`: If the robot is not docked (`isDocked()`), calls `goHome()` and then waits on the dock with `blockToCharge()`.
- `chargeAtHomeToPercent(?enoughChargeLevel)`: Calls `goHome()`, and then reads `getBatteryLevel()` every 30 seconds until the battery is at the given level.
- `monitorBattery()`: Reads `getBatteryLevel()` every 30 seconds, and sends the robot to charge with `chargeAtHomeToPercent` when it gets below 30.
- `saveLocation(?location)`: Saves where the robot is as a new named location. MapComponent gets the pose from `getPose()`, and then `saveLocationTag` is called on the robot component.
- `sit()` and `stand()`: Call `setZLift(0)` and `setZLift(90)`.
- `follow()`: Calls `avaFollow()`.

The other actions that send the robot somewhere (`deliver` and `escortFromLocationToLocation` in `ava.asl`, and the ones in the other script files) do it by calling `goToLocation` and `goHome`. `getBatteryLevel()` is also called to answer questions about the battery.

## Writing a New Robot Component

In this configuration the whole robot is a single component that implements AvaInterface (`core/src/main/java/edu/tufts/hrilab/ava/AvaInterface.java`), which extends MoveBaseInterface. There are two implementations:

- AvaComponent connects to the Ava robot.
- MockAvaComponent (in `core/src/mock/java/edu/tufts/hrilab/ava/`) is a simplified stand-in for when the real robot is not available.

To write a new one, MockAvaComponent is a good place to start, since it has a simple version of everything the action scripts call.

### Minimum Requirements for Implementation

Your class is a normal DIARC component (see [Writing a New DIARC Component](./Writing-a-New-DIARC-Component)) that also implements AvaInterface. Put it in `core/src/main/java/edu/tufts/hrilab/ava/`, next to AvaComponent.

```java
package edu.tufts.hrilab.ava;

import edu.tufts.hrilab.action.justification.ConditionJustification;
import edu.tufts.hrilab.action.justification.Justification;
import edu.tufts.hrilab.diarc.DiarcComponent;
import edu.tufts.hrilab.fol.Symbol;

public class MyAvaComponent extends DiarcComponent implements AvaInterface {

  @Override
  protected void init() {
    // connect to your robot and add your locations here
  }

  @Override
  public Justification goToLocation(Symbol desiredLocation, Symbol initialLocation) {
    // drive to desiredLocation, and return once the robot is there
    return new ConditionJustification(true);
  }

  // ... the rest of AvaInterface
}
```

The `@TRADEService` and `@Action` annotations are already on the interface methods, so you don't need to repeat them in your class (see [TRADE Overview](./TRADE-Overview)). A few of the services below are not in the interface. For those, put `@TRADEService` on the method in your class.

Methods that return a Justification use it to say whether they worked. `new ConditionJustification(true)` is success and `new ConditionJustification(false)` is failure.

### Locations

The robot is told where to go by name ("the kitchen"). MapComponent keeps the named locations and gives each one a reference id such as `location_1:location`. These reference ids are what your component is given when the robot is asked to go somewhere.

Your component gives MapComponent its locations at startup. In `init()`, call the `addReferencesDirectly` service with a map of location name to pose (in the map frame, in meters):

```java
Map<String, Pair<Point3d, Quat4d>> locations = new HashMap<>();
locations.put("kitchen", new MutablePair<>(new Point3d(2.0, 1.5, 0.0), new Quat4d(0.0, 0.0, 0.0, 1.0)));

TRADE.getAvailableService(new TRADEServiceConstraints().name("addReferencesDirectly").argTypes(Map.class))
        .call(void.class, locations);
```

To get the pose back for a reference id, call the `getMapReference` service:

```java
PoseReference ref = TRADE.getAvailableService(new TRADEServiceConstraints().name("getMapReference").argTypes(Symbol.class))
        .call(PoseReference.class, location);
Point3d position = ref.getPosition();
Quat4d orientation = ref.getOrientation();
```

If you would rather keep your locations in a file, you can pass one to MapComponent with its `-refs` flag instead, which is what the mock flag does. See `core/src/main/resources/config/edu/tufts/hrilab/map/refs/locations.json` for the format.

One of your locations needs to be the dock location, which is where the robot drives to before it docks (AvaComponent uses a spot 1 meter in front of the dock). `getDockRefId()` returns its reference id. You can find it by looking through the `getMapReferences` service for the location with your dock's name, as AvaComponent does in its `init()`.

### Navigation

- `goToLocation(Symbol desiredLocation, Symbol initialLocation)`: Called by the `goToLocation` action script. Drive to `desiredLocation` and return when the drive is over.
- `goToLocation(Symbol location, boolean wait)` and `goToLocation(Symbol location)`: The same drive.
- `stop()`: Called when a drive is canceled or suspended. It is called from a different thread while `goToLocation` is still running. Stop the robot and have `goToLocation` return.
- `checkAt(Term locationTerm)`: The observer for `at(?actor,?location)`. See below.
- `getPose()`: Return the robot's current pose as a `Pair<Point3d, Quat4d>` (in the map frame, in meters). Not in the interface.
- `avaFollow()` and `stopFollowing()`: `avaFollow` follows a person until `stopFollowing` is called.

`checkAt` is how DIARC finds out where the robot is. It is an [observer](./Action-Script-Language-(ASL)#observers), so it returns a list of bindings when what it is asked about is true, and an empty list when it is not. It can be asked three things:

- `at(ava,location_1:location)`: Is the robot at this location? Return a list with one empty map if it is.
- `at(ava,?currentLocation)`: Where is the robot? Return a list with one map that binds the variable to the location the robot is at.
- `at(ava,unknown)`: Is the robot away from all of its locations? Return a list with one empty map if it is.

DIARC checks `at` before a drive and again after it, so once `goToLocation` returns success, `checkAt` should say that the robot is at that location. AvaComponent, for example, treats the robot as being at the nearest location within 2 meters and 1 radian.

### Docking, Battery and Lift

- `goHomePrimitive()`: Called by `goHome` once the robot has driven to the dock location. Dock the robot and return when it is docked.
- `isDocked()`: Return true if the robot is on its dock.
- `getDockRefId()`: Return the reference id of the dock location.
- `getBatteryLevel()`: Return the battery charge, from 0 to 100.
- `setZLift(double lift)`: Set the height of the lift, from 0 to 100.
- `saveLocationTag(Symbol location)`: Called when a new location is saved, so that your robot can keep it for the next time it starts. Not in the interface.

### The Rest of the Interface

AvaInterface has more methods than the ones above. MockAvaComponent has a version of all of them that you can copy as they are, and these are the ones this configuration uses:

- Speech input: `listenForWWandASR()` and `interruptListenForWWandASR()`, and outside of the interface `triggerWW()`, `disableMicrophone()` and `enableMicrophone()`.
- The robot's display: `switchDisplayToTRACS()` and `switchDisplayToTelepresencePrimitive()`, both outside of the interface.
- Waiting: `blockToCharge()`, `interruptChargingBlock()`, `waitForDuration(long)` and `interruptWaitForDuration()`.
- Helpers for the scheduling, wifi and temperature scripts: `parseTime(...)`, `locationRefToName(Symbol)`, `rssiQualityLabel(Symbol)`, `getWifiSignalStrength()`, `measureWifiRssi()` and `measureTemperatureDegrees()`.

Anything else in the interface is not called by this configuration.

## Adding Your Component to the Configuration

SocialAvaConfig picks the robot component here:

```java
if (useMockAva) {
  createInstance(edu.tufts.hrilab.ava.MockAvaComponent.class, avaArgs);
} else {
  ...
  createInstance(edu.tufts.hrilab.ava.AvaComponent.class, avaArgs);
}
```

Add a flag of your own next to the mock one (in `additionalUsageInfo` and `parseArgs`), and a branch that creates your component:

```java
if (useMockAva) {
  createInstance(edu.tufts.hrilab.ava.MockAvaComponent.class, avaArgs);
} else if (useMyAva) {
  createInstance(edu.tufts.hrilab.ava.MyAvaComponent.class, avaArgs);
} else {
  ...
}
```

If your locations come from a file, also add `-refs` to `mapArgs` for your flag, the same way it is done for the mock flag.

Then launch the configuration with your flag instead of `-mock`:

```bash
./gradlew launch -Pmain=edu.tufts.hrilab.config.tr.SocialAvaConfig --args="-myAva -showGuis -llmEndpoint <llm-url>"
```

If everything is set up correctly, you should be able to tell the robot to go to one of your locations and see it drive there.
