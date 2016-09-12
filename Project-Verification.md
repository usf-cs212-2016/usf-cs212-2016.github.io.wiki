To earn credit for the project checkpoint and sign up for code review, you must first test your project remotely and have it verified by the TAs.

# Creating Project Releases

You must create a project release to test your code remotely using the `project` script on the G12 lab computers. To create a project release, follow these steps:

1. Log into the [CS 212 GitHub Organization](https://github.com/usf-cs212-2016) and browse to your project submission repository. The URL should be similar to:

  ```
  https://github.com/usf-cs212-2016/project-username
  ```

  Replace `username` with your **GitHub** username. 

2. Follow the [Creating Releases](https://help.github.com/articles/creating-releases/) guide to create a release of your project. **Use the `v#.#` format for the version number, where the first # is the project number, and the second # is the version number.**

  For example, for your first release of project 1, the version number should be `v1.0`. Your second release of project 1 should be `v1.1`. When you move on to the next project, the version number should reset. So, the first release of project 2 should be `v2.0`.

  :information_source: *You can think of this process as creating a special tag in your commit history, or creating a named checkpoint marking a "major version" of your code.*

You should never delete a project release. This allows us to track how many times you had to resubmit your project. 

# Testing Projects Remotely

Now that you have created a project release, you can run the `project` script on the LS G12 lab computers using these steps:

1. SSH into one of the LS G12 lab computers.

2. Run the project script as follows:

  ```
  /home/public/cs212/project GitHubUserName v#.#
  ```

  Replace GitHubUserName with your GitHub username, and v#.# with your

You should pass 100% of the tests. If not, look in your home directory for the script report. It will show you which tests passed and failed, and any exception output that occurred.

# Requesting Verification

If you are passing all of the tests, then you can request verification from the TAs. To do this, follow these steps:

1. Log into the [CS 212 GitHub Organization](https://github.com/usf-cs212-2016) and browse to your project submission repository.

2. Follow the [Creating an Issue](https://help.github.com/articles/creating-an-issue/) guide to create a new issue. When you create a new issue, please make sure to do the following:

  a. Set the milestone to `Project #` where `#` is the project number. For project 1, the milestone should be `Project 1`. 

  b. Set the Assignees of the issue to both our TAs, Ethan (`@edwilcox1`) and Jump (`@JumpThanawut`). 

  c. Enter `Verify v#.#` as the title where `v#.#` is the release you want verified.

  d. Click "Submit new issue" and wait for a response from the TAs.

If you followed these instructions, then one of the TAs will verify your project is passing the tests. If everything looks good, they will update your grade in Canvas and then close the issue. They will include instructions on how to sign up for code review when they close your issue.

However, if you fail to follow these instructions and the release is not passing the tests, the TAs will **deduct** points from your grade on Canvas and ask you to open a new issue for a passing release.
