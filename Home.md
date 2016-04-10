# Welcome to the SOEN 341 project wiki!

## Information
- ~~Deliverable 3 is due on **Wednesday, March 30, 2016**~~
   - ~~1. Testing Report~~
       - ~~1.1 Test Coverage~~
       - ~~1.2 Test Cases~~
   - ~~2. System Delivery~~
       - ~~2.1 Installation Manual~~
       - ~~2.1 User Manual~~
   - ~~3. Final Cost Estimate~~
   
- ~~Deliverable 2 is due on **Wednesday, March 23, 2016**~~
   - ~~Notes (bonus points):~~
        - ~~Add Balsamiq User Interface wireframe pictures (https://balsamiq.com/)~~
   - Feedback:
     - a
     - b
     - c

- ~~Deliverable 1 is due on **Thursday, February 10th, 2016**~~
   - ~~Requirements, Scope, and Plan (See Dropbox):~~
        - ~~Presentation~~
        - ~~Project Description~~
        - ~~Goals and Constraints~~
        - ~~Resource Evaluation~~
        - ~~Scoping~~
        - ~~Solution Sketch~~
        - ~~Plan~~
        - ~~Prototyping~~
    - Notes:
        - Use Case Briefs
        - Extras give us extra points

- ~~Deliverable 0 is due on **Wednesday, January 13th, 2016**~~
   - ~~Team Members~~
   - ~~Domain Model diagram and a brief description (see Dropbox)~~
   - ~~Team Name~~
   - ~~System Name~~
   - ~~Brief description of the system (see Dropbox)~~

- ~~Feedback:~~
   - ~~Team name, project name, and members on cover page~~
   - ~~Diagrams should be created with ArgoUML~~
   - ~~Bullet point description of domain model entities~~

## Git
- When you take a task, please create a new branch. The branch name should **always** start with a **verb**. For instance, if my task is to create the Student model, then my branch should be called "CreateStudentClass" or "ImplementStudentModel" (notice the lack of whitespace). When you are finished, merge the branch into our main branch (to be determined soon).

        git checkout -b "CreateStudentClass"
 
- Each commit inside a branch should always begin with a verb (use present tense). Assuming that I am working in the CreateStudentClass branch, a commit may look like:

        git commit -m "Create student constructor" 

- Of course, you may also have commits that fix defects or modifies the logic. In those cases, simply explain it in your commit message. For example:

        git commit -m "Fix student constructor; replace student ID type from double to int"

If you are uncertain, please ask someone. Finally, don't forget to **fetch/pull** and **push** regularly!

To add to the development branch: 
- create a new branch locally called "development" (git checkout -b development). 
- Whenever you have a task to do, branch your new task off the development branch instead of master.
- To get the changes that are already on development, navigate to your development branch and use git pull origin development


### Messaging
We use Slack to communicate, sign up at [Slack](https://slack.com/signin) with **soen341.slack.com** as our domain. You may download any of the available [clients](https://slack.com/downloads).

### Flask Tutorial
For starters, here is an excellent Flask tutorial:
http://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world/page/5

**A brief explanation on how to run the flask application on Windows:**
- Install Python2.7.11 [download link](https://www.python.org/downloads/)
- Set your system environment variables: Add C:\Python27\ and C:\Python27\Scripts\ to your PATH variable.
- Open the command prompt (cmd) and write "pip install Flask". If it doesn't work check your PATH variable again.
- To run the flask application, open the cmd and write: Python.exe C:\Users\YourUser\Desktop\soen341\run.py <br>(Alternatively, double click or open run.py directly).
- It will then say: Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
- Go to that address and voila!

### Team Directory
- Robert McAuley - mcauley.robert@live.com
- David Dubé - daviddube91@hotmail.com
- Harrison Andriamanantena - harrison.a101@hotmail.com
- Joshua Chan-Fee - joshuachanfee@gmail.com
- Philippe Kuret - philippekuret@gmail.com
- Ioan Cioca - ioancioca@yahoo.ca
- George Kolampas - gkolampas@gmail.com
- Simeon Cvetkovic - bitugos@gmail.com
- Ali Douch - alidouch@hotmail.com
- Darrel-Day Guerrero - ddayy.guerrero@hotmail.com


