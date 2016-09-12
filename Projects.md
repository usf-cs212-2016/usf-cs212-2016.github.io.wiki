<table>
<thead>
<tr><th>General Information</th><th>Specifications</th></tr>
</thead>
<tbody>
<tr valign="top"><td>
<a href="#project-grading">Project Grading</a><br/>
&nbsp;&nbsp;&nbsp;&nbsp;<a href="#project-functionality">Project Functionality</a><br/>
&nbsp;&nbsp;&nbsp;&nbsp;<a href="#project-design">Project Design</a><br/>
&nbsp;&nbsp;&nbsp;&nbsp;<a href="#project-extra-credit">Project Extra Credit</a><br/>
<a href="#time-management">Time Management</a>
</td>
<td>
[[Project 1 Inverted Index|Project 1]]<br/>
[[Project 2 Partial Search|Project 2]]<br/>
[[Project 3 Web Crawler|Project 3]]<br/>
[[Project 4 Multithreading|Project 4]]<br/>
[[Project 5 Search Engine|Project 5]]
</td>
</tr>
</tbody>
</table>

:white_check_mark: **Follow the [[Project Setup]] guide to setup your projects for the first time.**  
:white_check_mark: **Follow the [[Project Verification]] guide to verify your projects and sign up for code review.**
# Project Grading

Each project grade is split into two components: functionality (evaluated with project checkpoints) and design (evaluated with code reviews). The following sections describe how these will be evaluated in more detail.

In all cases, each project *must* incorporate the functionality and design of the previous project! You should work on projects **sequentially**, meaning you should work on project 1 before starting project 2, finish project 2 before starting project 3, and so on. If you choose to work on multiple projects simultaneously (highly discouraged), it is up to you to make sure changes in one project are reflected in all projects to avoid deductions.

## Project Functionality

The functionality of your projects will be evaluated using automated system tests (testing only the final output of your program). You must receive a 100% on these tests to pass the project functionality. All tests will be released&mdash;there will not be any hidden tests that you will be required to also pass.

Since you must pass 100% of the tests, your project functionality grade is based not on *what* tests you pass but *when* you pass those tests. See the section below for details.

### Checkpoint Grading

