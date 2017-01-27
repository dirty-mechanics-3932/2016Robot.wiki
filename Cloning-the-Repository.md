### Prerequisites
1. An **[Atlassian](https://id.atlassian.com/login?application=mac&continue=https://my.atlassian.com)** account.
2. A **[Github](https://github.com/)** account.

***

### Git Clients
SourceTree is a free and powerful **Git Client** provided by Atlassian. A **Git Client** is simply any program that interfaces with the `Git` Source Control Manager. The `Git-SCM` is a command line application that is the core of any `Git` related software.

There are many **Git Clients** available:

* GitHub Desktop
* Tower
* GitX-dev
* Gitbox
* Git Extensions
* SmartGit
* SourceTree

### Installing SourceTree

The **Git Client** we are going to use is called SourceTree.

1. Download SourceTree from [Atlassian](https://www.sourcetreeapp.com/).
2. Run the SourceTree setup and install SourceTree.
3. Once installer is finished, accept the License Agreement. **Do not click `Skip Setup`**.
4. Select `Use an existing account`.

    ![Use an existing account](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/cloning-the-repository/existing_account.png)

5. Connect your Github account as a remote.

    ![Connect Github account](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/cloning-the-repository/connect_remote.png)

6. Wait for the tools to install, it may take a few minutes. When a message pops up asking to install a global ignore file, click `Yes`.
7. If you have joined the *Dirty Mechanics 3932* Github Organization, the 2016Robot should be available for cloning. Otherwise, click `Skip Setup`.

    ![2016Robot Repository](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/cloning-the-repository/2016_robot_repo.png)

8. If the repository is available, select it. Set the `Destination Path` to a folder inside of your Eclipse *workspace* called `2016Robot` (Click [here]() for more information on setting up Eclipse). Create this folder if it does not exist. Then click `Continue`.
    If a message asking to import an SSH Key pops up, select `No`.

#### Cloning the Repository If You are Not a Part of the Github Organization

1. Click `Clone/New` button in the top right corner of SourceTree.
2. In a browser, go to the **2016Robot** repository owned by *dirty-mechanics-3932* on Github.
3. Click the `Clone or download` button and copy the *https* link.

    ![2016Robot Repository URL](https://raw.github.com/dirty-mechanics-3932/2016Robot/wiki/img/cloning-the-repository/repo_url.png)

4. Set the `Destination Path` to a folder inside of your Eclipse *workspace* called `2016Robot` (Click [here]() for more information on setting up Eclipse). Create this folder if it does not exist. The click `Clone`.

### You are now ready to [configure the project](https://github.com/dirty-mechanics-3932/2016Robot/wiki/Project-Configuration).