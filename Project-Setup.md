This guide will help you setup your projects for the first time. You should not need to do this more than once unless you reinstall your computer.

## Eclipse Projects

Pending

## Local Testing

Pending

## Remote Testing

Pending

## Debugging Tests

When running the tests locally, you can debug what went wrong as follows:

- Look at the test output in the [JUnit view](http://help.eclipse.org/neon/topic/org.eclipse.jdt.doc.user/gettingStarted/qs-junit.htm?cp=1_1_0_15) to determine whether there was an exception or a mismatch in output.

- Use Eclipse to [compare your output and the expected output](http://help.eclipse.org/neon/topic/org.eclipse.platform.doc.user/tasks/tasks-68.htm?cp=0_3_8) to determine what happened. The output of your code is automatically saved in the `out` directory in the `SearchEngineTests` project when you fail a test.

  *Note that the Eclipse compare view only works when comparing 2 small files. For larger files, you need to look at the actual and expected output separately.*

- Look at the arguments used in the test, and use those to run your `Driver` class manually. You can also use the Eclipse Debugger or logging to assist with debugging when running your code manually.

However, the tests provided are made to verify your project solution. They are not designed to help you debug code. You are encouraged to write your own tests specific to your code design for this. 
