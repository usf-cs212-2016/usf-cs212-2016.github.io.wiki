Follow these steps to import an Eclipse project from your Github repository. These steps assume you have already followed the [[Setting Up SSH Keys]] guide.

## Import Projects into Eclipse

1. Copy the SSH link to clone your repository in Github.

  ![](https://usf-cs212-2016.github.io/images/clone-with-ssh.png)

2. In Eclipse, select "Import..." from the "File" menu. Select "Projects from Git" in the dialog window and click the "Next" button.

  ![](https://usf-cs212-2016.github.io/images/import-project.png)

3. Select "Clone URI" and click the "Next" button. Copy the SSH link into the "URI" field. 

  ![](https://usf-cs212-2016.github.io/images/clone-git-repository.png)

  The remaining fields should auto-populate---you should not need to fill anything else in. Keep in mind your values may differ from the image above.

4. Make sure the "master" branch is selected and click the "Next" button.

5. Modify the "Directory" field if you want (optional). 

  ![](https://usf-cs212-2016.github.io/images/clone-git-repository-destination.png)

6. Make sure "Import existing Eclipse projects" is selected and click the "Next" button.

  ![](https://usf-cs212-2016.github.io/images/import-existing-project.png)

7. Make sure the projects you wish to import is selected and click the "Finish" button.

  ![](https://usf-cs212-2016.github.io/images/import-projects-finish.png)

8. Double-check the project setup and try running the code. If you see errors, use the troubleshooting steps below. Otherwise, your project is ready!

## Troubleshooting

1. If you notice several errors (similar to below), it is likely something isn't quite right with the build path setup for your Eclipse project. This happens when your setup is different from expected (either you have a different version of Eclipse, Java, or named your third-party libraries differently).

  ![](https://usf-cs212-2016.github.io/images/build-path-errors.png)

2. To fix this, right-click your project folder and select "Build Path" and "Configure Build Path" from the menus. On the following window, click the "Libraries" tab. Remove everything that has a red "x" icon or is listed as "unbound" in the label.

  ![](https://usf-cs212-2016.github.io/images/unbound-libraries.png)

3. Now, we have to re-add the necessary libraries. PENDING.

