# Repositories

A repository is a folder named `.git`. This folder is usually compressed into a file and stored in the cloud.
The repository folder contains all the information, data, and files in a project, including every single version of every file.

When a repository is cloned, the .git file is downloaded and extracted into a `.git` *folder*. This folder is often hidden from default operating system file explores. After extraction, the Git Client "checks out" the default branch. A `checkout` is a process that loads all the files from a specific point in time (specific commit) into the project directory. At this point, all the files are visible in the directory containing the `.git` folder.

# Branching

When working on a project, people are going to have a bunch of different features or ideas in progress at any given time – some of which are ready to go, and others which are not. Branching exists to help manage this workflow.

Creating a branch creates an environment where you can try out new ideas. Changes made on a branch don't affect the master branch, so you're free to experiment and commit changes, safe in the knowledge that your branch won't be merged until it's ready to be reviewed by peers.

Branching is a core concept in Git. There is only one rule: 
> **Anything in the master branch is always deployable.**

That means in the `master` branch
* There is **bug-free** code (as much as possible)
* **No build errors**
* **All code** has been **reviewed** by peers

When creating branches, the name should be descriptive so that others can see what is being worked on.

# Committing

Once a branch has been created, it is time to start making changes. 

Git ignores all changes in the repository directory. Whenever you add, edit, or delete a file, it will be ignored unless the file is added to Git's list of tracked files, called the `INDEX`. Adding files to the index is often called `Staging` and `Unstaging`. Everything *except* for unstaged files are stored in the `.git` folder.

Once a set of changes have been staged, you are ready to make a **commit**, or a snapshot of all the changes.

* Commits create a transparent history of your work that others can follow to understand what you've done and why.
    * Each commit has an associated commit message, which is a description explaining why a particular change was made.
* Each commit is considered a separate unit of change.
    * This lets you roll back changes if a bug is found, or if you decide to head in a different direction.
* Commits are stored in the `.git` folder
* Commits have an associated branch

## Commit Messages

**The Seven Rules of a Great Git Commit Message**

1. Separate subject from body with a blank line
    * i.e., the second line is always blank
2. Limit the subject line to 50 characters
    * Keeping subject lines at this length ensures they are readable
3. Capitalize the subject line
    * The commit subject is a title
4. Do not end the subject line with a period
    * The commit subject is a title, not a sentence
5. Use the imperative mood in the subject line
    * Write the summary line and description of what you have done in the imperative mode, that is as if you were commanding someone. Start the line with "Fix", "Add", "Change" instead of "Fixed", "Added", "Changed"
6. Wrap the body at 72 characters
    * Git never wraps text automatically, so put `enter` characters every 72 characters.
7. Use the body to explain what and why vs. how

### Example

```
Summarize changes in around 50 characters or less

More detailed explanatory text, if necessary. Wrap it to about 72
characters or so. In some contexts, the first line is treated as the
subject of the commit and the rest of the text as the body. The
blank line separating the summary from the body is critical (unless
you omit the body entirely); various tools like `log`, `shortlog`
and `rebase` can get confused if the blank line is left out.

Explain the problem that this commit is solving. Focus on why you
are making this change as opposed to how (the code explains that).
Are there side effects or other unintuitive consequences of this
change? Here's the place to explain them.

Further paragraphs come after blank lines.

 - Bullet points are okay, too

 - Typically a hyphen or asterisk is used for the bullet, preceded
   by a single space, with blank lines in between, but conventions
   vary here

If you use an issue tracker, put references to them at the bottom,
like this:

Resolves: #123
See also: #456, #789
```

Commit messages are important, especially since Git tracks your changes and then displays them as commits once they're pushed to the server. By writing clear commit messages, it is easier for other people to follow along and provide feedback.