You will receive a 100% if you pass the functionality tests by the project checkpoint deadline. These deadlines are posted on the [[Course Schedule|Schedule]] and in [Canvas](https://usfca.instructure.com/courses/1563227). 

If you pass the tests early or late, your project functionality grade will be adjusted as follows:

  - Receive +5% extra credit if you pass the project functionality tests 1 week before the project checkpoint.
  
  - Receive &ndash;10% deduction for every week after the project checkpoint it takes to pass the project functionality tests, up to a maximum of &ndash;30% off your project functionality grade.

The *tentative* checkpoint grade schedule is as follows:

| Project       |  105% |      100% |   90% |   80% |         70% |
|:--------------|:-----:|:---------:|:-----:|:-----:|:------------|
| [[Project 1]] | 09/12 | **09/19** | 09/26 | 10/03 | After 10/03 |
| [[Project 2]] | 10/03 | **10/10** | 10/17 | 10/24 | After 10/24 |
| [[Project 3]] | 10/24 | **10/31** | 11/07 | 11/14 | After 11/14 |
| [[Project 4]] | 11/14 | **11/21** | 11/28 | 12/05 | After 12/05 |
| [[Project 5]] | N/A   | **12/12** | N/A   | N/A   | N/A         |

Check the [[Schedule]] for the latest checkpoint deadlines. 

The grading for the [[final project|Project 5]] is slightly different since it will be graded during finals week. Check the [[project specification|Project 5]] for details.

### Checkpoint Verification

You do not automatically pass project functionality when the tests are passing locally on your system. Your project functionality must be verified by an instructor or TA. See the [[Project Verification]] guide for details.

<table><tbody><tr><td><div>
:ballot_box_with_check: You <em>may</em> submit projects 1, 2, and 3 for functionality testing at the same time (although this is <em>NOT</em> recommended). This is only advantageous if you fall behind and are trying to make the project <a href="https://github.com/usf-cs212-2016/usf-cs212-2016.github.io/wiki/Syllabus#pass-requirements">Pass Requirements</a> in the syllabus.
</div></td></tr></tbody></table>

## Project Design

We will use **20 minute one-on-one code reviews** with either the instructor or teacher assistants to evaluate your project design. We will be looking for the following when reviewing your code:

- Your code should follow proper code style and naming conventions.
- Your code should be well-documented using Javadoc notation.
- Your code should be object-oriented.
- Your code should be encapsulated, generalized, and reusable.
- Your code should be memory-efficient and time-efficient within reason. 

This list is not exhaustive, and exactly what we look for will vary by project. To be eligible for code review, you must first pass the functionality for that project. You may only request code review for one project per week. Projects will be reviewed one-at-a-time and sequentially (project 1 must pass before project 2 will be reviewed, and so on).

<table><tbody><tr><td><div>
:hourglass: Each code review is 20 minutes long. If we run out of time to review all of your code, you will have to follow the resubmission process before the remainder of your code will be reviewed. Please address small things before your code review so we can focus on more important matters. Make sure your code follows a style and naming convention, is well documented, and passes all tests locally and remotely. 
</div></td></tr></tbody></table> 

### Code Review Grading

You will receive a 100% when you pass the code review (no matter how many resubmissions it takes). The results of each code review may be:

  - **Pass:** This means you passed code review and do not need to resubmit this project. You may now move on to the next project. Remember to incorporate all of the functionality and design of this project in your next project!

  - **Warn:** This means you passed code review and do not need to resubmit this project. You may move on to the next project, but there are some comments you must address in your next project submission to avoid deductions in your next review.

  - **Fail:** This means you did not passed code review and must resubmit this project. You must first address all of the review comments and re-verify you are passing the project functionality tests before resubmitting your project for code review.

It is highly likely you will fail code review at least once. Deductions are only made if you do not take this process seriously and waste the time of the instructor or teacher assistants. Specifically, the project grade will be adjusted as follows:
  
  - Receive –10% deduction if the projects are resubmitted without addressing the comments from before.
  
  - Receive –10% deduction if the projects are resubmitted without passing the functionality tests first.

  - Receive –10% deduction if the projects are resubmitted without proper formatting and documentation.
  
Otherwise, you may resubmit your project for code review as many times as it takes to perfect your code. 

<table><tbody><tr><td><div>
:memo: You need to re-verify your project is passing the functionality tests before every code review! 
</div></td></tr></tbody></table>

### Code Review Appointments

The TAs will provide instructions on how to sign up for code review after you follow the [[Project Verification]] steps successfully.

## Project Extra Credit

Have you fallen behind, and worried about how the deductions are affecting your final grade? Ask the instructor about extra credit opportunities for your projects! 

Extra credit opportunities will often involve creating new unit or system tests for the projects, using new techniques (such as lambda functions) in your projects, or using other third-party packages (such as StringTemplate) in your projects. 

You must inquire on Piazza (may be private or anonymous) for extra credit opportunities to be created for different projects, but these opportunities will be opened up to any interested student (even if you have already passed that project). 

# Time Management

Learning how to manage your time for large projects is a **critical** skill for professional programmers and computer scientists. You should be spending 10 to 20 hours per week coding for this class to be successful. Keep in mind:

  - If you miss a project checkpoint, you have **double the work** to complete before the next checkpoint.

    For example, if you miss the project 1 checkpoint, you now have to try and complete both project 1 and 2 before the next checkpoint to avoid compounding deductions.

  - It takes approximately **4 to 6 weeks on average** per project for most projects to pass.

    For many projects, you will need 1 to 2 weeks to work on project functionality, and 2 or more code reviews. If the changes from code review are significant, resubmission could take a week or more each time. And, you can only request one code review per week.

  - If you fall behind on homework, you fall behind on projects. 

    The homework assignments are designed to be useful for your project (and prepare you for exams). You can often use the classes you create for your homework directly in your project.

  - Stay on top of code reviews and resubmissions! 

    Between the instructor and teacher assistants, we have enough slots for everyone to have one code review per week. But, the available times may not work with your schedule and appointments go fast towards the end of the semester.

<table><tbody><tr><td><div>
:warning: Time management is often a bigger obstacle to success in this course than the dreaded multithreading section! The further behind you fall, the harder and harder it gets to catch up. You must find the self-discipline with the flexible project deadlines to stay on track.
</div></td></tr></tbody></table>