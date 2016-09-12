This guide will help you setup your projects for the first time. This assumes you have already followed the [[Setting Up SSH Keys]] guide. 

## Eclipse Projects

You must setup two Eclipse projects: `SearchEngine` for your project solution/submission, and `SearchEngineTests` for all of the project verification tests. 

The projects are separated because you can push and pull (read and write) to your submission repository but only pull (read) from the test repository, and this allows us to only clone your project code (and not the giant output files) when we are verifying your projects.

### Importing the `SearchEngine` Project

Before you can import your project solution/submission repository, you must create it. For this, click the Github Classroom link located at:

<https://github.com/usf-cs212-2016/project-tests>

Once your project repository is ready, copy the "Clone with SSH" link. The link should look similar to:

```
git@github.com:usf-cs212-2016/project-username.git
```

Replace `username` with your Github username. Then, use the "Import Projects from Git" feature in Eclipse to import this project:

![](https://usf-cs212-2016.github.io/images/import-project.png)

When complete, you should see the project `SearchEngine` in the Java perspective of Eclipse. There will be only a single `Driver` class with a boiler-plate `main(String[])` method. You may modify this class as necessary according to your project design.

To make sure everything is setup correctly, try making a superficial change to the `Driver` class and commit and push your changes to Github. You should see those changes when you view your code on Github.

### Importing the `SearchEngineTests` Project

After you have imported the `SearchEngine` project, then you should import the `SearchEngineTests` project. Please do not do this out of order!

For this, use the "Import Projects from Git" feature again with the following clone URL:

```
git@github.com:usf-cs212-2016/project-tests.git
```

When complete, you should see the project `SearchEngineTests` in the Java perspective of Eclipse. Keep in mind this is a read-only repository. You will not be able to commit and push any changes you make to this project.

### Verifying Environment

You will need to make sure both the `SearchEngine` and `SearchEngineTests` projects are open in Eclipse, and that the `SearchEngine` project is part of the build path for the `SearchEngineTests` project:

![](https://usf-cs212-2016.github.io/images/project-build-path.png)

If so, then you should be able to run the project tests locally (see below).

## Local Testing

Projects 1 through 4 have associated JUnit test suites available in the `SearchEngineTests` project in Eclipse. For example, Project 1 will be tested using the test suite in `Project1Test.java` when we verify you have met the functionality requirements.

However, while debugging your projects, you should *NOT* run these test suites. Instead, focus on the test classes specific to that project first. For each project, those are:

- **Project 1:** `IndexTest.java`
- **Project 2:** `SearchTest.java`
- **Project 3:** `CrawlTest.java`
- **Project 4:** `ThreadTest.java` and then `StressTest.java` (only if you are passing `ThreadTest.java`)

Within those test classes are inner classes. The great thing about JUnit is you can run all of the tests in the class, all of the tests within an inner class, or an individual test. For example, in `IndexTest.java` you can right-click the inner class name `ArgumentTest` and choose to run just those JUnit tests or right-click the test name `testNoArguments()` to run that test only.

If you are failing any of the tests, focus on the first failing test in the file. You should only run that first test when debugging. Fixing that test *might* fix the other failing tests later in the file!

## Remote Testing

You should not try to remotely test your code until you are passing all of the associated tests locally. To remotely test your code, you should:

1. Log into [GitHub](https://github.com/usf-cs212-2016) and browse to your project submission repository. Follow the [Creating Releases](https://help.github.com/articles/creating-releases/) guide to create a project release. You must use the format `v#.#` where the first `#` is the project number, and the second `#` is the version number. 

  For example, if this is your first release of project 1, the version number should be `v1.0`. Your second release of project 1 should be `v1.1`. When you move on to the next project, the version number should reset. So, the first release of project 2 should be `v2.0`.

2. SSH into one of the LS G12 lab computers.

3. Run the `project` script as follows:
  ```
  /home/public/cs212/project GitHubUserName v#.#
  ```
  Replace `GitHubUserName` with your **GitHub** username, and `v#.#` with your 

More pending.

## Debugging Tests

When running the tests locally, you can debug what went wrong as follows:

- Look at the test output in the [JUnit view](http://help.eclipse.org/neon/topic/org.eclipse.jdt.doc.user/gettingStarted/qs-junit.htm?cp=1_1_0_15) to determine whether there was an exception or a mismatch in output.

- Use Eclipse to [compare your output and the expected output](http://help.eclipse.org/neon/topic/org.eclipse.platform.doc.user/tasks/tasks-68.htm?cp=0_3_8) to determine what happened. The output of your code is automatically saved in the `out` directory in the `SearchEngineTests` project when you fail a test.

  *Note that the Eclipse compare view only works when comparing 2 small files. For larger files, you need to look at the actual and expected output separately.*

- Look at the arguments used in the test, and use those to run your `Driver` class manually. You can also use the Eclipse Debugger or logging to assist with debugging when running your code manually.

However, the tests provided are made to verify your project solution. They are not designed to help you debug code. You are encouraged to write your own tests specific to your code design for this. 
