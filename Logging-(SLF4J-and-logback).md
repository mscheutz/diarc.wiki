## Logging Configuration

This page is about how to do logging in DIARC as you would in any other large scale software project. DIARC uses the SLF4J API with the logback implementation. By default logging is set to log the INFO level (which also logs the ERROR and WARN levels). To use your custom
logging settings, set the `diarc.loggingConfigFile` gradle property in your local gradle.properties to point to your local logging file.

`diarc.loggingConfigFile=path/to/your/logging.xml`

For reference, the default file is located at `core/src/main/resources/default/logback.xml`

## Using Loggers in your DIARC Code

Now, on to the meat of how to do it.  It's trivially easy.  Add a log member to each class you'd like to do logging from (you'll need to 
import org.slf4j.Logger and import org.slf4j.LoggerFactory):

    Logger log = LoggerFactory.getLogger(YOURCLASSNAME.class);

or simply

    Logger log = LoggerFactory.getLogger(this.getClass());

and then to log an error you'd simply do:

    log.error("My spoon is too big!");  // or
    log.error("This object doesn't look right {}", obj);  // or
    log.error("These objects don't look right obj1: {} obj2: {}", obj, obj2);  // or
    // Where {} is a convenience template that gets replaced with the object's toString() to avoid having to do String concatenation.

There are also `log.warn()`, `log.debug()`, and `log.info()` options.  You get the idea.