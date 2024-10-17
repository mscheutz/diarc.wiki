Starting with version 0.1.7-ALPHA, it is now possible to specify a DIARC Configuration with a YAML file, instead of needing to write a Java class that extends the DIARC Configuration class (both options are now supported).

# Launching a DIARC YAML Configuration

```bash
./gradlew launch -Pyaml=path/to/myConfig.yaml
```

To pass flags for the `disableWhen` and `enableWhen` options, do this:

```bash
./gradlew launch -Pyaml=path/to/myConfig.yaml --args="-noRobot"
```

# YAML Syntax

Here's an overview of the YAML syntax. The only required field for each DIARC Component is `component`. Everything else is optional. See below for an explanation of each option.

```yaml
component: path.to.Component1
args:
  arg0: [ val0, val1 ]
  arg1: val3
  flags: [flag0, flag1]
disbleWhen: [noRobot]
content:
  type0: |
    data line 0
    data line 1
---
component: path.to.Component2
args:
  arg2: [ val4, val5 ]
  arg3: val6
enableWhen: [noRobot]
content:
  type1: |
    data line 0
    data line 1
    data line 2
  type2:
    single line data
```

## component (required)
The fully qualified Java classpath to a DIARC Component. This specifies which DIARC Component to instantiate.

`---` This line is required between component blocks.

## args (optional)
The arguments to pass to the DIARC Component. These are key/value pairs:
* `key`: name of the command line arg
* `value:` arg value(s)

A value can be a list of values ([ val4, val5 ]) or a single value (val6). The command line options for a DIARC component can be seen by running `./gradlew launch -Pmain=path.to.Component --args="-help"`

`flags:` The flags arg is a special arg reserved for command line arguments that do not accept a value (e.g., -turnOn)

## content (optional)
Generally, configuration information is loading into a component by configuration files, but the content block offers an alternative way to specify configuration data. This is specified as a key/value pair:
* `key`: name of the command line arg that accepts a configuration file (type0 or type1 in the example above)
* `value:` configuration file data

**IMPORTANT:** the `|` or `>` is YAML syntax telling the parser to preserve (|) or fold (>) newlines. The (|) is often required to properly parse content in DIARC Components.  

## disableWhen/enableWhen (optional)
It's often useful to be able to enable/disable subsets of components without having to modify your YAML file. A common use case is to use the same configuration with a real robot and with a mock setup (no robot) for testing or development. Launching the above example would instantiate Component1 by default (disableWhen: [noRobot]) but not Component2 (enableWhen: [noRobot]) because the `noRobot` flag is not set by default.

To set disableWhen/enableWhen flag(s), simply pass the flag(s) to the --args="" when launching the yaml config (i.e., --args="-noRobot -noCamera").