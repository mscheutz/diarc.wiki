# Using the LLMComponent in DIARC

This is a simple example of how to use the DIARC LLMComponent to make calls to an LLM from DIARC. Note, that the use of the GoalManager component below is optional. The GoalManager in this example is used to make calls to the LLMComponent, but any DIARC component can call the services on the LLMComponent.

Create an `example` directory at `config/src/main/java/edu/tufts/hrilab/config/example`.
Within that directory create a .java file named LLMExampleConfig.java which will serve as your DIARC configuration class.


```java
package edu.tufts.hrilab.config.example;

import edu.tufts.hrilab.diarc.DiarcConfiguration;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class LLMExampleConfig extends DiarcConfiguration {
  // for logging
  protected static Logger log = LoggerFactory.getLogger(LLMExampleConfig.class);

  @Override
  public void runConfiguration() {
    createInstance(edu.tufts.hrilab.llm.LLMComponent.class, "-endpoint <endpoint-url>");
    createInstance(edu.tufts.hrilab.action.GoalManagerComponent.class, "-goal llmExample(self) -beliefinitfile demos.pl agents/agents.pl -asl domains/llm/llmExample.asl");
  }

}
```

NOTE: be sure change the <endpoint-url> to point to your LLM (e.g., -endpoint http://my.llm.com:8080).

Run your new configuration file from the DIARC directory with the following command.

```bash
./gradlew launch -Pmain=edu.tufts.hrilab.config.example.LLMExampleConfig
```

You should see the model output some Javascript code print out in the terminal after the request completes.
Edit the action script at `core/src/main/resources/config/edu/tufts/hrilab/action/asl/domains/llm/llmExample.asl`.

By changing the prompt in the line

```java
String !message = "Create a javascript function that takes a string and returns it in reverse character order.";
```

and re-running the configuration with the gradle launch command you should see a new output.

# Setting API Keys
See the [Environment Variables](./Environment-Variables) page for details on setting environment variables.

Below are the supported environment variables for LLM Keys. The specific env variable depends on the LLM service you are using, and requires configuring the LLMComponent to use the correct LLM service.

#### OpenAI
OPENAI_API_KEY=your-key-here

#### Huggingface
HF_API_KEY=your-key-here