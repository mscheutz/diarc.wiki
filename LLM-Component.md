# Using the LLMComponent in DIARC

This is a simple example of how to use the DIARC LLMComponent to make calls to an LLM from DIARC. Note, that the use of the GoalManager component below is optional. The GoalManager in this example is used to make calls to the LLMComponent, but any DIARC component can call the services on the LLMComponent.

Create a directory in the `config/src/main/java/edu/tufts/hrilab/config` folder with your name.
Within that directory create a .java file named LLMExampleConfig.java which will serve as your DIARC configuration class.


```java
package edu.tufts.hrilab.config.yourname;

import edu.tufts.hrilab.diarc.DiarcComponent;
import edu.tufts.hrilab.diarc.DiarcConfiguration;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class LLMExampleConfig extends DiarcConfiguration {
  // for logging
  protected static Logger log = LoggerFactory.getLogger(LLMExampleConfig.class);

  @Override
  public void runConfiguration() {
    createInstance(edu.tufts.hrilab.llm.LLMComponent.class, "-endpoint <endpoint-url>");
    createInstance(edu.tufts.hrilab.action.GoalManagerImpl.class, "-goal llmExample(self) -beliefinitfile demos.pl agents/agents.pl -asl domains/llm/llmExample.asl");
  }
  
  // start the configuration
  public static void main(String[] args) {
    LLMExampleConfig config = new LLMExampleConfig();
    config.runConfiguration();
  }
}
```

NOTE: be sure to make the following changes to the above code:
* change the package path `edu.tufts.hrilab.config.yourname` and replace "yourname" with what you named your directory.
* change the <endpoint-url> to point to your LLM (e.g., -endpoint http://my.llm.com:8080).

Run your new configuration file from the DIARC directory with the following command.

```bash
./gradlew launch -Pmain=edu.tufts.hrilab.config.yourname.LLMExampleConfig
```

You should see the model output some Javascript code print out in the terminal after the request completes.
Edit the action script at `core/src/main/resources/config/edu/tufts/hrilab/action/asl/domains/llm/llmExample.asl`.

By changing the prompt in the line

```java
String !message = "Create a javascript function that takes a string and returns it in reverse character order.";
```

and re-running the configuration with the gradle launch command you should see a new output.