So, let's say you're a product owner coming onto a team that has been doing a bit of Cucumber work already...

We're going to cover:

1. [Recommendations for P.O.'s cloning a repo containing feature files](#cloning-a-repository)
2. [Running an initial report to view feature entries](#running-an-initial-report)
3. [Editing feature files (adding, modifying features)](#editing-feature-files)
4. Pushing edits back to the git repo
   1. [Branching](#branching)
   2. [Branch management](#branch-management)
   3. [Pull requests](#pull-requests)


----

### Cloning a repository

Since this repository has feature files, we'll start here.

1. Install git for command line, if you're confident with command line, or a GUI (graphical user interface), such as [GitHub Desktop](https://desktop.github.com/) or [Git Fork](https://git-fork.com/)
2. Run clone command
   1. **CLI** (command line interface)
    ```bash
    $ git clone https://github.com/cerner/cucumber-forge-desktop.git
    ```

   2. **Git Fork**
      - ![Menu](https://i.imgur.com/mAHbMZv.png)
      - ![Clone Dialog](https://i.imgur.com/uw06Jbr.png)
      - Then click `Clone`

3. Clone complete! (If other errors occur, you're best bet is to [search it](https://duckduckgo.com))

---

### Running an initial report

Assuming you have the [latest version of Cucumber Forge](https://github.com/cerner/cucumber-forge-desktop/releases/latest) downloaded & installed:

1. Launch cucumber-forge-desktop.
2. Click the Open Folder icon in the upper right to select your sources folder.
   - For this project, select the cloned folder that was clone in the above part.
   - For java-based projects, select the source folder. There is some weirdness with cucumber-jvm wherein features can be copied to the target folder, doubling the amount of features.
3. (Optionally) Filter the report by entering a tag in the filter area,
![Filter Text box](https://i.imgur.com/cDS9V57.png)
then click the filter button.
![Filter Buitton](https://i.imgur.com/mOwgdzA.png)
3. (Optionally) Save the report using the Save (floppy disk) icon and selecting a file to save the report in.
![Save Button](https://i.imgur.com/fUZOYww.png)
---

### Editing Feature Files

You'll need to have some sort of text editor or IDE (integrated development environment). 
Some text editors that work well for this are:
- [Atom](https://atom.io) w/ [Cucumber](https://atom.io/packages/cucumber) package
- [Visual Studio Code](https://code.visualstudio.com/) w/ [Gherkin](https://marketplace.visualstudio.com/items?itemName=alexkrechik.cucumberautocomplete) plugin

1. In your respective editor, open the folder by adding it as a project folder. In Atom, the shortcut is Ctrl-Shift-A, or clicking File -> Add Project Folder...

2. Open a .feature file from the left-side pane. For cucumber-forge-desktop, these are found in the `features` directory and use the `.feature` extension.

3. Make changes based on your team's design standards and wording patterns. These aren't covered here, as they are too diverse per-team.

4. Save your changes with the standard shortcut (ctrl-s on Windows, cmd-s on mac) or the File -> Save/Save All option, depending on if you have multiple changes or just one file.


---

### Contributing Back

#### Branching

1. After making changes or before, branches can be created for your change. Depending on your team, organization, or personal standards for branch naming, devise an applicable branch name. e.g.: My team uses the format `feature/Story-Number` such as `feature/FORGE-123` if our queue identifier is FORGE.

2. Within the command line interface, or Git desktop client of your choice. Create the branch.
   - **CLI**
     ```bash
     $ git checkout -b feature/FORGE-123
     ```
   - **Git Fork**
        - Right click on the current branch and select "Create New Branch"
        - ![Branch](https://i.imgur.com/au0VKwg.png)
        - Enter the name chosen in step 1 and click "Create and Checkout"

---

#### Branch management

These are mostly just guidelines and practices that have treated me well over time.

Use with priority to team practices towards history, naming, rebasing, etc.

- Commit immediately after making a change.
- Extra branches for experiments is OK.
- If someone pushes to the parent branch ahead of you, rebase and sync your branch with `git push --force-with-lease`, ensuring to specify your branch _only_. The allowance of this will often vary between teams based on size and process for maintaining exact history, some teams prefer syncing by merging upstream changes into your branch.

Committing changes:
- Commit changes in your current working directory using `git commit` or using the "Changes" pane in your desktop client. That pane is called "Changes" in Git Fork. To provide a message in the command line, provide the `-m` flag with a comment in quotations. i.e.: 
```bash
$ git commit -m "this is a test commit"
```

---

#### Pull Requests

Now that you've created your branch and made changes, it's time to contribute them back to the project.

The easiest way to to this is with a Pull Request.

Once you have pushed your code to the repository or your personal fork of the repository, using either the "Push" button on desktop clients or `git push origin feature/FORGE-123` (where `feature/FORGE-123` represents the branch name created above), you'll need to create a pull request.

If it has been some time since you pushed your code, the easiest way to access the current list of pull requests and to start a new one is by visiting the **Pull Requests** tab on the repository, [as here](https://github.com/cerner/cucumber-forge-desktop/pulls).

1. Click the green "New Pull Request" button to start the form for creating a pull request.
2. Select the Branch from the drop-down on the right:
![Branch Dropdown](https://i.imgur.com/5upm7Eb.png)
3. If you are submitting a pull request from across a fork and GitHub does not immediately detect it, click the [compare across forks](#x) link on the form to enable the repository dropdown, and select your fork from the "head repository" drop down either on the right or below.
4. Click the green "Create Pull Request" button. This does not immediately submit the pull request, it simply takes you to a page where you can edit the title and body of your pull request, as well as add any labels, reviewers, or assignee depending on your access on the repository.
5. **IMPORTANT!** It is common and best practice for repositories to have forms inside of the text area to fill out, with information such as a link to the issue in an issue queue, a checklist of tasks to be completed before submitting the pull request, or documentation of the intention of the pull request. These should be filled out in the most detailed manner possible. Provide screenshots as able and applicable.
6. (Optional) If you are creating a draft pull request per a team process, click the white down-pointing arrow next to the "Create pull request" button and select "Create draft pull request". This will be used shortly after filling out the body and reviewers.
7. It is common for teams to have code owners configured for automatic reviewer assignment. If there are not any automated entries and you know who to add, add persons by selecting the gear icon next to "Reviewers" and search for/select desired reviewers.
8. If an assignee is not automatically selected and you know who to select, follow the same process as with reviewers.
9. If there are labels that your team typically configures, you can add these before submitting the pull request.
10. Click the green "Create pull request" or "Draft pull request" button, depending on your actions in step 6.
11. Now you should collaborate with the maintaining team to have the code reviewed. This can consist of multiple cycles of editing, committing, and editing files further.