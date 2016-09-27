This is just a basic checklist. Each code review is different. The overall goal is to improve the code design to be encapsulated, generalized, and efficient.

## Process Information

This is what I go through at the start and end of the code review.

### Pre-Check Steps

- [ ] Verify with the student Github is up to date.

- [ ] Verify there have been no commits since the latest project release.

- [ ] Verify the latest project release passes the tests. **This is only necessary if there was a new release after the issue was closed, and for later projects like multithreading.**

### Eclipse Setup

- [ ] Clone project into Eclipse.

- [ ] Switch to a `review` branch (or similar name).

### Post-Review Steps

- [ ] Commit and push changes to Github.

- [ ] Open a pull request and assign to the student and the appropriate milestone. 

- [ ] If the student passed the code review, update the grade on Canvas. Indicate the student may move on to the next project in the pull request. Here is some sample text you can copy/paste into the pull request description:

  ```
Congratulations, you passed code review! The next steps are:
 
1. Click the "Merge Pull Request" button to merge the `review` branch into the `master` branch on Github.
2. Click the "Delete Branch" button to delete the `review` branch after the merge is complete.
3. Pull the changes to the `master` branch into your Eclipse environment.
4. Address any remaining `TODO` comments before starting the next project, and make a final project release for this project. **Please do not skip this step!**
5. Begin working on the next project.
```

- [ ] If the student did not pass the code review, indicate the student should address the comments and resubmit. Here is some sample text you can copy/paste into the pull request description:

  ```
Please resubmit your project. The next steps are:
 
1. Click the "Merge Pull Request" button to merge the `review` branch into the `master` branch on Github.
2. Click the "Delete Branch" button to delete the `review` branch after the merge is complete.
3. Pull the changes to the `master` branch into your Eclipse environment.
4. Address all of the `TODO` comments. Post on Piazza if there are any comments you do not understand.
5. Follow the same process (creating a project release, opening an issue, and signing up for code review) to resubmit your project. Please do this within a week of this review.
6. *Do not begin working on the next project unless you are concerned about the next checkpoint.* We will not review the code for the next project until you pass code review for this project!
```

## Review Information

This is what I am looking for during each code review.

### Basic Checks

- [ ] **Warnings:** Check for warnings. If there are any warnings, discuss and fix.

- [ ] **Comments:** Check for informative Javadoc comments. There should be comments for all classes and methods, the parameters, return values, and exceptions should be documented, and the comments should describe functionality but not implementation (unless implementation is important for some reason).

- [ ] **Code Style:** Check for code style. This includes consistent indentation and formatting. Eclipse can be formatted to show leading and trailing whitespace, which helps this process.

- [ ] **Naming:** Check class names, method names, member names, and other variable names. Also make sure appropriate keywords (e.g. private, static, final) are used.

- [ ] **Exceptions:** Check exception handling. The Driver.main() method should not throw any exceptions. The stack traces should never be output. Warnings output to the console should be user-friendly but informative.

### General Concepts

- [ ] **Generalization:** Only the `Driver` class should contain project-specific code (argument parsing, exception handling). All other classes should be generalized, even if the functionality is not necessary for the current project. 

- [ ] **Encapsulation:** Make sure the `private` keyword is used for members and methods where appropriate, and that private mutable references are not needlessly exposed.

- [ ] **Code Reuse:** Look for places where there is repeated code, and discuss ways to reuse code instead.

- [ ] **Efficiency:** Look for places where the code is using unnecessary memory, unnecessarily using string concatenation, causing unnecessary copies (such as `toArray()` methods), looping unnecessarily, or places where the logic can be simplified.

### [[Project 1 Inverted Index|Project 1]]

- [ ] **Class Design:** Check how the functionality is split between classes. Make sure to follow good design patterns for classes that primarily store data versus classes that primarily perform actions.

- [ ] **File NIO:** Check that the `File` class is not being used. Instead, the code should use the `Path`, `Paths`, and `Files` classes, try-with-resource blocks, and efficient buffered reading and writing.

- [ ] **Principles:** See above for generalization, encapsulation, code reuse, and efficiency (with the reading and writing to file). These tend to be issues for the first project.

### [[Project 2 Partial Search|Project 2]]

Pending

### [[Project 3 Web Crawler|Project 3]]

Pending

### [[Project 4 Multithreading|Project 4]]

Pending

### [[Project 5 Search Engine|Project 5]]

This project is graded during finals week. It is less of a code review, and more of a demonstration of the search engine functionality.