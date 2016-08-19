We will be using the latest versions of Java and Eclipse for this class. Follow the steps below to setup your home system or lab computer:

  - [ ] Make sure the latest version of [Java 8 SE JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) is installed.

    :warning: Double-check you are downloading and installing the **Java Development Kit** (not the *Java Runtime Environment*) for the **Standard Edition (SE)** (not the *Enterprise Edition (EE)*) of Java **Version 8** (not version 6 or 7). 

  - [ ] Make sure the latest version of [Eclipse Neon IDE for Java Developers](https://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/neonr) is installed.

    :warning: Double-check you are downloading and installing the **Neon** release (not the *Mars* or *Luna* releases) of the **IDE for Java Developers** (not the *IDE for Java EE Developers*).

  - [ ] Create a workspace specifically for CS 212. I recommend a folder setup similar to:

    ```
    cs212
    cs212/workspace/
    cs212/libraries/
    cs212/github/
    ```

    ...where `cs212` is your course folder, `workspace` is a subfolder for your Eclipse workspace, `libraries` is a subfolder for third-party libraries, and `github` is a subfolder for your CS 212 Github repositories. It seems simple, but it will *really* help down the line.

  - [ ] Customize your Eclipse workspace. For example:

    - [ ] Change the fonts used in the editor ([reference](http://help.eclipse.org/neon/topic/org.eclipse.platform.doc.user/reference/ref-fonts.htm)). You can find several options on [Google Fonts](https://fonts.google.com/?category=Monospace). My favorites are [Source Code Pro](https://fonts.google.com/specimen/Source+Code+Pro) Light, [Anonymous Pro](https://fonts.google.com/specimen/Anonymous+Pro), and [Incosolata](https://fonts.google.com/specimen/Inconsolata). There are many fans of [Input](http://input.fontbureau.com/) as well.

    - [ ] Customize the autocomplete code templates ([reference](http://help.eclipse.org/neon/topic/org.eclipse.jdt.doc.user/reference/preferences/java/editor/ref-preferences-templates.htm), [tutorial](http://www.ibm.com/developerworks/opensource/tutorials/os-eclipse-code-templates/), [examples](http://stackoverflow.com/questions/1028858/useful-eclipse-java-code-templates)). I usually create one for `printf` myself.

    - [ ] Change your save actions ([reference](http://help.eclipse.org/neon/topic/org.eclipse.jdt.doc.user/reference/preferences/java/editor/ref-preferences-save-actions.htm), [tutorial](http://www.ibm.com/developerworks/library/os-eclipse-clean/)). I usually remove unused imports and fix indentation at least.

    - [ ] Change the layout. I usually add the [Tasks view](http://help.eclipse.org/neon/topic/org.eclipse.platform.doc.user/reference/ref-31.htm), and move several of the other views around so I can navigate a little easier.