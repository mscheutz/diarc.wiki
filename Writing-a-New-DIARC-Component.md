# Writing a New DIARC Component

Any Java class can make TRADE service calls and register its services with TRADE. However, the `edu.tufts.hrilab.diarc.DiarComponent` abstract class provides additional functionality that is almost always needed by top-level components in DIARC.

#### The Bare Minimum

To write a new DiarcComponent, your class just needs to extend the DiarComponent. All additional functionality is completely optional.

```java
import edu.tufts.hrilab.diarc.DiarcComponent;

public class SuperFancyComponent extends DiarcComponent {
  public SuperFancyComponent() {
    super();
  }
}
```

By extending DiarcComponent, this is what you get for free.
1. TRADE Registration
2. Ability to start your class with ./gradlew launch -Pmain=edu.tufts.hrilab.your.class
3. A SLF4J logger named `log`
4. TRADE group handling:
   * Set class's TRADE groups with `--args="-group group1 group2"`
   * Get class's own TRADE groups with `getMyGroups` and `getMyGroupConstraints` methods.
5. Get class's own TRADE services with `getMyService`. This is often useful for callbacks.

#### Handling Command Line Arguments

`additionalUsageInfo` and `parseArgs`

These two methods need to be implemented if your DiarcComponent needs to handle command line arguments. These methods should be thought of as a pair, and both of them need to be implemented to properly parse command line arguments. They make use of the Apache Commons CLI library to specify the options and handle the input. 

`parseArgs` is called after construction, so it's easy to set default values at declaration.

Here is a simple example.
```java
@Override
protected List<Option> additionalUsageInfo() {
  List<Option> options = new ArrayList<>();
   options.add(Option.builder("config").hasArg().argName("file").desc("load configuration file").build());
  return options;
}

@Override
protected void parseArgs(CommandLine cmdLine) {
  if (cmdLine.hasOption("config")) {
    configFile = cmdLine.getOptionValue("config");
  }
}
```

#### Initialization after Construction and Argument Parsing

`init`

It's often helpful to delay instantiation of some classes or threads until after `parseArgs` has been called so that initialization can make use of values that are set at runtime. The `init` method is called after construction and after parseArgs.

```java
@Override
protected void init() {
  // instantiate stuff here
}
```

#### Execution Thread

`executionLoop`

If your class needs to run code in a dedicated thread that executes every N milliseconds, then you can implement the `executionLoop` method which will be called every `executionLoopCycleTime` milliseconds (you can override the default 100ms). Just be sure to set the `shouldRunExecutionLoop` to true.

```java
public class SuperFancyComponent extends DiarcComponent {
  public SuperFancyComponent() {
    super();
    this.shouldRunExecutionLoop = true;
  }

  @Override
  protected void executionLoop() {
    // do stuff every executionLoopCycleTime ms
  }
}
```


