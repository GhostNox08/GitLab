> [Learning](https://mackcloud.mackenzie.br/gitlab/fci/learning/-/blob/main/README.md) >git 

# ![logo](../logo/gitLogo.png) Git

Git is a versioning tool essential for developers. It allows for version control of all sizes of projects. Knowing how to use is is esential in order to properly manage your own projects.

## Getting started
### Installation
#### Linux
On most Linux distributions Git already comes pre-installed. But it proves useful making sure to have the latest stable version.  

On Debian/Ubuntu you:
1. Open terminal.
2. Type the command `apt-get install git`.

On Ubuntu you can pick the most recent version upstream with the commands:
`add-apt-repository ppa:git-core/ppa`  
`apt update; apt install git`
      
#### Windows
On Windows you need to: 
1.  Download the Git for Windows installer available at: https://gitforwindows.org/ or from the oficial Git SCM: https://git-scm.com/install/windows.
2. Run the installer.
3. Follow the wizard.

Another way for windows is using the portable version of git. The advantage of the portable version is not having to install an app on your machine.

[The specifics can be found here](https://mackcloud.mackenzie.br/gitlab/fci/learning/-/blob/main/git/windows-portable-git-client.md?ref_type=heads)

#### Post-installation
To check if Git was successfully installed run `git --version` on Windows Powershell or Command Prompt or your prefered Linux terminal.

Also, configuring name and e-mail is very useful and can be done with the following commands respectively:
- `git config --global user.name "Your name"`
- `git config --global user.email "youremail@example.com"`

You can verify if the configuration was successfull with the command `git config --list`

While working with git and gitLab there is also another important step. The access token enables the user to access their work whilst not exposing their password and username.

[Here is how to configure it](gitlab-personal-token.md)
### Important files
- Local git configuration: `.git/config`
- Global git configuration: `~/.gitconfig` 
- List of files to ignore: `.gitignore`
### Commands
#### Starting a repository/repo
The first step in working with git is creating a new repo or cloning an already existing one.
- `git init`: Creates a new repository on directory.
- `git clone <url>`: Clones a remote repository from an url.

> Example - Cloning libgit2's libgit2 repository  
> `git clone https://github.com/libgit2/libgit2`

#### Staging files
After creating the repository, you need to specify to git what files it must know and control. For that you use the commands:
- `git add <file>`: Adds/stages the file, in the current directory, to be committed.
- `git add .`: Adds/stages all files in the current directory

> Example - Staging the foo.md file to the commit  
> `git add foo.md`

It would be nice to know which files git knows or remove any unwanted files. This can be done by: 
- `git status`: Check what was added.
- `git rm <file>`: Delete a file.
- `git rm --cached <file>`: Tells Git to forget a file without deleting it.
- `git reset`: Unstage all files.
- `git reset <file>`: Unstage the file.

In Git a staged file is a file that is being prepared to be added to a commit. 

#### Commits
A commit is a snapshot of your project and staged files. This is the way that git is able to control the versions and rollback any problems that might arise.

##### Commiting changes
To update your repository's history with the new changes you must commit your work with the following command:
- `git commit -m "Message"`: Commits the changes that were staged and sends them with a message, ideally being a description of the changes.

##### Pushing and Pulling
Another main benefit of git is its ability to allow multiple people to work together. For that there is two main commands

- `git push -u origin main`: Sends the changes from the most recent commit to the remote repository in the main branch.
- `git pull origin main`: Fetches the most recent changes to your local machine.

##### Diff
When working with commits we can use many ways of identification. And it is useful to know what changed between each commit. 
- `git diff <commit1> <commit2>`: Show the difference between commit1 and commit2.

> Example - Difference between the latest commit and the one before  
> `git diff HEAD HEAD~1`

Note that in the example we are reffering to the commits with a plain text approach. You can also call specific commit IDs, like `git diff 3e887ab 4f269ca`.

##### Restoring files from older commits
If there are any problems with the current version of a file you can restore its contents from a specific commit.
- `git restore <file> --source <commit>`

### Other git tutorials
- [Basic workflow](https://mackcloud.mackenzie.br/gitlab/fci/learning/-/blob/main/git/git-basic-workflow-example.md?ref_type=heads)
