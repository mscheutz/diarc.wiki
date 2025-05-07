
## Testing with Gradle
To run all tests:

`./gradlew test`

The tests in DIARC are divided into two categories: (1) core unit tests and (2) integration tests.

1. Core unit tests live in the `:core` subproject and test low-level functionality of individual
   DIARC components and classes. To run all unit tests in a Java package:

`./gradlew :core:test --tests "edu.tufts.hrilab.action.*"`

2. Integration test live in the `:config` subproject and test multi-component DIARC configurations.
   To run a specific integration test:

`./gradlew :config:test --tests "edu.tufts.hrilab.demos.MultiRobotCaddyDemoTest"`

Other advances testing options:
* `-Pdiarc.test.enableLogging=true` to run tests with logging turned on.
* `-Pdiarc.test.generativeMode=true` To run an integration test in generative mode (i.e., generative ground truth for test output). NOTE: Older  DIARC versions (pre 0.1.4-ALPHA) use the `-PgenerativeMode=true` flag.