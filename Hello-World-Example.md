This page will walk you through writing a simple "hello world" example consisting of two DIARC components. One component offers a [TRADE service](./TRADE-Overview#quick-howto-trade) called `printHello` and the second component calls the printHello service in a loop.

## PrintHelloComponent

```java
package edu.tufts.hrilab.example;

import ai.thinkingrobots.trade.TRADEService;
import edu.tufts.hrilab.diarc.DiarcComponent;

public class PrintHelloComponent extends DiarcComponent {

  @TRADEService
  public void printHello(String caller) {
    log.info("Hello {}", caller);
  }
}
```


## CallHelloComponent

```java
package edu.tufts.hrilab.example;

import ai.thinkingrobots.trade.TRADE;
import ai.thinkingrobots.trade.TRADEException;
import ai.thinkingrobots.trade.TRADEServiceConstraints;
import ai.thinkingrobots.trade.TRADEServiceInfo;
import edu.tufts.hrilab.diarc.DiarcComponent;
import org.apache.commons.cli.CommandLine;
import org.apache.commons.cli.Option;

import java.util.ArrayList;
import java.util.List;

public class CallHelloComponent extends DiarcComponent {

  private TRADEServiceInfo printHelloService;
  private String myName = "evan";

  public CallHelloComponent() {
    this.shouldRunExecutionLoop = true;
    this.executionLoopCycleTime = 2000;
  }

  @Override
  protected void executionLoop() {
    if (printHelloService == null) {
      try {
        printHelloService = TRADE.getAvailableService(new TRADEServiceConstraints().name("printHello").argTypes(String.class));
      } catch (TRADEException e) {
        log.error("Could not find service printHello", e);
        return;
      }
    }

    try {
      printHelloService.call(void.class, myName);
    } catch (TRADEException e) {
      log.error("Error calling printHello service", e);
    }
  }
  
  @Override
  protected List<Option> additionalUsageInfo() {
    List<Option> options = new ArrayList<>();
    options.add(Option.builder("name").hasArg().desc("Optional name for hello message").build());
    return options;
  }

  @Override
  protected void parseArgs(CommandLine cmdLine) {
    if (cmdLine.hasOption("name")) {
      myName = cmdLine.getOptionValue("name");
    }
  }

}

```

## Starting both components with a DIARC Configuration

A DIARC Configuration is a way to configure and launch a collection of DIARC components. A launch file is a simple Java class that inherits from the `DiarcConfiguration` abstract class location at `core/src/main/java/edu/tufts/hrilab/diarc/DiarcConfiguration`.

All configurations should be located in the `config` subproject. See the readme for more information on the directory structure.

Create your `HelloWorldConfig.java` class in the `config/src/main/java/edu/tufts/hrilab/config/example` directory.

Your config should look something like this:

```java
package edu.tufts.hrilab.config.example;

import edu.tufts.hrilab.diarc.DiarcConfiguration;
import edu.tufts.hrilab.example.CallHelloComponent;
import edu.tufts.hrilab.example.PrintHelloComponent;

public class HelloWorldConfig extends DiarcConfiguration {
  @Override
  public void runConfiguration() {
    createInstance(PrintHelloComponent.class);
    createInstance(CallHelloComponent.class, "-name EVAN");
  }

  public static void main(String[] args) {
    HelloWorldConfig config = new HelloWorldConfig();
    config.runConfiguration();
  }
}

```


To run this configuration simply cd to your DIARC_HOME and run:

 `./gradlew launch -Pmain=edu.tufts.hrilab.config.example.HelloWorldConfig`