Follow these steps to import projects from the course Github repositories. 

1. First, [setup your SSH keys](https://help.github.com/articles/generating-an-ssh-key/) on every computer you wish to use with Github.

2. Find the repository you wish to import projects from. We will use the [`lectures`](https://github.com/usf-cs212-2016/lectures) repository for this example.

3. Click the "Clone or download" button and then the "Close with SSH" link. Copy the repository link for use in Eclipse later.

  ![](https://usf-cs212-2016.github.io/images/clone-with-ssh.png)

4. Open up Eclipse and [open the "Git" perspective](http://help.eclipse.org/neon/topic/org.eclipse.platform.doc.user/reference/ref-6.htm?cp=0_4_4_0_4).

5. Click "Clone a Git repository" and paste the URI you copied from Github earlier.

  ![](https://usf-cs212-2016.github.io/images/clone-git-repository.png) 

6. Click "Next" and select the appropriate branch (usually `master`).

7. **Make sure you choose a reasonable repository directory.** This should *not* be inside your workspace folder. It should be a separate folder for repositories. Click "Finish" when you are done.

  ![](https://usf-cs212-2016.github.io/images/clone-git-repository-destination.png) 

8. These steps just added the repository to Eclipse, but not the projects within it. Right-click the repository and select "Import Projects". 

9. Select "Import existing Eclipse projects" and then click the "Next" button.

  ![](https://usf-cs212-2016.github.io/images/import-projects-wizard.png) 

10. Select the projects you wish to import and click "Finish".

  ![](https://usf-cs212-2016.github.io/images/import-projects-select.png) 

11. Switch back to the "Java" perspective in Eclipse and try to run the code. If you notice there are many errors, it is possible you have to fix the build path. Right-click the project, and select "Build Path" then "Configure Build Path..." from the menus.

  ![](https://usf-cs212-2016.github.io/images/configure-build-path.png) 

12. Exactly what you need to fix depends on your setup. I recommend you double-check the "Libraries" tab and fix any libraries it was unable to find on your system.

  ![](https://usf-cs212-2016.github.io/images/java-build-path.png) 

13. Finally, keep in mind these are backed by Github repositories. You will be unable to commit modifications of read-only repositories (like the `lectures` repository) and will need to occasionally sync your local repositories with the remote versions on Github.
