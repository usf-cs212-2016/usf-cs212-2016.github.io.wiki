## Homework Writeups

<table><tbody><tr>
<td>
<a href="https://classroom.github.com/assignment-invitations/799eccec14c54a425349ee08952d3312">WordIndex</a><br/>
<a href="https://classroom.github.com/assignment-invitations/c0ebb66c843062aee7cde50fe4ee5cfd">SimpleJSONWriter</a><br/>
<a href="https://classroom.github.com/assignment-invitations/9bbf3032f4e8f50ea8540b37ab85d6bc">ArgumentParser</a><br/>
<a href="https://classroom.github.com/assignment-invitations/02357e1c5640f9f45ec106f98214ced4">PathComparators</a><br/>
<a href="https://classroom.github.com/assignment-invitations/f4b21ebe4b8cbbd50781797e91bdfdb1">LinkParser</a><br/>
</td><td>
<a href="https://classroom.github.com/assignment-invitations/4baf24a731b6d22808a3330b465950d8">HTMLCLeaner</a><br/>
<a href="https://classroom.github.com/assignment-invitations/91f1abc203ee890b669adb6fd34e6765">HeaderServer</a><br/>
<a href="https://classroom.github.com/assignment-invitations/76447c31c451aa9c79b117ca018ae71b">ReadWriteLock</a><br/>
<a href="https://classroom.github.com/assignment-invitations/66bcb2c98c81bb8723704d271f70f098">PrimeFinder</a>
</td>
</tr></tbody></table>

## Homework Setup

1. **One-Time Setup:** You need to setup your SSH keys on your local system, the lab systems, and GitHub. See the [[Setting Up SSH Keys]] guide for detailed steps. You only need to do this once.

2. **Setup Repository:** Click the Github Classroom invitation link in the `README.md` file in the homework template. This will automatically setup a private Github submission repository for you in the `usf-cs212-2016` organization. Only you, the TAs, and the instructor will have access.

3. **Import into Eclipse:** Use "Import Projects from Git" to import the template files into Eclipse. See the [[Import Projects from GitHub]] guide for detailed steps. If you follow these steps, then you will be able to commit and push your homework solution directly from Eclipse.

## Homework Testing

While you are working on the homework solution, you should test your code locally. You can do this using the provided JUnit tests, but you are also recommended to write your own test code too.

Before you submit the homework, you should test your submission remotely. If it passes remotely, then it will also pass when the teacher assistants grade your homework. Details are below.

### Local Testing

Most of the Java classes provided to you do not have a `public static void main(String[] args)` method, so you cannot run those files normally. You are welcome to create a `main()` method for testing purposes if you want.

However, you should also run the JUnit tests provided with the homework template. Those can be found in the `test` subdirectory. You should focus on only the first test in the file, and the move on from there. It is important you only try to pass one test at a time, because the changes you make may affect other tests. If you are unsure how to run JUnit tests from Eclipse, please post on Piazza, stop by office hours, or stop by the CS Tutoring Center.

### Remote Testing

You can test your homework remotely by running the `/home/public/cs212/homework` script on one of the LS G12 lab computers. 

To [log in remotely to a lab computer](http://tutoringcenter.cs.usfca.edu/resources/logging-in-remotely.html), you first need to SSH into `stargate.cs.usfca.edu` and then into `g12##.cs.usfca.edu` where `##` is a 2 digit number between `01` and `28`. Then, you run the `/home/public/cs212/homework` script. The first argument should be your **Github** username, and the properly capitalized homework name as the second argument. 

On a Mac or Linux system, this is essentially:

```
ssh csuser@stargate.cs.usfca.edu
ssh g12##@cs.usfca.edu
/home/public/cs212/homework gituser HomeworkName
```

Replace `csuser` with your USF CS username, `##` with a number of a lab computer between `01` and `28`,  `gituser` with your Github username, and finally `HomeworkName` with the properly capitalized homework name.

For example, I would enter the following commands on my Mac or Linux system to test the `WordIndex` homework remotely:

```
ssh sjengle@stargate.cs.usfca.edu
ssh g1207@cs.usfca.edu
/home/public/cs212/homework sjengle WordIndex
```

(My CS username and Github username are the same.)

#### Bonus: Aliases 

You will be doing this quite a bit, so I recommend making an alias. For example, I can add the following line to my `~/.bashrc` file on a lab computer:

```
alias hw="/home/public/cs212/homework sjengle"
```

After logging out and in again, I can test the `WordIndex` homework using:

```
hw WordIndex
```

Not sure how to add an alias to your `~/.bashrc` file? There are lots of guides on the web, but you could run the following command from any lab computer:

```
echo "alias hw=\"/home/public/cs212/homework username\"" >> ~/.bashrc; . ~/.bashrc
```

Do not forget to replace `username` with your **Github** username before pressing Enter. After running the above line, you should be able to use `hw` instead of `/home/public/cs212/homework username` to run the homework script.

You only need to set the alias once. Every time you login again, the `.bashrc` file will re-add that alias for you.

## Homework Submission

You are essentially submitting your homework every time you commit and push to your homework repository (which you should do *often*). If you are able to successfully run the `homework` script on the G12 computers, then you can be assured your homework is properly submitted.

<table><tbody><tr><td>
:warning: If you commit to your repository after the deadline, your submission will be considered late and will be deducted points according to the <a href="https://github.com/usf-cs212-2016/usf-cs212-2016.github.io/wiki/Syllabus#homework">Homework Late Policy</a> in the syllabus.
</td></tr></tbody></table>
